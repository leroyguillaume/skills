---
name: renovate-ci-conventions
description: >-
  Running Renovate self-hosted from the repository's CI: the job, its token,
  dry runs, the global options.
  TRIGGER when: creating or editing a workflow or pipeline job that runs
  Renovate (`renovatebot/github-action`, the `renovate/renovate` image, a
  `RENOVATE_*` variable); choosing between self-hosted Renovate and the Mend
  app; Renovate PRs arrive with no CI, or `mise.toml` updates never move; user
  asks how to dry-run Renovate, where it logs what it skipped, or which token
  it needs.
  SKIP when: editing the Renovate config alone
  (`dependency-update-conventions`, `renovate-manager-conventions`).
---

# Renovate CI conventions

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
  merging it" (`renovate-manager-conventions`) a thing somebody can actually
  do, rather than advice.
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

**Never:**

- Never open Renovate PRs with `GITHUB_TOKEN`: they arrive with no CI.
- Never run Renovate on a repo with a `mise.lock` without `mise` in
  `allowedUnsafeExecutions`.
