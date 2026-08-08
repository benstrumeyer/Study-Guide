# L07 — Flaky-Test Detection, Quarantine, and Responsible Retries

> **A flaky test is not an annoying test — it is a broken alarm**: once the team learns to ignore red, a real failure ships in the noise.

**Tier:** Advanced  ·  **Lesson handle:** A flake-management program for one suite: the detection mechanism, the quarantine policy (entry, owner, exit, visibility), and the retry policy with the rule distinguishing a flaky test from a flaky feature.

---

## Intuition

Picture a car alarm in your neighborhood. The first time it goes off at 2 a.m., you look out the window. The second time, you groan and roll over. By the fifth time in two weeks, you've trained yourself to silence it in your mind the moment it starts. You don't even consciously process it anymore.

Then one night, a real break-in happens. The alarm goes off. Nobody moves. The thief has thirty uninterrupted minutes because everyone in range has learned, through hard conditioning, that this alarm means nothing.

A flaky test is that car alarm. The first time it turns red and then inexplicably goes green on a re-run, someone raises an eyebrow. The tenth time it happens across three different tests, the team has learned a new reflex: red doesn't always mean broken, so hit re-run and see if it goes away. The fiftieth time, that reflex is so ingrained that people re-run before they even look at what failed. And somewhere in that noise, a real regression — an actual product defect introduced by a real commit — turns red, gets re-run, fails again, gets re-run again, maybe fails a third time, and eventually someone merges anyway because "that test is always flaky."

The car alarm has successfully hidden a break-in.

This is not a hypothetical. It is the dominant way that flaky tests actually harm engineering teams. The harm is not the wasted minutes of re-running. The harm is the slow, steady erosion of what red means — and the moment a real failure finally ships to production because nobody trusted the signal anymore.

Managing flakiness as a program means treating the car alarm problem as seriously as the code itself.

---

## What's actually happening

### What a flaky test actually is

A flaky test is a test whose result depends on something other than the code under test. That's the full definition, and it's worth sitting with. The code hasn't changed. The test assertions haven't changed. But the test sometimes passes and sometimes fails.

Whatever is making it fail — or making it pass — is not the thing you're trying to verify. It is ambient: timing, ordering, shared state left by another test, a poorly initialized random value, a real network call that sometimes times out, an OS-level resource that sometimes isn't available fast enough. The test is measuring something it wasn't designed to measure, and that something is unreliable by nature.

This stands in contrast to a genuinely failing test. A deterministic failure is reproducible, traceable, and meaningful: the code changed, the assertion failed, there is a real defect to find and fix. A flaky failure is none of those things. It is noise wearing the same red costume as signal.

### Why flakiness erodes trust faster than almost anything else

Red has one job: mean something. The entire value of a merge gate rests on the claim that when green, the code has passed a set of checks worth trusting. When red sometimes means "test infrastructure hiccuped" and sometimes means "genuine regression," the signal degrades. The team starts mentally discounting every red — not consciously, not as policy, just as a learned behavioral response to repeated false alarms.

The degradation has a specific and nasty asymmetry. A deterministic false positive — a test that always fails on correct code — is immediately obvious and gets fixed fast. A flaky false positive fails intermittently, just often enough to be annoying, not often enough to be clearly broken. It hides in the base rate. Developers rationalize it: "It's that async test, it always does this." The rationalization becomes team folklore: "Oh, if the E2E suite fails, just re-run the E2E step." And with that folk knowledge, the gate has quietly stopped working.

### The two kinds of flakiness: test vs. feature

Here is the most important distinction in this entire lesson, and it is the one most often collapsed: there is a difference between a **flaky test** and a **flaky feature**.

A **flaky test** is a test whose nondeterminism lives inside the test itself or its setup. The product behavior it covers is actually deterministic. The test checks it in a nondeterministic way — it uses an unseeded random value, it doesn't properly await an async result, it depends on test execution order, it competes with another test for a shared port. Fix the test, and the flakiness disappears. The product is fine. The test was lying about the product being unreliable.

A **flaky feature** is a product behavior that is genuinely nondeterministic. There is a real race condition in the application code. The test is correctly detecting that the system sometimes behaves one way and sometimes another. The test is not lying. The product is actually racy. Real users will hit this. The test is faithfully reporting a genuine defect.

When you conflate these two, you ship product bugs. The most dangerous move in flake management is seeing a test fail intermittently, labeling it a "flaky test," retrying it to green, and moving on — when in fact the test was accurately reporting a race condition in the code you just merged. The test did its job. You fired it.

This distinction drives every policy decision in a serious flake program: detection needs to tell them apart, quarantine needs to record which kind it might be, and retries must never be applied to suspected flaky-feature cases.

### The three pillars of a flake program

**Pillar one: Detection.** You cannot manage what you do not measure. A flake program starts by systematically tracking per-test pass/fail history over time, across all CI runs, against the same code. The signal to look for is "fail then pass on the same commit" — a test that failed in one run and passed in a re-run (whether manual or automatic) without any code change is exhibiting nondeterminism. Another signal: a test with an intermittent failure rate above some threshold (even 1-2% is significant at scale) over a rolling window of runs.

The mechanics of detection vary by tooling, but the essential data is: test name, commit SHA, result (pass/fail), run timestamp. With that data you can compute a pass rate per test per commit and flag anything below 100% as a candidate flake. Suspected flakes then get a confirmation step: re-run them deliberately, in a loop if necessary, to verify that the same code produces different results. A test that fails once in 50 runs is significantly different from one that fails once in 5.

Detection must be systematic, not ad-hoc. "Someone noticed it was flaky" is not detection. It produces undercounting — you only discover flakes that happen to bite someone on a day when they're paying attention. Systematic detection from the run history finds flakes before the team has been conditioned to ignore them.

**Pillar two: Quarantine.** Once a test is confirmed flaky, it needs to come out of the merge-blocking set immediately. It is generating noise and degrading trust in every run it participates in. But — and this is the critical second move — removing it from the merge gate does not mean deleting it, ignoring it, or silently disabling it.

Quarantine is a holding cell, not a graveyard. A quarantined test:

- Continues to run (just in a non-blocking mode, often on a slower schedule or a separate job).
- Has a named owner — a specific person or team accountable for fixing or deleting it.
- Has a recorded reason for quarantine (which kind of flakiness, what's suspected, when it was quarantined).
- Has an explicit exit condition: either it gets fixed and returns to the main suite, or it gets deleted if the coverage is genuinely redundant, or it gets escalated to a product bug if the root cause turns out to be a flaky feature.
- Is visible — in a dashboard, a tracking ticket, a quarantine report in the CI output — so it doesn't silently rot.

The death of a quarantine program is almost always ownership collapse. When tests are quarantined to a shared "flaky" bucket with no owner, no deadline, and no visibility, the bucket becomes a graveyard. Coverage quietly rots. Tests that were quarantined six months ago and have never been looked at since are not "quarantined" — they're deleted in practice, just without the honesty of actually deleting them. The team thinks they're covered. They're not.

```mermaid
stateDiagram-v2
  [*] --> Suspected: fail-then-pass detected
  Suspected --> Confirmed: reproduced in tight loop
  Confirmed --> Quarantined: owner assigned
  Quarantined --> Fixed: root cause removed
  Quarantined --> Deleted: coverage redundant
  Quarantined --> ProductBug: root cause is a real race
  Fixed --> [*]: restored to main suite
  Deleted --> [*]
  ProductBug --> [*]: escalated to bug queue
```
*A quarantined test has exactly one of three legitimate exits — it never simply lingers.*

Ownership needs teeth. In practice this means: the person who introduced a test owns it when it flakes, or the team owns tests in the files they own, or quarantine items appear in weekly team reviews with age visible. Pick any of these; they all work better than no ownership at all.

**Pillar three: Responsible retries.** Retries are seductive because they're cheap and they work in the short term. A test flakes, CI retries it, it passes, the build stays green, nobody is blocked, life goes on. The problem is what's being optimized for: the build going green, not the signal being accurate.

A responsible retry policy distinguishes between two scenarios:

Scenario A: The failure is from irreducible environmental noise that has nothing to do with the product. The network call to fetch a test dependency occasionally times out because the upstream service has transient hiccups. The runner occasionally gets a CPU spike from a noisy neighbor. These failures are not about the code at all — they're infrastructure tax. A bounded retry (once, maybe twice) is reasonable here, because the failure mode is genuinely environmental and the test result would be meaningful if the environment cooperated.

Scenario B: The failure is intermittent but code-related — it's a timing issue in the product, a race between two operations, an ordering sensitivity that reveals a real concurrency problem. Here, a retry does not reveal a true negative — it hides a true positive. The failure is meaningful. The retry seduces you into thinking the build is clean when it isn't.

The hard part is that you often can't tell which scenario you're in from a single failure. This is why the rule must be conservative: retry only tests that have been explicitly reviewed, identified as having infrastructure-sourced flakiness, and recorded as retry-eligible. Blanket retries on all failures are an anti-pattern. They don't just tolerate flakiness — they make flakiness invisible at the aggregate level, because every flaky test now shows a "pass" in the run history, and your detection mechanism can't see the failures that were retried away.

```json
{
  "test": "checkout.e2e.test.js",
  "retryEligible": true,
  "maxRetries": 2,
  "reason": "confirmed infra-sourced: registry timeout fetching a dependency",
  "reviewedBy": "alice"
}
```

Retries must also be visible. If a test passed on a retry, the run report should say so. A build that shows "passed (1 retry)" is meaningfully different from "passed clean," and that difference should be surfaced, not buried. Hidden retries are the worst outcome: they make the build look clean while making the underlying flake rate unobservable.

### The spectrum of flake severity

Not all flakes are equally dangerous. A rough spectrum:

**Low-severity:** A test that fails roughly once every few hundred runs, clearly from infrastructure noise (connection timeout fetching a test fixture from a registry), with no evidence of product nondeterminism. Annoying. Needs a bounded retry and a task to eliminate the external dependency.

**Medium-severity:** A test that fails once every twenty runs because it doesn't properly await an async operation. Definitely a test problem. Needs to be quarantined and fixed. Not a product defect, but a real test defect that will keep generating noise until someone fixes the await.

**High-severity:** A test that fails intermittently and, upon investigation, the failure reveals a race condition between two state-modifying operations in the product. This is not a test problem at all. This is a product defect that the test is faithfully reporting. This goes to the engineering team's bug queue, not the flake queue. Quarantining it without escalating the product bug is a serious mistake.

The work of classification — figuring out which bucket a flake is in — is the subject of the next lesson (Rung 8). This lesson is about building the program that catches, holds, and tracks flakes so that classification and fixing can happen in an organized way.

---

## The workflow (copy this)

1. **Instrument your history.** Ensure your CI system records test-level pass/fail results with commit SHA and run ID. Many CI platforms expose this natively or via plugins. If they don't, you can parse JUnit XML output per run and append to a time-series store. The minimum data: `(test_id, commit_sha, run_id, result, timestamp)`.

2. **Define your detection rule.** A reasonable starting rule: flag any test that has failed at least twice and has a pass rate below 99% over the last 200 runs, OR has produced a fail-then-pass pattern on the same commit SHA within a rolling 30-day window. Tune the thresholds to your scale — on a small suite, one or two unexplained failures is significant; on a massive suite with thousands of tests, set a minimum failure count to avoid noise from one-off events.

3. **Confirm the suspect.** When a test is flagged by detection, run it in isolation in a tight loop — 20 to 50 times, against the same code. If it produces at least one failure in that loop, it is confirmed flaky. Record the confirmation result and the reproduction rate.

4. **Classify the flake.** Before quarantining, make a first-pass judgment: does the failure look like a test problem (ordering dependency, bad await, unseeded random) or a potential product problem (nondeterministic output, timing-sensitive state mutation)? This classification may be updated after root-causing in Rung 8, but recording your initial read is important for prioritization.

5. **Quarantine with an owner.** Move the confirmed flake out of the merge-blocking job and into a non-blocking job (or a separate "flake watch" job that runs on every push but doesn't block merge). Record: test name, date quarantined, owner, suspected root cause category, link to tracking ticket. The owner should be notified automatically — a comment on the PR that introduced the flake is ideal, or a message to the team channel.

6. **Set the retry rule.** Decide which tests (if any) are eligible for a bounded retry, and make sure retries are logged in the run report. The default should be: no retries. Tests earn retry eligibility only after review, and only for confirmed infrastructure-sourced flakes with no product-nondeterminism signal.

7. **Review the quarantine queue regularly.** Set a cadence — weekly is reasonable for most teams — to review quarantined tests by age. Any test quarantined longer than two weeks without a fix or a deletion decision is stale and needs escalation. The review surfaces: tests that were fixed and can be promoted back to the main suite, tests that have been root-caused as product bugs and need a bug ticket, and tests that are genuinely redundant and can be deleted cleanly.

8. **Close the loop.** When a flake is fixed, confirm it by running the tight loop again with the fix in place and verifying it passes consistently. Promote it back to the main suite. Close the tracking ticket. Update the detection history so the pass rate resets.

---

## Produce the artifact

The following is a flake-management program template. Fill it in for your suite and commit it to the team's engineering playbook or testing wiki.

```markdown
# Flake-Management Program — [Suite Name]

## Detection

- **History store:** [Where test results are written and queryable — e.g., CI platform test reports, Datadog, a custom DynamoDB table, a CSV in the repo]
- **Detection rule:** Flag any test with pass rate < [99]% over the last [200] runs,
  OR any test with a fail-then-pass result on the same commit SHA within [30] days.
- **Confirmation step:** Run the suspect [30] times in isolation. Confirmed flaky if
  ≥ 1 failure in [30] runs.
- **Who runs confirmation:** [Automated nightly job / on-call engineer / PR author]

## Quarantine Policy

- **Entry:** Any test confirmed flaky by the confirmation step.
- **Quarantine job:** [Name of the non-blocking CI job where quarantined tests run]
- **Owner assignment:** [PR author / file owner via CODEOWNERS / manual triage]
- **Owner notified via:** [PR comment / Slack channel / Linear ticket auto-created]
- **Required fields at quarantine entry:**
  - Test name and file
  - Date quarantined
  - Confirmed failure rate (e.g., "3 of 30 runs")
  - Root cause category: test problem / potential product problem / infrastructure / unknown
  - Tracking ticket link
- **Exit paths:**
  1. Fixed: tight-loop confirmation passes clean, promoted to main suite.
  2. Product bug confirmed: ticket filed in bug queue, test remains quarantined until product is fixed.
  3. Deleted: test is redundant or coverage is covered elsewhere; deletion reviewed by owner.
- **Staleness rule:** Any test quarantined > [14] days without a status update triggers
  escalation to [team lead / on-call / weekly triage].

## Retry Policy

- **Default:** No retries.
- **Retry-eligible criteria:** Test has been reviewed, root cause is confirmed as
  infrastructure-sourced (not product-related), and retry is recorded in run report.
- **Retry limit:** Maximum [2] retries per test per run.
- **Visibility:** All retried passes appear in run report as "passed ([N] retries)" — never silent.
- **The rule:** If a test fails intermittently AND the failure reveals anything about
  product behavior (nondeterministic output, ordering sensitivity, timing-sensitive state),
  it is NOT retry-eligible. It goes to quarantine → classification → product bug triage.

## Flaky-Feature Rule

A test that intermittently fails because the PRODUCT is nondeterministic is not a
"flaky test" — it is a test faithfully reporting a product defect. Such a test MUST be:
1. Quarantined (so it stops creating noise in the gate).
2. Escalated as a product bug (so the underlying race/nondeterminism is fixed in the code).
3. Never retried into green.

## Review Cadence

- **Frequency:** Weekly, [day/time], during [team sync / dedicated 15-minute slot].
- **Queue reviewed:** All open quarantine entries, sorted by age descending.
- **Output:** Each entry gets one of: fix assigned, product bug filed, delete approved, or age extended with justification.
```

---

## Pitfalls

**Pitfall 1: Deleting flaky tests outright.**
The tell: Someone gets frustrated with a flaky test and removes it from the suite with a one-line PR. The build is green. But the coverage is gone too.
Fix: Quarantine before deletion. Deletion requires a review step that asks: is this test covering a real behavior? If yes, the test needs to be fixed, not removed. If the coverage is genuinely redundant, document that before deleting. "It was flaky so I deleted it" is not a justification.

**Pitfall 2: Quarantine with no owner — the graveyard.**
The tell: The team has a "flaky" label or a "quarantine" job with seventeen tests in it, some of which have been there for months, none of which have a named person responsible for them.
Fix: Ownership is mandatory at quarantine entry. If you can't name an owner, the test can't be quarantined — it must either be fixed immediately or escalated to a triage session. Without ownership, quarantine is just polite deletion with extra steps, and coverage rots in the background while the team thinks it's protected.

**Pitfall 3: Blanket auto-retry hiding races.**
The tell: CI is configured to retry any failed test up to three times. The failure rate looks low. Builds are mostly green. Nobody is tracking the retry rate, and when you look at the raw failure-before-retry data, you find a cluster of tests that fail on every third or fourth run.
Fix: Retries must be narrowly scoped to confirmed infrastructure-sourced failures and must be visible in the run report. Blanket retries don't just tolerate flakiness — they actively destroy your ability to detect it. The pass rate in your history is artificially inflated, and the detection step can't see failures that were retried away. Make retries visible and earn them test by test.

**Pitfall 4: Treating a flaky feature as a flaky test.**
The tell: A test fails intermittently on a code path that involves concurrent writes. Someone adds it to quarantine under "test problem — async await." It gets retried to green. Three months later, a user-facing bug is reported that is a race condition in exactly that code path.
Fix: The classification step (step 4 in the workflow) is not bureaucracy — it is the safety mechanism that prevents flaky-feature cases from being quietly dismissed. Any flake whose failure reveals nondeterministic product behavior must be escalated to the product bug queue, not just held in a test-fix queue. The test may have a test problem on top of the product problem, but fixing the test problem without fixing the product problem is dangerous.

**Pitfall 5: Unbounded or invisible retries.**
The tell: Retries are configured as "retry 5 times." The run report shows only the final result, not whether it took retries to get there. You cannot tell from the dashboard whether the suite is clean or whether it's actually generating dozens of failures per run that are being silently retried away.
Fix: Cap retries at a small number (one or two, not five) and surface them explicitly in the run report. "Passed (2 retries)" is actionable information. A test that always needs a retry is a quarantine candidate. Invisible retries are strictly worse than visible failures — they hide a problem that you need to see.

**Pitfall 6: No detection means flakes accumulate until they're catastrophic.**
The tell: The team's approach to flakiness is entirely reactive — someone complains when they're blocked, someone else re-runs, the problem is noted and forgotten. Over time, the noise floor rises incrementally. Nobody notices because each increment is small. Eventually, the suite's credibility has completely eroded and rebuilding trust requires a painful multi-week quarantine sprint.
Fix: Detection must be systematic and proactive. Run the flake detection job continuously, review the output weekly, and treat an increasing flake rate as a team-level signal that needs a response. The compounding effect of undetected flakes is worse than the cost of the detection infrastructure.

---

## Terms used

- **Flaky test:** A test that passes and fails on the same code because its result depends on something other than the code under test. The nondeterminism lives in the test itself or its setup.
- **Flaky feature:** A product that is genuinely nondeterministic — a real race condition or other concurrency defect. A test reporting this behavior is faithfully detecting a product defect, not exhibiting a test problem.
- **Flake detection:** Systematically tracking per-test pass/fail history over time and flagging tests that fail then pass on unchanged code, or that show an intermittent failure rate above a threshold.
- **Quarantine:** Removing a confirmed flaky test from the merge-blocking set without deleting it, keeping it visible and owned, with a documented path back to the main suite. A holding cell, not a graveyard.
- **Retry (responsible):** Automatically re-running a failed test a bounded number of times. Acceptable only for confirmed infrastructure-sourced failures with no product-nondeterminism signal, and only when the retry is visible in the run report.
- **Sedative (anti-pattern):** Using a retry to turn a red build green, hiding an intermittent bug that will surface in production. The retry sedates the alarm rather than addressing what set it off.
- **Determinism:** The property that a test gives the same result every time for the same code, with no dependence on time, randomness, execution order, or ambient state.
- **Merge gate:** The requirement that certain checks pass before a change can be merged. Flakiness erodes the gate's meaning because red sometimes means nothing.
- **Shared state / leaked state:** Data or globals left behind by one test that affect another — a common root cause of order-dependent flakiness.
- **Async timing flake:** A flake from a test not properly awaiting an asynchronous operation, so it sometimes checks the result before it's ready. One of the most common flake categories.
- **Unseeded randomness:** Using random data in a test without a fixed seed, so it occasionally generates an input that triggers a failure. Fixable by pinning the seed.
- **Resource contention:** Tests competing under parallelism for ports, database connections, file handles, or memory, causing intermittent failures that are not reproducible in serial runs.
- **Render race:** In UI tests, asserting on an element while it is mid-animation or mid-transition, causing intermittent failures that depend on rendering timing.
- **Deterministic reproduction:** Making a flake fail reliably on demand — via tight loops, varied seeds, and varied ordering — so its cause can be observed and the fix verified.
- **Band-aid (vs. real fix):** A change that lowers a flake's observed failure rate (adding a longer sleep, increasing a timeout) without removing the underlying nondeterminism. The flake still exists; it just fails less often.
- **Feedback loop:** The cycle from introducing a change to learning whether it broke something. Flakiness lengthens and distorts the feedback loop by making every red ambiguous.

---

## Going deeper

**Read:** The next lesson — Rung 8, Root-Causing Flakiness — picks up exactly where this one leaves off. Quarantine keeps the team moving; root-causing actually kills the flake. Rung 8 covers how to reproduce a flake deterministically, classify its root cause (timing, ordering, state, randomness, resource contention), and apply fixes that remove the nondeterminism rather than lower its observable rate. The distinction between a band-aid and a real fix gets concrete mechanics there.

**Practice:** Pick one test in your suite that has been re-run by anyone in the past month. Run it fifty times in isolation against the same commit. Record the pass rate. If it's below 100%, you have a confirmed flake — and you've just run your first systematic flake detection step.

**Practice:** Look at your CI configuration and count how many places retries are configured, at what limits, and whether they appear in run reports. If any retries are invisible or unbounded, that's the first thing to fix before building out the rest of the program.

**Bridge to Rung 8:** The quarantine policy in this lesson asks you to classify a flake as "test problem" vs. "potential product problem" on first contact. That classification is a rough judgment call made without deep investigation. Rung 8 gives you the toolkit to turn that rough call into a confident answer: the reproduction loop, the isolation strategies, the specific failure signatures that distinguish a bad await from a real race, and the fix patterns that correspond to each root cause. Quarantine without root-causing is damage control. Root-causing is the actual cure.
