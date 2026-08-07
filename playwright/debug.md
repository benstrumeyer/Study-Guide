# Playwright: Debugging at Staff Level

> How an E2E suite actually fails, the order you look at things, and when a staff engineer stops root-causing a flake and stabilizes the build instead.

Debugging Playwright is rarely about a broken assertion. The assertion is almost always right — the app was in the wrong state when it ran, or the test raced the app, or the CI machine behaved differently than your laptop. The whole discipline is separating *test bug* from *app bug* from *environment*, fast, under a red build with a team watching. This is the playbook.

---

## How this layer fails

E2E failures cluster into a small number of characteristic shapes. Name the shape and you've halved the work.

- **The race (auto-wait defeated).** The test acted before the app settled. Usually because someone reached past auto-waiting — a `waitForTimeout`, a captured element handle that went stale, or an assertion on a value that hadn't arrived. The symptom is intermittence: green locally, red under CI load, because load stretches the timing window the test was silently depending on.
- **State leak between tests.** A test passes alone and fails in the suite, or passes in one order and fails in another. Something outlived its test — a seeded row not cleaned up, a shared login mutated, `localStorage` bleeding across a context that wasn't actually fresh. The tell is order-dependence and parallelism-dependence.
- **CI-only failure.** Green on every laptop, red in CI. The cause is almost always environmental: fewer cores stretching timing, a different renderer producing different pixels or fonts, missing seed data, or a different base URL. The trap is trying to fix it locally, where it will never reproduce.
- **The locator that drifted.** The DOM refactored and a brittle selector silently now matches the wrong element — or matches two and throws strict-mode. Symptom: a test that "suddenly" fails after a UI change that "shouldn't" have touched it.
- **Actionability stall.** An action times out because one of the five gates (attached, visible, stable, enabled, receives pointer/keyboard events) never opened — an overlay eating clicks, an element mid-animation never going stable, a button disabled longer than expected.
- **Visual-diff noise.** `toHaveScreenshot()` reds out over anti-aliasing, a blinking cursor, a live timestamp, or a renderer difference — a *test* failure masquerading as a *regression*.
- **The genuine app bug.** The rarest and most valuable: the test is right, the app is wrong. Every triage move below exists partly to reach this verdict quickly, because it's the one failure that must *not* be retried away.

---

## The triage sequence — the first 15 minutes

The order is deliberate. Each step is chosen to cheaply rule out a whole failure class before you spend on the next.

1. **Read the trace at the failing action — first, always.** Open the retry trace from CI, scrub to the failed step, and look at the DOM snapshot: was the expected element there at all? This single look splits your world in two — "the element was missing/wrong" (race, state, locator) versus "the element was there but the assertion still failed" (app bug or visual). You do this first because it's the cheapest question that eliminates the most possibilities.
2. **Check the network waterfall at that same instant.** Was a request still pending when the test acted? A pending XHR under the failed action is the fingerprint of a race — the test outran the data. This is second because it's the most common root once you know the element was missing, and the trace already has it open in front of you.
3. **Ask "does it fail alone?"** Run just this test in isolation. Passes alone, fails in suite → state leak or isolation defect, and you've localized to *between-test* rather than *within-test*. Fails alone too → the bug is in this test's own logic or its locators. This is third because it cleanly forks race-vs-leak, which need completely different fixes.
4. **Ask "does it fail locally?"** If it only dies in CI, stop trying to fix it locally and pivot to environment: cores, renderer, seed data, base URL. This is fourth because it's the fork that most often gets skipped — people burn an hour reproducing locally what is structurally a CI-only condition.
5. **Only now, read the assertion itself.** If the element was present, the network was quiet, it fails in isolation, and it fails everywhere — *now* you're likely looking at a real app bug. You saved this for last precisely because it's the least likely and the most expensive conclusion to jump to.

---

## Localizing the fault — cutting the search space in half

The search space in E2E is rarely "which line" — it's *which dimension*. Bisect the dimension, not the code.

- **Bisect isolation with `--repeat-each` under parallelism.** Run the suspect concurrently and repeatedly. If it only fails when repeated in parallel, the fault is shared state or a non-fresh context — you've cut out the test's own logic entirely.
- **Bisect ordering.** If a test fails only after a specific sibling, the two share something. Run them as a pair, then swap the order. A test that fails only in one order has a between-test dependency; that halves your suspects to "what does the earlier test leave behind."
- **Bisect environment by the CI/local fork.** The `process.env.CI` split *is* a bisection: reproduce-locally vs reproduce-in-CI-only is the single biggest cut you can make, because it separates every timing/renderer/seed cause from every logic cause.
- **Bisect the mock boundary.** Uncertain whether the flake is your test or the backend? Put the network under `page.route()` and `route.fulfill()` a fixed response. Flake vanishes → the backend (or the network to it) was the variable. Flake persists → it was always your test. (See [L06: network interception and mocking](./lessons/L06-network-interception-and-mocking.md).)
- **Bisect the locator.** Drop the failing locator into UI mode or the Inspector's live field and watch what it matches on the real DOM. Matches nothing, matches two, or matches the wrong node — each is a different fix, and you *see* which in seconds instead of inferring it.

---

## The hard bugs

The classics that eat afternoons — and how a staff engineer corners each.

**The CI-only heisenbug.** Green a hundred times locally, red one time in ten in CI. It vanishes the moment you try to watch it, because headed/stepped debugging destroys the timing that causes it. Corner it by *not* watching it: rely on the `on-first-retry` trace as your only witness, and read the network waterfall for the race the CPU-starved runner exposed. Then reproduce the *condition*, not the failure — run `--repeat-each` under artificially constrained parallelism to squeeze the timing window until it fails on demand.

**The order-dependent leak.** Test C fails, but only after B, and only sometimes. The instinct is to debug C; the bug is in what B left behind — a seeded entity, a mutated shared login, storage that crossed a context boundary. Corner it by trusting isolation as the invariant: every test must own a fresh context and clean up its own data via fixtures with guaranteed teardown. Reproduce by running the pair in order under `--repeat-each`; fix by moving the shared thing into a properly scoped fixture, not by adding a `beforeEach` patch. (See [L04: fixtures and test isolation](./lessons/L04-fixtures-and-test-isolation.md).)

**The `waitForTimeout` time bomb.** A hard-coded sleep passed for months, then started flaking when the app got 200ms slower or CI got busier. It's a bomb because it's invisible until timing shifts. Corner it by treating every `waitForTimeout` as a defect on sight — replace it with a web-first assertion that polls for the *actual condition* the sleep was standing in for (`toBeVisible`, `toHaveText`), so the test waits for the real signal instead of a guessed duration. (See [L02: architecture and auto-waiting](./lessons/L02-architecture-and-auto-waiting.md).)

**The visual-diff phantom.** `toHaveScreenshot()` reds out and everyone assumes a regression. The DOM is identical; the difference is a blinking caret, a live clock, font anti-aliasing, or the CI renderer differing from the machine that made the baseline. Corner it by removing the variability at the source: mask dynamic regions with the `mask` option, disable animations globally, and generate baselines *in CI* so they match the CI renderer. A visual diff that can't be explained by a real DOM change is almost always the harness, not the app. (See [L10: visual, accessibility, and suite ownership](./lessons/L10-visual-accessibility-and-suite-ownership.md).)

**The strict-mode ambush after a refactor.** A UI change adds a second element matching an old locator; the test throws "resolved to N elements." It reads like a new bug in unrelated code. Corner it in the Inspector's live locator field — see both matches on the real page and write a `filter()` or a more specific role/label query that keeps the intended one. Never paper it over with `.first()`; that just relocates the ambush to the next refactor. (See [L03: locators and web-first assertions](./lessons/L03-locators-and-web-first-assertions.md).)

---

## False trails

Symptoms that reliably point people at the wrong cause.

- **"It passed on retry, so it's fine."** No — it's a live flake you've hidden. The retry absorbed the instability; the root cause is untouched and will surface again, usually louder. Watch the flaky count, not the pass count.
- **"It fails locally too, so it's not environmental."** Sometimes your local machine happens to reproduce the CI timing, which fools you into a logic hunt when the real variable is still load or renderer. Confirm the *mechanism* in the trace before committing to "it's the code."
- **"The assertion is wrong."** The assertion is the least likely culprit. Nine times in ten the assertion is correct and the app was in the wrong *state* when it ran. Suspect the state before you suspect the check.
- **"The last code change broke it."** A test that starts flaking right after a deploy often had a latent `waitForTimeout` or brittle locator that the change merely *tipped over* by shifting timing or markup slightly. The change exposed the bug; it didn't author it. Fix the fragile test, not just the change.
- **"It's a Playwright bug."** Almost never. Auto-waiting, isolation, and the tooling are mature; when they seem wrong, you're usually reaching past them — a stale handle, a defeated wait, a non-fresh context. Exhaust your own test before blaming the framework.

---

## When to stop debugging

A staff engineer knows root-causing a flake and keeping the pipeline moving are two different jobs, and doesn't confuse them.

**Mitigate first when the build is blocking the team.** If a flaky test is reddening `main` and stalling everyone's merges, you do not root-cause in the critical path. You *quarantine* it — move it into a known-flaky holding area so it stops gating merges — file the ticket, and root-cause on your own clock. A quarantine process that a new engineer can follow without asking is itself a suite-ownership deliverable, not an admission of defeat. (See [L10: visual, accessibility, and suite ownership](./lessons/L10-visual-accessibility-and-suite-ownership.md).)

**Rollback-first when the *app* is the suspect.** If your triage points at a genuine app regression rather than a test defect, the E2E suite has done its job — the decision leaves the test harness and becomes a release call. Stabilize by reverting the suspect change, then diagnose against the reverted-safe baseline.

**Preserve evidence while you stabilize.** The cardinal rule: never mitigate in a way that destroys the witness. Before you quarantine or revert, make sure the failing run's trace, HTML report, video, and screenshots are captured as artifacts — because the moment the CI runner is gone, so is every unsaved trace, and you'll be reproducing from nothing. Quarantine the *gating*, not the *evidence*: the test keeps running and recording in the holding area; it just stops blocking merges. That way you buy the team a green build *and* keep the forensic trail you need to actually fix it. (See [L09: traces, debugging, and flake elimination](./lessons/L09-traces-debugging-and-flake-elimination.md).)

The judgment line: root-cause in the critical path only when the fix is cheaper than the mitigation. A one-line brittle-locator fix you're sure of — just fix it. A murky CI-only heisenbug with the whole team blocked — quarantine, preserve, and diagnose off the critical path. Confusing "I can eventually understand this" with "I should understand this right now, while everyone waits" is the most expensive mistake in suite ownership.

---

## See also

- [Tools](./tools.md) — the instruments this playbook drives.
- [Concepts ladder](./concepts.md) — the route from first test to owning the suite.
- [L09: traces, debugging, and flake elimination](./lessons/L09-traces-debugging-and-flake-elimination.md) — the deep flake-elimination method.
- [../debugging/_index.md](../debugging/_index.md) — systematic debugging that generalizes beyond E2E.
- [../testing-in-ci/_index.md](../testing-in-ci/_index.md) — where these failures actually bite.
- [../integration-e2e-testing/_index.md](../integration-e2e-testing/_index.md) — E2E's place in the broader test strategy.
