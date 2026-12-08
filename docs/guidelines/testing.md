# Testing

The authority on which tests to write and keep, whether a person or an agent
writes them.

Where the repository has no test runner, or its agents file says not to add
tests, don't add any: prove the change by running it, and say how in the PR.

## The bar

A test earns its place if it would fail on a realistic bug and still pass after
a refactor that keeps the behaviour. That's the bar
[`docs/README.md` § Checked conventions](../README.md#checked-conventions) sets
for a check: if a test can fail only on something the diff already shows, it is
a
[change detector](https://testing.googleblog.com/2015/01/testing-on-toilet-change-detector-tests.html).
A change detector catches something only when a person notices the expected
value change, and an agent changes it in the same turn as the code.

## Test behaviour through the public interface

- Assert outcomes: the value returned, the output rendered, the state left
  behind, the request that reached a boundary. Assert which internals were
  called only when the call count or order is itself the requirement.
- Reach the code the way its callers do. Don't export a private helper to test
  it; test the function that uses it.
- Find UI the way a user does: by role, then label, then text, with a test ID
  last
  ([Testing Library's priority](https://testing-library.com/docs/queries/about/#priority)).
  Class names and DOM structure change on refactors that users never see.
- Mock only what you don't own and can't run: the network, the clock,
  randomness, a paid API. Prefer the real implementation, then a fake, then a
  stub, and intercept at the boundary (MSW, a local server) rather than mocking
  the client module. Never mock the unit under test.

## What not to write

- **A copy of the code.** A test that repeats a constant, a copy string, a
  config value, a list of exports or the shape of an object literal fails only
  when someone edits that value on purpose. Test the code that reads the value
  instead.
- **A large or generated snapshot.** Nobody reviews it, and the fix for red is
  to regenerate it. A small inline snapshot of a format that is the contract is
  fine.
- **A self-comparison.** An expected value built with the same helper, data or
  import the code uses moves with the code. Write expected values as literals,
  worked out independently.
- **A mock echo.** Stubbing a dependency to return `x` and asserting that `x`
  came back tests the stub.
- **The framework's behaviour.** React renders, Zod validates and the router
  routes without your help. Test what your code does with them.
- **A count instead of a name.** Asserting that as many items rendered as there
  are combinations still passes when one input is ignored, since the duplicates
  still render. Name the expected set, or check that distinct inputs give
  distinct outputs.
- **An assertion that can't fail.** An `expect` inside an `if`, a test with no
  assertion, or a matcher too loose to tell right from wrong: `toBeDefined()`,
  `toBeTruthy()`, a length above zero, `toHaveClass` where the order of classes
  is what's under test.

## Prove each test

- **Watch it fail.** Break the code a new test guards (delete the line, revert
  the fix, swap the import), see it go red for the reason it exists, then
  restore. A test that has never been red is a claim, not a check.
- **Fix a bug test-first.** Where the repository has tests, write the one that
  reproduces the bug, see it fail on the current code, then fix.
- **Name every source of the value.** A correct assertion proves nothing when
  something besides the code under test supplies the value: a default, an
  initial state, the fixture's own content, a browser's built-in styles, an
  element's implicit role. Probe with a case where the code under test is the
  only possible source.
- **Check the prose too.** A comment or PR line saying what a test catches is a
  claim. Construct the case, run the suite, and keep only the sentence the
  result supports.

## When a test goes red

A red test means the code or the test's expectation is wrong; decide which
before you touch either. If the requirement changed, change the expected value
and say why in the PR. Otherwise fix the code, or, if you think the test was
wrong all along, say so to whoever owns the change and leave it red. Never skip,
focus, comment out, delete or loosen a test, special-case its input, or
regenerate its snapshot to turn the run green.

## How many, and how to write them

A test count is not progress, and coverage says which lines ran, not whether
anything checked them. Where a module's logic carries real risk, measure its
suite with a mutation tool such as [Stryker](https://stryker-mutator.io/docs/)
and read the mutants that survive. Prefer a few tests at the seam where real use
happens, such as a component rendered with its real children or a handler called
with a real request, over many that each pin one internal call. Keep each test
readable alone: literal inputs and expected values, no logic, shared setup only
where it hides noise rather than meaning
([_Software Engineering at Google_, ch. 12](https://abseil.io/resources/swe-book/html/ch12.html)).
Name a test for the behaviour it pins, such as "rejects an expired token", not
for the function it calls.
