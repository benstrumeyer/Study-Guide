# Experimentation & A/B Testing: Tools

> The instrument panel between "we shipped a variant" and "we know it worked."

An experimentation platform is not one tool. It's a stack of instruments, each answering a narrower question than the last, and each one lying to you in a specific, predictable way if you read it alone. The dashboard that shows "B is winning" sits on top of an assignment engine, an exposure log, a stats engine, and a trust-check layer — and the entire discipline of doing this well is knowing which instrument to distrust first when the top-line number looks too good, too fast, or too weird. Most bad calls in this domain are not statistics mistakes. They are someone reading the top instrument and never walking down to the one underneath it that was quietly broken.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Assignment / hashing engine** | Which variant does this unit belong to, deterministically? | Foundation for everything — check first when a result looks impossible |
| **Exposure / event log** | Did this unit actually see the treatment, and when? | Whenever the analysed population might not match the assigned population |
| **SRM check** | Is the observed split the split we configured? | Before reading any metric, every single time |
| **Stats engine (frequentist or Bayesian)** | Is the observed difference distinguishable from noise, and by how much? | Once the split is confirmed clean |
| **Power / sample-size calculator** | Could this test even detect the effect we care about, given the traffic and duration we're planning? | Before launch, not after a null result |
| **CUPED / variance-reduction layer** | Can we shrink noise using data we already had before the test started? | When traffic is scarce and duration is expensive |
| **Guardrail metric dashboard** | Did anything important get worse while the primary metric moved? | Every read, alongside the OEC, never skipped |
| **A/A test harness** | Is the whole pipeline — hashing, logging, stats — trustworthy when there's no real difference to find? | Before trusting a new platform, SDK, or metric definition |
| **Feature-flag / guarded-rollout console** | Is this a measured experiment or just a monitored release? | Before choosing a mechanism, and when deciding whether to roll back |
| **Holdout group** | What is the cumulative effect of everything we've shipped, not just one change? | Quarterly or annual impact accounting, not per-experiment reads |

```mermaid
flowchart TD
  A["Result lands on the dashboard"] --> B{"Assignment engine:<br/>is hashing deterministic<br/>and unbiased?"}
  B -->|"suspect"| B1["Stop — audit the hash<br/>function and seed"]
  B -->|"trusted"| C{"SRM check:<br/>does the split match<br/>the config?"}
  C -->|"mismatch"| C1["Stop — do not read<br/>the metrics at all"]
  C -->|"clean"| D{"Exposure log:<br/>are we analysing<br/>exposed units, not just<br/>assigned ones?"}
  D -->|"assignment only"| D1["Fix the population<br/>before trusting the delta"]
  D -->|"exposure-based"| E{"Guardrails held?"}
  E -->|"no"| E1["Stop or fix,<br/>even if the OEC won"]
  E -->|"yes"| F["Stats engine reads the OEC,<br/>power calculator confirms<br/>the test could have seen this"]
  F --> G["Decision"]
```

## Core tools, deeply

### The assignment / hashing engine

**What it is.** The piece of code — client SDK, server SDK, or edge worker — that takes a stable unit identifier (a user ID, an anonymous device ID, an account ID) plus an experiment seed and deterministically maps it to a bucket, and from the bucket to a variation. No network call is needed once the ruleset is in hand, because the hash is a pure function.

**How it's actually used.** Every causal claim the experiment will ever make lives in this one function. It gets treated as code that must be reviewed and tested like any other correctness-critical path, not as configuration. Two properties matter more than anything else: the hash must distribute unit IDs uniformly across buckets (a biased hash quietly skews the split before a single user is even logged), and the same unit must land in the same bucket every time it's hashed with the same seed, so a user doesn't flicker between variations across sessions. Sticky bucketing — keeping a unit's assignment stable even when the identity attribute used to hash changes, such as an anonymous ID becoming a logged-in account — is handled with a fallback identity plus a version marker on the bucketing scheme, so a scheme change doesn't silently reshuffle everyone mid-test.

**One power move.** When two experiments touch overlapping surfaces, use a different seed per experiment even though the unit ID is the same. That decorrelates bucket membership across experiments, so being in the treatment of experiment A doesn't statistically nudge you toward the treatment of experiment B.

**Blind spot.** The hashing engine has no idea whether the unit it just bucketed was ever exposed to the difference. It answers "who is assigned," full stop — it cannot tell you who saw anything.

### The exposure / event log

**What it is.** The record of what actually happened downstream of assignment: which units reached the code path that rendered the variation, and which events they subsequently fired. Assignment and exposure are different moments, and analysing on the wrong one is one of the most common ways a real experiment produces a fake number.

**How it's actually used.** The load-bearing discipline is logging exposure at the moment of use — the instant the code path that shows the variant actually executes — rather than eagerly at page load "just in case we need it." Eager exposure logging inflates the denominator with units that were bucketed but never actually saw anything, which dilutes any real effect toward zero and makes a winning variant look flat. The log is also where identity stitching, deduplication, and clock-skew problems live: events arriving twice, arriving out of order, or arriving under two different identifiers for the same person all corrupt the join between assignment and outcome before any statistics run.

**One power move.** Log exposure and the metric event with the same unit identifier and a shared join key from day one, even for experiments you don't think you'll ever need to re-analyse. Retrofitting clean exposure logging onto a test that's already running means the clean data you needed simply never existed.

**Blind spot.** The event log tells you what was recorded, not what was true. Ad-blockers, bot traffic, and dropped requests all produce silent gaps that look identical to "this user didn't do the thing" — the log cannot distinguish "didn't convert" from "we never heard about it."

### The SRM (sample ratio mismatch) check

**What it is.** A chi-squared test comparing the observed counts in each variation against the intended split (a 50/50 test that logs 55/45 is a mismatch). It is usually the very first thing an experimentation platform's report screen shows, precisely because it has to be checked before anything else is trusted.

**How it's actually used.** Treated as a gate, not a footnote: if the SRM check fails, the metrics underneath it are not read, discussed, or shown to stakeholders, no matter how compelling the headline number looks. A conservative p-value threshold is a common industry convention for flagging severe mismatches — the exact number varies by convention rather than being fixed by any single paper. When SRM fires, the investigation follows a four-stage taxonomy: Assignment (hashing, targeting rules, overlapping experiments), Execution (SDK version, caching, a treatment that makes users leave the page faster than control), Log Processing (event dedup, dropped or delayed events, bot filtering), and Analysis (joins, filters, date windows, segment definitions). Some platforms wire this check directly into an automatic rollback for a guarded rollout, so a bad split halts the release without a human needing to notice the chart first.

**One power move.** Alert on SRM the same way you'd alert on an error-rate spike — pipe it into on-call, not just a dashboard someone might glance at. A mismatch caught on day one of a two-week test saves the whole test; caught on day thirteen, it's a wasted two weeks.

**Blind spot.** A clean SRM check proves the *count* of units in each bucket matches expectation. It says nothing about whether those units are otherwise comparable, and it cannot catch a subtler imbalance that doesn't show up as a raw count mismatch — for instance a targeting rule that biases *which* users enter the experiment at all, evenly across both arms.

### The stats engine (frequentist and Bayesian, side by side)

**What it is.** The layer that turns raw counts and metric values into a readout: a p-value and confidence interval, a probability that one variation beats another, or both. Modern platforms increasingly ship both a frequentist and a Bayesian engine and let the experimenter pick per experiment or per organisation, because the two answer genuinely different questions — "how surprising is this data if there were no real effect" versus "given this data, how likely is it that B is actually better."

**How it's actually used.** The engine choice is read as part of the experiment's setup, not an afterthought applied at report time, because switching frameworks mid-test or comparing results generated under two different methodologies is a common way to quietly p-hack without realizing it. Confidence interval *width*, not just whether it crosses zero, is read as information: a wide interval that happens to exclude zero is not the same kind of evidence as a narrow one, even if both are technically "significant." Statistical significance and practical significance are also kept as two separate questions — a real, well-powered, tiny effect can be statistically solid and still not worth the engineering cost of shipping it.

**One power move.** Confirm which methodology is used for sequential or continuously-monitored reads specifically, not just for a single fixed-horizon readout, because a platform can change its underlying methodology between versions, and results computed under an older method can sit right next to results computed under a newer one in the same account without any visual distinction.

**Blind spot.** The stats engine trusts its inputs completely. It has no way to know the split was wrong, the exposure log was inflated, or the metric was a bad proxy — it will compute a perfectly correct-looking answer to the wrong question all day long.

### The power / sample-size calculator

**What it is.** A calculator, usually built into the platform's experiment-setup flow, that takes a metric's baseline value and variance, a minimum detectable effect (MDE), a desired power, and a traffic estimate, and returns either a required sample size or a required duration.

**How it's actually used.** Run *before* launch, as a design decision rather than a post-hoc excuse. The output reframes the plan from "let's run this for two weeks" to "given our traffic, two weeks lets us detect a 3% lift with 80% power — is that the smallest effect we'd act on?" If the honest answer is no, the choice is to run longer, find a less noisy metric, or accept that the test can't answer the question being asked. This is also the tool that turns "the test came back flat" into a meaningful statement or an empty one — a flat result from a well-powered test is evidence of no effect; a flat result from an underpowered test is evidence of nothing at all.

**One power move.** Recompute power using the *actual* observed variance partway through a test's planned horizon, not just the estimate used at design time. Real-world variance is frequently higher than the estimate, silently under-powering a test that looked fine on paper.

**Blind spot.** The calculator has no opinion on whether the metric it's sizing for is the right metric. It will happily tell you exactly how long to run a test on a proxy metric that has nothing to do with the outcome you actually care about.

### CUPED / variance-reduction

**What it is.** A covariate-adjustment technique that uses a unit's pre-experiment behaviour (their value on the same or a correlated metric before the test started) to reduce the variance of the metric being measured, without touching the sample size or the traffic. Reported variance reductions in the original published work were substantial on the metrics it was tested against; it is now shipped as a built-in or default option in several mainstream platforms rather than something teams implement from scratch.

**How it's actually used.** Reached for when traffic is the binding constraint — when running longer or getting more users isn't realistically available, but historical data on the same units already exists. It effectively buys statistical power without buying more time or more visitors, which makes it one of the few free lunches in this domain. It requires that pre-experiment data exist and be joinable to the same unit identifier used for assignment, which is a real prerequisite, not a footnote — new users with no history get no benefit from it.

**One power move.** Check whether variance reduction is on by default in the platform being used, and understand exactly what pre-period window it's drawing from, before comparing results against an experiment run on a platform where it's off. Two tests with identical raw effect sizes can report meaningfully different confidence intervals purely because one had this turned on.

**Blind spot.** It reduces noise; it does not reduce bias. A biased assignment or a broken exposure log will get you a tighter confidence interval around the *wrong* number, which is arguably worse than a wide interval around it, because it looks more trustworthy.

### Guardrail metric dashboard

**What it is.** The set of metrics tracked alongside the primary OEC that are not what you're trying to improve, but that must not get meaningfully worse — page load time, error rate, unsubscribe rate, support ticket volume. Read at every check, not just when something feels off.

**How it's actually used.** As a veto, not a footnote. A variant can win decisively on the primary metric and still not ship, because it degraded something the team pre-committed to protecting. Reading guardrails *after* deciding you like the primary result is backwards and invites motivated reasoning — the discipline is deciding what the guardrails are and what would trigger a stop, before the data comes in, so the decision rule doesn't bend to fit a result someone is already emotionally attached to.

**One power move.** Pre-register a specific guardrail threshold, not just "keep an eye on it." "Latency must not regress by more than 5%" is a decision rule; "watch latency" is a thing that gets rationalized away when the primary metric looks great.

**Blind spot.** Guardrails only catch what someone thought to guard. A genuinely novel failure mode — a variant that's fine on every tracked metric but breaks something nobody thought to measure — sails straight through this check.

### The A/A test harness

**What it is.** An experiment with no real treatment: both arms get identical experience, and the only thing being tested is the platform itself — hashing, logging, and statistics running against a case where the true effect is known to be exactly zero.

**How it's actually used.** As a calibration check before trusting a new platform, a new SDK version, or a newly defined metric with anything real. If an A/A test regularly reports statistically significant differences at a rate matching the nominal false-positive rate (roughly one in twenty at the conventional 5% threshold), the pipeline is behaving. If it fires "significant" far more often than that, something in assignment, logging, or the stats engine is broken, and every live experiment run on that same pipeline is suspect until it's fixed.

**One power move.** Run an A/A test any time a metric definition changes materially, not only when standing up a brand-new platform. A metric's join logic or filter conditions changing is just as capable of breaking trust in the pipeline as a new SDK is.

**Blind spot.** An A/A test that passes proves the pipeline is unbiased *for the conditions it ran under*. It does not prove the pipeline will stay unbiased under a different traffic mix, a different season, or a different metric — it's a snapshot of trust, not a permanent guarantee.

### The feature-flag / guarded-rollout console

**What it is.** The delivery-and-safety layer that sits next to, but is not the same thing as, the experimentation platform. A plain flag just turns something on for a percentage of traffic with no measurement attached. A guarded rollout adds metric monitoring on top of that gradual delivery and, on several platforms, an SRM check and automatic rollback if something regresses or the split goes wrong.

**How it's actually used.** As the answer to "does this need to be a full experiment, or just a monitored release?" Every experiment needs a flag underneath it to control exposure, but almost no flag needs to become a full experiment — most changes are either obviously good (ship it behind a guarded rollout and watch guardrails) or genuinely uncertain enough to deserve statistical rigor (run it as a real experiment with power analysis and a pre-committed read date). Reaching for full experimentation machinery on every change is expensive in traffic, calendar time, and analyst attention that a guarded rollout would have spent more cheaply.

**One power move.** Decide, before rollout starts, which category a change falls into — measured experiment or monitored release — rather than defaulting to whichever tool is already open. Retrofitting statistical rigor onto a change that's already at 100% traffic is usually too late to say anything trustworthy about its effect size.

**Blind spot.** A guarded rollout's monitoring answers "did anything obviously break," not "what is the actual effect size, and are we confident in it." It's built for safety during delivery, not for the precision an experiment needs to answer a genuinely uncertain question.

### The holdout group

**What it is.** A slice of traffic deliberately excluded from a feature, or a whole family of features, for an extended period — weeks to a year — specifically so the *cumulative* effect of everything shipped can be measured against a group that never got any of it. This is a different question from any single experiment's readout.

**How it's actually used.** Individual experiments answer "did this one change help." A long-running holdout answers "did the last six months of changes, taken together, actually move the number we care about" — a question no sequence of individual A/B tests can answer on its own, because effects can offset, interact, or simply not add up the way the individual wins suggested. Some platforms now support scoping a holdout to a specific feature area rather than the entire product, which makes the technique usable without giving up an entire slice of users to a permanently frozen experience.

**One power move.** Report the holdout comparison on a fixed cadence (quarterly, say) as an organisational health check, independent of any individual team's roadmap — it's the check that catches the case where every team's dashboard shows wins but the top-line number hasn't actually moved.

**Blind spot.** A holdout measures the aggregate; it says nothing about which individual change inside that period was responsible for how much of the effect. It's an accounting tool, not a diagnostic one.

## Choosing under pressure

- **"The result looks too good to be true."** Check SRM first, then walk down to the assignment engine and the exposure log before you believe the stats engine. A result that looks impossible usually is — the plumbing broke somewhere below the number you're staring at.
- **"The test came back flat and we're about to conclude 'no effect.'"** Go to the power calculator before you accept that conclusion. A flat result from an underpowered test is not evidence of anything; it's an unanswered question wearing the costume of an answer.
- **"Traffic is too thin to run this the normal way."** Reach for CUPED or another variance-reduction option before concluding the test simply can't be run. Check whether it's already on by default on the platform in use.
- **"We're not sure this needs a real experiment."** Default to a guarded rollout unless the change is genuinely uncertain enough to justify the traffic and calendar cost of a powered test with a pre-committed read date. Most changes don't need the heavier machinery.
- **"Individual experiments keep winning but the top-line metric isn't moving."** That's a holdout question, not a single-experiment question — the wins may be real and still not add up, or may be cannibalising each other.
- **"We just adopted a new platform, SDK, or metric definition."** Run an A/A test before trusting anything real on it. Calibrate the instrument before reading it under pressure.

## Setup that pays rent

The instruments above are worth almost nothing if they're wired up after a result is already in front of stakeholders. Configure these before the first real experiment runs, not during the argument about whether to trust one:

- **Instrument exposure logging at the point of use, for every surface you might ever test**, from day one. Retrofitting clean exposure data onto a live or finished experiment means the data you needed never existed.
- **Wire the SRM check into an alert, not just a report-screen widget.** A mismatch caught on day one saves the test; caught at the end, it's a wasted run.
- **Run an A/A test on any new platform, SDK, or materially changed metric definition** before trusting a real result on it, and keep the result on file as a calibration record.
- **Decide the metric, the guardrails, and the stopping rule before launch, in writing**, so no one is inventing the decision rule after seeing which way the data leans.
- **Confirm which stats methodology (and which version of it) is active before comparing two experiments' results**, especially on a platform that has changed its underlying method over time.
- **Stand up at least one long-running holdout** if the organisation ships frequently enough that individual-experiment wins could plausibly be offsetting each other unnoticed.

## See also

- [The route up (concepts)](./concepts.md) — the 10-rung ladder these tools serve.
- [Rubric](./rubric.md) — rate yourself 1-10.
- [Dictionary](./dictionary.md) — every term used above, defined.
- [Feature Flags & Entitlements](../feature-flags-and-entitlements/_index.md) — the delivery-side mirror of the guarded-rollout tooling above.
</content>
