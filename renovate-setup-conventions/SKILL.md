---
name: renovate-setup-conventions
description: >-
  How Renovate runs and what it sees: the self-hosted CI job, its token, dry
  runs and debug log; built-in managers, custom managers and datasources.
  TRIGGER when: creating or editing a workflow or pipeline job that runs
  Renovate (`renovatebot/github-action`, the `renovate/renovate` image, a
  `RENOVATE_*` variable); choosing between self-hosted Renovate and the Mend
  app; adding or editing `customManagers`, `customDatasources`, or a manager's
  `managerFilePatterns` or `enabled`; writing a `# renovate:` annotation;
  setting up Renovate in a repo with a `.pre-commit-config.yaml`; Renovate PRs
  arrive with no CI, or a pin never moves (`mise.toml` included); user asks
  how to dry-run Renovate, why it does not pick a file up, or which token it
  needs.
  SKIP when: grouping, labels, automerge or the PR queue
  (`dependency-update-conventions`).
---

# Renovate setup conventions

## The job

**Self-hosted, from the repository's own CI**, not the hosted Mend app: the
config, the schedule and the logs stay in the repository. It is also the
only option that lets you dry-run on demand.

A workflow that follows `github-actions-conventions` — SHA-pinned action,
`concurrency`, least-privilege `permissions`, lowercase step names — plus what
is specific to Renovate:

- **A dedicated `RENOVATE_TOKEN`, not `GITHUB_TOKEN`.** A PR opened with
  `GITHUB_TOKEN` does not trigger other workflows, so every Renovate PR would
  arrive with no CI on it — which is exactly the check the whole review flow
  rests on. The job's own `permissions` stay `contents: read`: the token does
  the writing, not the workflow. A fine-grained token also needs **Dependabot
  alerts: read**, or `vulnerabilityAlerts` has nothing to act on.
- **A `workflow_dispatch` `dryRun` input** wired to `RENOVATE_DRY_RUN`, and a
  `logLevel` choice input. This is what makes "dry-run a custom manager before
  merging it" ([below](#custom-managers)) a thing somebody can actually do,
  rather than advice.
- **`RENOVATE_ALLOWED_UNSAFE_EXECUTIONS: mise`** in the job's `env` when the
  repo has a `mise.lock`. Updating the lock runs `mise lock`, which Renovate
  refuses by default and then blocks every mise operation: neither
  `mise.toml` nor `mise.lock` moves, and only the log says why. It is a
  global option — set in `renovate.json`, it is ignored.

Schedule it (`cron`) rather than running it on push: dependency updates are
not a property of a commit. **Daily**, because the config sets no `schedule`
window (`dependency-update-conventions`), so the cron alone decides when
updates arrive. GitHub delays a scheduled run by hours: a window like
`before 4am on monday` misses the run and its updates sit
`Awaiting Schedule`, and with no PR cap and a session clearing the queue,
batching buys nothing.

**The debug log is where Renovate says what it skipped.** With the dependency
dashboard off (`dependency-update-conventions`), updates blocked by a failed
lookup, ignored ones, and every pin a manager extracted — under
`packageFiles with updates` — show up nowhere else. A dry run with
`logLevel: debug` reads it without opening a PR.

On GitLab the same run is a scheduled pipeline job with the token in a masked
CI/CD variable (`gitlab-ci-conventions`).

## Built-in managers first

Renovate ships managers for far more than lockfiles, and in a GitOps repo they
do most of the work: **`argocd`** (chart versions in `Application` manifests),
**`helm-values`**, **`crossplane`**, **`kubernetes`**, **`pre-commit`**. Check
whether one already sees the file before reaching for a regex.

Most of them are **off, or scoped to filenames that do not match the layout**,
until pointed at it — the usual reason "Renovate isn't picking this up":

```json
{
  "argocd": {
    "managerFilePatterns": ["/^apps/.*\\.yaml$/"]
  },
  "helm-values": {
    "managerFilePatterns": ["/(^|/)values\\.ya?ml$/"]
  },
  "pre-commit": { "enabled": true }
}
```

**The `pre-commit` manager is off by default and must be enabled** in a repo
with a `.pre-commit-config.yaml`, or the hook revisions silently stop moving.
It follows hooks hosted on GitHub, GitLab and Forgejo only, and bumps
`additional_dependencies` only for a hook that declares `language: golang`,
`node` or `python`; any other one is bumped by hand. It sees only upstream
hooks: a local hook's tool is pinned in `mise.toml` and moves with the `mise`
manager (`pre-commit-conventions`).

**Pins stay pins.** The `github-actions` manager bumps a SHA-pinned `uses:`
together with its trailing `# vX.Y.Z` comment, and the `pre-commit` manager a
`rev: <sha>  # frozen: <tag>` line.

**A manager that sees the file can still skip an entry, silently.** `mise`
reads its registry but not aqua's: it skips aqua packages of the `http` type
(write `helm`, not `aqua:helm/helm`) and asdf or vfox plugin paths, and
misreads an aqua `version_filter` until a `packageRules` entry sets
`extractVersion` for that tool (`cli/(?<version>.+)` for
`aqua:biomejs/biome`). Check that every pin shows up in a dry run's debug log,
under `packageFiles with updates`.

## Custom managers

Each one needs a `description` saying which file it matches and quoting a
line it matches — a regex over someone else's format is unreadable six months
later:

```json
{
  "customManagers": [
    {
      "description": "Chart versions in the app catalog, e.g. `// renovate: datasource=docker depName=…` followed by `version: '1.2.3',`",
      "customType": "regex",
      "managerFilePatterns": ["/^apps/[^/]+/catalog\\.libsonnet$/"],
      "matchStrings": ["datasource=(?<datasource>\\S+) depName=(?<depName>\\S+)\\s+version: '(?<currentValue>[^']+)'"],
      "versioningTemplate": "semver"
    }
  ]
}
```

**Dry-run a custom manager before merging it** (`renovate --dry-run`, the
job's `dryRun` input, or the debug log of the next run). A regex that matches
nothing fails silently — it just never opens a PR, which looks exactly like
being up to date. The same holds for any change to a manager or to the files
it matches: with the dependency dashboard off, no PR for three months can
just as well mean the manager stopped matching after a refactor.

## Custom datasources

When the *manager* exists but nothing knows how to list versions — a dashboard
id on a vendor's API, an internal index — declare a `customDatasources` entry
with a `transformTemplates` JSONata expression mapping the response onto
`releases[].version`. It pairs with a custom manager: the manager finds the
string, the datasource says what newer looks like.

Give it a `versioningTemplate` that matches reality. A bare incrementing
integer with `semver` versioning classifies **every** bump as a major, which
then trips whatever gate is put on majors — use a `regex:` versioning instead
and say so in the `description`.

**Never:**

- Never open Renovate PRs with `GITHUB_TOKEN`: they arrive with no CI.
- Never run Renovate on a repo with a `mise.lock` without `mise` in
  `allowedUnsafeExecutions`.
- Never add a custom manager without a `description` quoting the line it
  matches, and never merge one — or any change to a manager or the files it
  matches — without a dry run.
- Never leave the `pre-commit` manager off in a repo with a
  `.pre-commit-config.yaml`.
