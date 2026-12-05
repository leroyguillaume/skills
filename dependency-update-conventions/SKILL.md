---
name: dependency-update-conventions
description: >-
  Renovate configuration and its PRs; Dependabot version updates are not used.
  TRIGGER when: editing `renovate.json`/`.json5`, `.renovaterc`, a `renovate`
  key in `package.json`; a repo has `.github/dependabot.yml`/`.yaml`; setting
  up automated updates; triaging or merging bot PRs, especially failing ones;
  user asks about update grouping or scheduling.
  SKIP when: bumping a dependency by hand with no bot involved; the CI job,
  managers and datasources alone (`renovate-setup-conventions`).
---

# Dependency-update conventions

## Renovate, and only Renovate

**Renovate owns every dependency update, on every platform.** One bot, one
config, one review flow: the same `renovate.json` shape on GitHub and on
GitLab, and grouping rules that apply across every manager. A second bot only
adds a second config to keep in step and a second place for a bump to come
from. How it runs — self-hosted, from the repository's own CI — and which
manager sees which file, custom managers included for the version strings no
ecosystem knows about, are `renovate-setup-conventions`.

**Dependabot version updates are not used.** A repository that still has a
`.github/dependabot.yaml` moves over in one PR:

1. Map each Dependabot ecosystem to the Renovate manager that covers it
   (`github-actions`, `cargo`, `npm`, `pip_requirements`/`pep621`,
   `dockerfile`, `pre-commit`, …), and carry its groups and labels over to
   `packageRules` and `labels`. Its `cooldown` is dropped: no release age
   ([below](#never-automerge)).
2. Delete `.github/dependabot.yaml` in the same PR, so no ecosystem has two
   owners for even one run.
3. Turn Dependabot **security updates** off: Renovate's `vulnerabilityAlerts`
   opens the security PRs, and both would open one for the same bump. Leave
   Dependabot **alerts** on — they are where Renovate reads the advisories
   from (`github-repo-settings`).

## Never automerge

**No automerge, in any form.** Not `automerge: true`, not an automerge preset
(`:automergeMinor`, `:automergeDigest`, …), not `platformAutomerge`, and not
a workflow that runs `gh pr merge --auto` on a bot PR.

**A dependency bump is a change to production that nobody read.** Green CI is
not a review: it proves the existing tests still pass, which is exactly the
bar a compromised release is built to clear — the supply-chain attacks that
matter all ship a version whose test suite is green.

**`platformAutomerge: false` does not disable automerge**, though it reads as
if it does: with `automerge: true` still set, Renovate merges the PR itself
instead of handing GitHub's auto-merge the job.

Someone reads each bump, then presses merge — the user, or a session clearing
the queue ([below](#clearing-the-pr-queue)); a session merging on green CI
alone is automerge under another name. Fewer presses come from **grouping**,
never from automerge:

- group patch and minor updates per ecosystem into one PR; keep every major
  on its own, because that one needs the release notes read;
- **group what must move together** — a different reason, which prevents
  breakage rather than noise; see the next section.

**No rate limits**: `config:recommended` caps PRs at two an hour and ten
open; set `prHourlyLimit` and `prConcurrentLimit` to `0`. A session clears a
dozen PRs as easily as two, so a cap only holds updates back — security
fixes included.

**No release age**: no `minimumReleaseAge`, at the top level or in a rule.
An update younger than the threshold opens no PR and, with the dashboard off,
shows up nowhere; a group's members age apart, so its PR leaves with part of
the family and breaks the lockstep it exists for; and a release with no
timestamp — Docker Hub past 1000 tags, quay.io — stays pending forever. The
delay it buys is the read before merging, which every bump gets anyway.

**No `schedule` window**: the daily CI cron alone decides when Renovate runs,
and a window misses GitHub's delayed runs (`renovate-setup-conventions`). Never
delay security updates: `vulnerabilityAlerts` is the only thing opening
security PRs.

## Group what must move together

Some packages are released in lockstep: a core crate and its SDK and
exporters, a framework and its integrations, two charts version-locked
upstream, the chart and the CRD set that are two sources of one `Application`.
A bot opens **one PR per package**, each broken on its own — it fails to
build, or merges alone and runs a combination nobody tested.

**Spot it on the PRs themselves.** Several bot PRs for one family, opened
together, all red with type or trait mismatches between siblings
(`expected X, found X` naming two versions of one crate, a method or trait
impl that "does not exist" on a sibling's type), are one lockstep group, not
N bugs: bumping one member leaves two versions of the core in the graph.

**Then, instead of patching each PR:**

1. Open one PR that bumps the whole family together, and fix the code there
   if the new release genuinely needs it — usually it does not.
2. Add the group to the bot config **in that same PR**, so the next release
   arrives as one PR.
3. Close the bot PRs it supersedes, each with a comment naming the PR that
   replaces them.

**The group takes every update type, majors included.** A lockstep family
breaks on a major exactly as on a minor, and `0.x` families bump the minor for
a breaking release anyway. `config:recommended` already groups the monorepos
it knows (`group:monorepos`); add a rule only for a family it misses, and
match by file (`matchFileNames`) when a member's `depName` is a git URL rather
than a package name. Put the lockstep rule **after** the patch/minor
catch-all: when several `packageRules` match, the later one's `groupName`
wins.

**A tool pinned in `mise.toml` and in a Docker image is always one group**:
`uv` in `mise.toml` and in `COPY --from=ghcr.io/astral-sh/uv:<version>`,
`rust` in a `FROM` or a CI `image:`. Each manager opens its own PR: merge
one and contributors and the image run two versions. Group on
`matchDepNames`, never `matchManagers`, listing **both** names: only an
official Docker Hub image shares the tool's (`rust`), not
`ghcr.io/astral-sh/uv`.

```json
{
  "packageRules": [
    {
      "description": "Minor and patch bumps land as one PR; each major gets its own",
      "matchUpdateTypes": ["minor", "patch"],
      "groupName": "minor and patch"
    },
    {
      "description": "mise.toml and the Dockerfile stay on one uv",
      "matchDepNames": ["uv", "ghcr.io/astral-sh/uv"],
      "groupName": "uv"
    }
  ]
}
```

**Grouping is not enough: point `mise` at the image's tags.** `mise` reads a
tool's versions from its own release feed, the Docker managers from the
registry, and an image can ship days after the tool, so the group's branch
leaves with `mise.toml` alone. A rule scoped to `mise` makes it read the
image's tags instead:

```json
{
  "description": "mise bumps rust only to a version the official rust image ships",
  "matchManagers": ["mise"],
  "matchDepNames": ["rust"],
  "overrideDatasource": "docker",
  "overridePackageName": "rust",
  "versioning": "docker"
}
```

Known lockstep families — examples, not a whitelist; the failing PRs are the
real signal:

| Ecosystem | Family |
| --- | --- |
| cargo | `opentelemetry*`; `tonic*` with `prost*`; `aws-sdk-*` with `aws-config`, `aws-smithy-*`; `aide` with `schemars`, `axum`, `axum-extra` |
| npm | `@astrojs/*` with `astro`; `react` with `react-dom`; `@typescript-eslint/*` |
| pip | `boto3` with `botocore` |
| Helm / Argo CD | a chart and its separately-sourced CRDs |
| mise + Docker | a tool in `mise.toml` and its image: `rust`; `uv` with `ghcr.io/astral-sh/uv` |

## Clearing the PR queue

**Sort the queue with a look, not an investigation**: each open bot PR, its
CI status and its update type.

**A green PR that needs no code change is read, then merged by the
session.** Read the release notes or changelog across the whole range, from
the old version to the new one, and check the diff moves only what the PR
announces — no package appearing in a lockfile from nowhere. Leave it unmerged
and tell the user what was seen when something looks off: a new dependency or
install script, a changed maintainer or source repository, a release with no
notes or no matching upstream tag. Otherwise merge it, with every check green
and none pending, by the repo's merge method — never `--admin` past branch
protection, never `--auto`. One at a time: a merge often makes Renovate
rebase the others, so re-read the next one's checks. Then bring the main
checkout up to date, as after any merge.

**A PR that needs examining gets a dedicated session**: CI red, or a major
whose release notes announce a breaking change the code has to absorb. The
session clearing the queue launches one per such PR — a visible session of
its own inside herdr (`herdr-delegation`), a sub-agent otherwise — and does
not dig into it itself, not even a quick read of the failing job's log: the
investigation would fill the context that holds the queue, the fix needs its
own branch, PR and CI round-trips, and several failing PRs move forward in
parallel.

**One session per cause, not per PR.** Several PRs red for one lockstep
family are a single topic ([previous section](#group-what-must-move-together)):
one session, one grouped PR.

## Dependency dashboard off

**The dashboard is off, explicitly.** The open PRs are the review queue; an
issue that stays open forever and is rewritten on every run is a second queue
nobody works from. `config:recommended` turns it on through its
`:dependencyDashboard` preset, so leaving the key out is not enough:

```json
{
  "dependencyDashboard": { "enabled": false }
}
```

It is an object: a bare `false` is the deprecated form, which Renovate
migrates on the fly and flags with `Config needs migrating` on every run.
Turning it off makes Renovate close the existing dashboard issue on its next
run. What the dashboard listed — updates blocked by a failed lookup, ignored —
is in the Renovate job's debug log (`renovate-setup-conventions`). Nothing that
needs a tick on the dashboard is used: no `dependencyDashboardApproval`.

## Renovate configuration

**Document rules with Renovate's own `description` field, not with comments.**
Every `packageRules` entry, `customManagers` entry and custom datasource takes
a `description`, and Renovate surfaces it in the PR body, where a JSON5
comment is visible only to whoever opens the file. A rule whose match is not
self-evident, a pin with a reason, an `ignoreDeps` entry: `description`,
every time. So plain **`renovate.json`** is enough; `renovate.json5` only for
commentary that should not appear in a PR body.

Baseline, for a repo that has a `dependencies` label:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended"],
  "timezone": "Europe/Paris",
  "dependencyDashboard": { "enabled": false },
  "prHourlyLimit": 0,
  "prConcurrentLimit": 0,
  "addLabels": ["renovate", "dependencies"],
  "lockFileMaintenance": { "enabled": true, "schedule": ["on monday"] }
}
```

- **Validate it with `renovate-config-validator --strict`, as a pre-commit
  hook.** Renovate renames options between releases and keeps accepting the
  old names, so a stale key never fails a run: it only logs
  `Config needs migrating`, where nobody looks. `--strict` fails on it
  instead, so the bump of the hook to a Renovate release that renames a key
  goes red; `--migrate` rewrites the file into the current form. `--no-global`
  is not optional: given file names, as the hook passes them, the validator
  checks them as self-hosted global config and misses repo-config problems.

  ```yaml
  - repo: https://github.com/renovatebot/pre-commit-hooks
    rev: <latest tag SHA>  # frozen: <latest tag>
    hooks:
      - id: renovate-config-validator
        args:
          - --strict
          - --no-global
  ```

- **Lock file maintenance is on.** Renovate rewrites a lockfile only when a
  direct dependency moves, so without it a transitive dependency in
  `Cargo.lock`, `uv.lock` or `mise.lock` stays on the version it was first
  locked at, CVE fixes included. It opens one PR a week, `on monday`: its
  default `before 4am on monday` misses a delayed run.

- **Every bot PR carries `renovate`, and `dependencies` when the repo has
  that label**, on every platform. With a personal token its PRs have a
  human author, so `renovate` is what lists the queue
  (`gh pr list --label renovate`, `glab mr list --label renovate`): it is
  mandatory. `dependencies` is used only if the repo's label list already
  has it. Both go in top-level `addLabels`, which merges, where a `labels` in
  `packageRules` or `vulnerabilityAlerts` replaces `labels` wholesale. Any
  Renovate config touched — set up, edited, or met while clearing the queue —
  that lacks them gets them in that change.

  When the repo has `.github/release.yaml` and its category for bot PRs is
  not `dependencies`, also set `"labels": ["<changelog-category label>"]`
  (`github-pr-conventions`). With a `security` category,
  `"vulnerabilityAlerts": {"labels": ["security"]}` files the CVE fixes
  there, as the release notes must: *Security* comes before *Dependencies*
  in `release.yaml`, so it wins. Without that file, set no category label
  beyond `dependencies`. Relabelling a bot PR by hand is lost on the next
  one, so fix the config.
- **Match the repository's commit style**, read from `git log --oneline`
  rather than assumed. Renovate's default is `chore(deps): …`; a repo writing
  lowercase `<area>: <imperative>` subjects sets `semanticCommits: "disabled"`
  and its own `commitMessage*` keys — **in a `packageRules` entry matching
  every package, not at the top level**: manager defaults (`Helm release
  {{depName}}`, and one per manager) beat top-level `commitMessage*`, which
  then applies to some managers and not others:

  ```json
  {
    "matchPackageNames": ["*"],
    "commitMessagePrefix": "{{depName}}:",
    "commitMessageAction": "bump",
    "commitMessageTopic": "to {{newVersion}}",
    "commitMessageExtra": ""
  }
  ```
- **`rangeStrategy`**: `pin` for an application (the deployed version belongs
  in git), `bump` or the ecosystem default for a published library (pinning a
  library's ranges pushes the conflict onto its consumers).

**Never:**

- Never enable automerge, in any form.
- Never leave a Renovate config without `renovate` in top-level
  `addLabels`, nor without `dependencies` there when the repo has that label.
- Never set `minimumReleaseAge`, nor translate a Dependabot `cooldown` into
  it.
- Never add a `.github/dependabot.yaml`, and never leave Dependabot security
  updates on beside Renovate.
- Never leave the dependency dashboard on, nor rely on `config:recommended`
  for it: set `dependencyDashboard: { "enabled": false }`.
- Never commit a Renovate config without `renovate-config-validator
  --strict` passing on it.
- Never take `platformAutomerge: false` for "automerge is off".
- Never put `commitMessage*` at the top level and assume it applies — manager
  defaults win.
- Never document a rule with a comment when it takes a `description`.
- In a repo with `.github/release.yaml`, never let a bot PR go in without
  the changelog-category label its release notes sort on.
- Never leave a tool in `mise.toml` and a Docker image outside one group
  naming both `depName`s, with `mise` on the image's tags.
- Never patch lockstep bot PRs one by one — bump the family together and add
  the group in the same PR.
