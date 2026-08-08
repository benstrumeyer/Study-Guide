# Suite Runtime as a First-Class Metric

> **A smoke detector you've taken the battery out of**: a suite slow enough to route around has been effectively disabled — it just hasn't admitted it yet.

**Tier:** Novice  ·  **Lesson handle:** A runtime breakdown of one real suite (total, ten slowest tests, setup vs. assertion time), the top three time sinks by category, and a concrete reduction for each with expected effect.

---

## Intuition

Picture a smoke detector in a rental kitchen. The first month, it fires every time someone toasts a bagel. By the third month the tenant has taken the battery out. The detector is still mounted on the ceiling. It still *looks* like a safety net. But the decision to disable it happened weeks ago, one chirp at a time.

A test suite goes the same way, just more gradually. Nobody holds a meeting and says "we've decided to stop running tests." What actually happens is:

- The suite grows from a two-minute run to a ten-minute run.
- Engineers start skipping the local run before pushing. "CI will catch it."
- CI climbs to thirty-five minutes.
- Now engineers push, immediately context-switch to the next task, and come back to a red build forty minutes later — mentally three problems removed from the code they just wrote.
- Fixing the red build now costs twice as much. People start merging on faith anyway because the cost of a context-switch feels too high.
- Someone proposes skipping the slow tests "just for now." The slow tests never come back.

The smoke detector's battery has been removed. The suite still runs. It just no longer protects anything.

Runtime is the lever. Everything else — isolation, determinism, the quality of your assertions — assumes the suite actually gets run. A suite that isn't run can't catch regressions. That makes runtime load-bearing, not vanity.

---

## What's actually happening

### Feedback-loop economics

There is a psychological threshold somewhere between two and five minutes for a local run. Below it, running the suite before pushing feels like a quick sanity check — a reflex, not a deliberation. Above it, running the suite becomes a decision. Decisions get skipped under pressure, which means under the exact conditions when you most need a safety net.

The threshold is lower than most teams assume. A developer who has to wait eight minutes for a local suite to finish will check Slack, open a new terminal, start the next thing. When the suite finally goes red, they're mentally somewhere else. The context required to interpret the failure — "oh, that's because I was touching the billing module and there's a side effect from the fixture" — has evaporated.

CI compounds this. A CI run that takes forty minutes means the author has long since moved on by the time the build status arrives. The failure lands in a notification that interrupts unrelated work. The author has to reconstruct the context of a change they made an hour ago. The cost of debugging is not just the debugging time; it's the cost of the context switch multiplied by the frequency of failures.

The other compounding factor: suites only grow. New features add new tests. Regressions get regression tests. Nobody removes old tests. A suite that takes two minutes today takes eight minutes in eighteen months if nobody is actively defending the runtime. The slide is slow enough that no single week feels alarming, and by the time it's alarming, the habit of routing around the suite is already baked in.

This is why runtime gets a budget. Not because the budget is inherently sacred, but because without a defended number the suite will drift until it gets routed around, and the routing-around will happen quietly enough that nobody calls it a decision.

### Discipline one: measure, then decide

The most common mistake when a suite is slow is optimizing by feel. "The database tests are probably slow" is a hypothesis. It might be right. It might also be that three seemingly innocuous helper tests each spin up a full application server for a one-line assertion, and those three tests account for forty percent of total runtime while the database tests are actually reasonably fast.

You cannot know until you measure. Every major test runner — Jest, pytest, RSpec, Go's `go test`, JUnit, Vitest — has a way to report per-test timings. The flags and output format differ, but the data is always available. You are looking for:

**Total wall-clock time.** This is the number CI reports. It includes test execution, setup, teardown, and everything else. It is the number to defend.

**Ten slowest individual tests.** Sort the per-test timing output and find the tests at the top. These are your long-pole candidates. One badly written test that takes twelve seconds is worth more attention than fifty tests that each take 0.3 seconds.

**Slowest files or modules.** Individual tests can be misleading if the problem is a shared fixture or a slow module-level setup. Look at which test files are slow in aggregate, not just which individual tests are slow.

**Setup and teardown time versus assertion time.** Some runners can break this down; others require manual instrumentation. The question you are asking is: of the time spent in a slow test, how much is actually running the assertion you care about, and how much is scaffolding? If a test takes eight seconds and the assertion itself is instantaneous, the problem is in the scaffolding.

This is not a one-time measurement. Once you start treating runtime as a metric, you add it to CI output so it's visible on every run. You track it over time so you notice when it starts creeping. You set a threshold that, if crossed, fails the build or at least alerts — the same way you would for code coverage dropping below a floor.

### The usual time sinks

Understanding where time goes is different from knowing what to do about it. Most slow suites have the same handful of root causes.

**Real I/O where a fake would do.** The most common culprit. A test that makes a real HTTP call to a real external service is doing something fundamentally different from a test that verifies your code behaves correctly when an HTTP call returns a given response. The former is testing the external service (and your network, and the external service's current latency). The latter is testing your code. The former takes anywhere from tens of milliseconds to several seconds depending on the service. The latter takes microseconds. Multiply this by several hundred tests that each make one or two external calls and you have minutes of wasted time per run, plus nondeterminism baked into your suite.

The fix is replacing the real call with a fake: a test double, a stub, a mock — whatever your framework calls it. The goal is for the test to control what the external dependency returns, not to see what it actually returns. This does not mean you never test the real integration. You do — but in an integration test, explicitly labelled and run less frequently, not hiding inside what looks like a unit test.

**Oversized fixtures rebuilt per test.** A fixture is the precondition scaffolding a test needs. A small fixture is fine. A fixture that constructs five hundred domain objects, seeds a database with ten megabytes of data, and wires up a full object graph — rebuilt fresh for every individual test in a file — is a time sink. The overhead compounds because it is paid per test, not once per file.

The fix has two flavors. The first is to make the fixture smaller: the test only needs what it actually uses, not a complete sample of the whole domain. The second is to share it across tests that do not mutate it: build it once, run all the read-only tests against it, and only rebuild when a test needs to write. Both apply; usually both are necessary.

**Literal sleeps.** `time.sleep(2)` in a test is almost always wrong. The original author put it there because something was asynchronous and the test was intermittently checking the result before the operation completed. The sleep is a band-aid: it lowers the failure rate without removing the underlying race. It also adds fixed cost to every run, even on fast machines where the operation completes in 200 milliseconds.

```javascript
// band-aid — passes on fast machines, flakes on loaded ones
await sleep(2000);
expect(queue.length).toBe(0);

// real fix — waits for the actual completion signal, no fixed cost
await waitFor(() => queue.length === 0, { timeout: 5000 });
```

Sleeps accumulate. A suite with twenty tests that each sleep for one or two seconds has twenty to forty seconds of completely wasted time in every run. More insidiously, sleeps fail when the machine is slow (the operation takes longer than the sleep) and pass when the machine is fast (the operation completes before the assertion, just as intended). They are both slow and brittle.

The correct fix is to replace the sleep with a proper wait — polling until the condition is true with a reasonable timeout, using event-driven primitives if the framework supports them, or controlling the clock with a fake timer if the test is about time-dependent behavior. Any of these produces a test that is faster on fast machines, more reliable on slow ones, and honest about what it is actually testing.

**Redundant setup.** Before-each hooks that do the same expensive work regardless of what the test actually needs. A suite that spins up a web server in a before-each hook for two hundred tests, when only thirty of those tests actually make HTTP calls, is paying the startup cost one hundred seventy extra times. The setup and teardown time can exceed the assertion time by an order of magnitude.

The fix is to scope setup to only the tests that need it. Most frameworks support nested describe blocks or class-based test grouping precisely so that expensive setup can be shared among a subset of tests. A test that does not need the web server should not pay to start and stop it.

**Accidental end-to-end tests masquerading as unit tests.** This is the most insidious time sink because it hides in plain sight. A test named `test_user_can_update_email` sounds like a unit test. But if it starts the full application, seeds the database, sends an HTTP request through the routing layer, processes the request with real middleware, writes to the real database, sends a real email (or makes a real call to an email service), and then checks the response — that is an end-to-end test. It might take five to fifteen seconds. It might be sitting in the `tests/unit/` directory.

The problem is not that end-to-end tests are bad. They are valuable. The problem is that they are expensive, and when they pose as unit tests they accumulate in large numbers. You end up with a "unit test suite" that runs forty-five minutes and a developer who notices that most of the tests are actually spinning up the full stack. The costs have been hidden under a misleading label.

Finding these tests requires the timing data. A unit test has no business taking more than a few hundred milliseconds at the outer edge. A test that consistently takes several seconds is worth inspecting to see what machinery it is actually starting. When you find these, the right response is either to move them to the integration test suite (where their cost is expected and budgeted) or to refactor them to use fakes so they actually test at the unit level.

### The budget stance

Once you have the measurement and you understand the sinks, you need to make a commitment. The commitment is a number: the total wall-clock time the suite is allowed to take, enforced rather than aspirational.

Why a hard number? Because without one, every new test is individually reasonable. Each new test is a small addition. No individual decision to add a slow test feels like a big deal. But the cumulative effect of individually reasonable decisions is a suite that slides from two minutes to twenty over eighteen months, with no single moment where anyone made a bad choice.

The budget makes the accumulation visible. When the next test pushes the suite over the budget, the question is explicit: is this test worth the runtime it costs, or do we need to refactor it? That is a productive conversation to have. The alternative is having no conversation and discovering three years later that the suite takes an hour.

What should the budget be? That depends on the team and the codebase, but the framing is: what runtime would cause developers to routinely skip the local run? Whatever that number is, your budget should be meaningfully below it. If your threshold for "I'll just push and let CI catch it" is around eight minutes, a five-minute budget gives you room. If your threshold is three minutes, budget for two.

The budget also has to account for growth. A budget set at the current runtime is immediately under pressure. Build in room for new tests so that the budget doesn't immediately become a blocker.

---

## The workflow (copy this)

Follow this sequence when you need to characterize and reduce a suite's runtime. Do not skip to optimization without the measurement steps — you will optimize the wrong thing.

1. **Enable per-test timing output.** Find the flag in your test runner that reports time per test. Run the full suite locally with that flag. Capture the output.

2. **Sort by slowest test.** Take the per-test output and sort it by descending time. Write down the ten slowest individual tests and their times.

3. **Identify slowest files or modules.** Aggregate the times by file. Some runners report this directly; otherwise sum the per-test times manually. Write down the three to five slowest files.

4. **Estimate setup/teardown versus assertion time for the top offenders.** For each of the ten slowest tests: read the test code and its before/after hooks. Ask: of the time this test takes, how much is scaffolding? If the test has a large fixture, a real network call, or a sleep, tag it.

5. **Categorize each slow test into a sink type.** Use the five categories: real I/O, oversized fixture, sleep, redundant setup, accidental E2E. Most slow tests fall cleanly into one category. Some fall into two.

6. **Pick the top three time sinks by total time, not by count.** If there are twenty slow tests but fifteen of them are the same accidental-E2E pattern, that one pattern is your top sink. Concentrate effort where the total time is greatest.

7. **For each sink, identify the concrete reduction.** Real I/O: introduce a fake. Oversized fixture: scope it or share it. Sleep: replace with a proper wait. Redundant setup: move setup to a narrower scope. Accidental E2E: move to integration suite or refactor to unit level.

8. **Apply one reduction at a time and re-measure.** Make the change. Run the suite again with timing output. Record the new total. Verify the total went down by roughly the expected amount. If it did not, investigate why before moving to the next reduction.

9. **Set a runtime budget.** Once you have trimmed the obvious fat, write down the runtime target the suite should stay under. Store it somewhere the team can see it — in the CI configuration, in a comment in the test suite config, in the team's working agreements. Enforce it: configure CI to surface the runtime prominently, and treat a runtime regression as something that requires justification.

10. **Add runtime to your CI output.** Make sure every CI run reports total suite time visibly so regressions are noticed quickly, not discovered weeks later.

---

## Produce the artifact

The artifact for this lesson is a runtime breakdown document — a structured record of where your suite's time actually goes and what you are going to do about it. Fill in the template below for one real suite you have access to.

```
# Suite Runtime Breakdown
Date: ____________
Suite: ____________ (name/path)
Runner: ____________ (Jest / pytest / RSpec / go test / etc.)
Total wall-clock time: ____________

---

## Ten Slowest Tests

| Rank | Test Name / File | Time (s) | Sink Category |
|------|-----------------|----------|---------------|
| 1    |                 |          |               |
| 2    |                 |          |               |
| 3    |                 |          |               |
| 4    |                 |          |               |
| 5    |                 |          |               |
| 6    |                 |          |               |
| 7    |                 |          |               |
| 8    |                 |          |               |
| 9    |                 |          |               |
| 10   |                 |          |               |

Sink categories: real-I/O | oversized-fixture | sleep | redundant-setup | accidental-E2E

---

## Three Slowest Files / Modules

| File | Cumulative Time (s) | Dominant Sink |
|------|---------------------|---------------|
| 1.   |                     |               |
| 2.   |                     |               |
| 3.   |                     |               |

---

## Setup/Teardown vs. Assertion Split (for top three slow tests)

Test 1: ________________________________
  Total time: ______  Setup/teardown: ______  Assertion: ______
  Notes: ____________________________________________

Test 2: ________________________________
  Total time: ______  Setup/teardown: ______  Assertion: ______
  Notes: ____________________________________________

Test 3: ________________________________
  Total time: ______  Setup/teardown: ______  Assertion: ______
  Notes: ____________________________________________

---

## Top Three Time Sinks (by total time, not count)

### Sink 1: __________________________ (category: _______________)
Tests affected: ____________
Total time attributable: ____________
Concrete reduction: ____________________________________________
Expected effect: ____________________________________________
After-reduction measured time: ____________ (fill in after applying)

### Sink 2: __________________________ (category: _______________)
Tests affected: ____________
Total time attributable: ____________
Concrete reduction: ____________________________________________
Expected effect: ____________________________________________
After-reduction measured time: ____________

### Sink 3: __________________________ (category: _______________)
Tests affected: ____________
Total time attributable: ____________
Concrete reduction: ____________________________________________
Expected effect: ____________________________________________
After-reduction measured time: ____________

---

## Runtime Budget

Current total (after reductions): ____________
Budget target: ____________
Enforcement mechanism: ____________ (CI threshold / visible metric / team agreement)
Next review date: ____________
```

Fill every cell. The value of this document is precision: "our accidental-E2E tests account for four minutes out of nine total" is actionable. "The suite is slow" is not.

---

## Pitfalls

**Pitfall 1: Declaring the suite slow without measuring.**
The tell: the team agrees the suite is slow and someone proposes a solution — usually "let's parallelize" or "let's skip the slow tests" — without anyone having looked at timing data.
Fix: Parallelization (rung 5) and test selection (rung 6) are real tools, but they apply force uniformly across all tests. If three specific tests are burning four minutes between them, the right answer is to fix those three tests, not to shard the suite into four machines. Always measure first. The data will surprise you.

**Pitfall 2: Optimizing a test that is not the long pole.**
The tell: you notice a test takes 800 milliseconds, which feels slow, and spend two hours refactoring it. The suite's total runtime barely changes.
Fix: Sort by time, work from the top of the list. The long-pole test — the single test or cluster of tests that dominates runtime — is where the leverage is. An 800-millisecond test that is not in the top ten is not worth the engineering time. A twelve-second test that is hiding in a helper file is.

**Pitfall 3: Replacing a sleep with a longer sleep.**
The tell: a test flakes intermittently, someone increases the sleep from 500 milliseconds to two seconds, the flake rate drops, and the fix is considered done.
Fix: A longer sleep is not a fix. It is the same band-aid with a slightly higher success rate, plus it just added 1.5 seconds to every run of that test. The actual fix is removing the dependency on real time: use a proper async wait, mock the clock, or structure the code so the operation is synchronous in tests. If you do not have time to fix it now, put a comment saying "this sleep is a band-aid, it should be replaced with X" — so the next person does not mistake it for intentional design.

**Pitfall 4: Rebuilding a heavy fixture per test when it only needs to be built once.**
The tell: a test file has a before-each hook that constructs a large object graph or seeds a database table. Every test in the file pays the construction cost even though most tests only read from the data.
Fix: Identify which tests in the file mutate the fixture and which only read from it. The read-only tests can share a single construction (before-all or class-level setup). The mutating tests either get isolated copies or clean up after themselves. This is often the highest-leverage fix in a fixture-heavy suite because the savings multiply by the test count.

**Pitfall 5: Letting integration tests accumulate in the unit test directory.**
The tell: the "unit" test suite takes twenty minutes on a modern machine, and when you sample ten slow tests at random, several of them are starting the full application.
Fix: Establish and enforce a convention for test labels or directories — unit versus integration versus end-to-end — with clear definitions and ideally separate run commands. When a test is found that violates its label (i.e., it is labelled unit but it spins up real infrastructure), either refactor it to actually test at the unit level or move it to the integration suite. The labelling discipline matters because it sets expectations about cost and determines which tests run on which triggers.

**Pitfall 6: Having no defended runtime budget.**
The tell: when asked "what is the suite allowed to take?", nobody knows — or the answer is "whatever it takes now." The suite's runtime is tracked informally at best, and nobody has a sense of the trend over the past six months.
Fix: Write the number down. Put it in the CI configuration as a visible metric. Set a threshold that alerts or fails if it is crossed. The number does not have to be aggressive — it just has to exist and be owned. Without it, the slide is invisible until the damage is done.

---

## Terms used

- **Suite runtime:** The total wall-clock time a test suite takes to run end to end. A first-class metric because a suite slow enough to route around stops protecting the codebase.

- **Feedback loop:** The cycle from introducing a change to learning whether it broke something. Runtime is the most direct lever on the tightness of the loop.

- **Runtime budget:** A defended target for how long the suite may take, enforced because suites naturally grow slower as the codebase grows and new tests are added.

- **Time sink:** A category of wasted suite time. The five common sinks are real I/O, oversized fixtures, literal sleeps, redundant setup, and accidental end-to-end tests.

- **Fixture:** Predefined setup data or objects a test depends on. Oversized fixtures rebuilt per test are among the most common runtime culprits.

- **Setup/teardown:** The work done before and after each test to establish and clean up its state. Often a larger fraction of test time than the assertion itself.

- **Sleep:** A literal fixed wait inserted into a test. A band-aid that slows the suite and only lowers (not removes) a flake's failure rate.

- **Accidental end-to-end test:** A test that spins up far more real machinery than its name implies, inflating runtime while posing as a unit or integration test.

- **Long pole:** The single test, file, or shard that finishes last and therefore determines total run time. Finding and attacking the long pole is more valuable than optimizing tests that are not on the critical path.

- **Wall-clock time:** Real elapsed time from start to finish, as distinct from CPU time. CI reports wall-clock time; that is the number users experience.

- **Hermetic test:** A test whose result depends only on its own explicit inputs, not on the surrounding world. Hermetic tests are typically also faster because they do not wait on external systems.

- **Parallelism:** Running multiple tests concurrently on one machine's cores, typically via worker processes. Covered in rung 5 as the next lever to pull after trimming fat.

- **Sharding:** Splitting a suite into disjoint slices run across multiple machines or CI jobs, with results combined at the end. Also covered in rung 5.

---

## Going deeper

**Read:**
The timing output your test runner already produces is the starting point. Read your runner's documentation for the flag that enables per-test timing — most runners have one. Beyond raw timing, look for documentation on your runner's support for before-all versus before-each scoping: understanding that distinction is central to fixing the oversized-fixture sink.

**Practice:**
Run your current suite with timing output and fill in the runtime breakdown template above. Do not do anything else until the template is complete. The act of filling it in — especially the "setup vs. assertion time" section for the top offenders — routinely surfaces the dominant sink within thirty minutes.

Once you have identified your top three sinks, pick the one with the largest total time and apply one concrete reduction. Re-measure before touching the others. Getting a feel for how closely your expected effect matches the actual effect is a skill, and it develops faster when you change one variable at a time.

**Bridge to rung 5 — Parallelization and Sharding:**
After this lesson you know how to find and trim wasted time inside individual tests. Rung 5 asks a different question: once the fat is trimmed, can you buy more speed by running tests at the same time?

Parallelization and sharding apply force uniformly — they speed up everything without requiring you to understand why any individual test is slow. That makes them powerful, but they have their own costs: a shared database accessed by parallel workers contends and corrupts; a fixed runner-startup overhead means too many shards makes a run slower, not faster. Rung 5 is about knowing when to throw hardware at the runtime (after the fat is trimmed) and how to do it without creating new isolation problems in the process.

Rung 4 and rung 5 are complementary, not alternatives. Trim the fat first, then parallelize what remains. In that order you get compounding gains. In the reverse order, you pay the overhead of parallelization on a suite that still contains eight-second sleeps and accidental end-to-end tests — and you wonder why the speed-up was smaller than expected.
