# LLM App Evaluation: Debugging at Staff Level

> When the evals themselves are the thing that's broken — the taxonomy of how a measurement discipline fails, the first-fifteen-minutes triage sequence, and when a staff engineer stops root-causing and stabilizes instead.

"Debugging" here is not debugging the LLM feature. It is debugging the *evaluation of* the feature — diagnosing when your measurement instrument has started lying to you. This is the harder problem, because a broken feature announces itself with angry users, while a broken eval announces itself with a *green dashboard and a false sense of safety*. The failure mode of evaluation is silence. This page is the playbook for hearing it anyway.

It assumes the vocabulary of [./concepts.md](./concepts.md) and the instrument panel in [./tools.md](./tools.md). When a term is thin, go back to the rung it came from.

---

## How this layer fails

The characteristic failures of evaluation are not crashes. They are *disagreements between the number and reality*, and they come in a small number of recognizable shapes.

**The false-green suite.** Every metric passes, and the feature is bad anyway. Usually one of: a scorer measuring shape while the content rots (schema-valid JSON with the wrong answer inside), a golden set that has drifted away from real traffic so it no longer tests what users send, or a metric that maps to something convenient rather than to real harm. This is the most dangerous failure because it manufactures confidence.

**The flapping gate.** A CI eval that goes red and green on identical code, because it demands more determinism than a sampled system can provide. Left alone it trains the team to ignore red — at which point the gate is worse than no gate, because a real regression now hides among the false alarms.

**The overfit eval.** The score climbs run after run while real-world quality stalls or drops. You have optimized a prompt hard against a fixed set until it learned the *set* rather than the *task* — Goodhart's law (Rung 10) made concrete. The tell is a score that improves faster than your intuition says it should.

**The miscalibrated judge.** An LLM-as-judge whose verdicts have quietly diverged from human judgment — position bias never mitigated, verbosity bias rewarding length, self-preference favoring one model family, or a rubric so vague the judge invented its own standard. The score is precise and wrong.

**The average that lies.** A stable overall number hiding a slice that fell off a cliff while another improved and masked it. Common after a model swap; invisible unless you look per slice.

**The unreproducible number.** A score you cannot recreate, because the run wasn't pinned — temperature, prompt version, model version, or dataset snapshot weren't recorded — so "v7 scored higher" is a claim you cannot defend and a movement you cannot attribute.

**The stale ground truth.** Expected outputs that were correct when authored and are now wrong, because the product's definition of "good" changed underneath the set. The suite faithfully enforces last quarter's spec.

---

## The triage sequence

When a number surprises you — a score jumped, a gate flapped, a user hit a bug your green suite missed — resist the urge to change the prompt. The first fifteen minutes are about locating *which layer is lying*, in this order and for these reasons.

**First: is the number reproducible?** Re-run the exact eval, unchanged, two or three times. This comes first because everything downstream is meaningless if the number is noise. If it swings run-to-run on identical inputs, you don't have a quality problem, you have a *variance* problem — go straight to the flapping-gate playbook below. If it's stable, the movement is real and worth explaining.

**Second: did the instrument change, or did the feature?** Before blaming the model, check what actually moved — prompt version, model version, *and the eval set and scorer themselves*. A score can drop because the feature regressed or because someone edited the golden set, retuned a threshold, or bumped the judge model. This is second because it is the cheapest cut and the most commonly overlooked: half of "the model got worse" incidents are really "the eval changed." Read the run-history tags (Rung 9) and diff the eval config, not just the feature.

**Third: read the per-case flips, never just the aggregate.** Pull the specific cases that changed verdict since the last good run. This is third because it converts a scalar mystery into a concrete list of outputs you can *look at*. Two failing cases and two newly-passing ones can leave the aggregate flat while something real broke. The flip list tells you exactly where to point your eyes.

**Fourth: read the actual outputs on the flipped cases.** With a short, concrete list in hand, read the model's real output next to the expected one. This is where you finally learn *why* — and often discover it wasn't the feature at all: the expected answer was stale, the scorer was brittle, or the case was ambiguous. Only now, with a located fault, do you decide what to fix.

The discipline is that each step is cheaper than the next and rules out a whole class of cause. You do not read outputs (step four, expensive) until you have confirmed the number is real (step one), the instrument is stable (step two), and you know which handful of cases to read (step three).

---

## Localizing the fault

The eval stack has layers — dataset, scorer, judge, harness, gate — and the game is cutting the search space in half rather than staring at all of it.

**Bisect the stack vertically.** When a score is wrong, ask which layer to distrust first by swapping one for a known-good version. Run the *same outputs* through a dead-simple scorer (exact/normalized match, or your own eyes on ten cases). If the simple scorer agrees with reality and your fancy one doesn't, the fault is in the scorer or judge, not the feature. If both disagree with reality, the feature genuinely moved. One swap halves the stack.

**Bisect the dataset by slice.** A wrong aggregate is a sum over slices. Break it down by language, length, difficulty, feature area, and you almost always find the movement concentrated in one slice while the rest held. That collapses "the feature got worse" into "the feature got worse *on long inputs*," which is a debuggable statement. The slice with the movement is your search space; the rest is noise you can set aside.

**Bisect the timeline by version.** With run history tagged by prompt and model version, binary-search the version at which the score moved. The offending version *is* the change that caused it — you have attributed the regression to a specific diff without reading a single output. This only works if you instrumented versioning before you needed it (see [./tools.md](./tools.md), "Setup that pays rent").

**Bisect the judge against humans.** When you suspect the judge, don't argue with it in the abstract — pull a dozen cases, judge them yourself, and compute agreement. Low agreement localizes the fault to the rubric or the judge model; high agreement exonerates the judge and sends you back to the feature. Cheap, decisive, and it turns "I don't trust the judge" into a number.

**Isolate variance from signal.** For a flapping case, run it N times at the current temperature and count the spread. If it's genuinely bistable, you've localized the problem to non-determinism in that case, not to your change — and the fix is repeats-and-majority or a lower eval-run temperature, not a prompt edit.

---

## The hard bugs

**The heisenbug case (non-determinism).** A case that passes when you run the suite and fails when the reviewer re-runs it — same input, same code. It's not haunted; it's sampling variance sitting near the scorer's threshold, flipping on the model's run-to-run variation (which persists even at temperature 0 via provider-side variance). A staff engineer corners it by *measuring the variance directly* — run it many times, look at the pass-rate distribution — rather than treating a single run as truth. If a case lives near the threshold, either move the threshold off the knife's edge (calibrated against humans) or gate it with repeats-and-majority. You do not "fix" a heisenbug case by re-running until it's green; you make its variance visible and then decide.

**The silent regression (prod-only, model-swap).** Overall quality dips after a model swap in a way no user reports and the aggregate score barely moves. It hides because the loss in one slice is masked by a gain in another. The corner is *per-slice diffing before the swap* (Rung 9) — never trust the average across a model change — plus watching online guardrail distributions in the days after, because a silent regression often shows up as a drift in refusal rate or output length before any single output looks alarming.

**The overfit-eval bug (Goodhart).** The score keeps climbing and the feature doesn't feel better. The suite has become a target instead of a measure, and the prompt has learned its quirks. Cornering it requires an instrument the fixed suite cannot provide: a *held-out set the optimizer never saw*. Score against held-out cases and refresh from live traffic; if the held-out score lags the optimized score, you have your proof. The tell to internalize is that a suspiciously perfect number is a smell, not a trophy.

**The stale-ground-truth bug (clock-related).** Cases that were correct when authored now fail correct outputs, because the product's definition of "good" moved. It masquerades as a feature regression — the suite goes red on a change that was actually an *improvement*. Corner it by reading the failing expected outputs against the *current* spec, not the model's outputs. If the expected answer is what's outdated, the bug is in the golden set, and the fix is re-establishing ground truth, not touching the feature. This is why a golden set is a living product with an owner (Rung 10), not a checked-in constant.

**The calibration-decay bug (slow, invisible).** A judge that was trustworthy six months ago and has quietly drifted from human judgment as prompts, data, and the judge model changed. No single event breaks it; it erodes. The corner is *scheduled re-calibration* against a banked human-labeled set — you catch decay by measuring agreement on a cadence, because by construction nothing else will tell you it happened.

---

## False trails

**"The model got worse."** The reflex explanation, and often wrong. Check the *instrument* first — a changed golden set, a retuned threshold, a bumped judge model, or a stale expected answer produces an identical symptom for free. Attribute to the feature only after you've cleared the eval config.

**A green suite means the feature is safe.** It means the feature is safe *on the failure modes you already encoded*. The suite is structurally blind to the input nobody imagined — which is the input that causes your next incident. Green is "no known regressions," never "no problems."

**A high judge score means high quality.** Only if the judge is calibrated. An uncalibrated judge with verbosity bias will happily rank a longer, worse answer above a crisp correct one, and hand you a confident number for it. The score is precise; precision is not accuracy.

**The failing case is the bug.** Sometimes the failing case is *the eval's* bug — an ambiguous prompt, a stale expected answer, an over-strict scorer rejecting a correct paraphrase. Read the actual output before you "fix" the feature; you may be about to break a correct feature to satisfy a broken test.

**The average moved a little, so nothing much happened.** A small average move can be a large move in one slice cancelled by another. "The aggregate is basically flat" is the sentence said right before a per-slice look finds the cliff. Small aggregate movement is a reason to slice, not a reason to relax.

**A perfect score is good news.** A suspiciously perfect score against a fixed suite is more likely overfitting than excellence. Treat 100% as a prompt to reach for a held-out set, not as a win.

---

## When to stop debugging

The staff judgment is knowing that root cause is not always the first job. When an eval failure is actively blocking the team — a flapping gate wedging every merge, or a suite gone red on what you strongly suspect is a *test* problem rather than a *feature* problem — you stabilize first and diagnose second. The rule of thumb: if the broken instrument is costing more than the risk it's currently guarding, mitigate now, root-cause later.

**Mitigate-first moves, in rough order of preference.** Convert a flapping blocking gate to informational for the moment so merges flow, rather than deleting it (deletion loses the signal entirely). Roll back to the last prompt or model version whose score you trust, buying time to diagnose without a degraded feature in front of users. Quarantine a single suspect case out of the blocking set rather than disabling the whole suite. Widen a threshold only as a *temporary, logged* measure, never as a quiet permanent loosening — a threshold silently relaxed under pressure is how a suite dies.

**Preserve evidence while you stabilize.** This is the part juniors skip and staff never do. Before you roll back or quarantine, capture the exact failing inputs with full context — prompt version, model version, the actual outputs, the scores — and *promote the reproducing case into a permanent regression case*. The whole point of the offline/online loop (Rung 7) is that a failure caught once becomes a case forever; a fire you put out without saving the input is a fire you will fight again. Rolling back the *feature* while promoting the *case* is the move that stabilizes production and hardens the suite in a single stroke.

**Then decide whether root cause is even worth it.** Not every eval anomaly deserves a full investigation. A one-off variance flap on a case near the threshold may deserve a threshold nudge and nothing more. Reserve deep root-causing for failures whose blast radius is large — the metrics guarding real product harm (Rung 10) — and spend your evaluation budget where a regression would cost the most. Knowing which anomalies to *let go* is as much a staff skill as knowing which to chase.

---

## See also

- [./tools.md](./tools.md) — the instrument panel these failures happen inside
- [./concepts.md](./concepts.md) — the 10-rung ladder every failure mode here traces back to
- [../llm-agent-engineering/_index.md](../llm-agent-engineering/_index.md) — the parent guide; evaluation is its measurement layer
- [../testing-in-ci/_index.md](../testing-in-ci/_index.md) — for flapping-gate and non-determinism-tolerance machinery
- [../quality-assurance/_index.md](../quality-assurance/_index.md) — the broader QA discipline this sits within
