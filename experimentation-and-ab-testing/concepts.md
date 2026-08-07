# Experimentation & A/B Testing — Concepts

The spine of this guide is one sentence: **an A/B test buys a causal claim, and everything you build is either the machinery that makes that claim valid or a check that it hasn't quietly become invalid.**

That dictates the order. You cannot judge a p-value before you know what claim it is attached to (rung 1). You cannot make a causal claim without random assignment (rung 2), and assignment is worthless if the users you counted never actually saw the change (rung 3). Only then does it make sense to ask *what are we measuring* (rung 4), *could we even have detected it* (rung 5), and *what does the number license us to say* (rung 6). Rungs 7-8 are the two failure classes that quietly break everything above them — a broken split, and looking too often. Rung 9 separates the delivery mechanism from the measurement so you stop calling every rollout an experiment. Rung 10 is judgment: when not to run one at all, and how organisations misread the ones they do run.

The single most common path into trouble is skipping 2-3 and 7 — teams learn the statistics and never learn that most bad results are *plumbing*, not maths.

```mermaid
flowchart TD
  A["1. What an experiment claims<br/>(causal, not correlational)"] --> B["2. Randomisation &amp; assignment<br/>(the source of the claim)"]
  B --> C["3. Exposure &amp; instrumentation<br/>(did they actually see it?)"]
  C --> D["4. Metrics, OEC &amp; guardrails<br/>(what counts as better)"]
  D --> E["5. Power, MDE &amp; sample size<br/>(could we have seen it?)"]
  E --> F["6. P-values, intervals, two engines<br/>(what the number means)"]
  F --> G["7. SRM &amp; trust checks<br/>(is the result even real?)"]
  G --> H["8. Peeking, sequential, multiplicity<br/>(how looking breaks it)"]
  H --> I["9. Flags vs guarded rollouts vs experiments<br/>(right mechanism)"]
  I --> J["10. Judgment<br/>(when not to, and how orgs misread)"]

  G -.->|"invalidates everything above"| D
  H -.->|"invalidates everything above"| F
```

Each rung assumes only the ones below it.

---

### Rung 1 — What an Experiment Claims
**Cluster:** control vs treatment; the counterfactual; causal vs correlational evidence; hypothesis stated before data; unit of randomisation; why before/after and cohort comparisons are not experiments; the OEC as the thing you decided on.
**Handle:** An experiment is a machine for building a parallel universe you can subtract.

**Why here:** every later rung is a defence of this claim. If you don't know what is being claimed, you cannot tell which defect matters.
[Lesson →](./lessons/L01-what-an-experiment-claims.md)

### Rung 2 — Randomisation & Assignment
**Cluster:** random assignment as the source of causality; unit of randomisation (user / session / account / device) and the cost of mixing them; deterministic hashing of a stable ID with a seed; bucket space; hash quality as correctness (GrowthBook's documented v1 bias flaw vs the recommended v2 double-hash into 10,000 buckets); `hashAttribute`; sticky bucketing via `fallbackAttribute`, `bucketVersion` / `minBucketVersion`; the anonymous-to-logged-in identity seam.
**Handle:** The causal claim lives entirely in the coin flip — so the coin flip is code you must audit.

**Why here:** immediately after the claim, because it *is* the claim. Deterministic hashing also explains why assignment needs no network call, which sets up the client/server discussion next.
[Lesson →](./lessons/L02-randomisation-and-assignment.md)

### Rung 3 — Exposure & Instrumentation
**Cluster:** assignment vs exposure and the dilution from analysing the wrong one; client-side vs server-side decisioning; the flicker problem and its mitigations; bootstrapped flag payloads; ad-blockers, bots and lost events; deduplication, ordering, identity stitching, clock skew; Adobe's current client path being the Adobe Experience Platform Web SDK (`alloy.js`) rather than at.js.
**Handle:** You can only measure what you logged, and you can only claim about users who were actually exposed.

**Why here:** the bridge between "who got which variation" and "what data reaches analysis." Skip it and every downstream number is measuring a population you never defined.
[Lesson →](./lessons/L03-exposure-and-instrumentation.md)

```mermaid
sequenceDiagram
    participant U as User
    participant App as App / SDK
    participant Flag as Flag service
    participant Log as Event pipeline
    participant An as Analysis

    U->>App: request
    App->>Flag: fetch ruleset (cached or bootstrapped)
    App->>App: hash(seed + unitId) -> bucket -> variation
    Note over App: assignment is local and<br/>deterministic, no round trip
    App->>Log: assignment event
    App-->>U: render variation
    App->>Log: exposure event (code path actually reached)
    U->>App: converts
    App->>Log: metric event
    Log->>An: joined by unit id
    An->>An: SRM check first, then metrics
    Note over An: if the split is wrong,<br/>stop — do not read the result
```

### Rung 4 — Metrics, OEC & Guardrails
**Cluster:** the Overall Evaluation Criterion; primary vs secondary vs guardrail metrics; per-user and ratio metrics and how the denominator changes the answer; proxy-metric traps; metric sensitivity; pre-registering the decision rule.
**Handle:** Decide what "better" means before you can see which answer you'd prefer.

**Why here:** once the pipeline can be trusted to describe a population, you must fix what you are comparing — before power, because you cannot size a test for an undefined metric.
[Lesson →](./lessons/L04-metrics-oec-and-guardrails.md)

### Rung 5 — Power, MDE & Sample Size
**Cluster:** variance; statistical power; minimum detectable effect; sample size and its conversion into calendar duration; the split-ratio lever; why an underpowered test is worse than none; variance reduction as buying power without buying traffic; CUPED (Deng, Xu, Kohavi & Walker, WSDM 2013 — pre-experiment covariate adjustment, ~50% variance reduction reported on Bing metrics) now shipped as a platform default in GrowthBook (with post-stratification on Enterprise) and listed among Amplitude Experiment's built-ins.
**Handle:** Ask "what is the smallest effect this test could possibly see?" before you launch, not after it comes back flat.

**Why here:** power is a property of metric + traffic + duration, so it must follow the metric. It also pre-empts the most common misread — treating "not significant" as "no effect."
[Lesson →](./lessons/L05-power-mde-and-sample-size.md)

### Rung 6 — P-values, Intervals & the Two Engines
**Cluster:** what a p-value is and the four things it is not; confidence intervals and reading interval *width* as information; statistical vs practical significance; frequentist vs Bayesian engines shipped side by side (PostHog's org-level default with per-experiment override, LaunchDarkly shipping both, GrowthBook's two-sample t-test on relative percent change); LaunchDarkly's January 2026 move to frequentist sequential testing for mean and percentile metrics in guarded rollouts, leaving older results displayed under the original Bayesian method.
**Handle:** A p-value answers a question about the data, not about your feature.

**Why here:** interpretation only becomes safe once you know the test was powered. And the two-engine reality has to land here, because "probability B is better" and "p-value" are different sentences that sit next to each other in the same tools.
[Lesson →](./lessons/L06-p-values-intervals-and-the-two-engines.md)

### Rung 7 — Sample Ratio Mismatch & Trust Checks
**Cluster:** SRM as the canary; chi-squared test of observed counts against the intended split; the common conservative p < 0.0005 flagging convention (an industry convention, not a paper citation); the Fabijan et al. KDD 2019 four-stage taxonomy — Assignment, Execution, Log Processing, Analysis; vendor SRM alerting and auto-rollback (LaunchDarkly's 99%-probability warning, placement above Exposures or on the flag Monitoring tab, and automatic guarded-rollout rollback on SRM or insufficient contexts); the three commonest documented causes — outdated JS SDKs, event dedup in older SDKs, and treatments that make users leave the page faster than control; A/A tests; Twyman's law.
**Handle:** If the split is wrong, the result is not "slightly off" — it is uninterpretable. Check it first, every time.

**Why here:** deliberately *after* interpretation, so the lesson lands with force: everything you just learned to read is void when this check fails. It is also the rung that converts a statistics reader into an experimentation engineer.
[Lesson →](./lessons/L07-sample-ratio-mismatch-and-trust-checks.md)

```mermaid
flowchart TD
  S["Result is in"] --> SRM{"SRM check<br/>(chi-squared vs intended split)"}
  SRM -->|"mismatch"| T["Do NOT read metrics"]
  T --> ST{"Which stage?<br/>Fabijan KDD 2019"}
  ST -->|"Assignment"| A1["hashing, targeting rules,<br/>overlapping experiments,<br/>sticky bucketing"]
  ST -->|"Execution"| A2["SDK version, caching,<br/>redirect, treatment makes<br/>users leave faster"]
  ST -->|"Log Processing"| A3["event dedup, dropped or<br/>delayed events, bot filtering"]
  ST -->|"Analysis"| A4["joins, filters,<br/>date windows, segment defs"]
  SRM -->|"split matches"| G{"Guardrails held?"}
  G -->|"no"| K["Stop or fix,<br/>even if the OEC won"]
  G -->|"yes"| P{"Read at a pre-committed<br/>stopping rule?"}
  P -->|"no, this is peeking"| W["Wait for the horizon, or<br/>use an always-valid method"]
  P -->|"yes"| D["Read the OEC and its interval,<br/>then decide on cost and risk"]
```

### Rung 8 — Peeking, Sequential Testing & Multiple Comparisons
**Cluster:** why repeated looks at a fixed-horizon test inflate false positives (Johari et al., "Peeking at A/B Tests," KDD 2017); the two legitimate fixes — fixed horizon, or always-valid inference; Optimizely Stats Engine's mSPRT-based sequential testing plus False Discovery Rate control giving always-valid p-values and CIs (Johari, Pekelis & Walsh, arXiv:1512.04922); multiple comparisons across metrics, variants and segments; family-wise error vs FDR; post-hoc segment slicing as the top source of fake wins.
**Handle:** Every extra look and every extra slice is another lottery ticket — and someone always wins a lottery.

**Why here:** peeking is only a concept once you understand what α means (rung 6) and that the pipeline is otherwise sound (rung 7). Together, 7 and 8 are the two ways a *correct* statistical readout is still wrong.
[Lesson →](./lessons/L08-peeking-sequential-and-multiple-comparisons.md)

### Rung 9 — Flags, Guarded Rollouts, Targeting & the Landscape
**Cluster:** flags as delivery vs experiments as measurement; guarded rollout / guarded release as the metric-monitored middle with auto-rollback; personalization and targeting as a different goal from population-effect estimation; holdouts for cumulative impact (Optimizely's 2026 local holdouts scoped to specific flag rules; Amplitude Experiment's holdouts and mutual-exclusion groups); mutual exclusion and interaction; the vendor landscape with current names — Google Optimize sunset 30 Sep 2023, Optimizely Feature Experimentation (legacy Full Stack sunset 29 Jul 2024) and Optimizely Web Experimentation, Harness FME (Split.io acquired Jun 2024), Eppo by Datadog (5 May 2025), OpenAI's Statsig acquisition (announced 2 Sep 2025) and Amplitude's May 2026 takeover of the Statsig brand, platform and customers while the engineering team stayed at OpenAI; OpenFeature as the CNCF vendor-neutral flag API (accepted 17 Jun 2022, Incubating since 21 Nov 2023).
**Handle:** Every experiment needs a flag; almost no flag needs to be an experiment.

**Why here:** you can only choose the right mechanism once you know what an experiment costs in traffic, time and rigour. Placed late so "just use a guarded rollout" is a considered answer rather than an escape hatch. The delivery half of this seam lives in [Feature Flags & Entitlements](../feature-flags-and-entitlements/_index.md) (its L08 is the mirror of this rung) — read them together rather than duplicating either.
[Lesson →](./lessons/L09-flags-guarded-rollouts-and-targeting.md)

### Rung 10 — Judgment: Deciding, and Being Wrong Well
**Cluster:** when not to experiment (thin traffic, one-way doors, ethics, decisions that won't change); novelty and primacy effects; seasonality and day-of-week; carryover effects between successive experiments; long-run holdouts; turning a result into a decision using cost, risk and reversibility rather than the delta alone; organisational failure modes — HARKing, rerunning until it wins, quietly shipping a loser, segment-as-result, p-value-as-probability-of-being-right, experiments as political cover; house standards (pre-registration, mandatory trust checks, a fixed stopping rule, an owner for metric definitions) and the cost of each; *Trustworthy Online Controlled Experiments* (Kohavi, Tang & Xu, Cambridge 2020) as the shared vocabulary; Twyman's law as a reflex.
**Handle:** The mature skill is not running more tests — it is knowing which questions deserve one, and throwing away results you wanted to believe.

**Why here:** judgment is the only rung that requires all the others. You cannot decide *not* to run an experiment on principled grounds until you know exactly what one would have bought you.
[Lesson →](./lessons/L10-judgment-and-organisational-reality.md)
