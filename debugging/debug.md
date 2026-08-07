# Debugging: Debugging at Staff Level — The Playbook

> The ordered moves for cornering a fault fast: how this discipline fails, what you look at first and why, how to halve the search space, how to trap the bugs that won't sit still, the symptoms that lie to you, and when a staff engineer stops root-causing and stabilizes instead.

Everyone can eventually find a bug by staring long enough. The staff engineer finds it *fast, and in a defensible order* — and, just as important, knows the moment to stop finding it and start stopping the bleeding. This playbook is the applied side of the [concepts ladder](./concepts.md): not the ideas, but the sequence you run under pressure, the traps that reliably waste hours, and the judgment calls that separate a controlled investigation from flailing.

Debugging is not a domain like "distributed systems" with its own failure physics; it is the *meta-layer* that fails whenever your model of a system diverges from the system. So the failure modes below are failures of *the investigation itself* as much as of the code — the characteristic ways fault isolation goes wrong.

---

## How this layer fails

The debugging layer has its own signature failure modes, distinct from whatever bug you're chasing:

- **Symptom-chasing.** You fix the place the error *surfaced* instead of where the defect *lives*, and the bug reappears two frames upstream in a new costume. The first error message is usually the last domino, not the first ([L01](./lessons/L01-debugging-mindset-symptom-vs-cause.md)).

- **Confirmation lock-in.** You fall in love with a theory in the first five minutes and spend the next three hours gathering evidence *for* it instead of the one cheap experiment that could *kill* it. This is the single biggest reason hard bugs drag ([L04](./lessons/L04-scientific-loop-hypothesize-falsify.md)).

- **Fixing without reproducing.** You change something, the failure doesn't appear this run, and you declare victory — but you never had a reliable repro, so you can't tell whether you fixed the bug or it just chose not to show up. Every experiment on an unreliable repro is uninterpretable ([L03](./lessons/L03-reproduce-first-always.md)).

- **Multi-variable changes.** You change three things at once, the bug vanishes, and you've learned nothing about which of the three mattered — so the "fix" is a superstition you can't defend and can't safely simplify.

- **Evidence destruction.** The panic reflex to edit code the instant something breaks overwrites the stack trace, the logs, and the reproducible state that would have solved it in one read. Motion masquerading as progress.

- **Over-trusting one instrument.** You keep staring at a debugger on a race condition it structurally cannot show you (pausing changes the timing), or at logs that never recorded the dimension you need. The tool's blind spot becomes your blind spot ([tools](./tools.md)).

- **Comprehension paralysis.** In unfamiliar code you believe you must understand the whole system before you can find the bug, and days vanish reading top to bottom instead of tracing backward from the symptom ([L08](./lessons/L08-reading-unfamiliar-code.md)).

---

## The triage sequence — the first fifteen minutes

Order matters because each step is cheaper than the next and each one makes the next interpretable. Do them in this order and resist the urge to skip ahead:

1. **Read the free evidence before touching anything.** Stack trace, error type, logs, exit code. The system has usually already told you a great deal, and reading it costs nothing and destroys nothing. Classify the error *family* from the exception type, find the topmost frame in *your* code, and note where the error *surfaced* versus where the cause likely lives. First, because it's free and any code change from here on would corrupt it ([L02](./lessons/L02-reading-the-evidence.md)).

2. **State expected vs. actual in one line each.** Convert "it's broken" into "I expected X, I got Y." This is the move that turns a panic into an investigation with a target, and it takes fifteen seconds. Second, because everything downstream is aimed by this framing ([L01](./lessons/L01-debugging-mindset-symptom-vs-cause.md)).

3. **Get a reliable reproduction — ideally minimal.** Turn the report into a precise recipe: inputs, environment, starting state, steps. Establish whether it's deterministic or intermittent, because that single fact changes your entire strategy. Third, because without it every later experiment is uninterpretable — you cannot verify a fix for a failure you cannot trigger ([L03](./lessons/L03-reproduce-first-always.md)). Capture the repro as a failing test and it doubles as your regression guard.

4. **Only now form a falsifiable hypothesis and run the cheapest disproving experiment.** With a repro in hand, you enter the scientific loop: one variable at a time, run the experiment most likely to *kill* your leading theory, keep a written ledger of what's ruled in and out. Fourth, because a hypothesis without a repro is a guess, and a hypothesis you only try to confirm is a trap ([L04](./lessons/L04-scientific-loop-hypothesize-falsify.md)).

The ordering logic is a ladder of cost and trust: free evidence → free framing → the repro that makes all measurement trustworthy → experiments that are now interpretable. Skip step 3 and steps 1, 2, and 4 all become noise.

The one exception: if the system is actively on fire — customers down, data at risk — you jump to **mitigate first** (see the last section) and run this sequence *after* you've stopped the bleeding, preserving evidence as you go.

---

## Localizing the fault — cutting the search space in half

The fastest way to find a fault in a large space is almost never to read the space; it is to *halve* it, see which half still fails, and repeat. The reflex to internalize is "can I cut this in two?" ([L06](./lessons/L06-binary-search-inputs-and-commits.md)). This applies along several axes:

- **Across time (history).** `git bisect` between a known-good and known-bad commit finds the introducing commit in roughly log₂(n) tests, and with a scripted good/bad signal `git bisect run` does it unattended. Use this the instant you hear "it worked last release" — before reading a single diff.

- **Across inputs.** Shrink a failing payload toward a minimal reproducing case: delete half the input, half the config, comment out half the pipeline. Every piece you remove *without the failure disappearing* is a piece you've ruled out — shrinking is itself diagnostic, not just tidying.

- **Across layers.** Split the stack at a seam and ask which side owns the failure: front-end vs. back-end, application vs. dependency, code vs. configuration vs. environment vs. data. One well-chosen probe at a boundary (does the wrong value exist on this side of the API call?) eliminates half the system.

- **Across data flow.** The most surgical cut in code: find where a value is *observably wrong*, find where it was *observably right*, and the defect lives strictly between them. Each probe you place at the midpoint of that span halves the remaining code ([L08](./lessons/L08-reading-unfamiliar-code.md)).

The power of all four is that they are *indifferent to how much you understand the code*. You don't need a theory of why something broke to bisect it — only a clean good/bad signal at each midpoint. The prerequisite every one of them shares is a reliable repro; a flaky signal makes every partition lie.

---

## The hard bugs

The nightmares of fault isolation, and how a staff engineer corners each:

- **The race condition.** Two concurrent operations whose bad interleaving is rare and timing-dependent. The debugger is useless — pausing changes the timing and the bug stops happening. You corner it by *manufacturing* the interleaving: run the operation in a tight stress loop, inject artificial delays or contention at the suspect window, and where the platform allows, control the scheduling so the bad order happens every time. You make it deterministic *before* you try to fix it, because a fix you can't reproduce failing is a fix you can't verify ([L07](./lessons/L07-flaky-tests-and-heisenbugs.md)).

- **The heisenbug.** A bug that moves or vanishes the instant you observe it, because your print statement, debugger pause, or disabled optimization changed the timing or memory layout it depended on. You corner it by changing the *kind* of observation rather than abandoning the hunt: switch from an intrusive breakpoint to timing-neutral sampling, tracing, or post-mortem inspection — observation that doesn't perturb the thing being observed ([L07](./lessons/L07-flaky-tests-and-heisenbugs.md), [tools](./tools.md)).

- **The prod-only bug.** Reproduces in production and nowhere else, won't pause for a debugger, and may be statistical rather than a clean crash. You corner it through the observability stack: metric spike → traces in that window → structured logs by trace ID, then *slice by a high-cardinality attribute* (version, tenant, region, deploy) to discover it's not universal but cohorted. The cohort that isolates it is usually the diagnosis. And you treat every prod-only bug as a gap in instrumentation to close so the next one is visible ([L09](./lessons/L09-production-debugging-observability.md)).

- **The order-dependent / leaked-state bug.** A test that passes alone and fails in the suite (or vice versa), because a previous test leaked shared state — a global, a cached connection, an un-reset singleton, a row left in a DB. You corner it by bisecting *test order*: find the minimal preceding test that triggers the failure, which names the leaked state, then isolate it. The tell is that the failure depends on *what ran before*, not on the test itself ([L07](./lessons/L07-flaky-tests-and-heisenbugs.md)).

- **The clock/timezone bug.** Works in the morning, fails at midnight; passes in one timezone, fails across a DST boundary; flakes only near a date rollover. Time is a hidden, uncontrolled input. You corner it by making time an *injected* value — freeze the clock in the repro, run the suspect logic at the boundary times (midnight, DST switch, year rollover, a leap day), and check every assumption about ordering, duration, and zone. The fix is almost always "stop reading the ambient clock; inject it."

---

## False trails

Symptoms in fault isolation that reliably point people at the wrong cause:

- **The topmost stack frame.** It's where the error *surfaced*, seductively specific, and usually innocent — the null blew up here but was supposed to be set somewhere upstream. Fixing the surface line makes the symptom migrate, not disappear.

- **`git blame` landing on a reformat or rename.** Blame shows the *last* hand on the line, which is frequently a lint sweep or a move commit, not the author of the logic. Trust it and you'll interrogate an innocent commit. Blame *through* the noise commit to the change that actually altered behavior ([L08](./lessons/L08-reading-unfamiliar-code.md)).

- **"It must be the dependency / the framework / the compiler."** The instinct to blame code you didn't write is comforting and almost always wrong. It sends people reading third-party source while their own contract violation sits one function away. Suspect your own code first; the base rate is overwhelmingly with you.

- **The `git bisect` result on a latent bug.** Bisect faithfully finds the commit that made the symptom *appear*, which for a dormant bug is the innocent change that *woke* it, not the one that *wrote* it. Treating the waker as the culprit fixes nothing.

- **The bug that "fixed itself" after an unrelated change.** You changed three things and it went away — but you never isolated which, so the bug isn't fixed, it's *hiding*, and it will resurface when the timing shifts. A vanished bug you can't explain is a false trail, not a resolution.

- **The flaky test dismissed with "just rerun it."** The rerun that passes is not evidence the failure was spurious; it's often a real concurrency defect quietly telling you it exists. "Rerun until green" is how a genuine production race gets shipped ([L07](./lessons/L07-flaky-tests-and-heisenbugs.md)).

- **Correlated-but-innocent telemetry.** In prod, the metric that spiked *alongside* the failure is not necessarily upstream of it — two symptoms of one cause look exactly like cause-and-effect. Correlation in a dashboard is a hypothesis, not a conclusion ([L09](./lessons/L09-production-debugging-observability.md)).

---

## When to stop debugging

Root-causing is not always the priority. The staff judgment is knowing when to stop understanding *why* and start restoring *service* — and doing it without destroying the evidence you'll need later.

**Mitigate first when the clock is against you.** If customers are down, data is at risk, or the error budget is burning, the correct move is to stabilize *before* you understand the cause. The options, roughly in order of preference:

- **Roll back** to the last known-good deploy. If the timeline says "it started when we shipped," rollback is the fastest mitigation and it's reversible — you can always redeploy to reproduce later. This is why a clean deploy history and a fast rollback path are staff-level table stakes.
- **Disable the offending path** — a feature flag off, a route drained, a job paused, traffic shifted away from a bad region or canary. Cut the blast radius even if you don't yet know why.
- **Shed or reroute load** if the failure is capacity- or contention-driven, buying time for the real diagnosis.

The signal to switch into this mode: the *cost of the outage is now growing faster than your understanding is*. When another hour of root-causing costs more than it saves, stabilize.

**Preserve evidence while you stabilize** — this is the part amateurs skip and then regret. Before you roll back or restart:

- **Capture the volatile state.** Grab a heap/core dump, a thread dump, the current log window, the failing request payloads, and a snapshot of the relevant metrics/traces. A restart is a hard reset that erases the crime scene; capture it first.
- **Record the timeline and what you changed.** Note the exact deploy/config/version you rolled back *from* and *to*, and when. Without this you can't reproduce the failure in a safe environment later, and you'll be debugging blind.
- **Keep one reproducer if you safely can** — a shadow instance, a canary held at the bad version, a captured request set — so you can root-cause off the critical path once service is restored.

**Then finish the job off the hot path.** Mitigation is not resolution. The bug is still live, now invisible, and it *will* return. The staff close-out is to root-cause from the preserved evidence, write the regression test that proves the fix and stops the class from silently returning, and run the blameless postmortem that asks "what systemic change makes this whole category impossible" rather than "who erred" ([L10](./lessons/L10-engineering-for-debuggability.md)). The debugging you design away is worth more than the debugging you perform.

---

## See also

- [Tools — the instrument panel](./tools.md) — which instrument answers which question, and each one's blind spot
- [Concepts ladder](./concepts.md) — the method underneath these moves
- [../incident-response/_index.md](../incident-response/_index.md) — the mitigate-first / preserve-evidence flow at full incident scale
- [../sre-reliability-engineering/_index.md](../sre-reliability-engineering/_index.md) — error budgets, rollback discipline, and the reliability frame
- [../resilience-failure-handling/_index.md](../resilience-failure-handling/_index.md) — building systems that fail in ways you can debug
