# Experimentation & A/B Testing — Rubric

Read from the top. Your real level is the **highest one where every descriptor is honestly true of you** without looking it up.

Two plateaus are normal and expected. Most engineers stall at **Level 5-6**, where they can run a test and read a dashboard but cannot say what the number actually licenses them to claim. Most teams stall at **Level 7**, where nobody owns trust checks and results are believed because they are green rather than because they are valid.

Nothing here is about a vendor UI. The skill is: *can you tell a real result from a plausible-looking artefact?*

---

## Level 1 — What an Experiment Claims
- You can state what an A/B test is trying to buy: a **causal** claim ("this change caused that difference"), not a correlational one.
- You can explain why comparing this week to last week, or users-who-clicked to users-who-didn't, is not an experiment.
- You can name the parts: control, treatment, unit of randomisation, a metric, a hypothesis stated *before* the data.
- **Stuck between 1 and 2:** you say "we A/B tested it" about a change that was rolled out to everyone and compared against history.

## Level 2 — Randomisation & Assignment
- You can explain why random assignment is the entire source of the causal claim, and what breaks when assignment is not random.
- You can name the **unit of randomisation** (user, session, account, device) and say why mixing units corrupts results.
- You can describe deterministic assignment: hash a stable unit ID with a seed, map into buckets, get the same variation every time with no server round-trip and no shared state.
- You know that the hash function is a correctness concern — GrowthBook documents its **v1 hashing as having a bias flaw** and recommends **v2** (`n = fnv32a(fnv32a(seed + value) + ""); (n % 10000) / 10000`, double-hash into 10,000 buckets).
- You can explain **sticky bucketing** and why a user who logs in mid-experiment must not silently change variation (GrowthBook: `hashAttribute` + `fallbackAttribute`, `bucketVersion` / `minBucketVersion`).
- **Stuck between 2 and 3:** you can bucket users correctly but assume that bucketing them means they *saw* the change.

## Level 3 — Exposure & Instrumentation
- You can distinguish **assignment** (the SDK decided a variation) from **exposure** (the user actually reached the code path), and say why analysing on assignment dilutes the effect.
- You can compare **client-side** and **server-side** assignment on the axes that matter: flicker, latency, ad-blockers, bot traffic, and what data the decision can see.
- You can describe the **flicker problem** — control renders, then the variant swaps in — and the mitigations (server-side rendering or decisioning, bootstrapped flag payloads, blocking the paint, avoiding CSS-hiding hacks).
- You can audit event quality: dedup, ordering, missing events, identity stitching, and clock skew — and say which of these can manufacture a fake win.
- You know the current client-side story for Adobe Target is the **Adobe Experience Platform Web SDK (`alloy.js`)**, not at.js, with a documented migration path.
- **Stuck between 3 and 4:** your instrumentation is clean but you still let whoever asks pick the metric after the fact.

## Level 4 — Metrics, OEC & Guardrails
- You can define the **OEC (Overall Evaluation Criterion)** — the single agreed measure the experiment is decided on — and explain why it must be chosen before launch.
- You can lay out the metric tiers: primary/OEC, secondary/supporting, and **guardrail** metrics that must not degrade (latency, error rate, crash rate, unsubscribes, revenue).
- You can explain why a proxy metric (clicks, page views) can rise while the thing you care about falls, and give a concrete example.
- You can reason about **ratio and per-user metrics**, and why the denominator choice changes the answer.
- You can say what makes a metric *sensitive enough to move* inside a realistic experiment duration.
- **Stuck between 4 and 5:** you have good metrics but launch tests that could never have detected the effect you were hoping for.

## Level 5 — Power, MDE & Sample Size
- You can explain **statistical power** as the probability of detecting a real effect of a given size, and why an underpowered test is worse than no test (it wastes traffic and produces confident noise).
- You can reason about the **minimum detectable effect** and the levers that move it: baseline rate, metric variance, sample size, duration, split ratio.
- You can compute or estimate a sample size before launch and turn it into a calendar duration given real traffic — and refuse tests that cannot finish.
- You can explain **variance reduction** as buying power without buying traffic, and name **CUPED** (Deng, Xu, Kohavi & Walker, WSDM 2013 — covariate adjustment using pre-experiment data, ~50% variance reduction reported on Bing metrics). You know it is now a shipped platform feature, e.g. GrowthBook runs CUPED as an org default on Pro/Enterprise and combines it with post-stratification on Enterprise, and Amplitude Experiment lists CUPED among built-ins.
- **Stuck between 5 and 6:** you size tests properly but describe the result with "95% confident the variant is better."

## Level 6 — P-values, Intervals & the Two Engines
- You can state precisely what a p-value is (probability of data this extreme *if the null were true*) and list what it is **not**: not the probability the null is true, not the probability the variant is better, not a measure of effect size, and not a business decision.
- You can read a **confidence interval** as the range of effects the data does not rule out, and use its *width* to distinguish "no effect" from "no information."
- You can explain the difference between statistical significance and practical significance, and why a significant +0.02% can be a no-ship.
- You know the major platforms ship **both frequentist and Bayesian engines** and let you choose: PostHog sets a default at Settings → Organization → General with per-experiment override (frequentist t-tests/CIs over funnel, mean and ratio metrics; Bayesian reports "probability variant B is better"); LaunchDarkly ships both; GrowthBook's frequentist engine runs two-sample t-tests on relative percent change.
- You know results can be of **mixed vintage**: LaunchDarkly moved to frequentist sequential testing for mean and percentile metrics in guarded rollouts in **January 2026**, while data collected before that change still displays under the original Bayesian method — so two cards in one account may not be comparable.
- **Stuck between 6 and 7:** you interpret a single result correctly but take the dashboard's numbers on faith.

## Level 7 — Sample Ratio Mismatch & Trust Checks
- You treat **SRM as the canary**: if the observed split does not match the intended split, you stop and do not read the result at all.
- You can describe the test — a **chi-squared** test of observed counts against the intended allocation — and the common conservative flagging convention of **p < 0.0005** (an industry convention, not a vendor rule).
- You can locate a root cause using the **Fabijan et al. KDD 2019** taxonomy's four stages — **Assignment, Execution, Log Processing, Analysis** — and work them in order rather than guessing.
- You know vendors treat SRM as a first-class alert wired to safety: LaunchDarkly warns at 99%-or-greater probability that units are not arriving at the expected rate, surfaces it above Exposures (experiments) or on the flag Monitoring tab (guarded rollouts), and **can auto-roll-back a guarded rollout** on SRM or on failing to reach a minimum context count.
- You can name causes that are *not* plumbing: LaunchDarkly's documented three commonest are outdated JavaScript SDKs, event deduplication in older SDKs, and **treatment variations that make users leave the page faster than control** (remediation: JS SDK ≥ v2.23.0, React Web SDK ≥ v2.28.0) — the last being an SRM caused by the change itself.
- You run **A/A tests** to validate the pipeline, and you apply **Twyman's law**: any figure that looks interesting or different is usually wrong.
- **Stuck between 7 and 8:** your pipeline is trustworthy but people read the dashboard daily and call it as soon as it goes green.

## Level 8 — Peeking, Sequential Testing & Multiple Comparisons
- You can explain **peeking**: repeatedly checking a fixed-horizon test inflates the false-positive rate far above the nominal α, because you stop the moment noise crosses the line (Johari et al., "Peeking at A/B Tests," KDD 2017).
- You can state the two legitimate fixes — commit to a fixed horizon and don't look, or use a method whose validity holds under continuous monitoring.
- You know **Optimizely Stats Engine** uses sequential testing based on **mSPRT** plus **False Discovery Rate control**, giving always-valid p-values and confidence intervals readable at any time (Johari, Pekelis & Walsh, *Always Valid Inference*, arXiv:1512.04922) — and you do not assume any other vendor's sequential method is "the same as mSPRT" unless they document it.
- You can explain the **multiple comparisons** problem across metrics, variants and segments, and why post-hoc segment slicing is the most common source of fake wins in practice.
- You can distinguish family-wise error control from FDR control and say which fits a metrics dashboard.
- **Stuck between 8 and 9:** your statistics are sound but you cannot say whether a given change should have been an experiment at all.

## Level 9 — Flags, Guarded Rollouts, Targeting & the Platform Landscape
- You can draw the line between a **feature flag** (delivery: who gets the code) and an **experiment** (measurement: what the change caused), and say why every experiment needs a flag but most flags are not experiments.
- You can place **guarded rollout / guarded release** in the middle — a flag rollout monitored against metrics with automatic rollback on regression or SRM (LaunchDarkly's term) — and choose it when you need safety, not a causal estimate. See [Feature Flags & Entitlements](../feature-flags-and-entitlements/_index.md), whose L08 covers the flag side of this seam.
- You can distinguish an **experiment** from **personalization/targeting**: targeting optimises per-segment delivery, and once you target you have stopped estimating a single population effect.
- You can explain **holdouts** as the way to measure cumulative impact of many shipped changes, and know they are a shipped primitive — Optimizely shipped **local holdouts** in 2026 (holding traffic back from specific flag rules rather than the whole project), and Amplitude Experiment lists holdouts and mutual-exclusion groups among its built-ins.
- You use **current** vendor names and know the landscape churned hard: **Google Optimize and Optimize 360 were sunset 30 September 2023**; **Optimizely Full Stack → Optimizely Feature Experimentation** (legacy Full Stack sunset 29 July 2024; browser-side product is **Optimizely Web Experimentation**); **Split.io was acquired by Harness in June 2024** and sold as **Harness Feature Management & Experimentation (FME)**; **Datadog acquired Eppo on 5 May 2025** ("Eppo by Datadog"); **OpenAI acquired Statsig (~$1.1B, announced 2 September 2025)**; and in **May 2026 Amplitude took over the Statsig brand, platform and customer base while the Statsig engineering team remained at OpenAI**. You also know **OpenFeature** is a CNCF project (accepted 17 June 2022, Incubating since 21 November 2023, Apache-2.0) giving a vendor-neutral flag API.
- You are careful about what is *not* settled: no claims about Statsig's long-term fate under Amplitude, no version numbers you haven't verified, no assertions about GA4's native experimentation.
- **Stuck between 9 and 10:** you can pick the right mechanism but the organisation still ships losers and celebrates noise.

## Level 10 — Judgment: Deciding, and Being Wrong Well
- You can decide **when not to run an experiment**: too little traffic, an effect too small to matter, a one-way door, a legal/ethical constraint, a change that is obviously right, or a decision that won't change either way.
- You can reason about time-based threats to validity — **novelty and primacy effects**, seasonality and day-of-week, and **carryover effects** where a previous experiment contaminates the next — and design around them (burn-in, re-randomisation, long-run holdouts).
- You can turn a result into a decision that accounts for cost, risk and reversibility, not just the OEC delta — including shipping a flat result because it is cheaper to maintain, or killing a significant win because a guardrail moved.
- You can name and counter the organisational failure modes: HARKing (hypothesising after results are known), rerunning until it wins, quietly shipping a loser, reading a segment as if it were the test, treating a p-value as a probability of being right, and using experiments as political cover.
- You can defend a house standard — pre-registration of hypothesis and OEC, mandatory trust checks, a fixed rule for early stopping, an owner for the metric definitions — and explain the cost of each rule you impose.
- You hold the professional baseline: **Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments*** (Cambridge, 2020) as common vocabulary, and Twyman's law as a working reflex rather than a quote.
- **The honest test of Level 10:** you have talked your own team out of an experiment you wanted to run, and you have thrown away a result you liked because the trust checks failed.
