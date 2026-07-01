# L03 — Readable, Independent Tests

> **The 2 AM rule**: a test should be a self-contained note left by a careful colleague, not a treasure hunt across setup blocks — and it should pass or fail the same way whether it runs alone, last, or in a shuffled parallel batch.

**Tier:** Novice  ·  **Lesson handle:** Take a test file with shared mutable setup, make one test fully independent (fresh state, cleanup, no order dependency), inline the inputs that matter into the test body, then prove it passes alone and in isolation.

---

## Intuition

Imagine it is 2 AM and a CI pipeline has just gone red. You are not the author of the failing test. You open the file. The test body looks like this:

```
it('should reject the transfer', () => {
  expect(result).toBe(false);
});
```

That is the entire test body. Where did `result` come from? You scroll up. There is a `beforeEach` block. It calls a helper. The helper is in another file. That file imports a fixture JSON document. The fixture was last edited six months ago by someone who has since left the team. The value of `result` depends on the fixture, the helper, and the side-effects of two tests that ran before this one and happened to leave a module-level variable in just the right state.

You have just met the mystery guest. The name is from a pattern described by Gerard Meszaros in *xUnit Test Patterns*: test data that drives the outcome lives far away from the assertion, invisible at the point of reading. The test body is incomprehensible on its own.

Now imagine a different shape of problem. You run the suite in the default order: all green. You run it again with a flag that randomizes the order: three failures. You run the failing tests alone: also green. The tests only fail when another test runs first, leaves a database row around, and the second test collides with it. These tests are dominoes: knock the first one over in the right direction and the rest fall; line them up differently and they stand.

Both problems are violations of the same property: **independence**. A test that is independent passes or fails the same way alone, in any order, and in parallel. An independent test is also almost always a readable test, because the only way to make a test truly independent is to give it everything it needs locally.

These two properties — readability and independence — are not decorative. They are the precondition on which everything that follows in this ladder rests. You cannot trust a stub or a mock or a property test if the test containing it might be inheriting secret state from a neighbor. Fix this first, and the rest becomes possible.

---

## What's actually happening

### Readability: the test as a local story

A test is a story with three acts: arrange the world, act on the system, assert on the result. The reader should be able to understand the story by reading the acts in order, top to bottom, without leaving the page.

The key word is **salient**. Not every detail needs to be local — just the ones that are relevant to the behavior being tested. If a test is checking that a transfer fails when the source account has insufficient funds, the balance of the source account is salient and must be visible in the test body. The exact schema of the account model, the database driver version, the test framework import — none of that is salient, and readers understand it lives elsewhere.

The mistake is inverting this. Setup blocks tend to grow over time. A team starts with one sensible shared setup, then adds more fields to the object as new tests need them, then adds more objects as the suite expands, until eventually the shared setup is a dense blob of pre-arranged state that no single test fully needs. Each individual test body then becomes unreadable without holding the whole blob in your head simultaneously.

**The mystery guest pattern** is the concentrated form of this failure. The test body refers to a variable — `user`, `order`, `config` — that was constructed far away, perhaps in a `beforeEach`, perhaps by a helper, perhaps loaded from a JSON fixture file. The variable name is generic enough that it doesn't tell you what value it holds. To understand the test you have to chase the variable to its origin and reconstruct the state in your head. At 2 AM this is miserable. With ten levels of indirection it becomes impossible.

The cure is straightforward in principle and requires discipline in practice: **inline the inputs that matter.** If the balance is the point of the test, write the balance in the test. Do not abstract it into a shared setup object where it will hide.

```javascript
// Mystery guest: where does 'account' come from? What is its balance?
it('rejects transfers when balance is insufficient', () => {
  const result = transfer(account, 200);
  expect(result.ok).toBe(false);
});

// Salient value local: the 50 is the whole point
it('rejects transfers when balance is insufficient', () => {
  const account = buildAccount({ balance: 50 });
  const result = transfer(account, 200);
  expect(result.ok).toBe(false);
});
```

The second version is longer by one line and infinitely more readable. The number 50 and the number 200 together tell the whole story. You do not need to know anything else.

### The spectrum of shared vs. local setup

Readability does not mean "never share setup." It means "share only what is genuinely irrelevant to any individual test."

Think of setup as falling into two buckets:

**Scaffolding** — things every test in the file needs to do its job and which are genuinely the same for all of them. Starting a test server, opening a database connection, importing the module under test. This belongs in shared setup. No individual test cares which port the server is on; that is scaffolding.

**Salient inputs** — values that determine what the behavior under test does. The balance, the username, the boolean flag, the list of items. These belong in the test body, inline, at the point of use.

Over time, shared setup drifts. Scaffolding accumulates salient inputs as authors take shortcuts. The remedy is the same question asked in every code review: "Is this value in shared setup because every test needs exactly this value, or because the author found it convenient to put it here?" If the latter, inline it.

### Independence: a test that owns its world

A test is independent if its verdict does not depend on any other test having run before it. This means three things simultaneously:

1. **Alone**: the test passes when run in isolation, as the only test in the process.
2. **Any order**: the test passes first, last, or sandwiched between any pair of other tests.
3. **In parallel**: the test passes when multiple tests run at the same time in separate threads or processes.

These three conditions tighten progressively. A test can pass alone and in a specific order but fail in parallel if it touches shared mutable state without synchronization. A test can pass alone and in parallel but fail in a specific order if it depends on side effects from preceding tests. All three must hold for a test to be truly independent.

### The culprits of coupling

**Static caches and module-level variables.** A module that caches results at load time, or that stores state in a module-level variable, will bleed state between tests if any test modifies it. The module is loaded once, the variable persists across all tests in the process, and any test that writes to it changes the world for every subsequent test. This is the most common source of mysterious ordering flakes.

```python
# Module-level mutable default — a classic trap
_registry = {}

def register(name, handler):
    _registry[name] = handler

def get_handler(name):
    return _registry.get(name)
```

Any test that calls `register(...)` and does not clean up afterward leaves a row in `_registry` for every later test to collide with.

**Leftover database rows.** Integration tests that write to a database and do not clean up after themselves will leave rows that future tests may encounter, match, or count. A test that asserts `expect(users.count).toBe(1)` will fail when a previous test happened to insert a user and not delete it.

**Ambient singletons.** Application frameworks often provide a global registry — a service locator, a dependency injector, a plugin bus — that any code can read from or write to without passing it explicitly. Tests that modify the global registry without restoring it corrupt the environment for later tests.

**File system and environment variables.** A test that writes to a temp directory and does not clean up, or that sets `process.env.NODE_ENV` and does not restore it, leaves the process in a mutated state.

The pattern in all these cases is the same: **globally visible mutable state that outlives the test that created it.**

### The cure: fresh state per test, teardown what you create

The solution is equally consistent: every test starts from a known-good baseline and cleans up anything it creates before control returns to the framework.

**Fresh state per test** means that each test is responsible for constructing the state it needs. Not inheriting it from a previous test, not from a setup block that ran once for the whole file, but building it anew at the start of the test (or in a `beforeEach` that runs once per test, not once per file). This is slower than sharing state. It is also reliable.

**Teardown what you create** means that any external side effect a test produces — a database row, a file, a singleton registration, an environment variable — must be undone before the test ends. Most frameworks provide `afterEach` or `teardown` hooks for this. Some patterns make teardown automatic: wrapping an integration test in a database transaction and rolling it back at the end guarantees cleanup even if the test throws.

### The spectrum: hermetic vs. shared expensive fixture

Not all tests can or should be fully hermetic. The tradeoff is real.

A **hermetic test** controls its own world entirely. It builds all the state it needs, uses in-process fakes or stubs for external dependencies, and tears down completely. It is the most trustworthy kind of test, because its verdict is unambiguous. It is also sometimes the most expensive to write and run, because building realistic state from scratch is work.

A **shared expensive fixture** is a setup that is created once before a group of tests and shared across them — a pre-seeded database, a running test server, a pre-loaded cache. This is faster and sometimes necessary for tests that require genuinely expensive resources. The risk is that if any test in the group modifies the shared fixture, other tests see the mutation.

The practical rule is this: if all tests in the group treat the shared fixture as read-only, sharing is safe. The moment any test writes to the shared state, you must either make each test work on its own isolated copy (transactions, schemas, namespaces) or accept that the suite is fragile.

### Why this comes first

Rungs 4 through 10 of this ladder introduce increasingly sophisticated tools: doubles, contracts, fixtures, property tests. All of them are only trustworthy inside independent tests. A spy that records interactions is meaningless if a previous test modified the singleton the spy is attached to. A property test that generates a hundred inputs is useless if the first ten inputs leave behind state that makes the eleventh fail for a non-behavioral reason. 

Independence is not a nice-to-have. It is the ground on which everything else stands.

---

## The workflow (copy this)

Work through these steps whenever you inherit a test file with shared mutable setup, or whenever you notice that tests are order-dependent or fail in isolation.

**Step 1 — Run the failing test alone.**

Before changing anything, run the single test in isolation. If it fails when run alone but passes in the full suite, you have confirmed an order dependency: the test needs some other test to run before it. Note this.

```
# Jest
npx jest --testNamePattern "rejects transfers when balance is insufficient"

# pytest
pytest tests/test_transfer.py::test_rejects_transfer_when_balance_insufficient

# Go
go test -run TestTransfer_RejectsWhenBalanceInsufficient ./...
```

**Step 2 — Identify what the test body cannot see.**

Read the test body from top to bottom. Circle every variable and value that appears in the body but is not constructed there. Each circled item is a candidate mystery guest.

For each one, ask: "Is this value relevant to the behavior being tested?" If yes, it needs to be inline or obviously named near the test. If no, it is scaffolding and can stay in setup.

**Step 3 — Inline the salient inputs.**

For each variable that carries a value relevant to the test's behavior, bring it into the test body. Use the smallest possible construction: if you need an account with a specific balance, call a factory function with only the balance overridden and leave everything else at defaults.

```javascript
// Before: mystery guest
it('rejects overdraft', () => {
  expect(transfer(account, 200).ok).toBe(false);
});

// After: salient value inline
it('rejects overdraft', () => {
  const account = buildAccount({ balance: 50 });
  expect(transfer(account, 200).ok).toBe(false);
});
```

**Step 4 — Give the test its own fresh state.**

If the test depends on database state, file system state, a singleton, or any shared mutable resource, replace that dependency with one of:

- A fresh instance created in the test (or in a `beforeEach` that runs per-test, not per-file).
- An in-memory fake that is created fresh for each test.
- A transaction that is rolled back at test end.
- A temporary directory or namespace scoped to the test.

**Step 5 — Clean up explicitly.**

Add teardown for anything the test creates externally. Use the framework's `afterEach` or `teardown` mechanism. If the teardown could itself fail or throw, write it defensively. Consider patterns that make cleanup automatic (wrapping in a transaction, using a resource manager or context manager).

**Step 6 — Run the test alone to confirm it passes.**

Re-run the single test in isolation. It must pass. If it does not, there is still a dependency you have not found.

**Step 7 — Run the suite shuffled or in parallel to flush remaining order-dependence.**

Most test frameworks offer a way to randomize test order or run in parallel. Use one:

```
# Jest parallel (default for many configs)
npx jest --runInBand=false

# pytest-randomly plugin
pytest --randomly-seed=random

# Go -shuffle
go test -shuffle=on ./...
```

A suite that passes with a fixed order and fails with a random order contains at least one order-dependent test. Find it by bisection: narrow the set of tests that must run before the failure until you find the dependency.

---

## Produce the artifact

The artifact for this rung is two things: an **independence checklist** and a **before/after pair** showing a mystery-guest test converted to a readable, independent one.

### Independence checklist

Copy this and fill it out for the test you are converting.

```
INDEPENDENCE CHECKLIST
======================

Test: [name the test]
File: [path]

[ ] RUNS ALONE
    Command used: _______________
    Result: PASS / FAIL
    If FAIL: notes on what is missing: _______________

[ ] SALIENT INPUTS INLINE
    Variables in test body that came from setup or helpers:
      - _______________ → salient? YES / NO → action: inline / keep / rename
      - _______________ → salient? YES / NO → action: inline / keep / rename
      - _______________ → salient? YES / NO → action: inline / keep / rename

[ ] FRESH STATE
    Shared mutable resources this test touches:
      - _______________ → cure: fresh-per-test / transaction / fake / namespace
      - _______________ → cure: fresh-per-test / transaction / fake / namespace

[ ] CLEANUP
    External side effects this test creates:
      - _______________ → cleanup in: afterEach / teardown / transaction rollback
      - _______________ → cleanup in: afterEach / teardown / transaction rollback

[ ] PASSES SHUFFLED / PARALLEL
    Command used: _______________
    Result: PASS / FAIL
    If FAIL: order-dependency notes: _______________
```

### Before/after

```javascript
// ─── BEFORE ───────────────────────────────────────────────────
// setup.js (loaded by beforeAll)
//   account = { id: 'acc-1', owner: 'alice', balance: 50, frozen: false }
//   recipient = { id: 'acc-2', owner: 'bob', balance: 0, frozen: false }
//   service = new TransferService(db)

describe('TransferService', () => {
  it('should reject the transfer', () => {
    // 'account' and 'recipient' live in setup.js — mystery guests.
    // The reader cannot tell what balance or frozen state they have.
    // If a prior test modifies account.balance, this test breaks silently.
    const result = service.transfer(account.id, recipient.id, 200);
    expect(result.ok).toBe(false);
  });
});


// ─── AFTER ────────────────────────────────────────────────────
describe('TransferService', () => {
  let db;

  beforeEach(() => {
    // Fresh in-memory database per test — no leftover rows.
    db = new InMemoryDatabase();
  });

  afterEach(() => {
    db.reset(); // explicit, even though InMemoryDatabase is ephemeral — documents intent
  });

  it('rejects a transfer when the source account has insufficient funds', () => {
    // Salient values (50, 200) are inline and visible.
    // The other fields (id, owner, frozen) are default — not relevant here.
    const source = db.createAccount({ balance: 50 });
    const destination = db.createAccount({ balance: 0 });
    const service = new TransferService(db);

    const result = service.transfer(source.id, destination.id, 200);

    expect(result.ok).toBe(false);
    expect(result.error).toBe('insufficient_funds');
  });
});
// This test passes alone, in any order, and in parallel.
// The reader sees the 50 and 200 immediately; the diagnosis is instant.
```

---

## Pitfalls

**Pitfall 1: Order dependence — "it works when I run everything"**

The tell: the test passes in the default suite run but fails when run alone, fails in a different order, or fails with `--runInBand=false` or a random seed. The CI machine runs tests in a different order than your laptop and the suite intermittently fails without anyone understanding why.

Fix: Run the failing test alone first. If it fails alone, the test has an unmet dependency — it needs state created by another test. Find the dependency, move the setup into the test itself (or a per-test `beforeEach`), and clean up in `afterEach`. If it passes alone but fails in some orders, there is a test that writes shared mutable state and does not clean up. Use a shuffled run to bisect: keep halving the set of tests that precede the failure until you find the culprit.

**Pitfall 2: Shared mutable fixture — "I'll just put it in beforeAll"**

The tell: a `beforeAll` or `setUpClass` block that creates objects, seeds a database, or populates a cache, and individual tests write back to that shared state (e.g., calling methods that mutate the shared object, inserting additional rows, modifying config). Some tests pass in isolation but fail when they run after a test that left the shared state in a different condition.

Fix: Downgrade `beforeAll` to `beforeEach` for state that tests can modify. Or make the shared state read-only and document that constraint. Or use transactions (create in `beforeEach`, roll back in `afterEach`) so each test gets a clean slate even when the setup is expensive. Resist the urge to share mutable state just to save a few milliseconds of setup time — the debugging cost of one order-dependent flake exceeds years of setup savings.

**Pitfall 3: No cleanup — "it works on my machine"**

The tell: the suite passes locally on the first run and fails on the second run, or passes in CI on the first build and fails on subsequent builds that reuse the same environment. Leftover database rows, files, environment variable mutations, or registered singletons accumulate between runs.

Fix: Every test that creates an external side effect must clean it up. Use `afterEach` unconditionally (not only on success). For database tests, wrap in a transaction and roll it back — this is automatic cleanup that works even if the test throws. For file system tests, use a dedicated temp directory created fresh per test and deleted in teardown. For environment variables, save the original value before the test and restore it after.

**Pitfall 4: Mystery guest — "you'd know if you read the setup"**

The tell: someone reviewing the test says "where does `account` come from?" and the answer requires opening another file, scrolling to a different describe block, or reading a JSON fixture that was never intended to be the authoritative definition of this test's input.

Fix: Identify which values in the shared setup are actually salient to this specific test. Bring them inline. Use a factory or builder function so you only specify the one or two fields that matter — `buildAccount({ balance: 50 })` — and let everything else default. After inlining, re-read the test from top to bottom and ask: "Could someone understand this without scrolling?" If the answer is yes, you are done.

**Pitfall 5: Over-DRY setup that hides intent**

The tell: someone extracted a helper function to build the test scenario in an attempt to reduce duplication, but the helper is called with no arguments or with boolean flags (`buildTransferScenario(true, false, 'rejected')`) that give no hint of what they control. The test body is short but now the scenario is as opaque as a mystery guest.

Fix: Helpers are fine; opaque helpers are not. Name the helper after the scenario, not after what it builds (`buildScenarioWhereSourceHasInsufficientFunds()`). Or use a keyword-argument factory and accept slight repetition: `buildAccount({ balance: 50 })` in each test that cares about balance is more readable than `buildOverdrawnAccount()` where the reader must look up what "overdrawn" means in this context. Duplication at the level of variable names is not the same as duplication at the level of logic — a little name repetition is fine.

**Pitfall 6: Relying on test discovery order**

The tell: the test suite has a test named `'step 1 — create user'` and another named `'step 2 — verify user appears in list'`. The intent is that they run in order and share state. Some frameworks will honor alphabetical or file order; others will not. A parallel runner will almost certainly not.

Fix: Tests are not scripts. Do not write a test that depends on a previous test having completed successfully. If you are testing a workflow that requires multiple steps, either test the entire workflow in a single test (arrange all the preconditions, act through all the steps, assert on the final result) or use a fixture to pre-arrange the starting state of each step independently. The former is simpler and usually correct for workflow tests.

---

## Terms used

- **Mystery guest**: A test whose driving data lives far away in distant setup, making the test body incomprehensible on its own. The reader cannot understand the test without chasing the variable to its origin in another block or file.

- **Test independence**: The property that a test passes or fails the same way alone, in any order, and in parallel, regardless of what other tests have done.

- **Order dependence**: A latent flake where a test only passes if certain other tests ran before it. Exposed by reordering, running in parallel, or running the test in isolation.

- **Shared mutable state**: State — a static cache, module-level variable, leftover database row, ambient singleton — that is visible to and modifiable by more than one test, and that leaks between tests if not cleaned up.

- **Setup / teardown**: Code that establishes fresh state before a test (`beforeEach`, `setUp`) and cleans up what the test created afterward (`afterEach`, `tearDown`), keeping tests hermetic.

- **Hermetic test**: A test that controls its own world entirely — builds what it needs, uses in-process fakes for external dependencies, and tears down completely. Its verdict is unambiguous because it has no external dependencies that can drift.

- **Salient override**: The single field or value a test changes from a sensible default — which also doubles as the test's statement of what it is actually testing.

- **Arrange-Act-Assert (AAA)**: The three-phase shape of a test — set up the situation (arrange), perform the one behavior under test (act), then assert on an observable result. Readability requires this structure to be legible top-to-bottom.

- **Flaky test**: A test that sometimes passes and sometimes fails without a behavioral change in the code under test. Order-dependence and shared mutable state are among the most common causes.

- **Factory**: A function that builds a valid object with sensible defaults so a test gets a working object without specifying every field. Lets the test inline only the salient values.

- **Valid-by-default**: A factory or builder design where the produced object is already in a valid, ordinary state. Tests only specify the fields that are actually relevant to their behavior.

- **Test double**: A stand-in for a real collaborator used in a test. The family includes dummies, stubs, fakes, spies, and mocks. Introduced in Rung 4; doubles are only trustworthy inside independent tests.

---

## Going deeper

**Read:**

- Gerard Meszaros, *xUnit Test Patterns* — the canonical naming of the mystery guest, the shared fixture, and the many other test smells. Chapters on test readability and independence are directly applicable regardless of language.
- Jay Fields, *Working Effectively with Unit Tests* — a practical guide to restructuring test suites toward readability, including a thorough treatment of the inline setup vs. shared setup tradeoff.

**Practice:**

1. Pick a test file in a project you know. Run the suite shuffled (most frameworks have a flag for this). If anything breaks, you have found a real order dependency — work through the independence checklist to fix it.
2. Open a test file and circle every variable in test bodies that comes from a `beforeEach` or a helper file. Classify each as scaffolding (irrelevant to any specific test) or salient (relevant to at least one test's behavior). Inline the salient ones.
3. Find a test that touches a real database, file system, or environment variable. Write a version of the same test that does not — using a fresh in-memory fake or a transaction rollback. Compare the before and after for speed and readability.

**Bridge to Rung 4 — The Family of Test Doubles:**

Once a test is independent — reading cleanly top-to-bottom and passing alone and in any order — you can start reaching for doubles with confidence. A **test double** replaces a real collaborator with a controlled stand-in so you can feed the test specific inputs (a stub) or verify a specific interaction happened (a mock). But a double is only as trustworthy as the test it lives in. If the test has a mystery guest, you cannot tell whether a stub is being fed because of the behavior under test or because of an inherited value from setup. If the test has a shared mutable singleton, a spy's recorded calls may reflect interactions from a previous test. Independence is what makes doubles meaningful. Rung 4 names the five members of the doubles family — dummy, stub, fake, spy, mock — and gives you the vocabulary to reach for exactly the right one.
