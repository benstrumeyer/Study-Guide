# Testing in CI & Flaky-Test Reliability: Debugging at Staff Level

> The playbook for when the build itself is the patient — slow, red, or quietly lying — and you have to diagnose the CI system rather than the code it's checking.

Ordinary debugging asks "why is this code wrong?" Debugging *in* CI asks a stranger, more slippery question: "why is this *build* untrustworthy?" — and the answer is rarely a single broken line. It's a suite that flakes because it leaks state, a green check that means nothing because coverage is theater, a run that's slow because forty unit tests are secretly end-to-end tests. At staff level you're not just fixing a red test; you're diagnosing the *machine that decides whether green is worth believing*. This playbook is about doing that under pressure, in the right order, without chasing the false trails this domain is famous for.

## How this layer fails

The failure modes here are specific, and naming them is most of the diagnosis. A staff engineer carries this taxonomy the way a doctor carries a differential.

**The suite lies green.** The build passes and ships a bug anyway. The usual mechanism is *coverage theater* — tests that execute code without asserting anything about it, posting a comforting number while verifying almost nothing. A close cousin is the *retried-away product bug*: a test flaked because of a genuine race in the product, an automatic retry turned it green, and the race shipped to real users. In both cases the gate is passing and the protection is absent, which is the most dangerous failure in the whole domain because nobody's alarm is going off.

**The suite lies red — flakiness.** A test passes and fails on the *same code*. Once the team learns that red sometimes means nothing, they start ignoring red, and then a *real* failure hides in the noise and ships. Flakiness is the single biggest threat to a trustworthy build precisely because it erodes the *meaning* of the signal, not just one result.

**Passes locally, fails in CI.** The canonical CI failure. The cause is always *hidden dependence* on something true on your laptop but not guaranteed on the neutral runner: the wall-clock time, the timezone, a fast network, a file left over from a previous local run, an environment variable you forgot you set. The runner is neutral on purpose, and neutrality is what exposes the dependence.

**Passes in isolation, fails in the suite (or vice versa).** *Order-dependence.* A test depends on the residue of another — leaked global state, a shared database row, a module-level variable nobody reset. It's currently green, but it's already broken, because its result depends on what ran before it. Parallelism turns this from a stable-order fluke into an intermittent nightmare.

**The suite is slow enough to route around.** Not a crash, a *creep*. The suite drifts from four minutes to eleven as tests accumulate, and at some threshold developers stop running it before pushing and start merging on faith. A routed-around suite protects nothing — it's a failure mode even though nothing is red. The usual culprits are real I/O where a fake would do, oversized fixtures rebuilt per test, literal sleeps, redundant setup, and accidental end-to-end tests masquerading as units.

**Infrastructure masquerading as code failure (and vice versa).** The runner ran out of memory, a package fetch timed out, the CI service hiccuped — and someone spends an hour debugging their perfectly correct code. Or the reverse: a real assertion failure gets waved off as "probably just CI being flaky" and a real bug merges.

**Selection silently skipped the catching test.** The build is green because the test that would have caught the bug was never selected to run. An unsound selection model missed a transitive dependency, a dynamic import, or a config-file dependency — and *silence* is the failure, because nobody knows a test was skipped.

## The triage sequence

The first fifteen minutes are about *classification before investigation*, because the single most expensive mistake in this domain is debugging the wrong kind of failure. Move in this order, and know *why* the order is what it is.

**First: is this failure even mine, and is it even a code failure?** Open the run, read *up* from the first real error (never the last line — that's the generic summary), and answer two questions before touching anything. *Attribution:* is the same failure already red on the base branch? If so, you didn't cause it, and you may be about to debug someone else's problem. *Classification:* is this compile/install, assertion, or infrastructure? This comes first because it's cheap and it redirects everything downstream — an infrastructure error (out of memory, network timeout) means your code is fine and reaching for a debugger is pure waste. You classify first because every later step depends on which kind of failure you have.

**Second: is it deterministic?** If classification says "assertion" or "errored," the next question is whether it fails *reliably*. Re-run the job with no code change, or run the test locally in a loop. This is second, not first, because it's only worth asking once you know it's a code-shaped failure — and the answer bifurcates your entire path. Fails every time → it's a real bug, debug it as code. Fails sometimes → it's a *flake*, and you switch playbooks entirely (detection, reproduction, root-cause). Conflating these two is how people waste hours: debugging a deterministic bug with flake tools, or hunting a race in what's actually a plain logic error.

**Third: failed or errored, logic or plumbing?** Within a real failure, distinguish a *failed* test (asserted something false — the logic is wrong, look at the code under test) from an *errored* test (crashed before it could assert — a missing import, a null in setup — look at the plumbing). This is third because it only matters once you've committed to debugging code, and it aims you at the right *half* of the problem: errored points at setup and environment, failed points at logic.

The discipline of the sequence is that each step is *cheaper than the one after it and prevents wasted work in it*. Attribution and classification take seconds and can save an hour. Determinism takes a re-run and decides which entire toolkit you open. You earn the right to actually debug code only after you've passed all three gates.

## Localizing the fault

Once you know you have a real, code-shaped failure, the game is cutting the search space in half. The bisection strategies here are specific to CI's peculiarities.

**Isolate the single test, then reintroduce the suite.** The sharpest cut in this domain: run the failing test *completely alone*. If it passes alone and fails in the suite, the fault isn't in the test or its code — it's in the *interaction* with something else that ran, and you've just halved the problem from "the code is wrong" to "something leaks state into this test." If it fails alone too, the suite is a red herring and the bug is local. This one move routinely separates a leaked-state problem from a logic problem in under a minute.

**Bisect the *ordering*, not just the code.** When a test only fails inside the suite, the culprit is some *other* test that runs before it and leaves residue. Bisect the suite: run the failing test after the first half of the suite, then after the second half, narrowing until you find the single predecessor that poisons it. You're not bisecting commits here — you're bisecting *execution order* to find the state-leaker. This is the CI-specific analog of `git bisect`, and most people never think to do it.

**Bisect across the environment gap.** For "passes locally, fails in CI," the search space is the *difference* between your machine and the runner. Cut it systematically: is it the timezone? Set your local clock and locale to match the runner and re-run. Is it the network? Cut off local network access and see if the test still passes. Is it leftover files? Run in a clean directory. Each experiment eliminates one axis of the local-vs-CI difference, converging on the specific hidden dependence.

**Bisect the flake's timing window.** For a flake, the reproduction harness *is* the bisection tool — loop it, then add stress to widen timing windows, vary the seed, vary the order. Which knob makes it fail reliably cuts the space to a *family*: loop reproduces it → async timing or leaked state; stress reproduces it → a race that widens under load; new seed reproduces it → unseeded randomness; reorder reproduces it → order-dependence. You've gone from "flakes sometimes, somewhere" to "it's a timing race in this await" — most of the diagnosis, done by which lever worked.

**Bisect the trust gap.** When the build is green but a bug shipped, bisect *which gate failed to catch it*. Did the code even run under test (coverage)? If yes, did any test assert on it (point mutation testing at that exact module and see if the mutant survives)? Was the catching test even selected to run (check the selection log against the changed files)? Each answer eliminates one explanation for why green lied, converging on the specific hole.

## The hard bugs

Every domain has its nightmare bugs — the ones that resist the standard playbook. Here are this domain's classics and how a staff engineer corners each.

**The async timing race.** A test doesn't properly wait for an asynchronous operation, so it sometimes checks the result before it's ready — a missing await, a callback that hasn't fired, an assertion that races the resolution. It passes on a fast machine and flakes on a loaded runner where the timing window shifts. *Cornering it:* reproduce under stress (which widens the window and raises the failure rate toward reliable), then find the specific thing the test should be waiting for and *await the real completion signal* rather than a fixed delay. The tell that you've truly fixed it: the test now survives thousands of stressed iterations. The tell that you've band-aided it: you added a longer sleep and the failure rate merely dropped — it will return on a slow day.

**The order-dependent leaker.** Test A leaves state behind — a global mutated, a database row uncleaned, a module cached — and test B depends on that residue or is broken by it. Green under one order, red under another, and *intermittent* once parallelism randomizes ordering. *Cornering it:* run tests in randomized order to expose it, then bisect the ordering to find the exact predecessor that leaks, then fix it at the source by *isolating state* — each test sets up what it needs and tears down what it created — rather than papering over it by pinning an order (which just hides a test that's still broken).

**The heisenbug that vanishes under observation.** The flake that stops reproducing the moment you add logging or attach a debugger, because the act of observing changes the timing that caused it. Maddening because your instinct — add more logging — makes it disappear. *Cornering it:* stop trying to watch it happen and instead *widen the window it lives in* — run under heavy CPU/memory stress so the race becomes probable enough to catch even with observation overhead, or capture state continuously and cheaply rather than pausing to inspect. You corner a heisenbug by changing the odds, not by staring harder.

**The prod-only / runner-only flake.** A flake that refuses to reproduce locally no matter how hard you stress it, because its cause is specific to the CI runner — a particular timezone, a slower disk, a lower memory ceiling, a sandboxed network. Your local harness is silent. *Cornering it:* stop fighting to reproduce locally and instead *make the runner tell you more* — instrument the test to capture the environmental state at failure time (the actual clock, the actual available memory, the actual resolved config) so the next CI failure hands you the difference between local and runner directly. When you can't bring the bug to your machine, bring your machine's eyes to the bug.

**The clock and timezone bomb.** A test that assumes the current date, the day boundary, daylight-saving behavior, or the runner's timezone. It's green for months and then a whole class of tests goes red at midnight UTC, on the last day of a month, or the weekend the clocks change — and it looks like a mass infrastructure failure. *Cornering it:* recognize the *pattern* (many tests failing together, correlated with a date or time, not with any code change) as the signature, then *control the clock explicitly* with a fixed fake time so the test's result no longer depends on when it happens to run. The fix removes time as an input rather than hoping the boundary won't come again.

## False trails

These are the symptoms that reliably send people at the wrong cause. Knowing them is what separates a fast diagnosis from an afternoon lost.

**"The last line of the log says X, so X is the problem."** The last line is almost always a generic "job failed" summary. The real error is *higher up* — the first error, not the final one. Reading bottom-up is the single most common way people misdiagnose a CI failure, chasing a symptom of the failure instead of its cause.

**"It's flaky, so it's the test's fault."** The seductive false trail that ships real bugs. A test that flakes because of a genuine *race in the product* is not a flaky *test* — it's a flaky *feature*, and the race is a real defect that will hit users. Reflexively quarantining or retrying it away treats a product bug as a test-hygiene problem and merges the bug behind a green build. Always ask: is the *test* nondeterministic, or is the *thing being tested* genuinely racy? Retrying the latter away is the domain's cardinal sin.

**"CI is being flaky, just re-run it."** Sometimes true (real infrastructure noise), but used as a reflex it hides real intermittent bugs. If you re-run until green and ship without asking *why* it was red, you've converted a diagnostic signal into a sedative. The re-run is a legitimate *experiment* (does it fail deterministically?) and an illegitimate *fix* (make the red go away).

**"Coverage is 90%, so we're well tested."** Coverage measures that lines *ran*, not that behavior was *asserted*. High coverage with shipped bugs is not a paradox — it's the *expected* result of assertion-free tests. Trusting the coverage number as proof of protection is how a team ends up confidently shipping a bug through a green build. The number is a floor, never a guarantee.

**"The build is green, so the change is safe."** Only true if the catching test was actually *run*. Under test selection, a green build can mean "the relevant test was skipped," not "the relevant test passed." Treating green as safety without confirming the test was selected is exactly how an unsound selection model ships bugs in silence.

**"Parallelizing made it flaky, so parallelism is the problem."** Parallelism didn't *create* the flake — it *revealed* an isolation defect that was always there, hidden by serial execution. Blaming the parallelism (and reverting to serial to "fix" it) buries a real leaked-state bug that will resurface. The parallelism is the messenger; the shared state is the cause.

## When to stop debugging

The staff-level judgment is knowing when root-causing is the wrong activity and *stabilizing* is the right one. Root cause is a virtue until it becomes a liability — and under an active problem, it often is.

**Mitigate first when the bleeding is ongoing.** If a flaky test is blocking every merge for the whole team, the correct first move is *quarantine* — mark it non-blocking so the team is unblocked — and root-cause it *after*, on your own time, not while forty people are stuck. If a bad build shipped, *roll back first* and diagnose the rollback at leisure; the incident is not the time to understand the bug, it's the time to stop it hurting users. The rule of thumb: when the cost of the problem is *accruing per minute* (a blocked team, a user-facing regression), you stabilize first and root-cause second. When the cost is *bounded and static* (a single annoying flake nobody's blocked by), you can afford to root-cause immediately.

**But stabilizing is not the same as hiding.** The trap is that mitigation *feels* like a fix and the pressure to root-cause evaporates once the pain stops. Quarantine that becomes permanent is where tests go to die; a retry that becomes standing policy is where product races hide. So a staff engineer mitigates *with a string attached*: every quarantine has an owner and an entry date, every rollback has a follow-up to actually fix what shipped. Stabilizing buys time to diagnose properly — it does not cancel the diagnosis.

**Preserve the evidence while you stabilize.** The hardest part: mitigation often *destroys* the information you'd need to root-cause. Before you roll back, capture the failing build's logs, the exact commit, the environmental state. Before you quarantine a flake, record the reproduction — the seed, the order, the loop count that made it fail — because once it's non-blocking, the pressure to reproduce it vanishes and so does anyone's memory of how. Before you retry past a failure, log *what* was retried and *how often*, so the retry is visible evidence of an intermittent problem rather than a silent sedative. The staff move is to stabilize in a way that *preserves* the trail, so that "stop the bleeding" and "understand the wound" aren't in conflict — you stop the bleeding *and* keep the sample.

**Know when to stop root-causing entirely.** Occasionally the honest call is that a flake's cost to chase exceeds its cost to endure — a test that flakes rarely, protects little, and resists reproduction may be worth *deleting* with the coverage loss consciously acknowledged, rather than sinking days into it. That's a legitimate staff decision, but it must be *explicit and owned*, never a quiet giving-up dressed as permanent quarantine. Deleting a test on purpose is engineering; abandoning it in a holding cell is rot.

## See also

- [tools.md](./tools.md) — the instruments referenced throughout this playbook: the reproduction harness, per-test analytics, the mutation engine, the quarantine list, and when to reach for each.
- [concepts.md](./concepts.md) — the reasoning ladder from what CI is for up to architecting a trustworthy build, which explains *why* each failure mode and fix above earns its place.
- [../debugging/_index.md](../debugging/_index.md) — general systematic-debugging discipline: reproduction, bisection, and hypothesis testing applied beyond CI.
- [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md) — the broader pipeline this suite runs inside: stages, triggers, and deployment gates around the test step.
- [../writing-good-tests/_index.md](../writing-good-tests/_index.md) — how to write tests that are deterministic and assertion-rich in the first place, so fewer of these failure modes ever appear.
