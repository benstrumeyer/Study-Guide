# Lesson 7 — Sample Ratio Mismatch & Trust Checks

> SRM is the canary: a chi-squared test against the intended split, the four-stage root-cause taxonomy, vendor alerting with auto-rollback, and A/A tests.

**Tier:** Advanced  ·  **Lesson handle:** Before reading any metric, run the SRM check — a chi-squared test of observed unit counts against the intended allocation, flagged at a conservative p < 0.0005 by convention — and if it fails, walk the four-stage taxonomy (Assignment, Execution, Log Processing, Analysis) to find the cause instead of guessing.

---

## Intuition

Picture a courtroom. Before a single witness is called, before a single piece of evidence is weighed, the judge checks whether the jury was seated properly — twelve people, selected by a documented random process, no one excluded who should have been included. If the jury pool was tampered with, it doesn't matter how compelling the testimony turns out to be. The verdict is void, not because the evidence was weak, but because the process that was supposed to produce a fair hearing didn't run the way it claimed to. You don't get to say "well, the testimony was pretty convincing, so let's keep the verdict anyway." A corrupted jury selection poisons everything downstream, no matter how sound the reasoning built on top of it looks.

Sample ratio mismatch (SRM) is that jury-selection check for an experiment. Before you look at conversion rate, revenue per user, click-through, anything — you check whether the users who showed up in your control and treatment groups arrived in the proportions you intended. If you split traffic 50/50 and your logs show 51,200 users in control against 48,900 in treatment, that's probably fine — random noise. But if you see 54,000 against 46,000, something is *sorting* users into groups in a way that correlates with the outcome you're trying to measure, and every number you compute from that data is now describing the sorting bug, not the treatment effect.

This is the part people resist, because it feels like throwing away a result you worked for. You ran the experiment for three weeks. You have a p-value. It says treatment wins. Surely you can just... look at it? No. An SRM failure doesn't mean "the result is a little noisier than usual." It means the mechanism that was supposed to make control and treatment comparable in every way except the treatment itself has broken, and you no longer know what you're comparing. The result isn't weak evidence. It's not evidence at all. Twyman's law — any figure that looks interesting or different is usually wrong — exists for exactly this moment: the treatment "winning" is often the tell that something upstream of the winning number is broken, not a cause for celebration.

---

## What's actually happening

### Why unequal counts break everything downstream

Randomised assignment (Lesson 2) is the single mechanism that lets you attribute a difference in outcomes to the treatment rather than to some other difference between the groups. It works because, in expectation, control and treatment are identical on every dimension — age, device, time of day, prior behaviour, everything — except which variant they saw. That symmetry is what makes "treatment converted 2% better than control" mean "the treatment caused a 2% lift" rather than "the treatment group happened to be a luckier or different population."

A sample ratio mismatch is direct, structural evidence that the symmetry didn't hold. If your intended split was 50/50 and the observed counts are meaningfully off that ratio, something is systematically pulling more (or fewer) units into one arm — and "systematic" is the dangerous word. A coin flip that lands heads 51% of the time over a huge number of flips is unremarkable noise. A coin that lands heads 54% of the time, reliably, in a way a chi-squared test flags as essentially impossible under a fair-split hypothesis, is not a noisy coin. It's a biased process. The bias might correlate with exactly the outcome you're measuring — for example, if a bug causes users on slower devices to fail assignment into treatment more often, and slower-device users also convert worse, your treatment group now systematically excludes a population that would have dragged its numbers down. The treatment doesn't look better because it *is* better. It looks better because you accidentally removed a group of unhappy users from its denominator.

This is why the rule is absolute rather than a matter of degree: a failed SRM check means the result is uninterpretable, not merely noisier. You cannot "adjust for it" after the fact by squinting at the topline number, because you don't know what the bias correlates with or how much it moved anything. The only correct response is to stop, find the root cause, fix it, and rerun — not to report the number with an asterisk.

### The mechanic: a chi-squared test against your intended split

The check itself is simple enough to run by hand on a napkin. You know your intended allocation — say, 50/50, or 33/33/34 across three arms. You have observed counts of units (usually users, but see Lesson 3 for why the unit of exposure matters) that landed in each arm. A chi-squared goodness-of-fit test compares the observed counts against the counts you'd expect if the true split really were 50/50 (or whatever you configured), and produces a p-value: how surprising would this level of imbalance be, if the assignment mechanism were working exactly as intended and the only thing driving the imbalance were chance?

A regular metric significance test asks "is there a real difference in outcomes." The SRM check asks a different, prior question: "is the input to this whole comparison trustworthy." Because it's a gate rather than a headline finding, practitioners commonly use a stricter threshold than the standard 0.05 used for metric significance — a p-value below roughly **0.0005** is a widely used conservative convention for flagging severe SRM. Treat that number as an industry rule of thumb, not a citation to a specific paper's stated threshold — different teams and platforms calibrate their own cutoff, and the point of using a small threshold at all is that you'd rather occasionally re-check a healthy experiment than let a genuinely biased one slip through and poison every metric read afterward.

Why so much stricter than 0.05? Because false positives here are cheap (you re-check the pipeline, find nothing, move on) and false negatives are expensive (you ship a decision based on a comparison that was never valid). The asymmetry in cost justifies the asymmetry in threshold.

### The four-stage taxonomy: an ordered search, not guesswork

The instinct when an SRM check fails is to start poking at the last thing you touched — the metrics dashboard, the newest code change, whatever's top of mind. That's guesswork, and it wastes time because SRM can originate at any point along a long pipeline, and the pipeline has a natural order: a unit gets assigned to a variant, the assignment gets executed and the unit is exposed, that exposure gets logged, and the logs get processed into the counts you're now staring at. Walking that pipeline in order — Assignment, Execution, Log Processing, Analysis — turns "something is wrong somewhere" into a structured search with four buckets, each with its own characteristic failure modes.

**Stage 1 — Assignment.** This is the hashing and bucketing step itself (Lesson 2): the deterministic function that maps a unit ID into a variant. Bugs here mean the randomisation itself is biased before anything else runs. Example causes: a hash function with a distributional flaw that doesn't spread values evenly across buckets; a unit ID that isn't actually random or uniformly distributed (using something correlated with the outcome, like an account creation timestamp, as part of the hash input); allocation percentages that were configured wrong (someone typed 60/40 meaning to type 50/50); or a targeting rule that unintentionally overlaps with variant eligibility, silently excluding some users from one arm.

**Stage 2 — Execution.** Assignment decided who *should* see which variant. Execution is whether that decision actually got carried out and rendered. Example causes: a bug in one variant's code path that throws an error and falls back silently to control, inflating control's count; a feature flag SDK that fails open to a default variant on timeout or network error; caching that serves a stale (wrong) variant to some fraction of requests; or — the subtle one — a treatment that is genuinely worse in some way that makes affected users leave the page, close the app, or abandon the session before an exposure event can even fire, so they never get logged as exposed to treatment at all. That last cause is the case where the bug isn't a bug in your pipeline — it's the treatment's own effect creating the mismatch, and it deserves particular respect because "fix the pipeline" doesn't apply; the fix is understanding what about the treatment is causing people to vanish.

**Stage 3 — Log Processing.** Exposure happened and an event fired. Log processing is everything between "an exposure event was emitted" and "a clean count sits in your analysis table." Example causes: deduplication logic that treats two genuinely separate exposures as one and drops one of them, or that fails to dedupe and double-counts; an ETL job that filters out malformed events, and one variant happens to produce malformed events more often; event schema changes that silently break parsing for one variant's payload; or bot/crawler filtering that disproportionately strips traffic from one arm because of some correlated signal (e.g., treatment renders differently enough that an automated scanner treats it differently).

**Stage 4 — Analysis.** The counts are clean, but the query or join that produces the number you're staring at is wrong. Example causes: a join to a user table that drops rows for one variant because of a mismatched key format; a date-range filter that's applied inconsistently across variants because of timezone handling; double-counting from a fan-out join; or accidentally re-aggregating an already-deduplicated exposure table.

The value of the taxonomy isn't that it hands you the answer — it's that it tells you where to look first and in what order, and it stops you from declaring victory after checking one plausible-sounding cause. Assignment problems are the most consequential (they mean randomisation itself never held) and the cheapest to check first, since they usually show up as a static configuration or hashing issue you can verify without touching live traffic. Execution and log-processing problems require tracing an actual request or event through the system. Analysis problems are the easiest to fix once found, but also the easiest to mistake for a genuine SRM if you don't realize the raw counts were fine and the bug is purely downstream in your own query.

### The check itself, visually

```mermaid
flowchart LR
    A["Intended split<br/>e.g. 50 / 50"] --> C{"Chi-squared<br/>goodness-of-fit test"}
    B["Observed counts<br/>e.g. 54,000 / 46,000"] --> C
    C --> D{"p < flagging threshold?<br/>(conservative convention,<br/>e.g. p &lt; 0.0005)"}
    D -->|"No"| E["PASS<br/>proceed to metrics"]
    D -->|"Yes"| F["FAIL — SRM detected<br/>STOP: result is uninterpretable"]
    F --> G["Walk the four-stage taxonomy"]
```

### The taxonomy as an ordered search

```mermaid
flowchart TD
    Start(["SRM check failed"]) --> S1["Stage 1: Assignment<br/>hashing/bucketing itself"]
    S1 -->|"e.g. biased hash function,<br/>wrong allocation config,<br/>targeting overlap"| Found1{"Cause found?"}
    Found1 -->|"Yes"| Fix1["Fix config/hashing, rerun"]
    Found1 -->|"No"| S2["Stage 2: Execution<br/>was the decision carried out?"]
    S2 -->|"e.g. fallback-to-control on error,<br/>stale cached variant,<br/>treatment drives early abandonment"| Found2{"Cause found?"}
    Found2 -->|"Yes"| Fix2["Fix code path or note<br/>treatment-caused effect"]
    Found2 -->|"No"| S3["Stage 3: Log Processing<br/>event to clean record"]
    S3 -->|"e.g. dedup drops events,<br/>schema break, bot filtering skew,<br/>outdated SDK"| Found3{"Cause found?"}
    Found3 -->|"Yes"| Fix3["Upgrade SDK / fix pipeline, rerun"]
    Found3 -->|"No"| S4["Stage 4: Analysis<br/>query that produced the count"]
    S4 -->|"e.g. bad join, timezone filter,<br/>double-counted fan-out"| Fix4["Fix query, rerun"]
```

### Vendors treat SRM as a first-class safety mechanism, not an FYI

SRM checking has moved from "something a rigorous team does manually with a spreadsheet" to a shipped, automated guardrail in modern experimentation platforms — because the cost of shipping a decision on a broken comparison is high enough that vendors build the check in rather than leaving it to user discipline.

LaunchDarkly's implementation is a good concrete example of what "first class" looks like in practice. It warns when there is **99% or greater probability that units are not arriving at the expected rate** — i.e., the SRM check itself is framed as a probability threshold rather than a raw p-value, but it's doing the same conceptual job: is this imbalance too extreme to be chance. Where that warning surfaces depends on what kind of rollout you're running: for a full experiment it's placed **above the Exposures section**, front and center before you'd get to any metric result, which is a deliberate UI decision that mirrors the "check this before reading any metric" rule — you cannot scroll past the SRM warning to get to the lift number without seeing it first. For a **guarded rollout**, the same warning surfaces on the flag's **Monitoring tab**, because a guarded rollout is watching a live release rather than running a formal experiment (Lesson 9 covers that distinction in depth).

The safety mechanism goes one step further than warning: LaunchDarkly's guarded rollouts can **automatically roll back** the release if SRM is detected, or if the rollout fails to reach a minimum number of contexts (units) needed to evaluate it at all. That's the platform treating "the assignment mechanism isn't behaving as configured" with the same urgency as "the guardrail metric regressed" — both are conditions serious enough to pull the release back without waiting for a human to notice.

LaunchDarkly also names its three most common real-world causes, which map neatly onto the taxonomy and are worth internalizing as the first three things to check:

1. **Outdated JavaScript SDKs** — an Execution/Log-Processing-stage cause; older client SDK versions have bugs in how they emit or batch events, and specific versions are directly implicated.
2. **Event deduplication in older SDKs** — a Log-Processing-stage cause; deduplication logic meant to prevent double-counting can instead drop legitimate distinct events, undercounting one arm.
3. **Treatment variations that cause users to leave the page faster than control** — an Execution-stage cause, and the important one to sit with, because it isn't a plumbing bug at all. If the treatment is jarring, broken, or simply worse in a way that drives people away before an exposure or subsequent event can fire, the treatment itself is generating the SRM. Fixing this one isn't a code fix to your telemetry pipeline; it's a finding about the treatment.

The documented remediation for the SDK-related causes is concrete rather than hand-wavy: upgrade to **JS SDK ≥ v2.23.0** and **React Web SDK ≥ v2.28.0**, versions where the relevant event-handling bugs were fixed. That specificity is itself instructive — "keep your client SDKs current" is not a platitude in this context, it is a documented, versioned prerequisite for trustworthy exposure counts.

```mermaid
sequenceDiagram
    participant Users
    participant Flag as Guarded rollout (flag)
    participant Monitor as Monitoring tab
    participant Rollback as Auto-rollback

    Users->>Flag: Requests arrive, assigned to control/treatment
    Flag->>Monitor: Exposure and metric events stream in
    Monitor->>Monitor: Continuously compute observed split vs intended split
    Monitor->>Monitor: Detect 99%+ probability units arriving at wrong rate
    Monitor-->>Flag: SRM warning surfaced on Monitoring tab
    Monitor->>Rollback: SRM condition (or minimum context count unmet)
    Rollback->>Flag: Automatically roll back release
    Flag-->>Users: All traffic reverted to control
    Note over Monitor,Rollback: No human had to notice first
```

### A/A tests: validating the pipeline before it has an opinion

An A/A test runs the exact same experiment infrastructure — the same assignment mechanism, the same exposure logging, the same metric pipeline — but serves both arms the identical experience. There is no treatment to have an effect. If everything is working, an A/A test should behave exactly like a null result: the SRM check should pass, and the metric differences between the two (identical) arms should look like noise consistent with your expected variance, with no systematic pattern.

The value of an A/A test is that it isolates the pipeline from the treatment. If a real experiment shows an SRM failure, you don't yet know whether the cause lives in the assignment/logging/analysis machinery or in something specific to that particular treatment's behaviour (recall LaunchDarkly's third cause above — a treatment can *cause* its own SRM). Running an A/A test on the same experimentation setup, ideally before you trust it with anything that matters, answers a narrower and more tractable question: does the plumbing itself introduce SRM even with no treatment effect in play? A clean A/A result doesn't prove no future experiment will ever have an SRM problem — a bad treatment can still create one, as shown above — but it does rule out the pipeline as a standing, structural source of bias, which narrows your search dramatically the next time a real experiment fails its check.

Treat A/A tests as a validation step for new experimentation infrastructure or after any significant change to assignment, SDK versions, or logging — not a one-time box you tick and forget. A pipeline that passed an A/A test a year ago, before three SDK upgrades and a re-platforming of the event pipeline, tells you nothing about today.

### Twyman's law as the standing reflex

Twyman's law — any figure that looks interesting or different is usually wrong — is the mental posture that makes all of the above a reflex rather than a checklist you remember only when something feels off. The natural human response to a surprising, exciting result (treatment up 12%! a huge win!) is to want to believe it and move toward shipping. The disciplined response is the opposite: the more remarkable the number, the more suspicious you should be of the plumbing that produced it, and the SRM check is the first and cheapest place that suspicion should land, precisely because it is checkable in seconds and, if it fails, saves you from believing a number that was never real.

---

## The workflow (copy this)

Run this sequence every time you sit down to read an experiment's results — before opening the metrics dashboard.

**Step 1 — Pull the intended split.**
Confirm the allocation you configured: 50/50, 33/33/34, unequal traffic ramp, whatever it is. Write it down. This is your null hypothesis for the chi-squared test.

**Step 2 — Pull the observed unit counts per arm.**
Count units (not events — see Lesson 3 on the distinction), using the same unit the experiment randomises on.

**Step 3 — Run the chi-squared goodness-of-fit test.**
Compare observed counts against the expected counts implied by your intended split. Get a p-value.

**Step 4 — Apply the flagging convention.**
If the p-value is below your team's chosen conservative threshold (commonly around 0.0005, as an industry convention — confirm what threshold your own platform or team has adopted rather than assuming), treat this as an SRM failure. If your platform reports the check as a probability rather than a raw p-value (as LaunchDarkly does, at 99%-or-greater), use its stated threshold instead of translating it yourself.

**Step 5 — If it fails, stop reading metrics. Full stop.**
Do not open the guardrail dashboard. Do not check if the "interesting" result is at least directionally sensible. The result is uninterpretable until the SRM is resolved. This is the hardest step to actually follow under deadline pressure, and it's the one that matters most.

**Step 6 — Walk the four-stage taxonomy in order.**
Check Assignment first (hashing, bucketing config, unit ID quality, allocation percentages), then Execution (fallback behaviour, flag SDK health, whether the treatment itself is driving users away), then Log Processing (dedup logic, event schema, filtering, SDK versions), then Analysis (joins, date filters, aggregation bugs). Stop at the first stage where you find a plausible, verifiable cause — but verify it, don't just stop at the first plausible-sounding story.

**Step 7 — Fix the cause, not the symptom.**
If it's a code bug, fix and redeploy. If it's a config error, correct it. If it's the treatment itself driving abandonment, that's a finding to report, not a bug to patch — decide whether that's an acceptable, expected effect of the treatment (rare) or a sign the treatment itself needs to change.

**Step 8 — Rerun the SRM check on fresh data before trusting the experiment again.**
Do not resume analysis on the contaminated data window. Either restart the experiment cleanly or, if defensible, exclude the affected window and confirm SRM passes on data collected after the fix.

**Step 9 — Only now, read the metrics.**
This is the gate reopening. Everything from Lessons 4 through 6 — OEC, guardrails, confidence intervals, sequential testing — only means what it claims to mean once you're past this step.

---

## Produce the artifact

```
# SRM Check Log: [Experiment Name]
# Checked by: [name]  |  Date: [date]  |  Experiment window: [start] to [end]

## Intended allocation
- Arm A (control): [e.g., 50%]
- Arm B (treatment): [e.g., 50%]
- (add rows for additional arms)

## Observed counts
- Arm A: [count] units
- Arm B: [count] units
- Total: [count] units

## Chi-squared test
- Expected count Arm A (given intended split): [count]
- Expected count Arm B (given intended split): [count]
- Chi-squared statistic: [value]
- p-value: [value]
- Threshold used for flagging: [e.g., p < 0.0005, team convention]
- Result: [ ] PASS — no SRM detected   [ ] FAIL — SRM detected, stop and diagnose

## If FAILED — taxonomy walk
### Stage 1 — Assignment
- [ ] Hashing/bucketing function checked — result: ______
- [ ] Unit ID quality checked (uniform, uncorrelated with outcome) — result: ______
- [ ] Allocation percentages in config match intended split — result: ______
- [ ] Targeting rules checked for unintended overlap/exclusion — result: ______

### Stage 2 — Execution
- [ ] Per-variant error rates / fallback-to-control rate checked — result: ______
- [ ] Flag SDK behaviour on timeout/error checked — result: ______
- [ ] Caching checked for stale-variant serving — result: ______
- [ ] Considered: is the treatment itself causing early abandonment before exposure fires? — result: ______

### Stage 3 — Log Processing
- [ ] Deduplication logic checked per variant — result: ______
- [ ] Event schema / parsing checked per variant — result: ______
- [ ] Bot/crawler filtering checked for per-variant asymmetry — result: ______
- [ ] SDK versions checked against known-fixed versions — result: ______

### Stage 4 — Analysis
- [ ] Join keys checked for per-variant row loss — result: ______
- [ ] Date-range/timezone filtering checked for consistency — result: ______
- [ ] Aggregation/fan-out checked for double-counting — result: ______

## Root cause found
- Stage: [Assignment / Execution / Log Processing / Analysis]
- Description: ______
- Fix applied: ______
- Fix deployed/verified: [date]

## Re-check after fix
- Re-run SRM check on post-fix data: [ ] PASS  [ ] FAIL
- Decision: [ ] restart experiment cleanly  [ ] exclude contaminated window, resume  [ ] other: ______

## A/A validation (if applicable)
- Last A/A test run on this pipeline: [date]
- Result: [ ] clean (no SRM, no systematic metric difference)  [ ] issue found: ______
```

---

## Pitfalls

**Pitfall 1: Reading the metrics before checking SRM.**
The tell: someone opens the results dashboard, sees a big lift, and starts drafting the "ship it" message before anyone has looked at unit counts. The excitement of a good number is exactly the condition under which this check gets skipped.
Fix: Make the SRM check the literal first tab, the first query, the first thing on the runbook — mirror the vendor pattern of surfacing it above the results, not below them. If your tooling doesn't put it first automatically, put it first by habit.

**Pitfall 2: Treating an SRM failure as "the result is a bit noisier" rather than "the result is void."**
The tell: someone says "well, it's close to 50/50, let's just look at the number anyway" or reports the lift with a footnote about the imbalance instead of withholding it.
Fix: There's no partial credit here. An SRM failure means you don't know what population you're comparing, which means you don't know what the number describes. Treat it the same as a corrupted jury pool — the verdict doesn't get reported with an asterisk, it gets thrown out and redone.

**Pitfall 3: Guessing at the cause instead of walking the taxonomy in order.**
The tell: someone jumps straight to "must be the new deploy from Tuesday" because it's the most recent change, spends a day investigating, finds nothing, and is now no closer to a diagnosis than when they started.
Fix: Start at Assignment and move forward through Execution, Log Processing, Analysis. It's cheap to rule out a stage and expensive to chase a hunch that turns out to be the wrong stage entirely. The order matters because problems compound — an Assignment bug will often produce symptoms that look like they belong to a later stage.

**Pitfall 4: Missing that the treatment itself is the cause of the SRM.**
The tell: the pipeline checks out clean — hashing is fine, SDKs are current, logging is intact — and the team is stuck, assuming they must be missing a bug somewhere.
Fix: Ask whether the treatment could be causing users to leave before they're ever logged as exposed. This is Execution-stage but it isn't a code bug; it's a real behavioural effect of the treatment. If a redesign is jarring, broken on some devices, or simply repellent, some fraction of the treatment group will bounce before your exposure event fires, and no amount of pipeline debugging will find a bug that isn't there.

**Pitfall 5: Using the standard 0.05 significance threshold for the SRM check itself.**
The tell: someone runs the chi-squared test, gets p = 0.03, and either dismisses it as "not significant, we're fine" or panics unnecessarily over routine noise, because they're using the same threshold they'd use for a metric result.
Fix: The SRM check is a gate, not a metric finding, and the cost asymmetry (a missed real SRM is far more expensive than an unnecessary re-check) justifies a much stricter, conservative threshold — commonly around p < 0.0005 by convention. Confirm what your own platform or team actually uses rather than assuming 0.05 applies here.

**Pitfall 6: Never running an A/A test, so a real SRM failure has no baseline to compare against.**
The tell: an experiment fails its SRM check and the team has no idea whether this pipeline has ever produced a clean, unbiased split, because it's never been tested without a treatment in play.
Fix: Run an A/A test when new experimentation infrastructure goes live, and again after any meaningful change to assignment logic, SDK versions, or the logging pipeline. A pipeline with a known-clean A/A history narrows your search dramatically when a real experiment later fails.

---

## Terms used

- **Sample ratio mismatch (SRM)** — observed unit counts across experiment arms diverging from the intended allocation by more than chance would explain; a structural signal that assignment or measurement is biased, not a "noisier" result.

- **Chi-squared goodness-of-fit test** — the statistical test comparing observed per-arm unit counts against the counts expected under the intended allocation, producing a p-value used to flag SRM.

- **Four-stage taxonomy (Assignment, Execution, Log Processing, Analysis)** — an ordered set of pipeline stages, from Fabijan et al.'s KDD 2019 SRM taxonomy, used to search for an SRM's root cause rather than guess at it.

- **Guarded rollout** — a flag-plus-metrics release mechanism (covered fully in Lesson 9) that can monitor for SRM on a live release and auto-roll-back if detected, distinct from a formal experiment's SRM warning surface.

- **A/A test** — an experiment where both arms receive an identical experience, used to validate that the assignment/exposure/logging pipeline itself doesn't introduce SRM or spurious metric differences before it's trusted with a real treatment.

- **Twyman's law** — any figure that looks interesting or different is usually wrong; the reflex that treats a surprising or exciting result as grounds for suspicion of the pipeline, not celebration.

- **Root cause vs. symptom (SRM context)** — the distinction between a pipeline bug (assignment, execution, logging, analysis) and a treatment that is itself causing the mismatch (e.g., driving early abandonment); the fix differs depending on which it is.

---

## Going deeper

**Read.** Fabijan, Blackburn, Munson, "Diagnosing Sample Ratio Mismatch in Online Controlled Experiments: A Taxonomy and Rules of Thumb for Practitioners," KDD 2019 — the source of the four-stage taxonomy used in this lesson, with the diagnostic rules of thumb spelled out in full. It's a practitioner-facing paper, not a dense statistics text, and repays a full read rather than a skim.

**Read.** LaunchDarkly's documentation on sample ratios (for experiments) and guarded rollout monitoring (for guarded rollouts) — worth reading both because they show the same underlying check surfaced two different ways depending on whether you're running a formal experiment or a live-release safety net, and it grounds the abstract taxonomy in a concrete vendor implementation.

**Practice.** Take a real (or synthetic) experiment's raw exposure log and manually compute the chi-squared statistic by hand or in a spreadsheet, rather than trusting a platform's built-in check as a black box the first few times. Understanding exactly what "expected count" and "observed count" mean for your specific unit of randomisation will make the vendor tooling far more legible when it flags (or doesn't flag) a real experiment later.

**Bridge to Lesson 8.** SRM is the trust check you run once, before reading a result. Lesson 8 covers a different and related trust problem — what happens when you look at a result *repeatedly* while it's still running (peeking), and how sequential testing methods and multiple-comparison corrections let you look early and often without those repeated looks themselves inflating your error rate the way naive repeated peeking would.
