# Designing the Whole Suite as a System

> **A suite is a budget, not a pile**: every test you add either earns its keep or silently erodes the system that catches your bugs.

**Tier:** Advanced  ·  **Lesson handle:** Design the tiered pipeline for a real project — what runs on save, commit, merge, and nightly with a rough time budget per tier — then document one flaky test's quarantine-and-root-cause plan and name two redundant/low-value tests you'd delete and why.

---

## Intuition

Picture a professional kitchen at dinner service. On the near end of the line you have cold stations: plating garnishes, assembling salads, slicing bread. These are fast, cheap, and give the expeditor instant feedback — if something looks wrong here you know in seconds and nothing expensive has been wasted. In the middle you have the sauté station: still fast but now there's heat and timing involved; mistakes here cost a few minutes and a few dollars of protein. At the far end sits the oven: it commits to a long cook time, ties up equipment, and by the time you pull a roast out overcooked there's no recovering it.

The rule on every kitchen line is the same: run every dish past the cheap, fast stations first. You never skip cold-check to go straight to the oven. You stage quality gates in order of cost.

A test suite is a kitchen line. Your millisecond unit tests are the cold station — instant, cheap, fine-grained, easy to fix when they flag something. Your integration tests are the sauté station — a bit slower, a bit more expensive to debug, but they check real wiring. Your end-to-end tests are the oven — slow, expensive, hard to diagnose when something goes wrong. The rule is identical: run cheap signals first, expensive ones only when cheap ones pass.

Now add one more wrinkle to the kitchen analogy: what happens when a timer stops working? The cook can't tell when the oven has been running long enough. They start guessing. Confidence evaporates and the whole kitchen stops trusting the signals it depends on. That is exactly what a flaky test does to your suite — not just the one test that flickers, but the entire build. Once the team learns that a red CI can be "just flakiness," they start ignoring red. A suite that's ignored catches nothing.

Designing the whole suite as a system means thinking about feedback time, trust, and economics simultaneously — not test by test, but as an engineered whole.

---

## What's actually happening

### The four-tier pipeline

A well-designed suite doesn't run all its tests at all times. It runs the right tests at the right moment. The natural breakpoints correspond to the moments in a developer's day when they're paying attention and can act on feedback cheaply.

**Tier 1 — On save (milliseconds to low seconds)**

This tier runs while the developer is still looking at the code they just wrote. It must be fast enough to feel like a linter: near-instant. The only tests that belong here are the fastest unit tests — pure-logic tests with no I/O, no network, no filesystem, no database. Think: a function that calculates a discount amount, a parser that turns a string into a data structure, a validator that checks an email format. If any test at this tier takes more than a few hundred milliseconds it creates friction that causes developers to disable the whole tier and defeat the purpose. Target: sub-five-second total for the tier-1 set, ideally under two.

Most developers run this tier via a watch mode in their test runner — the suite quietly re-runs whenever a file is saved and surfaces results inline. The feedback loop is so tight that failures feel like compiler errors: immediate, obviously connected to the change just made, trivially fixable before your hands even leave the keyboard.

**Tier 2 — On commit or pre-push (seconds to low minutes)**

This tier runs when the developer is about to share work with the repository. The audience is broader: now you're checking that your local-machine assumptions hold in a more complete environment. You can afford more tests here — a wider unit-test set, the fastest integration tests, smoke tests that spin up a service and make one round-trip call. The budget is usually one to three minutes for a medium-sized project. If it tips past five minutes, developers start skipping it with `--no-verify` or pushing anyway and hoping CI catches it; you've lost the tier.

**Tier 3 — On merge to main (minutes to low tens of minutes)**

Now you're running on CI against the integrated codebase. This is where the bulk of your integration tests live, component-level tests, contract tests, and the faster slice of your end-to-end tests. The goal is to block merges that would break the main branch. Budget varies by project — a 10-to-15-minute merge check is generally tolerable; 30 minutes starts to pile up queue lag that creates its own dysfunction (developers batch their pushes to avoid waiting, making merges larger and harder to diagnose). Parallelize aggressively here: the wall-clock budget is what matters, not total test count.

**Tier 4 — Nightly or scheduled (minutes to hours)**

This is where you put tests that are too slow, too resource-hungry, or too environmental to run on every merge: full end-to-end user journey tests, load and performance tests, tests against third-party sandboxes, long-running fuzz runs, tests that spin up production-representative infrastructure. The feedback latency is high — if a nightly test catches something, the offending commit may already be twelve hours in the past. That's fine as long as you're clear about what the tier is for: it's a canary net for slow-moving regressions, not a blocker for daily work.

```mermaid
flowchart TD
    A["Save<br/>(fast unit tests, ms)"] -->|pass| B["Commit / pre-push<br/>(wider unit + fastest integration)"]
    A -->|fail| A1["Fix locally before continuing"]
    B -->|pass| C["Merge to main<br/>(integration + contract + fast e2e)"]
    B -->|fail| B1["Fix before push"]
    C -->|pass| D["Nightly<br/>(full e2e, load, fuzz)"]
    C -->|fail| C1["Block the merge"]
    D -->|fail| D1["File issue, investigate next day"]
```

*Each tier only runs once the cheaper tier upstream is green — fail fast on the signal that's cheapest to produce.*

### The slide toward "too slow to run"

The slow slide is the most insidious failure mode in suite design. It happens incrementally, over months, as new tests are added without old ones being pruned or tiered. One week the merge check takes 11 minutes; nobody minds. Six months later it's 40 minutes. By then, developers have stopped running tier-2 checks locally because "CI catches it anyway." But CI is now so slow that the queue is always backed up, so people stop waiting for green and start merging anyway. Tier-3 failures start getting treated as tier-4 (known, investigate later). Eventually bugs reach production that the suite theoretically covered — they just weren't caught in time.

The root of the slide is a missing budget. If you don't write down "tier-3 must complete in under 12 minutes," nobody has grounds to push back on the test that adds four minutes. The budget is the forcing function for every other discipline: it makes you parallelize, it makes you tier correctly, it makes you prune.

```yaml
# ci-budgets.yml — enforced by the pipeline, not aspirational
tiers:
  save:    { max_seconds: 5,    suite: unit-fast }
  commit:  { max_seconds: 180,  suite: unit-full+integration-fast }
  merge:   { max_seconds: 900,  suite: integration+contract+e2e-smoke }
  nightly: { max_seconds: 7200, suite: e2e-full+load+fuzz }
```

### Flakiness as a first-class defect

Flakiness — a test that fails intermittently without any code change — is not a nuisance. It is an architectural defect in your safety net. Here is why: a reliable test suite trains the team to treat red as meaningful. "Build is red? Something is broken, stop and fix it." A flaky suite trains the team to treat red as noise. "Build is red? Probably just flakiness, click retry." Once that behavior is established, a genuinely broken build will be clicked past too, especially late on a Friday. The suite still runs, it still costs money and time, but it has lost the thing that made it valuable: unconditional trust.

One reliably-flaky test can poison the whole build's credibility. That is not hyperbole — it's how humans calibrate signal-to-noise. If 5% of your builds are false failures, you cannot trust a 95% pass rate.

### The quarantine-root-cause-deflake-or-delete loop

When a test goes flaky, the worst response is to retry it automatically and move on. The second-worst response is to delete it immediately. The right response is a three-step protocol:

**Step 1: Quarantine.** Move the flaky test to a non-blocking tier immediately — nightly, or a separate quarantine suite that runs but doesn't block merges. This stops the bleeding. The rest of the team can trust the build again. The flaky test is still running (so you can observe it), it just isn't holding anyone hostage.

**Step 2: Root-cause.** Flakiness almost always comes from one of a small set of sources:

- *Timing and concurrency* — a test that asserts something happened "eventually" and uses a fixed sleep rather than a proper wait condition. When the machine is under load, the sleep isn't long enough.
- *Ordering dependence* — a test that passes when run after test A (because A sets up state the flaky test silently depends on) and fails in isolation or in a different order.
- *Shared mutable state* — a global variable, a singleton, a database row, or an in-memory cache that one test modifies and a later test reads without a reset in between.
- *Real network or real clock* — a test that calls an actual external service or checks `new Date()` against a hardcoded expectation. Both are outside your control.
- *Resource contention* — tests running in parallel fighting over the same port, the same temp file, the same row in a shared database.

Diagnosing flakiness is detective work. Run the test in isolation — does it still fail? Run it in random order many times — does it fail only after certain other tests? Introduce artificial load — does it fail more? Each answer narrows the source.

**Step 3: Deflake or delete.** If you can fix the root cause (replace the sleep with a proper wait, add a setup/teardown that resets shared state, inject a fake clock), deflake it and move it back to the main suite. If the test is testing something that a higher-level test already covers, or if the cost of making it deterministic exceeds its bug-catching value, delete it. Don't leave it in the quarantine suite as permanent resident. Quarantine is a hospital, not a retirement home.

```mermaid
stateDiagram-v2
    [*] --> Flaky: fails without a code change
    Flaky --> Quarantined: moved to non-blocking tier
    Quarantined --> RootCausing: investigate nondeterminism
    RootCausing --> Deflaked: cause found and fixed
    RootCausing --> Deleted: not worth fixing
    Deflaked --> [*]: rejoins the blocking suite
    Deleted --> [*]
```

*A flaky test is in exactly one state at a time — quarantine stops the bleeding, it never substitutes for root-causing.*

### Isolation and determinism as prerequisites for parallelism

The primary lever for improving tier-3 wall-clock time is parallelism: running tests concurrently across multiple workers. But parallelism only works if tests are isolated and deterministic. A test that shares a database row with another test cannot run in parallel with it — the two tests will corrupt each other's setup. A test that depends on global singleton state set by a previous test will fail non-deterministically when the execution order changes across workers.

Isolation means: each test owns its world. It sets up everything it needs in an arrange phase, and it doesn't assume any state from tests that ran before it. Teardown (or scope-limited setup) ensures state is cleaned up so the next test inherits a blank slate.

Determinism means: given the same code and the same setup, the test produces the same result every time, regardless of which machine it runs on, what time it is, what other tests ran before it, or how many concurrent workers are in play.

These two properties are related. A test that is isolated is almost always deterministic. A test that is deterministic can run in parallel. Parallelism is the payoff of the discipline — you earn fast wall-clock times by doing the boring work of writing proper setup/teardown.

### Test data management

A common source of both flakiness and ordering dependence is shared test data. When multiple tests read from the same database rows, those rows become an implicit shared contract. When one test modifies those rows, other tests break. When someone updates the seed data to fix one test, three others start failing.

The cleaner model is for each test to create the data it needs as part of its own arrange phase and clean up — or use a transaction that rolls back — at the end. For expensive-to-setup data (complex object graphs, large datasets), a factory pattern that returns a fresh instance per test call does the job. The cost is usually small; the payoff in isolation and parallelizability is large.

For end-to-end tests that spin up full environments, ephemeral environments — short-lived environment instances provisioned for a test run and destroyed afterward — eliminate shared-data problems at the infrastructure level. They're more expensive to provision but they trade resource cost for elimination of an entire class of flakiness.

### Pruning: weighing maintenance cost against bug-catching value

Every test has two costs: the cost to run it (time, compute, flakiness risk) and the cost to maintain it (updating it when production code changes, debugging it when it fails for unrelated reasons, reading it to understand what it covers). And every test has one potential benefit: catching a regression or design mistake.

A test earns its keep when its expected bug-catching value over its lifetime exceeds its expected maintenance burden. Tests that don't earn their keep should be deleted. This sounds obvious but is rarely practiced, because tests feel like an asset — more tests feels like more safety — and deleting a test feels like a loss. The reality is that a redundant or low-value test actively degrades the suite by slowing it down, adding maintenance overhead, and (if it's flaky) eroding trust.

The two most common categories of prunable tests:

*Redundant low-level tests that are already covered at a higher level.* If you have thorough integration tests that exercise a code path end-to-end, and you also have fifty unit tests testing every private method that path calls, the unit tests may be pure overhead. They will break on every refactor of internal structure (because they test implementation, not behavior — revisit Rung 4), but they won't catch anything the integration tests don't catch. When you redesign the internals, you'll spend more time updating these tests than writing new code.

*Change-detector tests.* Tests that assert the current implementation's shape rather than its behavior. These tests break whenever the implementation changes, even when the behavior is correct. They provide a false sense of coverage (they run, they might even pass) while doing none of the actual regression-detection work. They're a net negative.

Pruning is how you prevent the pyramid from inverting over time. An unpruned suite accumulates redundant low-level tests, slow integration tests that were written speculatively, and end-to-end tests that were added when someone didn't trust lower-level coverage. Over years, it drifts toward the ice-cream cone without anyone deciding to build the ice-cream cone.

### How this compounds Rungs 4, 6, and 7

Rung 4 taught you to test observable behavior, not implementation detail — so that tests survive refactoring. Rung 6 taught you what not to test — so that you spend effort on meaningful cases, not trivial pass-throughs. Rung 7 taught you to choose the right level for each test — so that you buy maximum confidence per dollar. Rung 8 combines all three into an engineered whole: a suite where every test is at the right level (Rung 7), testing the right thing (Rung 4), spending effort where it matters (Rungs 5 and 6), organized into a tiered pipeline with time budgets, maintained against flakiness as a defect, and regularly pruned to keep the economics healthy.

The difference between a developer who knows the principles and an engineer who operates at this rung is that the engineer can look at the whole suite — its run time, its flakiness rate, its tier distribution — and diagnose what's wrong and what to do about it. That is a design skill, not just a testing skill.

---

## The workflow (copy this)

**Goal:** A suite that is fast enough to trust, reliable enough to trust, and lean enough that both properties hold six months from now.

1. **Map your test inventory by level.** Produce a rough count of tests at each level (unit / integration / e2e) and note approximate run times for each tier as it currently runs. This is your baseline.

2. **Identify your current "too slow" thresholds.** Ask: where does feedback time currently force developers to skip a tier or wait for CI? That breakpoint is your first problem to solve.

3. **Define time budgets for each tier.** Write them down explicitly. Tier 1: under 5 seconds. Tier 2: under 3 minutes. Tier 3: under 15 minutes (adjust for your project size). Tier 4: hours is fine, document what it covers.

4. **Assign tests to tiers.** Any test that blows the tier-1 budget gets moved to tier 2. Any test that blows the tier-2 budget gets moved to tier 3. Any test that cannot realistically run in tier 3's budget goes to nightly. Tests that have no tier home and can't be parallelized get a note: candidate for pruning.

5. **Identify flaky tests.** Review recent CI history: what tests have failed without a corresponding code change? List every flaky test you know of. For each one, write down: quarantine immediately (move to non-blocking tier), assign someone to root-cause it, and set a deadline: deflake or delete within two weeks.

6. **Audit for ordering dependence and shared state.** Run your tier-2 or tier-3 suite in random test order (most runners support a `--randomize` flag or equivalent). Any test that fails now but didn't before is order-dependent. Find the shared state and add proper setup/teardown.

7. **Enable parallelism.** With isolation established, turn on parallel workers in your CI configuration for tier-3. Start with a small worker count and verify the flakiness rate doesn't increase (if it does, you haven't fully isolated yet).

8. **Prune.** For each test tier, look for: redundant low-level tests already covered by integration tests above them, change-detector tests asserting implementation shape, tests for code that no longer exists or is trivially simple, tests for third-party code you don't own. Propose deletions with reasoning; get a second set of eyes if the team is risk-averse.

9. **Document and socialize the pipeline design.** Write one page (or a short section of your CONTRIBUTING doc) that names the four tiers, their budgets, and how to run each one locally. This makes the design explicit so future tests get placed correctly at the time of writing, not audited into the right place months later.

10. **Set a regular pipeline health review.** Briefly — even five minutes in a team meeting every month — look at: has tier-3 time grown? Are there new quarantined tests? Have old quarantined tests been resolved? The suite decays unless someone is watching it.

---

## Produce the artifact

This is the document you produce at the end of this lesson. Fill it in for a real project you're working on or have recently worked on.

```markdown
# Test Suite Pipeline Design — [Project Name]

## Tiered Pipeline

| Tier | When it runs | What's included | Time budget | How to run locally |
|------|--------------|-----------------|-------------|-------------------|
| 1 — Save | On file save (watch mode) | [e.g., fast unit tests, pure logic, no I/O] | < 5 s | `npm test -- --watch` |
| 2 — Commit | Pre-push hook | [e.g., full unit suite, fastest integration tests] | < 3 min | `npm test` |
| 3 — Merge | CI on PR to main | [e.g., all integration tests, component tests, fast e2e smoke] | < 15 min | `npm run test:ci` |
| 4 — Nightly | Scheduled CI (e.g., 2 AM) | [e.g., full e2e, load tests, third-party sandbox tests] | < 2 hr | `npm run test:nightly` |

## Current Pipeline Health

- Tier 1 actual run time: ___
- Tier 3 actual run time: ___
- Number of known flaky tests: ___
- Flakiness rate on tier-3 (% of builds with at least one false failure): ___

---

## Flaky Test Quarantine-and-Root-Cause Plan

**Test:** [Full name/path of the flaky test]

**Symptom:** [What failure message appears; under what conditions it seems to fail — certain machines, certain times, after certain other tests]

**Quarantine action taken:** [Moved to non-blocking nightly suite on DATE. No longer blocking merges.]

**Root-cause investigation:**

- [ ] Ran test in isolation 20 times — fails Y/N: ___
- [ ] Ran suite in randomized order — fails in some orders Y/N: ___
- [ ] Checked for shared mutable state (global vars, DB rows, in-memory singletons): ___
- [ ] Checked for fixed sleeps / time-dependent assertions: ___
- [ ] Checked for real network calls: ___
- [ ] Checked for shared filesystem/port usage: ___

**Root cause identified:** [e.g., "Test assumes DB is in clean state but shares a user row with AuthTest#login — if AuthTest runs first and modifies the row, this test sees stale data."]

**Resolution:** [ ] Deflake by: [describe fix]   OR   [ ] Delete because: [justify]

**Deadline:** [DATE — two weeks from quarantine]

---

## Pruning Candidates

### Deletion 1

**Test:** [Name/path]

**Why it's low-value or redundant:**
[e.g., "This test asserts the internal structure of UserMapper's `toDto` method — it breaks every time we rename a private field, even when the public API is unchanged. The integration test UserControllerTest#getUser already covers the same behavior from the contract level. Deleting this test reduces maintenance cost and removes a change-detector with zero loss of coverage."]

**Risk of deleting:** [e.g., Low — the behavior is fully covered by UserControllerTest#getUser and PaymentFlowTest#checkoutSummary.]

**Decision:** [ ] Delete  [ ] Keep (reason: ___)

---

### Deletion 2

**Test:** [Name/path]

**Why it's low-value or redundant:**
[e.g., "This e2e test covers a user journey that is also covered step-by-step by three integration tests that run in tier 3. The e2e version adds four minutes to the nightly suite and has been flaky twice in the last month due to a third-party sandbox being slow. The integration tests catch the same regressions with better failure localization."]

**Risk of deleting:** [e.g., Medium — need to verify the three integration tests cover the edge case in step 4 of the journey before deleting. Check coverage map.]

**Decision:** [ ] Delete after verifying coverage  [ ] Keep (reason: ___)
```

---

## Pitfalls

**Pitfall 1: No written time budgets**
*The tell:* Teams say "CI takes too long" but nobody can say what "too long" means, so there's no forcing function to parallelize, re-tier, or prune. New slow tests are added with no accountability.
*Fix:* Write the budgets in a CONTRIBUTING doc or README before they're violated. "Tier 3 must complete in under 15 minutes." Now anyone who adds a test that pushes it to 16 minutes has a concrete negotiation to have.

**Pitfall 2: Retrying flakes instead of root-causing them**
*The tell:* Your CI configuration has `retry: 2` (or equivalent) on all tests, or engineers click "re-run failed jobs" as a first reflex. Flaky tests have been on the flaky list for months without resolution.
*Fix:* Retries mask flakiness rather than fixing it. Allow at most one retry to distinguish a genuine infrastructure hiccup from a code-level flake — and log every retry so flakiness is visible. Quarantine-root-cause-deflake-or-delete is the only sustainable response.

**Pitfall 3: Order-dependent tests**
*The tell:* The suite passes reliably in the default order but starts producing mysterious failures when you enable parallel execution or when someone adds a test in a new file that runs earlier alphabetically.
*Fix:* Run your suite in randomized order periodically (add it to a nightly or a monthly manual run). Any failure that appears is an ordering bug. Find the shared state and add proper per-test setup/teardown. Treat ordering bugs with the same urgency as flakiness — they are the same defect.

**Pitfall 4: Never pruning**
*The tell:* The suite has grown steadily for two years with no deletions. Everyone treats test count as an asset. Tier-3 run time has nearly doubled in the last year. Developers mention "all those old tests" when the topic of refactoring comes up.
*Fix:* Establish a pruning habit. On any refactor, ask: "Are there unit tests testing implementation details I'm removing?" Delete them. In quarterly suite health reviews, look for change-detector tests, tests for deleted code, and redundant low-level coverage. Deleting a redundant test is not a loss of safety — it's maintenance of a reliable safety net.

**Pitfall 5: Running everything everywhere**
*The tell:* Tier 1 includes integration tests. The pre-push hook runs e2e tests. Every tier is the same list of tests run in the same environment, just triggered at different moments.
*Fix:* Differentiation between tiers only exists if the tests assigned to each tier are actually different. Tier 1 should contain only tests that are worthless to run slower than that — not all tests. The point is to match the cost of the test to the cost of the moment, so that cheap signals get cheap run times and expensive tests only run when their cost is justified.

**Pitfall 6: Treating the quarantine suite as permanent**
*The tell:* The quarantine suite has tests that were added six months ago and have never been touched. Every sprint someone says "we should fix those" and it never happens. The quarantine suite has grown larger than the main suite.
*Fix:* Quarantine is an emergency measure with a deadline, not a place to park problems indefinitely. Set a policy — two weeks to resolve — and enforce it in sprint planning. A test that has been in quarantine for two months with no resolution is almost certainly less valuable than the maintenance cost of keeping it. Delete it and write a better test if the behavior matters.

---

## Terms used

- **Suite as a designed system** — The perspective that a test suite is an engineered artifact with deliberate structure, budgets, and health criteria, not simply an accumulated collection of test files.

- **Feedback time / feedback loop** — How long it takes from writing code to seeing a test result. Shorter feedback loops at earlier development stages allow cheaper, faster correction.

- **Tiered pipeline (save/commit/merge/nightly)** — An organizational pattern that assigns tests to execution stages based on speed and cost, so that cheap signals run first and expensive ones run only after cheap ones pass.

- **Fail fast on cheap signals** — The principle that the cheapest, fastest tests should run earliest so that failures surface before more expensive checks are invoked.

- **Flakiness / flaky test** — A test that produces different pass/fail results across runs without any change to the code under test, almost always caused by some form of nondeterminism.

- **Quarantine** — The practice of moving a flaky test to a non-blocking tier so it no longer prevents merges while root-cause investigation proceeds.

- **Root-cause / deflake / delete** — The three-outcome resolution for a quarantined test: find and fix the nondeterminism (deflake), or determine the test costs more than it catches and remove it (delete).

- **Nondeterminism (time, randomness, ordering)** — Sources of unpredictable behavior in tests: depending on the wall clock, using unseeded randomness, or implicitly relying on execution order.

- **Shared mutable state** — State (in-memory, database, filesystem, environment variable) that is readable and writable by more than one test, creating implicit ordering dependencies and parallelism hazards.

- **Test isolation** — The property that a test sets up everything it needs and leaves no side effects for subsequent tests; isolated tests are independent of run order and can be parallelized.

- **Determinism** — The property that a test produces the same result given the same inputs and code, regardless of timing, machine, or other concurrently running tests.

- **Parallelization** — Running multiple tests simultaneously across workers or processes to reduce wall-clock time. Requires isolation and determinism to be safe.

- **Test data management** — The practice of controlling how tests create, use, and clean up the data they depend on, to prevent shared-data coupling and ordering dependence.

- **Ephemeral environment** — A short-lived environment provisioned for a single test run and destroyed afterward, eliminating shared-data problems across test runs.

- **Pruning tests / redundant test** — The practice of removing tests whose maintenance cost exceeds their bug-catching value, including tests that duplicate coverage already provided at a higher level.

- **Maintenance cost vs bug-catching value** — The economic frame for evaluating an individual test: how much effort does it require to keep up with production code changes, versus how likely it is to catch a real regression?

- **Change-detector test** — A test that breaks whenever implementation structure changes even when behavior is correct; it asserts implementation detail rather than observable behavior and provides false coverage signals.

- **Feedback-time budget** — An explicit maximum allowed wall-clock time for a tier of the test pipeline, serving as a forcing function for tiering, parallelism, and pruning decisions.

- **Flakiness policing / quarantine SLA** — A team policy that specifies how quickly a flaky test must be quarantined after detection and how long it may remain in quarantine before resolution is required.

- **Marginal test value** — The incremental bug-catching benefit of adding one more test, weighed against its run-time and maintenance cost.

---

## Going deeper

**Read:**
- Kent Beck's writings on the economics of testing discuss the maintenance-cost framing in practical terms.
- The Google Testing Blog has several posts on flakiness at scale — search for "flaky tests" in their archive — that describe real quarantine and root-cause workflows at large codebases.
- Charity Majors and others writing on observability-vs-testing tradeoffs will prime you for Rung 9's perspective on where pre-merge testing should stop.

**Practice:**
- Pull up your current CI configuration and measure tier-3 actual run time. Write down the time budget you'd want. If they differ, identify the three biggest contributors to the gap.
- Run your test suite with randomized test ordering (check your runner's docs for the flag). Investigate any new failures you see.
- Find one test that hasn't caught a bug in the last year and that duplicates coverage from a higher-level test. Make the case — in writing — for deleting it, including the risk assessment. Then delete it.

**Bridge to Rung 9:** This lesson treats the suite as a designed system in isolation — as if the suite is the whole safety net. Rung 9 zooms out further and asks: what is the right shape of the *entire* safety strategy for a specific system? A library has a different risk profile from a payments service. A pipeline has different failure modes from an embedded system. Rung 9 integrates everything from the pre-merge suite with the wider safety net — contract tests, property-based tests, load tests, canary releases, feature flags, and observability in production — and asks where pre-merge testing should *stop* because production catches certain failures more cheaply. The tiered pipeline you designed in this lesson becomes one input to that broader strategy, not the whole answer.
