# Reproducing the Unreproducible — Flaky Tests and Heisenbugs

> **Some bugs break the first rule of debugging**: they refuse to reproduce on demand, and a few of them vanish the moment you look closely enough to catch them.

**Tier:** Advanced  ·  **Lesson handle:** A flaky/intermittent failure classified by mechanism, paired with a stabilized reproduction — a stress loop that fails consistently, or a change that makes pass/fail deterministic — plus a written note on what the instability was.

---

## Intuition

Picture a car that makes a grinding noise on your morning commute, but the moment you pull into the mechanic's bay, everything is silent. The mechanic takes it for a drive: nothing. They put it on the lift: nothing. You drive home that evening: grinding. The noise is real. It is caused by something. But the act of bringing expert attention to it — changing the temperature, the speed, the route, the ear that is listening — changes the conditions just enough that the fault no longer triggers.

Now imagine a second car. This one makes the noise roughly one time in ten. Some days it is every other stop. Some days a full week goes by without a squeak. The mechanic can tell you it is real and it is not random — something in the environment is creating the conditions for it — but without knowing which variable matters, finding it feels like luck.

These two cars map precisely to two families of intermittent bugs.

The second car is a **flaky test** or an **intermittent failure**: the fault exists, the conditions for it exist, but those conditions only align occasionally. Thread scheduling aligned badly. A shared database table had a row left over from a previous test. The clock read 11:59:59 PM on the last day of a month. A hash map iterated in a different order than the test assumed. Each of these mechanisms is real, repeatable in principle, and correctable — but you have to name the mechanism before you can do anything about it.

The first car is a **Heisenbug**: the act of observing changes the phenomenon. You add a print statement and the race condition stops happening because the print statement introduced a small delay that shifted the thread interleaving into a safe zone. You attach a debugger and the bug disappears because the debugger paused the process at the exact moment that separated two conflicting threads. You enable an optimization flag and suddenly the bug reappears because the optimizer removed the redundant write that was accidentally acting as a memory barrier. The probe changed the system.

In quantum mechanics, the observer effect says that measuring a particle disturbs it. Programmers borrowed the metaphor and called the class of bugs that vanish under measurement Heisenbugs, after Werner Heisenberg. The name is evocative because it captures the frustration exactly: you have evidence something is wrong, but the tools you reach for make the evidence disappear.

The strategy for both families starts the same way: **classify the mechanism first**. Once you know what kind of nondeterminism is in play, you know which technique to reach for. You either amplify the fault until it happens predictably, or you remove the nondeterminism until the test has only one possible outcome. Trying to debug an intermittent failure without classifying it first is like trying to fix the noise without knowing whether it is brakes, bearings, or suspension — you might stumble onto it, but you will waste far more time than necessary.

---

## What's actually happening

### The catalog of mechanisms

Intermittent failures cluster into a small number of root causes. Learning to recognize them by their signatures is the core skill of this rung.

#### Race conditions and data races

A **race condition** exists when the correctness of a program depends on the relative timing or ordering of two concurrent operations, and that ordering is not enforced. When both operations touch shared memory without synchronization, it is also a **data race** — a specific, lower-level variant that some languages (Go, Rust, C, C++) have race detectors to catch.

The signature of a race condition in a test is: the test passes the majority of the time, fails in CI more often than locally (CI machines typically have more CPUs and different scheduling behavior), and the failure line in the stack trace tends to involve state that is written in one place and read in another with no locking or ordering guarantee between them.

Race conditions live on a spectrum. At one end: two goroutines incrementing a counter without a mutex — the failure is frequent and obvious. At the other end: a worker thread that writes a status flag after completing its initialization, and a caller that reads the flag before waiting for the signal — the window where the bug triggers is microseconds wide and only opens when the scheduler happens to preempt the writer at precisely the wrong instant. That narrow-window variant can go months without manifesting in a single-core test environment and then flood your CI dashboard the day you add a faster build machine.

#### Test order dependence and leaked shared state

A test that passes when run in isolation but fails when run as part of the full suite is not testing nondeterminism in the product — it is testing leaked **shared mutable state** in the test environment. One test writes to a global, a database, a file, a queue, or an environment variable and does not clean up. A later test reads that artifact and gets an unexpected value.

The signature: the test fails only in certain orderings. Run the suite three times in shuffled order and you get different pass/fail patterns. The failing test looks like it is flaky, but when you isolate it, it always passes. The real bug is not in the failing test; it is in whichever test wrote shared state and did not restore it.

Many test frameworks support random shuffle order precisely to surface this. If you are not running your suite in shuffled order, you are hiding a whole category of latent ordering bugs.

#### Time and timezone assumptions

A test that runs correctly at 10 AM fails at 11:59 PM on the last day of the month. A test that runs correctly in UTC fails for a developer in GMT-5 because the test hardcodes a date in a format that depends on the local timezone. A function that computes "now minus 30 days" passes when run on the fifth of the month and fails when run on the first (because "now minus 30 days" may land in the previous month or the previous year depending on the calendar).

Time-dependent bugs are often completely invisible during development. They surface in CI at odd hours, in staging environments in different timezones, or when a developer in a different city runs the suite. The signature: failures cluster by time of day, day of month, or geography of the machine running the tests.

The fix class is always the same: inject the clock. A test that can tell the code what time it is has no time-dependent nondeterminism. A test that cannot inject time is implicitly coupled to the wall clock forever.

#### Network and disk I/O nondeterminism

Tests that make real network calls depend on an external service that can be slow, unreachable, or rate-limited. Tests that write to the real filesystem depend on available disk space, file permissions, and file handle limits. Either can make a test fail intermittently for reasons that have nothing to do with the code under test.

The signature: failures correlate with CI environment health, time of day (external APIs have their own traffic patterns), or machine configuration. The failure message often mentions timeouts, connection refused, or disk full.

The fix class: mock or stub external I/O in unit tests, control it hermetically in integration tests. If you must test against a real network, you are writing an integration or end-to-end test, and you need retry logic, timeouts, and an understanding that the test is inherently less reliable than one with no external dependencies.

#### Hash and iteration order reliance

Many languages explicitly randomize the iteration order of hash maps and sets to prevent security vulnerabilities (hash DoS attacks). Python randomizes dictionary iteration order by default in some versions. Go randomizes map iteration order at startup. Java's `HashMap` makes no ordering guarantee.

A test that relies on iterating a map and getting elements in a specific order is latently broken in any language where that order is not guaranteed. The failure may only surface when the language runtime or the hash seed changes. The signature: the test was written by someone who ran it a few times, saw a consistent order, and implicitly assumed the order was stable. It works for months, then breaks after a dependency upgrade that changed the hash function.

#### Uninitialized memory and undefined behavior

In languages without memory safety guarantees, reading uninitialized memory returns whatever bytes happened to be there from a previous allocation. The value is nondeterministic across runs, platforms, and compilers. A bug that depends on reading uninitialized memory will manifest as intermittent incorrect results, crashes, or security vulnerabilities — and will often appear to be fixed by adding logging (which changes the memory layout).

In higher-level languages, the equivalent is reading from an uninitialized variable or a field that is set asynchronously. The test passes when the async work happens to complete before the read and fails when it does not.

---

### Heisenbugs: when the observation changes the outcome

A Heisenbug is not a separate mechanism category — any of the above can become a Heisenbug. It is a property of how the bug responds to observation.

The three most common probes that create Heisenbugs:

**Print statements and logging.** Adding `console.log` or `fmt.Println` inside a hot loop introduces memory allocation, synchronization (stdout is typically protected by a lock), and time. A race condition with a one-microsecond window may be pushed out to a ten-millisecond window by the time the print statement adds its overhead — and in that ten-millisecond window, the opposing thread finishes its work, closes the window, and the race never triggers.

**Debugger attachment.** When a debugger attaches to a process, it typically pauses threads while it sets breakpoints, then resumes them. The moment you set a breakpoint and step, you have serialized execution that was previously concurrent. The race condition requires parallelism. No parallelism, no race. The bug does not exist in the presence of the debugger.

**Optimizations.** The compiler may reorder memory accesses, eliminate redundant stores, or inline functions in ways that expose race conditions that did not exist in the debug build. Conversely, a print statement or a debug assertion can prevent the optimizer from reordering memory accesses around it, hiding a race that exists in the optimized build. This is why "the bug only happens in release" is a strong signal for a race condition or undefined behavior.

When you suspect a Heisenbug, the core principle is: **change the kind of observation, not just the position of the probe**. If adding a print hides the bug, do not add the print and then try to reason about what the print told you — you are now debugging a different program. Instead, reach for probes that are timing-neutral: sampling profilers, post-mortem analysis of crashed processes, or deterministic record-and-replay systems. This connects directly to Rung 9, which covers production observability: distributed tracing and structured logging are designed to be low enough overhead that they do not significantly perturb the system they are observing.

---

### Forcing races to surface

If you have classified a failure as a likely race condition, your first goal is to make it happen on every run. Intermittent failures teach you nothing on the run where they do not appear. A stress loop that fails every time is something you can fix.

**Stress loops.** The simplest technique: run the test one thousand times in a loop. If the race window is one-in-a-hundred, a thousand runs will trigger it roughly ten times, giving you consistent evidence and a number to drive toward zero. Many CI systems have a "flaky test" mode that does exactly this.

**Increasing parallelism.** Race conditions are wider on machines with more CPU cores because the scheduler has more actual concurrency to exploit. If your development machine has four cores and CI has sixteen, your test may be reliably green locally and reliably red in CI. Running the test with increased thread count or worker count locally can reproduce CI behavior.

**Artificial delays.** Insert a controlled sleep at the exact point where you suspect the race window opens. If adding a short sleep before a particular read turns an intermittent failure into a reliable one, you have confirmed the race window location. This is a diagnostic technique, not a fix — a sleep is never the right solution to a race condition.

**Controlled scheduling.** Some testing environments offer primitives to explicitly yield the CPU or to control which goroutine or thread runs next. If available, these let you choreograph the exact interleaving that triggers the bug. This is most useful once you have a strong hypothesis about which two operations are racing.

---

### Stabilizing flaky tests

The other branch of the strategy: instead of amplifying the fault, remove the nondeterminism entirely so the test has only one possible path.

**Seed every random number generator.** Any test that uses randomness should set a fixed seed before the test runs and record that seed in the test output. If the test fails, you can re-run it with the exact same seed and get the exact same failure. If the test passes with one seed and fails with another, you have narrowed the bug to seed-dependent behavior — which is a massive reduction in search space. The principle: randomness in tests is fine; uncontrolled randomness is not.

**Freeze or inject the clock.** Any test that depends on the current time should be given an explicit, controlled time value. This means the production code must accept an injectable clock — a function or object that returns "the current time" — rather than calling the system clock directly. In tests, you pass a clock that always returns a fixed instant. The test is now completely insensitive to when it runs.

```typescript
interface Clock {
  now(): number;
}

const systemClock: Clock = { now: () => Date.now() };
const frozenClock: Clock = { now: () => 1_700_000_000_000 };

function isExpired(token: { expiresAt: number }, clock: Clock): boolean {
  return clock.now() > token.expiresAt;
}
// Production: isExpired(token, systemClock)
// Test:       isExpired(token, frozenClock)  — deterministic, no wall-clock coupling
```

*An injectable clock turns a time-dependent flake into a plain, deterministic unit test.*

**Pin or eliminate hash iteration order.** If the code under test iterates a map, either: sort the output before asserting on it (so order does not matter), use an ordered data structure (a sorted map or a list), or write the test to be order-insensitive from the start. Do not patch the hash seed — that hides a real ordering assumption in the production code.

**Isolate shared state completely.** Each test gets its own database, its own temp directory, its own instance of any global object. The setup creates it fresh; the teardown destroys it entirely, regardless of whether the test passed or failed. If the teardown only runs on success, a failing test will leak state to the next test and you will spend an afternoon debugging the wrong test.

**Control parallelism.** If a group of tests is flaky only when run in parallel, either: fix the shared state that is causing the interference (the real fix), or run that group serially while you investigate (the triage measure). Never accept "we just don't run those tests in parallel" as a permanent answer — you have found a real concurrency defect, and the same defect exists in your production code.

---

### Team discipline: quarantine and track, never silently rerun

The most dangerous response to a flaky test is the one that costs nothing in the short term: rerun the CI job, see it pass, and merge. This is the path of least resistance, and it is a slow-motion disaster.

A flaky test is evidence of a real nondeterminism in your system. That nondeterminism is almost certainly present in production as well. Every time you rerun until green, you are voting to ignore the signal. Over months, a team that does this accumulates a suite full of tests that mask real concurrency defects.

The disciplined response:

1. **Quarantine immediately.** Move the test to a separate suite that is not blocking — it still runs, it still reports, but it does not block merges. This removes the pressure to ignore it.
2. **File a bug.** Record the mechanism hypothesis, the reproduction rate, and any evidence collected. This is not optional bookkeeping — it is the only way to ensure the bug is eventually fixed rather than endlessly deferred.
3. **Track the quarantine count.** If your quarantine bucket grows, something is wrong with your concurrency practices or your test isolation practices. A growing bucket is a leading indicator.
4. **Fix the root cause.** The goal is to move the test back to the main suite with deterministic behavior. Deleting a flaky test is not fixing it. A deleted test is a deleted coverage guarantee.

```mermaid
stateDiagram-v2
    [*] --> Flaky: intermittent failure observed
    Flaky --> Quarantined: moved to non-blocking suite,<br/>bug filed
    Quarantined --> Classified: mechanism identified
    Classified --> Stabilized: race amplified or<br/>nondeterminism removed
    Stabilized --> MainSuite: regression test green<br/>across many runs
    MainSuite --> [*]
    Quarantined --> Quarantined: rerun until green<br/>(anti-pattern, avoid)
```

*A flaky test holds exactly one status at a time — the discipline is refusing to let "rerun until green" quietly become its permanent state.*

---

## The workflow (copy this)

**Step 1 — Confirm it is intermittent.** Run the test ten times. If it fails zero times, you do not have an intermittent failure — you have a missing reproduction. If it fails some of the time, note the rate.

**Step 2 — Classify the mechanism.** Ask in order:
- Is there concurrency? Could two threads or processes touch the same state? → Race condition candidate.
- Does the test pass in isolation but fail in suite? → Test order dependence / shared state candidate.
- Does the test touch time, dates, or timezones? → Clock assumption candidate.
- Does the test make network calls or touch the real filesystem? → I/O nondeterminism candidate.
- Does the assertion depend on the order of items from a map or set? → Hash order candidate.
- Does it only fail in release builds or only fail when logging is removed? → Heisenbug / undefined behavior candidate.

**Step 3 — Choose the strategy: amplify or stabilize.**
- For races: use a stress loop or artificial delays to get to near-100% failure rate.
- For everything else: remove the nondeterminism — seed the RNG, freeze the clock, isolate state, pin order.

**Step 4 — Verify the strategy worked.** You are done with this step when you can make the test fail on every run (amplify path) or make it pass on every run regardless of scheduling (stabilize path). If you cannot achieve either, revise your mechanism classification.

**Step 5 — Fix the root cause.** Fix the race (add synchronization, or redesign so the shared state does not exist), fix the leaked state (proper teardown), fix the clock dependency (inject it), fix the order reliance (sort the output). The fix should be in production code, not test code, unless the problem was genuinely only in the test.

**Step 6 — Add a regression test.** Write a test that specifically targets the mechanism you fixed. For a race, a stress loop that runs the previously-racing code many times in parallel. For a leaked state, a test that runs in both orders. This test should fail before your fix and pass after.

**Step 7 — Remove from quarantine.** Once the regression test is green in CI across multiple runs, pull the test back into the main suite.

---

## Produce the artifact

```
FLAKY FAILURE CLASSIFICATION + STABILIZATION CHECKLIST
=======================================================

Test name / file:
Observed failure rate (e.g., "3 of 10 runs"):
Failure message / assertion:
First seen: (date, branch, or commit)

--- MECHANISM CLASSIFICATION ---
[ ] Race condition / data race
    Evidence: ___________________________
    Concurrent actors involved: ___________________________

[ ] Test order dependence / leaked shared state
    Evidence: passes in isolation Y/N
    State leaked: (global / DB table / file / env var / other): ___

[ ] Time or timezone assumption
    Evidence: ___________________________
    Code reading the clock: ___________________________

[ ] Network or disk I/O nondeterminism
    Evidence: ___________________________
    External dependency: ___________________________

[ ] Hash / iteration order reliance
    Evidence: ___________________________
    Data structure involved: ___________________________

[ ] Heisenbug (changes under instrumentation)
    Evidence: (what probe hides it): ___________________________
    Mechanism underneath: ___________________________

[ ] Uninitialized / undefined behavior
    Evidence: ___________________________

--- STABILIZATION APPROACH ---
Strategy chosen: [ ] Amplify (stress loop) / [ ] Remove nondeterminism

If amplify:
  Loop count used to get consistent failure: ___
  Contention or delay added: ___________________________
  Failure now 100% reliable: Y/N

If remove nondeterminism:
  [ ] RNG seeded with fixed value (seed: ___)
  [ ] Clock frozen / injected (fixed time: ___)
  [ ] Hash output sorted before assertion
  [ ] Shared state fully isolated per test (setup/teardown confirmed)
  [ ] Parallelism controlled for this test
  Test now deterministically passing: Y/N

--- STATUS ---
[ ] Quarantined (not blocking CI)
  Bug filed: (link / ticket) ___________________________
[ ] Root cause fixed
  Fix description: ___________________________
[ ] Regression test added
  Test name / location: ___________________________
[ ] Returned to main suite
```

---

## Pitfalls

**Pitfall 1: Blind retrying — rerun-until-green**
The tell: CI shows a failure, someone clicks "retry," it passes, and the PR is merged. The failure is logged nowhere and investigated never. This is not a resolution; it is a postponement with a markup. The bug remains in the code. The concurrency defect that caused the flake is almost certainly also present in production. Over time, this practice erodes trust in the entire CI suite — if failures can be wished away by retrying, all failures become suspect.
Fix: treat a flaky failure as a blocking signal, not a transient inconvenience. Quarantine immediately. File a bug. Rerunning is only acceptable as the very first diagnostic step to confirm the failure is intermittent.

**Pitfall 2: Ignoring quarantined tests**
The tell: the quarantine bucket grows steadily over months. Nobody is assigned to reduce it. "Flaky tests" has become a permanent category rather than a temporary holding pen.
Fix: make the quarantine count visible on your team dashboard. Set a policy that the count must trend toward zero. Assign ownership of each quarantined test. A test in quarantine is a masked defect, and the longer it stays there, the less anyone remembers the context needed to fix it.

**Pitfall 3: Adding instrumentation that hides the bug (Heisenbug creation)**
The tell: you add a print statement or enable verbose logging to understand a race, and suddenly the test passes consistently. You conclude the bug was a fluke and remove the logging. The bug returns.
Fix: when adding a probe makes the bug disappear, the probe has become evidence about the mechanism, not a debugging aid. Document what the probe revealed (it is a timing-sensitive race that a small delay collapses), then reach for a timing-neutral observation technique — a race detector flag, a sampling profiler, or a structured log with minimal overhead. Never ship the print-statement-as-fix.

**Pitfall 4: Fixing the test instead of the race**
The tell: the fix is entirely in the test file — adding a sleep, retrying the assertion until it passes, or asserting a looser range to accommodate timing variance. The production code is unchanged.
Fix: if the test required a sleep or retry to pass, the production code has a contract violation: it exposes a timing dependency to callers. That dependency will manifest as a real race in production. The fix belongs in the production code: proper synchronization, a clear callback or event that signals completion, or a redesign that eliminates shared mutable state between concurrent actors.

**Pitfall 5: Single-threaded reasoning under concurrency**
The tell: you read the code and say "but the write always happens before the read — look, it's right there on line forty." You are tracing one possible execution path through concurrent code as if it were sequential. The CPU and the compiler are not obligated to execute in source-code order without explicit synchronization.
Fix: when reasoning about concurrent code, enumerate interleavings, not sequences. Ask: what is the weakest possible ordering guarantee on this memory access? What is the latest the write could be observed, even if it was scheduled first? In languages with explicit memory models, consult the model — do not assume sequential consistency.

**Pitfall 6: Treating a stress loop pass as a fix**
The tell: you run the stress loop a thousand times after adding a sleep-based fix, it passes all thousand times, and you ship. Later, under higher load in production, the race reappears.
Fix: a stress loop that passes is necessary evidence, not sufficient evidence. A sleep-based fix merely widens the timing window, it does not close the race. Only a fix that adds proper synchronization or eliminates the shared state can guarantee the race is gone. The stress loop is the tool to verify your fix; the fix itself must be mechanically sound.

---

## Terms used

- **Flaky test** — A test that produces different outcomes (pass or fail) across runs of identical code, without any change to the code under test. Flakiness is always caused by some source of nondeterminism in the test or the code it exercises.

- **Intermittent failure** — A failure that does not occur on every run. Equivalent to "flaky" when used to describe a test; may also describe a production fault that only triggers under specific conditions.

- **Nondeterminism** — The property of a system that can produce different outputs or behaviors from the same input, depending on factors outside the caller's control: thread scheduling, wall-clock time, hash seeds, I/O timing, uninitialized memory.

- **Race condition** — A defect where the correctness of the program depends on the relative timing of two or more concurrent operations, and that timing is not enforced. The program produces incorrect results when the "bad" ordering happens to occur.

- **Data race** — A specific, lower-level form of race condition where two concurrent executions access the same memory location without synchronization, and at least one of the accesses is a write. Data races are undefined behavior in C and C++ and are detectable by race detector tools in Go and other languages.

- **Heisenbug** — An intermittent bug that changes its behavior — disappears, shifts location, or changes frequency — when the programmer attempts to observe it. Named for Werner Heisenberg's observer effect in quantum mechanics. Caused by probes (print statements, debugger attachment, changed optimization level) that alter the timing or memory layout the bug depends on.

- **Observer effect** — The phenomenon where the act of measurement disturbs the system being measured. In software, the probe (logging, breakpoint, assertion) changes timing, memory pressure, or optimization behavior and accidentally alters the conditions the bug requires.

- **Test order dependence** — A property of a test that causes it to pass when run first but fail when run after a specific other test (or vice versa), because the prior test left shared state in a condition the later test did not expect.

- **Shared mutable state** — State (a variable, a database row, a file, a global object) that is accessible to more than one concurrent actor and can be modified. Shared mutable state is the root cause of most race conditions and test order dependence bugs.

- **Seed / PRNG (seedable randomness)** — A pseudorandom number generator (PRNG) that produces a deterministic sequence of values given a fixed starting seed. In tests, fixing the seed makes any test that uses randomness fully reproducible.

- **Frozen / injectable clock** — A clock abstraction that can be set to a fixed value in tests, so that any code calling "get the current time" receives the controlled value rather than the real wall-clock time. Eliminates all time-dependent flakiness in unit tests.

- **Quarantine (flaky test)** — The practice of moving a flaky test to a separate suite that does not block CI, while tracking it as a known defect requiring investigation. Quarantine is a triage measure, not a resolution.

- **Stress test / stress loop** — Repeatedly executing a piece of code under high load, many iterations, or increased concurrency to amplify the probability of an intermittent failure and make it occur on every run for diagnostic purposes.

- **Interleaving** — One possible ordering of the individual operations from two or more concurrent threads or processes. A race condition exists when the program is incorrect under at least one possible interleaving, and the bad interleaving is not prevented by synchronization.

- **Undefined behavior** — In languages like C and C++, an operation whose result is not specified by the language standard (reading uninitialized memory, dereferencing a null pointer, signed integer overflow). The compiler is free to assume undefined behavior cannot occur and will optimize accordingly, producing results that appear random or that change with optimization level.

- **Deterministic vs. intermittent** — A test is deterministic when it produces the same outcome (pass or fail) on every run given the same code. It is intermittent when it sometimes passes and sometimes fails. The goal of flaky-test stabilization is to make the test deterministic.

---

## Going deeper

**Read:** If your language has a race detector, read its documentation thoroughly before debugging any concurrency problem. These tools work by instrumenting memory accesses at compile time and reporting races as they happen, with a description of which threads accessed which memory and in what order. They are the most direct path from "suspected race" to "confirmed race with a stack trace." The instrumentation overhead means they run slower than uninstrumented code, which can itself affect timing-sensitive tests — note this when interpreting results.

**Practice:** Take any test suite you own. Run it in randomized order ten times. If any test fails in a particular ordering but passes in others, you have found a test order dependence. Trace it to the shared state and fix it. This is one of the highest-value debugging exercises available to an intermediate engineer — it builds the instinct for isolation that advanced debugging requires.

**Practice:** Find a piece of concurrent code you own that has no synchronization between a write in one goroutine/thread and a read in another. Wrap the call in a stress loop that runs a thousand iterations in parallel. If the test was green before, watch what happens. Add synchronization. Watch the stress loop go green. This is the complete methodology for race stabilization in a single exercise.

**Bridge to Rung 8:** Once you have classified a flaky failure as a race condition, you face a new problem: the race almost certainly lives in code you did not write, are not familiar with, and cannot step through in a debugger without destroying the conditions that cause it. Rung 8 is about parachuting into unfamiliar code and finding the fault anyway — using call-graph and data-flow tracing, `git blame`, and the pickaxe (`git log -S`) to trace who wrote the racing code, why, and where the synchronization was supposed to be. The race detector gives you two stack traces: the two threads and the two memory accesses. Rung 8 teaches you what to do next when neither of those stacks is yours.
