---
name: test-conventions
description: >-
  Writing tests in any language: one behaviour per test, given/when/then, a
  name that states the scenario.
  TRIGGER when: writing, editing or reviewing a test (`#[test]`,
  `#[tokio::test]`, `#[sqlx::test]`, `def test_*`, `it(`/`test(` in
  `*.test.ts(x)`/`*.spec.ts(x)`, files under `tests/` or `__tests__/`); adding
  a test helper, fixture or builder; about to test a shell script or a CI
  definition; user asks how to structure or name a test, or about
  given/when/then or arrange/act/assert.
  SKIP when: test infrastructure only (runner config, coverage, database
  setup), which the language skills and `ci-conventions` cover.
---

# Test conventions

Applies to every language and test runner. The language skills give the
mechanics — `mockall` in `rust-conventions`, `#[sqlx::test]` in
`rust-build-conventions`, pytest in `python-conventions`, Vitest and React
Testing Library in `frontend-conventions`. This skill gives a test its shape.

## No committed test for shell or CI

**A shell script or a CI definition never gets a test in the repository**: no
`bats` or `shunit2` suite, no `tests/*.sh`, and no test in another language
that runs the script or asserts on a workflow file's content. Such a test
mostly fakes the programs the script drives or restates the YAML, so it breaks
on edits that break nothing.

- **Check the change by running it**: the script on real or sample input, its
  `--dry-run`, the pipeline on the pull request. Any harness that takes stays
  outside the repository, and what was checked goes in the pull request.
- **Linters stay**: `shellcheck` on scripts (`pre-commit-conventions`), the
  platform's linter on pipelines. They are not tests.
- **Logic that needs a test suite has outgrown shell**: move it to the
  project's language and test it there.

CI still runs the tests of everything else (`ci-conventions`).

## One behaviour, three steps

A test checks one behaviour, in three steps a reader tells apart at a glance:

- **given** — the starting state: inputs, collaborators, mocks, the clock.
- **when** — the one action under test, ideally a single line that binds its
  outcome (`let result = …`, `result = …`).
- **then** — the checks on that outcome.

There is exactly one `when`. A test that acts, checks, acts again and checks
again is two tests, and the second one's given is the state the first action
left behind. Split that way, a failure names the behaviour that broke instead
of "something halfway through `test_checkout_flow`", and the test suite reads
as a list of what the code does.

Several assertions in the then are fine when they check the same outcome: the
status and the body of one response, the fields of one returned record.
Assertions on unrelated outcomes are unrelated behaviours: split them.

A test with nothing to set up — a pure function called on a literal — has no
given; it is a when and a then.

## Blank lines mark the steps

One blank line between given and when, one between when and then, and
nothing else: no blank line inside a step, and no `// given`, `# when` or
`// then` comment. The blank lines and the lone `when` line already show the
structure; a `// when` above the only call in the test paraphrases it.

```rust
#[tokio::test]
async fn refuses_to_charge_an_empty_cart() {
    let mut payments = MockPayments::new();
    payments.expect_charge().never();
    let checkout = Checkout::new(payments);

    let result = checkout.run(&Cart::default()).await;

    assert_eq!(result, Err(CheckoutError::EmptyCart));
}
```

```python
def test_rejects_an_expired_token() -> None:
    clock = FixedClock(datetime(2026, 1, 2, tzinfo=UTC))
    token = Token.signed_until(datetime(2026, 1, 1, tzinfo=UTC))

    result = verify(token, clock)

    assert result == VerifyResult.EXPIRED
```

```tsx
describe("LoginForm", () => {
  it("shows an error when the password is empty", async () => {
    const user = userEvent.setup();
    render(<LoginForm onSubmit={vi.fn()} />);

    await user.click(screen.getByRole("button", { name: "Sign in" }));

    expect(screen.getByRole("alert")).toHaveTextContent("Password required");
  });
});
```

With React Testing Library, the `when` is the user interaction; the `render`
belongs to the given.

## A step that grows gets a name

A given that runs past a handful of lines, or that repeats across tests,
moves into a named helper: a pytest fixture, a function or builder in the
Rust `mod tests`, a factory in the test file. Its name says the state it
builds — `expired_token`, `cart_with(items)`, `renderSignedIn()` — so the
test keeps three short blocks and still reads as the scenario. A then that
checks the same shape in many tests gets an `assert_*` helper the same way.

A step long enough to want a blank line or a comment inside it is the signal:
extract, don't annotate.

Helpers follow the rule of three like any other code: a setup two tests share
stays inline in both, and is extracted at the third. No builder for a struct
a single test constructs.

## Where the steps fold

Some tools merge two steps. The layout bends; one action per test does not.

- **Expected errors.** `pytest.raises` wraps the when and is the then:
  `with pytest.raises(TokenExpired): verify(token, clock)`. Vitest does the
  same with `await expect(promise).rejects.toThrow(TokenExpired)`. In Rust,
  bind the result and match it in the then —
  `assert!(matches!(result, Err(VerifyError::Expired)))` — rather than
  `#[should_panic]`, which passes on any panic anywhere in the test,
  including one in the given.
- **Call expectations.** `mockall`'s `.times(1)` or `.never()`, a
  `pytest_httpx` mock that fails on an unexpected request: they are declared
  in the given and checked when the mock drops or the test ends, so they are
  part of the then written where the tool wants them. Prefer an assertion on
  the result when the result shows the behaviour; expect a call when the
  behaviour *is* the call, or its absence (`python-async-conventions` has the
  case).
- **Parametrised tests.** `pytest.mark.parametrize`, Vitest's `it.each`, a
  Rust table of cases iterated in one test: fine when every case is the same
  behaviour on different data, and the parameters are the given. In the Rust
  loop, every assertion carries the case in its message, or a failure does
  not say which row broke. Cases expecting different behaviours are different
  tests.

## Names state the scenario

A test's name says the condition and the expected outcome, as a phrase:
`refuses_to_charge_an_empty_cart`, `test_rejects_an_expired_token`,
`it("shows an error when the password is empty")`. The subject under test is
given by the enclosing scope — the `mod tests` beside the code, the test
file, the `describe` block — so the name does not repeat it.

A failing test's name is the first line of the bug report:
`refuses_to_charge_an_empty_cart ... FAILED` says what broke before anyone
opens the file. So never `test_checkout`, `test_1` or `it("works")`, and not
the literal `given_empty_cart_when_checkout_then_refused` form either, which
spells the structure out instead of the behaviour.

## What this does not ask for

- **No BDD framework.** Given/when/then is the shape of a plain test in the
  project's own runner: no Gherkin `.feature` files, Cucumber, `pytest-bdd`,
  `behave` or `cucumber-rs`. They add a step-definition layer between the
  reader and the code under test, and a second place for a test to break.
- **No step comments**, even in a long test; see
  [A step that grows gets a name](#a-step-that-grows-gets-a-name).
- **No rewrite of tests the change does not touch.** A test you write or edit
  takes this shape; a whole file restructured in an unrelated pull request
  buries the change it carries.
