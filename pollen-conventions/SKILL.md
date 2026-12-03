---
name: pollen-conventions
description: >-
  pollen: the agent skills a project works with, declared in `pollen.yaml`,
  pinned to a commit and deployed into the project.
  TRIGGER when: creating or editing `pollen.yaml`; adding, removing or bumping
  a skill a project uses; anything under `.claude/skills/` or `.agents/skills/`
  in a repository; scaffolding a project; a project adopts a new technology;
  user asks how a project gets its agent skills, or about pollen.
  SKIP when: writing a skill's content; the user-level skill directories only
  (`~/.claude/skills`, `~/.agents/skills`).
---

# pollen conventions

`pollen.yaml` says which agent skills a project works with, at which revision.
[pollen](https://github.com/groupbees/pollen) deploys them into the
directories the clients read, so every contributor and every agent gets the
same skills at the same revision, whatever their machine holds.

`pollen.yaml` goes in every repository worked on with an agent, as part of the
bootstrap. pollen is pinned in `mise.toml` as `github:groupbees/pollen`
(`mise-conventions`); `task setup` deploys (`task-conventions`).

## `pollen.yaml`

At the repository root, committed.

```yaml
version: 2
clients: all
repos:
  - repo: https://github.com/leroyguillaume/skills
    revision: <commit SHA>  # main
    skills:
      - path: commit-conventions
      - path: python-conventions
      - path: yaml-conventions
  - repo: local
    skills:
      - path: skills
```

- **`version: 2`.** A version 1 file (`paths:`, `targets:`) moves with
  `pollen config migrate`.
- **`clients: all`**: `.claude/skills/` for Claude Code, `.agents/skills/`
  for the clients that read the cross-client directory. Which client a
  contributor runs is not the project's choice. OpenCode reads both and keeps
  one copy per skill name, so the second copy costs disk, not context.
- **A commit SHA, with the branch it follows as a comment.** Never a branch
  or a tag alone: the skills would change between two `task setup` runs with
  nothing reviewed, which is why `mise.toml` takes exact versions too. Keep
  `repo` first and `revision` right after it: the Renovate manager below reads
  them in that order.
- **Each skill named** (`path: <skill>`), never a whole source (`path: .`).
  Every session carries the listing of every deployed skill, so a project
  deploys the ones its work calls for: the generic ones (commits, pull
  requests, README, CONTRIBUTING, YAML, mise, Task, pre-commit, CI and its
  platform) plus one per technology in use. A Python CLI has no
  `helm-conventions`. A skill a new revision adds reaches the project through
  a reviewed line here, not hidden in a SHA bump.
- **A change that brings a technology adds its skill** in the same change; one
  that removes the last of it removes the skill.
- **The project's own skills** live in `skills/<name>/SKILL.md`, deployed by
  the `repo: local` entry, never written straight into `.claude/skills/`: the
  deployed directories then hold only what pollen puts there, and are ignored
  whole.
- **Skills about how a person drives their agent** (delegating to sessions,
  orchestrating sub-agents) stay out: they depend on the person's setup, not
  the project.

## The user-level directory

Claude Code ranks a personal skill (`~/.claude/skills/`) above a project skill
of the same name, so a personal copy silently replaces the revision the
project pins; OpenCode ranks the project's first. The user-level directories
hold none of the skills a project deploys.

## Deploying

A `skills` task, which `setup` runs first (`- task: skills`):

```yaml
  skills:
    desc: Deploy the agent skills pollen.yaml declares
    sources:
      - pollen.yaml
      - skills/**/*
    generates:
      - .claude/skills/.pollen.json
      - .agents/skills/.pollen.json
    cmds:
      - pollen update
```

`pollen update` fetches every git source on each run, a cached SHA included,
and fails offline. `sources` and `generates` skip it while `pollen.yaml` and
the local skills are unchanged and the deployed directories exist, so mise's
`enter` hook works offline; a failed run records nothing, and the next one
retries. List `skills/**/*` only with a `repo: local` entry.

CI deploys no skill: no job runs `task skills`.

## `.gitignore`

```gitignore
.claude/skills/
.agents/skills/
```

Not `.claude/` whole: `.claude/settings.json` is committed.

## Dependency updates

Renovate bumps the SHA with a custom manager (`dependency-update-conventions`),
never `pollen autoupdate`:

```json
{
  "customManagers": [
    {
      "description": "Skill sources in pollen.yaml, e.g. `repo: https://github.com/<owner>/<repo>` followed by `revision: <sha> # main`",
      "customType": "regex",
      "managerFilePatterns": ["/(^|/)pollen\\.ya?ml$/"],
      "matchStrings": ["repo: (?<depName>https://\\S+)\\s+revision: (?<currentDigest>[0-9a-f]{40})\\s+#\\s+(?<currentValue>\\S+)"],
      "datasourceTemplate": "git-refs"
    }
  ]
}
```

The PR is a `digest` update of the branch named in the comment. Read the
source's diff between the two SHAs before merging: it is text every session
of the project will follow.

## CONTRIBUTING

The setup says that `task setup` also deploys the agent skills `pollen.yaml`
declares, and that a contributor adds one there, never in `.claude/skills/`
(`contributing-conventions`).
