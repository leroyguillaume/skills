---
name: just-conventions
description: >-
  just (`justfile`): the commands contributors and CI run, in a repository that
  uses just as its task runner.
  TRIGGER when: creating or editing a `justfile`, `.justfile` or `*.just`
  file; adding a command contributors run (setup, lint, test, build, release)
  or a CI step running one, in a repository with a `justfile`; user asks about
  just or its recipes.
  SKIP when: the repository uses Task (`task-conventions`); pinning or
  installing tools (`mise-conventions`).
---

# just conventions

The `justfile` says *what you run*: `just setup`, `just lint`, `just test`.
CI calls the same recipes, so "reproduce locally" is always the command the
pipeline ran.

It installs no tool: just and everything the recipes call are pinned in
`mise.toml` (`mise-conventions`).

**One task runner per repository.** A repository with a working `justfile`
keeps it. A new one gets Task (`task-conventions`) unless the user picks just.

## The file

At the repository root, named `justfile`.

```just
set minimum-version := "1.60.0"
set shell := ["bash", "-euo", "pipefail", "-c"]
set positional-arguments

# List the recipes
[private]
default:
    @just --list

# Install the project dependencies and the git hooks
setup:
    uv sync --all-extras
    pre-commit install

# Run every pre-commit hook on the whole repository
lint:
    pre-commit run --all-files

# Run the test suite; arguments go to pytest
test *args:
    uv run pytest "$@"
```

- **The standard names**: `setup` (agent skills, project dependencies and
  `pre-commit install`, never the tools, which are `mise install`'s), `lint`
  (exactly `pre-commit run --all-files`, the gate CI runs), `test` (the whole
  suite), `coverage` and `coverage-summary` for a suite in a programming
  language (`ci-conventions`; the language skill gives their commands), then
  `build`, `run`, `docs` when the project has them, and `release` around
  `scripts/release.sh` (`release-script-conventions`). just has no `:` in
  names: where another skill writes `coverage:summary`, the recipe is
  `coverage-summary`.
- **`set minimum-version`**, first in the file, at the version `mise.toml`
  pins when a recipe needs a recent feature: an older just then names the
  problem instead of failing on the syntax.
- **`set shell` with `-euo pipefail`.** The default is `sh -cu`: a failing
  command piped into another, or followed by `;`, reports success.
- **`default` lists the recipes.** Without it, a bare `just` runs whichever
  recipe comes first in the file.
- **One comment line right above every public recipe**, imperative: `just
  --list` prints it. With several lines, only the last one shows. A helper is
  `[private]`, or its name starts with `_`.
- **`[group("…")]`** once the list no longer fits on a screen, not before.

## Recipes

- **Thin recipes.** A recipe is the command a contributor would type, one to
  three lines. A loop, a condition or a chain of `\` goes in a script under
  `scripts/`, which keeps its `shellcheck` hook: nothing lints shell inside a
  `justfile`.
- **Each line runs in its own shell.** A `cd` or a variable is gone on the
  next line: write `cd front && pnpm install`, or put
  `[working-directory("front")]` on the recipe.
- **Pass arguments as `"$1"` and `"$@"`**, with `set positional-arguments`,
  never as `{{ args }}`. just pastes `{{ … }}` into the command as text: an
  argument with a space becomes two, and one holding `$(…)` is executed.
  `{{ quote(name) }}` is the fallback for a single value; on a `*args` it
  yields one word. `{{ … }}` is fine for a value the `justfile` itself sets.
- **Dependencies on the recipe line** (`build: generate`): just runs each one
  once per invocation. Calling `just generate` in the body starts a second
  just, which forgets what already ran. They run in order; `[parallel]` runs
  independent ones together.
- **Leave the echo on**, so a CI log shows the command. `@` is for a line that
  only prints.
- **Never `[confirm]` to guard something irreversible**: `just --yes` answers
  it. The confirmation lives in the script the recipe calls.
- **Never a secret** in the file, literal or default value, and no `set
  dotenv-*`: mise loads the environment (`mise-conventions`).
- **No unstable feature** (`set unstable`, `[cache]`, `set lists`): a just
  release may change it.

## Skipping a step that is up to date

just has no stable equivalent of a file target. For the rare expensive step,
compare timestamps in one line. Deploying the agent skills
(`pollen-conventions`) is the usual case, since `pollen update` needs the
network and `setup` runs on every entry into the repository:

```just
setup: skills

# Deploy the agent skills pollen.yaml declares
skills:
    [ .claude/skills/.pollen.json -nt pollen.yaml ] || pollen update
```

The test is false when the file is missing, so a fresh clone deploys. pollen
rewrites `.pollen.json` on every run, so a failed run is retried. With a
`repo: local` entry, an edited local skill needs a `pollen update` by hand.

A lint or a test is never skipped.

## Several files

- **`mod front`** for a component with recipes of its own
  (`front/justfile`, `just front build`): it has its own settings and runs in
  its own directory, so repeat the `set` lines there.
- **`import`** only to split a file that has grown too long: everything lands
  in one namespace, where a name can silently override another.

## pre-commit

Add to `.pre-commit-config.yaml` (`pre-commit-conventions`):

```yaml
  - repo: local
    hooks:
      - id: just-fmt
        name: just fmt
        entry: just --fmt
        language: system
        files: ^justfile$
        pass_filenames: false
```

The format may change between just releases: a bump in `mise.toml` can come
with a reformatted `justfile`.

## CI

**CI calls the recipes**, never the commands behind them: `just lint`, not
`pre-commit run --all-files`. just and the tools come from mise
(`mise-conventions`).

## CONTRIBUTING

The setup ends with `just setup`; the tests and CI sections give `just test`
and `just lint`, and `just --list` for the rest (`contributing-conventions`).
