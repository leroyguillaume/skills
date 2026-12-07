---
name: gitlab-repo-settings
description: >-
  GitLab project merge settings via `glab api`: fast-forward merge method,
  squash, merge trains and merged results pipelines, Pipelines must succeed.
  TRIGGER when: setting up a GitLab project or its first CI pipeline; user
  asks about the merge method, squash, merge trains, merged results
  pipelines, Pipelines must succeed, or why MRs keep needing a rebase; an MR
  sits stuck on a merge train; `merge_method`, `merge_trains_enabled`,
  `merge_pipelines_enabled` or `automatic_rebase_enabled` comes up.
  SKIP when: `.gitlab-ci.yml` with no project setting involved
  (`gitlab-ci-conventions`); the repo is on GitHub (`github-repo-settings`).
---

# GitLab project settings (`glab api`)

Administer a GitLab project's merge settings from the CLI. `glab api` fills
`:id` with the project of the current directory's `origin` remote; `-F`
sends `true`/`false` as booleans. Tier and version vary by instance, so read
them, never assume them.

## Linear history: fast-forward, squash required

Every MR lands as **one commit, fast-forwarded onto the target branch**: the
GitLab form of a squash-only, linear-history repository.

- `merge_method=ff` (*Fast-forward merge*): no merge commit, and an MR merges
  only once it can be fast-forwarded.
- `squash_option=always` (*Require*): the MR's commits become one, whose
  message is set in the MR, `Changelog:` trailer included
  (`commit-conventions`).
- `only_allow_merge_if_pipeline_succeeds=true` (*Pipelines must succeed*):
  the CI gates every merge. A job with `allow_failure: true` does not hold it
  (`gitlab-ci-conventions`).
- `remove_source_branch_after_merge=true`: new MRs default to deleting their
  branch (`pr-conventions` sets it per MR anyway).

*Enable automatic rebase prior to merge* (`automatic_rebase_enabled`) goes
with a merge train (below), and stays off without one.

## Merge trains whenever the instance has them

With fast-forward alone, MRs ready at the same time serialise: each merge
leaves the others behind, so each one is rebased by hand and re-runs its
pipeline, about N²/2 pipelines for N MRs. A **merge train** queues them,
tests each one combined with the target branch and every MR ahead of it, all
in parallel, and merges them in order. The history stays linear and nobody
rebases.

Turn it on when all of these hold:

- **Premium or Ultimate**, on GitLab.com, Dedicated or a self-managed
  instance with that licence. Free has no merge trains.
- **GitLab 16.5 or later**: before it, merge trains do not work with the
  fast-forward method.
  ```bash
  glab api version --jq .version
  ```
- **The CI creates merge request pipelines**: the `workflow:rules` header of
  `gitlab-ci-conventions`. Without them, GitLab warns that MRs may get stuck
  on the train or their pipelines dropped.

Merge trains need merged results pipelines on (`merge_pipelines_enabled`).

Turn on automatic rebase with them (`automatic_rebase_enabled`): an MR
behind its target is rebased at merge time, never by hand, and nothing
merges before the train's pipeline ran on the combined result. The API has
the field from GitLab 19.4: when `GET projects/:id` does not return it, the
instance is older, so drop it from the commands below.

### Apply

```bash
glab api -X PUT projects/:id \
  -f merge_method=ff \
  -f squash_option=always \
  -F only_allow_merge_if_pipeline_succeeds=true \
  -F remove_source_branch_after_merge=true \
  -F merge_pipelines_enabled=true \
  -F merge_trains_enabled=true \
  -F automatic_rebase_enabled=true
```

### Verify

```bash
glab api projects/:id --jq '{merge_method, squash_option, only_allow_merge_if_pipeline_succeeds, remove_source_branch_after_merge, merge_pipelines_enabled, merge_trains_enabled, automatic_rebase_enabled}'
```

Every field reads as set. `merge_trains_enabled` missing or `false` after the
`PUT` means the licence does not cover merge trains: fall back to the
settings below.

Notes:

- Changing these settings needs the Maintainer role.
- Once trains are on, an MR is merged by putting it on the train: **Merge**,
  or **Set to auto-merge** while its pipeline runs (`glab mr merge` sets
  auto-merge when a pipeline is running). Never rebase it by hand first
  (`pr-conventions`).
- *Merge immediately* bypasses the train and restarts every pipeline on it.
  It is for an emergency the user calls, never a way to skip a slow train.
- An MR whose changes conflict with one ahead of it drops off the train with
  a system note naming the files: rebase it, resolve, and put it back.

## Without merge trains

On Free, before 16.5, or in a project whose CI creates no MR pipelines:

```bash
glab api -X PUT projects/:id \
  -f merge_method=ff \
  -f squash_option=always \
  -F only_allow_merge_if_pipeline_succeeds=true \
  -F remove_source_branch_after_merge=true
```

Leave `merge_pipelines_enabled` and `merge_trains_enabled` alone, and keep
`automatic_rebase_enabled` off (`-F automatic_rebase_enabled=false` when it
reads `true`): GitLab does not run the pipeline again on the rebased result,
so what merges can differ from what the last pipeline tested. An MR
behind its target is rebased (`/rebase`, **Rebase**, or locally per
`pr-conventions`), and merges once the pipeline on the rebased branch is
green; **Set to auto-merge** waits for it. When the project lacks MR
pipelines, the fix is its CI (`gitlab-ci-conventions`), then the trains.
