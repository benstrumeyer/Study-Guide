# Experimentation & A/B Testing: The Debugging Playbook

> When a result looks wrong, too good, or merely confusing — the order to check things in, how to localise the cause, and when to stop digging.

**Tier:** Reference
**Lesson handle:** Before you trust or distrust a result, run the fixed triage sequence — SRM, then exposure sanity, then guardrails, then peeking — and only start free-form investigation once that sequence tells you *where* to look, not whether to look at all.

---

## Intuition

Think about a mechanic diagnosing a car that's making a noise. A bad mechanic starts guessing — "probably the belt" — pops the hood, replaces the belt, the noise is still there, now replaces the alternator, still there, three hours and two unnecessary parts later they finally check the thing they should have checked first: is there enough oil in the engine. A good mechanic runs a fixed sequence before touching anything: check the fluids, check the obvious sensors, listen to *where* the noise changes as the engine's RPM changes, and only then start pulling things apart — and they pull apart the part closest to the symptom first, not the part they personally find most interesting.

Debugging an experiment is the same discipline, and it has the same two failure modes. The first is skipping the fixed sequence and going straight to whatever theory is emotionally satisfying — "the new deploy on Tuesday must have broken it" — which wastes a day chasing a plausible story instead of a confirmed cause. The second is the opposite mistake: refusing to stop. An experimentation pipeline has a *lot* of moving parts — a hash function, a flag SDK, an event pipeline, a stats engine, a human reading a dashboard — and it is always possible to find one more thing to check. Knowing when the marginal hour of digging stops being worth it is as much a skill as knowing where to look first.

This file is the mechanic's checklist for this domain: what actually breaks (the taxonomy), what order to check it in (triage), how to narrow a vague "something's wrong" down to one component (localisation), which bugs are the ones that eat entire afternoons because they don't look like bugs at all (the genuinely hard ones), which theories waste your time even though they *feel* like real leads (false trails), and how to recognise the point where continuing to dig costs more than it could possibly be worth (when to stop).

---

## What's actually happening

### The failure taxonomy: five places a wrong number comes from

Every "this result looks wrong" situation traces back to one of five layers. They sit in a rough pipeline order — a bug at an earlier layer can masquerade as a bug at a later one, which is exactly why triage has to walk them in order rather than jumping to whichever layer feels most likely.

**1. Design/setup failures.** The experiment was configured to answer a question that doesn't match what anyone actually wants to know. The unit of randomisation doesn't match the unit the metric is computed on (Lesson 2), the OEC is a proxy metric that moved for reasons unrelated to the thing anyone cares about (Lesson 4), or the test was never powered to detect the effect size anyone would actually act on (Lesson 5). Nothing is technically broken here — the machine ran correctly and answered the question it was built to answer. The bug is that it's the wrong question.

**2. Assignment failures.** The coin flip itself is biased. A hash function with a distributional flaw, a unit ID that correlates with the outcome, a misconfigured allocation percentage, a targeting rule that unintentionally overlaps with variant eligibility (Lesson 2). This is the most consequential layer to get wrong, because everything downstream inherits the bias silently — the stats engine has no way to know the coin was loaded.

**3. Exposure/instrumentation failures.** Assignment was clean, but the population being analysed isn't the population that was actually exposed (Lesson 3). Eager exposure logging counts units that were bucketed but never saw anything, diluting a real effect toward zero. Dropped events, duplicate events, ad-blockers, bots, clock skew, and identity-stitching failures all corrupt the join between "who was assigned" and "what did they do" before a single statistic runs.

**4. Analysis/statistical-reading failures.** The data is clean, but the *reading* of it isn't. Peeking at a fixed-horizon test and stopping the moment it looks good (Lesson 8), slicing into enough post-hoc segments that one of them wins by chance, mixing frequentist and Bayesian readouts across the same decision, or treating a p-value as "probability the effect is real" rather than what it actually licenses (Lesson 6). Nothing is broken in the pipeline; the mistake lives entirely in the human interpreting a correct number incorrectly.

**5. Organisational/judgment failures.** The data and the reading of it were both fine, and the *decision* built on top of them was still wrong — HARKing (deciding after the fact that the metric that moved was the one you meant to bet on), rerunning a losing test with minor tweaks until one version clears significance by chance, quietly shipping a loser because the team is emotionally invested, or treating a statistically significant tiny effect as automatically worth the engineering cost to ship (Lesson 10).

```mermaid
flowchart TD
  L1["1. Design / setup<br/>wrong unit, wrong metric,<br/>underpowered"] --> L2["2. Assignment<br/>biased hash, bad config,<br/>targeting overlap"]
  L2 --> L3["3. Exposure / instrumentation<br/>dilution, dropped events,<br/>dedup, identity stitching"]
  L3 --> L4["4. Analysis / reading<br/>peeking, segment slicing,<br/>engine mismatch"]
  L4 --> L5["5. Organisational / judgment<br/>HARKing, rerun-till-it-wins,<br/>ship the loser quietly"]

  L2 -.->|"can masquerade as"| L3
  L3 -.->|"can masquerade as"| L4
```

The masquerading arrows matter more than the list itself. An assignment bug (layer 2) that skews which users enter treatment will often *look* like an exposure problem when you first go digging, because the symptom you notice is usually a metric-level oddity, not the root cause directly. This is exactly why triage has to start at the earliest layer and work forward — checking layer 4 first, when the real problem is layer 2, means you'll find nothing, declare the analysis clean, and ship a decision built on a broken coin flip.

### The triage sequence: what to check, in what order, before you investigate anything

The taxonomy tells you *what kinds* of things break. Triage tells you the fixed order to check them in, every single time, before you let yourself go chase a specific theory. The order is not arbitrary — it follows the pipeline, cheapest and most consequential checks first, exactly the way the mechanic checks oil before pulling the engine apart.

```mermaid
flowchart TD
  Start(["A result looks wrong,<br/>surprising, or unclear"]) --> Q1{"SRM check:<br/>does the observed split<br/>match the intended split?"}
  Q1 -->|"fails"| Stop1["STOP. Do not read metrics.<br/>Go to the four-stage<br/>SRM taxonomy (Lesson 7)"]
  Q1 -->|"passes"| Q2{"Exposure sanity:<br/>are we analysing exposed units,<br/>not just assigned ones?"}
  Q2 -->|"no, or unsure"| Fix2["Fix the population definition<br/>before trusting any delta"]
  Q2 -->|"yes"| Q3{"Guardrails:<br/>did anything important<br/>get worse?"}
  Q3 -->|"yes"| Stop3["Stop or fix,<br/>even if the OEC won"]
  Q3 -->|"no"| Q4{"Stopping rule:<br/>are we reading at a<br/>pre-committed point?"}
  Q4 -->|"no, this is peeking"| Wait4["Wait for the horizon,<br/>or use an always-valid method"]
  Q4 -->|"yes"| Q5{"Power:<br/>was this test ever sized<br/>to detect an effect this small?"}
  Q5 -->|"no"| Flag5["A flat result here is<br/>uninformative, not 'no effect'"]
  Q5 -->|"yes"| Read["Only now: read the OEC,<br/>its interval, and decide"]
```

Five gates, in this order, because each one answers "is the layer beneath this trustworthy" before you spend any time on the layer above it:

1. **SRM first, always.** It's the cheapest check in the entire sequence — one chi-squared test — and it invalidates everything else if it fails. Lesson 7 covers the full four-stage root-cause taxonomy for when it does.
2. **Exposure sanity second.** Confirm you're looking at exposed units, not merely assigned ones, and that the exposure event fires at the moment of use rather than eagerly at page load. A clean SRM check on the *assignment* counts tells you nothing about whether the *analysis* population is the exposed population.
3. **Guardrails third.** Before you let yourself get excited about the primary metric, check whether anything you promised to protect got worse. This is a veto, not a footnote — reading guardrails after you've already decided you like the headline number invites motivated reasoning.
4. **Stopping rule fourth.** Confirm you're reading at a point you committed to before the test started, not because the dashboard happened to look good today. If you're reading early because it looks interesting, that's peeking, and the result you're about to read is not the result the test was designed to produce.
5. **Power fifth.** Before treating a flat or ambiguous result as "no effect," confirm the test was ever sized to detect an effect of the size anyone would act on. An underpowered flat result is not evidence of nothing — it's an unanswered question.

Only after all five gates pass does it make sense to actually read the OEC and its confidence interval and turn it into a decision. Everything before that is triage, not analysis — the point of triage is to establish *whether* the number in front of you means anything at all before you spend a single minute interpreting what it means.

### Localisation and bisection: narrowing "something's wrong" to one component

Triage tells you *that* something failed one of the five gates. It usually doesn't tell you *which specific thing* broke. That's a separate skill — bisection — and it's the same idea whether you're hunting a compiler regression or an experiment anomaly: cut the space of possible causes in half, check which half contains the symptom, and repeat.

There are three axes worth bisecting along, and they're independent of each other — a real investigation usually needs at least two of them.

**Bisect over time.** Pull the metric or the SRM p-value as a daily (or hourly) series rather than a single number for the whole experiment window. Does the imbalance appear from day one, or does it start on a specific date? A day-one imbalance points at assignment or setup — the bug was there before any code shipped during the test. An imbalance that starts partway through points at a deploy, an SDK upgrade, a config change, or a traffic-mix shift (a new marketing campaign, a seasonal spike) that happened on that date. This single cut is usually the fastest way to separate "the experiment was born broken" from "something broke it mid-flight."

**Bisect over segments.** Does the anomaly appear in every segment (platform, geography, new vs returning user, traffic source) at roughly the same magnitude, or is it concentrated in one? A uniform anomaly across every segment points at something systemic — the hash function, the core event pipeline, the stats engine's configuration. An anomaly concentrated in one segment (say, only on one client platform, or only for one traffic source) points at something local to that segment's code path — a platform-specific SDK bug, a bot-filtering rule that only fires for one traffic source, a targeting rule that unintentionally scopes to a subset of users.

**Bisect over the pipeline stages themselves.** This is the four-stage taxonomy from Lesson 7 (Assignment, Execution, Log Processing, Analysis), and it generalises beyond SRM specifically to any "the number looks wrong" investigation. Pick one affected unit and trace it by hand through every stage: was it assigned correctly, was the assignment actually executed and rendered, did the exposure event fire and arrive intact, did the analysis query count it correctly. Tracing a single unit end-to-end is slow, but it's the only technique that can find a bug that doesn't show up as an aggregate statistical anomaly at all — a targeting rule, say, that silently drops a handful of users from one arm without ever failing an SRM check, because the numbers involved are too small to register as statistically distinguishable from noise.

```mermaid
flowchart LR
  A["Symptom:<br/>metric or SRM looks wrong"] --> B{"Bisect by time:<br/>present from day 1,<br/>or starts mid-window?"}
  B -->|"day 1"| C["Suspect assignment<br/>or setup"]
  B -->|"starts later"| D["Correlate with deploys,<br/>SDK upgrades, traffic-mix<br/>shifts on that date"]
  C --> E{"Bisect by segment:<br/>uniform across segments,<br/>or one segment only?"}
  D --> E
  E -->|"uniform"| F["Suspect something systemic<br/>(hash fn, core pipeline,<br/>stats config)"]
  E -->|"one segment"| G["Suspect something local<br/>(platform SDK, targeting rule,<br/>traffic-source filter)"]
  F --> H["Trace one affected unit<br/>through all four stages<br/>by hand"]
  G --> H
```

The combination is what actually localises a bug fast. "Starts on March 4th, concentrated on Android only" points you almost directly at whatever shipped to the Android client on March 4th, without needing to trace a single event by hand. "Present from day one, uniform across every segment" points you at something structural in assignment or setup, checkable from configuration alone, with no live-traffic tracing required at all.

### The genuinely hard bugs

Most of the taxonomy above resolves the way a normal bug does: find it, fix it, rerun. A smaller set of failures resist this pattern because the "bug" isn't a bug in the ordinary sense — the pipeline behaved exactly as built, and the confusing part is that the behaviour is *correct* while still producing a result nobody expected. These are the ones that eat the most time, precisely because the instinct to keep hunting for a code defect is wrong.

**The treatment causing its own SRM.** Covered in full in Lesson 7, and worth repeating here because it's the single most common way an investigation runs in circles: the pipeline checks out completely clean — hashing is fine, SDKs are current, logging is intact — and the team is stuck, convinced they must be missing something. The actual cause is that the treatment itself is jarring, broken on some devices, or simply worse in a way that drives some fraction of users away before an exposure event can even fire. There is no pipeline bug to find, because the pipeline isn't the thing that's wrong. The SRM is a real, correct signal about the treatment's effect, arriving through an unusual channel.

**Interaction effects between concurrent experiments.** Two experiments running on overlapping surfaces, each individually clean, can produce a joint effect that neither one shows in isolation — being in the treatment of experiment A statistically changes how a unit responds to experiment B. This doesn't show up as a bug in either experiment's own SRM check or metric read; it only shows up when you specifically ask whether the two experiments' effects are independent, which most teams don't think to ask unless they already suspect it. Mutual-exclusion groups exist specifically to prevent having to debug this after the fact.

**Effects that only exist at a duration you haven't reached yet.** A novelty effect inflates an early read and fades; a primacy effect suppresses an early read while users adjust and then reveals the true effect later (Lesson 10). Reading a test on day three and reading the same test on day twenty-one can produce genuinely different, both-correct numbers, because the underlying effect is not constant over the test's lifetime. There's no bug to fix here — the fix is duration, and recognising that a too-early read isn't wrong so much as it's answering a question about day three, not about the steady state.

**Seasonality and day-of-week confounds that don't show up as SRM.** A metric that swings on weekends, paydays, or a marketing calendar can make an experiment's readout look unstable or contradictory across different sub-windows of the same test, without the split ever being wrong and without any pipeline stage misbehaving. This is why experiment duration is conventionally chosen to cover full weekly cycles rather than stopping mid-cycle — cutting a test short at a point that happens to land on an unusual day produces a real, clean, reproducible-looking number that's still misleading.

**Partial dilution.** Full dilution (analysing assigned-but-never-exposed units) is easy to spot once you know to look for it. Partial dilution is harder: exposure logging is *mostly* firing at the moment of use, but a specific code path — an error boundary, a slow-loading component, a retry — sometimes logs exposure before the variant actually renders. The effect isn't zeroed out, just quietly shrunk, and a shrunk-but-real effect looks statistically identical to "the effect is smaller than we hoped," which is a far less alarming (and far less investigated) conclusion than "our instrumentation has a leak."

**Metric definition drift across a platform or methodology change.** A metric that meant one thing when an experiment was designed can mean something subtly different by the time it's read, if the underlying platform changed its default variance-reduction behaviour, its stats engine version, or its own definition of the metric in the interim (Lesson 6 covers frequentist/Bayesian and methodology-version drift specifically). Comparing this quarter's experiment against last quarter's "same" metric can produce a difference that has nothing to do with either treatment.

### False trails: theories that feel like leads and waste a day anyway

Some investigative instincts are wrong often enough, and plausible-*sounding* often enough, that they deserve to be named and specifically distrusted.

- **"It must be the most recent deploy."** Recency is not evidence. A bug introduced weeks earlier that only manifests under a rare condition, or a targeting rule that's been silently wrong since setup, will get blamed on Tuesday's deploy purely because Tuesday's deploy is the thing everyone remembers. Bisect by time against the actual data before attaching a cause to a date.
- **"The SRM p-value is only mildly low, so it's probably fine."** The SRM check uses a deliberately conservative threshold, stricter than the 0.05 used for metric significance, precisely because the cost of a missed real SRM (shipping a decision on a broken comparison) vastly outweighs the cost of an unnecessary re-check. A p-value that would be unremarkable for a metric result is not automatically unremarkable here — check what threshold your team actually uses rather than importing 0.05 out of habit.
- **"The number moved between two dashboard refreshes, so the platform must be buggy."** A number that moves between reads while a test is still running is usually not a platform bug — it's what a fixed-horizon test *always* does before its horizon, and reading it repeatedly and reacting to the movement is peeking, not evidence of instability (Lesson 8).
- **"We sliced by ten segments and found the one where it's significant, so the effect is real for that segment."** This is the single most common source of a false win, and it feels like a discovery rather than a mistake, which is what makes it dangerous. Ten independent slices at the standard significance threshold produce a false positive in one of them close to half the time by chance alone. A segment finding that wasn't specified before the test started needs to be treated as a hypothesis for the *next* experiment, not as a result of this one.
- **"CUPED / variance reduction gave us a different number than the raw metric, so it must be biased."** Variance reduction changes the *precision* of the estimate, not the direction of a real effect — a shift after turning it on is expected, not a red flag, provided the pre-period covariate genuinely predates the treatment for every unit involved. Confirm the covariate window is clean before treating a changed number as suspicious.
- **"The treatment is losing, so there must be a bug, because we expected it to win."** A losing result is data, not a malfunction. The instinct to go hunting for a pipeline defect specifically because the outcome is unwelcome is a symptom of the organisational failure mode in Lesson 10 (quietly re-running or reframing until a losing test stops losing), not a legitimate debugging lead. Debug because a *gate* failed (SRM, exposure sanity, guardrails), never because the number disagrees with what you hoped for.

### When to stop debugging

There is no gate for this one — it's judgment, and it's worth naming explicitly because "keep digging" is always technically possible and rarely technically necessary. A few honest stopping conditions:

- **The gate that failed has been root-caused and fixed, and a rerun confirms the gate now passes.** This is the clean case: you don't need to understand every downstream ripple of the original bug, you need the gate to pass on fresh data. Stop once it does.
- **The anomaly is real but small enough to fall inside a pre-committed tolerance.** If guardrails held and the SRM check passes cleanly, chasing a metric wobble that's well within the confidence interval you were always going to accept is polishing a result that was never going to change the decision.
- **The remaining candidate causes would cost more to verify than the decision is worth.** A one-way-door, low-stakes UI tweak doesn't warrant the same investigative budget as a pricing change. Match the depth of the investigation to the cost of being wrong, the same way the decision itself should (Lesson 10).
- **The "bug" turns out to be the treatment's real effect.** This is the hardest one to accept, because it means the afternoon spent looking for a pipeline defect was never going to find one. Once assignment, execution, logging, and analysis have each been checked and come back clean, and the honest remaining explanation is that the treatment itself changed behaviour in the way the SRM or metric shows — stop looking for a bug and start treating it as a finding.
- **The deadline for the decision has arrived and the investigation hasn't converged.** The correct move here is not to ship the ambiguous result — it's to say the test is inconclusive and either extend it, rerun it cleanly, or make the call on other grounds (cost, risk, reversibility) with the statistics explicitly set aside. An unresolved investigation is not license to read a number you already know you can't trust.

The unifying thread: stopping isn't giving up, it's recognising that you've reached the point where the next hour of digging has a lower expected payoff than just rerunning clean, accepting a small pre-tolerated wobble, or making the decision on grounds other than the contested number.

---

## The workflow (copy this)

Run this exact sequence any time a result looks wrong, surprising, or merely unclear — before opening a theory-driven investigation of your own.

**Step 1 — Run the SRM check.**
Chi-squared test of observed unit counts against the intended split. If it fails, stop here — do not read any metric — and go straight to the four-stage taxonomy in Lesson 7.

**Step 2 — Confirm the exposure population.**
Are you analysing exposed units, logged at the moment of use, not merely assigned units? If exposure logging is eager or missing, fix the population definition before trusting anything computed on top of it.

**Step 3 — Check guardrails, unconditionally.**
Do this before you let yourself feel good about the primary metric. A guardrail regression is a stop condition regardless of how the OEC looks.

**Step 4 — Confirm you're at the pre-committed read point.**
If you're reading early because the number looks interesting, that's peeking. Either wait for the horizon or confirm an always-valid method is actually in use.

**Step 5 — Confirm the test was powered for an effect this size.**
Before treating a flat or small result as "no effect," check whether the test could plausibly have detected an effect this size in the first place.

**Step 6 — If any gate failed, bisect before theorising.**
Pull the metric or SRM p-value as a time series — does the anomaly start on day one or on a specific date? Slice by segment — is it uniform or concentrated? Only after narrowing along these two axes should you pick a specific pipeline stage to investigate by hand.

**Step 7 — Trace one affected unit through all four pipeline stages.**
Assignment, Execution, Log Processing, Analysis, in that order. Stop at the first stage with a verifiable cause — verified, not merely plausible.

**Step 8 — Ask whether the "bug" is actually the treatment.**
If every stage checks out clean, seriously consider that the anomaly is a real behavioural effect of the treatment rather than a pipeline defect, especially for SRM specifically (Lesson 7's third documented cause).

**Step 9 — Fix the root cause, not the symptom, and rerun clean.**
Redeploy or reconfigure as needed. Do not resume analysis on the contaminated data window — either restart cleanly or, if defensible, exclude the affected window and confirm the gates pass on data collected after the fix.

**Step 10 — Decide whether to keep digging or stop.**
Weigh the remaining candidate causes against what the decision is actually worth. If the gate now passes, the anomaly is within pre-committed tolerance, or the deadline has arrived without convergence, stop and make the call on the terms available — including, if necessary, "inconclusive, rerun."

---

## Produce the artifact

```
# Experiment Debug Log: [Experiment Name]
# Investigator: [name]  |  Date: [date]  |  Symptom noticed: [describe]

## Triage gates (Steps 1-5)
- [ ] SRM check: PASS / FAIL — p-value: ______
- [ ] Exposure population confirmed (exposed units, logged at point of use): YES / NO
- [ ] Guardrails held: YES / NO — which regressed, if any: ______
- [ ] Reading at pre-committed stopping point (not peeking): YES / NO
- [ ] Test was powered for the effect size in question: YES / NO

## If any gate failed — bisection
- Time bisection: anomaly present from day 1?  YES / NO
  - If NO, date it starts: ______  |  correlated deploy/SDK/traffic change: ______
- Segment bisection: uniform across segments?  YES / NO
  - If NO, segment(s) affected: ______

## Pipeline trace (one representative unit)
- [ ] Stage 1 — Assignment checked — result: ______
- [ ] Stage 2 — Execution checked — result: ______
- [ ] Stage 3 — Log Processing checked — result: ______
- [ ] Stage 4 — Analysis checked — result: ______

## Genuinely-hard-bug check
- [ ] Could this be the treatment itself (early abandonment, real behavioural effect)?  YES / NO
- [ ] Could this be an interaction with a concurrent experiment?  YES / NO
- [ ] Could this be novelty/primacy/seasonality rather than a defect?  YES / NO

## Root cause
- Layer: [Design / Assignment / Exposure / Analysis / Organisational]
- Description: ______
- Fix applied: ______
- Verified on fresh data: [ ] gates re-run, all PASS

## Stop/continue decision
- [ ] Root-caused and fixed, rerun clean — STOP
- [ ] Anomaly within pre-committed tolerance — STOP
- [ ] Remaining causes cost more to verify than the decision is worth — STOP, note residual risk: ______
- [ ] Deadline reached, unresolved — DECISION MADE WITHOUT the contested number, on: [cost / risk / reversibility]
- [ ] Continuing to investigate — next step: ______
```

---

## Pitfalls

**Pitfall 1: Starting with a theory instead of the triage sequence.**
The tell: the first thing anyone does is open a specific dashboard or blame a specific recent change, before anyone has run the SRM check.
Fix: Run Steps 1-5 unconditionally, every time, before letting anyone propose a specific cause. The gates tell you *whether* to investigate before anyone wastes time on *what*.

**Pitfall 2: Bisecting only along one axis.**
The tell: someone finds "it started on March 4th" and stops there, without checking whether it's uniform across segments, and spends the rest of the day reviewing every change that shipped on March 4th even though most of them are unrelated.
Fix: Cross both axes — time and segment — before picking a pipeline stage to dig into by hand. The combination narrows the search far more than either alone.

**Pitfall 3: Refusing to consider that the treatment itself is the cause.**
The tell: every pipeline stage has been checked, everything is clean, and the team keeps re-checking the same stages hoping to find something the second or third time through.
Fix: Once all four stages check out, seriously entertain that the anomaly is a real effect of the treatment (early abandonment, a genuine behavioural shift), not a hidden bug. This is Lesson 7's hardest lesson generalised beyond SRM specifically.

**Pitfall 4: Treating a post-hoc segment finding as a debugging lead worth chasing.**
The tell: "it's only broken for mobile users" turns out to be one of a dozen segments someone checked after the fact, and no one asked what the false-positive rate looks like across a dozen unplanned slices.
Fix: A segment difference discovered by slicing after the result already looked odd is a hypothesis for the next experiment, not evidence in this one, unless that segment was specified as a planned comparison before data collection started.

**Pitfall 5: Not knowing when to stop, and shipping a decision on a result no one actually trusts.**
The tell: the investigation has been going for days, nothing has converged, and the team ships anyway because the deadline arrived and stopping felt like failure.
Fix: An unresolved investigation is a legitimate reason to call the result inconclusive and decide on other grounds (cost, risk, reversibility), or rerun cleanly. Shipping an unverified number because time ran out is worse than admitting the test didn't answer the question in time.

**Pitfall 6: Confusing "we found *a* plausible cause" with "we found *the* cause."**
The tell: someone identifies one config issue, fixes it, declares victory, and doesn't rerun the gates to confirm the fix actually resolved the symptom.
Fix: Step 9 exists for a reason — always rerun the triage gates on fresh, post-fix data before trusting the pipeline again. A plausible fix that doesn't get verified is a guess wearing the costume of a resolution.

---

## Terms used

- **Failure taxonomy (this doc)** — the five layers a wrong or confusing experiment result can originate from: design/setup, assignment, exposure/instrumentation, analysis/reading, organisational/judgment; broader than the SRM-specific four-stage taxonomy in Lesson 7, which covers only the assignment-through-analysis pipeline.

- **Triage sequence** — the fixed, five-gate order (SRM, exposure sanity, guardrails, stopping-rule check, power check) run before any free-form investigation, so that *whether* to trust a result is settled before *why* it looks wrong is investigated.

- **Bisection (localisation)** — narrowing the cause of an anomaly by cutting the space of possibilities in half and checking which half contains the symptom, applied along time (when did it start), segment (where does it appear), and pipeline stage (which of the four SRM-taxonomy stages).

- **Genuinely hard bug (this doc)** — a class of anomaly where the pipeline behaved correctly and the confusing result is a real signal (treatment-caused SRM, interaction effects, novelty/primacy, seasonality, partial dilution, metric drift), not a defect to be found and fixed.

- **False trail** — a theory about the cause of an anomaly that feels plausible and wastes investigative time anyway, typically because it substitutes a compelling narrative (recency, a big-looking p-value, an unwelcome result) for actual evidence from the triage gates or bisection.

- **Stop condition (debugging)** — a principled reason to end an investigation: the failed gate is fixed and reverified, the residual anomaly is within pre-committed tolerance, remaining causes cost more to verify than the decision is worth, or the deadline has arrived and the call is made on other grounds.

---

## Going deeper

**Read.** [Lesson 7 — Sample Ratio Mismatch & Trust Checks](./lessons/L07-sample-ratio-mismatch-and-trust-checks.md) for the full four-stage root-cause taxonomy this playbook's bisection technique generalises from, plus the SRM chi-squared mechanics in detail.

**Read.** [Lesson 8 — Peeking, Sequential Testing & Multiple Comparisons](./lessons/L08-peeking-sequential-and-multiple-comparisons.md) for why a number moving between reads is usually not a platform bug, and the two legitimate fixes if you genuinely need to look early.

**Read.** [Lesson 3 — Exposure & Instrumentation](./lessons/L03-exposure-and-instrumentation.md) for the mechanics behind dilution, eager exposure logging, and the event-quality defects that show up as exposure-layer bugs in this playbook.

**Read.** [Lesson 10 — Judgment: Deciding, and Being Wrong Well](./lessons/L10-judgment-and-organisational-reality.md) for the organisational-layer failures (HARKing, rerun-till-it-wins, quietly shipping the loser) that no amount of pipeline debugging will catch, because nothing in the pipeline is actually broken.

**Practice.** Take a past experiment your team already read and decided on, and run the ten-step workflow against it retroactively, purely as an exercise — pull the SRM p-value, check exposure logging, confirm the stopping rule that was actually used. Finding that a shipped decision would have failed a gate it was never checked against is uncomfortable and exactly the point: it's cheaper to build the triage reflex on a past decision than to discover the gap live, under deadline, on the next one.

---

## See also

- [Concepts (the route up)](./concepts.md) — why the ten-rung ladder is ordered the way it is; this playbook assumes you can place a symptom on that ladder.
- [Tools](./tools.md) — the instrument panel (SRM check, exposure log, stats engine, A/A harness) this playbook tells you when and in what order to reach for.
- [Dictionary](./dictionary.md) — every term used above, defined in one place.
- [Rubric](./rubric.md) — rate yourself 1-10.
- [Lesson 2 — Randomisation & Assignment](./lessons/L02-randomisation-and-assignment.md) — the assignment-layer mechanics (hashing, bucket space, sticky bucketing) behind several failures in the taxonomy above.
- [Feature Flags & Entitlements](../feature-flags-and-entitlements/_index.md) — for debugging a guarded rollout specifically rather than a formal experiment, its L08 is the delivery-side mirror of the SRM-and-rollback material this playbook draws on.
</content>
