# Lesson 7 — Deterministic Tests: Killing Flakiness at the Source

> **A test that sometimes lies is worse than no test at all**: flaky tests train your team to ignore red bars, and a team that ignores red bars has no safety net.

**Tier:** Advanced  ·  **Lesson handle:** A time/randomness-touching test made deterministic by injecting a fixed clock and seeded source, plus a written flake post-mortem for one known flaky test that names the true nondeterministic cause and the fix applied.

---

## Intuition

Imagine a bathroom scale that gives you a different number every time you step on it. Not because your weight is changing — you can stand perfectly still and get 182 lbs, then 179, then 185, then 181. Sometimes it is close to right. Sometimes it overshoots. But because it fluctuates unpredictably, the number it shows you cannot mean anything. You stop trusting it within a week. Pretty soon you step on it, glance at it out of habit, and walk away without really registering what it said.

That is a flaky test suite.

The danger is not that a flaky test is wrong on a particular run. The danger is behavioral: it trains everyone who works with the suite to interpret a red bar as probably noise. A developer pushes a branch, CI goes red, and their first thought is not "I broke something" — it is "that's probably the date test again." They hit re-run. It goes green. They merge. And the one time that red bar was a real regression, it got dismissed alongside all the phantom failures that preceded it.

A deterministic test is a scale that reads the same number every time you stand on the same object on the same surface. You can trust what it tells you because the reading does not drift. When it goes red, the red means something, because you know from experience that it does not go red on its own.

The analogy extends further. When a flaky scale finally gets repaired, the repair is not "we installed a mechanism that averages three readings and shows you the middle one." That is the retry-as-fix: it smooths the symptom while the broken mechanism underneath continues to degrade. The real repair is identifying why the sensor is unstable — worn calibration spring, loose connection, temperature sensitivity — and fixing that specific cause.

Every source of nondeterminism in a test has a specific, fixable cause. The discipline of rung 7 is refusing to paper over the symptom and instead locating and eliminating the cause.

---

## What's actually happening

### The core requirement: same verdict, every run, every machine

A test's job is to give you a verdict about a behavior. That verdict — pass or fail — must be the same on your laptop, on your colleague's machine, in CI at midnight, in CI at noon, on the first run of the day, and on the hundredth. If the verdict changes without a change to the behavior under test, the test is nondeterministic.

This sounds obvious. But nondeterminism sneaks in through a small, enumerable set of sources. Understanding the list is the whole lesson — because each source has a known countermeasure, and applying the countermeasure is usually straightforward once you have named the source.

### Source 1: the wall clock

Code that calls "give me the current time" right now is code that will produce different values in different test runs. A test that compares a result to "now" will fail at midnight, fail in a different timezone, fail when the developer's laptop clock drifts, and fail in a CI environment whose timezone differs from the developer's. The failure will be intermittent because most of the time the clock is in a range where the test passes, but at the edges — midnight crossings, timezone boundaries, daylight saving transitions — it fails.

The classic form looks like this: a function generates an expiry timestamp by adding some duration to the current time. A test asserts that the expiry is within a narrow window of the expected value. That window is too narrow and the assertion occasionally falls outside it. Or: a function formats a date as "today" and a test string-compares it, which breaks if the test runs just after midnight.

The countermeasure is dependency injection for time. Instead of the code under test calling the wall clock directly, it accepts a clock as a parameter or collaborator. In tests, you inject a fixed clock frozen at a known instant. In production, you inject the real system clock. The test no longer touches wall time at all — it manipulates a controlled abstraction.

The design implication is worth noting: code that hardcodes a call to the system clock is harder to test than code that accepts a clock. This is not a test-only concern. Injecting a clock also makes the time source explicit and substitutable in production — useful when you want to replay events at a different speed, or when you need deterministic behavior in a simulation. Better testability here is a sign of better design.

### Source 2: randomness

An unseeded random number generator produces a different sequence every run by design. A test that relies on generated values will produce different inputs each run. Sometimes the inputs exercise a code path that triggers a bug; sometimes they do not. The test is a lottery — and worse, it is a lottery you do not know you are playing, because you did not consciously set it up.

This appears in tests that generate IDs, salts, or sample data inline using `Math.random()` or the equivalent in your language. It also appears in tests that call a function which internally generates a random value and compares the output to something — without realizing that the function's output will vary.

The countermeasure has two forms. The simpler form is seeding: provide a fixed seed to the random source so it always generates the same sequence. The more robust form is injection: pass the random source into the code under test as a collaborator, so the test can inject a fully controlled source — one that returns exactly the values the test needs, in exactly the order needed. The seeded approach is fine when you just need stability. The injected approach is better when you want to test a specific scenario that depends on particular values.

ID generation is a common special case. If your code generates a UUID or snowflake ID internally, tests that assert on the generated ID will be fragile. The solutions are the same: inject an ID generator that the test can control, or avoid asserting on the specific value of the generated ID and instead assert on properties it must have (not empty, unique across a batch, valid format).

### Source 3: unstable ordering

Many data structures and query results have no guaranteed iteration order. Hash maps in most languages do not iterate in insertion order. Database queries without an explicit `ORDER BY` return rows in implementation-defined order that can change as the query planner's statistics update. Sets are unordered by definition. A test that asserts on the full string representation of a list of items, or that checks `items[0]` without sorting first, is asserting on an ordering it was never promised.

This often manifests as a test that passes for months and then suddenly starts failing — not because the code changed, but because the database added an index, or the runtime changed its hash map implementation, or a new row in setup data changed the query plan.

The countermeasure is to sort before asserting on collections when order is not part of the contract. If the behavior under test does not promise a specific order, your assertion should not require one. Sort the actual list and the expected list by the same key before comparing, or use a set-equality assertion that ignores order. If order is part of the contract — a priority queue, a sort function, a first-in-first-out queue — then assert on the order explicitly and make that contract visible.

A subtler variant: tests that leak output from one test into another via a shared global collection, and the order of that collection depends on test execution order. This bleeds into source 5 (environment), but the ordering manifestation is worth naming on its own.

### Source 4: concurrency

Concurrent code — threads, goroutines, async callbacks, event loops — can interleave in multiple ways. A test that spawns real concurrent work and then asserts on the result before all the work has definitely completed is a race. Sometimes the work finishes in time; sometimes it does not. The test passes most of the time and fails occasionally, with no apparent trigger.

The surface forms are: calling `Thread.sleep` or `asyncio.sleep` with a hardcoded duration and hoping the background work finishes in time; polling with a fixed number of retries; asserting on a value that is being mutated by a background goroutine.

Real sleeps are the worst-performing countermeasure. They slow the test suite in proportion to the sleep time, they do not actually guarantee the work is done (the work might still be in flight), and they create a second source of nondeterminism by introducing a race between the sleep duration and the work duration.

The correct countermeasures depend on the structure of the code. If you can inject a controllable executor or scheduler, do so — replace the real async scheduler with a single-threaded or synchronous one in tests. If the code under test fires background tasks, make the task submission point injectable so tests can replace real async dispatch with synchronous execution. If you need to wait for an observable outcome, use a latch or promise that the production code signals when the work is complete, rather than sleeping for a fixed duration and hoping.

In some frameworks, particularly frontend testing, there are purpose-built utilities for flushing the async queue or advancing fake timers — these are a form of virtual time that also handles the concurrency source. The principle is the same: replace real time and real concurrency with a controlled, synchronous analog.

### Source 5: environment

A test that reaches outside its process — to the filesystem, to a real network endpoint, to environment variables, to a real database with live data — is at the mercy of the environment. The environment drifts: a file gets deleted, a staging endpoint goes down, an environment variable is set on one machine and not another, the database has rows from a previous test run that were not cleaned up.

This is the source that Rung 3 addresses with test independence and Rung 4 addresses with fakes. The countermeasure at the nondeterminism level is the same: replace live external dependencies with fakes or stubs that behave identically on every machine, in every run, with no ambient state. A fake in-memory database always starts empty, always responds instantly, and always produces the same result for the same input. A real database does none of those things.

Environment variables and configuration are a special case. A test that reads `process.env.API_URL` and behaves differently depending on whether that variable is set is nondeterministic across machines. The fix is to inject configuration, or to set the relevant variables explicitly in the test's arrange phase and restore them in teardown.

```mermaid
flowchart TD
  A["CI failure: actual value differs from expected"] --> B{"What kind of difference<br/>shows up in the diff?"}
  B -->|"Date/time off by hours or a day"| C["Wall clock:<br/>inject a fixed clock"]
  B -->|"Wrong or unexpected ID/value"| D["Randomness:<br/>seed or inject the RNG"]
  B -->|"Same elements, different order"| E["Unstable ordering:<br/>sort before asserting"]
  B -->|"Missing or partial result"| F["Concurrency:<br/>replace sleeps with a real sync point"]
  B -->|"Only fails in CI or on rerun"| G["Environment:<br/>replace the live dependency with a fake"]
  C --> H["Run N=100 times to confirm stability"]
  D --> H
  E --> H
  F --> H
  G --> H
```
*Matching a flake's symptom in the CI diff to its nondeterminism source and countermeasure.*

### The deeper discipline: refusing the retry

When a test is flaky, the path of least resistance is to add a retry. Most test frameworks offer one. Run the test up to three times; if it passes on any run, count it as a pass. This is seductive because it makes the CI pipeline green without any digging.

It is also wrong, for several reasons.

First, the nondeterministic cause is still present. The test will still fail some percentage of the time, and as the suite grows and more flaky tests accumulate, the tail of "retries needed" grows. You are adding friction to every CI run in proportion to the number of unresolved flakes.

Second, the flake might be revealing a real bug in the production code. A race condition in the test is often a race condition in the production code — the test just makes it visible by running fast enough to hit the window. A real sleep or real network call in production code that sometimes fails under load looks exactly like a flake in tests that use real sleeps. Muting the test by retrying means you ship the race.

Third, it trains the team to see red as probably noise. Once you have established the pattern that red bars sometimes just need a re-run, you have degraded the signal value of every red bar in the suite, not just the flaky ones.

The discipline is: treat every flaky test as a bug. Not a cosmetic bug, not a minor annoyance, a bug with a root cause to find and fix. This is a cultural norm that has to be established deliberately — left to default, most teams drift toward the retry.

### Quarantine: the acceptable stopgap

There is one legitimate use of isolation rather than immediate fix: temporary quarantine.

A quarantine means moving the flaky test to a separate suite that does not block merges, with a tracking issue opened simultaneously, and a team agreement that the quarantine is temporary — measured in days, not sprints. The tracking issue names the symptom, the suspected cause, and the person responsible for investigating.

Quarantine is acceptable when the test is genuinely difficult to fix (it requires a refactor of production code to make a clock injectable, and that refactor is larger than can happen right now), and unacceptable when it is used as a substitute for investigation. The obligation to fix is not optional — it just has a deferred timeline.

The anti-quarantine is the flake category that never gets fixed because it never blocks anything. Teams accumulate dozens of quarantined flakes over years, none of them important enough to justify the work now, all of them cumulatively eroding trust in the suite.

### Why this depends on lower rungs

A deterministic test is built on foundations from earlier rungs.

Rung 2's one-reason-to-fail means that when you inject a fixed clock and the test still fails, you know the failure is about behavior and not about timing. A test that guards many behaviors simultaneously may fail for behavioral reasons even after you eliminate nondeterminism — and you cannot tell which reason triggered the failure.

Rung 3's test independence means that cross-test state leakage cannot be the source of your instability. If tests share mutable state, nondeterminism by execution order is hiding in the suite, and injecting a clock will not find it.

Rung 4's doubles give you the vocabulary and mechanism for replacing live dependencies with fakes. You cannot have a deterministic test that calls a real network endpoint; the fake is the tool that makes the test hermetic.

Determinism is where all three earlier disciplines land at the same time. A test that is focused, isolated, and uses controlled doubles can be made deterministic. A test that violates any of those properties has compounding sources of nondeterminism that are harder to untangle.

---

## The workflow (copy this)

Use this workflow both when writing a new test that touches time or randomness, and when diagnosing an existing flaky test.

**Step 1: Inventory the test's nondeterministic touchpoints.**

Read the test body and the code under test. For each of the five sources, ask: does this test touch it?

- Does the code call the system clock anywhere in the path exercised by this test?
- Does the code call a random generator anywhere in this path?
- Does the test assert on a collection without sorting, or on the output of a hash map?
- Does the test spawn background work or depend on timing between async operations?
- Does the test reach the real filesystem, a real network, a real database, or read ambient environment variables?

Write the list down. You cannot fix what you have not named.

**Step 2: Inject or seed each identified source.**

For each item on the list:

- Wall clock: introduce a clock abstraction (an interface with a "now" method, a parameter, a module-level injectable). Pass in a fixed clock in the test. Make sure the production wiring passes the real clock.
- Random source: seed the generator with a fixed value, or inject it as a collaborator and control it in the test.
- ID generation: inject the ID generator, or test properties of the ID rather than its exact value.
- Unordered collections: sort both expected and actual by the same stable key before asserting, or use a set-equality check.
- Concurrency: replace real async execution with synchronous dispatch, or use virtual time to advance the scheduler instead of real sleeps.
- External environment: replace with a fake (in-memory database, stub HTTP server, in-memory filesystem), or set environment variables explicitly in arrange and restore them in teardown.

**Step 3: Run the test many times to confirm stability.**

A single green run does not prove determinism. Run the test in a loop — a hundred times, ideally — and confirm it passes every time. Most test frameworks let you repeat a single test. Some have a `--count` flag. Some CI systems offer a "test stability check" that runs a changed test multiple times before merging.

If the test still flakes after step 2, return to step 1. You missed a source.

**Step 4 (for diagnosing an existing flake): Reproduce the failure reliably before attempting a fix.**

The hardest part of fixing a flake is that it does not fail on demand. The strategy is:

- Check the CI logs for the failure. What assertion failed? What was the actual value? What was the expected value? The values often reveal the source — an actual value of "2026-06-14" when the expected is "2026-06-15" is a wall-clock failure; an actual empty list when the expected has items is likely a concurrency failure; a wrong ID is likely a randomness or ordering failure.
- Try to reproduce locally by running the test in a loop under conditions that stress the nondeterminism: run at midnight, run with a different locale, run with `-p` (parallel) flags, run after shuffling test order.
- If you suspect concurrency: add logging or instrumentation to the code path, run with aggressive parallelism, and look for the race.

**Step 5: Fix the cause, not the symptom.**

Once you have identified the source, apply the countermeasure from step 2. Then run the loop again (step 3) to confirm the fix holds.

Write a brief post-mortem (see artifact below) that names the symptom, the true cause, and the fix. This is not bureaucracy — it builds shared pattern recognition on the team.

---

## Produce the artifact

Two templates. The first is a checklist you fill in when writing or auditing a test. The second is the post-mortem template for an existing flake.

```
## Nondeterminism Source Checklist — [Test Name]

| Source          | Present? | Countermeasure Applied                          |
|-----------------|----------|-------------------------------------------------|
| Wall clock      | [ ] Yes  | Inject FakeClock frozen at 2024-01-15T12:00:00Z |
|                 | [x] No   |                                                 |
| Randomness      | [ ] Yes  | Seed RNG with fixed seed (e.g. 42) or inject   |
|                 | [x] No   |                                                 |
| ID generation   | [ ] Yes  | Inject IdGenerator returning predictable IDs   |
|                 | [x] No   |                                                 |
| Unordered coll. | [ ] Yes  | Sort actual + expected by <key> before assert   |
|                 | [x] No   |                                                 |
| Concurrency     | [ ] Yes  | Replace real async with sync dispatch / virtual |
|                 | [x] No   | time; no Thread.sleep with hardcoded duration  |
| Real filesystem | [ ] Yes  | Replace with in-memory filesystem fake          |
|                 | [x] No   |                                                 |
| Real network    | [ ] Yes  | Replace with stub/fake HTTP server              |
|                 | [x] No   |                                                 |
| Real database   | [ ] Yes  | Replace with in-memory or test-isolated DB      |
|                 | [x] No   |                                                 |
| Env variables   | [ ] Yes  | Set explicitly in arrange; restore in teardown  |
|                 | [x] No   |                                                 |

Stability run: [  ] Ran N=100 times, all passed
               [ ] Not yet verified
```

```
## Flake Post-Mortem — [Test Name]

**Symptom:**
Describe what the CI failure looked like. Which assertion failed?
What was the actual value vs. expected value? How often did it fail?
Example: "assert expiry_date == '2026-06-16' fails roughly 1 in 50 runs;
actual is sometimes '2026-06-15'."

**True cause:**
Name the specific nondeterminism source.
Example: "The code under test calls datetime.now() directly to compute expiry.
When the test runs within a few milliseconds of midnight, the date ticks over
between the production call and the assertion comparison."

**Was this a real bug?**
[ ] No — purely a test design flaw, production is unaffected.
[ ] Yes — the same race/timing issue can occur in production under conditions:
    [describe]

**Fix applied:**
Describe the countermeasure.
Example: "Introduced a Clock interface with a now() method. Production code
receives SystemClock. Test injects FakeClock(frozen_at='2026-06-15T12:00:00Z').
The test no longer references wall time."

**Stability verified:**
Ran the test N=200 times after the fix. All passed.

**Filed by:** [name]  **Date:** [date]  **Tracking issue closed:** [link]
```

Fill in the checklist on every test that touches time, randomness, or external state. Keep the post-mortem in your team's incident log or test health doc so patterns accumulate into institutional knowledge.

---

## Pitfalls

**Pitfall 1: Retry-as-fix**

The tell: your CI configuration has `retries: 3` (or equivalent) applied broadly, and the team's response to a flaky test is to bump the retry count rather than open a tracking issue.

Fix: treat retries as a monitoring tool, not a fixing tool. Retries are acceptable only if they are accompanied by an alert that a retry was needed — so the team sees the flake rather than it being silently absorbed. Remove broad retries; if you use per-test retries at all, log each retry as a warning and route it to a flake dashboard that demands action.

---

**Pitfall 2: Comparing a result to the live "now"**

The tell: the test arrange phase contains something like `expected_expiry = datetime.now() + timedelta(days=30)`, and then the assertion compares the function's output to that value. The test passes when run interactively and occasionally fails in CI.

Fix: freeze time. Inject a fixed clock into the code under test, and compute your expected value from the same frozen instant rather than from a second call to the wall clock. Both sides of the assertion now reference the same controlled instant, so there is no window for the clock to tick between them.

---

**Pitfall 3: Unseeded randomness with no injection**

The tell: the code under test calls `random.choice()`, `Math.random()`, `rand.Intn()`, or equivalent directly, and the test either has to handle multiple possible outputs or it works most of the time but fails when the random value hits an edge case.

Fix: seed the random source with a fixed value at the start of the test, or inject the random source as a collaborator so the test can provide a deterministic stand-in. If seeding, document the chosen seed and why — it is not arbitrary, it is a stable record of the test's intent. If injecting, the injected source can return exactly the sequence the test needs to exercise the specific scenario.

---

**Pitfall 4: Asserting on an unordered collection without sorting**

The tell: the test asserts something like `assert result == ["alice", "bob", "charlie"]` where `result` comes from a database query, a set-to-list conversion, or a map iteration, and the failure is occasional and shows the right elements in a different order.

Fix: sort both sides before asserting — `assert sorted(result) == sorted(expected)` — or use an assertion helper that checks set equality regardless of order. If you need to assert on ordering specifically because it is part of the contract, make the sort explicit in the production code so it is part of the defined behavior rather than an implementation accident.

---

**Pitfall 5: Hidden global or ambient state that leaks between tests**

The tell: a test passes in isolation (`pytest path/to/test.py::test_name`) but fails when the full suite runs, or fails when tests run in a different order.

Fix: this is a Rung 3 independence issue, but it surfaces at Rung 7 as a "flake" because the ordering of test execution is not guaranteed to be stable across platforms and runners. Audit the test that fails: what shared state does it depend on? A module-level variable, a singleton, a cached value? Ensure each test sets up and tears down its own state. Shared test infrastructure should reset between tests, not accumulate.

---

**Pitfall 6: Real sleeps as a concurrency synchronization mechanism**

The tell: the test contains `time.sleep(0.1)`, `await asyncio.sleep(0.1)`, `Thread.sleep(100)`, or equivalent, intended to give a background task time to complete before asserting.

Fix: never synchronize with a real sleep. A sleep of 100ms sometimes is not enough (slow CI machine, high load) and always takes 100ms even when the work is done in 2ms. Replace with an explicit synchronization mechanism: a future or promise that the production code resolves when the work is done, a latch the test can await, or virtual time that lets the test advance the clock without wall time passing. If the production code does not expose a synchronization point, that is a design smell — well-structured async code makes completion observable.

---

## Terms used

- **Determinism**: The property that a test gives the same pass/fail verdict on every run and every machine, depending only on the behavior under test and not on external, variable factors.

- **Flaky test**: A test that sometimes passes and sometimes fails without any change to the behavior it guards. Flaky tests train teams to ignore red bars and occasionally conceal real bugs.

- **Nondeterminism sources**: The finite causes of flakiness: wall clock, randomness, unstable ordering, concurrency, and environment (filesystem, network, database, ambient configuration).

- **Injected clock**: A controllable time source passed into the code under test as a collaborator, instead of the code calling the system clock directly. In tests, a frozen clock is injected; in production, the real clock is wired in.

- **Seeded random source**: A random generator initialized with a fixed, known seed so that the sequence of generated values is reproducible across runs. An alternative is a fully injected random source the test controls directly.

- **Retry-as-fix**: The anti-pattern of re-running a flaky test until it passes and counting that as a fix. The nondeterministic cause remains; the symptom is muted.

- **Quarantine**: Temporarily moving a flaky test to a non-blocking suite with an open tracking issue and an obligation to fix the root cause. Acceptable as a brief stopgap; not acceptable as a permanent disposition.

- **Unstable ordering**: Nondeterminism that arises when code iterates over an unordered structure (hash map, set, unsorted query result) and a test asserts on the iteration order, which can differ across environments or runs.

- **Hermetic test**: A test that controls its entire world — no live external systems, no ambient state, no wall-clock time — and therefore runs identically everywhere.

- **Test double**: A stand-in for a real collaborator. At this rung, fakes and stubs replace live dependencies (real clocks, real databases, real networks) to eliminate the environment source of nondeterminism.

- **Fake**: A working but simplified collaborator substitute — an in-memory database, a stub HTTP server — that behaves predictably and consistently without external state.

- **Order dependence**: A latent flake where a test passes only if certain other tests ran first, exposed by running in a different order or in parallel. A form of shared mutable state leaking between tests.

- **Virtual time / controllable scheduler**: A test-time replacement for the real async scheduler that lets tests advance the clock or flush the async queue without wall time passing, eliminating real-sleep synchronization.

- **Flake post-mortem**: A brief written record of a flaky test's symptom, true nondeterministic cause, whether it revealed a real production bug, and the fix applied. Builds pattern recognition across the team.

---

## Going deeper

**Read:**

The literature on test flakiness is largely empirical: Google's public engineering blog has documented their investment in flake detection and deflaking at scale — the key finding is that a large fraction of flakes trace to a small number of root causes, which matches the finite-source model in this lesson. Martin Fowler's bliki entry on nondeterminism in tests is the canonical short read on the topic. Michael Feathers' treatment of "seam" points in *Working Effectively with Legacy Code* is directly applicable to making clocks and random sources injectable in code you did not write.

**Practice:**

1. Take any test in your current codebase that creates an object with a timestamp field and verify whether it calls the wall clock directly. If it does, sketch the injection design: what interface would you introduce, where would it be passed in, how would the test inject the frozen version?

2. Pick the flakiest test in your suite (check CI history for the most retried). Apply the five-source inventory to it. Write the post-mortem template — even if you have not fixed it yet, naming the suspected cause is the first step.

3. Run a healthy-looking test in a loop one hundred times. If it fails even once, you have found a latent flake the retry count was hiding.

**Bridge to Rung 8 — Over-Mocking and Brittleness:**

Rung 7 teaches you to eliminate nondeterminism by using controlled doubles — clocks, random sources, fakes for external dependencies. But there is a failure mode on the other side of that door: using too many doubles, applied too deeply, produces tests that pass even when the real collaboration is broken, and that shatter on refactors that preserve behavior. A test with ten mocks that all have exact call-count expectations is deterministic but brittle — it re-states the implementation rather than guarding the contract.

Rung 8 is the counterweight: recognizing when your doubles have gone from "these make the test stable and hermetic" to "these make the test dishonest and fragile." The discipline is knowing where to draw the boundary — what to fake for stability and what to test for real because the collaboration itself is part of the behavior. The same judgment that tells you a clock must be injected should also tell you that mocking your own business-logic collaborators is over-reach.