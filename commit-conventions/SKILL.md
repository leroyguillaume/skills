---
name: commit-conventions
description: >-
  Commit messages: subject line, body, and the `Changelog:` trailer where
  release notes are built from it.
  TRIGGER when: writing, amending or rewording a commit message, including a
  squash commit message set in a PR or MR; user asks about commit message
  style.
  SKIP when: no commit message is written. Pull and merge request titles and
  bodies are `pr-conventions`.
---

# Commit messages

**Be concise.** Default to a single subject line and stop there. Add a body
only when the *why* is not obvious from the diff (a non-trivial trade-off, a
subtle bug, a reason a reviewer would otherwise ask about). No filler, no
restating the diff in prose, no bullet list of every file touched.

## Subject line

- Imperative mood, lowercase, no trailing period, aim for ≤ ~50 chars:
  `add jwt claim tracing`, not `Added JWT claim tracing.` Never vague:
  `update code`, `fix stuff`, `wip`.
- An optional `area:` prefix is fine when it sharpens the scope, matching the
  repo's existing log — e.g. `chart: wire operation filtering`. Read
  `git log --oneline` first and follow whatever style is already there rather
  than imposing a new one.

## Body (only when needed)

- Separate from the subject with a blank line, wrap at ~72 chars.
- Explain *why*, not *what* — the diff already shows the what.
- Keep it short: a sentence or two beats a paragraph.

## The `Changelog:` trailer

When the repository builds its release notes from commit trailers (it has a
`.gitlab/changelog_config.yml`, or its CONTRIBUTING asks for a `Changelog:`
trailer), **every commit a user of a release should hear about carries
`Changelog: <category>`**, in a trailer block after the body:

```text
handle empty bearer tokens

Changelog: fixed
```

- **Whoever writes the commit adds it, human or agent, in that same message**
  — not afterwards.
- The category is one the config lists (`added`, `changed`, `fixed`,
  `security`, `deprecated`, `performance`, `removed`, `other`, unless the
  config says otherwise).
- With fast-forward or rebase merges, the trailer is on the commit itself.
  With squash merges, it is on the squash commit message, set in the PR or MR.
- A commit without it is left out of the notes. Leave it off what users do not
  need to hear about (refactors, CI, tests, docs of internals).
- This is not an attribution trailer: `Co-Authored-By:` and `Generated with …`
  lines stay forbidden.
