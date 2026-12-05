---
name: renovate-manager-conventions
description: >-
  Renovate managers and datasources: which built-in manager sees a file,
  custom managers and custom datasources for the versions none of them knows.
  TRIGGER when: adding or editing `customManagers` or `customDatasources`, or
  a manager's `managerFilePatterns` or `enabled`; writing a `# renovate:`
  annotation; setting up Renovate in a repo with a `.pre-commit-config.yaml`;
  a pin Renovate never bumps; user asks why Renovate does not pick a file up.
  SKIP when: grouping, labels, automerge or the PR queue
  (`dependency-update-conventions`); the job that runs Renovate
  (`renovate-ci-conventions`).
---

# Renovate manager conventions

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
`node` or `python`; any other one is bumped by hand.

**Pins stay pins.** The `github-actions` manager bumps a SHA-pinned `uses:`
together with its trailing `# vX.Y.Z` comment, and the `pre-commit` manager a
`rev: <sha>  # frozen: <tag>` line.

**A manager that sees the file can still skip an entry, silently.** `mise`
reads its registry but not aqua's: it skips aqua packages of the `http` type
(write `helm`, not `aqua:helm/helm`) and asdf or vfox plugin paths, and
misreads an aqua `version_filter` until a `packageRules` entry sets
`extractVersion` for that tool (`cli/(?<version>.+)` for
`aqua:biomejs/biome`). Check that every pin shows up in a dry run's debug log,
under `packageFiles with updates` (`renovate-ci-conventions`).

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

**Dry-run a custom manager before merging it** (`renovate --dry-run`, or the
debug log of the next run; `renovate-ci-conventions` says how). A regex that
matches nothing fails silently — it just never opens a PR, which looks
exactly like being up to date. The same holds for any change to a manager or
to the files it matches: with the dependency dashboard off, no PR for three
months can just as well mean the manager stopped matching after a refactor.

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

- Never add a custom manager without a `description` quoting the line it
  matches, and never merge one — or any change to a manager or the files it
  matches — without a dry run.
- Never leave the `pre-commit` manager off in a repo with a
  `.pre-commit-config.yaml`.
