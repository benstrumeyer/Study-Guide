# Testing in CI & Flaky-Test Reliability: Tools

> The staff engineer's instrument panel for keeping a green build fast and honest — the concrete instruments that turn "the suite feels slow and flaky" into numbers you can act on.

Most of what goes wrong in CI is invisible until you instrument it. A suite doesn't announce that it's slid from four minutes to eleven; it doesn't tell you that one test has failed-then-passed forty times this month; it doesn't post a banner saying "high coverage, near-zero assertions." The tools below are how you make those facts legible *before* they cost you a shipped bug or a routed-around suite. This is the instrument panel — not a tutorial parts list, but what a staff engineer actually reaches for, and, just as importantly, what each instrument *cannot* see.

A note before the panel: "tool" here spans three kinds of instrument, because this domain is a technology *and* a discipline. Some are literal programs (a test runner, a coverage collector, a mutation engine). Some are data surfaces (per-test pass/fail history, runtime trend lines). And some are policies made operational (a quarantine list, a runtime budget). All three are instruments in the sense that matters: they answer a question you'd otherwise be guessing at. Treat them as one panel.

## The toolbox at a glance

| Instrument | What question it answers | When to reach for it |
| --- | --- | --- |
| The CI run + its logs | *What actually happened on the neutral machine, and where did it break?* | Every failure, first thing — before you touch code (see [L02](./lessons/L02-reading-a-ci-run.md)) |
| The test runner (local + in CI) | *What passes, what fails, and how long each piece takes?* | Reproducing a failure, measuring runtime, driving every loop below |
| Runtime / timing reports | *Where is the wall-clock time going — which tests, setup vs. assertion?* | Defending the feedback loop; before parallelizing or selecting ([L04](./lessons/L04-suite-runtime-as-a-metric.md)) |
| Per-test result history (analytics) | *Which tests are flaky, which are slow, and are the trends getting worse?* | Running flakiness as a program, not a reaction ([L07](./lessons/L07-flake-detection-quarantine-retries.md), [L09](./lessons/L09-trust-gates-coverage-mutation-analytics.md)) |
| Parallelism + sharding controls | *How do I split the suite to finish sooner without amplifying flakes?* | After the suite is isolation-clean and runtime is measured ([L05](./lessons/L05-parallelization-and-sharding.md)) |
| Test-selection tooling | *Which tests can this specific change actually affect?* | On a large suite where most changes are localized ([L06](./lessons/L06-test-selection-affected-tests.md)) |
| Reproduction harness (loop / stress / seed / reorder) | *Can I make this flake fail on demand so I can see the cause?* | Root-causing a specific flaky test ([L08](./lessons/L08-root-causing-flakiness.md)) |
| Coverage collector | *Did this line of code even run during the tests?* | As a floor and a trend — never as a target ([L09](./lessons/L09-trust-gates-coverage-mutation-analytics.md)) |
| Mutation testing engine | *Do the tests actually assert behavior, or just execute code?* | On a cadence or scoped to changed files; the truest verification gate ([L09](./lessons/L09-trust-gates-coverage-mutation-analytics.md)) |
| Quarantine list | *Which known-flaky tests are non-blocking, owned, and awaiting a fix?* | The moment a flake is confirmed and you refuse to either ignore or delete it ([L07](./lessons/L07-flake-detection-quarantine-retries.md)) |

## Core tools, deeply

### The CI run and its logs

**What it is.** The record of what happened when the checks ran on a neutral machine: the ordered steps, the exit of each, and the full log stream. It is the ground truth of the whole discipline — the one artifact that reflects the shared environment rather than anyone's laptop.

**How a staff engineer actually uses it.** Not by scrolling to the bottom. The tutorial move is to read the last line, which is almost always a generic "job failed" summary that tells you nothing. The staff move is to read *upward from the first real error*, and — before anything else — to *classify* the failure into compile/install vs. assertion vs. infrastructure, because that classification decides which tool you reach for next. An assertion failure sends you to the test runner locally; an install failure sends you to dependency and lockfile state; an infrastructure error (runner out of memory, network timeout fetching packages) means you don't touch code at all. The second reflex is *attribution*: check whether the same failure exists on the base branch before assuming your change caused it. A staff engineer treats "is this already red upstream?" as a five-second query that saves an hour of misdirected work.

**One power move.** Re-run the failed job with *no code change* and treat the result as a diagnostic, not a fix. If it goes green, you have just proven the failure is nondeterministic — you've converted "my test failed" into "I have a flake," which routes you into the entire detection-and-root-cause machinery below. The re-run isn't cheating here; it's a controlled experiment. (Re-running *until green and shipping* is the opposite — that's the disease this guide treats.)

**Its blind spot.** The log tells you *what* failed and *where*, but a single run cannot tell you whether a failure is deterministic. One red run looks identical whether the cause is a real bug or a one-in-twenty race. The run is a snapshot; flakiness only exists across *many* runs, which is why the next instrument is history, not a log.

### The test runner (local and in CI)

**What it is.** The program that discovers tests, executes them, and reports pass/fail plus timing. It's the engine underneath everything — the same tool you drive to reproduce a failure, to measure runtime, to loop a flake, and to verify a fix.

**How a staff engineer actually uses it.** The tutorial uses it to run the whole suite and read the summary. The staff engineer uses its *targeting* and *reporting* capabilities as first-class tools: running a single failing test in isolation to separate logic from environment, running a subset repeatedly to hunt nondeterminism, and always asking the runner for *timing* data, not just pass/fail. Crucially, a staff engineer runs a suspect test *alone* and then *inside the full suite* — the single sharpest diagnostic in this domain — because a test that passes alone and fails in company is order-dependent and already broken even while green. They also lean on the runner's distinction between a *failed* test (asserted something false — logic is wrong) and an *errored* test (crashed before asserting — plumbing is wrong), because those point at completely different parts of the code.

**One power move.** Run the suite in a *deliberately randomized order* whenever the runner supports it, and keep it randomized in CI. Order-dependence is invisible under a stable order and instantly exposed under a varied one. You are not adding a feature; you are making a latent class of bug (leaked state) fail loudly and early instead of intermittently and late.

**Its blind spot.** The runner reports what happened *this* execution. It has no memory across runs, so it cannot tell you a test is flaky, cannot tell you runtime is trending up, cannot tell you a mutant survived. It's an engine, not a historian. Every longitudinal question needs the analytics layer.

### Runtime and timing reports

**What it is.** The breakdown of where wall-clock time goes: total duration, the slowest individual tests, the slowest files, and — the part people skip — the split between setup/teardown and actual assertion time.

**How a staff engineer actually uses it.** As the evidence base for a *runtime budget*, not as an after-the-fact curiosity. The discipline is to refuse the sentence "the suite feels slow" and replace it with a number and a shape. The shape is what matters: a suite that's slow because ten tests each hit a real database is a completely different problem from a suite that's slow because every test rebuilds an oversized fixture. A staff engineer reads the setup-vs-assertion split to find *accidental end-to-end tests masquerading as units* — the biggest single time sink — because those show enormous setup time relative to their trivial assertions. They also watch the *trend*, because a suite's natural tendency is to slow as it grows, and a budget with no owner slides until the suite gets routed around.

**One power move.** Capture per-test timing continuously and use it to *balance shards by time, not by file count*. The same data that diagnoses slowness becomes the input that makes parallelization actually pay off — otherwise one shard inherits all the slow tests and becomes the long pole while the others finish early and sit idle.

**Its blind spot.** Timing tells you *where* the time goes, never *whether it's safe to remove*. A slow test might be slow because it's doing something genuinely valuable (a real integration path worth the cost) or because it's lazily hitting real I/O for no reason. The report can't distinguish load-bearing slowness from waste — that judgment is yours.

### Per-test result history (test analytics)

**What it is.** The longitudinal data layer: for each test, its pass/fail record over time, its flake rate (failed-then-passed on the same code), its runtime trend. This is the instrument that turns flake management and runtime defense from anecdote into decision.

**How a staff engineer actually uses it.** To run flakiness as a *program* rather than reacting one annoyed re-run at a time. The key signal is *fail-then-pass on unchanged code*: a test that goes red and then green with no commit between is flaky by definition, and history is the only place that pattern is visible. A staff engineer uses the flake-rate ranking to decide objectively what to quarantine (the worst offenders blocking the most people), what to invest in root-causing, and — sometimes — what to delete because it's protecting nothing while costing everyone. They also use it to hold the line on runtime, spotting the file whose timing crept up 30% over a month before it becomes anyone's complaint.

**One power move.** Order your flake backlog by *team-hours lost*, not by raw flake count — a moderately flaky test on the critical merge path costs more than a wildly flaky test nobody's blocked by. Analytics lets you compute that, and it changes which flake you fix first.

**Its blind spot.** History tells you a test *is* flaky and how often; it says nothing about *why*. It can rank the problem but can't diagnose it. The jump from "this test flakes 8% of the time" to "it flakes because of a missing await" needs the reproduction harness, not more history.

### Parallelism and sharding controls

**What it is.** The two distinct mechanisms for buying speed with hardware: *parallelism* (multiple tests at once on one machine's cores, via worker processes) and *sharding* (the suite split across multiple machines or CI jobs, each running a disjoint slice, results combined at the end). They compose.

**How a staff engineer actually uses it.** With the hard-won knowledge that parallelism is a *flake amplifier* before it's a speed-up. The tutorial reaches for more workers to go faster; the staff engineer first makes the suite *isolation-clean* (per-worker database or schema, unique temp directories, dynamically assigned ports instead of hard-coded ones, no shared mutable global) because parallelizing a dirty suite produces chaos, not speed. They size the shard count *against fixed overhead*: every shard pays a startup tax (spin up a runner, install dependencies, build), so past a sweet spot, adding shards makes the *total* run slower even as each shard's test time shrinks.

**One power move.** Deliberately run the suite parallel *before* you need the speed, purely to *surface* isolation defects while they're cheap to fix. Parallelism as a diagnostic flushes out the shared-state bugs that would otherwise ambush you later as intermittent production-adjacent flakes.

**Its blind spot.** These controls can't tell you *whether your suite is safe to parallelize* — they'll happily run a dirty suite concurrently and produce green-then-red chaos that looks like infrastructure noise. The safety precondition (isolation) lives one rung down and is invisible to the parallelism machinery itself.

### Test-selection tooling

**What it is.** The machinery that runs only the tests a given change can plausibly affect — derived from a dependency graph, an explicit file-to-test mapping, or coverage-based records of which tests exercise which code.

**How a staff engineer actually uses it.** Warily, because selection is the *most dangerous* speed technique in the domain: it doesn't run the same tests faster, it runs *fewer tests*, and a wrong model silently skips the very test that would have caught the bug — and silence is the worst failure mode, because the build is green and nobody knows a test was skipped. So the staff engineer reasons relentlessly about *soundness*: the model must err toward over-inclusion, and it must follow *transitive* dependencies (a change to C must select the tests of everything that depends on C through B). They map the classic unsoundness traps for their codebase — dynamic imports and reflection the static graph can't see, config and data files tests depend on that don't look like code, shared fixtures — and decide, per trap, how it's handled. And they *never* deploy selection without a full-run safety net on a schedule or before release, so a miss is caught with bounded delay rather than never.

**One power move.** Run selection and the full suite *in parallel for a trial period* and diff the results — if selection ever goes green while the full run goes red, you've caught an unsoundness before it shipped a bug, and you've earned real confidence in the model instead of assuming it.

**Its blind spot.** Selection tooling cannot prove it's sound — it can only tell you which tests it *chose*, never which tests it *should have chosen and missed*. The gap between those two is exactly where selection ships bugs, and no selection tool can see its own blind spot. That's what the full-run net is for.

### Reproduction harness (loop, stress, varied seed, varied order)

**What it is.** Not a single program but a technique made operational: running a suspected flaky test in a tight loop hundreds of times, under CPU or memory stress to widen timing windows, with varied random seeds, and in varied execution order — until it fails *on demand*.

**How a staff engineer actually uses it.** As the bridge from "this test flakes sometimes" to "I can see exactly why." The defining difficulty of a flake is that it won't fail when you're watching; the harness removes that by manufacturing the failure reliably. Which knob works tells you the *family*: if a tight loop reproduces it, suspect async timing or leaked state; if stress reproduces it, suspect a race whose window widens under load; if varying the seed reproduces it, suspect unseeded randomness; if reordering reproduces it, suspect order-dependence. A flake you can reproduce is a flake nearly fixed, because now you can watch the cause and verify the cure.

**One power move.** Once reproduced, *keep the reproduction as the regression test for the fix* — run the exact loop/stress/seed that made it fail, apply your fix, and confirm it now survives hundreds of iterations. This is how you tell a *real fix* (await the actual completion signal, control the clock, seed the randomness, isolate the state — the nondeterminism is gone) from a *band-aid* (a longer sleep that merely lowers the failure rate and will flake again on a slow day).

**Its blind spot.** The harness can only reproduce what your local environment can reproduce. A flake caused by something specific to the CI runner — a particular timezone, a slower disk, a resource ceiling — may refuse to fail locally no matter how hard you stress it, and then the harness is silent and you must instrument in CI itself.

### Coverage collector

**What it is.** The instrument that records which lines (or branches) of code executed during the test run.

**How a staff engineer actually uses it.** As a *floor* and a *trend*, never as a *target*. Line coverage proves a line *ran*; it proves *nothing* about whether the test asserted anything about that line's behavior — a suite can call every function and assert almost nothing while posting a beautiful number. So the staff move is narrow and honest: use coverage to catch the file with *zero* tests (a real, cheap signal) and to watch whether the trend is sliding, and refuse to turn it into a goal, because the moment a coverage number becomes a target people game it with assertion-free tests that color the report green while protecting nothing.

**One power move.** Gate on coverage *of the changed lines in a PR* rather than a whole-repo percentage — it catches genuinely untested new code without the theater of chasing a global number, and it's much harder to game with irrelevant execution.

**Its blind spot.** This is the whole point: coverage is *blind to assertions*. It cannot distinguish a line that's rigorously verified from a line that's merely executed and never checked. That blind spot is precisely the gap the mutation engine exists to fill.

### Mutation testing engine

**What it is.** The instrument that deliberately introduces small changes to your code — flip a comparison, delete a statement, change a constant — and checks whether the test suite *notices*. A *killed* mutant means a test caught the sabotage; a *survived* mutant means behavior that's executed but not actually verified.

**How a staff engineer actually uses it.** As the *truest* measure of whether tests assert real behavior — the direct assault on coverage's blind spot. Where coverage says "this ran," mutation says "if I break this, does anything go red?" Survived mutants are a to-do list of real verification gaps hiding behind green coverage. Because it's *expensive* (it runs the suite many times, once per mutant), the staff engineer never puts it on every PR; they run it on a *cadence* (nightly) or scope it to *changed files*, and they treat its output as guidance for where to add assertions rather than a hard merge gate.

**One power move.** Point mutation testing at your *most safety-critical module first* — the auth check, the money calculation, the permission gate — rather than running it broadly. A survived mutant in a payment path is worth a hundred survived mutants in a log formatter, and scoping this way turns an expensive tool into a targeted one.

**Its blind spot.** Mutation testing tells you a test *would catch* a specific class of code change; it says nothing about whether the test is *testing the right behavior* in the first place. A suite can kill every mutant while asserting a specification that's itself wrong. It measures verification strength, not requirements correctness.

### The quarantine list

**What it is.** A policy made into an instrument: the explicit, visible register of tests known to be flaky, marked non-blocking so they don't hold the team hostage, each with an owner and a path back to the main suite.

**How a staff engineer actually uses it.** As a *holding cell, not a graveyard*. The tutorial instinct on a flaky test is one of two failures: ignore it (and let red lose its meaning) or delete it (and silently lose whatever coverage it had). Quarantine is the disciplined third path — the test stops *blocking merges* but stays *visible and owned*, with an explicit exit criterion. The staff engineer guards the list against becoming where tests go to die: every entry has a name attached, entries are reviewed so the list doesn't grow unbounded, and a test that's been quarantined too long is either fixed or consciously deleted with the coverage loss acknowledged — never left to rot in ambiguity.

**One power move.** Attach an *entry date and owner* to every quarantine record and review the list on a fixed cadence — the age column alone does most of the work, because a test quarantined four months ago with no movement is a decision the team has been avoiding, and making that visible forces it.

**Its blind spot.** The list records *that* a test is quarantined and *who* owns it; it does not fix anything or measure the coverage you're flying without. A large, stable quarantine list can look like healthy process while actually representing a growing hole in your protection — the list can't tell you how much real risk it's hiding. That judgment, again, is yours.

## Choosing under pressure

When it's live and you have to pick the right instrument first, the situation dictates the tool:

**A PR just went red and you need to know if it's you.** Start with the *CI run and its logs* — read up from the first real error, classify it (compile/install vs. assertion vs. infrastructure), and check the *base branch* before assuming guilt. Do not open the test runner until you've classified: an infrastructure error means the code is fine and the runner hiccuped, and reaching for a debugger is wasted motion. If classification says "assertion," *then* the local test runner. If a no-change re-run flips it green, you're not debugging code — you're now in flake territory, go to analytics.

**The suite has gotten painfully slow and people are routing around it.** Start with *runtime and timing reports*, not with parallelization. You cannot parallelize your way out of a suite whose real problem is fifty accidental end-to-end tests hitting a real database — you'd just pay to run waste concurrently. Read the setup-vs-assertion split first, cut the obvious waste, *then* reach for parallelism and sharding once you know the remaining time is genuine.

**A specific test keeps flaking and you're tired of re-running it.** Start with *per-test history* to confirm it's actually flaky (fail-then-pass on unchanged code) and how badly, then go straight to the *reproduction harness* — loop, stress, vary seed, vary order — because you cannot fix what you cannot make fail. Do not add a retry or a longer sleep first; that's sedating the alarm before you've found the fire.

**Coverage is high but a bug still shipped through a green build.** This is the signature of *coverage theater*, and the instrument is the *mutation engine*, scoped to the module the bug shipped through. High coverage plus shipped bugs almost always means executed-but-unasserted code, and mutation testing is the only tool that sees that gap directly. Coverage got you the false comfort; mutation gets you the truth.

## Setup that pays rent

The staff move is that the incident is not the time to add the instrument. The whole point of a green build you can bet a deploy on is that the machinery to *know* is already running when the pressure arrives. Instrument these before you need them:

- **Randomized test ordering, on by default in CI.** Order-dependence is invisible under a stable order and instantly exposed under a varied one. Turn it on while the suite is small and clean, and it flushes leaked-state bugs continuously and cheaply, instead of ambushing you as intermittent flakes after you parallelize. Retrofitting it into a large suite that quietly depends on order is a painful cleanup; having it on from the start makes that dependence impossible to accumulate.

- **Per-test timing and pass/fail history, captured continuously.** You cannot reconstruct last month's runtime trend or a test's flake rate after the fact — the data only exists if you were recording it. Capture it from early, and when a suite "suddenly feels slow" or a test "seems flaky," you have the longitudinal truth instead of a shrug. This one dataset powers runtime defense, flake ranking, shard balancing, and quarantine decisions at once.

- **A full-run safety net, wired up before you ever turn on selection.** The moment you start skipping tests per-PR you've taken on the risk of a silent miss, and the mitigation — a full suite run on a schedule or before release — has to already exist, because bolting it on *after* a selection miss ships a bug is how the miss becomes an incident. Build the net first; then it's safe to start selecting.

- **A quarantine mechanism with ownership and dates, standing empty.** Have the holding cell built before the first bad flake forces the ignore-or-delete choice. When the machinery already exists — non-blocking marker, owner field, entry date, review cadence — confining a confirmed flake is a thirty-second disciplined act instead of a debate under deadline pressure that ends in someone just deleting the test.

- **A "what passing this proves / what it does not" line on every gate.** Before a coverage gate or a mutation cadence goes live, write down in one sentence what a pass actually establishes. This isn't documentation theater — it's the thing that stops a team from believing green means more than it does. When someone later asks "we're at 90% coverage, why did this bug ship?", the pre-written line ("coverage passing proves lines ran, not that behavior was asserted") is already there to keep the gate honest.

See [debug.md](./debug.md) for how these instruments come together when a build is actively slow or untrusted and you have to diagnose it under pressure, and [concepts.md](./concepts.md) for the reasoning ladder that explains *why* each instrument earns its place.
