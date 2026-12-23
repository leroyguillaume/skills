---
name: release-script-conventions
description: >-
  Release flow: a `scripts/release.sh` that bumps and tags; CI publishes from
  the tag.
  TRIGGER when: creating or editing a release/bump script; wiring release
  automation; bumping the project's own `version`/`appVersion`; a workflow
  triggered by a `v*`/`chart-*` tag; user asks how to cut, tag or publish a
  release, or about `--major`/`--minor`/`--patch`.
  SKIP when: reading a version, or bumping a dependency's.
---

# Release script conventions

## Every project that publishes an artefact ships `scripts/release.sh`

Cutting a release by hand is three separate steps — edit the version,
regenerate whatever derives from it, tag with a name that matches — on the one
operation that is awkward to undo once it has reached a registry. Three chances
to get it wrong, and the failure mode is a published artefact whose metadata
lies about what it is.

One script does all of it, in order, or none of it:

1. bump the version stored in the repository
2. regenerate every file derived from that version
3. commit
4. tag
5. **ask** before pushing

The script is the only supported way to cut a release. Say so in
`CONTRIBUTING.md`, and make CI enforce it (see the drift guard below).

**The user runs it, never an agent.** It commits and tags on the default
branch, where an agent never commits, and its push is the publish. An agent
writes and maintains the script, and delivers the changes a release will carry
as pull requests; when asked for a release, it gives the user the command to
run.

## The command line: what, then how far

```text
scripts/release.sh app          (<version> | --major | --minor | --patch) [--dry-run]
scripts/release.sh chart [name] (<version> | --major | --minor | --patch)
                                [--app-version <version>] [--dry-run]
```

- **The first argument names the artefact**, `app` or `chart`, and is always
  required — even in a repo that publishes only one of them. The command
  reads the same in every repo, and the tag namespace follows from it
  instead of being guessed from the layout. A repo that has no chart refuses
  `chart`, and the other way round.
- **`chart` takes the chart's name when the repo holds several**
  (`charts/<name>/`); with one chart the name is left out. A name that is not
  a chart of the repo is refused, and so is a missing name when there are
  several.
- **Then exactly one of an explicit version or a bump flag.** A version is
  semver, prerelease allowed (`1.4.0`, `1.4.0-rc1`). `--major`, `--minor` and
  `--patch` increment the artefact's committed version — the manifest for
  `app`, `Chart.yaml` `version` for `chart` — and reset the lower
  components: `1.3.2 --minor` → `1.4.0`.
- **A bump flag on a prerelease is refused.** Whether `--patch` from
  `1.4.0-rc1` means `1.4.0` or `1.4.1` is a guess; the user gives the version
  instead. A prerelease is only ever cut with an explicit version.
- Options that apply to one artefact only (`--app-version`, below) are
  refused on the other.

## `task release` is the front door

When the repo has a `Taskfile.yml` (`task-conventions`), a `release` task
calls the script and adds nothing to it; `CONTRIBUTING.md` and the command
handed to the user say `task release -- app <version>` (or `--minor`, `chart
<name> --patch`, …).

```yaml
  release:
    desc: Bump, commit and tag a release, then ask before pushing
    interactive: true
    cmds:
      - scripts/release.sh {{.CLI_ARGS}}
```

The logic stays in the script. Never a Task `prompt:` in its place: `task
--yes` answers every prompt, which is the escape hatch the question below
must not have. `interactive: true` hands the terminal to the script, so its
own question still reads from a TTY.

## The version lives in two places, and one tool writes both

- **The tag is what CI publishes from.** `vX.Y.Z` → the image tag, the crate
  version, the GitHub release. Derive it at build time; never read it out of a
  file.
- **The repository still carries the same number**, because a manifest whose
  version is permanently `0.0.0` lies to every tool that reads it — package
  managers, SBOM generators, dependency scanners, the user running
  `--version`.

These two are only safe because a single command writes both in one commit.
That is the whole justification for the script existing; without it, two
sources of truth is exactly the anti-pattern it looks like.

## Where the version lives, per ecosystem

Use the ecosystem's own tool. It updates the lockfile as well, which hand-editing
does not.

| Ecosystem | Files | How to write it |
| --- | --- | --- |
| npm | `package.json`, `package-lock.json` | `npm version <v> --no-git-tag-version` |
| Rust | `Cargo.toml`, `Cargo.lock` | `cargo set-version <v>` (`cargo-edit`) |
| Python | `pyproject.toml`, `uv.lock` | `uv version <v>` |
| Helm | `Chart.yaml` (`version`, `appVersion`) | `sed` on the **anchored** top-level keys (`^version:`), then re-run `helm-docs` |

**Never hand-edit a lockfile** to match a bumped manifest, and never write a
version with an unanchored `sed` — `version:` appears inside dependency blocks
too.

## Regenerate what derives from the version

Anything generated from the version must be regenerated in the same commit, or
the release commit fails its own pre-commit gate:

- `helm-docs` chart READMEs — the badges embed `version` **and** `appVersion`
- the `helm install … --version X.Y.Z` command in the root `README.md`, on a
  stable chart release only, since an rc must not become what the README
  tells people to install
- lockfiles — handled by the ecosystem tool above
- any `--help` dump or generated doc that prints the version

Run the generator with the *same* invocation the pre-commit hook uses, so the
output is byte-identical and the hook stays green.

## Never push on its own — ask

Pushing the tag is what publishes. That is outward-facing and effectively
irreversible once a registry has served it, so it is never automatic:

```bash
printf 'push %s and %s to origin? this publishes the release. [y/N] ' "$branch" "$tag"
read -r reply
```

- **Default to No.** A bare Enter declines.
- **No terminal, no push.** Guard with `[ -t 0 ]` and decline when stdin is not
  a TTY — a pipe or a CI job must not publish, and `read` must not hang.
- **Declining is not a failure.** Print the exact push command so the user can
  run it later; the commit and tag stay on their machine.
- **No `--push` / `--yes` escape hatch.** A flag that skips the question is the
  question not being asked. Automation that genuinely should publish pushes the
  tag itself rather than driving this script.

## Refuse rather than guess

Check all of these before touching anything, and `exit 1` with a message naming
the fix:

- the arguments name **one artefact** that exists (`app`, or a `chart` of
  the repo, by name when there are several), and **exactly one** of a semver
  version or a bump flag — never infer a bump from commit messages
- a bump flag starts from a **stable** committed version
- the working tree is **clean**
- the branch is the **default branch**
- the branch is **not behind origin** (`git fetch` first, then
  `git rev-list --count HEAD..origin/<branch>`)
- the **tag does not already exist**
- for a chart, the `appVersion` being pinned **refers to a real released tag**

## Separate lifecycles get separate tag namespaces

Each artefact versions independently, under a tag namespace of its own:

| Release | Tag |
| --- | --- |
| `app` | `vX.Y.Z` |
| `chart`, the repo's only chart | `chart-X.Y.Z` |
| `chart <name>`, one of several | `chart-<name>-X.Y.Z` |

Every chart tag starts with `chart-`, so one trigger and one tag protection
pattern cover them all. A chart workflow in a repo with several charts reads
the name back from the tag: `^chart-(.+)-([0-9]+\.[0-9]+\.[0-9]+.*)$`,
whose greedy name group still stops before the version, a chart's name
having no dots.

For a chart, default `appVersion` to the most recent `v*` tag so a chart release
targets the newest application release, and expose `--app-version` to pin a
different one. `version` comes from the chart's own tag; the two never share a
number.

## CI must guard the drift

Two sources of truth are only safe if disagreement is loud. Every
tag-triggered publish workflow re-derives the version from the tag and refuses
to run when the committed file disagrees:

```yaml
      - name: derive the version from the tag
        id: version
        run: |
          version="${GITHUB_REF_NAME#v}"
          committed="$(jq -r .version package.json)"
          if [ "$committed" != "$version" ]; then
            echo "package.json says ${committed} but the tag says ${version}." >&2
            echo "Cut releases with scripts/release.sh so the two stay in step." >&2
            exit 1
          fi
          echo "version=${version}" >> "$GITHUB_OUTPUT"
```

This is what makes hand-tagging fail fast instead of publishing a mislabelled
artefact. For every chart tag, rc included, the guard checks `version` in
the tagged chart's `Chart.yaml`; for a stable one, also the `--version` in
the README's `helm install` command for that chart.

## `--dry-run`

Report the artefact, the current and target values, the commit subject and
the tag, then stop. Change nothing, and never prompt — there is nothing to push.

## Shape and quality

- `#!/usr/bin/env bash`, `set -euo pipefail`, and **`shellcheck` clean** — wire
  the script into the `shellcheck` pre-commit hook like any other
  (see `pre-commit-conventions`). It gets no committed test
  (`test-conventions`).
- A `usage()` heredoc behind `-h` / `--help`, with worked examples, and
  printed on any usage error.
- `cd "$(git rev-parse --show-toplevel)"` so it works from any subdirectory.
- Annotated tags (`git tag --annotate`), so the tag carries an author and date.
- Errors to stderr through a `die()` helper; never `exit 0` on a failed check.

**Never:**

- Never bump the project's own version outside this script — not in a
  normal commit, not "just this once". In a repo that publishes without one,
  a bump the user asks for is made by hand, and the script proposed as its
  own change. A chart or package the project consumes is a dependency bump,
  not this.
- Never run the script as an agent, even when asked for a release: writing it
  is not permission to run it, and it commits on the default branch. Hand the
  user the command instead.
- Never tag, push or publish a release yourself: that is the user's step,
  through the script.
- Never hand-edit a lockfile to match a bumped manifest.
- Never continue past a dirty tree, a stale branch, or an existing tag.
- Never cut a release by editing a version field and tagging separately — that
  is precisely the drift the CI guard rejects.
