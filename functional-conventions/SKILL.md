---
name: functional-conventions
description: >-
  Pure core, effects at the edges, in any language: business logic as pure
  functions over immutable data.
  TRIGGER when: writing, refactoring or reviewing business logic
  (calculation, validation, decision, transformation) in application code
  (`.py`, `.rs`, `.ts`/`.tsx`); logic mixed with I/O, or reading the clock,
  a random source or the environment; a function mutating its arguments or a
  global; about to write a class, or to mock a collaborator to test a rule;
  user asks about pure functions, functional programming or immutability.
  SKIP when: shell, CI, HCL, charts or other configuration; code that is only
  wiring or I/O.
---

# Functional conventions

Applies to every application language. The language skills give the mechanics:
`python-conventions`, `rust-conventions`, `frontend-conventions`.

**These are defaults, not bans.** Leave one where the code reads better for
it, or where a measurement shows the cost matters. A deviation a reader would
stumble on gets the one-line comment that says why.

## Pure core, effects at the edges

**Business logic — calculations, validations, decisions, transformations — is
pure functions**: same arguments, same result, and nothing else happens. A
pure function:

- does no I/O: no network, database, file or subprocess;
- reads nothing ambient: no clock, random source, environment variable or
  mutable global;
- leaves its arguments as it found them.

**Effects live in a thin layer around it**: `main`, HTTP and event handlers,
repositories, clients. That layer reads what the decision needs, calls the
core, then writes what the core decided. It holds as few branches as possible,
since each one needs a mock or a real service to test.

```python
# Before: the rule can only be tested with a database and a frozen clock.
def expire_trial(account_id: AccountId) -> None:
    account = db.get(account_id)
    if account.plan == Plan.TRIAL and datetime.now(UTC) > account.trial_ends_at:
        db.save(replace(account, plan=Plan.FREE))


# After: the rule is a function of its arguments.
def plan_at(account: Account, now: datetime) -> Plan:
    if account.plan == Plan.TRIAL and now > account.trial_ends_at:
        return Plan.FREE
    return account.plan


def expire_trial(account_id: AccountId) -> None:
    account = db.get(account_id)
    plan = plan_at(account, datetime.now(UTC))
    if plan != account.plan:
        db.save(replace(account, plan=plan))
```

- **Ambient values come in as arguments**: the current time, a generated id, a
  random draw, the configuration values the rule uses. Pass the instant, not a
  clock, and the value, not the whole configuration object. A clock or an id
  generator is a collaborator of the outer layer, for code that needs several
  readings.
- **The core returns the decision, the edge carries it out.** When the outcome
  is several effects, return them as data — a list of actions, an enum — and
  let the edge run them. A reconcile loop is the typical case: desired state
  and observed state in, actions out.
- **An expected failure is part of the result**, in the language's own idiom:
  `Result` in Rust, an exception in Python, a discriminated union or an
  exception in TypeScript. Raising does not make a function impure.
- **Logging is the tolerated effect.** A debug log at a decision branch
  (`logging-conventions`) changes no result, so it may stay in the core.

**The split never costs atomicity.** Reading, deciding in the core and writing
is a race when two callers can interleave: keep the three in one transaction
that locks or checks a version, or leave the rule in the single SQL statement
that makes it atomic.

## Immutable by default

- **Data does not change once built**: a change is a new value. The type says
  so where the language can.
- **Local mutation is fine**: a list or a counter a function creates, fills
  and returns is invisible from outside. Do not contort a loop to avoid it.
- **No mutable global state.** What outlives a call — a pool, a cache, a
  client — is created in `main` and passed down.

## A class earns its place

Write a function unless the type has state to carry or an invariant to
protect. A class whose methods never touch its fields is a module; one with a
constructor and a single method is a function with arguments. A repository or
a client holding a connection is a legitimate class, at the edge. So is what a
framework or a library requires.

## What it buys in tests

A pure function is tested with values: no mock, no fixture, no patched clock
(`test-conventions`). So **a mock needed to test a business rule is the
signal** that the rule is still tangled with an effect: pull the rule out
before writing the mock. Mocks and real services stay for the edge, where the
effect is the behaviour.

## Keeping the core clean

No common linter proves a function pure: review does. An import rule catches
the usual leak, an I/O library reaching the core. Add it once the project has
a module of its own for that logic; do not create the module for the rule.

- **Python**: a `forbidden` contract of `import-linter`, with
  `include_external_packages = true`, or third-party imports go unseen.
- **TypeScript**: Biome's `style/noRestrictedImports`, in an `overrides` entry
  scoped to the module.
- **Rust**: in a workspace, a crate whose `Cargo.toml` does not depend on the
  I/O crates.

## What this does not ask for

- **No `map`/`filter`/`reduce` for its own sake.** A comprehension or an
  iterator chain when it reads better, a `for` loop when that does. A `reduce`
  that needs decoding is worse than the loop.
- **No functional library or homemade abstraction**: no `fp-ts`, `Effect` or
  `returns`, no hand-written `Result` or `Option` where the language has none,
  no currying, no point-free style. A project already built on one keeps it.
- **No purity where the code is nothing but effects.** A handler that forwards
  a call has no core to extract; a layer that only passes through is noise.
- **No rewrite of code the change does not touch.** It applies to the code
  written or modified; converting the rest is a change of its own, on request.
