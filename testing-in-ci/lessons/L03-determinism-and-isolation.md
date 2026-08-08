# Lesson 3 — A Suite That Earns Its Place in CI: Determinism and Isolation

> **The recipe that only works in your kitchen**: a test that passes locally but fails in CI has a hidden dependence on ambient conditions you never wrote down — and the fix is making those conditions explicit.

**Tier:** Novice  ·  **Lesson handle:** An isolation audit of one suite: at least two tests shown to depend on order, time, randomness, network, or shared state — the dependence demonstrated — and a fix for each that removes the nondeterminism.

---

## Intuition

Imagine you have a signature dish — a sauce your family has eaten for decades. You make it perfectly every time. You write down the recipe and hand it to a friend. They follow it word for word in their kitchen and it comes out wrong. Not slightly off. Actually wrong.

After some back-and-forth you discover the issue: your recipe says "bring to a simmer," and at your altitude that happens at a noticeably different temperature than at theirs. Your recipe also says "a pinch of salt," which turns out to mean different things to different hands. And it assumes the pan is already seasoned from years of use, which their brand-new pan is not. None of these things felt like instructions because they were always just true in your kitchen. They were ambient conditions, invisible because they never varied.

This is exactly what a locally-passing-but-CI-failing test suite looks like from the inside. The tests are technically correct. They assert real things. They are not wrong in any way you can see when you run them. The problem is that they depend on ambient conditions that happen to be true on your machine — conditions you never wrote down as requirements because they were always just there.

Your machine probably has your timezone baked in. It has the network. It has a real database that was seeded three months ago and has accumulated state from every test run since. It has module-level globals that were initialized once at process startup and never reset. It probably runs tests in a consistent alphabetical or insertion order. All of these things are invisible to you. All of them are missing on the CI runner.

The CI runner is a stranger's kitchen at a random altitude with a brand-new pan and no ambient conditions you can assume. The recipe — your test — has to be complete. It has to bring everything it needs with it, and it has to leave the kitchen exactly as clean as it found it. That is what isolation means. And the sauce has to come out the same every time regardless of altitude, pan seasoning, or the other dishes the stranger cooked that morning. That is what determinism means.

These two properties are the foundation of a trustworthy build. Everything that comes later in this ladder — parallelism, sharding, test selection, flake detection — either requires them or collapses without them. Getting here is not glamorous work, but no other rung is harder to do correctly once this rung is skipped.

---

## What's actually happening

### The culprit families

There are five distinct families of hidden dependence that explain nearly every "passes locally, fails in CI" situation. They are worth knowing by name because you will encounter all of them, and because the fix for each is different.

**Wall-clock time and timezone.**
Some tests compare dates. Some tests check that a timestamp is "recent." Some tests check that a generated filename contains today's date. Some tests check that a scheduled job ran "at the right hour." All of these fail in ways that look intermittent — they fail on date boundaries (a test written at 11:58 PM that takes two seconds to run suddenly starts failing at midnight), they fail when the CI runner's clock is in a different timezone than your development machine, and they fail when the CI runner's clock drifts slightly.

The wall-clock is not a test input. It is an ambient condition. A test that reads the real current time is a test that depends on when it runs, not just on what it runs. That test is nondeterministic by construction.

**Real network access.**
CI runners are frequently sandboxed. They either have no external network, or they have an unreliable one, or they have a reliable one but the service being called has rate limits that bite you when ten engineers push simultaneously. A test that makes a real HTTP call to a real external API depends on network availability, service uptime, latency, and rate-limit state — none of which are properties of your code, and none of which you control.

Even when the network is available, real network calls slow tests down substantially. A single real HTTP roundtrip that takes two hundred milliseconds is fast for production but catastrophic in a suite of ten thousand tests. Network calls in tests are almost always a sign that the test is testing at the wrong level, or that the test was written in a hurry without thinking about what it actually needs to verify.

**Leaked shared state and order dependence.**
This is the sharpest diagnostic and the most commonly missed culprit. Consider a test suite where test A inserts a row into a database, test B queries all rows and asserts there is exactly one, and test C deletes all rows. If they run in that order everything is fine. If they run in the order B, A, C then test B fails because there are zero rows. If they run A, B, A, C then test B fails because there are two rows.

```javascript
test("insert user", () => {
  db.users.insert({ id: 1, name: "Alice" });
}); // no teardown — leaves the row behind

test("count is exactly one", () => {
  expect(db.users.count()).toBe(1); // passes only if the test above ran first
});
```

None of these three tests is individually wrong. They each do something reasonable. The problem is that they share the same database and none of them cleans up after themselves. Test B does not set up the world it needs. It depends on test A having run first. Test A does not clean up the world it created. It depends on test C running eventually.

This kind of suite feels fine during normal development because the tests always run in the same order — the order they were written, the order they appear in the file. The dependence is invisible until you run them in a different order (which you rarely do deliberately) or until two tests that used to be sequential start running in parallel (which the suite cannot handle).

**Unseeded randomness.**
Some tests use random data for test inputs — either explicitly via a random number generator, or implicitly via a library that generates random IDs or random graph structures. This is sometimes deliberate (property-based testing) and sometimes accidental (a fixture factory that generates random UUIDs). When the randomness is not seeded to a fixed value, the test input changes on every run. Most of the time this is harmless. Occasionally, the random input hits an edge case and the test fails. From the outside, this looks like a flaky test. From the inside, it is a test with an uncontrolled input.

The fix is not to stop using random data — random inputs are genuinely valuable for finding edge cases. The fix is to seed the random number generator to a fixed value at the start of each test run, so that you can reproduce any failure by running again with the same seed.

**Module-level mutable state.**
In many languages and test frameworks, the module (or file, or class) is loaded once per test process. Any state initialized at the module level — a global cache, a connection pool, a feature flag map, a configuration object — is shared across every test that runs in that process. If one test modifies that state and does not restore it, every subsequent test in the process runs in a slightly different world than it expected.

This is particularly insidious because the state modification is often a side effect of a test that is testing something completely unrelated. A test that verifies error handling might modify a global error-reporting flag. A test that checks caching behavior might populate a global cache. A test that exercises a configuration override might leave that override in place for everything that runs after it.

### The sharpest diagnostic: run order

The fastest way to detect isolation defects in an existing suite is to vary the run order. Most test frameworks run tests in a consistent order by default. That consistency is actually hiding your problems — it means the suite has never had to be correct, only consistent.

If you run your suite in reverse order and it fails, you have an order-dependent test. If you run it shuffled randomly and it fails sometimes, you have an order-dependent test. If a test passes when you run it alone but fails when you run the full suite, that test is passing because of something a prior test set up — it has no setup of its own. If a test passes when you run the full suite but fails when you run it alone, that test is contaminating something that a later test depends on.

A test that only passes in a specific order is already broken, even if it is currently green. The pass rate of one hundred percent is a lie. It will fail the moment someone adds a new test before it, the moment someone runs a single test in isolation to debug something, and the moment you introduce parallelism. The suite has been tolerating the defect, not catching it.

### Isolation: set up your world, tear down your mess

The cure for all of these problems has the same shape: each test must set up exactly the world it needs at the start, and clean up exactly what it created at the end. No test should assume anything about the world that was not set up in that test's setup phase. No test should leave anything behind that could affect another test.

This is what isolation means in practice. It is not about running tests in separate processes (though that is one technique for achieving it). It is about the design of each test's relationship to shared resources. A properly isolated test:

- Creates its own database schema or seeds its own rows, and deletes them in teardown.
- Creates its own temp files in a unique directory, and deletes the directory in teardown.
- Starts any mocked services it needs, and stops them in teardown.
- Configures any module-level state it needs, and restores it in teardown.
- Opens any connections it needs, and closes them in teardown.

The aspirational version of this is the hermetic test: a test whose result depends only on its own explicit inputs and nothing else. No external services. No file system state from other tests. No module globals set by other tests. No dependence on run order. A hermetic test can be taken out of its suite and run alone on any machine and produce the same result.

Most real-world tests are not fully hermetic — they genuinely need a database, or they genuinely need to write a file. The goal is not perfect hermeticity but rather that every dependence is explicit and managed. If the test needs a database, it creates and owns a schema. If it needs a file, it creates and owns a temp directory. The shared resource is still there; what changes is the ownership model.

### Determinism: control your nondeterminism

Isolation addresses the "your test sees another test's mess" problem. Determinism addresses the "your test sees the real world's nondeterminism" problem. These are related but distinct.

A fully isolated test can still be nondeterministic if it reads the real clock, calls the real network, or uses an unseeded random number generator. The fix for each is the same pattern: replace the uncontrolled source of nondeterminism with a controlled one.

For time, the standard technique is fake timers or clock control — most modern test frameworks let you replace the real clock with a controllable one. Your test sets the clock to a specific timestamp before running, and the code under test sees a consistent time regardless of when the test actually runs. Date boundary failures become impossible.

For the network, the standard technique is mocking or stubbing — replace the real HTTP client with a fake one that returns a canned response. The test specifies exactly what the "network" returns, and the code under test is tested on how it handles that response. The real network is never touched.

For randomness, the fix is a fixed seed. Before any test that involves randomness, seed the random number generator to a fixed value. Document the seed in the test, so that a future failure can be reproduced by running with that seed.

### Why this rung matters disproportionately

Isolation defects are the only class of CI problem that gets strictly worse as you add infrastructure. Every technique higher on this ladder amplifies them.

Parallelism means tests that used to run sequentially now run simultaneously. An isolation defect that was hidden by consistent ordering — test A always ran before test B — is now a data race. Two tests are writing to the same database row at the same time. The failure rate goes up and the pattern becomes harder to read, because the interleaving is different every run.

Sharding means tests that used to run in the same process now run in different processes on different machines. Module-level state that one test modified is no longer visible to another test on a different machine — which sounds like a fix but is actually just a different manifestation of the problem. Tests that depended on implicit ordering across the suite now fail because the shards run in arbitrary order.

Test selection means you run subsets of the suite rather than the whole thing. A test that depends on another test having run first will fail when selection chooses it but not its implicit dependency.

None of these techniques introduce isolation defects. They reveal defects that were already there, latent, waiting. Getting isolation right now is not just good practice — it is the pre-condition for every higher rung being usable.

---

## The workflow (copy this)

The isolation audit is a structured procedure. Work through these steps against one suite, one file at a time.

1. **Run the suite in reverse order.** Most frameworks have a flag for this. If any test fails that passed in forward order, you have an order-dependent test. Note which test failed and which test it was depending on.

2. **Run the suite shuffled.** Most frameworks have a random-order flag. Run it five times. If any failure pattern emerges — a test failing sometimes but not always — you have an order-dependent test. Note the seed value that triggered the failure; you will need it to reproduce.

3. **Run each failing test alone.** Isolate the test that failed in the shuffled run. Run it in isolation. If it passes alone, it was passing because of something another test set up. That is a setup-leak in the earlier test or a missing setup in this test. If it fails alone, something in the full-suite run was fixing a defect that the test has on its own — that is a different kind of contamination.

4. **Grep for real-time access.** Search the test file for calls to the real clock: `new Date()`, `Date.now()`, `datetime.now()`, `time.time()`, or any equivalent in your language. Each occurrence is a candidate wall-clock dependence. Check whether the result is used in an assertion. If it is, this test will fail on date boundaries or timezone differences.

5. **Grep for real network access.** Search for any HTTP client calls, any `fetch`, `axios`, `requests.get`, or equivalent that does not go to localhost or a mock. Each occurrence is a real network call. Check whether it is gated by any environment variable that a CI runner might not have set.

6. **Grep for global mutable state.** Search for module-level variables that are mutated inside tests. In JavaScript look for `let` at module scope. In Python look for module-level dictionaries being `.update()`d or lists being `.append()`d inside test functions. In Java look for `static` fields being set inside test methods.

7. **Check teardown completeness.** For every `beforeEach` / `setUp` that inserts database rows, opens a file, or starts a server, verify there is a corresponding `afterEach` / `tearDown` that removes the rows, closes the file, and stops the server. A setup without a corresponding teardown is a leak.

8. **Fix each defect found.** For order dependence: add explicit setup to the dependent test so it no longer needs another test to run first. For wall-clock dependence: introduce clock control. For network access: introduce a mock. For global state: add a teardown that restores the original value. For missing teardown: add it.

9. **Re-run shuffled five times after each fix.** Do not move on until the shuffled run is clean.

10. **Document each fix.** Write one sentence per fix explaining what the dependence was and what you did to remove it. This is your audit artifact.

---

## Produce the artifact

The isolation audit produces a structured record. Use this template:

```
ISOLATION AUDIT — [Suite name] — [Date]
Auditor: [name]
Framework: [test framework + language]

---

AUDIT FINDING 1

Test: [test name / file:line]
Defect type: [ ] Order dependence  [ ] Wall-clock  [ ] Network  [ ] Shared state  [ ] Randomness

Demonstrated by:
  Command run: [exact command that surfaces the defect, e.g., "run with --random-seed 42"]
  Expected: [what you expected]
  Actual: [what happened]

Root cause:
  [One sentence: what ambient condition the test depends on, e.g.,
   "Test B queries all DB rows and asserts exactly one, but relies on Test A
   having inserted that row — no setup in Test B itself."]

Fix applied:
  [One sentence: what you changed, e.g.,
   "Added beforeEach in Test B to insert the expected row;
    added afterEach to delete all rows."]

Verified: [ ] Shuffled run x5 clean after fix

---

AUDIT FINDING 2

Test: [test name / file:line]
Defect type: [ ] Order dependence  [ ] Wall-clock  [ ] Network  [ ] Shared state  [ ] Randomness

Demonstrated by:
  Command run:
  Expected:
  Actual:

Root cause:

Fix applied:

Verified: [ ] Shuffled run x5 clean after fix

---

SUMMARY
Total findings: [N]
  Order dependence: [N]
  Wall-clock: [N]
  Network: [N]
  Shared state: [N]
  Randomness: [N]

Suite run-order stable: [ ] Yes — shuffled x5, all green
All findings fixed: [ ] Yes  [ ] Deferred (list below)
Deferred findings: [list any not yet fixed with reason]
```

Complete at least two findings to call the audit done. The purpose is not to achieve a perfect score on the first pass — it is to prove you know how to find and fix a real dependence. Two real findings, demonstrated and fixed, is worth more than twenty theoretical categories listed.

---

## Pitfalls

**Pitfall 1: Sharing a database without resetting between tests.**
The tell: your test suite has a database, tests insert rows and query rows, and there is no transaction rollback or table truncation happening between tests.
Fix: wrap each test in a transaction that is rolled back after the test finishes, or truncate the affected tables in an `afterEach`. Do not assume tests will run in the same order every time. If every test inserts the data it needs and deletes it after, the ordering problem simply cannot occur.

**Pitfall 2: Relying on `new Date()` or `timezone.now()` in assertions.**
The tell: a test constructs an expected value using the real current time and then compares a result to it. It passes for months and then starts failing intermittently around midnight, or it passes on everyone's machine but fails in CI because the runner is configured to UTC while developers are in a different timezone.
Fix: introduce clock control. Most frameworks have a way to freeze or mock the clock. Set the clock to a specific known value in test setup, let the code under test run, and assert against the known value. The test now passes identically at any time of day on any machine.

**Pitfall 3: Using unseeded randomness in test inputs.**
The tell: a test uses a random ID, random graph, or random data structure as part of its input, and occasionally fails in ways that cannot be reproduced. The failure is real — it is exposing a genuine edge case in the code — but because it cannot be reproduced, it never gets fixed and instead accumulates in the "flaky tests" bucket.
Fix: seed the random number generator at the start of each test run to a fixed value. Log the seed in the test output. When a failure occurs, the seed tells you exactly what input triggered it. You can reproduce the failure by running with that seed, investigate, fix the code under test, and verify the fix by confirming the seeded run no longer fails.

**Pitfall 4: Hard-coded ports and file paths.**
The tell: a test starts a server on port 8080 and then makes requests to `localhost:8080`. It works fine when you run one test at a time. It fails intermittently when you run the suite in parallel because two tests are both trying to bind port 8080 and one of them gets an "address already in use" error.
Fix: never hard-code a port number in a test. Let the operating system assign an ephemeral port (bind to port 0 and then ask what port was assigned). Similarly, never hard-code a file path — use a temp directory API that generates a unique path per test. Both of these changes also happen to make tests parallelism-safe, which becomes important at rung 5.

**Pitfall 5: Module-level mutable state that tests modify.**
The tell: a test modifies a global configuration object, a global cache, a global feature-flag map, or any other module-level variable. Other tests run after it and see different behavior than they would if they had run first. The failure usually looks like a mysterious test failure in a test that looks completely correct — because that test is correct, and the problem is the global state left by an earlier test.
Fix: in setup, capture the current value of the global. In teardown, restore it. Some frameworks provide utilities for this — jest's `jest.spyOn` with `mockRestore`, Python's `unittest.mock.patch` as a context manager, etc. The pattern is always the same: capture, modify, restore.

**Pitfall 6: "It passes, so it's fine" reasoning on an order-dependent test.**
The tell: a test passes every time in your current run configuration, so you conclude it is correct. But if you run it in a different order, it fails. The passing is incidental — it happens to pass because the suite has never varied the order.
Fix: the diagnostic is deliberate, not incidental. Run the suite shuffled. Run it in reverse. Run individual tests in isolation. The current pass rate tells you nothing about whether the test is correct; it only tells you whether the test is consistent with the current run order. An order-dependent test is broken even when it is currently green. The fix is to add the missing setup so the test no longer depends on any prior test having run.

---

## Terms used

- **Determinism**: The property that a test gives the same result every time for the same code, with no dependence on time, randomness, or ambient state. A deterministic test is one where the only variable is the code under test.

- **Isolation**: Designing each test to set up what it needs and tear down what it created, so no test can see or be affected by another test's residue. Isolation is about the relationship between a test and shared resources.

- **Hermetic test**: A test whose result depends only on its own explicit inputs, not on the surrounding world — no network, no real clock, no state from other tests. The aspirational endpoint of good isolation.

- **Order dependence**: A defect where a test's result depends on what ran before it. A test that only passes alone, or only passes in-suite, or only passes in a specific order, is order-dependent and already broken.

- **Shared state / leaked state**: Data or globals left behind by one test that affect another — a database row, a module-level variable, a temp file, a cached value. The mechanism behind most order-dependence defects.

- **Wall-clock dependence**: A test that relies on the real current time or the system timezone, making it fail on date boundaries or machines configured differently.

- **Setup / teardown**: The work done before and after a test to establish and clean up its state. Correct teardown is the mechanism for isolation. Missing teardown is the most common source of leaked state.

- **Fixture**: Predefined setup data or objects a test depends on. Fixtures that are shared across tests without reset are a common source of shared state defects.

- **Fake timer / clock control**: Replacing the real clock with a controllable one so time-dependent tests become deterministic. The standard fix for wall-clock dependence.

- **Unseeded randomness**: Using random data in a test without a fixed seed, so it occasionally generates an input that exposes an edge case and causes a failure that cannot be reproduced.

- **Flake amplifier**: The property that parallelism surfaces isolation defects a serial run hid, because tests now run at the same time and contend for shared resources. Isolation defects that are currently invisible become reliably visible once parallelism is introduced.

- **CI runner**: The neutral machine (often ephemeral) on which a CI job executes. It has none of your local ambient conditions — no pre-seeded database, no local timezone, no network access to external services, no accumulated module state.

---

## Going deeper

**Read:**
The literature on test design uses the terms "sociable tests" vs. "solitary tests" (J.B. Rainsberger) and "London school" vs. "classic school" TDD (Martin Fowler's bliki). These are worth reading not for the terminology but for the mental models they give you about what a test boundary should be and how much of the real system a single test should exercise.

**Practice:**
Take a test file in any project you own and run it three ways: normally, in reverse order, and shuffled. If any test fails in a different order than normal, you have found a real defect. Fix it using the audit template above.

**Investigate:**
Look at how your current test framework handles database isolation — does it offer transaction rollback between tests? Does it offer per-test schemas? Understanding what your framework provides changes what you have to implement yourself.

**Bridge to Rung 4:**
Once a suite is isolated and deterministic, it passes in CI reliably. The next question is how long it takes. A suite that takes forty minutes is technically correct but practically useless — engineers route around it, run only the tests they wrote, and the signal degrades. Rung 4 treats suite runtime as a first-class metric: measuring where the time goes, defending a runtime budget, and identifying the specific categories of time waste (real I/O, oversized fixtures, accidental end-to-end tests, and literal sleeps). The suite you just cleaned up in this audit is the baseline — it is now trustworthy, and rung 4 is about making it fast enough that trustworthy actually matters.
