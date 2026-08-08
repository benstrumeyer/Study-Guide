Experimentation And Ab Testing. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/high-level-lesson.md)
5. [What An Experiment Claims](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/lessons/L01-what-an-experiment-claims.md)
6. [Randomisation And Assignment](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/lessons/L02-randomisation-and-assignment.md)
7. [Exposure And Instrumentation](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/lessons/L03-exposure-and-instrumentation.md)
8. [Metrics Oec And Guardrails](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/lessons/L04-metrics-oec-and-guardrails.md)
9. [Power Mde And Sample Size](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/lessons/L05-power-mde-and-sample-size.md)
10. [P Values Intervals And The Two Engines](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/lessons/L06-p-values-intervals-and-the-two-engines.md)
11. [Sample Ratio Mismatch And Trust Checks](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/lessons/L07-sample-ratio-mismatch-and-trust-checks.md)
12. [Peeking Sequential And Multiple Comparisons](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/lessons/L08-peeking-sequential-and-multiple-comparisons.md)
13. [Flags Guarded Rollouts And Targeting](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/lessons/L09-flags-guarded-rollouts-and-targeting.md)
14. [Judgment And Organisational Reality](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/lessons/L10-judgment-and-organisational-reality.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/experimentation-and-ab-testing/dictionary.md)


Part 1. Index.

Experimentation & A/B Testing.
Running trustworthy experiments on a product.

The ladder.
What an Experiment Claims, An A/B test buys a causal claim about a change; control vs treatment, the counterfactual, and why before/after or cohort comparisons are not experiments.
Randomisation & Assignment, Random assignment is the entire source of the causal claim; deterministic hashing, unit of randomisation, hash quality, and sticky bucketing.
Exposure & Instrumentation, Assignment is not exposure; client vs server side decisioning, the flicker problem, and the event quality defects that manufacture fake results.
Metrics, OEC & Guardrails, Choosing what better means before launch: the OEC, primary/secondary/guardrail tiers, ratio metrics, and proxy metric traps.
Power, MDE & Sample Size, Sizing a test before launch: variance, power, minimum detectable effect, duration, and CUPED as a way to buy power without buying traffic.
P values, Intervals & the Two Engines, What the readout actually licenses: p values and the four things they are not, confidence intervals, practical significance, and frequentist vs Bayesian engines side by side.
Sample Ratio Mismatch & Trust Checks, SRM is the canary: a chi squared test against the intended split, the four stage root cause taxonomy, vendor alerting with auto rollback, and A/A tests.
Peeking, Sequential Testing & Multiple Comparisons, How looking too often and slicing too finely turn a valid method into a fake win generator, and the two legitimate fixes.
Flags, Guarded Rollouts, Targeting & the Landscape, Picking the right mechanism: flags deliver, experiments measure, guarded rollouts sit between; plus targeting, holdouts and the current vendor landscape.
Judgment: Deciding, and Being Wrong Well, When not to experiment, the time based threats to validity, turning results into decisions, and the organisational failure modes that misread good data.

Reference.
Rubric, rate yourself 1 10
Concepts, the route up
Dictionary, every term
Tools, the instrument panel
Debug, the debugging playbook
High level lesson, the whole guide as one standalone file


Part 2. Rubric.

Experimentation & A/B Testing, Rubric.

Read from the top. Your real level is the highest one where every descriptor is honestly true of you without looking it up.

Two plateaus are normal and expected. Most engineers stall at Level 5 6, where they can run a test and read a dashboard but cannot say what the number actually licenses them to claim. Most teams stall at Level 7, where nobody owns trust checks and results are believed because they are green rather than because they are valid.

Nothing here is about a vendor UI. The skill is: can you tell a real result from a plausible looking artefact?

Level 1, What an Experiment Claims.
You can state what an A/B test is trying to buy: a causal claim ("this change caused that difference"), not a correlational one.
You can explain why comparing this week to last week, or users who clicked to users who didn't, is not an experiment.
You can name the parts: control, treatment, unit of randomisation, a metric, a hypothesis stated before the data.
Stuck between 1 and 2: you say "we A/B tested it" about a change that was rolled out to everyone and compared against history.

Level 2, Randomisation & Assignment.
You can explain why random assignment is the entire source of the causal claim, and what breaks when assignment is not random.
You can name the unit of randomisation (user, session, account, device) and say why mixing units corrupts results.
You can describe deterministic assignment: hash a stable unit ID with a seed, map into buckets, get the same variation every time with no server round trip and no shared state.
You know that the hash function is a correctness concern, GrowthBook documents its v1 hashing as having a bias flaw and recommends v2 (, double hash into 10,000 buckets).
You can explain sticky bucketing and why a user who logs in mid experiment must not silently change variation (GrowthBook: hashAttribute + fallbackAttribute, bucketVersion / minBucketVersion).
Stuck between 2 and 3: you can bucket users correctly but assume that bucketing them means they saw the change.

Level 3, Exposure & Instrumentation.
You can distinguish assignment (the SDK decided a variation) from exposure (the user actually reached the code path), and say why analysing on assignment dilutes the effect.
You can compare client side and server side assignment on the axes that matter: flicker, latency, ad blockers, bot traffic, and what data the decision can see.
You can describe the flicker problem, control renders, then the variant swaps in, and the mitigations (server side rendering or decisioning, bootstrapped flag payloads, blocking the paint, avoiding CSS hiding hacks).
You can audit event quality: dedup, ordering, missing events, identity stitching, and clock skew, and say which of these can manufacture a fake win.
You know the current client side story for Adobe Target is the Adobe Experience Platform Web SDK (alloy.js), not at.js, with a documented migration path.
Stuck between 3 and 4: your instrumentation is clean but you still let whoever asks pick the metric after the fact.

Level 4, Metrics, OEC & Guardrails.
You can define the OEC (Overall Evaluation Criterion), the single agreed measure the experiment is decided on, and explain why it must be chosen before launch.
You can lay out the metric tiers: primary/OEC, secondary/supporting, and guardrail metrics that must not degrade (latency, error rate, crash rate, unsubscribes, revenue).
You can explain why a proxy metric (clicks, page views) can rise while the thing you care about falls, and give a concrete example.
You can reason about ratio and per user metrics, and why the denominator choice changes the answer.
You can say what makes a metric sensitive enough to move inside a realistic experiment duration.
Stuck between 4 and 5: you have good metrics but launch tests that could never have detected the effect you were hoping for.

Level 5, Power, MDE & Sample Size.
You can explain statistical power as the probability of detecting a real effect of a given size, and why an underpowered test is worse than no test (it wastes traffic and produces confident noise).
You can reason about the minimum detectable effect and the levers that move it: baseline rate, metric variance, sample size, duration, split ratio.
You can compute or estimate a sample size before launch and turn it into a calendar duration given real traffic, and refuse tests that cannot finish.
You can explain variance reduction as buying power without buying traffic, and name CUPED (Deng, Xu, Kohavi & Walker, WSDM 2013, covariate adjustment using pre experiment data, 50% variance reduction reported on Bing metrics). You know it is now a shipped platform feature, e.g. GrowthBook runs CUPED as an org default on Pro/Enterprise and combines it with post stratification on Enterprise, and Amplitude Experiment lists CUPED among built ins.
Stuck between 5 and 6: you size tests properly but describe the result with "95% confident the variant is better."

Level 6, P values, Intervals & the Two Engines.
You can state precisely what a p value is (probability of data this extreme if the null were true) and list what it is not: not the probability the null is true, not the probability the variant is better, not a measure of effect size, and not a business decision.
You can read a confidence interval as the range of effects the data does not rule out, and use its width to distinguish "no effect" from "no information."
You can explain the difference between statistical significance and practical significance, and why a significant +0.02% can be a no ship.
You know the major platforms ship both frequentist and Bayesian engines and let you choose: PostHog sets a default at Settings becomes Organization becomes General with per experiment override (frequentist t tests/CIs over funnel, mean and ratio metrics; Bayesian reports "probability variant B is better"); LaunchDarkly ships both; GrowthBook's frequentist engine runs two sample t tests on relative percent change.
You know results can be of mixed vintage: LaunchDarkly moved to frequentist sequential testing for mean and percentile metrics in guarded rollouts in January 2026, while data collected before that change still displays under the original Bayesian method, so two cards in one account may not be comparable.
Stuck between 6 and 7: you interpret a single result correctly but take the dashboard's numbers on faith.

Level 7, Sample Ratio Mismatch & Trust Checks.
You treat SRM as the canary: if the observed split does not match the intended split, you stop and do not read the result at all.
You can describe the test, a chi squared test of observed counts against the intended allocation, and the common conservative flagging convention of p 0.0005 (an industry convention, not a vendor rule).
You can locate a root cause using the Fabijan et al. KDD 2019 taxonomy's four stages, Assignment, Execution, Log Processing, Analysis, and work them in order rather than guessing.
You know vendors treat SRM as a first class alert wired to safety: LaunchDarkly warns at 99% or greater probability that units are not arriving at the expected rate, surfaces it above Exposures (experiments) or on the flag Monitoring tab (guarded rollouts), and can auto roll back a guarded rollout on SRM or on failing to reach a minimum context count.
You can name causes that are not plumbing: LaunchDarkly's documented three commonest are outdated JavaScript SDKs, event deduplication in older SDKs, and treatment variations that make users leave the page faster than control (remediation: JS SDK ≥ v2.23.0, React Web SDK ≥ v2.28.0), the last being an SRM caused by the change itself.
You run A/A tests to validate the pipeline, and you apply Twyman's law: any figure that looks interesting or different is usually wrong.
Stuck between 7 and 8: your pipeline is trustworthy but people read the dashboard daily and call it as soon as it goes green.

Level 8, Peeking, Sequential Testing & Multiple Comparisons.
You can explain peeking: repeatedly checking a fixed horizon test inflates the false positive rate far above the nominal α, because you stop the moment noise crosses the line (Johari et al., "Peeking at A/B Tests," KDD 2017).
You can state the two legitimate fixes, commit to a fixed horizon and don't look, or use a method whose validity holds under continuous monitoring.
You know Optimizely Stats Engine uses sequential testing based on mSPRT plus False Discovery Rate control, giving always valid p values and confidence intervals readable at any time (Johari, Pekelis & Walsh, Always Valid Inference, arXiv:1512.04922), and you do not assume any other vendor's sequential method is "the same as mSPRT" unless they document it.
You can explain the multiple comparisons problem across metrics, variants and segments, and why post hoc segment slicing is the most common source of fake wins in practice.
You can distinguish family wise error control from FDR control and say which fits a metrics dashboard.
Stuck between 8 and 9: your statistics are sound but you cannot say whether a given change should have been an experiment at all.

Level 9, Flags, Guarded Rollouts, Targeting & the Platform Landscape.
You can draw the line between a feature flag (delivery: who gets the code) and an experiment (measurement: what the change caused), and say why every experiment needs a flag but most flags are not experiments.
You can place guarded rollout / guarded release in the middle, a flag rollout monitored against metrics with automatic rollback on regression or SRM (LaunchDarkly's term), and choose it when you need safety, not a causal estimate. See Feature Flags & Entitlements, whose L08 covers the flag side of this seam.
You can distinguish an experiment from personalization/targeting: targeting optimises per segment delivery, and once you target you have stopped estimating a single population effect.
You can explain holdouts as the way to measure cumulative impact of many shipped changes, and know they are a shipped primitive, Optimizely shipped local holdouts in 2026 (holding traffic back from specific flag rules rather than the whole project), and Amplitude Experiment lists holdouts and mutual exclusion groups among its built ins.
You use current vendor names and know the landscape churned hard: Google Optimize and Optimize 360 were sunset 30 September 2023; Optimizely Full Stack becomes Optimizely Feature Experimentation (legacy Full Stack sunset 29 July 2024; browser side product is Optimizely Web Experimentation); Split.io was acquired by Harness in June 2024 and sold as Harness Feature Management & Experimentation (FME); Datadog acquired Eppo on 5 May 2025 ("Eppo by Datadog"); OpenAI acquired Statsig ( $1.1B, announced 2 September 2025); and in May 2026 Amplitude took over the Statsig brand, platform and customer base while the Statsig engineering team remained at OpenAI. You also know OpenFeature is a CNCF project (accepted 17 June 2022, Incubating since 21 November 2023, Apache 2.0) giving a vendor neutral flag API.
You are careful about what is not settled: no claims about Statsig's long term fate under Amplitude, no version numbers you haven't verified, no assertions about GA4's native experimentation.
Stuck between 9 and 10: you can pick the right mechanism but the organisation still ships losers and celebrates noise.

Level 10, Judgment: Deciding, and Being Wrong Well.
You can decide when not to run an experiment: too little traffic, an effect too small to matter, a one way door, a legal/ethical constraint, a change that is obviously right, or a decision that won't change either way.
You can reason about time based threats to validity, novelty and primacy effects, seasonality and day of week, and carryover effects where a previous experiment contaminates the next, and design around them (burn in, re randomisation, long run holdouts).
You can turn a result into a decision that accounts for cost, risk and reversibility, not just the OEC delta, including shipping a flat result because it is cheaper to maintain, or killing a significant win because a guardrail moved.
You can name and counter the organisational failure modes: HARKing (hypothesising after results are known), rerunning until it wins, quietly shipping a loser, reading a segment as if it were the test, treating a p value as a probability of being right, and using experiments as political cover.
You can defend a house standard, pre registration of hypothesis and OEC, mandatory trust checks, a fixed rule for early stopping, an owner for the metric definitions, and explain the cost of each rule you impose.
You hold the professional baseline: Kohavi, Tang & Xu, Trustworthy Online Controlled Experiments (Cambridge, 2020) as common vocabulary, and Twyman's law as a working reflex rather than a quote.
The honest test of Level 10: you have talked your own team out of an experiment you wanted to run, and you have thrown away a result you liked because the trust checks failed.


Part 3. Concepts.

Experimentation & A/B Testing, Concepts.

The spine of this guide is one sentence: an A/B test buys a causal claim, and everything you build is either the machinery that makes that claim valid or a check that it hasn't quietly become invalid.

That dictates the order. You cannot judge a p value before you know what claim it is attached to (rung 1). You cannot make a causal claim without random assignment (rung 2), and assignment is worthless if the users you counted never actually saw the change (rung 3). Only then does it make sense to ask what are we measuring (rung 4), could we even have detected it (rung 5), and what does the number license us to say (rung 6). Rungs 7 8 are the two failure classes that quietly break everything above them, a broken split, and looking too often. Rung 9 separates the delivery mechanism from the measurement so you stop calling every rollout an experiment. Rung 10 is judgment: when not to run one at all, and how organisations misread the ones they do run.

The single most common path into trouble is skipping 2 3 and 7, teams learn the statistics and never learn that most bad results are plumbing, not maths.

Each rung assumes only the ones below it.

Rung 1, What an Experiment Claims.

Cluster: control vs treatment; the counterfactual; causal vs correlational evidence; hypothesis stated before data; unit of randomisation; why before/after and cohort comparisons are not experiments; the OEC as the thing you decided on.
Handle: An experiment is a machine for building a parallel universe you can subtract.

Why here: every later rung is a defence of this claim. If you don't know what is being claimed, you cannot tell which defect matters.
Lesson becomes

Rung 2, Randomisation & Assignment.

Cluster: random assignment as the source of causality; unit of randomisation (user / session / account / device) and the cost of mixing them; deterministic hashing of a stable ID with a seed; bucket space; hash quality as correctness (GrowthBook's documented v1 bias flaw vs the recommended v2 double hash into 10,000 buckets); hashAttribute; sticky bucketing via fallbackAttribute, bucketVersion / minBucketVersion; the anonymous to logged in identity seam.
Handle: The causal claim lives entirely in the coin flip, so the coin flip is code you must audit.

Why here: immediately after the claim, because it is the claim. Deterministic hashing also explains why assignment needs no network call, which sets up the client/server discussion next.
Lesson becomes

Rung 3, Exposure & Instrumentation.

Cluster: assignment vs exposure and the dilution from analysing the wrong one; client side vs server side decisioning; the flicker problem and its mitigations; bootstrapped flag payloads; ad blockers, bots and lost events; deduplication, ordering, identity stitching, clock skew; Adobe's current client path being the Adobe Experience Platform Web SDK (alloy.js) rather than at.js.
Handle: You can only measure what you logged, and you can only claim about users who were actually exposed.

Why here: the bridge between "who got which variation" and "what data reaches analysis." Skip it and every downstream number is measuring a population you never defined.
Lesson becomes

Rung 4, Metrics, OEC & Guardrails.

Cluster: the Overall Evaluation Criterion; primary vs secondary vs guardrail metrics; per user and ratio metrics and how the denominator changes the answer; proxy metric traps; metric sensitivity; pre registering the decision rule.
Handle: Decide what "better" means before you can see which answer you'd prefer.

Why here: once the pipeline can be trusted to describe a population, you must fix what you are comparing, before power, because you cannot size a test for an undefined metric.
Lesson becomes

Rung 5, Power, MDE & Sample Size.

Cluster: variance; statistical power; minimum detectable effect; sample size and its conversion into calendar duration; the split ratio lever; why an underpowered test is worse than none; variance reduction as buying power without buying traffic; CUPED (Deng, Xu, Kohavi & Walker, WSDM 2013, pre experiment covariate adjustment, 50% variance reduction reported on Bing metrics) now shipped as a platform default in GrowthBook (with post stratification on Enterprise) and listed among Amplitude Experiment's built ins.
Handle: Ask "what is the smallest effect this test could possibly see?" before you launch, not after it comes back flat.

Why here: power is a property of metric + traffic + duration, so it must follow the metric. It also pre empts the most common misread, treating "not significant" as "no effect."
Lesson becomes

Rung 6, P values, Intervals & the Two Engines.

Cluster: what a p value is and the four things it is not; confidence intervals and reading interval width as information; statistical vs practical significance; frequentist vs Bayesian engines shipped side by side (PostHog's org level default with per experiment override, LaunchDarkly shipping both, GrowthBook's two sample t test on relative percent change); LaunchDarkly's January 2026 move to frequentist sequential testing for mean and percentile metrics in guarded rollouts, leaving older results displayed under the original Bayesian method.
Handle: A p value answers a question about the data, not about your feature.

Why here: interpretation only becomes safe once you know the test was powered. And the two engine reality has to land here, because "probability B is better" and "p value" are different sentences that sit next to each other in the same tools.
Lesson becomes

Rung 7, Sample Ratio Mismatch & Trust Checks.

Cluster: SRM as the canary; chi squared test of observed counts against the intended split; the common conservative p 0.0005 flagging convention (an industry convention, not a paper citation); the Fabijan et al. KDD 2019 four stage taxonomy, Assignment, Execution, Log Processing, Analysis; vendor SRM alerting and auto rollback (LaunchDarkly's 99% probability warning, placement above Exposures or on the flag Monitoring tab, and automatic guarded rollout rollback on SRM or insufficient contexts); the three commonest documented causes, outdated JS SDKs, event dedup in older SDKs, and treatments that make users leave the page faster than control; A/A tests; Twyman's law.
Handle: If the split is wrong, the result is not "slightly off", it is uninterpretable. Check it first, every time.

Why here: deliberately after interpretation, so the lesson lands with force: everything you just learned to read is void when this check fails. It is also the rung that converts a statistics reader into an experimentation engineer.
Lesson becomes

Rung 8, Peeking, Sequential Testing & Multiple Comparisons.

Cluster: why repeated looks at a fixed horizon test inflate false positives (Johari et al., "Peeking at A/B Tests," KDD 2017); the two legitimate fixes, fixed horizon, or always valid inference; Optimizely Stats Engine's mSPRT based sequential testing plus False Discovery Rate control giving always valid p values and CIs (Johari, Pekelis & Walsh, arXiv:1512.04922); multiple comparisons across metrics, variants and segments; family wise error vs FDR; post hoc segment slicing as the top source of fake wins.
Handle: Every extra look and every extra slice is another lottery ticket, and someone always wins a lottery.

Why here: peeking is only a concept once you understand what α means (rung 6) and that the pipeline is otherwise sound (rung 7). Together, 7 and 8 are the two ways a correct statistical readout is still wrong.
Lesson becomes

Rung 9, Flags, Guarded Rollouts, Targeting & the Landscape.

Cluster: flags as delivery vs experiments as measurement; guarded rollout / guarded release as the metric monitored middle with auto rollback; personalization and targeting as a different goal from population effect estimation; holdouts for cumulative impact (Optimizely's 2026 local holdouts scoped to specific flag rules; Amplitude Experiment's holdouts and mutual exclusion groups); mutual exclusion and interaction; the vendor landscape with current names, Google Optimize sunset 30 Sep 2023, Optimizely Feature Experimentation (legacy Full Stack sunset 29 Jul 2024) and Optimizely Web Experimentation, Harness FME (Split.io acquired Jun 2024), Eppo by Datadog (5 May 2025), OpenAI's Statsig acquisition (announced 2 Sep 2025) and Amplitude's May 2026 takeover of the Statsig brand, platform and customers while the engineering team stayed at OpenAI; OpenFeature as the CNCF vendor neutral flag API (accepted 17 Jun 2022, Incubating since 21 Nov 2023).
Handle: Every experiment needs a flag; almost no flag needs to be an experiment.

Why here: you can only choose the right mechanism once you know what an experiment costs in traffic, time and rigour. Placed late so "just use a guarded rollout" is a considered answer rather than an escape hatch. The delivery half of this seam lives in Feature Flags & Entitlements (its L08 is the mirror of this rung), read them together rather than duplicating either.
Lesson becomes

Rung 10, Judgment: Deciding, and Being Wrong Well.

Cluster: when not to experiment (thin traffic, one way doors, ethics, decisions that won't change); novelty and primacy effects; seasonality and day of week; carryover effects between successive experiments; long run holdouts; turning a result into a decision using cost, risk and reversibility rather than the delta alone; organisational failure modes, HARKing, rerunning until it wins, quietly shipping a loser, segment as result, p value as probability of being right, experiments as political cover; house standards (pre registration, mandatory trust checks, a fixed stopping rule, an owner for metric definitions) and the cost of each; Trustworthy Online Controlled Experiments (Kohavi, Tang & Xu, Cambridge 2020) as the shared vocabulary; Twyman's law as a reflex.
Handle: The mature skill is not running more tests, it is knowing which questions deserve one, and throwing away results you wanted to believe.

Why here: judgment is the only rung that requires all the others. You cannot decide not to run an experiment on principled grounds until you know exactly what one would have bought you.
Lesson becomes


Part 4. High Level Lesson.

Experimentation & A/B Testing, The High Level Lesson.

This is a standalone mini course. You don't need the rest of the study guide open to use it, everything you need to reason out loud about A/B testing, from "what is this test even claiming" up through "when should we refuse to run one," is in this one file. It walks the same ten rung ladder as the full guide, compressed into one continuous conversation: read a part, then use the self quiz to test yourself out loud before moving on. If you're doing this as spoken Q&A, treat each part's quiz as a checkpoint, don't skate past a question you can't actually answer in your own words.

The one sentence that holds the whole guide together: an A/B test buys a causal claim, and everything you build around it is either machinery that makes that claim valid, or a check that it hasn't quietly become invalid. Every rung below is one piece of that machinery, or one check.

Part 1, What an Experiment Claims.

Handle: An experiment is a machine for building a parallel universe you can subtract.

The mechanism.

Suppose customers who click "Learn More" on your pricing page convert at three times the rate of customers who don't. It's tempting to say the button causes conversions. But nobody handed those customers a coin flip, they chose to click, and whatever made them more likely to click (more interest, more budget, more urgency) is probably also what made them more likely to convert. This is a confounder: a variable that influences both which group someone ends up in and the outcome, without you having assigned it. It shows up in three familiar shapes: a before/after comparison (the metric moved, but so did the season and a marketing push), clickers vs. non clickers (the click is evidence of prior interest, not proof it caused anything), and a self selected cohort (beta opt ins retain better because curious people opt in, not because the beta works). In every case, the group someone ends up in is not independent of who they already were.

An experiment fixes this with one deliberate device: randomisation. You flip a coin, independent of every trait the unit has, to decide which arm it lands in. Because the coin doesn't care how motivated or technical anyone is, the two arms end up statistically identical on every dimension except the one you changed. When the outcome then differs, the treatment is the only explanation left standing, a causal claim, which licenses action in a way a correlational one never can.

Every experiment is built from five load bearing parts: control (existing experience), treatment (the change), a unit of randomisation (user, session, account, device, named explicitly), a metric precise enough that two analysts get the same number from the same raw data, and a hypothesis with a stated mechanism ("changing X will move Y, because Z"), written down before any data exists. Alongside all five sits the Overall Evaluation Criterion (OEC), the single metric, named in the same breath as the hypothesis, that the ship/kill decision is bound to.

A hypothesis without a "why" is a guess wearing a lab coat, and an experiment without a written down losing condition isn't a test, it's a search for permission. "Designed" (all five parts plus the OEC) must be complete before "Running" starts, and "inconclusive" is a legitimate outcome, not a failed test, it means the traffic and time given couldn't distinguish treatment from control, a different claim from "the treatment does nothing" (Part 5's subject). Carry one piece of folklore from here on: Twyman's law, any figure that looks interesting or different is usually wrong. A 40% lift is more often a tracking bug than a genuinely enormous effect.

Worked example.

A team notices support tickets about plan tier confusion. Claim card: hypothesis, "adding a comparison table will increase checkout starts, because users can't see plan differences without scrolling three sections." Unit, user. Control, current pricing page. Treatment, same page, comparison table inserted above the fold, nothing else changed. OEC, checkout start rate among pricing page viewers. Kill condition, stated in advance, if checkout start rate doesn't improve, or bounce rate rises, revert, don't iterate indefinitely.

Self quiz.
A dashboard shows "users who used feature X retained 20% better." Why isn't this evidence X caused better retention?
Name the five load bearing parts of an experiment, and why "users" as a unit needs to be said out loud rather than assumed.
Why must the OEC be named before launch rather than chosen from whichever metric looks best afterward?

Answers
"Used feature X" was a self selected choice, not a coin flip. The kind of user who tries a new feature was plausibly always going to retain better, feature or no feature, you can't separate the feature's effect from the self selection without random assignment.
Control, treatment, unit of randomisation, a precisely defined metric, and a hypothesis with a stated mechanism. The unit needs saying aloud because real products often have an ambiguous natural unit (logged out vs. logged in, one account with several devices), leaving it implicit turns the ambiguity into a much harder bug later.
Choosing a metric after seeing results turns the exercise into a multiple comparisons lottery where only the winning ticket gets reported, the statistical guarantees behind a p value assume the metric was fixed before you looked.

Part 2, Randomisation & Assignment.

Handle: The causal claim lives entirely in the coin flip, so the coin flip is code you must audit.

The mechanism.

Randomisation is the machine part of Part 1's parallel universe. Break it, and no downstream statistical sophistication rescues the claim. In software the coin flip is deterministic hashing: take a stable unit ID, combine it with a seed unique to this experiment, hash it, and map the output into a fixed bucket space (say, 0, 9,999). Carve that space into ranges, and each range is a variation. This runs anywhere, client, edge, mobile, with zero network round trip, because the assignment isn't stored, it's derived, identically, every time.

The seed keeps unrelated experiments independent, without it, a user's bucket in experiment A would leak into experiment B. Hash quality is a correctness concern, not a footnote: GrowthBook documents its own v1 hashing scheme as having a bias flaw in bucket distribution, later replaced by a double hash v2 scheme with a finer 10,000 bucket space. A biased hash is a biased coin, it throws no error, and surfaces only as a sample ratio mismatch (Part 7). Whatever the unit is, mixing units inside one experiment corrupts the result even when every individual flip was fair, if web hashes on a session cookie and mobile hashes on a device ID, a user moving between them gets two unrelated coin flips glued together and reported as one number.

The hardest wrinkle is the anonymous to logged in seam. A visitor hashed on an anonymous device ID gets treatment; they sign up and get a new user ID; naively re hashing on the new ID very likely lands a different bucket, because to the hash function the two IDs are unrelated strings. Sticky bucketing fixes this: once assigned, a unit's variation is preserved across an identity change rather than recomputed. A fallbackAttribute (the old anonymous ID) is checked against prior assignments before a fresh hash is derived, the very first assignment sticks. A bucketVersion lets you deliberately invalidate all sticky assignments (say, after fixing a targeting bug), and a minBucketVersion invalidates selectively.

Worked example.

An anonymous visitor hashes into treatment; the client records that against the anonymous ID. Days later they sign up as user 4471, instead of re hashing, the system checks the fallback attribute, finds the prior assignment, and honors it: still treatment. A week later, on a new device, logged in, it looks up user 4471 directly and finds the same recorded assignment. Three identity contexts, one continuous experience.

Self quiz.
Why can a hash function be biased without ever throwing an error, and where does that bias first surface?
What goes wrong if half your traffic is randomised by session and the other half by user, even with a fair coin flip on each?
Why can't you just re hash on whatever ID is available at the moment, instead of sticky bucketing?

Answers
A hash function always returns an output, nothing crashes even if it isn't uniformly distributed. The bias only becomes visible as an observed split that doesn't match the intended ratio, which is exactly what a sample ratio mismatch check (Part 7) catches.
You no longer have one clean split, two experiments are glued together under one name. A user moving between the two paths gets two independent coin flips instead of one continuous assignment, invisible in the topline number.
The hash function has no idea two different ID strings belong to the same person, re hashing on a new ID very likely produces a different bucket, silently flipping the user's experience mid experiment.

Part 3, Exposure & Instrumentation.

Handle: You can only measure what you logged, and you can only claim about users who were actually exposed.

The mechanism.

Randomisation answers "who got which variation." It says nothing about whether that assignment ever actually reached the user, a page failed to render the new component, a cache served a stale version, a client side flag check raced against the page render and lost. Assignment is the bucket a hash produced. Exposure is the confirmed fact that a user's code path actually executed the variation. Analysing the assignment population instead of the exposure population dilutes a real effect: every assigned but never exposed user contributes noise to both arms, shrinking a true difference toward zero.

Server side decisioning evaluates the flag before the page is sent, so nothing flashes, but costs a round trip. Client side decisioning is fast and simple, but introduces the flicker problem: the page renders the default first, then swaps to the assigned variation once the check resolves, and a user who acts during that window acted on the wrong version. A common mitigation is bootstrapping the flag payload, embedding the assignment in the initial server response so the client never needs a separate round trip to render correctly the first time.

Exposure logging has its own failure modes independent of assignment: ad blockers and bots can silently drop the event that would have recorded exposure; deduplication logic can double count a retried event or wrongly collapse two genuinely separate ones; ordering and clock skew can make an exposure event appear to arrive before the assignment event it logically followed; and identity stitching, merging pre login and post login events, can attach exposure records to the wrong bucket if it doesn't match the sticky bucketing logic exactly.

One dated, concrete fact worth knowing rather than guessing: Adobe's current client side path is the Adobe Experience Platform Web SDK (alloy.js), not the older at.js, a reminder to confirm which client library is actually in use rather than assuming from an old integration guide.

Worked example.

A team ships a redesigned onboarding checklist behind a client side flag that resolves 200ms after initial paint. A meaningful fraction of users interact with the old checklist during that window before the swap completes. Analysing "everyone assigned to treatment" shows a nearly flat result. Only after checking exposure logs separately do they discover some "treatment" users were never actually exposed before bouncing. Re running on the exposure population reveals a real, previously hidden lift. Fix: bootstrap the assignment into the initial server response so there's no flicker window to lose users in.

Self quiz.
Why does analysing "assigned" instead of "exposed" users shrink a real effect rather than just adding random noise?
What is the flicker problem, and what's the standard mitigation?
Give one reason an exposure event might never reach analysis even though the user was correctly bucketed and correctly rendered the treatment.

Answers
Every assigned but never exposed user still counts toward that arm's denominator but never had a chance to be affected by the treatment. Mixing exposed and unexposed users dilutes the true difference, biasing the measured effect toward zero.
A visible flash from client side decisioning rendering the default first, before swapping to the assigned variation once the flag check resolves. Standard mitigation: bootstrap the flag payload into the initial server response so the client already knows the correct variation before rendering anything.
An ad blocker or bot filtering rule could silently drop the exposure event before it's sent or ingested, the user genuinely saw the treatment, but no record survives to be joined against outcome data.

Part 4, Metrics, OEC & Guardrails.

Handle: Decide what "better" means before you can see which answer you'd prefer.

The mechanism.

Real experiments track more than one number, and not every number carries equal authority. The primary metric / OEC is what the ship decision is bound to, chosen and frozen before launch, defined precisely (exact event, filter, aggregation, time window). Secondary metrics add interpretive context but never override the OEC's verdict. Guardrails are metrics that must not degrade beyond an explicit threshold, no matter how well the OEC performs, a guardrail breach is a veto, even against a big OEC win.

Almost every short run metric is a proxy, a stand in for a goal too slow or noisy to measure directly. "Clicked upgrade" stands in for "found more value." The trap: a treatment can satisfy the proxy without satisfying the real goal. Make an error message more alarming and clicks on "get help" rise, not because engagement improved, but because the redesign produces more confused users. The discipline: for every candidate metric, ask what mechanism would make it rise without the underlying goal actually improving. If one is easy to name, that metric is a risky OEC choice.

A second structural distinction matters: per user metrics have a fixed one row per unit denominator (every bucketed user counts, including zeros). Ratio metrics divide one aggregate by another where the denominator itself depends on user behavior, click through rate (clicks / impressions) is the classic case. A treatment that makes search better could cause users to search less, and the ratio could rise even as total successful searches stays flat, because the denominator shrank. Never report a ratio metric alone, always pair it with a raw volume metric tracking its own denominator.

Worked example.

Onboarding checklist team writes a metrics spec before launch. Goal: get more new users to complete week one value actions. Stress test rejects "checklist items marked complete", a naggier checklist could inflate it without value. Chosen OEC: completed first key action within 7 days, binary per user, denominator every bucketed user. Guardrails: p95 onboarding load time (+150ms max), project creation error rate (+0.5pp max), account deletion within 7 days (must not rise, catches a treatment that pressures users into something they resent). Decision rule, written before data exists: ship if the interval's lower bound clears an agreed lift and all guardrails hold; kill if the OEC drops significantly or any guardrail breaks; inconclusive if the interval is wide enough to include meaningful effects either direction.

Self quiz.
Why does a guardrail breach override a winning OEC rather than the two being weighed case by case?
Give an example of a proxy metric that could rise while the real goal it represents gets worse.
Why is it dangerous to report click through rate alone, without a companion volume metric?

Answers
Guardrails encode a tradeoff agreed to before anyone had a stake in a specific outcome, deciding it in advance keeps the tradeoff honest instead of re litigated by someone emotionally invested in "my redesign worked."
A more alarming error message can raise "get help" clicks, the engagement proxy, while the real story is more confusing errors needing help, not more genuine engagement.
The denominator (impressions) can shrink for reasons unrelated to quality, a change that makes users search less because they succeed faster can make the ratio look better even as total value stays flat.

Part 5, Power, MDE & Sample Size.

Handle: Ask what the smallest effect this test could possibly see, before you launch, not after it comes back flat.

The mechanism.

Statistical power is the probability a test correctly detects a real effect of a specified size, given its sample size and the metric's variance, conventionally 80%, meaning a designed in 20% miss rate. An underpowered test doesn't fail safely: a null result gets read as "no effect" when the honest reading is "we don't know," and a valuable idea gets shelved unfairly. Worse, when an underpowered test does cross significance, it's disproportionately likely to be a lucky fluctuation, and even a real effect gets its size overestimated, the winner's curse.

The minimum detectable effect (MDE), the faintest true effect your test can reliably catch, is moved by five levers: baseline rate (variance peaks near 50%, shrinks near 0% or 100%), metric variance (heavy tailed metrics like revenue per user are hard to power), sample size (required N scales with the inverse square of the effect size, halving your MDE roughly quadruples required N), duration (only becomes calendar time once divided by real eligible daily traffic, not total site traffic), and split ratio (50/50 is most efficient; any skew costs efficiency for other goals).

One lever buys power without buying more traffic: variance reduction. The leading technique is CUPED, from Deng, Xu, Kohavi & Walker (WSDM 2013): each user's pre experiment value on the same metric is used as a covariate to statistically strip out variance from persistent, ordinary user differences unrelated to the treatment. The original paper reported roughly 50% variance reduction on Bing metrics, given the inverse square relationship, that's dramatically less traffic needed for the same power. GrowthBook runs it as an org wide default on paid tiers; Amplitude Experiment lists it among its built ins. It only works where genuine pre period data exists, it does nothing for a brand new signup flow with no history.

If a required sample size doesn't fit an acceptable window, there are exactly three honest paths: try variance reduction, accept a larger MDE, or refuse to launch. Refusing to launch a test that cannot finish in the time available is not a failure of nerve, it's the discipline that makes the tests you do run trustworthy.

Worked example.

Checkout converts at 22%, 4,000 weekly signups reach the flow. The team states in advance the smallest worthwhile lift is 8% relative. Pulling real baseline/variance and dividing required N by real eligible daily traffic yields two weeks, comfortably inside patience and the one week business cycle minimum. Verdict: launch. On a separate proposal, a rarely clicked upsell banner converting at 0.3% weekly, the same arithmetic yields months. CUPED can't close the gap, since the banner is shown mostly to brand new users with no pre period history. Verdict: refuse, look for a higher volume proxy instead.

Self quiz.
Why is a "no significant difference" result from an underpowered test worse than not running the test at all?
If you halve the MDE you're trying to detect, roughly what happens to required sample size?
Why doesn't CUPED work for a brand new signup flow?

Answers
It gets read as "no effect" when the honest reading is "we don't know", the test was never capable of detecting the effect that might genuinely be there, and real traffic and time were spent producing an untrustworthy answer.
Required sample size roughly quadruples, because it scales with the inverse square of the effect size, small effects are disproportionately expensive to detect.
CUPED strips out variance using each user's pre experiment value on the same metric. New users have no prior period to draw on, so there's no variance to remove.

Part 6, P values, Intervals & the Two Engines.

Handle: A p value answers a question about the data, not about your feature.

The mechanism.

A p value is the probability of observing data at least as extreme as what you saw, calculated under the assumption the null hypothesis (typically "no effect") is true. It is not the probability the null is true (a base rate fallacy, reversing the conditional), not the probability the variant is better (that needs a different framework, Bayesian inference), not an effect size (a p=0.001 can come from a trivial lift on ten million users), and not a business decision on its own.

A confidence interval is the practically useful complement, read it as the set of effect sizes the data has not ruled out. A narrow interval means the data was informative, whether or not it crosses zero. A wide interval means the data was uninformative, "we don't have enough signal," not "there's no effect." Crossing this with practical significance (is the effect size worth the engineering cost) produces four honest outcomes; only one is a clean ship.

Frequentist inference treats the true effect as a fixed unknown constant and asks what the data would look like under repeated sampling if the null were true, native outputs are p values and confidence intervals. Bayesian inference treats the true effect as uncertain, a probability distribution updated via Bayes' rule, its native output, "88% probability B beats control," really can be read as a direct probability statement. Neither is "more correct"; they answer different questions. Confirmed vendor behavior: PostHog lets an organisation set a default method with per experiment override; LaunchDarkly ships both frequentist and Bayesian options; GrowthBook's frequentist engine runs two sample t tests on relative percent change. A dated hazard worth knowing: in January 2026 LaunchDarkly moved its guarded rollout methodology for mean/percentile metrics to frequentist sequential testing, while pre change results keep displaying under the original Bayesian method, two rollouts in one account can silently be reporting from different engines.

Worked example.

A test shows p=0.03, 95% CI +0.2%, +1.8% on checkout conversion. The correct sentence: "if the true effect were zero, data this extreme would occur about 3% of the time by chance alone." The interval is narrow ish and clears zero, informative. The team's pre set practical significance threshold was +0.5%; since the interval's lower bound (+0.2%) sits below it, this lands in "significant, possibly trivial," not a clean win, the write up recommends running longer to narrow the interval rather than shipping outright.

Self quiz.
What's wrong with "p=0.03 means there's a 97% chance this is real"?
Why can two intervals that both fail to reach significance mean completely different things?
Why can't you compare "p=0.04" against "88% probability B is better" as if the smaller number means more confidence?

Answers
A p value is p(data null true), not the reverse p(null true data), collapsing them is a base rate fallacy. Whether the null is actually likely depends on information the p value knows nothing about.
A wide interval spanning a loss and a gain means uninformative data, "we don't know yet." A narrow interval tight near zero means informative data supporting "probably no meaningful effect." Both can miss significance but mean opposite things.
They answer different mathematical questions from different frameworks, a tail probability about data under a null versus a direct posterior probability about the hypothesis. Not the same scale, not comparable as "more confident."

Part 7, Sample Ratio Mismatch & Trust Checks.

Handle: If the split is wrong, the result is not slightly off, it's uninterpretable. Check it first, every time.

The mechanism.

Before reading any metric, check whether users landed in control and treatment at the intended proportions. A 51,200/48,900 split on an intended 50/50 is noise; a 54,000/46,000 split means something is sorting users in a way that correlates with the outcome, every downstream number now describes the sorting bug, not the treatment. This is sample ratio mismatch (SRM), checked via a chi squared goodness of fit test against the intended split, flagged at a much stricter threshold than the usual 0.05, a conservative industry convention around p 0.0005, because a missed real SRM is far more expensive than an unnecessary re check.

Fabijan et al.'s KDD 2019 taxonomy gives an ordered search rather than guesswork: Assignment (biased hash, misconfigured allocation, overlapping targeting), Execution (a variant erroring and falling back to control, a stale cached variant, or a treatment genuinely bad enough users leave before an exposure event fires), Log Processing (dedup bugs, schema breaks, skewed bot filtering), and Analysis (a bad join, inconsistent date filter, fan out double count).

Vendors treat SRM as a first class safety mechanism now. LaunchDarkly warns at 99%+ probability units aren't arriving at the expected rate, surfacing it above the Exposures section for a full experiment, or on the Monitoring tab for a guarded rollout, and can automatically roll back on SRM detection, no human needed to notice first. Its three commonly named causes: outdated JS SDKs, event dedup bugs in older SDKs, and a treatment genuinely causing users to leave faster than control, the last isn't a plumbing bug, it's a finding about the treatment itself.

An A/A test, identical infrastructure, both arms serving the same experience, validates the pipeline before trusting it with a real treatment. A clean A/A result rules out the pipeline as a standing source of bias, narrowing the search dramatically the next time a real experiment fails. Run one when new infrastructure ships, and after any significant change to assignment, SDKs, or logging.

Worked example.

An experiment closes with treatment up 12%, exciting. Before opening the dashboard, the team runs the SRM check by habit: intended 50/50, observed 58,400/41,600, p far below 0.0005. They stop and walk the taxonomy. Assignment is clean. Execution reveals it: the treatment's checkout page errors on older mobile browsers before the exposure event fires, so treatment silently lost its worst performing segment from the count. They fix the error, rerun SRM on fresh data, confirm it passes, and only then read metrics, a real but far more modest lift.

Self quiz.
Why is an SRM failure "the result is void" rather than "somewhat less reliable"?
Why walk the four stage taxonomy in order rather than jumping to whichever stage seems likely?
What does a clean A/A test prove, and what does it not prove?

Answers
You don't know what the bias correlates with or how much it distorted anything, the symmetry that made the arms comparable has broken, so any observed difference could be entirely an artifact of the sorting bug.
An earlier stage bug can produce symptoms that look like a later stage's, checking Assignment first is cheap to rule out and avoids chasing a plausible sounding hunch at the wrong stage.
It proves the pipeline, as currently configured, doesn't introduce SRM when no real treatment effect exists, it narrows the next failure's search space. It does not prove a genuinely bad treatment can't create SRM on its own.

Part 8, Peeking, Sequential Testing & Multiple Comparisons.

Handle: Every extra look and every extra slice is another lottery ticket, and someone always wins a lottery.

The mechanism.

A fixed horizon test is calibrated to look once, at a predetermined sample size. As data accumulates, the running effect estimate wanders like a random walk, and under the null it will cross a significance boundary and come back some fraction of the time, purely by chance. Looking only at the end ignores that wandering. Looking after every batch and stopping the instant it crosses the line catches every chance excursion, the more often you look, the higher the realized false positive rate climbs above the nominal 5%. This is peeking, formally documented in Johari, Pekelis, Walsh & Kohavi's "Peeking at A/B Tests" (KDD 2017). No individual look is wrong, the corruption is the selection rule layered on top, and it's invisible in the number itself.

There are exactly two legitimate fixes: commit to a fixed horizon and don't act on interim looks (watching for operational health is fine; acting on the primary metric's interim reading is not), or adopt sequential testing built so the false positive guarantee holds no matter when you check. The best documented example is Optimizely Stats Engine, built on mixture Sequential Probability Ratio Tests (mSPRT) plus False Discovery Rate (FDR) control, producing always valid p values (Johari, Pekelis & Walsh, arXiv:1512.04922). "Sequential" is a category, not one algorithm, never assume a platform's claim is mSPRT equivalent without reading its specific documented guarantee.

Multiple comparisons is related but distinct: instead of one comparison too many times, too many comparisons get run and whichever looks good gets reported. At 5% alpha, 20 independent comparisons with nothing real happening should still produce roughly one "significant" result by chance. FWER control bounds the probability of even one false claim across the whole set, right when any single false claim is costly. FDR control bounds the expected proportion of false discoveries among flagged comparisons, right when scanning many comparisons and tolerating some known noise. Of metrics/variants/segments, post hoc segment slicing does the most real damage, because it's the axis with the most cells and the most tempting to explore after a disappointing top line result.

Worked example.

A primary metric comes back flat. The team consults the pre declared plan: fixed horizon, no early stopping; primary plus three named secondaries and four guardrails, FDR corrected; two pre declared segments, both flat. Someone proposes checking "by country", not pre declared. They run it, find a promising result for one region, and explicitly label it post hoc and exploratory, recommending a fresh pre registered follow up rather than shipping on the slice alone.

Self quiz.
Why doesn't checking a fixed horizon test's dashboard daily, by itself, count as peeking?
What's the difference between what FWER and FDR each guarantee?
A post hoc segment slice turns up a striking result. How should it be treated?

Answers
Looking is fine, the corrupting act is acting on an interim reading outside a monitoring policy built to support that. Watching for guardrail health without acting on the primary metric isn't peeking.
FWER bounds the probability of at least one false claim across the whole family, conservative, right when any single false claim is unacceptable. FDR bounds the expected proportion of false discoveries among flagged comparisons, looser, right when scanning many comparisons.
As a hypothesis for a new pre registered test, not evidence that ends the current one, reporting it with the same weight as a pre declared comparison reopens multiple comparisons under a different name.

Part 9, Flags, Guarded Rollouts, Targeting & the Landscape.

Handle: Every experiment needs a flag; almost no flag needs to be an experiment.

The mechanism.

Every population split starts with one question: what do you need to know or do? "Who gets this code" is delivery, answered by a plain feature flag, no randomisation or pre declared metric required. "Is this safe to keep shipping, and can something stop it automatically" is a guarded rollout, a flag whose ramp is coupled to live guardrail monitoring, with rollback on regression. "Did this cause an improvement, and by how much" is the full experiment: fixed split, exposure logging, a pre declared metric, a stopping rule. Most flags shouldn't graduate through all three stages, a backend refactor with no user visible behavior has nothing to measure.

A guarded rollout's goal is not a causal estimate, the population isn't fixed, there's no pre declared metric or stopping rule, and self selection by ramp timing contaminates any before/after story. Reading its dashboard as an experiment result ("we ramped to 100% and conversion looks up 3%, so the change caused it") is the mistake to avoid. LaunchDarkly's guarded rollouts monitor SRM operationally too, rolling back on either a metric regression or an SRM signal.

Targeting asks what's best for this segment rather than which arm wins on average, usually downstream of an experiment that showed the effect differs by segment. The failure mode is post hoc segment slicing masquerading as personalisation (Part 8's problem under a different name); legitimate targeting is planned in advance, with real power per segment. Holdouts answer a different question again: not one change's isolated effect but the cumulative impact of a whole stream of shipped changes, by withholding a slice (often 1, 5%) from every change in that stream and comparing against everyone else. Optimizely shipped local holdouts in 2026, scoped to specific flag rules; Amplitude Experiment lists holdouts alongside mutual exclusion groups, which guarantee a user in one experiment is excluded from others in the group, preventing two plausibly interacting concurrent experiments from contaminating each other.

Use current vendor names: Google Optimize/Optimize 360 sunset 30 September 2023. Optimizely Feature Experimentation succeeded Optimizely Full Stack (sunset 29 July 2024), alongside Optimizely Web Experimentation. Harness Feature Management & Experimentation (FME) is the product formerly sold as Split.io, post June 2024 acquisition. Eppo by Datadog followed Datadog's 5 May 2025 acquisition. Statsig was acquired by OpenAI (announced 2 September 2025); in May 2026 Amplitude took over the Statsig brand, platform and customer base while the engineering team stayed at OpenAI. OpenFeature is a CNCF project (Incubating since 21 November 2023) worth knowing as a vendor neutral category marker.

Worked example.

A team plans three toggles for a search feature. answers "is this safe", a guarded rollout, ramping 5% to 100% with latency and null result rate guardrails and automatic revert; nobody reads its dashboard causally. answers "does the new copy improve click through, by how much", a real experiment, fixed 50/50 split, exposure logging, pre declared OEC. Since the rollout and a concurrent, unrelated checkout experiment could plausibly interact, the team puts them in a mutual exclusion group rather than letting them silently overlap.

Self quiz.
A flag ramps a new algorithm from 5% to 100% over three weeks, watched against latency, with automatic revert. Is this an experiment? What does it actually answer?
Why is "just make it an experiment, more data is always good" the wrong default for most flags?
What's the difference between what a holdout measures and what a single experiment measures?

Answers
No, a guarded rollout. It answers "is this safe to keep shipping," not "how much better is it, with confidence", the ramping population and lack of a fixed split mean any metric movement isn't a valid causal estimate.
Most flags are doing delivery or a guarded release, not producing a causal estimate, forcing every low stakes flag through full experiment machinery burns program capacity on changes that don't need that rigor.
A single experiment measures one change's isolated effect against a fixed control. A holdout measures the cumulative, compounding effect of an entire stream of changes over an extended period, a genuinely different question.

Part 10, Judgment: Deciding, and Being Wrong Well.

Handle: The mature skill is not running more tests, it's knowing which questions deserve one, and throwing away results you wanted to believe.

The mechanism.

An A/B test is not free, engineering time, calendar time, opportunity cost, and organisational trust are all spent, and every test that gets ignored or explained away teaches the organisation that testing is theatre. Five reasons an experiment is the wrong tool: thin traffic (can't reach a powered sample in a defensible window, that's a delay with statistics attached, not an experiment); effects too small to matter (being powered to see something doesn't mean it's worth seeing); one way doors (Bezos's reversible vs irreversible framing, for an irreversible commitment, the OEC delta is one input among several, not the verdict); legal or ethical constraints (the harm is in the act of testing itself, not just shipping); and decisions that wouldn't change on either outcome (make the call and move on).

Effects aren't always stable across a test's run: novelty effects (a visually different change inflates an early read that decays as it becomes normal), primacy effects (a habit breaking change reads artificially negative early, before users adjust), carryover effects (a prior experiment's treatment leaves a lingering side effect that contaminates the next one), and seasonality/day of week effects (a five day test over represents whichever days it caught). Countermeasures: burn in periods (discard early data before novelty/primacy settles), re randomisation between sequential experiments on overlapping populations, and long run holdouts (months, not days, to catch decay or slow accumulation).

The biggest judgment failure is treating the OEC delta as the decision rather than an input. A defensible call weighs cost (engineering, maintenance, support), risk (does it replicate, did a guardrail move even though the OEC won), and reversibility (a flag gated UI change is cheap to revert; a database migration is not). Recurring organisational failure modes: HARKing (writing the hypothesis to match what moved, after the fact), rerunning until it wins, quietly shipping a known loser, reading a post hoc segment as the test, treating a p value as the probability of being right, and using experiments as political cover for a decision already made. The fix is structure, not willpower: pre registration with a timestamp, mandatory trust checks with no exceptions, a fixed early stopping rule committed to in writing, and a named owner for metric definitions.

Worked example.

A team proposes testing whether a legally mandated accessibility fix "hurts conversion." Running the five checks, the fifth stops them cold: would the decision change on either outcome? No, it ships regardless. They skip the test and ship directly, correctly recognising a test here would spend traffic and trust to produce cover, not information. Separately, a genuinely optional redesign wins clearly on its OEC, but a guardrail (support tickets) ticked up. Rather than shipping on the OEC alone, the team ships with active monitoring and plans a long run holdout to confirm the win survives past any novelty decay.

Self quiz.
What's wrong with A/B testing a legally mandated fix to see if it "hurts conversion," regardless of the outcome?
Why does a short test on a visually striking redesign risk overstating the win?
Why isn't "we ran an A/B test" by itself evidence of a rigorous decision?

Answers
The decision wouldn't change either way, it ships regardless, since it's legally required, so the test's real function is producing a defensible document rather than informing a live choice, spending traffic and trust on cover instead of information.
A novelty effect inflates the observed lift early, before it decays as users habituate, a short test catches the inflated, not yet decayed part of the curve and reads it as steady state truth.
Rigor lives in details a bare claim doesn't convey, whether the hypothesis and OEC were pre registered, whether SRM and guardrails were checked, whether the stopping rule was actually followed rather than peeked past.

Closing synthesis.

If you remember one thing, make it Part 1's sentence: an A/B test buys a causal claim, and everything else is either machinery that defends it or a check that it hasn't quietly become invalid. Parts 1, 2 are the claim and the coin flip that makes it possible. Part 3 bridges "who was assigned" to "who was actually reached." Parts 4, 5 fix what you're comparing and whether you can even see it. Part 6 is what the readout is licensed to say. Parts 7, 8 are the two ways a statistically correct looking result can still be worthless, a broken split, and looking too often or slicing too finely, placed deliberately after interpretation, so the lesson lands: everything you just learned to read is void if either fails. Part 9 separates delivery from measurement so "we ran an experiment" stops meaning "we flipped a toggle." Part 10 is the only rung needing all nine before it, judgment, which isn't about running more tests, but knowing which questions deserve one, and having the discipline to throw away a result you wanted to believe.


Part 5. What An Experiment Claims.

What an Experiment Claims.
An A/B test buys a causal claim about a change; control vs treatment, the counterfactual, and why before/after or cohort comparisons are not experiments.

Tier: Beginner
Lesson handle: Write a one page "claim card" for a real or hypothetical change, control, treatment, unit, metric, hypothesis, and OEC, all fixed before any data exists.

Intuition.

Picture two identical twins raised apart from birth. One grows up in a house where the parents read to her every night. The other grows up in a house where they don't. Twenty years later, the first twin has a bigger vocabulary. Can you say the reading caused the vocabulary gap?

You actually can, and this is the whole trick of an experiment: you have two versions of the same starting population, one thing was deliberately different between them, everything else was left to chance, and you watch what happens after. The "randomized twin study" is a cartoon of a randomized controlled trial. Nobody can rerun history to check what would have happened to the same twin if she'd been raised the other way, that person, in that alternate timeline, is called the counterfactual, and it's permanently unobservable for any single individual. But if you have thousands of pairs of twins and you randomly assign half the pairs to "read every night" and half to "don't," the group level comparison becomes a legitimate stand in for the impossible individual level one. Randomization is what lets a comparison between two different groups of people answer a question about what would have happened to the same group under two different treatments.

Now contrast that with a much more common but much weaker kind of evidence. Suppose you notice that customers who click a "Learn More" button on your pricing page convert to paid at three times the rate of customers who don't click it. It is extremely tempting to conclude "the button causes conversions, let's push more people to click it." But the customers who clicked were not handed a coin flip. They chose to click, and the thing that made them choose to click, more interest, more budget, more urgency, more research already done, is very likely the same thing that made them more likely to convert anyway. You didn't create two versions of the same population and split a coin; you carved an already different population into "the more interested half" and "the less interested half," using their own self selection as the knife. The button didn't create the interest. The interest created the click.

This is the difference this entire lesson exists to nail down. An experiment is not "a comparison between two numbers." An experiment is a machine for building a parallel universe you can subtract. One arm of that machine gets the change. One arm doesn't. The only thing that decided which arm anyone landed in was a coin flip that had nothing to do with who they already were. Everything downstream in this guide, the hashing, the exposure logging, the metrics, the p values, the SRM checks, exists purely to protect that one property: that the two groups were the same in every way except the thing you changed, at the moment you changed it.

What's actually happening.

The causal claim, precisely stated.

When you say "the new checkout flow increased conversion," what you are actually claiming, whether you've said it out loud or not, is something much more specific: if we take this population, and we changed nothing about them except which checkout flow they saw, the group that saw the new flow would convert at a higher rate than the group that saw the old flow, and the only reason for the difference is the flow itself.

That is a causal claim. It says the treatment produced the difference. It is a much stronger and much more useful statement than a correlational one, which only says two things moved together and stays silent on why. Causal claims are what let you act: if the new flow causes more conversions, you should ship it everywhere. If the new flow merely correlates with more conversions, because, say, it happened to launch during a seasonal spike, or it was shown disproportionately to a segment that already converts well, shipping it everywhere might do nothing, or might even hurt you once the coincidence stops holding.

An A/B test is a specific, well understood mechanism for buying that stronger claim. It is not the only mechanism (natural experiments, instrumental variables, and other quasi experimental designs exist for situations where you truly cannot randomize), but it is the cleanest one available to a team that controls its own product surface, and it's the one this entire guide is built around.

Correlational evidence: three shapes of the same trap.

Before you can appreciate why an experiment is special, you need a clear eyed look at what everyday product analytics gives you instead, because these numbers are seductive and they show up on every dashboard.

Before/after comparisons. You ship a change on a Tuesday. The following week, the metric is up 8%. It is very natural to attribute that 8% to the change. But between "before" and "after," a huge number of other things also happened: seasonality (weekday vs weekend mix, a holiday, payday), marketing pushes, a competitor's outage, a totally unrelated bug fix that shipped the same week, or simple regression to the mean if last week happened to be unusually bad. None of these are visible in a single before/after line. The comparison has no control group living through the same week without the change, so there's no way to subtract out everything that changed besides your change.

Clickers vs. non clickers. This is the pricing page example above, generalized. Any time you compare "people who engaged with X" to "people who didn't," you are comparing two groups that differ in ways beyond X itself, motivation, prior knowledge, existing intent, technical sophistication (people using ad blockers or with JavaScript disabled behave differently and may not even fire the click event), time of day they happen to browse. The gap you observe is contaminated by all of these differences, which are collectively called confounders, variables that influence both whether someone "gets the treatment" (clicks) and the outcome you care about (converts), without you having assigned the treatment yourself.

Self selected cohorts. You look at users who opted into a beta feature and find they retain better than users who didn't. Tempting conclusion: the feature drives retention. Just as likely explanation: the kind of user who opts into a beta, curious, engaged, already invested in your product, was always going to retain better, feature or no feature. Opt in is a decision the user made, and that decision is itself evidence about who they are. You've split the population by something correlated with the outcome rather than by something independent of it.

In every one of these three shapes, the same structural problem appears: the group someone ends up in is not independent of who they already are. That dependency is what a mermaid diagram can make vivid, it's a path from "who you are" into both "which group you're in" and "the outcome," running underneath the comparison and biasing it in a direction nobody can see just by staring at the topline number.

Read the two subgraphs side by side. In the observational comparison, "underlying user traits" has two arrows leaving it: one into which group someone ends up in, one into the outcome. That fork is the confound, and it means the observed gap is a mix of "effect of the treatment" and "effect of whatever made this person the type to end up in this group." In the randomized comparison, the arrow from traits goes into "random assignment," and assignment is deliberately built to be independent of those traits, a coin flip doesn't care how motivated you are. Because assignment doesn't depend on traits, the two arms end up with statistically the same mix of traits (on average, given enough people), so when the outcome differs, the only remaining explanation is the thing that actually did differ between the arms: the treatment.

This is the entire reason experiments cost more to run than pulling a dashboard number. You are paying for that independence. Rung 2 of this guide is entirely about how that coin flip actually gets implemented in code and where it breaks.

The five load bearing parts.

Every experiment, no matter how simple or elaborate the product surface, is built from the same five parts. If you can't name all five for a test you're about to run, you don't have an experiment yet, you have an idea for one.

Control. The group that experiences the world as it currently exists. Not "nothing happens to them", they still use the product, still see something, just not the change under test. The control group is what lets you answer "compared to what?"

Treatment. The group that experiences the change under test. In more elaborate designs there can be multiple treatment arms (A/B/n), but the beginner shape is one control, one treatment.

Unit of randomisation. The thing the coin gets flipped on, almost always a user, but sometimes a session, an account, or a device, and the choice matters enormously (this is the entire subject of Rung 2). For now, just note that "unit" has to be a single, specific, nameable thing, not a vague "people."

A metric. The number you will read to decide whether the treatment did anything. It has to be defined precisely enough that two different people, given the same raw data, compute the identical value. "Engagement went up" is not a metric. "Conversion rate, defined as (accounts that complete checkout within 7 days of first assignment) divided by (accounts assigned)" is a metric.

A hypothesis fixed before the data. A one sentence prediction, written down before you look at a single result: "Changing the checkout button color from gray to blue will increase checkout completion rate, because the current gray button has low visual contrast against the background and users may not notice it." Notice this has a mechanism attached ("because."), a hypothesis without a reason is just a guess dressed up as a hypothesis, and it's much easier to convince yourself after the fact that any result "proves" a mechanism free guess.

These five parts are the skeleton. The diagram below lays them out as a pipeline: a population gets split by randomization into the two arms, each arm produces a metric value, and the comparison of those two values against the pre registered hypothesis is what produces a decision.

Hold this diagram next to the observational one above it. The observational comparison has no box labeled "Randomisation", the split into groups happens organically, driven by user behavior, which is exactly the leak that lets confounders in. The experiment inserts a randomization step as a deliberate, artificial gate between the population and the two arms. That gate is the entire product this guide teaches you to build and defend.

The OEC: the one number the decision hangs on.

A single experiment can produce dozens of numbers, clicks, time on page, bounce rate, revenue, support tickets, a dozen segment cuts of each. If you let yourself pick whichever number looks best after the fact, you will always find one, and you will have learned nothing except that random noise has many dimensions to be lucky in (Rung 8 covers exactly how this goes wrong, formally).

The discipline that prevents this is choosing, in advance, a single number that the ship/kill/iterate decision will actually hang on. Kohavi, Tang and Xu, in Trustworthy Online Controlled Experiments (Cambridge University Press, 2020), give this number a name: the Overall Evaluation Criterion, or OEC. The OEC is not necessarily the single most exciting metric, and it is not necessarily easy to move, it is the metric the team has agreed, ahead of time, is the actual measure of whether this change was good for the business or the user. Everything else collected during the experiment is secondary or guardrail information: useful for understanding why the OEC moved, or for catching a change that helped the OEC while quietly breaking something else, but not the thing the decision is made on.

You don't need the full machinery of primary/secondary/guardrail tiers yet, that's Rung 4's job. For this rung, the only thing to internalize is that the OEC is named before the test runs, in the same sentence as the hypothesis, and it does not move once data starts arriving. If the checkout button hypothesis above is "blue will increase checkout completion," the OEC is checkout completion rate, decided in advance, not selected afterward from whichever of the fifteen metrics on the dashboard happened to go up.

The lifecycle: hypothesis to decision.

Put the pieces in motion and an experiment has a shape over time, not just a snapshot. It starts as an idea, becomes a specified test, runs, and then resolves into exactly one of a small number of end states.

Two things about this lifecycle are worth calling out even at this early rung, because they preview almost everything that follows.

First: "Designed" has to be complete before "Running" starts. Every one of the five parts, control, treatment, unit, metric, hypothesis, plus the OEC, gets locked in before a single user is randomized. This is not bureaucracy for its own sake. If you decide what counts as "success" after you've already seen how the data is trending, you are no longer running an experiment; you are rationalizing a result you've already seen, using the vocabulary of an experiment to make it sound more rigorous than it is.

Second: "Inconclusive" is a real, legitimate outcome, not a failure of the test. A test that lands in "no detectable difference" told you something true: with the traffic and time you gave it, you couldn't distinguish the treatment from the control. That's a completely different situation from "the treatment does nothing," which you are not entitled to conclude without knowing whether the test even had a chance of detecting the effect size you cared about, that's Rung 5's subject, and conflating "not significant" with "no effect" is one of the most common misreads in this entire discipline.

Twyman's law, previewed.

Here is a piece of hard earned folklore worth carrying with you from lesson one onward, even though its full weight won't land until Rung 7: any figure that looks interesting or different is usually wrong. This is Twyman's law, and it is the correct default posture toward a surprising experiment result. A 40% lift is more likely to be a tracking bug, a broken randomization, or a segment artifact than it is to be a genuinely enormous real effect. This isn't cynicism, genuinely large effects do happen, but the base rate strongly favors "something in the pipeline is broken" over "we stumbled onto something huge," and the rest of this guide is largely a set of tools for telling the two apart before you act on the number.

The workflow (copy this).

Use this sequence any time you're about to propose an A/B test, on paper or in conversation, before any implementation work starts.
State the observation or belief that's prompting this. One or two sentences. "Support tickets mention confusion about which plan includes what" is an observation. Write it down before you touch the metric definitions, it keeps you honest about whether the test downstream actually addresses the thing you noticed.
Write the hypothesis with a mechanism. "Changing X will move Y, because Z." If you can't fill in a plausible Z, you don't yet understand the problem well enough to test a fix for it.
Name the unit of randomisation. Say it explicitly: user, session, account, device. Don't leave it implicit, Rung 2 will show you how easily this choice goes wrong, but even at this stage, naming it forces you to think about who actually experiences the change as a coherent, continuous thing.
Define control and treatment as concretely as you would define them to an engineer who's never seen the product. "Treatment sees the new blue button at the same position the gray button currently occupies; nothing else on the page changes."
Name the OEC in one sentence, and name it before any secondary metrics. Force yourself to answer: if this number moves favorably and nothing else changes, do we ship? If yes, you've found your OEC. If you hesitate, you haven't picked the real one yet.
Write down, in advance, what result would make you kill the idea. This is the sentence people skip most often, and it's the one that separates "test" from "hoping for validation." If you can't articulate a losing outcome, you're not running an experiment, you're looking for permission.
Ask, out loud: is this actually testable as an experiment, or is it a before/after, a clicker/non clicker split, or a self selected cohort in disguise? If the honest answer is that you can't randomize, the change is a company wide policy, a pricing change with legal implications, a one time event, say so now. Not every question needs, or can get, an A/B test, and forcing one where randomization isn't possible produces a false sense of rigor. (Rung 10 covers this decision properly; for now, just notice when you're in that situation.)

Produce the artifact.

Write a one page claim card for a real change you're considering (or a plausible hypothetical one on a product you know) using this template. Fill in every field, the discipline is in refusing to leave any of them vague.

Fill this out for one change you'd genuinely consider proposing. If the honest answer to "is this actually experiment shaped" is no, that's not a failed exercise, recognizing that up front is exactly the skill this rung is teaching.

Pitfalls.

Pitfall 1: Treating a before/after comparison as if it were an experiment.
The tell: someone says "we launched X and the metric went up 12% the following week" as evidence X worked, with no mention of a control group living through the same week without X. Fix: ask what else changed during that window, seasonality, other launches, marketing, a competitor event, and ask whether anyone was not exposed to X during the same period who could serve as a comparison.

Pitfall 2: Picking the metric after seeing which one moved.
The tell: the OEC gets named in a retro, after the dashboard is already open, and it's suspiciously the metric that happened to look best. Fix: the OEC has to be written down in the hypothesis writing step, before launch, full stop. If you don't have that written record, you don't actually have an OEC, you have a post hoc story.

Pitfall 3: Confusing "the group that engaged" with "the group that was randomly assigned."
The tell: a report says "users who used feature X retained 20% better," where "used feature X" was a choice the user made, not something a coin flip assigned. Fix: ask directly, "was who used X determined by us, or by them?" If the answer is "by them," you're looking at a confounded comparison no matter how big the sample size is, more data does not fix a broken assignment mechanism.

Pitfall 4: Skipping the "what would make us kill it" question.
The tell: every experiment write up in the org describes what success looks like and never describes what failure looks like. Fix: make the losing result sentence a mandatory field in whatever template your team uses to propose a test, Kohavi, Tang and Xu's Twyman's law is a useful line to keep close by here: a result you desperately want to believe is exactly the one to distrust hardest.

Pitfall 5: Naming "users" as the unit without saying it out loud.
The tell: nobody in the design conversation ever says the word "unit of randomisation", it's assumed to obviously be "users" and left unexamined. Fix: say it in the room. In many real products the natural unit is ambiguous (logged out vs logged in, one account with multiple devices, a B2B seat inside a company account), and naming it explicitly is what surfaces the ambiguity before it becomes a Rung 2 or Rung 7 problem.

Pitfall 6: Treating "inconclusive" as a failed experiment rather than a real result.
The tell: a test comes back with no detectable difference and gets written off as "the test didn't work" rather than "we learned the effect, if any, is smaller than we could detect." Fix: before concluding "no effect," check whether the test was even powered to detect an effect size worth caring about, that's the whole subject of Rung 5, and jumping to "it doesn't matter" without that check is its own quiet form of resulting.

Terms used.
Causal claim: A statement that a change produces a difference in outcome, as opposed to merely being associated with one. Experiments exist to license causal claims; observational analytics generally cannot.
Correlational evidence: A statistical association between two things (a click and a conversion, a launch date and a metric bump) with no guarantee about which, if either, causes the other.
Counterfactual: What would have happened to the same unit under the alternative condition. Unobservable for any single individual; the entire purpose of a control group is to approximate it at the population level.
Confounder: A variable that influences both which group a unit ends up in and the outcome being measured, without being deliberately assigned by the experimenter. The source of bias in every observational comparison.
Control: The arm of an experiment that experiences the existing product, not the change under test.
Treatment: The arm of an experiment that experiences the change under test.
Unit of randomisation: The entity the coin flip is applied to, user, session, account, or device. Covered in full in Rung 2.
Metric: A number defined precisely enough that two different people, given the same raw data, compute the same value from it.
Hypothesis: A prediction, with a stated mechanism, written down before any experimental data exists.
OEC (Overall Evaluation Criterion): The single metric a ship/kill/iterate decision is made on, named by Kohavi, Tang and Xu in Trustworthy Online Controlled Experiments (Cambridge, 2020). Chosen before launch and not substituted afterward.
Twyman's law: Any figure that looks interesting or different is usually wrong. A default posture of suspicion toward surprising results, fully developed in Rung 7.
Self selected cohort: A group defined by a choice its members made (opting in, clicking, signing up), rather than by random assignment, subject to the same confounding problem as any other observational split.

Going deeper.

This rung is the foundation the entire ladder stands on, so the most useful next step is not more reading but more noticing: for the next week, every time you see a metric presented as evidence that some change "worked," ask silently which of the five parts, control, treatment, unit, metric, or a hypothesis fixed in advance, is missing. Most dashboard claims are missing at least one, and usually the control.

The vocabulary introduced here, OEC, and the general framing of an experiment as a claim that needs machinery to defend it, comes from Kohavi, Tang and Xu, Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing (Cambridge University Press, 2020), written by experimentation leaders from Microsoft, Google and LinkedIn drawing on organisations running tens of thousands of experiments a year. It is the shared reference for this whole guide and comes back explicitly in Rung 10.

From here, the natural next question is: given that a coin flip is what makes the causal claim possible, how does that coin flip actually get implemented in running code, and what does it cost you when it's implemented wrong? That's Randomisation & Assignment.


Part 6. Randomisation And Assignment.

Randomisation & Assignment.
Random assignment is the entire source of the causal claim; deterministic hashing, unit of randomisation, hash quality, and sticky bucketing.

Tier: Beginner Lesson handle: On paper, trace a user through assignment three times, as an anonymous visitor, immediately after signing in, and a week later on a new device, and show which identity fields keep their bucket and which don't.

Intuition.

Imagine you want to know whether a new fertilizer makes tomato plants grow taller. You have a hundred seedlings in a greenhouse. If you let the gardener walk down the rows and decide by eye which plants get the new fertilizer, maybe the ones that already look a little weak, because "they need the help," or maybe the ones nearest the door, because that's convenient, then at harvest time you cannot say the fertilizer caused any height difference you see. The weak plants might have caught up because they had more room to grow. The plants near the door might get more sun. Something about how the plants were chosen is now tangled up with the outcome, and you cannot pull those two things apart. The gardener's judgment, however well intentioned, has smuggled a competing explanation into your data.

Now imagine instead the gardener assigns fertilizer by flipping a coin for every single seedling, and writes the coin flip down before looking at the plant. Weak plants, strong plants, plants near the door, plants near the window, every seedling has the exact same chance of ending up in either group. If the fertilizer group ends up taller on average, there is really only one thing left that could explain it, because the coin flip erased every other systematic difference between the groups before the experiment even started. That erasure, not the fertilizer, not the measurement, not the statistics afterward, is what makes the height difference at harvest time a causal claim instead of just an interesting pattern.

This is the entire job of randomisation in an A/B test. Rung 1 established that an experiment is a machine for building a comparable parallel universe you can subtract from reality. Randomisation is the machine part. It is not a nice to have statistical ritual bolted onto the front of an experiment, it is the mechanism that makes control and treatment comparable in every way except the one thing you changed. Break the coin flip, and you have broken the entire claim, no matter how sophisticated the analysis is afterward. A perfectly executed statistical test run on a badly randomised split is not a slightly weaker experiment. It is not an experiment at all. It is an observational comparison wearing an experiment's clothes.

The rest of this lesson is about how software actually flips that coin, reliably, repeatably, and without a phone call back to a central server every time a user loads a page, and about the two ways that coin flip quietly breaks even when everyone believes they're running a real experiment.

What's actually happening.

Why the coin flip is the whole claim.

Go back to the tomato plants. Suppose instead of a coin flip, the gardener used a rule: give the new fertilizer to every plant in an even numbered pot. That sounds neutral, pot numbers have nothing to do with plant biology, right? But if the pots were filled in order and the greenhouse worker filled the stronger seedlings first (because they were easier to handle), even numbered pots might systematically contain slightly different plants than odd numbered ones. The rule looks arbitrary but is secretly correlated with something that affects the outcome. This is the general danger: any assignment rule that correlates, even faintly and even unintentionally, with anything that affects the outcome you're measuring poisons the comparison.

In software this shows up constantly, and rarely on purpose. Assign treatment based on account creation date, and you've correlated treatment with tenure, long time users behave differently than brand new ones regardless of what you changed. Assign based on the last digit of a user ID that was handed out sequentially, and if IDs were sometimes reused after account deletion or handed out in geographic batches, you've correlated treatment with something you didn't intend. Assign by which server happened to handle a request, and if your load balancer routes certain regions to certain servers, you've correlated treatment with geography. None of these are as obvious as "the gardener picked the weak ones," but the mechanism is identical: something non random is doing the choosing, and that something is now a rival explanation for whatever difference you observe.

The fix is the same as in the greenhouse: assignment has to be a real coin flip, statistically independent of every characteristic of the unit being assigned. Once that's true, the only systematic difference between control and treatment, on average, across enough units, is the treatment itself. That's the whole engine. Everything else in this lesson is about implementing that coin flip correctly in a distributed system that can't afford to actually flip a physical coin for every request.

The unit of randomisation.

Before you can flip any coin, you need to decide what you're flipping it for. A unit of randomisation is the thing that gets assigned a variation and keeps that variation for the life of the experiment. The obvious candidates are a user, a session, an account, or a device, and the choice is not cosmetic, it determines what kind of contamination is possible and what kind of effect you can even detect.

User is the most common choice for product experiments. One person, one variation, for as long as the experiment runs. This works well when the thing you're testing is something a person experiences continuously, a redesigned navigation, a new recommendation algorithm, a pricing page. The person carries a consistent experience across every visit.

Session randomises per visit rather than per person. The same person could see control on Monday and treatment on Tuesday. This is sometimes deliberate, you might genuinely want to measure a session level effect, like whether a different checkout flow converts better within a single visit, independent of who the visitor is. But if the thing you're testing has any effect that persists across visits, brand perception, a feature the user has to learn, a preference they form, session level randomisation will scramble that. The user who saw treatment on Monday and control on Tuesday now has a Tuesday behaviour that is contaminated by their Monday exposure. You are no longer comparing two clean universes; you are comparing a universe against a mixture of universes, which shrinks the difference you're trying to measure and makes the experiment less sensitive than it should be, or in the worst case gives you a wrong signed answer.

Account matters when the product is used by multiple people under one paying entity, a workspace, a company, a shared login. If you randomise per user but the feature affects shared, team visible state (a shared dashboard, a collaborative document, an admin setting that every teammate sees), then users on the same account who landed in different variations are now polluting each other's experience. One teammate's control view might display data shaped by a teammate's treatment driven action. Account level randomisation avoids this by keeping every person under one account in the same variation.

Device matters when a person is logged in on their phone and their laptop and you can't reliably tie those two together, or when the product doesn't have accounts at all. Device level randomisation means the same physical browser or app installation keeps its assignment, but the same person on a different device might not.

The failure mode to internalise: mixing units inside one experiment corrupts the result even if each individual assignment was a fair coin flip. If half your traffic is randomised by user and the other half by session, say, because logged in and logged out traffic go through different code paths that were built at different times by different teams, you no longer have one clean split. You have two different experiments glued together and reported as one number, and the contamination between them is invisible in the topline metric. The rule is not "pick the theoretically ideal unit" so much as "pick a unit and use it everywhere, consistently, for the life of the experiment," because a consistent slightly suboptimal unit produces an interpretable result, while an inconsistent mix produces a number that looks like a result but isn't one.

Deterministic hashing: flipping the coin without a phone call.

Here is the practical problem: a user's browser needs to know which variation to render, right now, without waiting for a network round trip to a central "assignment server" every time. And the next time that same user shows up, five minutes later, or five days later, they need to get the same variation, or you've just recreated the session mixing problem from above.

You can't solve this by storing "user 4471 treatment" in a giant lookup table and querying it on every page load, at least not as your primary mechanism, that's a real time dependency on every single request, and it doesn't even solve the deeper problem, which is that you'd still need something deterministic to decide what to write into that table the first time. The elegant solution used across the industry is deterministic hashing: instead of storing a decision, you compute it, the same way, every time, from information you already have.

The idea: take a stable unit ID (a user ID, an account ID, a device ID, whatever your chosen unit of randomisation is) and combine it with a seed unique to this particular experiment. Run that combination through a hash function. A hash function takes an input and produces a number that looks essentially random but is completely reproducible, the same input always produces the same output. Map that output number into a fixed range, called the bucket space, say, 0 through 9,999, and that number is the user's bucket for this experiment. Finally, carve the bucket space into ranges and assign each range to a variation: buckets 0, 4999 might mean control, and 5000, 9999 might mean treatment, for a 50/50 split.

The payoff is enormous and worth sitting with. This computation can run entirely on the client, in a mobile app, in an edge function, anywhere, with zero network calls and zero shared state. Nobody has to remember anything. The user's assignment is not stored, it is derived, every single time, from the same two ingredients: their stable ID and the experiment's seed. Ask the question today, ask it again next month, ask it from a different server in a different data center, same ID, same seed, same hash function, same answer. That's what "deterministic" buys you: perfect consistency without a database.

The seed is what keeps different experiments independent of each other. If two unrelated experiments hashed the exact same way with no seed difference, every user would land in the same relative position in the bucket space for both experiments, whatever correlation exists between "being in the top half of experiment A" would leak straight into experiment B, because they'd literally be the same bucket. Mixing in an experiment specific seed scrambles the mapping differently for every experiment, so a user's bucket in experiment A tells you nothing about their bucket in experiment B. This is also what makes it safe to run many experiments concurrently on overlapping populations, a topic Rung 9 returns to when it discusses mutual exclusion.

Hash quality is a correctness concern, not an implementation detail.

It is tempting to treat "which hash function" as a footnote, surely any reasonably random looking hash is good enough? It isn't, and this is the part of randomisation that is most likely to be silently wrong in a real codebase, because a biased hash doesn't crash anything. It just quietly breaks the "every unit has an equal chance" guarantee that the entire causal claim depends on, and nothing in your dashboards will tell you.

GrowthBook, an open source feature flagging and experimentation platform, documents exactly this kind of problem in its own history, which makes it a genuinely useful concrete example rather than a hypothetical. GrowthBook's original (v1) hashing approach was documented as:

This takes the unit value and the seed, concatenates them, runs them through the FNV 1a 32 bit hash, and maps the result into 1,000 buckets. GrowthBook's own documentation flags this approach as having a bias flaw, the modulo and divide construction does not distribute values into buckets with the uniformity you need for a fair split. To be precise about what is and isn't claimed here: this is documented as a bias flaw in the v1 approach, not as something that has been deprecated or removed. It's a real, named correctness issue in a specific, real hashing scheme.

GrowthBook's documented, recommended replacement (v2) is:

Notice two changes. First, it's a double hash, the input is hashed once, and then that output is hashed again, which is a standard technique for improving the statistical distribution of a hash's output when the raw single hash output has structure or bias in it. Second, the bucket space is finer: 10,000 buckets instead of 1,000, which gives you more precision when you need to carve out a small slice of traffic (a 1% holdout, for instance, is exactly representable in a 10,000 bucket space but only awkwardly representable in a 1,000 bucket space).

The general lesson, independent of any one vendor's specific scheme: the hash function and the bucketing arithmetic are not implementation trivia you can wave away. They are the literal mechanism that implements "every unit has an equal chance of landing in either group." A biased hash function is a biased coin. It will not throw an error. It will not show up as a crash. It will show up, if it shows up at all, as a sample ratio mismatch, a split that doesn't match the intended ratio, which is the subject of Rung 7 and is genuinely one of the most important diagnostic checks in this entire discipline. When you inherit an experimentation system, or build one, the hash implementation deserves the same scrutiny you'd give the statistics, arguably more, because a statistics mistake usually gets caught by someone who knows statistics, while a hashing mistake hides in a function nobody thinks to re derive by hand.

hashAttribute: choosing what the ID actually is.

The hash needs something stable to hash. In practice this is exposed as a configuration choice, commonly called a hashAttribute, which names the field on the user (or account, session, device, whatever your unit is) that should be fed into the hash. The default is typically something like an internal id field, but it's configurable precisely because "the ID" isn't always the same thing in every context. For an experiment scoped to logged in behaviour, you might hash on the internal user ID. For an experiment that has to work identically for anonymous visitors, you might hash on a device or anonymous visitor identifier instead. Whatever you choose, the requirement carries forward from everything above: it has to be stable, and it has to be consistent for the life of the experiment, or you've reintroduced the mixed unit problem from a different angle, this time via a mid experiment change in which field the hash reads, rather than a change in the unit itself.

Sticky bucketing: the anonymous to logged in seam.

Now the hardest practical wrinkle. A visitor arrives at a site with no account. They get hashed on some anonymous identifier, a cookie based device ID, say, and assigned to treatment. They browse for a while, then they sign up or log in. From this point forward, the system knows them by a different, more durable ID: a real user ID. If you naively re hash using the new user ID and the same seed, you will very likely get a different bucket, because the hash function has no idea these two IDs belong to the same human, to the hash, anon 9f3ac2 and user 4471 are just two unrelated strings that happen to produce two unrelated numbers.

That's the session mixing problem again, wearing a different disguise. The person experienced control before signing in and treatment after (or vice versa), and any effect that depends on a consistent experience, which is most effects worth measuring, gets diluted or distorted by the switch.

Sticky bucketing is the fix: once a unit has been assigned a variation, that assignment is deliberately preserved even when the identifying information about that unit changes, rather than being recomputed from scratch. Practically, this is commonly implemented with a fallbackAttribute, a secondary identifier (like the anonymous device ID) that the system checks against a record of prior assignments when the primary identifier (the new user ID) hasn't been seen before. If the fallback identifier has a previously recorded assignment, that assignment is reused for the newly linked primary identifier, rather than deriving a fresh one. The user's very first assignment, made back when they were anonymous, is the one that sticks, even as their identity graduates to something more permanent.

Two more pieces round this out. A bucketVersion lets you deliberately invalidate all sticky assignments and force a clean re randomisation, useful if you discover a bug in your targeting logic partway through an experiment and need everyone freshly and correctly assigned rather than perpetually honoring old, possibly corrupted assignments. And a minBucketVersion lets you say "any assignment recorded before version N should be treated as if it doesn't exist", a floor, rather than a full reset, useful when only some historical assignments are suspect and you want to selectively force re bucketing for those while leaving the rest sticky.

Without sticky bucketing, every identity transition in your product, anonymous to logged in, device to device linking, an account merge, is a silent opportunity for a user to bounce between variations mid experiment, and that bouncing shows up not as an error but as a quietly weaker, harder to trust result.

The workflow (copy this).

Run through these steps whenever you're setting up assignment for a new experiment, or auditing an existing one.

1. Name the unit of randomisation explicitly, in writing, before touching code.
Is this experiment randomised by user, session, account, or device? Write the answer down as part of the experiment's design document, not just in code. If your product has both logged in and logged out flows, decide up front how anonymous visitors are handled, do they get their own bucket that later becomes sticky, or are they excluded from the experiment entirely until they authenticate?

2. Confirm the unit is applied consistently across every code path.
Check the web client, the mobile app, any server side rendering path, and any backend job that might also make assignment dependent decisions. If web and mobile compute assignment independently, do they both hash on the same stable identifier? A common, easy to miss bug: the web client hashes on a session cookie while the mobile app hashes on a device ID, and a logged in user moving between the two gets two independent, uncorrelated coin flips instead of one.

3. Identify the hash function and bucket space actually in use, and read its documentation for known bias issues.
Don't assume "it's a hash function, it's fine." If you're using an off the shelf experimentation platform, check whether it documents a bias flaw in an older hashing version (as GrowthBook does) and confirm you're on the recommended version. If you're rolling your own, understand exactly what hash function is used and how the output is mapped into buckets, a naive can have its own distribution problems depending on the hash function's output characteristics.

4. Confirm the seed is experiment specific.
Verify that the seed fed into the hash is unique per experiment (not, say, a global constant, and not accidentally reused from a previous experiment that was cloned as a starting template). A shared seed across experiments correlates their assignments in a way that can quietly bias interaction effects.

5. Decide whether sticky bucketing is needed, and if so, wire up the fallback path.
If your product has any anonymous to authenticated transition, or any scenario where a unit's identifying information can change mid experiment (device linking, account merges, ID migrations), sticky bucketing is not optional polish, it's required for the experiment to measure a coherent, continuous experience. Confirm the fallback attribute is set correctly and test the transition by hand: assign anonymously, authenticate, and verify the bucket doesn't change.

6. Write a one paragraph "assignment contract" for the experiment and keep it with the experiment's other documentation.
State the unit, the hashAttribute, the seed, the bucket ranges per variation, and the sticky bucketing behaviour. This becomes the first thing you check when Rung 7's sample ratio mismatch check flags a problem, you need a ground truth to compare the observed split against.

Produce the artifact.

Before launching an experiment, fill out this assignment design block. It forces every decision in the workflow above into a concrete, checkable form, and it's the document you'll want in hand if a sample ratio mismatch shows up later and you need to audit what assignment was supposed to do.

Keep this next to the experiment. It is the ground truth that makes a sample ratio mismatch diagnosable instead of mysterious.

Pitfalls.

Pitfall 1: Mixing units of randomisation across code paths

The web experience hashes on a session ID; the native mobile app, built by a different team on a different timeline, hashes on a device ID. A user who moves between web and mobile mid experiment gets two unrelated coin flips instead of one, and your topline number is now a blend of two different experiments wearing one name tag.

The tell: assignment logic lives in more than one place, and nobody can point to a single shared definition of "the unit" that both implementations reference.

Fix: pick one unit, one hashAttribute, and centralize the assignment logic (or at minimum the specification of it) so every platform computes the same thing from the same input.

Pitfall 2: Re deriving assignment after an identity change instead of using sticky bucketing

An anonymous visitor is assigned treatment. They sign up. The system re hashes using their new user ID and gets control. The user's actual experience flipped mid session, and nobody notices because each individual hash computation was technically correct, the correctness of a single hash operation is not the same as the correctness of the assignment system as a whole.

The tell: assignment is computed fresh, on demand, every time, using whatever identifier happens to be available at that moment, with no lookup against prior assignments.

Fix: implement sticky bucketing, check for a prior assignment via a fallback attribute before computing a fresh hash, and honor the prior assignment when one exists.

Pitfall 3: Trusting a hash function's uniformity without checking

An assignment scheme uses a hash and modulo approach that looks reasonable and has never thrown an error, so it's assumed to be fine. In reality the specific combination of hash function and bucketing arithmetic has a subtle distribution bias, and the actual split running in production is 53/47 instead of the intended 50/50, small enough to not be visually obvious, large enough to distort results, especially on marginal effects.

The tell: nobody can point to documentation or a test confirming the hash's output distribution is uniform across the bucket space; the hashing scheme was written once, long ago, and never revisited.

Fix: prefer a documented, widely used hashing scheme with known good distribution properties (a double hash, as in GrowthBook's recommended v2 approach, is a reasonable pattern to look for). At minimum, run a large synthetic batch of IDs through your hash function and confirm the resulting bucket distribution is actually close to uniform before trusting it in production. And treat any unexplained split imbalance as a hashing question first, a statistics question second, Rung 7 covers the formal check.

Pitfall 4: Reusing a seed across unrelated experiments

A team clones a previous experiment's configuration as a starting template for a new one and forgets to change the seed. Now the two experiments' bucket assignments are correlated, a user in the top half of the bucket space for experiment A is also in the top half for experiment B, because the underlying hash computation is identical. If the two experiments interact even slightly, this correlation contaminates both.

The tell: two experiments show a suspicious relationship in who gets which variation, or a post hoc audit finds the same seed value configured in more than one experiment.

Fix: generate a fresh, experiment specific seed for every experiment, and make seed uniqueness part of the launch checklist rather than something assumed to just happen.

Pitfall 5: Treating "session" as if it means "user"

A team randomises by session because it was the easiest identifier to reach at the point in the code where assignment happens, without examining whether the effect being tested is one that needs to persist across visits. The same user bounces between variations across multiple sessions during the experiment window, and any effect that depends on a consistent, learnable experience gets diluted in a way that's invisible in the resulting numbers, it just looks like a smaller, noisier effect than reality.

The tell: the metric of interest is something that plausibly builds up over multiple visits (habit formation, trust, learning a new UI), but assignment resets every session.

Fix: match the unit of randomisation to the nature of the effect being measured, not to whichever identifier happens to be convenient in the code where the assignment call is made.

Terms used.
Randomisation, assigning units to control or treatment by a process statistically independent of any characteristic of the unit, so no property of the unit can systematically differ between groups.
Unit of randomisation, the entity that receives one variation assignment for the life of an experiment; commonly a user, session, account, or device.
Deterministic hashing, computing an assignment from a stable ID and an experiment seed via a hash function, such that the same inputs always produce the same output, with no need to store or look up a prior decision.
Seed, a value unique to one experiment, mixed into the hash input so that different experiments produce independent, uncorrelated bucket assignments for the same unit.
Bucket space, the fixed range of numeric outputs (e.g., 0 to 9,999) that a hash's output is mapped into; variations are assigned by carving this range into contiguous sub ranges.
hashAttribute, the configurable name of the field (e.g., a user ID or anonymous device ID) that is fed into the hash function as the stable unit identifier.
Sticky bucketing, preserving a unit's original assignment across an identity change (such as anonymous to logged in) rather than recomputing a fresh hash from new identifying information.
fallbackAttribute, a secondary identifier checked against prior assignment records when the primary identifier hasn't been seen before, used to implement sticky bucketing across an identity transition.
bucketVersion / minBucketVersion, a version marker on assignments used to deliberately invalidate some or all prior sticky assignments and force re randomisation, e.g., after fixing a targeting bug.
Sample ratio mismatch (SRM), an observed split that doesn't match the intended assignment ratio; the primary diagnostic signal that assignment (often the hash or the seed) is broken. Covered in depth in Rung 7.

Going deeper.

Read:
If you're using an off the shelf experimentation or feature flagging platform, find and read its documentation on how it computes assignment specifically, the hash function, the bucket space size, and whether it documents any known issues with older hashing versions. GrowthBook's own build your own SDK documentation is a genuinely useful concrete reference here because it explicitly names its v1 bias flaw and its recommended v2 double hash scheme rather than glossing over the history.
Any documentation your platform provides on sticky bucketing, fallback attributes, and identity resolution across anonymous to authenticated transitions, this is exactly the kind of detail that's easy to configure wrong without realizing it, because the failure is silent.

Practice:

Take a feature you're currently building, or one you use regularly as a product, and answer these on paper: What would the unit of randomisation be for an experiment on this feature, user, session, account, or device, and why would the other choices corrupt the result? Where in the product does an anonymous to authenticated identity transition happen, and would sticky bucketing be needed for this specific feature? If you don't have access to a real hashing implementation to inspect, sketch out on paper what fields would need to feed into the hash (unit ID, seed) and what the bucket ranges would look like for a 50/50 split versus a 90/10 holdout split.

Bridge to Rung 3:

Randomisation answers "who got which variation." It says nothing about whether that assignment ever actually reached the user in a way that mattered. A user can be correctly, fairly, deterministically assigned to treatment and then never actually see the treatment experience, because a page failed to load the new component, because a cache served a stale version, because a client side flag check raced against the page render and lost. Rung 3 draws the line between assignment and exposure, and shows why analyzing the wrong population, everyone assigned, rather than everyone who was actually exposed, dilutes a real effect until it looks like no effect at all.


Part 7. Exposure And Instrumentation.

Exposure & Instrumentation.
Assignment is not exposure; client vs server side decisioning, the flicker problem, and the event quality defects that manufacture fake results.

Tier: Beginner Lesson handle: Trace one real user through your own product's experiment pipeline, on paper, from "hashed into treatment" to "logged as exposed" to "counted in the metric", and name every point where they could fall out without anyone noticing.

Intuition.

Imagine a pharmaceutical trial where the pills are correctly, randomly assigned, half the patients get the real drug, half get the sugar pill, and the assignment was a fair coin flip in every way Rung 2 cares about. But now imagine the actual delivery is sloppy. Some patients are handed the pill bottle but never open it. Some open it, but the pill dissolves before they swallow it because it was left in a hot car. Some swallow it, but a nurse's clipboard records the wrong patient's dose because two clipboards got shuffled at the front desk. At the end of the trial, you compare "everyone assigned the real drug" against "everyone assigned the sugar pill", but a meaningful chunk of the "real drug" group never actually got a working dose into their bloodstream, and a meaningful chunk of what you're calling "the drug's effect" is being measured on people who, biologically, are indistinguishable from the placebo group. The randomisation was perfect. The trial is still garbage, because randomisation only guarantees a fair assignment, not a fair delivery.

This is the exact gap this lesson lives in. Rung 2 built a coin flip you can trust: given a stable ID and a seed, the hash always lands the same user in the same bucket, and that bucket is statistically independent of everything about the user. That's real, and it's necessary. But a bucket is just a number sitting in a computation. It becomes an experiment only when the user's actual, lived experience changes to match that number, when the treatment code path actually runs, the new button actually renders, the new algorithm actually ranks their feed, and when a system somewhere writes down, reliably, "this specific user, at this specific moment, was exposed to this specific variation." Skip either half of that and you're back to comparing groups that were fairly assigned but never actually differed, or comparing populations that differ for reasons that have nothing to do with your treatment.

Assignment is the coin flip: which universe was this user supposed to land in. Exposure is the fact on the ground: did this user's experience actually change as a result. The two are not the same event, and treating them as interchangeable is one of the most common, most invisible ways a technically correct experiment produces a wrong answer. A user can be assigned treatment and never see it, a slow network, a code path that bails out early, a cache serving last week's page. A user can see something that looks like treatment without ever having been assigned it, a bug that renders the new UI to everyone regardless of bucket. And even when exposure happens correctly and instantaneously, the event that records it can be lost, duplicated, misattributed, or delayed, which corrupts the analysis just as thoroughly as a bad hash would, but through an entirely different failure mode that Rung 2's audit never touches.

The rest of this lesson is about the machinery between "the hash says treatment" and "the analysis counts this row correctly", where it lives, where it breaks, and what a defect at each stage does to the number you eventually read.

What's actually happening.

Why analyzing assignment instead of exposure dilutes a real effect.

Start with the mechanism, because the consequence is counterintuitive if you haven't seen it before. Suppose the treatment, a redesigned checkout button, genuinely increases conversion by ten percentage points among users who actually saw it. Now suppose that due to a slow loading script, only 60% of users assigned to treatment actually had the new button render before they either converted or left; the other 40% saw the old button, indistinguishable from a pure control group user, despite being bucketed as treatment.

If you analyze by assignment, "everyone the hash put in the treatment bucket" versus "everyone the hash put in the control bucket", your treatment group is now a blend: 60% of it experienced a real ten point lift, and 40% of it experienced nothing at all, behaving exactly like control. Averaged together, the measured effect shrinks to roughly six points, not ten. The true effect didn't get smaller. Your measurement of it got diluted by mixing in people who were never actually treated. This is sometimes called intent to treat dilution, and it is not a rounding error, in a real product, exposure rates well below 100% are common, and the gap between "the effect on people who were exposed" and "the effect you'd measure across everyone assigned" can be the difference between a change that clears its bar and one that gets shelved as "no effect," when the honest description is "no effect on the 40% who never saw it, and we don't actually know the effect on the 60% who did because we averaged them together."

The fix sounds simple and is genuinely fiddly in practice: analyze by exposure, not by assignment. Count a user in the treatment group's metrics only once you have a recorded fact that they were actually exposed, the treatment code path actually executed for them, not merely that the hash function said it should. This requires a second event, separate from the assignment computation, logged at the moment the variation is actually delivered. Get this distinction blurred in either direction and the number you read at the end is not measuring what you think it's measuring: analyze by assignment when exposure was incomplete, and you understate a real effect; accidentally count someone as "exposed" who technically hit the code path but bailed before they could have been affected by it (an exposure logged on page load, for a change that only matters on checkout, say), and you can just as easily manufacture noise that looks like an effect where none exists.

Where the decision actually gets made: client side vs server side.

The dilution problem above is a symptom. The cause is where and how the "which variation does this user get" decision actually executes, because that decision point is exactly where a user can fall out of exposure without anyone noticing. There are two broad places this can happen, and the tradeoff between them is the single biggest architectural fork in this rung.

Client side decisioning means the hashing computation from Rung 2 runs in the user's browser or app, using code and configuration (a ruleset describing which experiments exist and how buckets map to variations) that was shipped down to the client. The appeal is real: no network round trip is needed to decide which variation to show, which matters for anything rendered above the fold or before the page is interactive. The cost is that the client first has to load, parse, and run that ruleset before it knows what to render, and during whatever time that takes, the client typically has to render something. That something is very often the default, control like experience, because you have to paint the page with whatever you know first. If the treatment variation then swaps in a moment later once the ruleset finishes evaluating, the user has now seen two different things in quick succession. This is the flicker problem, sometimes called a flash of original content, and it's not just a visual annoyance. If a user's very first frame is control and it silently jumps to treatment, that's a delivery defect at the level of the individual page load, and if the metric you care about is anything measured near that moment (does the user notice the new element, do they click within the first second), the flicker itself can be part of what you're accidentally measuring, layered on top of whatever the actual treatment does.

Server side decisioning means the hashing computation happens on a server, before any HTML is sent to the client, so the page the browser receives already reflects the correct variation on first paint, no flicker, because there was never a moment where the wrong thing was rendered first. The cost moves elsewhere: now every page render that needs a variation decision has to either make that decision as part of a request the server was already handling anyway (cheap, if the server was rendering the page regardless) or pay for an additional lookup, and any personalization or targeting logic that depends on server only data (things a client never sees, like internal account tiers) is naturally easier to fold in on the server than to ship down to a client that shouldn't have that data at all.

Neither approach is universally correct; they trade a flicker risk for a rendering architecture constraint, and plenty of real products end up using both in different parts of the same app, server side for anything above the fold on a server rendered page, client side for anything that only exists inside a client rendered app shell where there's no server render to hook into in the first place.

Mitigating flicker: bootstrapped payloads.

The client side flicker problem has a well known partial fix worth naming specifically, because it shows up in most real client side setups: a bootstrapped flag payload. Instead of the client fetching its ruleset over the network after the page has already started rendering, the server embeds the already evaluated ruleset (or, more narrowly, the already decided variation) directly into the initial page response, inline in the HTML, or in an early loading script tag the client reads before doing its own first render. The client's JavaScript still technically runs the hash and bucket logic, but it does so using data that arrived with the page rather than data it had to go fetch, which collapses the window during which the client doesn't yet know what to render down to something close to zero.

This is a genuine mitigation, not a complete cure. It requires the server to have known, at the moment it built the response, enough about the user (their stable ID, at minimum) to evaluate or fetch their bucket, which is itself a small server side computation stitched onto an otherwise client driven architecture. And it only helps for the very first render; if the client later re evaluates for any reason (a route change in a single page app, a stale cached payload getting refreshed), the same flicker risk resurfaces at that later moment unless the bootstrapped data is kept fresh across the app's lifetime, not just used once on load.

It's also worth naming, without overclaiming specifics, that the concrete client side path a given analytics or personalization vendor recommends changes over time as vendors deprecate older client libraries in favor of newer ones, Adobe, for instance, currently directs customers toward the Adobe Experience Platform Web SDK (shipped as alloy.js) as its client path, rather than the older at.js library that used to be the standard recommendation. The specific library name matters far less than the underlying lesson: whichever client side library you're using, check whether it supports a bootstrapped or server hinted payload mode, because that's the lever that controls how bad your flicker problem is, and vendors update their guidance on this more often than teams update their integration code.

Where exposure gets lost, duplicated, or misattributed after it happens.

Even when the variation renders correctly and instantly, no flicker, correct code path, the event that records the exposure has to survive its own trip through a pipeline before it reaches analysis, and each step of that trip is a place where the truth can get corrupted.

Ad blockers and privacy tooling are a large, structural source of lost events, and they are not evenly distributed across your population. A meaningful share of users run browser extensions or network level tools that block requests to known analytics and tracking endpoints. If your exposure or metric events are sent to a domain or via a script pattern those tools recognize, some fraction of real, genuinely exposed users simply never get logged at all, not because they weren't exposed, but because the record of their exposure was silently dropped somewhere between their browser and your event pipeline. This matters enormously for the composition of your data, because ad blocker usage correlates with things like technical sophistication, browser choice, and region, meaning the users who drop out of your dataset this way are not a random sample of your users, and their absence can quietly bias whichever metric depends on the events they would have sent.

Bots and automated traffic are the mirror problem: instead of losing real users, you gain fake ones. Search engine crawlers, uptime monitors, scraping tools, and outright abusive traffic can all trigger the same code paths a real user would, generating assignment and exposure events for entities that were never going to convert, click, or do anything a human would do, because they aren't a human. Left unfiltered, bot traffic doesn't necessarily bias the split ratio (it may hash into buckets evenly, same as anyone else), but it dilutes every metric that has a real user baseline behavior, because a bot's "conversion rate" is either zero or some artificial number that has nothing to do with your product.

Deduplication is the fix for the opposite failure: instead of an event never arriving, an event arrives more than once. Retries after a flaky network request, a client re firing an event on a page refresh, a queue redelivering a message it thinks failed, all of these can result in the same logical event (this user, this exposure, this moment) being recorded multiple times. If your pipeline counts raw event rows instead of deduplicated logical events, a user who happened to trigger three retried exposure events looks, in the data, like three separate exposed users, or like one user with three times the weight they should have. Deduplication requires each event to carry something that identifies it as the same logical occurrence, an idempotency key, or the combination of unit ID plus experiment plus a timestamp bucketed finely enough to catch true duplicates but not so finely that it fails to catch a retry that landed a few hundred milliseconds later.

Ordering matters because events about the same user can arrive at your pipeline out of the order they actually happened in, especially across distributed collectors and queues. If an exposure event and a conversion event for the same user race each other and the pipeline processes the conversion first, naive logic that assumes "exposure always precedes anything we count toward the metric" can misattribute or drop the conversion, especially in real time or streaming analysis rather than batch analysis run well after the fact.

Identity stitching is the process of recognizing that two different looking event streams actually belong to the same underlying user, the same anonymous then logged in seam Rung 2 covered for assignment shows up again here, but now on the event logging side rather than the bucketing side. If exposure events logged while a user was anonymous use one ID and conversion events logged after they log in use a different ID, and nothing stitches those two IDs back together before analysis, you get a user whose exposure and outcome appear to belong to two separate, incomplete records instead of one complete one, which either drops that user from the analysis entirely or, worse, silently misattributes their behavior to the wrong bucket if the stitching logic gets it wrong rather than skipping it.

Clock skew is the quiet one. Events are frequently timestamped by the client that generated them, and client clocks are not guaranteed to be correct, a phone with a wrong system clock, a server in a different data center with a few seconds of drift, a queue that stamps arrival time instead of trusting the client's claimed time. When your pipeline needs to answer "did the exposure happen before the conversion," a few seconds or minutes of clock skew can flip that ordering for events that were actually correctly sequenced in reality, which is a particularly nasty failure because it doesn't look like an error, it just looks like a slightly wrong but plausible looking timestamp.

Every one of these is a plumbing defect, not a statistics defect. None of them will be caught by a p value or a confidence interval, because the machinery downstream of the event pipeline has no way of knowing an event was dropped, duplicated, orphaned, or misordered, it just sees whatever rows made it through, and computes an honest answer to a question that was quietly corrupted before the computation ever started. This is exactly why Rung 7's sample ratio mismatch check exists: it is often the first and only place these defects become visible, because a broken pipeline frequently drops or duplicates events unevenly across variations, and that shows up as a split that doesn't match what assignment intended, even though assignment itself was never the problem.

The workflow (copy this).

Run through these steps when setting up exposure logging for a new experiment, or auditing an existing one.

1. Write down, explicitly, what event counts as "exposed" for this experiment.
Not "assigned", exposed. Name the exact code path, render, or user visible change that has to occur before a user counts. If the treatment only matters at checkout, exposure should be logged at checkout, not on page load, even though assignment was computed on page load.

2. Confirm the exposure event is logged separately from the assignment computation, at the actual point of delivery.
Assignment (the hash result) and exposure (a fact that was logged) are two different things, and they need two different log lines, generated at two different moments. If your pipeline only has one event that fires the instant the hash runs, you have assignment logging, not exposure logging, and you will inherit the dilution problem described above.

3. Identify whether decisioning is client side, server side, or mixed, and check for flicker.
If client side, confirm whether a bootstrapped or server hinted payload is in use to minimize the flicker window, and manually watch a real page load (not just read the code) to see if a visible flip happens. If mixed, server side for some surfaces, client side for others, confirm the exposure event fires consistently across both, using the same definition of "exposed."

4. Check what fraction of assigned users are actually generating exposure events.
A large gap between assigned count and exposed count is itself informative, it tells you how much dilution risk exists if anyone downstream accidentally analyzes by assignment instead of exposure, and it can also be an early signal of a broken code path, a slow loading dependency, or a targeting rule that's silently excluding more traffic than intended.

5. Audit the event pipeline for the five corruption modes: loss, duplication, ordering, identity stitching, clock skew.
For each: is there a known rate of ad blocker or bot driven loss for this surface? Is deduplication logic in place, and what key does it dedupe on? Does the pipeline tolerate out of order arrival for events that need to be causally ordered? Is there a working anonymous to authenticated identity stitch, and does it apply to event logs the same way Rung 2's sticky bucketing applies to assignment? Are timestamps trusted from the client, or corrected/validated on arrival?

6. Decide, and document, which population every downstream metric is computed against.
State explicitly: "this metric is computed over exposed users, defined as " for every metric that will be reported. This becomes the reference a reviewer checks against when a result looks surprising, a shrunken effect is often just assignment based analysis wearing exposure based clothes.

Produce the artifact.

Fill this out for any experiment before trusting its metrics, or when auditing one that's already running.

Keep this next to the experiment's assignment design block from Rung 2. Together they are the two ground truth documents Rung 7's sample ratio mismatch check will be compared against when something looks wrong.

Pitfalls.

Pitfall 1: Analyzing by assignment because it's the easier query

The assignment event is often the first, simplest event in the pipeline, it's generated the moment the hash runs, and it's tempting to just query "everyone whose assignment event says treatment" because it's a smaller, cleaner dataset than the exposure logs. This silently reintroduces the dilution problem: any user who was assigned but never actually exposed gets counted as if the treatment had a chance to affect them, when it never did.

The tell: the query behind a reported metric filters on an assignment table or event, and nobody can point to a separate exposure event being joined in.

Fix: build every metric query against the exposure event, not the assignment event, and treat the assignment table as an input to computing the intended split (for Rung 7's SRM check) rather than as the population definition for outcome metrics.

Pitfall 2: Trusting a client side rollout with no bootstrapped payload and no flicker check

A team ships client side decisioning, assumes the ruleset loads "fast enough," and never actually watches a real page load with a slow network throttle. In reality a meaningful fraction of users see the default experience first and the treatment swap in a moment later, and for any metric measured near the top of the page or early in the session, that flicker is now part of what's being measured, tangled in with the real treatment effect.

The tell: nobody has manually watched the page load with network throttling turned on, and there is no bootstrapped or server hinted payload feeding the client's first render.

Fix: either move decisioning server side for anything above the fold, or implement a bootstrapped payload so the client's first paint already reflects the correct variation, and manually verify it with a throttled connection before trusting metrics measured near page load.

Pitfall 3: Ignoring bot and ad blocker driven data loss because "the numbers look fine"

A team assumes their pipeline captures every real exposure because the dashboard shows a plausible looking number of daily events, without checking what fraction of expected traffic is actually reaching the pipeline. Ad blocker loss and bot inflation can partially cancel each other out in the raw event count while still badly distorting the actual population being measured, losing real users on one side while gaining fake ones on the other.

The tell: nobody has compared event pipeline counts against an independent traffic source (like server access logs or a CDN's request count) to sanity check what fraction of real traffic is actually represented in the analytics data.

Fix: periodically reconcile event pipeline volume against an independent count of real requests, and maintain basic bot filtering (known crawler user agents, suspiciously inhuman request patterns) before events reach the metrics used for analysis.

Pitfall 4: No deduplication key, discovered only after a metric looks impossibly good

A retried network request or a client re firing an event on refresh causes some users' exposure and conversion events to be logged multiple times. Without a deduplication key, this doesn't just double count a metric evenly across control and treatment, if the retry behavior itself differs between variations (a slower treatment page might retry more), the double counting is uneven, and it manufactures a fake difference between groups that has nothing to do with the actual treatment.

The tell: a metric shows an effect implausibly larger than anything else the team has seen, and nobody can point to a deduplication key or logic in the event pipeline.

Fix: give every event a stable identity (an idempotency key, or unit ID + experiment + event type + a coarse time bucket) and dedupe on it before any metric is computed, not after.

Pitfall 5: Losing the anonymous to authenticated identity seam on the event side, even after fixing it on the assignment side

A team correctly implements sticky bucketing for assignment (Rung 2) but never applies the equivalent identity stitching to the event pipeline. A user's pre login exposure event and post login conversion event carry two different IDs that are never joined together, so the analysis either drops that user's conversion entirely (undercounting a real effect) or, if a looser join accidentally matches the wrong records, misattributes it.

The tell: assignment is sticky and consistent, but a spot check of a real anonymous to logged in user's event trail shows their exposure and conversion events under two different, unlinked IDs.

Fix: apply the same identity resolution used for sticky bucketing to the event logging pipeline, so a user's full event history, exposure through conversion, is joinable under one identity regardless of when they authenticated.

Terms used.
Assignment, the result of the hash based bucketing computation from Rung 2: which variation a unit is supposed to receive.
Exposure, the recorded fact that a unit's actual experience changed to match its assigned variation; a separate event from assignment, logged at the point of real delivery.
Intent to treat dilution, the shrinkage of a measured effect that occurs when a metric is computed against everyone assigned rather than everyone actually exposed, because the assigned but unexposed users behave like control and drag the average toward zero.
Client side decisioning, computing the assignment/exposure decision in the user's browser or app, using a ruleset shipped to the client; avoids a server round trip but risks a delay before the client knows what to render.
Server side decisioning, computing the decision on a server before sending the response, so the correct variation renders on first paint with no flicker, at the cost of the server needing to make or fetch that decision on every relevant request.
Flicker (flash of original content), a client side rendering defect where the default/control experience paints first and the treatment variation swaps in a moment later, because the ruleset hadn't finished loading before the first render.
Bootstrapped flag payload, an already evaluated ruleset or variation decision embedded directly into the initial page response, so the client's first render can reflect the correct variation without waiting on a separate network fetch.
Deduplication, removing multiple logged occurrences of what is actually one logical event (a single real exposure or conversion), using a stable key that identifies true duplicates.
Identity stitching, joining event records generated under different identifiers (e.g., an anonymous ID and a post login user ID) so they are recognized as belonging to the same underlying user for analysis.
Clock skew, inaccuracy or drift in event timestamps (often client generated) that can make correctly ordered events appear out of order to the analysis pipeline, especially when determining whether exposure preceded an outcome.

Going deeper.

Read:
Whatever documentation your analytics or experimentation platform provides specifically on exposure logging versus assignment logging, many platforms conflate these in their quick start guides and only distinguish them in more advanced documentation, so look specifically for guidance on "exposure events" or "qualifying events" as a concept separate from bucketing.
Your client side SDK's documentation on bootstrapping or server hinted rendering, if you use client side decisioning anywhere in your stack, this is the single highest leverage fix for flicker, and it's frequently under documented relative to how important it is.
Any internal or vendor documentation on bot filtering and known ad blocker impact for your specific analytics setup, since these loss rates vary enormously by product, audience, and region and are not something you can reason about from first principles alone.

Practice:

Pick a real feature in a product you use or build, and answer on paper: what is the exact moment exposure would need to be logged for an experiment on this feature, and is that moment the same as, or different from, the moment assignment would be computed? Then open your browser's network throttling tools on a real client rendered page you have access to, set it to a slow connection, and watch a full page load, do you see any visible flip between a default state and a final state? If you don't have a real client side experiment to inspect, sketch the five corruption modes (loss, duplication, ordering, identity stitching, clock skew) against your own product's actual event pipeline and mark which ones you genuinely know are handled versus which ones you're merely assuming are fine.

Bridge to Rung 4:

Exposure answers "did the right population actually get measured." It says nothing about what you're measuring them on. A perfectly exposed, perfectly instrumented population is still meaningless if the metric attached to it doesn't reflect what you actually care about, a proxy that moves for the wrong reasons, a metric with no guardrail watching for collateral damage, or no pre agreed definition of "better" at all. Rung 4 picks up exactly there: now that you can trust who is in the data, it asks what you're allowed to conclude from what they did.


Part 8. Metrics Oec And Guardrails.

Metrics, OEC & Guardrails.
Choosing what better means before launch: the OEC, primary/secondary/guardrail tiers, ratio metrics, and proxy metric traps.

Tier: Intermediate Lesson handle: Write a metrics spec for a real or hypothetical experiment: one OEC with its exact numerator/denominator, 2 4 secondary metrics, at least three guardrails with their non degradation thresholds, and a pre registered decision rule that names the exact ship/kill/inconclusive outcomes before any data exists.

Intuition.

Picture a track meet with no finish line painted on the track. The runners take off, sprint, and after ninety seconds someone in the stands shouts "okay, that one looked fastest, they win." Nobody agreed in advance what winning meant, fastest at the ninety second mark? First to a specific distance? Best average pace? Whoever shouted first got to retroactively define the race, and unsurprisingly they shouted for the runner they liked.

This is what running an experiment without a pre agreed metric looks like, and it happens constantly, dressed up in dashboards and confidence intervals so it feels rigorous. The team ships a redesigned checkout flow, watches five different numbers move in five different directions over the following two weeks, and then someone picks the number that went the "right" way and writes "checkout conversion improved" in the launch email. Three other numbers went the wrong way. Nobody mentions them, not out of dishonesty exactly, but because nobody agreed beforehand which number was the judge.

The fix is almost insultingly simple to state and surprisingly hard to do in practice: before you launch, write down the one number that decides whether this ships, the handful of numbers you'll look at for context, and the numbers that are allowed to veto a win no matter how good it looks. Then you commit to reading it that way, even when the actual result disappoints you. This lesson is about doing that well, picking a measure that reflects your actual goal instead of something easy to move, defining exactly how it's computed, and deciding in advance what a win, a loss, and a shrug all look like.

What's actually happening.

The OEC: one number the ship decision hangs on.

The Overall Evaluation Criterion (OEC) is the single, pre registered metric that the shipping decision is bound to. Not "the metrics that matter", the metric, singular, chosen before the experiment runs. This term and the discipline behind it come from the practitioner literature on controlled experimentation (Kohavi, Tang & Xu, Trustworthy Online Controlled Experiments, Cambridge University Press, 2020), where it names exactly this idea: the operational definition of what "better" means for this specific test, translated into something you can compute from logged data.

The OEC is not the same thing as your company's north star metric or its long term mission. A company's north star might be "long term customer value." But you cannot compute long term customer value from a two week experiment, the horizon is too long, and the noise is too high. The OEC is a short run, computable proxy that you have deliberately chosen because you believe, based on your understanding of the business, that moving it in the observed direction is causally linked to moving the thing you actually care about. Picking the OEC is itself a judgment call, made by someone who understands both the product and the tradeoffs, and it should be written down with its exact definition before a single user is bucketed.

Why does the order matter, why must the OEC be fixed before you see data? Because choosing a metric after seeing results is a fundamentally different, and invalid, activity. If you look at ten metrics after the experiment closes and pick whichever one happened to move favorably, you have not run a controlled experiment, you have run a multiple comparisons lottery and then reported only the winning ticket. The statistical guarantees (the confidence level, the p value's meaning) are calculated under the assumption that you decided what you were testing before you looked. Break that assumption and the number on the dashboard stops meaning what it appears to mean, even though nothing about the math looks different. This is the same failure mode covered from the multiple comparisons angle later in this ladder, but it starts here, at the point where the metric itself gets chosen.

A useful discipline: write the OEC's exact SQL shaped definition, the event, the filter, the aggregation, the time window, in a document, timestamp it, and treat that document as frozen the moment traffic starts flowing. If someone proposes a "better" metric mid experiment, the answer is "note it for the next experiment," not "let's switch."

The three tiers: what each one is allowed to veto.

Real experiments track more than one number, but not every number carries the same authority. It helps to think of metrics in three tiers, each with a different power over the final decision.

Primary / OEC. The one metric the ship decision is bound to. If it wins by a real, well powered margin and nothing else vetoes, you ship. If it's flat or loses, you generally don't, regardless of what secondary metrics did.

Secondary / supporting metrics. A small set (typically two to five) of additional numbers you look at to understand why the primary moved, to catch effects on adjacent behavior, or to build a narrative for the launch report. Secondary metrics inform interpretation and future hypotheses. They do not, on their own, override the primary metric's verdict. If checkout conversion (primary) is flat but time on page (secondary) went up, that's an interesting fact about user behavior, it is not a reason to ship.

Guardrails. Metrics that must not get meaningfully worse, no matter how well the primary metric does. Guardrails represent things the organization has already decided it will not trade away for a marginal win on the primary metric: page load latency, server error rate, app crash rate, unsubscribe or opt out rate, revenue or gross margin, and support ticket or complaint volume are the recurring examples across most product organizations. A guardrail failure is a veto. It does not matter if the OEC improved by ten percent, if crash rate doubled, you do not ship, or you ship only after fixing the crash, and the launch decision waits.

The tiering exists because it encodes something true about organizations: not all costs are worth a given benefit. A five percent lift in signups is not worth a doubling of page load time, even if nobody articulated that tradeoff explicitly during planning. Guardrails make the tradeoff explicit and, crucially, they make it before anyone has a stake in the outcome, nobody is emotionally invested in a guardrail threshold the way they might become invested in "my redesign worked."

Proxy metrics diverge from the goal.

Almost every metric you can measure in a two week experiment is a proxy, a stand in for something you actually care about but cannot measure that quickly. "Clicked the upgrade button" is a proxy for "found more value in the product." "Time on page" is a proxy for "engaged with the content." "Opened the app" is a proxy for "the app is useful to them." Proxies are necessary because the real target, retention, lifetime value, genuine satisfaction, takes months to observe and is contaminated by a thousand things outside the experiment.

The trap is that a proxy can move in the "right" direction while the actual thing it's supposed to represent moves the wrong way, because the treatment introduces a mechanism that satisfies the proxy without satisfying the goal. A classic version: you make an error message more alarming and harder to dismiss. Clicks on the "get help" link go up, great, more engagement! But the real story is that the confusing new error is producing more errors that need help, not that people are more engaged with support. Another familiar shape: a homepage redesign adds more visible links and increases page views per session. Page views went up; so did rage clicking, because navigation actually got worse and users are hunting for the thing they used to find in one click. The proxy moved. The goal moved the opposite way. The mechanism connecting them was not "better product," it was "more friction," and friction happens to also generate more clicks.

The way to catch this is not a statistical technique, it's a discipline of asking, for every candidate metric, "what mechanism would make this go up without the underlying goal getting better?" If you can think of a plausible mechanism, that metric is at risk of being a false proxy, and you need either a better metric or a guardrail that would catch the failure mode (e.g., pairing "clicked get help" with "resolved without a second contact").

The gap between the dotted "assumed to track" arrow and the bold "actually diverges" arrow is exactly where bad ship decisions come from. The only defenses are: prefer metrics closer to the real goal even when they're noisier, keep a guardrail on the thing the proxy could be gaming, and, where feasible, validate periodically that the proxy and the goal move together in normal (non experimental) data, so you have some evidence the correlation is real rather than assumed.

Per user versus ratio metrics: the denominator changes the answer.

Metrics come in a few structural shapes, and the shape you pick changes what the number means, sometimes dramatically.

A per user metric (also called a summary metric) aggregates one value per randomization unit, typically per user, and then compares the distribution of that value between treatment and control. "Average revenue per user," "did this user convert at least once (yes/no)," "sessions per user during the experiment window" are all per user metrics. The denominator is fixed: every bucketed user contributes exactly one data point, whether they used the product once or fifty times.

A ratio metric divides one aggregate quantity by another, where the denominator is not one per user, it's a count that itself depends on user behavior. "Click through rate" (clicks divided by impressions) is the textbook example: the denominator (impressions) is something users generate by using the product, and the treatment can change how many impressions a user gets before you ever measure whether they clicked.

This distinction matters because the denominator choice can flip the story. Say a change makes search results more relevant, so users search less because they find what they want faster. If you measure "click through rate per search" (clicks / searches), and each remaining search is more likely to succeed, the ratio can go up even though total value delivered, successful searches per user, could be flat or the total number of successful outcomes could even be down, because there are fewer searches happening at all. The ratio metric is answering "given that a search happened, how good was it?" The per user metric is answering "how much value did this user get, period?" Both are legitimate questions, but they are different questions, and reporting the ratio's answer as though it settled the per user question is a quiet way to make a result look better than it is.

The practical rule: decide the denominator by asking what population you actually want to make a claim about. If you want to say "this changed the value each bucketed user received," use a per user metric with a fixed denominator (one row per user, defaulting to zero for users who never triggered the numerator event, do not silently drop non participating users from the denominator, or you've turned a per user metric into a ratio metric by accident). If you specifically want to understand conditional behavior, "of the searches that happened, how many succeeded", a ratio metric is the right tool, but it needs to be paired with a metric that tracks the denominator's own volume, so a shrinking denominator doesn't get read as an unqualified win.

Metric sensitivity: could this metric plausibly move enough to detect?.

A metric can be perfectly well defined, perfectly aligned with the goal, and still be the wrong choice for a given experiment if it has no realistic chance of showing a detectable effect in the traffic and time you actually have. This is the concept of sensitivity: whether a metric's typical variance and baseline rate make it plausible that a treatment effect of a realistic size will actually be visible above the noise, given your sample size.

A metric with low sensitivity in practice is often one of these: an outcome so rare that even a meaningful relative change produces only a handful of extra events over the experiment's duration (e.g., "made a purchase" for a product with a 0.3% weekly purchase rate and a two week test); a metric with extremely high variance across users, where a few outliers dominate the average and swamp any real signal (raw revenue per user is notorious for this, one large order can move the average more than the entire treatment effect); or a long horizon behavior (30 day retention) measured inside a window too short for it to have fully happened yet.

This isn't a statistics lesson (that's covered on power and sample size later in this ladder), but the metrics selection step needs to anticipate it: don't build your OEC around a metric you already suspect can't move detectably in the traffic and time you're going to get. If the metric that best represents your actual goal is also one that's realistically too rare or too noisy to move in a two week test at your traffic level, you have a real choice to make, run longer, choose a closer, higher volume proxy and accept its proxy risk, or accept that this experiment can only answer a narrower question than you'd like. Deciding that up front is better than discovering it after the test comes back statistically flat and debating whether "flat" means "no effect" or "underpowered to see it."

The workflow (copy this).

Run this before an experiment launches, ideally as part of the same design conversation where you're deciding on randomization unit and sample size, not after.

Step 1: Write the one sentence goal, in business language, that this experiment is meant to serve.

Not the metric, the goal. "Make more users successfully complete their first order." "Reduce the number of support contacts caused by confusing settings." If you cannot state this without reaching for a metric name, you're not ready for step 2.

Step 2: Propose 2 4 candidate OEC metrics, and for each one, name the mechanism by which the treatment could move it without moving the actual goal.

This is the proxy metric stress test from above. For each candidate, ask "how could a bad change make this go up?" If you can't think of a plausible failure mechanism, that candidate is a stronger choice. If every candidate has an obvious gaming mechanism, look for a metric closer to the real goal, or plan a guardrail specifically aimed at the failure mode you identified.

Step 3: Pick one OEC and write its exact definition.

State the triggering event, any filters (which users, which platforms, which date range relative to exposure), the aggregation (sum, mean, binary any or none), and whether it's a per user or ratio metric, and if ratio, name both numerator and denominator explicitly. Write this in a form specific enough that two different analysts querying the same raw event data would compute the identical number.

Step 4: List 2 4 secondary metrics and state, for each, what question it answers if the OEC comes back ambiguous.

Secondary metrics earn their place by adding interpretive value, not just by being "also interesting." If a secondary metric wouldn't change what you'd write in the launch report, cut it, every extra metric you look at is an extra chance for noise to look like signal (this compounds with the peeking and multiplicity concerns covered later in this ladder).

Step 5: List at least three guardrails with explicit non degradation thresholds.

Don't write "latency should stay okay", write "p95 page load time must not increase by more than X ms (or Y%) versus control." Cover at minimum: a technical health signal (latency, error rate, or crash rate), a monetization or cost signal (revenue, margin, or infra cost if relevant), and a user trust signal (unsubscribe rate, opt out rate, complaint or support contact volume, uninstall rate, whichever applies to your product). If your product genuinely has no plausible risk on one of these axes, say so explicitly rather than silently omitting it, an omitted guardrail should be a decision, not an oversight.

Step 6: For any ratio metric on the list (OEC, secondary, or guardrail), pair it with a volume metric for its own denominator.

If click through rate is anywhere in your metric set, also track raw click count or raw impression count, so a shrinking denominator can't be mistaken for an unqualified win.

Step 7: Sanity check sensitivity before committing.

For the OEC specifically, ask: given our expected traffic and planned duration, and the baseline rate/variance of this metric in our existing data, is it plausible we could detect an effect size we'd actually consider meaningful? If the honest answer is "probably not," go back to step 3, either extend the duration, choose a higher volume metric, or explicitly scope this experiment to answer a narrower question.

Step 8: Write the decision rule, what result ships, what kills, what is inconclusive, before launch.

This is the artifact below. Get it reviewed by someone who was not involved in designing the treatment, specifically so they can catch cases where the rule has been quietly shaped to favor a particular outcome.

Step 9: Freeze it.

Timestamp the document. If someone proposes a change to the OEC or the decision rule after traffic starts flowing, that is a new experiment design decision, not an edit, document why, and be honest in the writeup that the original plan changed mid flight.

Produce the artifact.

Worked example: onboarding checklist redesign.

Goal (step 1): Get more new users to complete the actions that make the product useful to them in their first week, so they're more likely to still be around in a month.

Candidate OEC metrics and their gaming mechanisms (step 2):

Chosen OEC (step 3): Completed first key action within 7 days of signup (binary, per user: 1 if the user created at least one project with at least one saved item within 7 days of account creation, 0 otherwise; denominator is every user bucketed into the experiment, including those with zero sessions).

Secondary metrics (step 4):
Number of onboarding steps completed (diagnoses which step in the flow is driving the OEC change).
Time from signup to first key action, among those who completed it (diagnoses whether the flow is faster, not just more completed).
Day 7 return rate (early read on whether the effect might persist past the completion event itself).

Guardrails (step 5):
p95 page load time on the onboarding flow: must not increase by more than 150ms vs. control.
Error rate on the project creation endpoint: must not increase by more than 0.5 percentage points vs. control.
Support contacts tagged "confused about onboarding" per 1,000 new signups: must not increase vs. control.
Account deletion within 7 days of signup: must not increase vs. control (catches a treatment that pressures people into an action they resent).

Ratio metric pairing (step 6): Not applicable, the chosen OEC and all listed metrics are per user with a fixed denominator (every bucketed user).

Sensitivity check (step 7): Current baseline 7 day key action completion rate is 22%. At current signup volume ( 4,000/week), a two week test gives enough power to detect a relative lift of roughly 8 10% at conventional power/significance settings (per the sizing done in the L05 workflow), judged sufficient, since the team would not consider a smaller lift worth the engineering cost of this redesign anyway.

Decision rule (step 8):
Ship if the OEC shows a statistically significant improvement at the pre agreed significance threshold, the confidence interval's lower bound represents a lift the team has already agreed is worth the added onboarding complexity, and all four guardrails hold within their stated thresholds.
Kill (revert, do not ship as is) if the OEC shows a statistically significant decrease, or if any guardrail is breached regardless of how the OEC performed.
Inconclusive, do not ship, consider extending or redesigning if the OEC result is not statistically significant and the confidence interval is wide enough to include effects the team would consider meaningful in either direction. This is explicitly not treated as "no effect", it's treated as "the test didn't tell us enough," which is a different, weaker claim.

Blank template.

Pitfalls.

Pitfall 1: Choosing the OEC after peeking at early results.

Symptom: The metrics spec gets written "for the record" days after the experiment has already been running, and it suspiciously matches whichever metric is currently trending favorably.

Fix: Freeze the spec and timestamp it before traffic starts. If you genuinely didn't write one before launch, be honest that any metric chosen now is exploratory and cannot license a ship decision on its own, you'd need to re run with the metric fixed in advance to make a valid claim.

Pitfall 2: Treating a secondary metric's win as license to ship on a flat primary.

Symptom: The OEC didn't move, but a secondary metric did, and the launch narrative quietly promotes the secondary metric to the role the OEC was supposed to play.

Fix: Hold the tier boundaries. A secondary metric's job is interpretation, not veto power or promotion power. If the team genuinely believes the secondary metric should have been the OEC, that's a lesson for the next experiment's design, not a reason to retroactively re grade this one.

Pitfall 3: A guardrail with no threshold, or a threshold nobody would actually enforce.

Symptom: "Guardrail: latency should not get worse." No number. Or a number so loose ("must not 10x") that it would never actually block a launch.

Fix: Apply the same threshold discipline you'd apply to any requirement, put a specific, defensible number on it, sourced from an actual tolerance (a latency SLA, a support team capacity limit, a margin floor), and ask whether the team would truly hold the line if that threshold were crossed. If not, it's not a guardrail, it's an aspiration, label it as a secondary metric instead.

Pitfall 4: Building the OEC around a metric that's structurally a false proxy.

Symptom: Clicks, page views, or "engagement" time chosen as the OEC for a change whose real goal is user value, without asking what mechanism could inflate the proxy while value drops.

Fix: Run the step 2 stress test explicitly. If you cannot name a plausible failure mechanism for your top candidate, you've earned some confidence in it. If every candidate has an easy failure mechanism, pair the closest proxy with a guardrail that specifically targets the failure mode you identified (e.g., pair "help link clicks" with "contacts resolved without escalation").

Pitfall 5: Confusing a ratio metric's denominator shift for a real win.

Symptom: Click through rate improved, and the launch report says engagement went up, without checking whether the number of opportunities to click (the denominator) also changed.

Fix: Whenever a ratio metric appears anywhere in the spec, always pair it with the raw denominator's own volume metric, and read both together. A rising ratio next to a falling denominator is often bad news dressed as good news.

Pitfall 6: Silently dropping non participating users from a per user metric.

Symptom: "Conversion rate" is computed only among users who "engaged," quietly shrinking the denominator to people who were already more likely to convert, and inflating the number.

Fix: A true per user metric's denominator is every unit that was randomized into the experiment, full stop, including users who never opened the app again. If you find yourself filtering the denominator by any behavior that happened after assignment, you've turned it into a ratio metric (or worse, introduced selection bias), and you need to either fix the denominator or relabel and re justify the metric as intentionally conditional.

Pitfall 7: Picking an OEC that cannot plausibly move in the traffic and time available.

Symptom: The experiment closes "not significant," and the team spends a meeting arguing about whether that means the treatment didn't work or the test never had a chance to see it.

Fix: Do the sensitivity check at design time (step 7), before this argument can happen. If a metric can't plausibly show a meaningful effect at your traffic and duration, that's information you want before you launch, not after, either change the metric, extend the test, or explicitly scope the experiment's claim to something narrower it actually can answer.

Pitfall 8: Too many secondary metrics, each one a chance for noise.

Symptom: The dashboard has fifteen metrics, and after the experiment closes, three of them happened to cross a significance threshold by chance, and those three get written up as findings.

Fix: Keep secondary metrics to the few that genuinely change the interpretation. Every extra metric examined is an extra opportunity for a false positive, and this compounds with the peeking and multiple comparisons risks covered later in this ladder, the fix there (correction methods, pre registration) works far better on a short, deliberate list than on an exploratory pile.

Terms used.
OEC (Overall Evaluation Criterion): The single, pre registered metric the ship decision is bound to for a given experiment. A short run, computable proxy for the real business goal, chosen and frozen before launch.
Primary metric: Another name for the OEC, the metric with authority over the ship/kill decision.
Secondary / supporting metric: A metric tracked for interpretation and context. Informs the narrative around a result but does not override the primary metric's verdict.
Guardrail metric: A metric that must not degrade beyond a stated threshold, regardless of how well the primary metric performs. A guardrail breach vetoes a launch even when the OEC wins.
Proxy metric: A measurable stand in for a goal that cannot be directly or quickly measured. All short run experiment metrics are proxies to some degree; the risk is a proxy that can be satisfied by a mechanism other than the intended one.
Per user (summary) metric: A metric with a fixed one row per randomized user denominator, aggregating a value (sum, mean, or binary) across every user in the experiment, including those with zero relevant activity.
Ratio metric: A metric computed as one aggregate divided by another, where the denominator is itself a count that depends on user behavior (e.g., clicks / impressions). Should always be paired with a metric tracking the denominator's own volume.
Metric sensitivity: Whether a metric's baseline rate and variance make it plausible that a realistic treatment effect would be detectable given the available traffic and test duration.
Decision rule: The pre registered statement of exactly what result ships, what kills, and what counts as inconclusive, written and frozen before the experiment launches.
Twyman's law: Any figure that looks particularly interesting or surprising is usually wrong, a reflex worth applying to any metric result that seems too good, especially one chosen after the fact.

Going deeper.

Practice: Take a metric your team currently reports as a headline number, engagement, activation rate, whatever gets put in a slide. Run the step 2 stress test on it: name a plausible mechanism by which a genuinely bad product change could make that number go up anyway. If you can name one easily, that number is carrying more weight in decisions than its proxy quality deserves.

Read: Kohavi, Tang & Xu, Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing (Cambridge University Press, 2020) is the source for the OEC concept and treats metric selection as a first class design problem, not an afterthought, the chapters on metrics and on organizational practices around them are directly relevant here.

Next: L05, Power, MDE & Sample Size. Once the metric is fixed, the natural next question is whether you can even collect enough data to see an effect worth caring about, that's where the sensitivity check from this lesson gets turned into an actual number of users and days.


Part 9. Power Mde And Sample Size.

Power, MDE & Sample Size.
Sizing a test before launch: variance, power, minimum detectable effect, duration, and CUPED as a way to buy power without buying traffic.

Tier: Intermediate
Lesson handle: Given a real baseline rate, real traffic volume, and a claimed effect size, produce a sizing worksheet, required sample size, power, minimum detectable effect, and calendar duration, and a one line verdict: launch, shrink the ask, or refuse.

Intuition.

Picture a metal detector on a beach. Its job is to tell you whether there's a coin buried in the sand ahead of you. Two things determine whether it can do that job: how strong a signal the coin gives off, and how much interference the detector has to work through, mineralized sand, nearby power lines, a phone in your pocket.

A cheap detector swept quickly over a small patch of sand, in ground full of interference, will miss a real coin most of the time. It isn't broken, it's underpowered for the conditions. It will also, from time to time, beep at nothing: a fragment of foil, a patch of iron rich sand, plain electrical noise it can't distinguish from a coin. Worse than the misses, the false beeps are the trap: a hobbyist who trusts every beep will dig two hundred holes and find four coins and sixty bottle caps, and worse, will start believing patterns in where the bottle caps cluster.

Statistical power is exactly this: the probability your test correctly detects a real effect of a given size, if that effect is really there. An underpowered A/B test is the underpowered detector. It sweeps too little traffic, for too short a time, over a metric too noisy to hear a whisper of a true signal, and when it comes back with "no significant difference," that result tells you almost nothing, because the test was never capable of finding the difference even if it existed. Worse, when it does occasionally flash a "significant win," you cannot trust it, because underpowered tests inflate the winner's curse: among the subset of underpowered tests that do cross the significance threshold, a disproportionate share are noise that got lucky, and the ones that are real effects have their sizes wildly overestimated. An underpowered test that says "no effect" wastes the traffic and teaches you nothing. An underpowered test that says "we won" teaches you something false and confident. Both are worse than not running the test at all, because a null result should mean "we looked carefully and found nothing," and instead it means "we didn't look hard enough to know."

This is why sizing happens before you launch, not after you're staring at a chart wondering if the bump is real. You decide, in advance: how big an effect matters to us? How much traffic and time can we actually spend? Given those two numbers, can the test even succeed, or are we about to bury a coin in ground our detector cannot possibly hear through? If the honest answer is "this cannot finish in a season, and we cannot make the ask smaller," the correct move is to refuse to run it, not to run it anyway and hope the beach gets quieter.

The rest of this lesson is the arithmetic of that beach: what determines how loud the ground noise is, what determines how faint the coin's signal can be before you give up, how to turn "we need this many detections" into "this many weekends," and, because traffic is expensive and finite, how to make the detector quieter without buying a bigger beach. That last part is CUPED, and it is the single highest leverage idea in this lesson.

What's actually happening.

Power, in one sentence and then unpacked.

Statistical power is the probability that a test correctly detects a real effect of a specified size, given the test's sample size and the metric's variance. Conventionally you design for 80% power (sometimes 90% for a decision that's expensive to get wrong), meaning: if the true effect is exactly the size you designed around, you have an 80% chance the test will come back significant, and a 20% chance it will come back null even though the effect is real. That 20% is not a rounding error, it is a designed in miss rate you accepted at the planning stage in exchange for a smaller, cheaper test.

Power lives alongside two other numbers that are easy to conflate, so it's worth pinning all three down together:
Significance level (α), conventionally 0.05: the rate at which you'll call a result significant when there is actually no effect, a false positive, a false alarm.
Power (1 − β), conventionally 0.80: the rate at which you'll correctly call a result significant when there is a real effect of the size you designed around, the true positive rate.
β itself, conventionally 0.20: the miss rate, the rate at which a real effect of that size slips past you as a null result.

These three numbers, plus the metric's baseline value and variance, plus your sample size, are all linked by one equation. Fix any four and the fifth is determined. Sizing a test is choosing which four you're willing to commit to and solving for the one you need, almost always, you fix α, power, baseline, and variance, and solve for sample size.

Why underpowered is worse than not testing.

An underpowered test doesn't fail safely. It fails in a way that looks like information but isn't.

If the test comes back non significant, the honest interpretation of an underpowered test is "we don't know", but the number sitting on the dashboard doesn't say "we don't know," it says "no effect," and those two statements get treated as the same thing by whoever reads the readout next. A genuinely valuable change gets shelved because the test that was sized to detect only large effects was, unsurprisingly, unable to detect the moderate one that was actually there. The team learns the wrong lesson, "that idea didn't work", when the true lesson was "we never gave the idea a fair hearing."

If the test comes back significant, the underpowered case is arguably worse. Statistical power and the reliability of a significant result are linked: a test with low power that does cross the significance threshold is disproportionately likely to be a lucky fluctuation of noise rather than a real effect, and even when the effect is real, low power systematically overestimates its magnitude, this is sometimes called the winner's curse or effect size inflation. Teams that ship on underpowered "wins" build a track record of effects that mysteriously shrink or vanish when re tested at proper scale, and lose trust in experimentation generally, for the wrong reason, the method wasn't broken, the sizing was.

Either way, real traffic was diverted into a treatment arm, real engineering time was spent building and monitoring it, and the organization walks away with an answer it cannot trust in either direction. That is strictly worse than the honest alternative, refusing to run the test, or running a larger/longer one that can actually answer the question, because "we didn't test it" at least doesn't masquerade as knowledge.

The levers of the minimum detectable effect.

The minimum detectable effect (MDE) is the smallest true effect size your test is capable of reliably detecting, given its power and sample size, the faintest signal your detector can hear through the ground noise. Five things move it, and it helps to think of them as levers you can push in either direction, with real costs attached to each direction.

Baseline rate. For a proportion metric (conversion rate, click through rate), the variance of the metric is a function of the baseline itself, for a rate near 0.5, variance is near its maximum; for a rate near 0 or near 1, variance shrinks. A metric converting at 50% needs a smaller relative sample to detect the same relative lift than one converting at 2%, holding everything else constant. This is why a checkout completion test (often a large baseline rate) and a "click this rarely seen upsell banner" test (a tiny baseline rate) behave completely differently in required sample size, even at the same traffic volume, the rare event test needs dramatically more units to reach the same power.

Metric variance. Beyond what the baseline rate implies for a proportion, metrics that are continuous or heavy tailed (revenue per user, session duration, items per cart) can have enormous variance driven by a small number of extreme values, a handful of very large orders swamp the signal from thousands of ordinary ones. Higher variance directly enlarges the required sample size for a given MDE; it is, alongside baseline rate, the primary reason revenue per user tests are notoriously hard to power without a huge amount of traffic or without variance reduction techniques (covered below).

Sample size. More units narrows your MDE, you can detect smaller effects, but at a direct cost: more users diverted into a treatment arm, for longer, is exposure risk if the treatment turns out to be bad, and it's opportunity cost against every other experiment competing for the same traffic pool. Sample size and MDE trade off directly: halving the MDE roughly quadruples the required sample size, because the required N formula scales with the inverse square of the effect size. This is the single most important piece of arithmetic intuition in this lesson, small effects are disproportionately expensive to detect reliably.

Duration. Sample size translates into calendar time only through the traffic you actually have. A test needing 200,000 units per arm on a page that sees 5,000 daily visitors runs for weeks; the same requirement on a page seeing 500,000 daily visitors runs for hours. Duration is also bounded from below for a separate reason, you generally want a test to run for at least one full business cycle (commonly at least one full week, ideally more) so that day of week effects don't bias the readout, independent of whatever the raw sample size math says.

Split ratio. The traffic split between control and treatment (50/50, 90/10, or otherwise) affects statistical efficiency. A 50/50 split is the most efficient use of a fixed total sample size for detecting a given effect, any deviation from 50/50 requires more total traffic to hit the same power, because the variance of the difference between two arms is minimized when the arms are equal in size. Unequal splits are still common and defensible for other reasons, limiting exposure to a risky treatment, running many treatment variants against one control, or protecting a metric that's expensive to degrade, but that choice should be made knowingly, understanding it costs statistical efficiency in exchange for those other goals.

Turning a required sample size into a calendar duration.

The sample size formula gives you a number of units per arm. That number is inert until you attach real traffic to it. The conversion is simple arithmetic, but it is the step most often skipped, and skipping it is how teams end up mid test with a launch date already promised and a test that mathematically cannot finish in time.

The workflow: take the required N per arm from your power calculation. Multiply by the number of arms to get total required units. Divide by your actual daily eligible traffic, not total site traffic, but the traffic that will actually pass through the specific surface being tested and qualify for randomization (see rung 3 on exposure for why this number is almost always smaller than people assume). That gives days required. Compare that to how long you're willing to let the test run, factoring in the business cycle minimum from above.

If the days required number is smaller than your patience and smaller than any hard deadline, the test is feasible, schedule it. If it's larger, you have exactly three honest options: run it longer than you'd like, accept a larger MDE (meaning you can only reliably detect a bigger effect than the one you originally cared about, which may or may not still be useful), or don't run it. There is a fourth, dishonest option, run it for the time you have and interpret whatever comes out, which is precisely how underpowered tests happen. Refusing to launch a test that cannot finish in the time available is not a failure of nerve; it is the correct application of the same discipline that makes the tests you do run trustworthy.

Variance reduction as the lever that buys power without more traffic.

Every lever discussed so far trades against traffic or time. There is one lever that doesn't: reduce the metric's variance directly, and the same sample size yields more power (equivalently, the same power requires less sample size), without touching how many users you expose or how long you wait.

The leading technique is CUPED, Controlled experiment Using Pre Experiment Data, from Deng, Xu, Kohavi & Walker, "Improving the Sensitivity of Online Controlled Experiments by Utilizing Pre Experiment Data" (WSDM 2013, pp. 123, 132). The idea: for each user, you already know something about their pre experiment behavior on the same metric, their revenue last month, their session count last week, their historical conversion rate, before the experiment ever starts. Much of the variance you observe during the experiment is just each user's ordinary, persistent variability, the fact that some users always spend more than others regardless of what you show them. CUPED uses that pre period value as a covariate and statistically adjusts the in experiment metric to strip out the portion of variance explained by pre existing differences between users, leaving a metric that isolates the treatment effect more cleanly. The original paper reported roughly 50% variance reduction on metrics at Bing, which, given the inverse square relationship between MDE and sample size, translates into needing dramatically less traffic (or being able to detect a dramatically smaller effect) for the same statistical power.

The mechanism only works because randomization already guarantees control and treatment start from the same distribution of pre period behavior, CUPED isn't correcting for imbalance, it's removing a source of noise that both arms share equally, so subtracting it out cannot introduce bias, only precision.

CUPED is no longer a research paper technique you have to implement from scratch. It is now a shipped platform feature on several major experimentation tools: GrowthBook runs CUPED as an org wide default on its Pro and Enterprise tiers, and on the Enterprise tier combines it with post stratification (referred to as CUPEDps) for a further precision gain; Amplitude Experiment lists CUPED among its built in statistical features. In practice this means the variance reduction decision is often a configuration toggle plus making sure the pre period covariate data is available to the platform, not a custom statistics implementation, but it is still worth understanding what the toggle is doing, because it changes what "the metric" means during analysis (an adjusted value, not the raw one), and because it depends on having clean, available pre period data for the population you're randomizing, which is not guaranteed for brand new users with no history.

Variance reduction is not a substitute for the other levers, you still need enough real traffic to run a valid test at all, and CUPED does nothing for a metric where no meaningful pre period data exists (a brand new signup flow, a metric that only exists for users who've never been observed before). But wherever pre period data exists, it is close to a free lunch: the same experiment, the same traffic, the same duration, more power, which is why it's worth checking, before accepting a test as infeasible, whether variance reduction alone closes the gap.

The pre launch sizing gate.

Put the pieces together and sizing a test becomes a small state machine every proposed test should pass through before it's allowed to launch.

The gate is deliberately unforgiving about one thing: there is no path from "doesn't fit" straight to "Launched" without either variance reduction, a larger accepted MDE, or a longer runway. The dishonest fourth option from the previous section, launch anyway and hope, is not a state in this machine, because it isn't a legitimate outcome of sizing; it's sizing being skipped.

The workflow (copy this).

Step 1: State the claimed effect size and why it matters. Before touching a calculator, write down the smallest lift that would be worth shipping, not the effect you hope for, the effect below which you genuinely wouldn't care. This becomes your target MDE. If nobody can state this number, that's a signal the test isn't ready to be sized yet, go back to rung 4 and pin down the OEC first.

Step 2: Pull the real baseline and real variance for the metric. Query historical data for the actual current value of the metric on the actual surface being tested, over a representative recent period (not a cherry picked good week). For a proportion metric, the baseline rate is enough to derive variance. For a continuous or ratio metric, pull the actual variance or standard deviation, don't assume a textbook shape.

Step 3: Choose α and power. Default to α = 0.05 and power = 0.80 unless the decision at stake justifies a stricter bar (90% power for a launch blocking decision; a tighter α for a change with irreversible cost).

Step 4: Compute required N per arm. Using the baseline, variance, target MDE, α, and power, compute the required sample size per arm. Use your experimentation platform's built in calculator where available, or a standard sample size formula for the metric type (proportion vs. continuous), this lesson does not fabricate a specific formula or tool name; use whichever your organization's platform documents for its metric type.

Step 5: Pull real eligible daily traffic and convert to duration. Not total site traffic, the actual volume that reaches the specific surface and qualifies for randomization. Divide total required units by daily eligible traffic per arm to get days required.

Step 6: Check duration against patience, deadline, and the business cycle minimum. If days required fits comfortably within an acceptable runway and covers at least one full business cycle, proceed to Step 8.

Step 7: If it doesn't fit, work the legitimate levers in order. First check whether variance reduction (CUPED, if pre period data exists for this metric and population) closes the gap. If not, check whether stakeholders will accept a larger MDE (a bigger minimum effect, meaning the test can only promise to catch bigger wins). If neither closes the gap and the deadline can't move, the test is infeasible as specified.

Step 8: Write the verdict. One line: Launch (with the sizing numbers attached), Shrink the ask (smaller surface, larger MDE, or narrower population, re sized), or Refuse (with the reason: cannot reach required N within the available runway even after variance reduction).

Produce the artifact.

A sizing worksheet, filled out before the test is scheduled, kept alongside the experiment's spec:

Pitfalls.

Pitfall 1: Sizing off an assumed baseline instead of the real one. Teams often plug in a round number baseline ("let's say 10% conversion") because pulling the real number takes an extra query. If the real baseline is meaningfully different, the whole sizing calculation is wrong before it starts, a metric converting at 3% behaves very differently than one at 10%. Always pull the real number from real recent data on the real surface.

Pitfall 2: Backing into the MDE from the traffic you have, instead of the effect you care about. This runs the workflow backwards: instead of asking "what effect matters, and can we detect it," teams ask "how much traffic do we have for two weeks, and what MDE does that imply", then quietly redefine "what matters" to match whatever the traffic can support. This produces a test that will always look feasible and is often powered only to detect effects so large they were never realistic to expect from the change being tested.

Pitfall 3: Using total site traffic instead of real eligible traffic in the duration calculation. The eligible population for a given experiment is almost always a fraction of total traffic, only users who reach the specific page, pass through the specific flow, or meet the specific eligibility criteria ever get randomized. Using the bigger, wrong denominator produces an optimistic duration estimate that the real traffic can't actually deliver, and the test runs far longer than planned or never reaches its required N.

Pitfall 4: Treating "no significant difference" as "we proved there's no effect" without checking the test was ever powered to see one. A null result from an underpowered test and a null result from a well powered test look identical on a dashboard, but license completely different conclusions. Before accepting a null result as meaningful, check what MDE the test was actually powered to detect and whether the change being tested was plausibly larger or smaller than that.

Pitfall 5: Skewing the split ratio for convenience without accounting for the efficiency cost. A 90/10 split "to limit risk" is a reasonable business decision, but it requires more total sample size to reach the same power as 50/50, teams that pick a skewed split and then plug the same total traffic estimate into a 50/50 sample size calculator will underestimate how long the test needs to run.

Pitfall 6: Reaching for CUPED on a metric or population with no real pre period data. Variance reduction techniques adjust based on a user's prior behavior on the same metric, a new signup funnel, a newly launched feature, or a population of first time users has no meaningful pre period value to adjust on. Applying CUPED here either does nothing useful or, if implemented carelessly, can distort the estimate. Confirm pre period data genuinely exists and is populated for the relevant users before counting on the variance reduction to close a feasibility gap.

Pitfall 7: Launching anyway when the honest sizing says refuse. The single most damaging pitfall in this lesson is procedural, not mathematical: doing the sizing work correctly, discovering the test cannot reach required power in the available time, and launching it anyway because the launch was already promised. This produces exactly the underpowered test failure mode described in the intuition section, a confident looking result that cannot be trusted in either direction, and it is far more common than any arithmetic error in the sizing itself.

Terms used.
Statistical power (1 − β), the probability a test correctly detects a real effect of a specified size, given its sample size and the metric's variance; conventionally targeted at 0.80 or 0.90.
Significance level (α), the false positive rate a test is designed to tolerate; conventionally 0.05.
β (beta), the miss rate; the probability a real effect of the designed for size fails to reach significance. β = 1 − power.
Minimum detectable effect (MDE), the smallest true effect size a test, at its planned sample size and power, is capable of reliably detecting.
Baseline rate, the current, real value of the metric being tested, pulled from actual recent data on the actual surface; determines variance for proportion metrics and anchors the whole sizing calculation.
Metric variance, the spread of a metric's values across units; higher variance (heavy tails, outliers, extreme values) enlarges the required sample size for a given MDE.
Split ratio, the proportion of traffic assigned to each arm; a 50/50 split is the most statistically efficient use of a fixed total sample size.
Winner's curse / effect size inflation, the tendency for underpowered tests that do reach significance to overestimate the true size of the effect, because only unusually large observed effects clear the bar at low power.
Business cycle minimum, the practice of running a test for at least one full recurring cycle (commonly at least a week) regardless of what raw sample size math implies, so day of week or similar cyclical effects don't bias the readout.
CUPED (Controlled experiment Using Pre Experiment Data), a variance reduction technique that uses each unit's pre experiment value on the same or a correlated metric as a covariate to statistically remove a portion of in experiment variance unrelated to the treatment, increasing power without increasing sample size. From Deng, Xu, Kohavi & Walker, WSDM 2013.
Post stratification, a variance reduction technique, sometimes combined with CUPED (as "CUPEDps"), that adjusts estimates using known population strata to further reduce variance.
Pre launch sizing gate, the practice of formally checking, before a test is scheduled, whether the required sample size is reachable in an acceptable calendar duration, and refusing or reshaping the test if it is not.

Going deeper.

The foundational text for the sample size and power arithmetic used throughout online experimentation, along with the vocabulary of OEC and Twyman's law referenced elsewhere in this guide, is Kohavi, Tang & Xu, Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing (Cambridge University Press, 2020). It's worth reading the sizing chapters directly rather than relying on secondhand summaries, the book works through the tradeoffs between MDE, power, and sample size with real numeric examples drawn from organizations running experiments at very large scale.

The CUPED paper itself, Deng, Xu, Kohavi & Walker, "Improving the Sensitivity of Online Controlled Experiments by Utilizing Pre Experiment Data," WSDM 2013, pp. 123, 132, is short, readable, and worth going to directly rather than trusting a paraphrase, especially the sections explaining why the adjustment cannot introduce bias given randomization.

Practically: pick one live or recently run experiment you have real data for. Pull its actual baseline, actual variance, and actual eligible daily traffic, and run the sizing workflow in this lesson against it as if you were deciding whether to launch it. Compare the required duration your worksheet produces against how long the test actually ran. If it ran shorter than your worksheet says it needed, that's a concrete, personal example of exactly the risk this lesson is about.

This lesson assumed you already know what metric you're sizing and why it's the right one, that decision is Metrics, OEC & Guardrails, one rung down. Once a test is sized and running, the next question is what its readout is actually licensed to claim, covered in P values, Intervals & the Two Engines, the next rung up.


Part 10. P Values Intervals And The Two Engines.

P values, Intervals & the Two Engines.
What the readout actually licenses: p values and the four things they are not, confidence intervals, practical significance, and frequentist vs Bayesian engines side by side.

Tier: Advanced Lesson handle: Take one experiment's result, a lift, a confidence interval, a p value, and write down, in plain sentences, everything that number does and does not let you claim. Then run the same underlying data through the mental model of both a frequentist and a Bayesian readout and compare the two sentences you'd actually say out loud.

Intuition.

Imagine a courtroom. The jury doesn't get told "the defendant is 73% likely to be guilty." That number doesn't exist in the frequentist courtroom, juries are asked a different, narrower question: if the defendant were actually innocent, how surprising would this evidence be? If the evidence would be wildly surprising under innocence, they convict. But "the evidence is surprising if he's innocent" is not the same statement as "he is probably guilty," even though in casual conversation people collapse the two constantly. That collapse is exactly the mistake this lesson exists to prevent, except the defendant is your button color and the jury is you at 11pm squinting at a dashboard.

A p value is the courtroom's surprise measure. It asks: if the change actually did nothing (the null hypothesis is true), how likely is it that random sampling alone would produce a result this extreme or more extreme? That's it. That's the whole definition. It is a statement about the data's compatibility with a hypothesis of zero effect, not a statement about how likely your change is to be good, not a statement about how big the effect is, and not a statement about whether you should ship. People read p=0.03 and hear "97% chance this is real." That sentence is not what the math said. The gap between what a p value literally says and what people want it to say is the single most consequential misunderstanding in applied statistics, and it is why so many teams ship changes that later evaporate.

Confidence intervals are the second half of the picture, and they carry information the p value throws away. A p value collapses an entire distribution of plausible effects into one pass/fail bit. A confidence interval keeps the shape: it's the range of effect sizes the data cannot rule out. An interval of +0.1%, +0.3% and an interval of 5%, +8% can both fail to cross zero or cross zero in ways that produce the exact same p value threshold verdict, but they are telling you wildly different stories, one says "the effect is real but tiny," the other says "we genuinely don't know what happened here, could be anything." Reading only the star next to a p value and ignoring the interval is like reading only the jury's verdict and ignoring how long they deliberated and how close the vote was.

Then there's a further layer that has nothing to do with statistics and everything to do with judgment: even a true, well measured, statistically solid effect can be too small to matter. A tight interval of +0.05%, +0.09% on checkout conversion is a real, well established effect, and also probably a "don't ship" for most businesses, because the engineering cost, the maintenance burden, and the opportunity cost of not testing something else outweigh a fraction of a percent. Statistical significance answers "is this probably not noise." Practical significance answers "is this worth anything." A result can pass the first test and fail the second, and a mature reader treats those as two separate questions with two separate answers, never one.

Finally, there isn't one universally agreed dialect for reporting all this. Some platforms speak frequentist, p values, confidence intervals, the courtroom framing above. Others speak Bayesian, "there is an 87% probability that variant B is better than control," which sounds like the thing people wish the p value said, because it is directly answering "how likely is B better," at the cost of requiring a prior belief baked into the math before you even ran the test. Modern experimentation platforms increasingly let you choose the dialect, or mix both, which means the same underlying click data can produce two differently worded conclusions depending on which engine reads it. Knowing which dialect you're looking at, and what it can and cannot say, is not optional for anyone reading experiment dashboards for a living.

What's actually happening.

The strict definition of a p value, word by word.

A p value is: the probability of observing data at least as extreme as what you actually observed, calculated under the assumption that the null hypothesis is true.

Unpack every clause:
"Under the assumption that the null hypothesis is true", the p value is not computed from reality as far as we know it. It's computed from a hypothetical world where your change had exactly zero effect. Every downstream number is a statement about that hypothetical world, not about the real one.
"Data at least as extreme as what you actually observed", not just the exact result you got, but that result or anything further from the null in the same direction (or both directions, for a two sided test). This is why the p value is a tail probability, not a point probability.
"The probability of observing", this is a statement about the sampling distribution of a statistic under repeated hypothetical experiments, not a statement about a single fixed fact.

So a p value of 0.03 means: if control and treatment truly performed identically, and you re ran this exact experiment over and over, about 3% of those hypothetical re runs would produce a gap this large or larger purely from random sampling noise. That's a mouthful, and it's supposed to be, the awkwardness of the sentence is a feature, because every shortcut version of it introduces an error.

What a p value is not, four specific misreadings.

1. It is not the probability the null hypothesis is true.
p(data null true) is not the same quantity as p(null true data). This is a form of the base rate fallacy, confusing a conditional probability with its reverse. A p value of 0.03 does not mean "there's a 3% chance nothing happened here." It means "if nothing happened here, this data (or more extreme) would occur about 3% of the time." Whether the null is actually likely to be true depends on things the p value knows nothing about, how often changes like this one tend to work, how strong your prior evidence was, how many other hypotheses you tested alongside this one.

2. It is not the probability the variant is better.
Related to number 1, but worth stating separately because it's the exact sentence people say out loud in meetings: "there's a 97% chance B is better." A frequentist p value simply does not compute that quantity. To get a direct probability that B is better statement, you need a different framework entirely, Bayesian inference, which requires you to specify a prior belief about effect sizes before you start. Frequentist tooling and Bayesian tooling are answering genuinely different questions; you cannot get a Bayesian flavored sentence out of frequentist math by force of hoping.

3. It is not an effect size.
A p value tells you nothing about how big or how business relevant the observed difference is. A p value of 0.001 can come from a trivial 0.02% lift measured on ten million users, huge sample, tiny true effect, still statistically distinguishable from zero. A p value of 0.08 can come from a genuinely large 8% lift measured on a small, noisy sample that just didn't run long enough to nail it down. Smaller p value does not mean bigger effect. Reading the p value as a magnitude is the same mistake as reading a thermometer as a speedometer, both are numbers, both come off a dashboard, neither tells you what the other one tells you.

4. It is not a business decision.
Even a p value that is unambiguously small, attached to a confidence interval that is unambiguously tight and unambiguously excludes zero, still leaves open every question about whether shipping is the right call: engineering cost, maintenance burden, interaction with other features, whether the metric that moved is the metric that matters, whether the win generalizes past the population that was tested. The p value closes exactly one question, "is this probably not pure noise", and leaves every other question on the table. Treating "p 0.05, ship it" as a complete decision procedure is outsourcing judgment to a threshold that was never designed to carry that weight.

Reading a confidence interval as "what's not ruled out".

The most useful way to read a confidence interval is not "the true effect is probably in here" (that's a subtly Bayesian sounding sentence a strict frequentist confidence interval doesn't license either, the correct frequentist reading is about the procedure: if you ran this experiment many times and built an interval the same way each time, about 95% of those intervals would contain the true effect). The practically useful reading, day to day, is simpler: the interval is the set of effect sizes the data has not ruled out.

Everything outside the interval is implausible given the data. Everything inside is still on the table. This reframing does two things for you immediately:
A narrow interval means the data was informative, you've pinned the effect down to a tight band, whether that band includes zero or not.
A wide interval means the data was uninformative, you genuinely don't know, and the honest thing to say is "we don't have enough signal yet," not "there's no effect."

This distinction, no effect vs. no information, is exactly the one dashboards with a single p value threshold erase, and it's exactly the one a confidence interval restores. A test that stops early with a wide interval spanning both a large loss and a large gain has told you nothing about whether the change works. A test that runs long enough to produce a tight interval hugging zero has told you something real and specific: this change, whatever else it does, does not move this metric by a meaningful amount. Those are opposite conclusions that a naive "not significant" label would report identically.

Statistical significance vs. practical significance.

Statistical significance is a claim about noise: is the observed gap larger than sampling variation would plausibly produce by chance. Practical significance is a claim about consequence: does the size of that gap matter to the business, the user, or the roadmap. They are orthogonal axes, and every experiment result lives somewhere on the plane formed by crossing them.
Significant and meaningful, the clean win. Real effect, big enough to matter. Ship.
Significant and trivial, a real, well measured, tiny effect. This is the trap: the significance stars make it look like a decisive result, but the interval is tight around a number too small to justify the engineering cost, the added complexity, or the opportunity cost of the roadmap slot. The correct call is usually no ship even though the statistics are clean.
Not significant and would be meaningful, the interval is wide and spans both "big loss" and "big win." This is not evidence of no effect; it's an inconclusive test that needs more sample, more time, or a redesign (see L05 on power and MDE). Calling this "no difference found" and moving on is a common, expensive misreading.
Not significant and trivial if real, the interval is tight and centered near zero. This is the one case where "no meaningful effect" is actually the well supported conclusion, you have both a lack of statistical signal and an interval narrow enough to rule out anything that would matter.

Only one of these four cells is a clean "the effect is both real and worth acting on." The other three all require a human to add judgment the p value alone cannot supply, which is the whole reason this axis has to be checked explicitly and not inferred from a single asterisk.

Only the top left path is an unambiguous ship. Every other path needs a human decision the significance test alone cannot make, and the "not significant" branches split into two conclusions ("we don't know yet" vs. "we know it's nothing") that a single p value threshold collapses into one undifferentiated label.

Interval shape tells you which world you're in.

Two intervals can attach to results that both clear (or both miss) a significance threshold, and still mean completely different things once you look at their shape.

The tight interval hugging a nonzero value and the tight interval hugging zero are both informative, the experiment told you something real, just opposite somethings. The wide interval spanning zero told you almost nothing regardless of where its midpoint happens to sit, and treating its midpoint as "the answer" is the mistake covered in Pitfall 6 below.

The two engine reality.

Statistical significance testing comes in (at minimum) two competing philosophical traditions, and modern experimentation platforms increasingly expose both and let a team pick, sometimes per organization, sometimes per experiment.

Frequentist inference treats the true effect as a fixed, unknown constant and asks what the data would look like under repeated sampling if a hypothesis about that constant (usually "effect = 0") were true. Its native outputs are p values, significance thresholds, and confidence intervals. It does not require you to state a prior belief about the effect before running the test.

Bayesian inference treats the true effect itself as uncertain and describes that uncertainty as a probability distribution, updated from a prior distribution using the observed data via Bayes' rule. Its native outputs are things like "the posterior probability that variant B beats control is 87%" or a credible interval, which, unlike a confidence interval, really can be read as "there's a 95% probability the true effect lies in this range," because that's the quantity Bayesian math is actually computing. The cost is that you have to specify a prior, and a poorly chosen or too informative prior can bias results toward whatever you already believed.

Neither engine is "more correct" in the abstract; they answer different questions and carry different assumptions. What matters practically is knowing which one produced the sentence in front of you, because the two sentences sound similar and are not interchangeable:
Frequentist: "the gap between control and treatment is statistically significant at p 0.05", a statement about how surprising this data would be under a null of zero effect.
Bayesian: "there is an 87% probability that variant B is better than control", a direct statement about the probability of a hypothesis, conditioned on a prior.

The same underlying exposure and conversion data can be routed through either engine and come back phrased in two genuinely different vocabularies:

Confirmed vendor behavior on this split, without inventing anything beyond what's documented:
PostHog lets an organization set a default statistical method at Settings becomes Organization becomes General, and that default can be overridden per experiment. Its frequentist method runs t tests and confidence intervals over funnel, mean, and ratio metrics. Its Bayesian method reports the more colloquial "probability variant B is better" framing.
LaunchDarkly ships both frequentist and Bayesian methods as options.
GrowthBook's frequentist engine computes two sample t tests on the relative percent change between variants.

The mixed vintage trap: LaunchDarkly's January 2026 methodology change.

This is a concrete, dated example of why "which engine produced this number" is not a pedantic question. In January 2026, LaunchDarkly changed the statistical methodology it uses for mean and percentile metrics in guarded rollouts, moving to frequentist sequential testing. Results computed from data collected before that change still display under the original Bayesian method the account was using at the time. That means two guarded rollouts sitting side by side in the same account, one older, one newer, can show results computed by genuinely different statistical engines, phrased in genuinely different vocabularies, without any obvious visual flag telling you which is which unless you know to check.

The practical hazard: someone comparing "this rollout showed 92% probability of improvement" against "this rollout showed p = 0.02" is not comparing two data points on the same scale. They are reading two different dialects and mentally averaging across a language barrier. The fix is not statistical, it's procedural, when comparing results across time in a system that has changed methodology, note which vintage (which engine) each result came from before drawing any conclusion from the comparison.

What this lesson deliberately does not claim.

To keep the ground under this lesson solid: the specific statistical defaults, engines, or methodologies used by Statsig, Eppo (now Eppo by Datadog), VWO, AB Tasty, Kameleoon, or Convert are not asserted here, because they were not confirmed. If your organization uses one of those platforms, read its current documentation for which engine it runs and whether it's configurable, do not assume it matches PostHog, LaunchDarkly, or GrowthBook's documented behavior above.

The workflow (copy this).

This is the checklist to run against any experiment readout before you say a sentence about it out loud in a meeting.

Step 1: Identify which engine produced the number.
Frequentist output looks like p values, significance stars, and confidence intervals. Bayesian output looks like "probability B is better than A" or a credible interval. If the platform lets you choose per experiment or per org (as PostHog and LaunchDarkly do), check the setting rather than assuming, and if you're comparing results across a time window where the platform is known to have changed methodology (as with LaunchDarkly's January 2026 shift), note the vintage of each result explicitly.

Step 2: Write the p value sentence correctly, out loud, before interpreting anything else.
"If this change truly did nothing, data this extreme would appear about X% of the time by chance alone." If you cannot make yourself say that full sentence, you don't yet have license to say anything shorter about it.

Step 3: Pull the confidence (or credible) interval, not just the point estimate or the threshold verdict.
Ask: is this interval narrow or wide? Does it cross zero? A verdict of "significant" or "not significant" alone throws away exactly the information the interval carries, write down the interval's bounds before you decide anything.

Step 4: Classify the result into the four quadrant grid, significant/not crossed with practically meaningful/not.
Don't skip this even when the significance test passes. A statistically clean result that lands in the "significant and trivial" quadrant is a no ship as often as it's a ship, and you cannot tell which without doing this step.

Step 5: State the practical significance threshold before you look at the result, not after.
What lift, in absolute terms, would be worth the engineering and roadmap cost of shipping this? If that number was not written down before the readout, write down honestly whether the number chosen after the fact is the real threshold or a threshold reverse engineered to justify the result you already wanted.

Step 6: If the interval is wide, name it "inconclusive," not "no effect."
A wide interval spanning a plausible loss and a plausible gain means the test was underpowered or stopped too early relative to the true effect size, see L05 on power and MDE. "No effect found" and "no information gathered" are different findings; conflating them is one of the most common experiment readout errors.

Step 7: If comparing two results, confirm they come from the same engine and the same methodology vintage.
Especially in any platform that has changed statistical methods over time. Comparing a frequentist p value against a Bayesian posterior probability, or a pre change Bayesian result against a post change frequentist one, is comparing numbers that are not on the same scale.

Produce the artifact.

Take one real (or realistic) experiment result and write a one page readout memo with these exact sections filled in. This forces every step of the workflow above into a durable, reviewable document instead of a verbal impression that evaporates by the next meeting.

Fill this out for at least one clean win, one "significant but trivial" case, and one wide, inconclusive interval. The point of doing three is that the workflow feels identical for the first one (where the easy answer and the correct answer happen to agree) and diverges sharply for the other two, that divergence is the actual skill this lesson is building.

Pitfalls.
Treating p 0.05 as "97.5% chance this is real".

The threshold of 0.05 is a convention for how much false positive risk you're willing to accept under repeated testing, not a probability the effect is real. Restating it as a probability of truth number is the single most common misreading covered in this lesson (misreading number 1 and number 2 above), and it happens constantly in casual reporting even from people who technically know better under pressure.
Reading "not significant" as "proven no effect".

A wide confidence interval that fails to reach significance is frequently a data starved result, not a genuine null finding. Before writing off a change as "doesn't work," check whether the interval is narrow (informative, genuinely looks like no effect) or wide (uninformative, you just don't know yet). Shipping on "not significant, and the interval is wide but leaned positive" is a policy call, not a statistical inevitability, but declaring the change dead because it "wasn't significant" without checking interval width is throwing away real information.
Shipping a statistically significant but practically trivial win.

A huge sample size can make a genuinely irrelevant effect statistically distinguishable from zero. Teams under pressure to show wins will sometimes ship anything with a green checkmark regardless of magnitude. Set the practical significance threshold before the readout, and hold to it even when the p value looks clean, a 0.03% lift with p = 0.001 is still a 0.03% lift.
Comparing a frequentist p value against a Bayesian posterior probability as if they're the same scale.

"p = 0.04" and "88% probability B is better" are not two points on the same number line, and treating a smaller p value as "more confident" than a lower posterior probability (or vice versa) mixes two different mathematical objects. If your organization runs experiments on multiple platforms, or one platform with a configurable engine, confirm which engine produced each number before comparing across experiments.
Not noticing a mid history methodology change.

As documented for LaunchDarkly's January 2026 shift to frequentist sequential testing for guarded rollouts, a platform can change its underlying statistical method while old results keep displaying under the old method. Anyone building a longitudinal view, "how many of our last twenty guarded rollouts moved the needle", needs to check whether all twenty were scored the same way, or whether the answer silently mixes two incompatible scoring systems.
Assuming an interval's midpoint is the "real" effect and ignoring its width entirely.

People anchor hard on the point estimate, the single number in the middle of the interval, and treat the interval itself as decorative error bars to skim past. The interval is not decoration; its width is a direct measurement of how much the data actually told you. A point estimate of +5% sitting inside a 10%, +20% interval is not a confident 5% win, it's a coin flip that happened to land on 5% this time.
Choosing the practical significance threshold after seeing the result.

If "worth shipping" is defined only after the readout comes in, the threshold will tend to bend toward whatever answer the team already wants. Committing the minimum lift worth shipping number to paper before unblinding the result is the only real defense against this, and it costs nothing but two minutes of writing it down early.

Terms used.

p value
The probability of observing data at least as extreme as what was actually observed, calculated under the assumption that the null hypothesis (typically "no effect") is true. Not the probability the null is true, not the probability the variant is better, not an effect size, and not a decision.

null hypothesis
The hypothesis a p value is computed against, typically that the treatment has no effect on the metric in question, i.e., the true difference between control and variant is zero.

Type I error / false positive
Rejecting the null hypothesis (concluding there's an effect) when the null is actually true. The significance threshold (commonly 0.05) is a stated tolerance for how often this is allowed to happen under repeated testing.

confidence interval
A frequentist range of effect sizes constructed such that, under repeated identical experiments, a stated proportion (commonly 95%) of intervals built this way would contain the true effect. Practically read as "the set of effect sizes the data has not ruled out", a wide interval means the data was uninformative, a narrow interval means the data pinned the effect down whether or not it crosses zero.

credible interval
The Bayesian analogue of a confidence interval, a range that, given the model and the observed data, has a stated probability (e.g. 95%) of containing the true effect. Unlike a confidence interval, this probability of containing the truth reading is what Bayesian math is actually computing, which is why it can be worded more directly.

statistical significance
A claim that the observed gap between control and treatment is larger than sampling noise would plausibly produce by chance, typically operationalized as p below a chosen threshold. A claim about noise, not about magnitude or business value.

practical significance
A separate, non statistical judgment about whether the size of an effect is large enough to be worth acting on given engineering cost, maintenance burden, and opportunity cost. Must be set as a threshold independent of, and ideally before, the statistical readout.

frequentist inference
A statistical tradition that treats the true effect as a fixed unknown constant and reasons about the probability of observed data under hypotheses about that constant, via repeated sampling logic. Produces p values and confidence intervals; does not require specifying a prior belief.

Bayesian inference
A statistical tradition that treats the true effect as uncertain and represents that uncertainty as a probability distribution, updated from a prior distribution using observed data via Bayes' rule. Produces posterior probabilities (e.g. "probability B is better than A") and credible intervals; requires specifying a prior.

posterior probability
In Bayesian inference, the updated probability of a hypothesis (e.g. "variant B truly has a higher conversion rate than control") after combining a prior belief with the observed experiment data.

prior
In Bayesian inference, the probability distribution over possible effect sizes assumed before observing any experiment data. A poorly chosen or overly informative prior can bias the posterior result toward what was already believed going in.

sequential testing
A statistical approach designed to let results be checked repeatedly over the course of an experiment without inflating the false positive rate the way naively re checking a fixed sample p value would. Covered in depth in L08; mentioned here because LaunchDarkly's January 2026 methodology change specifically moved mean and percentile metrics in guarded rollouts to a frequentist sequential testing approach.

guarded rollout
LaunchDarkly's term for a flag plus metrics safety mechanism that monitors a release for regressions as traffic ramps, sitting between a plain feature flag and a full statistical experiment. Covered fully in L09; relevant here because it's the specific surface where LaunchDarkly's January 2026 methodology change applies.

Going deeper.

Everything in this lesson assumes you're looking at a single, honestly computed readout, one metric, one comparison, checked once, at the end of a pre planned experiment duration. That assumption is fragile in practice. Teams peek at results early, check dozens of secondary metrics for anything that moved, and re run tests that failed the first time with minor tweaks until something clears the threshold. Every one of those habits inflates the real false positive rate far above the 5% the significance threshold advertises, even though each individual p value, read in isolation, is computed correctly.

Lesson 7, Sample Ratio Mismatch & Trust Checks comes first in the ladder because before you trust any p value or interval at all, you need to confirm the experiment's plumbing wasn't broken, that users actually landed in the buckets they were supposed to, at the ratio they were supposed to. A perfectly reasoned p value computed on top of a broken randomization is worthless, no matter how carefully you read it.

Lesson 8, Peeking, Sequential Testing & Multiple Comparisons is the direct sequel to this one: it's about what happens to everything you just learned when you check results more than once, or check more than one metric, without the mathematical corrections that make repeated or multiple checking valid. The p value definition doesn't change, but the probability that at least one of your checks turns up a false positive by pure chance climbs fast, and that lesson is where you learn the two legitimate fixes.


Part 11. Sample Ratio Mismatch And Trust Checks.

Lesson 7, Sample Ratio Mismatch & Trust Checks.
SRM is the canary: a chi squared test against the intended split, the four stage root cause taxonomy, vendor alerting with auto rollback, and A/A tests.

Tier: Advanced Lesson handle: Before reading any metric, run the SRM check, a chi squared test of observed unit counts against the intended allocation, flagged at a conservative p 0.0005 by convention, and if it fails, walk the four stage taxonomy (Assignment, Execution, Log Processing, Analysis) to find the cause instead of guessing.

Intuition.

Picture a courtroom. Before a single witness is called, before a single piece of evidence is weighed, the judge checks whether the jury was seated properly, twelve people, selected by a documented random process, no one excluded who should have been included. If the jury pool was tampered with, it doesn't matter how compelling the testimony turns out to be. The verdict is void, not because the evidence was weak, but because the process that was supposed to produce a fair hearing didn't run the way it claimed to. You don't get to say "well, the testimony was pretty convincing, so let's keep the verdict anyway." A corrupted jury selection poisons everything downstream, no matter how sound the reasoning built on top of it looks.

Sample ratio mismatch (SRM) is that jury selection check for an experiment. Before you look at conversion rate, revenue per user, click through, anything, you check whether the users who showed up in your control and treatment groups arrived in the proportions you intended. If you split traffic 50/50 and your logs show 51,200 users in control against 48,900 in treatment, that's probably fine, random noise. But if you see 54,000 against 46,000, something is sorting users into groups in a way that correlates with the outcome you're trying to measure, and every number you compute from that data is now describing the sorting bug, not the treatment effect.

This is the part people resist, because it feels like throwing away a result you worked for. You ran the experiment for three weeks. You have a p value. It says treatment wins. Surely you can just. look at it? No. An SRM failure doesn't mean "the result is a little noisier than usual." It means the mechanism that was supposed to make control and treatment comparable in every way except the treatment itself has broken, and you no longer know what you're comparing. The result isn't weak evidence. It's not evidence at all. Twyman's law, any figure that looks interesting or different is usually wrong, exists for exactly this moment: the treatment "winning" is often the tell that something upstream of the winning number is broken, not a cause for celebration.

What's actually happening.

Why unequal counts break everything downstream.

Randomised assignment (Lesson 2) is the single mechanism that lets you attribute a difference in outcomes to the treatment rather than to some other difference between the groups. It works because, in expectation, control and treatment are identical on every dimension, age, device, time of day, prior behaviour, everything, except which variant they saw. That symmetry is what makes "treatment converted 2% better than control" mean "the treatment caused a 2% lift" rather than "the treatment group happened to be a luckier or different population."

A sample ratio mismatch is direct, structural evidence that the symmetry didn't hold. If your intended split was 50/50 and the observed counts are meaningfully off that ratio, something is systematically pulling more (or fewer) units into one arm, and "systematic" is the dangerous word. A coin flip that lands heads 51% of the time over a huge number of flips is unremarkable noise. A coin that lands heads 54% of the time, reliably, in a way a chi squared test flags as essentially impossible under a fair split hypothesis, is not a noisy coin. It's a biased process. The bias might correlate with exactly the outcome you're measuring, for example, if a bug causes users on slower devices to fail assignment into treatment more often, and slower device users also convert worse, your treatment group now systematically excludes a population that would have dragged its numbers down. The treatment doesn't look better because it is better. It looks better because you accidentally removed a group of unhappy users from its denominator.

This is why the rule is absolute rather than a matter of degree: a failed SRM check means the result is uninterpretable, not merely noisier. You cannot "adjust for it" after the fact by squinting at the topline number, because you don't know what the bias correlates with or how much it moved anything. The only correct response is to stop, find the root cause, fix it, and rerun, not to report the number with an asterisk.

The mechanic: a chi squared test against your intended split.

The check itself is simple enough to run by hand on a napkin. You know your intended allocation, say, 50/50, or 33/33/34 across three arms. You have observed counts of units (usually users, but see Lesson 3 for why the unit of exposure matters) that landed in each arm. A chi squared goodness of fit test compares the observed counts against the counts you'd expect if the true split really were 50/50 (or whatever you configured), and produces a p value: how surprising would this level of imbalance be, if the assignment mechanism were working exactly as intended and the only thing driving the imbalance were chance?

A regular metric significance test asks "is there a real difference in outcomes." The SRM check asks a different, prior question: "is the input to this whole comparison trustworthy." Because it's a gate rather than a headline finding, practitioners commonly use a stricter threshold than the standard 0.05 used for metric significance, a p value below roughly 0.0005 is a widely used conservative convention for flagging severe SRM. Treat that number as an industry rule of thumb, not a citation to a specific paper's stated threshold, different teams and platforms calibrate their own cutoff, and the point of using a small threshold at all is that you'd rather occasionally re check a healthy experiment than let a genuinely biased one slip through and poison every metric read afterward.

Why so much stricter than 0.05? Because false positives here are cheap (you re check the pipeline, find nothing, move on) and false negatives are expensive (you ship a decision based on a comparison that was never valid). The asymmetry in cost justifies the asymmetry in threshold.

The four stage taxonomy: an ordered search, not guesswork.

The instinct when an SRM check fails is to start poking at the last thing you touched, the metrics dashboard, the newest code change, whatever's top of mind. That's guesswork, and it wastes time because SRM can originate at any point along a long pipeline, and the pipeline has a natural order: a unit gets assigned to a variant, the assignment gets executed and the unit is exposed, that exposure gets logged, and the logs get processed into the counts you're now staring at. Walking that pipeline in order, Assignment, Execution, Log Processing, Analysis, turns "something is wrong somewhere" into a structured search with four buckets, each with its own characteristic failure modes.

Stage 1, Assignment. This is the hashing and bucketing step itself (Lesson 2): the deterministic function that maps a unit ID into a variant. Bugs here mean the randomisation itself is biased before anything else runs. Example causes: a hash function with a distributional flaw that doesn't spread values evenly across buckets; a unit ID that isn't actually random or uniformly distributed (using something correlated with the outcome, like an account creation timestamp, as part of the hash input); allocation percentages that were configured wrong (someone typed 60/40 meaning to type 50/50); or a targeting rule that unintentionally overlaps with variant eligibility, silently excluding some users from one arm.

Stage 2, Execution. Assignment decided who should see which variant. Execution is whether that decision actually got carried out and rendered. Example causes: a bug in one variant's code path that throws an error and falls back silently to control, inflating control's count; a feature flag SDK that fails open to a default variant on timeout or network error; caching that serves a stale (wrong) variant to some fraction of requests; or, the subtle one, a treatment that is genuinely worse in some way that makes affected users leave the page, close the app, or abandon the session before an exposure event can even fire, so they never get logged as exposed to treatment at all. That last cause is the case where the bug isn't a bug in your pipeline, it's the treatment's own effect creating the mismatch, and it deserves particular respect because "fix the pipeline" doesn't apply; the fix is understanding what about the treatment is causing people to vanish.

Stage 3, Log Processing. Exposure happened and an event fired. Log processing is everything between "an exposure event was emitted" and "a clean count sits in your analysis table." Example causes: deduplication logic that treats two genuinely separate exposures as one and drops one of them, or that fails to dedupe and double counts; an ETL job that filters out malformed events, and one variant happens to produce malformed events more often; event schema changes that silently break parsing for one variant's payload; or bot/crawler filtering that disproportionately strips traffic from one arm because of some correlated signal (e.g., treatment renders differently enough that an automated scanner treats it differently).

Stage 4, Analysis. The counts are clean, but the query or join that produces the number you're staring at is wrong. Example causes: a join to a user table that drops rows for one variant because of a mismatched key format; a date range filter that's applied inconsistently across variants because of timezone handling; double counting from a fan out join; or accidentally re aggregating an already deduplicated exposure table.

The value of the taxonomy isn't that it hands you the answer, it's that it tells you where to look first and in what order, and it stops you from declaring victory after checking one plausible sounding cause. Assignment problems are the most consequential (they mean randomisation itself never held) and the cheapest to check first, since they usually show up as a static configuration or hashing issue you can verify without touching live traffic. Execution and log processing problems require tracing an actual request or event through the system. Analysis problems are the easiest to fix once found, but also the easiest to mistake for a genuine SRM if you don't realize the raw counts were fine and the bug is purely downstream in your own query.

The check itself, visually.

The taxonomy as an ordered search.

Vendors treat SRM as a first class safety mechanism, not an FYI.

SRM checking has moved from "something a rigorous team does manually with a spreadsheet" to a shipped, automated guardrail in modern experimentation platforms, because the cost of shipping a decision on a broken comparison is high enough that vendors build the check in rather than leaving it to user discipline.

LaunchDarkly's implementation is a good concrete example of what "first class" looks like in practice. It warns when there is 99% or greater probability that units are not arriving at the expected rate, i.e., the SRM check itself is framed as a probability threshold rather than a raw p value, but it's doing the same conceptual job: is this imbalance too extreme to be chance. Where that warning surfaces depends on what kind of rollout you're running: for a full experiment it's placed above the Exposures section, front and center before you'd get to any metric result, which is a deliberate UI decision that mirrors the "check this before reading any metric" rule, you cannot scroll past the SRM warning to get to the lift number without seeing it first. For a guarded rollout, the same warning surfaces on the flag's Monitoring tab, because a guarded rollout is watching a live release rather than running a formal experiment (Lesson 9 covers that distinction in depth).

The safety mechanism goes one step further than warning: LaunchDarkly's guarded rollouts can automatically roll back the release if SRM is detected, or if the rollout fails to reach a minimum number of contexts (units) needed to evaluate it at all. That's the platform treating "the assignment mechanism isn't behaving as configured" with the same urgency as "the guardrail metric regressed", both are conditions serious enough to pull the release back without waiting for a human to notice.

LaunchDarkly also names its three most common real world causes, which map neatly onto the taxonomy and are worth internalizing as the first three things to check:
Outdated JavaScript SDKs, an Execution/Log Processing stage cause; older client SDK versions have bugs in how they emit or batch events, and specific versions are directly implicated.
Event deduplication in older SDKs, a Log Processing stage cause; deduplication logic meant to prevent double counting can instead drop legitimate distinct events, undercounting one arm.
Treatment variations that cause users to leave the page faster than control, an Execution stage cause, and the important one to sit with, because it isn't a plumbing bug at all. If the treatment is jarring, broken, or simply worse in a way that drives people away before an exposure or subsequent event can fire, the treatment itself is generating the SRM. Fixing this one isn't a code fix to your telemetry pipeline; it's a finding about the treatment.

The documented remediation for the SDK related causes is concrete rather than hand wavy: upgrade to JS SDK ≥ v2.23.0 and React Web SDK ≥ v2.28.0, versions where the relevant event handling bugs were fixed. That specificity is itself instructive, "keep your client SDKs current" is not a platitude in this context, it is a documented, versioned prerequisite for trustworthy exposure counts.

A/A tests: validating the pipeline before it has an opinion.

An A/A test runs the exact same experiment infrastructure, the same assignment mechanism, the same exposure logging, the same metric pipeline, but serves both arms the identical experience. There is no treatment to have an effect. If everything is working, an A/A test should behave exactly like a null result: the SRM check should pass, and the metric differences between the two (identical) arms should look like noise consistent with your expected variance, with no systematic pattern.

The value of an A/A test is that it isolates the pipeline from the treatment. If a real experiment shows an SRM failure, you don't yet know whether the cause lives in the assignment/logging/analysis machinery or in something specific to that particular treatment's behaviour (recall LaunchDarkly's third cause above, a treatment can cause its own SRM). Running an A/A test on the same experimentation setup, ideally before you trust it with anything that matters, answers a narrower and more tractable question: does the plumbing itself introduce SRM even with no treatment effect in play? A clean A/A result doesn't prove no future experiment will ever have an SRM problem, a bad treatment can still create one, as shown above, but it does rule out the pipeline as a standing, structural source of bias, which narrows your search dramatically the next time a real experiment fails its check.

Treat A/A tests as a validation step for new experimentation infrastructure or after any significant change to assignment, SDK versions, or logging, not a one time box you tick and forget. A pipeline that passed an A/A test a year ago, before three SDK upgrades and a re platforming of the event pipeline, tells you nothing about today.

Twyman's law as the standing reflex.

Twyman's law, any figure that looks interesting or different is usually wrong, is the mental posture that makes all of the above a reflex rather than a checklist you remember only when something feels off. The natural human response to a surprising, exciting result (treatment up 12%! a huge win!) is to want to believe it and move toward shipping. The disciplined response is the opposite: the more remarkable the number, the more suspicious you should be of the plumbing that produced it, and the SRM check is the first and cheapest place that suspicion should land, precisely because it is checkable in seconds and, if it fails, saves you from believing a number that was never real.

The workflow (copy this).

Run this sequence every time you sit down to read an experiment's results, before opening the metrics dashboard.

Step 1, Pull the intended split.
Confirm the allocation you configured: 50/50, 33/33/34, unequal traffic ramp, whatever it is. Write it down. This is your null hypothesis for the chi squared test.

Step 2, Pull the observed unit counts per arm.
Count units (not events, see Lesson 3 on the distinction), using the same unit the experiment randomises on.

Step 3, Run the chi squared goodness of fit test.
Compare observed counts against the expected counts implied by your intended split. Get a p value.

Step 4, Apply the flagging convention.
If the p value is below your team's chosen conservative threshold (commonly around 0.0005, as an industry convention, confirm what threshold your own platform or team has adopted rather than assuming), treat this as an SRM failure. If your platform reports the check as a probability rather than a raw p value (as LaunchDarkly does, at 99% or greater), use its stated threshold instead of translating it yourself.

Step 5, If it fails, stop reading metrics. Full stop.
Do not open the guardrail dashboard. Do not check if the "interesting" result is at least directionally sensible. The result is uninterpretable until the SRM is resolved. This is the hardest step to actually follow under deadline pressure, and it's the one that matters most.

Step 6, Walk the four stage taxonomy in order.
Check Assignment first (hashing, bucketing config, unit ID quality, allocation percentages), then Execution (fallback behaviour, flag SDK health, whether the treatment itself is driving users away), then Log Processing (dedup logic, event schema, filtering, SDK versions), then Analysis (joins, date filters, aggregation bugs). Stop at the first stage where you find a plausible, verifiable cause, but verify it, don't just stop at the first plausible sounding story.

Step 7, Fix the cause, not the symptom.
If it's a code bug, fix and redeploy. If it's a config error, correct it. If it's the treatment itself driving abandonment, that's a finding to report, not a bug to patch, decide whether that's an acceptable, expected effect of the treatment (rare) or a sign the treatment itself needs to change.

Step 8, Rerun the SRM check on fresh data before trusting the experiment again.
Do not resume analysis on the contaminated data window. Either restart the experiment cleanly or, if defensible, exclude the affected window and confirm SRM passes on data collected after the fix.

Step 9, Only now, read the metrics.
This is the gate reopening. Everything from Lessons 4 through 6, OEC, guardrails, confidence intervals, sequential testing, only means what it claims to mean once you're past this step.

Produce the artifact.

Pitfalls.

Pitfall 1: Reading the metrics before checking SRM.
The tell: someone opens the results dashboard, sees a big lift, and starts drafting the "ship it" message before anyone has looked at unit counts. The excitement of a good number is exactly the condition under which this check gets skipped.
Fix: Make the SRM check the literal first tab, the first query, the first thing on the runbook, mirror the vendor pattern of surfacing it above the results, not below them. If your tooling doesn't put it first automatically, put it first by habit.

Pitfall 2: Treating an SRM failure as "the result is a bit noisier" rather than "the result is void."
The tell: someone says "well, it's close to 50/50, let's just look at the number anyway" or reports the lift with a footnote about the imbalance instead of withholding it.
Fix: There's no partial credit here. An SRM failure means you don't know what population you're comparing, which means you don't know what the number describes. Treat it the same as a corrupted jury pool, the verdict doesn't get reported with an asterisk, it gets thrown out and redone.

Pitfall 3: Guessing at the cause instead of walking the taxonomy in order.
The tell: someone jumps straight to "must be the new deploy from Tuesday" because it's the most recent change, spends a day investigating, finds nothing, and is now no closer to a diagnosis than when they started.
Fix: Start at Assignment and move forward through Execution, Log Processing, Analysis. It's cheap to rule out a stage and expensive to chase a hunch that turns out to be the wrong stage entirely. The order matters because problems compound, an Assignment bug will often produce symptoms that look like they belong to a later stage.

Pitfall 4: Missing that the treatment itself is the cause of the SRM.
The tell: the pipeline checks out clean, hashing is fine, SDKs are current, logging is intact, and the team is stuck, assuming they must be missing a bug somewhere.
Fix: Ask whether the treatment could be causing users to leave before they're ever logged as exposed. This is Execution stage but it isn't a code bug; it's a real behavioural effect of the treatment. If a redesign is jarring, broken on some devices, or simply repellent, some fraction of the treatment group will bounce before your exposure event fires, and no amount of pipeline debugging will find a bug that isn't there.

Pitfall 5: Using the standard 0.05 significance threshold for the SRM check itself.
The tell: someone runs the chi squared test, gets p = 0.03, and either dismisses it as "not significant, we're fine" or panics unnecessarily over routine noise, because they're using the same threshold they'd use for a metric result.
Fix: The SRM check is a gate, not a metric finding, and the cost asymmetry (a missed real SRM is far more expensive than an unnecessary re check) justifies a much stricter, conservative threshold, commonly around p 0.0005 by convention. Confirm what your own platform or team actually uses rather than assuming 0.05 applies here.

Pitfall 6: Never running an A/A test, so a real SRM failure has no baseline to compare against.
The tell: an experiment fails its SRM check and the team has no idea whether this pipeline has ever produced a clean, unbiased split, because it's never been tested without a treatment in play.
Fix: Run an A/A test when new experimentation infrastructure goes live, and again after any meaningful change to assignment logic, SDK versions, or the logging pipeline. A pipeline with a known clean A/A history narrows your search dramatically when a real experiment later fails.

Terms used.
Sample ratio mismatch (SRM), observed unit counts across experiment arms diverging from the intended allocation by more than chance would explain; a structural signal that assignment or measurement is biased, not a "noisier" result.
Chi squared goodness of fit test, the statistical test comparing observed per arm unit counts against the counts expected under the intended allocation, producing a p value used to flag SRM.
Four stage taxonomy (Assignment, Execution, Log Processing, Analysis), an ordered set of pipeline stages, from Fabijan et al.'s KDD 2019 SRM taxonomy, used to search for an SRM's root cause rather than guess at it.
Guarded rollout, a flag plus metrics release mechanism (covered fully in Lesson 9) that can monitor for SRM on a live release and auto roll back if detected, distinct from a formal experiment's SRM warning surface.
A/A test, an experiment where both arms receive an identical experience, used to validate that the assignment/exposure/logging pipeline itself doesn't introduce SRM or spurious metric differences before it's trusted with a real treatment.
Twyman's law, any figure that looks interesting or different is usually wrong; the reflex that treats a surprising or exciting result as grounds for suspicion of the pipeline, not celebration.
Root cause vs. symptom (SRM context), the distinction between a pipeline bug (assignment, execution, logging, analysis) and a treatment that is itself causing the mismatch (e.g., driving early abandonment); the fix differs depending on which it is.

Going deeper.

Read. Fabijan, Blackburn, Munson, "Diagnosing Sample Ratio Mismatch in Online Controlled Experiments: A Taxonomy and Rules of Thumb for Practitioners," KDD 2019, the source of the four stage taxonomy used in this lesson, with the diagnostic rules of thumb spelled out in full. It's a practitioner facing paper, not a dense statistics text, and repays a full read rather than a skim.

Read. LaunchDarkly's documentation on sample ratios (for experiments) and guarded rollout monitoring (for guarded rollouts), worth reading both because they show the same underlying check surfaced two different ways depending on whether you're running a formal experiment or a live release safety net, and it grounds the abstract taxonomy in a concrete vendor implementation.

Practice. Take a real (or synthetic) experiment's raw exposure log and manually compute the chi squared statistic by hand or in a spreadsheet, rather than trusting a platform's built in check as a black box the first few times. Understanding exactly what "expected count" and "observed count" mean for your specific unit of randomisation will make the vendor tooling far more legible when it flags (or doesn't flag) a real experiment later.

Bridge to Lesson 8. SRM is the trust check you run once, before reading a result. Lesson 8 covers a different and related trust problem, what happens when you look at a result repeatedly while it's still running (peeking), and how sequential testing methods and multiple comparison corrections let you look early and often without those repeated looks themselves inflating your error rate the way naive repeated peeking would.


Part 12. Peeking Sequential And Multiple Comparisons.

Peeking, Sequential Testing & Multiple Comparisons.
How looking too often and slicing too finely turn a valid method into a fake win generator, and the two legitimate fixes.

Tier: Advanced Lesson handle: Peeking, Sequential Testing & Multiple Comparisons

Intuition.

Imagine you flip a fair coin and keep a running tally, and you've told yourself: "I'll stop and declare the coin biased the moment heads pulls significantly ahead of tails." If you only look once, after a fixed number of flips, your chance of a false alarm is whatever you set it to be, say 5%. But if you check the tally after every single flip, and you're allowed to stop the instant you cross the significance line, something different happens. Random walks wander. A fair coin's running tally will, sooner or later, wander far enough from zero to look "significant" by pure chance, and if you're watching after every flip with permission to stop and declare victory, you will eventually catch it in that wandering moment. Give yourself enough looks and the false alarm becomes close to a certainty, not a 5% risk.

That's peeking. A fixed horizon significance test is a promise: "I will look once, at a predetermined moment, with a predetermined sample size, and the 5% false positive rate holds at that one look." The moment you look ten times and stop at whichever look first crosses the line, you've broken the promise the test was built on, even though every individual look, in isolation, used the identical honest formula.

The second failure mode in this lesson is a cousin, not the peeking bug itself, but caused by the same instinct: doing many tests instead of one. If you slice the same experiment into ten metrics, four variants, and twenty segments, and you go looking for the one comparison that turned green, you're running the coin flip problem in a different costume. Flip a hundred coins and roughly five of them will land on "significant" at the 5% level even if every one of them is fair. The multiplicity problem is: run enough comparisons and pure noise will hand you a "winner", reliably, predictably, on schedule.

Both problems have the same shape: a statistical tool that is correct for one use becomes a false win machine when you use it many times and select on the outcome. And both have known, legitimate fixes, this lesson covers what they are, what a documented vendor implementation looks like, and where the practical damage actually happens in real experiment programs.

What's actually happening.

Why peeking inflates the false positive rate.

A standard fixed horizon significance test, the kind covered in the p values lesson, is calibrated under one specific promise: you collect a predetermined sample, you compute the statistic once, and you compare it to a threshold once. The 5% false positive rate (alpha) is a guarantee about that single decision point, not about a process of repeated decision points.

Here's the mechanism. As data accumulates, the running estimate of the treatment effect doesn't move in a straight line toward the truth, it wanders, the way a random walk wanders, because each new batch of data carries its own noise. Under the null hypothesis (no real effect), that wandering estimate will, over the course of collecting a full sample, cross the significance boundary and come back some non trivial fraction of the time, purely by chance, before settling down. If you are only allowed to look at the end, you don't care about the wandering in between, you only score the final position. But if you look after every batch of new data and you're permitted to declare victory and stop the instant the wandering estimate crosses the line, you're catching every one of those chance excursions, not just the final position. The more often you look, the more chances the process has to hand you a spurious crossing, and the higher your realized false positive rate climbs, well above the nominal 5% you thought you'd committed to.

This is not a hypothetical or an edge case. It is the empirically documented, formally proven behavior of continuous monitoring against a fixed horizon test, described in Johari, Pekelis, Walsh & Kohavi's "Peeking at A/B Tests: Why it matters, and what to do about it" (KDD 2017). The paper's core finding is that even modest amounts of ongoing monitoring, the completely natural behavior of a team that opens the dashboard once a day to check on a live experiment, can push a nominal 5% test's realized false positive rate substantially higher, and the more looks (and the earlier the temptation to stop on a good looking early result), the worse it gets.

The insidious part is that nothing about any individual look is wrong. Each computation, taken alone, is the same honest formula from the p values lesson. The corruption comes from the selection rule layered on top: "stop and act the first time I see something I like." That selection rule is invisible in the number on the dashboard. A p value of 0.03 looks identical whether it's the only look you ever took or the fortieth look in a sequence where you were secretly allowed to stop on any of the previous thirty nine. The statistic carries no memory of how many times you checked it.

The two legitimate fixes.

There are exactly two ways to close this gap, and understanding why there are only two is the core of this lesson.

Fix one: commit to a fixed horizon, and do not act on interim looks. Decide the sample size (or duration) in advance, using the power and MDE math from the sample size lesson. You are allowed to watch the dashboard as often as you like, watching for operational health, guardrail metric blowouts, or an outright product breaking bug is not the same as watching for a significance crossing you intend to act on. What you may not do is stop early because the primary metric happens to look good, or extend the test because it happens to look bad and you want one more day to "let it come around." The commitment has to be behavioral, not just mathematical: the team has to actually not act on the interim number. This is harder than it sounds, because the whole point of a dashboard is that people look at it, and looking creates temptation.

Fix two: adopt a method whose validity holds under continuous monitoring. Instead of pretending nobody is looking, build a statistical procedure that is honest about the fact that people will look constantly and that accounts for that in the math itself. This is the domain of sequential testing methods, which are specifically designed so that the false positive guarantee holds no matter when, or how many times, you check the result, because the test itself is not asking "does this cross a static boundary calibrated for one look," it's asking a question whose answer stays calibrated across the whole monitoring process.

There is no third option. You cannot use a fixed horizon test and check it whenever you feel like it and expect the guarantee to hold, that's the exact failure mode this lesson opened with. And you cannot get sequential validity for free by using a fixed horizon test more carefully; the mathematics of the two approaches are genuinely different, which is why "use a sequential method" is a real methodological choice with its own machinery, not just a discipline tip.

The documented case: Optimizely Stats Engine.

The one vendor implementation of "fix two" that is publicly documented in enough technical detail to describe with confidence is Optimizely's Stats Engine. It is built on sequential testing based on mixture Sequential Probability Ratio Tests (mSPRT), combined with False Discovery Rate (FDR) control. The combination is designed to produce always valid p values and confidence intervals, meaning the numbers on the dashboard remain honestly interpretable no matter when you check them or how many times, which is exactly the property a fixed horizon test does not have.

The underlying theory is laid out in Johari, Pekelis & Walsh, "Always Valid Inference: Bringing Sequential Analysis to A/B Testing" (arXiv:1512.04922). The core idea of mSPRT, at a conceptual level, is that instead of computing a single test statistic calibrated for one look, the method computes a quantity that behaves like a betting process, it tracks evidence for and against the null hypothesis as data arrives, in a way constructed so that the probability of that evidence ever wandering past the significance threshold, across the entire monitoring history, stays bounded at the stated alpha. That's the mathematical trick that makes "always valid" true: the guarantee isn't about one look, it's about the whole sequence of looks, by construction.

The FDR control layer sits on top of that and addresses a related but distinct problem, that Optimizely's dashboards typically report on multiple metrics and multiple variants simultaneously, and even a perfectly sequential valid test per comparison doesn't protect you from the multiplicity problem covered later in this lesson. Combining always valid sequential testing with FDR control is what lets a team open a live experiment dashboard on day one and read the number as meaningful, rather than having to wait for a pre committed horizon and studiously avoid looking before then.

Do not assume any other vendor's method is "the same as mSPRT".

This is worth stating plainly because it's a very easy mistake to make, and a very costly one if you're advising a team on whether their dashboard is trustworthy to read continuously.

"Sequential testing" is a category, not a single algorithm. mSPRT is one member of that category, with specific mathematical properties (the mixture, the martingale structure that gives it the always valid guarantee) that are documented for Optimizely's implementation. Other platforms that offer sequential testing, group sequential designs, or "peeking safe" monitoring may use different underlying machinery, different boundary functions, different assumptions about the metric distribution, different guarantees about what exactly stays valid (some methods guarantee the type I error rate at a final fixed number of looks; others guarantee it at any time, indefinitely; these are not the same promise).

The safe default, absent a specific, documented technical description from the vendor, is: describe the general category ("this platform offers sequential testing" or "this platform supports continuous monitoring with statistical guarantees") without asserting the specific algorithm or claiming it is equivalent to mSPRT. If a platform's documentation doesn't spell out the method, do not fill in the gap with mSPRT by assumption, and do not assume "sequential" automatically means "always valid at any time", verify what specific guarantee is being made before you rely on it or advise a team to trust it.

This matters operationally, not just pedantically. If you tell a team "your dashboard supports continuous peeking because it's sequential" and the platform's specific method actually only controls error at a small number of pre planned checkpoints, you've reintroduced the peeking bug while believing you'd fixed it.

Multiple comparisons: the other way noise becomes a "win".

Peeking corrupts a test by looking at one comparison too many times. Multiple comparisons corrupts an experiment program by running too many comparisons and then reporting whichever one happened to look good. Same underlying arithmetic, false positive rate compounds with the number of chances you give noise to produce one, different axis.

An experiment readout typically fans out across three axes simultaneously:
Metrics, primary metric, several secondary metrics, a stack of guardrails.
Variants, control vs. treatment A, vs. treatment B, vs. treatment C, in a multi arm test.
Segments, new users vs. returning, mobile vs. desktop, by geography, by plan tier, and so on.

Each individual metric by variant by segment comparison, run at the standard 5% alpha, has a 5% chance of reading "significant" even when nothing real is happening. That's tolerable for one comparison. It stops being tolerable once you're implicitly running dozens of them and are free to report whichever one lit up. If you evaluate 20 independent comparisons at 5% alpha each and none of them reflect a real effect, you should expect, on average, about one of them to read significant by chance alone, not because anything unusual happened, but because that's what a 5% false positive rate times 20 opportunities produces.

This is why a pre declared metric and segment list, corrected with FWER or FDR as appropriate, is not bureaucratic overhead, it's the only thing standing between "we found ten interesting results" and "we found ten pieces of noise wearing the shape of results."

Family wise error control and False Discovery Rate (FDR) control are the two standard families of correction, and they answer different questions:
Family wise error rate (FWER) control asks: what is the probability of making at least one false positive claim across the whole family of comparisons? Methods in this family (the general logic behind approaches like Bonferroni correction) tighten the significance threshold per comparison so that the overall chance of even one false claim across the whole set stays at the nominal level. This is conservative, appropriate when a single false claim anywhere in the set would be costly (e.g., you're going to ship based on any one of these comparisons individually, so each one needs to be individually trustworthy).
False Discovery Rate (FDR) control asks a looser question: among the comparisons you flag as significant, what proportion are expected to be false discoveries? FDR control tolerates a controlled amount of false positive noise within the discoveries as long as the proportion of them that are wrong stays bounded, which gives more power to detect real effects when you're scanning many comparisons and can tolerate that some fraction of "hits" will be noise, as long as you know roughly what fraction that is. This is the family Optimizely names explicitly as the multiplicity control layer inside Stats Engine, sitting alongside the mSPRT based always valid sequential testing.

Neither is universally "more correct", FWER is the right tool when any single false claim is expensive and unacceptable; FDR is the right tool when you're intentionally scanning a wide set of comparisons and can absorb a bounded rate of noise among the hits. What's never correct is running the full fan out of metrics no variants no segments with no correction at all and then reporting the single comparison that crossed 5% as if it had been the only comparison run.

Post hoc segment slicing: the top practical source of fake wins.

Of the three axes, metrics, variants, segments, segment slicing is where this problem shows up most often and does the most real damage, because it's the axis with the most cells and the one most tempting to explore after the primary result disappoints.

The pattern: the primary metric comes back flat or slightly negative. Nobody wants to report "no effect," so someone starts slicing. Did it work for mobile users? For users in their first week? For a particular country? For users on the paid plan? Each slice is another roll of the dice, and with enough slices, one of them will read significant purely from noise, and because it's the slice that happened to look good, it gets promoted from "we checked" to "we found a real effect in this segment," with a story retrofitted to explain why that segment, specifically, makes sense.

This is exactly Twyman's law in action (see the terms section): the more interesting or surprising a segment result looks, the more likely it is to be wrong, precisely because it was the product of a search over many candidate slices rather than a single pre specified comparison. A segment effect that was hypothesized before the experiment ran, tested as one of a small, pre declared set of segments, and corrected for multiplicity, is trustworthy in a way that a segment effect discovered by clicking through a segmentation dashboard after the top line result disappointed is not, even when the underlying number looks identical.

The fix isn't "never look at segments." It's the same discipline as everywhere else in this lesson: decide in advance which segment cuts matter and will be reported, treat any other segment slice you explore afterward as hypothesis generating rather than hypothesis confirming, and if a post hoc segment finding is compelling enough to act on, say so explicitly and follow it with a fresh, pre registered experiment targeted at that segment rather than shipping on the strength of the slice alone.

The workflow (copy this).

Use this checklist before an experiment launches, and again before you act on a result.

Before launch:
Decide the monitoring policy explicitly and write it down: fixed horizon with no early stopping, or a documented sequential/always valid method. Don't leave it implicit, an unstated policy defaults, in practice, to "whoever is watching the dashboard decides when it's done," which is the peeking bug wearing a lab coat.
If fixed horizon: commit to the sample size / duration from the power analysis, and decide now who has authority to say "no, we're not stopping early" when the dashboard looks tempting on day three.
If sequential: confirm what specific guarantee the platform documents. Don't assume "sequential" means "always valid at any time" unless the vendor says so in writing.
Pre declare the metric list: one primary, a short named list of secondary and guardrail metrics. Note whether readouts across this set will use FWER or FDR correction, or neither (and if neither, say why that's acceptable for this test).
Pre declare any segment cuts you intend to report on. If none, say so, and treat everything discovered later as exploratory.

During the run:
Watch the dashboard for operational and guardrail health (crashes, latency, error rates) at any time, that's not peeking, that's monitoring for harm, and it should trigger a stop regardless of the primary metric's state.
Do not act on the primary metric's interim reading unless your monitoring policy explicitly supports it (i.e., you're running a documented always valid method).

At readout:
Read the primary metric against the pre declared decision rule.
Read secondary/guardrail metrics with the pre declared correction applied, not as a free for all scan.
If someone proposes a segment or metric that wasn't pre declared, label it explicitly as post hoc and exploratory in whatever you write up, never let it enter the readout with the same evidentiary weight as the pre declared comparisons.

Produce the artifact.

Write a one page monitoring & multiplicity plan for a hypothetical (or real) experiment, filled in before the experiment launches. It should contain:
Monitoring policy, one sentence: "Fixed horizon of N days / N units, no early stopping" or "Sequential method: name, and the specific guarantee it documents, continuous monitoring permitted."
Metric family, the primary metric (one), the secondary metrics (named list), the guardrails (named list), and which correction (FWER, FDR, or none and why) applies across that set.
Pre declared segments, the specific segment cuts, if any, that will be reported as confirmatory, and the correction applied across them.
Stop for harm rule, the guardrail thresholds that authorize an early stop regardless of the primary metric, independent of the monitoring policy above.
Post hoc handling clause, one sentence committing that anything not listed in 2 or 3 above, if examined later, will be reported as exploratory and followed by a fresh confirmatory test before being acted on.

This artifact is short by design. Its value isn't length, it's that it exists before the data starts coming in, which is the only point at which it can actually prevent the fake win pattern rather than just documenting it after the fact.

Pitfalls.

Watching the dashboard "just to check" and then quietly acting on what you saw. The most common real world version of peeking isn't a formal daily significance check, it's someone glancing at the dashboard, seeing a good number, and deciding informally that the test can "probably wrap up early." The fix isn't willpower; it's structural: if you're on a fixed horizon policy, decide who is allowed to end the test early and make sure the answer is "nobody, for this reason", or move to a documented always valid method if the team genuinely cannot resist checking.

Assuming "our platform has a peeking safe dashboard" without checking what that actually means. Some platforms genuinely ship always valid inference. Some ship interim monitoring boundaries that are only calibrated for a small, fixed number of pre planned checks (which is a real and legitimate but different guarantee than continuous validity). Read the specific claim before relying on it, and don't default to assuming it's mSPRT equivalent just because Optimizely's version is well documented.

Treating a multi armed test (control + several treatments) as a stack of independent two way comparisons with no correction. A three treatment test compared pairwise against control is three comparisons, not one, and it inherits the multiplicity problem exactly as if you'd run three separate experiments. Decide the correction approach before launch, not after seeing which arm won.

Running the guardrail metric list uncorrected and treating any guardrail breach as automatically real. Guardrails deserve a lower bar for action than the primary metric, you want to catch harm quickly, but a large guardrail list, checked at standard alpha, will occasionally flag a guardrail that's actually fine. Distinguish "flagged, worth a closer look" from "confirmed harm, stop now" rather than treating every flagged guardrail as proven.

Letting a post hoc segment win get shipped without a confirmatory follow up. The instinct to declare victory on a compelling segment story is strong, especially when the top line result was disappointing and the segment slice offers a face saving narrative. The discipline is procedural: post hoc findings become the hypothesis for the next experiment, not the evidence that ends this one.

Confusing "we can look at the data" with "we can act on what we see." Nothing in this lesson says the dashboard should be hidden during the run. Looking for operational health, sanity checking the SRM diagnostics from the previous lesson, or simply satisfying curiosity is fine. The corrupting act is specifically stopping the test and treating the interim primary metric result as the final answer outside of a monitoring policy designed to support that.

Terms used.
Peeking: Repeatedly checking a fixed horizon significance test before its planned end, and stopping (or acting on the result) the moment it crosses a significance threshold, which inflates the realized false positive rate well above the nominal alpha the test was calibrated for.
Fixed horizon test: A significance test calibrated under the assumption that the sample size (or duration) is decided in advance and the result is read exactly once, at that predetermined point.
Sequential testing: A family of statistical methods designed to remain valid under continuous or repeated monitoring, rather than being calibrated for a single fixed look. "Sequential" describes the category; specific methods within it can offer different, non interchangeable guarantees.
mSPRT (mixture Sequential Probability Ratio Test): The specific sequential testing method underlying Optimizely Stats Engine, constructed so that the probability of a false positive stays bounded across the entire monitoring history, not just at one look, the basis of its "always valid" property. Documented in Johari, Pekelis & Walsh, "Always Valid Inference" (arXiv:1512.04922).
Always valid p value / confidence interval: A p value or interval whose interpretation remains honest no matter when, or how many times, it is checked during the course of an experiment, the property a fixed horizon test's p value does not have under repeated peeking.
False Discovery Rate (FDR) control: A multiplicity correction approach that bounds the expected proportion of false positives among the comparisons flagged as significant, rather than bounding the probability of any false positive at all. Used inside Optimizely Stats Engine alongside mSPRT based sequential testing.
Family wise error rate (FWER): The probability of making at least one false positive claim across an entire family of comparisons. FWER control methods (the logic behind approaches like Bonferroni correction) tighten the per comparison threshold to bound this probability, at the cost of reduced power per comparison.
Multiple comparisons problem: The general phenomenon that running many statistical comparisons (across metrics, variants, or segments) inflates the chance that at least one will read "significant" from noise alone, unless corrected for.
Multiplicity / fan out: The number of distinct comparisons implied by an experiment's metrics no variants no segments, the surface area across which the multiple comparisons problem accumulates.
Post hoc segment slicing: Examining subgroup results after the fact, without having pre declared the segment as a comparison of interest, the most common practical source of fake wins in experiment programs, because it combines multiplicity (many possible segments) with selection (choosing the one that looks good).
Twyman's law: The observation, from Kohavi, Tang & Xu's Trustworthy Online Controlled Experiments, that any figure which looks particularly interesting or surprising is usually wrong, a caution that applies directly to standout segment or metric results produced by unstructured post hoc exploration.
Pre registration / pre declaration: Committing, before an experiment's data is examined, to the specific metrics, segments, and decision rules that will be treated as confirmatory, the structural discipline that distinguishes a real finding from a fake one discovered by searching after the fact.
Stopping rule: The pre committed condition under which an experiment is ended and acted on, either a fixed horizon reached with no early exceptions, or the specific triggering condition of a documented sequential method.

Going deeper.

Read Johari, Pekelis, Walsh & Kohavi, "Peeking at A/B Tests: Why it matters, and what to do about it" (KDD 2017) for the empirical and formal case that continuous monitoring inflates false positives, including simulated and real examples of how bad the inflation gets under realistic checking behavior.

Read Johari, Pekelis & Walsh, "Always Valid Inference: Bringing Sequential Analysis to A/B Testing" (arXiv:1512.04922) for the underlying theory of mSPRT and what "always valid" precisely means as a mathematical guarantee, worth reading closely before you describe any platform's sequential method as equivalent to it.

Read the multiple comparisons and multiplicity chapters of Kohavi, Tang & Xu, Trustworthy Online Controlled Experiments (Cambridge University Press, 2020) for the organizational patterns around segment fishing and metric fan out, including Twyman's law as a practical heuristic for triaging "too good to be true" results.

Cross reference the previous lesson (L07) on SRM and trust checks: peeking and multiplicity are the two ways a pipeline that is otherwise clean, correct randomization, correct exposure logging, no SRM, can still produce a wrong headline number. Both are about the process of reading the result, not about any defect in the data itself.

Cross reference L06 on p values and the two engines: understanding exactly what alpha promises (and what it does not) is the prerequisite for understanding why repeated looks or repeated comparisons break that promise.


Part 13. Flags Guarded Rollouts And Targeting.

Flags, Guarded Rollouts, Targeting & the Landscape.
Picking the right mechanism: flags deliver, experiments measure, guarded rollouts sit between; plus targeting, holdouts and the current vendor landscape.

Tier: Architect Lesson handle:

Intuition.

Imagine three different jobs, all done with the same physical object: a valve on a pipe.

A plumber installing a new water heater turns the valve to let water flow to the new unit. That's delivery, the valve decides who gets water. A safety inspector turns the same valve open a crack, watches the pressure gauge, and is ready to slam it shut the instant the gauge does something wrong. That's guarded release, the valve is open, but something is watching a number and can reverse the decision. A researcher testing whether a new pipe lining reduces mineral buildup routes half the building's water through the new lining and half through the old one, on purpose, for a fixed six months, so they can measure the difference at the end. That's an experiment, the valve position isn't about safety or convenience, it's about producing a comparison.

Same valve. Three completely different reasons to be turning it.

Software people run this mistake constantly: they see one boolean in one flag management UI, called new checkout flow, being flipped from false to true for an increasing percentage of users, and they assume that one boolean is doing one job. It's rarely doing one job. It might be doing delivery this week (getting code in front of anyone at all, safely), guarded release next week (open further, being watched against a metric, ready to auto revert), and if someone bolts a comparison onto it, an experiment the week after that, three different jobs, three different owners, three different lifetimes, wearing the same UI toggle. Lesson 9 of this guide is about learning to tell which job a given piece of traffic splitting machinery is actually doing, because using the wrong one for the job you actually have produces either false confidence (you thought you learned something causal, you didn't) or unnecessary risk (you thought you were safe, you weren't watching the right thing).

This lesson also widens the lens past the two arm test that's occupied lessons 1 through 8. Not every population split is trying to answer "which is better, on average, across everyone." Some are trying to answer "what's best for this segment" (personalization/targeting) or "what's our cumulative footprint over months" (holdouts) or "is this safe to keep shipping" (guarded rollout), and conflating any of those with a classic A/B test produces a subtly wrong mental model of what the data can tell you.

What's actually happening.

Three questions, three mechanisms.

Every population splitting decision starts with one question: what do you actually need to know or do?
"Who gets this code?", that's a delivery question. The answer is a feature flag: a lookup that returns a value (on/off, or a variant) given some context. It doesn't need randomization to be unbiased, it doesn't need an exposure log for statistical purposes, and it doesn't need a pre declared metric. It needs to be reliable, fast, and reversible.
"Is this safe to keep shipping, and can something automatically stop it if not?", that's a guarded rollout (also called guarded release) question. You still deliver code via a flag, but now the flag's ramp is coupled to live monitoring of guardrail metrics, with an automatic (or human gated) rollback if something regresses.
"Did this change cause an improvement, and by how much?", that's an experiment question, the subject of lessons 1 through 8: fixed random split, exposure logging, a metric decided in advance, a stopping rule, an analysis.

The trap is thinking these are stages of maturity, where every flag should "graduate" from plain flag to guarded rollout to experiment. Some should. Most shouldn't. A flag that hides a backend refactor with no user visible behavior change has no business being an experiment, there's nothing to measure, because both arms should be indistinguishable to the user. A flag that changes copy on a settings page nobody looks at twice doesn't need guarded rollout monitoring, the blast radius is too small to justify the machinery. Matching the mechanism to the actual question is the skill; defaulting to "just make it an experiment, more data is always good" is how organizations end up with hundreds of registered "experiments" that never got analyzed, because most of them were never really experiments to begin with.

A useful discipline: every experiment needs a flag (or equivalent assignment mechanism), almost no flag needs to be an experiment. The flag is necessary infrastructure for the experiment (it's how the two arms actually get served), but it is nowhere near sufficient, and most flags that exist in a codebase are not trying to produce a causal estimate at all, they're doing delivery, or a guarded release, and that's a completely legitimate, complete job on its own.

The branch point is always "what do I need to know," not "how confident do I feel about this change."

Guarded rollout: the hinge between the two poles.

A guarded rollout is worth naming precisely because it sits exactly between "just a flag" and "a real experiment," and conflating it with either side causes real damage.

Mechanically, a guarded rollout looks like a rollout: a flag ramps from a small percentage toward 100%. What makes it guarded is that the ramp is coupled to live measurement of guardrail metrics, error rates, latency, crash rates, a core business metric that must not regress, and the system either alerts a human or automatically reverts the flag if those metrics move the wrong way. LaunchDarkly's current name for this is guarded rollouts: a rollout monitored against metrics during the release, with automatic rollback available on regression, and also on sample ratio mismatch (SRM), if the population arriving at the new code path isn't matching the intended split, that's flagged as untrustworthy on its own, independent of whether any business metric moved. (SRM detection and its root causes are covered in depth in L07; a guarded rollout is one of the places that same SRM check gets used operationally, not just as an experiment trust check.)

The reason this needs its own name, rather than just being called "an experiment with a safety net," is that the goal of a guarded rollout is not a causal estimate. Nobody is trying to learn "how much better is the new checkout flow, quantified, with a confidence interval" from a guarded rollout. The goal is narrower and more urgent: don't let this thing hurt anyone while it ships. That means a guarded rollout can legitimately ramp, 5% today, 25% tomorrow, 100% next week, in a way a real experiment never should, because a ramping population isn't a stable, comparable population for statistical inference (this is the same reason a plain progressive rollout can't be read as an experiment, covered from the flags side in././feature flags and entitlements/ index.md's Lesson 8). A guarded rollout is allowed to move the goalposts because it was never trying to hold them still, it's trying to catch a regression as fast as possible and back out.

Where teams get this wrong in both directions:
Treating a guarded rollout's dashboard numbers as if they were an experiment result. "We ramped to 100% over two weeks and conversion looks up 3%, therefore the change caused a 3% lift", no. The population wasn't fixed, there was no pre declared metric or stopping rule, and self selection by ramp timing (early adopters vs. laggards can differ systematically) contaminates the comparison. If you want that causal number, run an actual experiment, potentially after the guarded rollout has already proven the change is safe.
Treating a real experiment as if it doesn't need a safety net. A fixed 50/50 split held for two weeks can still ship a bug that spikes error rates in the treatment arm. Guardrail metrics belong in experiments too (see L04), the difference is that in an experiment, guardrail monitoring is a parallel safety check running alongside a statistical analysis that's holding still, whereas in a guarded rollout, the metric monitoring is the whole point and there's no separate statistical analysis waiting at the end.

One flag, three lifetimes stapled end to end, but note the arrows are optional, not mandatory: plenty of flags stop after stage one, and plenty of guarded rollouts never become an experiment at all.

Targeting and personalization: a different question entirely.

Experimentation asks "on average, across the population, which arm wins." Targeting (also called personalization when it's automated and per user) asks a different question: "what's best for this segment, and can we just serve each segment its optimum directly, no comparison needed once we know the answer." These aren't competing techniques, targeting is usually downstream of experimentation. You run an experiment, discover the effect differs by segment (new users respond differently than returning users, mobile differs from desktop, a pricing tier responds differently than another), and then you use targeting rules to serve the winning variant only to the segment where it actually wins, rather than shipping a single population average "winner" that's secretly a loss for some segment and a bigger than average win for another that just average out to positive.

The place this goes wrong is when segment level slicing gets treated as more experiments than were actually run. If you split your experiment results by ten different segments after the fact, looking for "which segment is this actually a win for," you've reopened the multiple comparisons problem from L08, ten comparisons, each with its own chance of a false positive, and "it won in the segment I checked" is a very different statement from "it won, and we pre declared we'd check that segment." Legitimate segment level personalization is planned in advance (you decide before the test that segment is a variable you care about, ideally with a large enough sample in each segment to have power to detect an effect there), not discovered by slicing after the fact and picking the slice that looks good.

Holdouts: measuring cumulative impact, not one change.

A single experiment measures one change's isolated effect. But teams ship dozens of small changes over a quarter, and a natural question emerges that no single experiment answers: what was the total effect of all this work, combined? Each individual change might have shown a small, barely significant lift, but do those lifts actually compound, or do some of them cancel each other out, or was the whole quarter's work actually a wash once interaction effects and regression to the mean are accounted for?

A holdout answers this by carving out a slice of the population, often small, like 1 5%, and withholding an entire stream of changes from it for an extended period (a quarter, sometimes longer), while everyone else gets each change as it ships and wins. At the end of the period, you compare the holdout group (frozen at the old experience) against everyone else (who's received the accumulated stream of shipped changes) to get a real, compounding, cumulative impact number, a very different thing from summing up each experiment's individually reported lift.

This has become a shipped, first class primitive rather than a purely manual practice. Optimizely shipped local holdouts in 2026, a holdout scoped to specific flag rules rather than an entire project, meaning a team can hold back a slice of traffic from one feature area's rollout stream without having to withhold that slice from every other feature shipping across the whole product. Amplitude Experiment lists holdouts, alongside mutual exclusion groups, among its built in primitives.

Mutual exclusion is the companion concept: when two experiments are running concurrently and could plausibly interact (a checkout flow test and a pricing display test both touching the same purchase funnel, for instance), you don't want the same user landing in both, because then you can't tell whether an effect came from one change, the other, or their interaction. A mutual exclusion group guarantees a user assigned into one experiment in the group is excluded from the others in that group, trading some statistical power (fewer users available per experiment) for a clean guarantee that concurrent experiments aren't contaminating each other. Where interaction between two changes is actually the interesting question (does the new checkout flow perform differently under the new pricing display?), a full factorial design, deliberately crossing both treatments and measuring the interaction term, is the right tool, and it's a genuinely different design decision than either running them independently or mutually excluding them; which one to reach for is a judgment call worth involving someone with real experimentation design experience in, not something to improvise on a whim.

A single change's journey from silent code to a number that answers "did this quarter's work, in aggregate, actually help."

The workflow (copy this).
Ask "what do I need to know or do" before picking a mechanism. Write it down in one sentence: "I need to ship this safely" vs. "I need to prove this is better" vs. "I need to know what a whole stream of changes added up to."
If the answer is delivery only, a plain feature flag, ramp on judgment, no metric contract, delete once fully shipped or reverted.
If the blast radius justifies it, wire the rollout to guardrail metrics and an auto rollback path (a guarded rollout), decide the guardrail thresholds before ramping, same discipline as an experiment's pre declared metric, but the goal here is "don't let this hurt anyone," not "produce a causal estimate."
If you need a causal number, run the actual experiment machinery from lessons 1 8, fixed split, exposure logging, pre declared metric, no peeking, analyzed properly.
If segment level differences matter, plan them in advance as part of the experiment design, with enough sample per segment to have real power, don't discover "wins in segment X" by post hoc slicing.
If two experiments could plausibly interact, either mutually exclude them or deliberately design a factorial test, don't let them silently overlap and hope nothing correlates.
If the org needs to know the cumulative effect of a stream of changes, stand up a holdout, decide its size, its scope (project wide or scoped to one feature area), and its measurement period up front, and protect it from being quietly eroded by "just this once" exceptions.
Name an owner and a lifetime for whichever mechanism you picked. A plain flag's owner is usually the shipping engineer and its lifetime is days to weeks. A guarded rollout's owner is often on call/release management and its lifetime is the ramp window. An experiment's owner is typically product/data science and its lifetime is the pre declared analysis window. A holdout's owner is usually a program level lead and its lifetime is a quarter or longer, the longest lived of the four, which is exactly why it needs the most deliberate protection from erosion.

Produce the artifact.

Write a short mechanism selection note before building the flag. It forces the "what do I actually need" question into writing instead of defaulting to whatever tool is already open.

Pitfalls.
Reading a guarded rollout's ramping dashboard as a causal result. The population isn't fixed, there's no pre declared metric or stopping rule, and self selection by ramp timing contaminates any "before vs. after" story. A guarded rollout answers "is this safe," not "is this better, by how much."
Skipping the guarded rollout stage entirely for a large blast radius change because "we're going to run a full experiment anyway." An experiment's fixed 50/50 split can still ship a live bug to half your users for the length of the analysis window, guardrail monitoring belongs alongside the experiment, not instead of a safety net.
Post hoc segment slicing dressed up as personalization insight. Checking ten segments after the results are in and reporting the one that looks like a win reopens the multiple comparisons problem from L08 under a different name.
Letting concurrent experiments overlap without mutual exclusion or a deliberate factorial design, then being unable to tell whether an observed effect came from one change, the other, or their interaction.
Letting a holdout quietly erode. "Just this once" exceptions that leak a shipped change into the holdout population destroy the entire point of it, a holdout is only useful if it's actually held out for its whole measurement period.
Using stale vendor names. Writing "Google Optimize," "Optimizely Full Stack," or plain "Split.io" as if they're current products signals the writer hasn't checked recently, see the landscape section below for current names.
Assuming every flag should "graduate" through all three stages. Most flags are plain delivery flags for their whole life and that's correct, forcing every change through a guarded rollout or a full experiment because "more rigor is always better" burns program capacity on changes that don't need it.

Terms used.
Feature flag, a lookup that returns a value given context; the shared plumbing under all three mechanisms in this lesson. Full treatment in././feature flags and entitlements/ index.md.
Guarded rollout / guarded release, a flag rollout whose ramp is coupled to live guardrail metric monitoring, with automatic or human gated rollback on regression or SRM; current term as used by LaunchDarkly.
Targeting, serving different flag values or variants to different segments based on rules, rather than a single population wide value.
Personalization, automated, often per user targeting, typically informed by prior experiment results showing an effect differs by segment.
Holdout, a slice of the population deliberately withheld from a stream of shipped changes for an extended period, used to measure cumulative impact rather than any single change's effect.
Local holdout, a holdout scoped to specific flag rules or a feature area rather than an entire project; shipped by Optimizely in 2026.
Mutual exclusion, a guarantee that a user assigned to one experiment in a defined group is excluded from the others in that group, preventing interaction contamination.
Factorial design, an experiment design that deliberately crosses two or more treatments to measure their interaction effect, rather than excluding them from overlapping.
OpenFeature, a vendor neutral feature flagging API specification; a CNCF project accepted 17 June 2022 and promoted to Incubating maturity 21 November 2023, licensed Apache 2.0.

Going deeper.
The flag mechanics side of this lesson, flag taxonomy, targeting/segment rules, rollout and kill switch patterns, and flag debt/cleanup, is covered in full in././feature flags and entitlements/ index.md, whose own Lesson 8 is the mirror of this lesson from the flags side. This lesson deliberately doesn't re derive that material; it exists to sharpen the boundary between "delivering code" and "measuring an effect."
Current vendor landscape, useful for recognizing what a tool is actually built to do rather than assuming from an old blog post: Google Optimize and Optimize 360 were sunset 30 September 2023 and no longer exist. Optimizely Feature Experimentation is the current name for what used to be Optimizely Full Stack (legacy Full Stack sunset 29 July 2024); Optimizely's browser side product is Optimizely Web Experimentation, and Optimizely shipped local holdouts in 2026. Harness Feature Management & Experimentation (FME) is the product formerly sold as Split.io, following Harness's acquisition of Split.io in June 2024, the split.io brand still surfaces in places, but the product is sold as Harness FME. Eppo by Datadog is the current name following Datadog's acquisition of Eppo on 5 May 2025, folded into Datadog's product analytics/RUM/session replay suite. Statsig was acquired by OpenAI for roughly $1.1B (all stock), announced 2 September 2025; then in May 2026, Amplitude took over the Statsig brand, platform and customer base while the Statsig engineering team remained at OpenAI, meaning the commercial product and the team that built it are no longer the same organization. What happens to the Statsig brand or platform beyond that handover is not settled publicly and shouldn't be asserted either way.
OpenFeature, a CNCF project (accepted 17 June 2022, Incubating maturity since 21 November 2023, Apache 2.0), is worth knowing about as a category marker: it's an attempt at a vendor neutral flag evaluation API so application code doesn't have to hard wire itself to one vendor's SDK shape. No specific spec version is asserted here, check current CNCF materials directly if you need one.
Whether native, first party experimentation exists inside a given analytics platform (for example, whether GA4 has it) changes often enough, and sources on it conflict often enough, that this guide deliberately doesn't assert a current answer, verify directly against the vendor's current documentation before relying on it.

Check yourself.
A team has a flag ramping a new search ranking algorithm from 5% to 100% over three weeks, with dashboards watching latency and null result rate, and an automatic revert if either regresses. Is this an experiment? What is it, and what question does it actually answer?
Why does "every experiment needs a flag, but almost no flag needs to be an experiment" matter as a default posture for a team deciding how to ship a change?
A PM wants to know "which segment did our redesign actually help," and proposes slicing the completed experiment's results by browser, device, signup cohort, and geography after the results come in, then reporting the best looking slice. What's wrong with this, and what should have happened instead?
What's the difference between what a holdout measures and what a single experiment measures, and why would local holdouts (scoped to one feature area's flag rules) be more useful to a team than one project wide holdout?
Two teams are each running an experiment on the same checkout funnel in the same month, one testing a new payment method order, one testing new trust badges. What's the risk of running them without any coordination, and what are the two legitimate ways to handle it?

Answers
Not an experiment, it's a guarded rollout. It answers "is this safe to keep shipping," not "how much better is it, with statistical confidence." The ramping population and lack of a fixed split or pre declared metric mean any apparent before/after change in a business metric during that ramp isn't a valid causal estimate; the guardrail monitoring is there purely to catch a regression and revert.
It keeps teams from either under instrumenting real causal questions (skipping exposure logging or a fixed split when they actually needed a defensible number) or over instrumenting routine delivery (forcing every low stakes flag through full experiment machinery it doesn't need). The flag is necessary plumbing either way, but treating "we have a flag" as equivalent to "we're running a valid experiment" is the exact mistake this lesson and its flags guide mirror are aimed at.
This is post hoc segment slicing, reopening the multiple comparisons problem after the fact by checking many segments and reporting whichever one looks best, which is very likely to surface a false positive by chance alone. Segment level analysis should be planned before the test, with enough sample size per segment to have real statistical power to detect an effect there, not discovered by trawling the results afterward.
A single experiment measures the isolated effect of one change against a fixed control, over a bounded analysis window. A holdout measures the cumulative, compounding effect of an entire stream of changes shipped over an extended period, by comparing a slice frozen at the old experience against everyone else who received the accumulated stream. A local holdout scoped to one feature area lets a team measure that feature area's cumulative impact without having to withhold traffic from every other feature shipping across the whole product at the same time, a project wide holdout would force a much bigger, blunter tradeoff.
The risk is contamination/interaction: a user landing in both experiments makes it impossible to tell whether an observed effect on checkout completion came from the payment method change, the trust badge change, or their interaction, and worse, if the changes genuinely interact, each experiment's individual result could be quietly biased by the other running underneath it. The two legitimate fixes are (a) mutual exclusion, guarantee a user assigned to one experiment is excluded from the other, at the cost of some statistical power for each, or (b) a deliberate factorial design that crosses both treatments on purpose and estimates the interaction term explicitly, if the interaction itself is the interesting question.

TL;DR.
A feature flag decides who gets the code; an experiment estimates what the change caused. Every experiment needs a flag; almost no flag needs to be an experiment.
A guarded rollout (LaunchDarkly's term: guarded rollouts) sits between the two, a ramping flag monitored against guardrail metrics with automatic or human gated rollback on regression or SRM. Its goal is safety, not a causal estimate, and its population isn't fixed, so its dashboards should never be read as an experiment result.
Targeting/personalization asks "what's best for this segment," usually informed by prior experiment results showing an effect differs by segment, plan segment level splits in advance, don't discover them by slicing results after the fact.
Holdouts measure cumulative impact of a whole stream of changes, not one change's effect; Optimizely shipped local holdouts in 2026, scoped to a feature area's flag rules rather than an entire project, and Amplitude Experiment lists holdouts and mutual exclusion groups among its built ins.
Mutual exclusion prevents concurrent experiments from contaminating each other by excluding overlap; a factorial design is the alternative when the interaction between two treatments is itself the interesting question.
Use current vendor names: Google Optimize/Optimize 360 (sunset Sept 2023), Optimizely Feature Experimentation and Optimizely Web Experimentation (Full Stack sunset July 2024), Harness Feature Management & Experimentation (post Split.io acquisition, June 2024), Eppo by Datadog (acquired May 2025), and Statsig, acquired by OpenAI (announced Sept 2025), with Amplitude taking over the Statsig brand, platform and customer base in May 2026 while the engineering team stayed at OpenAI. OpenFeature is a CNCF project (Incubating since Nov 2023, Apache 2.0) worth knowing as a vendor neutral category marker.
For the flag mechanics detail behind all of this, taxonomy, targeting rules, rollout/kill switch patterns, flag debt, see././feature flags and entitlements/ index.md, whose own Lesson 8 mirrors this one from the flags side.


Part 14. Judgment And Organisational Reality.

Judgment: Deciding, and Being Wrong Well.
When not to experiment, the time based threats to validity, turning results into decisions, and the organisational failure modes that misread good data.

Tier: Architect Lesson handle: A one page experiment charter, hypothesis, OEC, decision rule and pre registered stopping point, plus a decision memo that turns a finished result into a ship/hold/kill call using cost, risk and reversibility, not the delta alone.

Intuition.

Picture a ship's captain who has just been handed a chart, a sextant, nine years of navigation training, and a storm on the horizon. Everything in the previous nine rungs of this guide taught you to use the sextant correctly, how to take a reading, how to know if the instrument is miscalibrated, how to avoid reading it while the ship is still pitching. This rung is the one where you decide whether to take the reading at all, and, once you have it, whether to trust it enough to change course.

A captain who takes a sextant reading every time the ship moves an inch is not more careful than one who reads it at planned intervals, they are seasick and useless, drowning in noise they mistake for information. A captain who refuses to change course because "the last three readings all agreed" when those readings were taken in the same five minutes during a lull has not learned anything about the voyage, only about the lull. And a captain who takes a reading, doesn't like what it says, and quietly orders the navigator to take it again until it says something better is not navigating. They are producing paperwork that will sink the ship on schedule instead of early.

The nine rungs before this one are the instrument. This rung is judgment: knowing when the instrument is the wrong tool for the question, knowing that a single reading taken at the wrong moment can be technically correct and still misleading, and knowing what to do with a reading you don't like. Kohavi, Tang and Xu's Trustworthy Online Controlled Experiments, the field's shared reference, spends its first nine tenths on the machinery and its last chapters on exactly this: an experimentation program is judged not by how many tests it ran, but by how many bad ships it kept in harbor and how honestly it read the ones it sent out.

What's actually happening.

The decision not to experiment.

An A/B test is not free. It costs engineering time to build two code paths, calendar time to reach a sample size, opportunity cost on the traffic that could have tested something else, and, this is the part people skip, organisational trust, because every test that gets run and then ignored, re run, or explained away teaches the organisation that testing is theatre. Before you spend any of that, ask whether an experiment is even the right tool for the question. There are five recurring reasons it is not.

Thin traffic. If you cannot reach a powered sample size in a defensible amount of calendar time, the arithmetic from rung 5 says six months for an effect any stakeholder would call "worth doing", you do not have an experiment, you have a delay with statistics attached. Either find a proxy metric with enough volume to power a shorter test, aggregate across a longer time horizon deliberately (not by peeking, see rung 8), or accept that this decision has to be made on reasoning, not data, and say so out loud rather than pretending an underpowered test provides evidence.

Effects too small to matter. Rung 5 taught you to compute the minimum detectable effect. Rung 10 asks the harder question: even if you could detect a 0.1% lift, do you care? A test that is powered to see something is not automatically a test worth running, if the smallest effect worth shipping is 2% and the smallest effect you could detect is 0.1%, you are spending traffic to resolve a question nobody asked. The threshold for "worth it" is a business judgment, not a statistical one, and it should be set before the test, not invented afterward to justify a result you already have.

One way doors. Jeff Bezos's framing of reversible ("two way door") versus irreversible ("one way door") decisions applies directly here. An experiment is a superb tool for a two way door: ship it, measure it, and if it's wrong, revert the flag. It is a poor tool, or at least an insufficient one, for a one way door: deleting a customer's data permanently, an irreversible pricing commitment communicated externally, a brand repositioning, a decision that changes what data you are legally able to collect going forward. For a one way door, run the experiment if you can, but treat the OEC delta as one input into a decision that also requires judgment, legal review, and the humility to know that a green metric two weeks after an irreversible action tells you almost nothing about the two year consequence.

Legal or ethical constraints. Some experiments should not run regardless of what they would teach you. Withholding a safety relevant feature from a control group to measure its effect, testing a dark pattern to see how much revenue it extracts before you get complaints, running a price discrimination test in a jurisdiction where it is illegal, or randomising a population in a way that creates disparate exposure to something predictably harmful, these are not experiments with weak power, they are experiments that should not happen. This is a case where "let the data decide" is the wrong instinct because the harm is in the act of testing, not just the act of shipping. If a proposed test needs a lawyer or an ethics reviewer before it needs a statistician, get the lawyer first.

Decisions that would not change on either outcome. This is the most common and most quietly wasteful reason to skip an experiment. Ask, before you build anything: "if the treatment wins, do we ship it? If it loses, do we abandon it?" If the answer to either question is "we'd ship/keep it anyway," you do not need an experiment, you need to make the decision and move on. This happens constantly with compliance changes, security fixes, accessibility remediations, and anything mandated by a partner contract. Running an A/B test on whether a required accessibility fix "hurts conversion" is not rigor, it is a stalling tactic dressed up as one, and everyone downstream can tell.

Threats to validity that only appear over time.

Everything through rung 8 assumed a test's effect is stable across its run, that day 3's lift predicts day 10's lift, aside from noise. That assumption is frequently false, and it fails in patterns senior enough to have names.

Novelty effects. A change that is visually or functionally different gets attention simply because it is new. Users click the redesigned button because it's unfamiliar and they're curious, not because it's better. This produces an inflated positive effect early in the test that decays as the change becomes the new normal. Left uncorrected, a short test on a novel UI change reads as a bigger win than it will sustain.

Primacy effects. The mirror image: a change that disrupts a learned habit produces an artificially negative effect early on, because users are momentarily worse at using the product while their muscle memory catches up, even though the change is genuinely better once they adjust. A short test on a habit breaking redesign can read as a loss that would have become a win.

Carryover effects. A prior experiment can contaminate the next one. If a user was in the treatment arm of last month's pricing experiment, they may behave differently in this month's checkout experiment even after that pricing test has ended, because their expectations, their trust, or their account state was permanently altered. This is especially severe when experiments touch overlapping populations without a clean re randomisation between them, or when a "losing" treatment from a prior test left a persistent side effect (a support ticket, a refund, a changed price they still remember) that the next test's randomisation cannot erase.

Seasonality and day of week effects. Behaviour on a Tuesday afternoon is not behaviour on a Saturday night, and December is not July. A test that runs for exactly five days will systematically over or under represent whichever days it happened to catch. A test that starts on a promotional weekend measures the promotion as much as the treatment. The fix is boring and non negotiable: run for whole week multiples so every day of week is represented proportionally, and be explicit about whether the result should be expected to generalise outside the season it was measured in.

The shape common to all four: a short read of the effect over time can be systematically wrong in a predictable direction, not just noisy. That's the distinction that matters, noise averages out with more data, but a novelty effect doesn't average out, it decays, and reading it early mistakes the decay curve for the flat truth.

Designs that counter these threats:
Burn in periods. Deliberately exclude an initial window of the experiment's data from analysis, run the test for the full duration but only count metrics after the first, say, several days once novelty/primacy has plausibly settled. The cost is that you throw away real traffic and extend the calendar time before you have a usable answer; the benefit is that the number you do read is closer to the steady state truth.
Re randomisation between sequential experiments. When a new test follows one that touched the same surface or population, re randomise assignment rather than reusing the prior test's buckets, so a user's history in test A doesn't correlate with their arm in test B. This doesn't erase carryover in the user's behaviour, but it stops carryover in the user's assignment from silently correlating two tests' results.
Long run holdouts. Hold a slice of traffic out of a shipped change (or a family of shipped changes) for months, not days, specifically to measure whether an effect that looked good at 14 days is still there at 90, and to catch effects, positive or negative, that only accumulate slowly (habit formation, trust erosion, word of mouth). Rung 9 covered holdouts as a delivery side primitive that vendors now ship natively; here they are the validity tool for exactly the decay and accumulation patterns a two week test cannot see.

Turning a result into a decision.

The single biggest judgment failure at this rung is treating the OEC delta as the decision. It is an input to the decision, not the decision itself. A defensible call weighs three things beyond the delta:

Cost. What does shipping cost, engineering time to productionise the winning variant, ongoing maintenance of a more complex code path, support burden from a UX change, infrastructure cost from a heavier feature? A statistically significant +0.3% lift that requires a permanent doubling of a service's complexity may not be worth shipping even though it "won."

Risk. What is the downside if the effect doesn't replicate, if it was novelty inflated, or if it interacts badly with something you haven't tested yet? A guardrail metric that moved in the wrong direction, even if not the primary metric and even if the OEC won, is a risk signal that should weigh against shipping, this is the "kill a significant win because a guardrail moved" case, and it is not timidity, it is exactly what guardrails are for (rung 4). Conversely, a flat OEC result with all guardrails clean and low downside risk can be a perfectly good reason to ship anyway, if there's a maintenance, consistency, or technical debt reason to do so, "ship a flat result because it's cheaper to maintain going forward" is a legitimate, honest call, as long as it's labelled as a maintenance decision and not dressed up as a data driven win.

Reversibility. How expensive is it to undo this if you're wrong? A flag gated UI change is cheap to revert; a database migration that a winning treatment depended on, or a public API contract change, is not. The more reversible the decision, the more you can afford to ship on a modest but real positive signal and let the long run holdout confirm it; the less reversible, the higher the bar the evidence needs to clear before you commit.

None of this replaces the statistics, you still need SRM clean, guardrails checked, a legitimate stopping rule respected, and an interval you can read (rungs 6 8). What changes at this rung is that "the number was significant" stops being the end of the sentence.

Note the one hard rule embedded in that diagram: rerun with a new design is only legitimate when the design was flawed, wrong metric, contaminated population, genuinely underpowered, never when the design was sound and you simply didn't like the answer. That distinction is the difference between good experimental hygiene and the first organisational failure mode below.

Organisational failure modes.

The statistics in rungs 1 9 are, on their own, close to bulletproof when applied correctly. Almost every experimentation program that goes wrong does so not because the maths was wrong, but because people around the maths behaved in one of a small number of predictable, well documented ways.

HARKing (Hypothesising After Results are Known). You run a test, it doesn't move the metric you expected, but it does move some other metric you notice while poking around the dashboard. You then write up the result as if that other metric had been the hypothesis all along. The tell is a write up whose stated hypothesis suspiciously matches whatever happened to be significant. The fix is procedural, not moral: the hypothesis and OEC are written down and timestamped before the test launches (pre registration), so there is a record to check the final write up against.

Rerunning until it wins. A test comes back flat or negative. Rather than accepting that, the team tweaks something small, a different date range, a slightly different segment, a different metric definition, and reruns it, repeating until a version comes back positive, then reports that one. Because of the multiple comparisons math from rung 8, if you try enough variations of a question, one will eventually cross a significance threshold by chance alone even with no real effect. The fix is the same pre registration discipline: the metric, the population, and the analysis plan are fixed before the data comes in, and any deviation from that plan in the write up has to be disclosed and justified, not silently substituted.

Quietly shipping a known loser. The test lost, or a guardrail moved, and the team ships it anyway without surfacing that fact, because the launch was already announced, because reverting is embarrassing, or because a stakeholder wants it regardless of what the data says. This isn't a statistical failure, it's an integrity one, and the only real defence is a house norm that a losing or guardrail violating result gets written up and circulated with the same rigor as a winning one, so shipping over it is a visible decision rather than a silent one.

Reading a post hoc segment as if it were the test. The overall result is flat, but "it worked for mobile users in Canada" turns up in the segment breakdown, and that becomes the headline. Rung 8 already covered why this inflates false positives mathematically; the organisational version of the failure is presenting an exploratory finding with the confidence of a confirmed one. The fix: post hoc segments are hypotheses for the next pre registered test, not results of this one.

Treating a p value as the probability of being right. Covered mechanically in rung 6, but it recurs constantly at the decision making layer specifically because it sounds so natural in a sentence: "we're 95% confident this is better." A p value below 0.05 does not mean there's a 95% chance the treatment is better, it means the observed data would be unusual if there were truly no effect. Decision makers who treat "significant" as "certainly true and certainly large" will systematically overweight thin wins and underweight the possibility that a significant result is still a small, fragile, or novelty inflated one.

Using experiments as political cover. A decision has already been made for other reasons, a leader's preference, a roadmap commitment, a partner obligation, and a test is run afterward not to inform the decision but to produce a document that can be pointed to if the decision is later questioned. The tell is a test whose outcome, win or lose, would not have changed what shipped; this is the mirror image of the "decisions that would not change on either outcome" case from the top of this lesson, except here the dishonesty is that the test was run and its result publicised as if it had been decision relevant. The only real fix is cultural: an experimentation program has to be willing, visibly and repeatedly, to kill things leadership liked and ship things nobody expected, the moment it stops doing that, everyone correctly concludes the tests are theatre and stops trusting the ones that are real.

House standards, and their honest cost.

None of the failure modes above are solved by telling people to be more careful. They're solved by structure that makes the careless version harder to do than the honest version. Four standards do most of the work, and each one has a real cost that's worth naming rather than pretending it's free.

Pre registered hypothesis and OEC. Write the hypothesis, the OEC, and the guardrails down before the test launches, in a place other people can see and that has a timestamp. Cost: it's slower, you can't launch the moment the code is ready, you have to stop and commit to a claim in writing, and it removes the flexibility to quietly redefine success after seeing the data. That friction is the point.

Mandatory trust checks. No result is read until SRM is checked and guardrails are reviewed, full stop, no exceptions for urgent launches. Cost: it adds a step, sometimes a person, to every single experiment regardless of how obviously fine it looks, and it will occasionally delay a launch that turns out to have been fine all along. The alternative, skipping the check "just this once" for the urgent ones, is precisely how untrustworthy results ship, because the urgent ones are disproportionately the ones under pressure to be read fast and read favourably.

A fixed early stopping rule. Either commit to a fixed horizon and don't look until it's over, or commit to a genuinely always valid sequential method (rung 8) and follow its stopping rule exactly, no discretionary stopping either way. Cost: fixed horizon tests waste calendar time when the effect is obviously enormous or obviously nothing well before the horizon; sequential methods require tooling and statistical sophistication a small team may not have built. Pick one, in writing, before you need it, so nobody is choosing a stopping point in the moment they're most tempted to choose favourably.

An owner for metric definitions. One person or team owns the canonical definition of each metric that experiments are decided on, what counts as a "conversion," what the denominator of a ratio metric is, how a session is bounded, and every experiment that claims to move that metric uses that definition, not a local reinterpretation. Cost: it's a bottleneck. Teams that want to move fast will chafe at needing sign off on a metric definition, and the owner becomes a real dependency other teams have to plan around. The alternative, every team defining "conversion" slightly differently, produces a portfolio of experiment results that cannot be compared to each other, which quietly destroys the entire point of running experiments as a program rather than as one off analyses.

Each of these standards is a deliberate trade of speed for trust. An organisation that adopts none of them will run experiments faster and believe fewer of the results. The honest pitch for adopting them is not "this makes experimentation better", it's "this is what it costs to make experimentation mean something."

The workflow (copy this).

Step 1: Gate the proposal before writing any code.
Run the proposed test through the five checks, traffic sufficiency, effect size relevance, reversibility, legal/ethical clearance, decision relevance. If any check fails, stop and record why in one sentence rather than silently building it anyway.

Step 2: Pre register the charter.
Before launch, write down: the hypothesis in plain language, the OEC and its guardrails (rung 4), the target sample size and calendar duration (rung 5), and the stopping rule you will use (fixed horizon or a named always valid method, rung 8). Timestamp it somewhere other people can see.

Step 3: Design against the time based threats you expect.
If the change is visually novel or breaks a habit, plan a burn in period and say in advance how many days of data you will discard. If the test follows a related recent test on overlapping population, plan explicit re randomisation. If the effect matters over months, plan the long run holdout now, not after the two week read looks good.

Step 4: Run the trust checks before reading anything else.
SRM first (rung 7), guardrails second, stopping rule adherence third. If any of these fail, the result is not read, full stop, regardless of deadline pressure.

Step 5: Convert the number into a decision, not a headline.
State the OEC delta and its interval, then separately state cost, risk and reversibility. Write the decision, ship, ship with monitoring, kill, rerun with a new pre registered design, or declare undecidable, and make sure the write up would look the same whether the number is a win or a loss.

Step 6: Circulate losses and guardrail violations with the same visibility as wins.
If a stakeholder ships over a losing or guardrail violating result, that decision is recorded as a decision, not buried.

Produce the artifact.

Pitfalls.

Pitfall 1: Treating "we ran a test" as inherently rigorous.
The tell: a team cites "we A/B tested it" as if the phrase alone settles the argument, without anyone able to state the pre registered hypothesis, the OEC, or whether trust checks passed.
Fix: require the charter (Section 2 above) to exist and be dated before launch. If nobody can produce it, the test's result is not evidence of anything beyond "a change was shipped and something happened."

Pitfall 2: Reading a short test on a novel or habit breaking change and taking the number at face value.
The tell: a visually striking redesign shows a strong early lift, ships immediately, and the lift quietly vanishes over the following month with nobody connecting the dots.
Fix: for changes likely to trigger novelty or primacy effects, plan a burn in period and, for anything consequential, a long run holdout before you launch, not as a postmortem after the win evaporates.

Pitfall 3: Confusing "reversible" with "cheap."
The tell: a team treats every flag gated change as low stakes because it can technically be reverted, without accounting for the customers who already changed behaviour, the support tickets already filed, or the trust already spent by the time anyone notices the guardrail moved.
Fix: reversibility is about the code path, not the consequences. Weight risk and cost independently of whether a flag can be flipped back.

Pitfall 4: Rerunning a test until it wins, and calling it "iterating."
The tell: a flat or negative result is followed by a slightly different version of the same test, repeated until one version clears significance, with no written record of the ones that didn't.
Fix: pre registration with a timestamp makes this visible, if the write up's stated hypothesis doesn't match what was registered before launch, or if there's no record of the prior attempts, that's the tell to escalate.

Pitfall 5: Letting a post hoc segment become the story.
The tell: the overall result is flat, but a slide highlights "+12% for new users on mobile" as though that were the finding, without disclosing how many other segments were checked.
Fix: post hoc segments are hypotheses for a new pre registered test, not conclusions of this one. State the number of segments examined alongside any segment result that gets promoted.

Pitfall 6: Using a p value as a size estimate.
The tell: "it's significant, so it's a big win", conflating statistical significance with practical significance, and greenlighting a costly rollout on a thin, fragile effect because the p value cleared 0.05.
Fix: read the interval's width and the OEC's practical magnitude (rung 6) before deciding cost is justified, not just the significance flag.

Pitfall 7: Running an experiment whose outcome was never going to change the decision.
The tell: a launch was already committed to before the test ran, and the test's real function turns out to be a defensible looking document rather than an input to a live choice.
Fix: ask "would we ship this if it lost?" before building the test. If the honest answer is yes regardless, skip the test and make the call directly, running it anyway spends traffic and trust to produce cover, not information.

Pitfall 8: Adopting house standards as slogans instead of structure.
The tell: the team says "we pre register everything" but there's no actual timestamped document anyone can point to, or "we always check SRM" but no one can say what the chi squared threshold was on the last five launches.
Fix: each standard in this lesson needs an artifact and a place it lives, a charter document, a dashboard, a named owner, not just a stated norm. A standard nobody can audit is a slogan.

Terms used.
Novelty effect: an inflated, temporary positive response to a change caused by its unfamiliarity rather than its actual merit; decays as users habituate.
Primacy effect: an artificially suppressed early response to a change that disrupts a learned habit, even when the change is genuinely an improvement once users adjust.
Carryover effect: contamination of a later experiment's result caused by a user's prior participation in an earlier, related experiment, either through lingering behavioural change or, in the assignment mechanism, through reused bucketing.
Burn in period: a window of data at the start of an experiment that is deliberately excluded from analysis, used to let novelty and primacy effects settle before the read is taken.
Re randomisation: assigning users to a fresh random bucket for a new experiment rather than reusing a prior experiment's assignment, to prevent a user's arm in one test from correlating with their arm in another.
Long run holdout: a slice of traffic kept out of a shipped change for an extended period (months, not days) specifically to confirm that a short term effect persists, decays, or reverses.
One way door: a decision that is difficult or impossible to reverse once made; contrasted with a two way door, a decision that is cheap to undo. The distinction governs how much weight a single experiment's result should carry.
HARKing: Hypothesising After the Results are Known, presenting a hypothesis as though it were formed before the data, when it was actually written to match a result already observed.
Pre registration: the practice of writing down and timestamping the hypothesis, OEC, guardrails, and analysis plan before an experiment launches, so the final write up can be checked against a fixed prior commitment.
Guardrail violation: a case where a non primary metric that must not degrade (latency, error rate, unsubscribes) moves in the wrong direction during a test, regardless of whether the primary/OEC metric won.
OEC delta: the observed difference in the Overall Evaluation Criterion between treatment and control; an input to a ship/kill decision, not the decision itself.
Twyman's law: any figure that looks interesting or unusually good is probably wrong; a working reflex for treating a surprising result as a prompt to check the pipeline before believing it.

Going deeper.

Read: Kohavi, Tang & Xu, Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing (Cambridge University Press, 2020, ISBN 978 1 108 72426 5). This is the field's shared reference and the direct source for the OEC, carryover effects, and Twyman's law used throughout this guide. The later chapters are written specifically for the judgment questions in this lesson, when experimentation is the wrong tool, and how organisations misread results they don't want to hear.

Read: Johari, Pekelis & Walsh, "Always Valid Inference: Bringing Sequential Analysis to A/B Testing" (arXiv:1512.04922) and Johari et al., "Peeking at A/B Tests" (KDD 2017), both cited in rung 8, are worth revisiting here specifically for their framing of why a fixed stopping rule matters organisationally, not just statistically: the incentive to peek is strongest exactly when a result is inconvenient, which is when discipline matters most.

Practice: Take a real or recent experiment from your own work and write the full charter in Section 2's format retroactively, honestly. If you can't reconstruct a hypothesis that predates the result, or can't say what the stopping rule was, that's diagnostic, it names precisely which house standard your process is missing.

Practice: Pick one shipped change you were involved in that you believe was correct, and argue the case for not shipping it using the cost/risk/reversibility framework from this lesson, as rigorously as you can. This is not an exercise in reversing your opinion, it's an exercise in noticing whether your original decision actually weighed those three factors or just followed the OEC delta.

Bridge to the whole guide: This rung is the only one that requires all nine before it. Return to the concepts map's Rung 1 framing, an experiment is a machine for building a parallel universe you can subtract, and notice that the entire arc of this guide has been building the discipline to trust that subtraction. Rung 10 is where you learn that trusting it correctly sometimes means refusing to build the machine at all, and sometimes means throwing away what it built.


Part 15. Debug.

Experimentation & A/B Testing: The Debugging Playbook.
When a result looks wrong, too good, or merely confusing, the order to check things in, how to localise the cause, and when to stop digging.

Tier: Reference
Lesson handle: Before you trust or distrust a result, run the fixed triage sequence, SRM, then exposure sanity, then guardrails, then peeking, and only start free form investigation once that sequence tells you where to look, not whether to look at all.

Intuition.

Think about a mechanic diagnosing a car that's making a noise. A bad mechanic starts guessing, "probably the belt", pops the hood, replaces the belt, the noise is still there, now replaces the alternator, still there, three hours and two unnecessary parts later they finally check the thing they should have checked first: is there enough oil in the engine. A good mechanic runs a fixed sequence before touching anything: check the fluids, check the obvious sensors, listen to where the noise changes as the engine's RPM changes, and only then start pulling things apart, and they pull apart the part closest to the symptom first, not the part they personally find most interesting.

Debugging an experiment is the same discipline, and it has the same two failure modes. The first is skipping the fixed sequence and going straight to whatever theory is emotionally satisfying, "the new deploy on Tuesday must have broken it", which wastes a day chasing a plausible story instead of a confirmed cause. The second is the opposite mistake: refusing to stop. An experimentation pipeline has a lot of moving parts, a hash function, a flag SDK, an event pipeline, a stats engine, a human reading a dashboard, and it is always possible to find one more thing to check. Knowing when the marginal hour of digging stops being worth it is as much a skill as knowing where to look first.

This file is the mechanic's checklist for this domain: what actually breaks (the taxonomy), what order to check it in (triage), how to narrow a vague "something's wrong" down to one component (localisation), which bugs are the ones that eat entire afternoons because they don't look like bugs at all (the genuinely hard ones), which theories waste your time even though they feel like real leads (false trails), and how to recognise the point where continuing to dig costs more than it could possibly be worth (when to stop).

What's actually happening.

The failure taxonomy: five places a wrong number comes from.

Every "this result looks wrong" situation traces back to one of five layers. They sit in a rough pipeline order, a bug at an earlier layer can masquerade as a bug at a later one, which is exactly why triage has to walk them in order rather than jumping to whichever layer feels most likely.

1. Design/setup failures. The experiment was configured to answer a question that doesn't match what anyone actually wants to know. The unit of randomisation doesn't match the unit the metric is computed on (Lesson 2), the OEC is a proxy metric that moved for reasons unrelated to the thing anyone cares about (Lesson 4), or the test was never powered to detect the effect size anyone would actually act on (Lesson 5). Nothing is technically broken here, the machine ran correctly and answered the question it was built to answer. The bug is that it's the wrong question.

2. Assignment failures. The coin flip itself is biased. A hash function with a distributional flaw, a unit ID that correlates with the outcome, a misconfigured allocation percentage, a targeting rule that unintentionally overlaps with variant eligibility (Lesson 2). This is the most consequential layer to get wrong, because everything downstream inherits the bias silently, the stats engine has no way to know the coin was loaded.

3. Exposure/instrumentation failures. Assignment was clean, but the population being analysed isn't the population that was actually exposed (Lesson 3). Eager exposure logging counts units that were bucketed but never saw anything, diluting a real effect toward zero. Dropped events, duplicate events, ad blockers, bots, clock skew, and identity stitching failures all corrupt the join between "who was assigned" and "what did they do" before a single statistic runs.

4. Analysis/statistical reading failures. The data is clean, but the reading of it isn't. Peeking at a fixed horizon test and stopping the moment it looks good (Lesson 8), slicing into enough post hoc segments that one of them wins by chance, mixing frequentist and Bayesian readouts across the same decision, or treating a p value as "probability the effect is real" rather than what it actually licenses (Lesson 6). Nothing is broken in the pipeline; the mistake lives entirely in the human interpreting a correct number incorrectly.

5. Organisational/judgment failures. The data and the reading of it were both fine, and the decision built on top of them was still wrong, HARKing (deciding after the fact that the metric that moved was the one you meant to bet on), rerunning a losing test with minor tweaks until one version clears significance by chance, quietly shipping a loser because the team is emotionally invested, or treating a statistically significant tiny effect as automatically worth the engineering cost to ship (Lesson 10).

The masquerading arrows matter more than the list itself. An assignment bug (layer 2) that skews which users enter treatment will often look like an exposure problem when you first go digging, because the symptom you notice is usually a metric level oddity, not the root cause directly. This is exactly why triage has to start at the earliest layer and work forward, checking layer 4 first, when the real problem is layer 2, means you'll find nothing, declare the analysis clean, and ship a decision built on a broken coin flip.

The triage sequence: what to check, in what order, before you investigate anything.

The taxonomy tells you what kinds of things break. Triage tells you the fixed order to check them in, every single time, before you let yourself go chase a specific theory. The order is not arbitrary, it follows the pipeline, cheapest and most consequential checks first, exactly the way the mechanic checks oil before pulling the engine apart.

Five gates, in this order, because each one answers "is the layer beneath this trustworthy" before you spend any time on the layer above it:
SRM first, always. It's the cheapest check in the entire sequence, one chi squared test, and it invalidates everything else if it fails. Lesson 7 covers the full four stage root cause taxonomy for when it does.
Exposure sanity second. Confirm you're looking at exposed units, not merely assigned ones, and that the exposure event fires at the moment of use rather than eagerly at page load. A clean SRM check on the assignment counts tells you nothing about whether the analysis population is the exposed population.
Guardrails third. Before you let yourself get excited about the primary metric, check whether anything you promised to protect got worse. This is a veto, not a footnote, reading guardrails after you've already decided you like the headline number invites motivated reasoning.
Stopping rule fourth. Confirm you're reading at a point you committed to before the test started, not because the dashboard happened to look good today. If you're reading early because it looks interesting, that's peeking, and the result you're about to read is not the result the test was designed to produce.
Power fifth. Before treating a flat or ambiguous result as "no effect," confirm the test was ever sized to detect an effect of the size anyone would act on. An underpowered flat result is not evidence of nothing, it's an unanswered question.

Only after all five gates pass does it make sense to actually read the OEC and its confidence interval and turn it into a decision. Everything before that is triage, not analysis, the point of triage is to establish whether the number in front of you means anything at all before you spend a single minute interpreting what it means.

Localisation and bisection: narrowing "something's wrong" to one component.

Triage tells you that something failed one of the five gates. It usually doesn't tell you which specific thing broke. That's a separate skill, bisection, and it's the same idea whether you're hunting a compiler regression or an experiment anomaly: cut the space of possible causes in half, check which half contains the symptom, and repeat.

There are three axes worth bisecting along, and they're independent of each other, a real investigation usually needs at least two of them.

Bisect over time. Pull the metric or the SRM p value as a daily (or hourly) series rather than a single number for the whole experiment window. Does the imbalance appear from day one, or does it start on a specific date? A day one imbalance points at assignment or setup, the bug was there before any code shipped during the test. An imbalance that starts partway through points at a deploy, an SDK upgrade, a config change, or a traffic mix shift (a new marketing campaign, a seasonal spike) that happened on that date. This single cut is usually the fastest way to separate "the experiment was born broken" from "something broke it mid flight."

Bisect over segments. Does the anomaly appear in every segment (platform, geography, new vs returning user, traffic source) at roughly the same magnitude, or is it concentrated in one? A uniform anomaly across every segment points at something systemic, the hash function, the core event pipeline, the stats engine's configuration. An anomaly concentrated in one segment (say, only on one client platform, or only for one traffic source) points at something local to that segment's code path, a platform specific SDK bug, a bot filtering rule that only fires for one traffic source, a targeting rule that unintentionally scopes to a subset of users.

Bisect over the pipeline stages themselves. This is the four stage taxonomy from Lesson 7 (Assignment, Execution, Log Processing, Analysis), and it generalises beyond SRM specifically to any "the number looks wrong" investigation. Pick one affected unit and trace it by hand through every stage: was it assigned correctly, was the assignment actually executed and rendered, did the exposure event fire and arrive intact, did the analysis query count it correctly. Tracing a single unit end to end is slow, but it's the only technique that can find a bug that doesn't show up as an aggregate statistical anomaly at all, a targeting rule, say, that silently drops a handful of users from one arm without ever failing an SRM check, because the numbers involved are too small to register as statistically distinguishable from noise.

The combination is what actually localises a bug fast. "Starts on March 4th, concentrated on Android only" points you almost directly at whatever shipped to the Android client on March 4th, without needing to trace a single event by hand. "Present from day one, uniform across every segment" points you at something structural in assignment or setup, checkable from configuration alone, with no live traffic tracing required at all.

The genuinely hard bugs.

Most of the taxonomy above resolves the way a normal bug does: find it, fix it, rerun. A smaller set of failures resist this pattern because the "bug" isn't a bug in the ordinary sense, the pipeline behaved exactly as built, and the confusing part is that the behaviour is correct while still producing a result nobody expected. These are the ones that eat the most time, precisely because the instinct to keep hunting for a code defect is wrong.

The treatment causing its own SRM. Covered in full in Lesson 7, and worth repeating here because it's the single most common way an investigation runs in circles: the pipeline checks out completely clean, hashing is fine, SDKs are current, logging is intact, and the team is stuck, convinced they must be missing something. The actual cause is that the treatment itself is jarring, broken on some devices, or simply worse in a way that drives some fraction of users away before an exposure event can even fire. There is no pipeline bug to find, because the pipeline isn't the thing that's wrong. The SRM is a real, correct signal about the treatment's effect, arriving through an unusual channel.

Interaction effects between concurrent experiments. Two experiments running on overlapping surfaces, each individually clean, can produce a joint effect that neither one shows in isolation, being in the treatment of experiment A statistically changes how a unit responds to experiment B. This doesn't show up as a bug in either experiment's own SRM check or metric read; it only shows up when you specifically ask whether the two experiments' effects are independent, which most teams don't think to ask unless they already suspect it. Mutual exclusion groups exist specifically to prevent having to debug this after the fact.

Effects that only exist at a duration you haven't reached yet. A novelty effect inflates an early read and fades; a primacy effect suppresses an early read while users adjust and then reveals the true effect later (Lesson 10). Reading a test on day three and reading the same test on day twenty one can produce genuinely different, both correct numbers, because the underlying effect is not constant over the test's lifetime. There's no bug to fix here, the fix is duration, and recognising that a too early read isn't wrong so much as it's answering a question about day three, not about the steady state.

Seasonality and day of week confounds that don't show up as SRM. A metric that swings on weekends, paydays, or a marketing calendar can make an experiment's readout look unstable or contradictory across different sub windows of the same test, without the split ever being wrong and without any pipeline stage misbehaving. This is why experiment duration is conventionally chosen to cover full weekly cycles rather than stopping mid cycle, cutting a test short at a point that happens to land on an unusual day produces a real, clean, reproducible looking number that's still misleading.

Partial dilution. Full dilution (analysing assigned but never exposed units) is easy to spot once you know to look for it. Partial dilution is harder: exposure logging is mostly firing at the moment of use, but a specific code path, an error boundary, a slow loading component, a retry, sometimes logs exposure before the variant actually renders. The effect isn't zeroed out, just quietly shrunk, and a shrunk but real effect looks statistically identical to "the effect is smaller than we hoped," which is a far less alarming (and far less investigated) conclusion than "our instrumentation has a leak."

Metric definition drift across a platform or methodology change. A metric that meant one thing when an experiment was designed can mean something subtly different by the time it's read, if the underlying platform changed its default variance reduction behaviour, its stats engine version, or its own definition of the metric in the interim (Lesson 6 covers frequentist/Bayesian and methodology version drift specifically). Comparing this quarter's experiment against last quarter's "same" metric can produce a difference that has nothing to do with either treatment.

False trails: theories that feel like leads and waste a day anyway.

Some investigative instincts are wrong often enough, and plausible sounding often enough, that they deserve to be named and specifically distrusted.
"It must be the most recent deploy." Recency is not evidence. A bug introduced weeks earlier that only manifests under a rare condition, or a targeting rule that's been silently wrong since setup, will get blamed on Tuesday's deploy purely because Tuesday's deploy is the thing everyone remembers. Bisect by time against the actual data before attaching a cause to a date.
"The SRM p value is only mildly low, so it's probably fine." The SRM check uses a deliberately conservative threshold, stricter than the 0.05 used for metric significance, precisely because the cost of a missed real SRM (shipping a decision on a broken comparison) vastly outweighs the cost of an unnecessary re check. A p value that would be unremarkable for a metric result is not automatically unremarkable here, check what threshold your team actually uses rather than importing 0.05 out of habit.
"The number moved between two dashboard refreshes, so the platform must be buggy." A number that moves between reads while a test is still running is usually not a platform bug, it's what a fixed horizon test always does before its horizon, and reading it repeatedly and reacting to the movement is peeking, not evidence of instability (Lesson 8).
"We sliced by ten segments and found the one where it's significant, so the effect is real for that segment." This is the single most common source of a false win, and it feels like a discovery rather than a mistake, which is what makes it dangerous. Ten independent slices at the standard significance threshold produce a false positive in one of them close to half the time by chance alone. A segment finding that wasn't specified before the test started needs to be treated as a hypothesis for the next experiment, not as a result of this one.
"CUPED / variance reduction gave us a different number than the raw metric, so it must be biased." Variance reduction changes the precision of the estimate, not the direction of a real effect, a shift after turning it on is expected, not a red flag, provided the pre period covariate genuinely predates the treatment for every unit involved. Confirm the covariate window is clean before treating a changed number as suspicious.
"The treatment is losing, so there must be a bug, because we expected it to win." A losing result is data, not a malfunction. The instinct to go hunting for a pipeline defect specifically because the outcome is unwelcome is a symptom of the organisational failure mode in Lesson 10 (quietly re running or reframing until a losing test stops losing), not a legitimate debugging lead. Debug because a gate failed (SRM, exposure sanity, guardrails), never because the number disagrees with what you hoped for.

When to stop debugging.

There is no gate for this one, it's judgment, and it's worth naming explicitly because "keep digging" is always technically possible and rarely technically necessary. A few honest stopping conditions:
The gate that failed has been root caused and fixed, and a rerun confirms the gate now passes. This is the clean case: you don't need to understand every downstream ripple of the original bug, you need the gate to pass on fresh data. Stop once it does.
The anomaly is real but small enough to fall inside a pre committed tolerance. If guardrails held and the SRM check passes cleanly, chasing a metric wobble that's well within the confidence interval you were always going to accept is polishing a result that was never going to change the decision.
The remaining candidate causes would cost more to verify than the decision is worth. A one way door, low stakes UI tweak doesn't warrant the same investigative budget as a pricing change. Match the depth of the investigation to the cost of being wrong, the same way the decision itself should (Lesson 10).
The "bug" turns out to be the treatment's real effect. This is the hardest one to accept, because it means the afternoon spent looking for a pipeline defect was never going to find one. Once assignment, execution, logging, and analysis have each been checked and come back clean, and the honest remaining explanation is that the treatment itself changed behaviour in the way the SRM or metric shows, stop looking for a bug and start treating it as a finding.
The deadline for the decision has arrived and the investigation hasn't converged. The correct move here is not to ship the ambiguous result, it's to say the test is inconclusive and either extend it, rerun it cleanly, or make the call on other grounds (cost, risk, reversibility) with the statistics explicitly set aside. An unresolved investigation is not license to read a number you already know you can't trust.

The unifying thread: stopping isn't giving up, it's recognising that you've reached the point where the next hour of digging has a lower expected payoff than just rerunning clean, accepting a small pre tolerated wobble, or making the decision on grounds other than the contested number.

The workflow (copy this).

Run this exact sequence any time a result looks wrong, surprising, or merely unclear, before opening a theory driven investigation of your own.

Step 1, Run the SRM check.
Chi squared test of observed unit counts against the intended split. If it fails, stop here, do not read any metric, and go straight to the four stage taxonomy in Lesson 7.

Step 2, Confirm the exposure population.
Are you analysing exposed units, logged at the moment of use, not merely assigned units? If exposure logging is eager or missing, fix the population definition before trusting anything computed on top of it.

Step 3, Check guardrails, unconditionally.
Do this before you let yourself feel good about the primary metric. A guardrail regression is a stop condition regardless of how the OEC looks.

Step 4, Confirm you're at the pre committed read point.
If you're reading early because the number looks interesting, that's peeking. Either wait for the horizon or confirm an always valid method is actually in use.

Step 5, Confirm the test was powered for an effect this size.
Before treating a flat or small result as "no effect," check whether the test could plausibly have detected an effect this size in the first place.

Step 6, If any gate failed, bisect before theorising.
Pull the metric or SRM p value as a time series, does the anomaly start on day one or on a specific date? Slice by segment, is it uniform or concentrated? Only after narrowing along these two axes should you pick a specific pipeline stage to investigate by hand.

Step 7, Trace one affected unit through all four pipeline stages.
Assignment, Execution, Log Processing, Analysis, in that order. Stop at the first stage with a verifiable cause, verified, not merely plausible.

Step 8, Ask whether the "bug" is actually the treatment.
If every stage checks out clean, seriously consider that the anomaly is a real behavioural effect of the treatment rather than a pipeline defect, especially for SRM specifically (Lesson 7's third documented cause).

Step 9, Fix the root cause, not the symptom, and rerun clean.
Redeploy or reconfigure as needed. Do not resume analysis on the contaminated data window, either restart cleanly or, if defensible, exclude the affected window and confirm the gates pass on data collected after the fix.

Step 10, Decide whether to keep digging or stop.
Weigh the remaining candidate causes against what the decision is actually worth. If the gate now passes, the anomaly is within pre committed tolerance, or the deadline has arrived without convergence, stop and make the call on the terms available, including, if necessary, "inconclusive, rerun."

Produce the artifact.

Pitfalls.

Pitfall 1: Starting with a theory instead of the triage sequence.
The tell: the first thing anyone does is open a specific dashboard or blame a specific recent change, before anyone has run the SRM check.
Fix: Run Steps 1 5 unconditionally, every time, before letting anyone propose a specific cause. The gates tell you whether to investigate before anyone wastes time on what.

Pitfall 2: Bisecting only along one axis.
The tell: someone finds "it started on March 4th" and stops there, without checking whether it's uniform across segments, and spends the rest of the day reviewing every change that shipped on March 4th even though most of them are unrelated.
Fix: Cross both axes, time and segment, before picking a pipeline stage to dig into by hand. The combination narrows the search far more than either alone.

Pitfall 3: Refusing to consider that the treatment itself is the cause.
The tell: every pipeline stage has been checked, everything is clean, and the team keeps re checking the same stages hoping to find something the second or third time through.
Fix: Once all four stages check out, seriously entertain that the anomaly is a real effect of the treatment (early abandonment, a genuine behavioural shift), not a hidden bug. This is Lesson 7's hardest lesson generalised beyond SRM specifically.

Pitfall 4: Treating a post hoc segment finding as a debugging lead worth chasing.
The tell: "it's only broken for mobile users" turns out to be one of a dozen segments someone checked after the fact, and no one asked what the false positive rate looks like across a dozen unplanned slices.
Fix: A segment difference discovered by slicing after the result already looked odd is a hypothesis for the next experiment, not evidence in this one, unless that segment was specified as a planned comparison before data collection started.

Pitfall 5: Not knowing when to stop, and shipping a decision on a result no one actually trusts.
The tell: the investigation has been going for days, nothing has converged, and the team ships anyway because the deadline arrived and stopping felt like failure.
Fix: An unresolved investigation is a legitimate reason to call the result inconclusive and decide on other grounds (cost, risk, reversibility), or rerun cleanly. Shipping an unverified number because time ran out is worse than admitting the test didn't answer the question in time.

Pitfall 6: Confusing "we found a plausible cause" with "we found the cause."
The tell: someone identifies one config issue, fixes it, declares victory, and doesn't rerun the gates to confirm the fix actually resolved the symptom.
Fix: Step 9 exists for a reason, always rerun the triage gates on fresh, post fix data before trusting the pipeline again. A plausible fix that doesn't get verified is a guess wearing the costume of a resolution.

Terms used.
Failure taxonomy (this doc), the five layers a wrong or confusing experiment result can originate from: design/setup, assignment, exposure/instrumentation, analysis/reading, organisational/judgment; broader than the SRM specific four stage taxonomy in Lesson 7, which covers only the assignment through analysis pipeline.
Triage sequence, the fixed, five gate order (SRM, exposure sanity, guardrails, stopping rule check, power check) run before any free form investigation, so that whether to trust a result is settled before why it looks wrong is investigated.
Bisection (localisation), narrowing the cause of an anomaly by cutting the space of possibilities in half and checking which half contains the symptom, applied along time (when did it start), segment (where does it appear), and pipeline stage (which of the four SRM taxonomy stages).
Genuinely hard bug (this doc), a class of anomaly where the pipeline behaved correctly and the confusing result is a real signal (treatment caused SRM, interaction effects, novelty/primacy, seasonality, partial dilution, metric drift), not a defect to be found and fixed.
False trail, a theory about the cause of an anomaly that feels plausible and wastes investigative time anyway, typically because it substitutes a compelling narrative (recency, a big looking p value, an unwelcome result) for actual evidence from the triage gates or bisection.
Stop condition (debugging), a principled reason to end an investigation: the failed gate is fixed and reverified, the residual anomaly is within pre committed tolerance, remaining causes cost more to verify than the decision is worth, or the deadline has arrived and the call is made on other grounds.

Going deeper.

Read. Lesson 7, Sample Ratio Mismatch & Trust Checks for the full four stage root cause taxonomy this playbook's bisection technique generalises from, plus the SRM chi squared mechanics in detail.

Read. Lesson 8, Peeking, Sequential Testing & Multiple Comparisons for why a number moving between reads is usually not a platform bug, and the two legitimate fixes if you genuinely need to look early.

Read. Lesson 3, Exposure & Instrumentation for the mechanics behind dilution, eager exposure logging, and the event quality defects that show up as exposure layer bugs in this playbook.

Read. Lesson 10, Judgment: Deciding, and Being Wrong Well for the organisational layer failures (HARKing, rerun till it wins, quietly shipping the loser) that no amount of pipeline debugging will catch, because nothing in the pipeline is actually broken.

Practice. Take a past experiment your team already read and decided on, and run the ten step workflow against it retroactively, purely as an exercise, pull the SRM p value, check exposure logging, confirm the stopping rule that was actually used. Finding that a shipped decision would have failed a gate it was never checked against is uncomfortable and exactly the point: it's cheaper to build the triage reflex on a past decision than to discover the gap live, under deadline, on the next one.

See also.
Concepts (the route up), why the ten rung ladder is ordered the way it is; this playbook assumes you can place a symptom on that ladder.
Tools, the instrument panel (SRM check, exposure log, stats engine, A/A harness) this playbook tells you when and in what order to reach for.
Dictionary, every term used above, defined in one place.
Rubric, rate yourself 1 10.
Lesson 2, Randomisation & Assignment, the assignment layer mechanics (hashing, bucket space, sticky bucketing) behind several failures in the taxonomy above.
Feature Flags & Entitlements, for debugging a guarded rollout specifically rather than a formal experiment, its L08 is the delivery side mirror of the SRM and rollback material this playbook draws on.


Part 16. Tools.

Experimentation & A/B Testing: Tools.
The instrument panel between "we shipped a variant" and "we know it worked."

An experimentation platform is not one tool. It's a stack of instruments, each answering a narrower question than the last, and each one lying to you in a specific, predictable way if you read it alone. The dashboard that shows "B is winning" sits on top of an assignment engine, an exposure log, a stats engine, and a trust check layer, and the entire discipline of doing this well is knowing which instrument to distrust first when the top line number looks too good, too fast, or too weird. Most bad calls in this domain are not statistics mistakes. They are someone reading the top instrument and never walking down to the one underneath it that was quietly broken.

The toolbox at a glance.

Core tools, deeply.

The assignment / hashing engine.

What it is. The piece of code, client SDK, server SDK, or edge worker, that takes a stable unit identifier (a user ID, an anonymous device ID, an account ID) plus an experiment seed and deterministically maps it to a bucket, and from the bucket to a variation. No network call is needed once the ruleset is in hand, because the hash is a pure function.

How it's actually used. Every causal claim the experiment will ever make lives in this one function. It gets treated as code that must be reviewed and tested like any other correctness critical path, not as configuration. Two properties matter more than anything else: the hash must distribute unit IDs uniformly across buckets (a biased hash quietly skews the split before a single user is even logged), and the same unit must land in the same bucket every time it's hashed with the same seed, so a user doesn't flicker between variations across sessions. Sticky bucketing, keeping a unit's assignment stable even when the identity attribute used to hash changes, such as an anonymous ID becoming a logged in account, is handled with a fallback identity plus a version marker on the bucketing scheme, so a scheme change doesn't silently reshuffle everyone mid test.

One power move. When two experiments touch overlapping surfaces, use a different seed per experiment even though the unit ID is the same. That decorrelates bucket membership across experiments, so being in the treatment of experiment A doesn't statistically nudge you toward the treatment of experiment B.

Blind spot. The hashing engine has no idea whether the unit it just bucketed was ever exposed to the difference. It answers "who is assigned," full stop, it cannot tell you who saw anything.

The exposure / event log.

What it is. The record of what actually happened downstream of assignment: which units reached the code path that rendered the variation, and which events they subsequently fired. Assignment and exposure are different moments, and analysing on the wrong one is one of the most common ways a real experiment produces a fake number.

How it's actually used. The load bearing discipline is logging exposure at the moment of use, the instant the code path that shows the variant actually executes, rather than eagerly at page load "just in case we need it." Eager exposure logging inflates the denominator with units that were bucketed but never actually saw anything, which dilutes any real effect toward zero and makes a winning variant look flat. The log is also where identity stitching, deduplication, and clock skew problems live: events arriving twice, arriving out of order, or arriving under two different identifiers for the same person all corrupt the join between assignment and outcome before any statistics run.

One power move. Log exposure and the metric event with the same unit identifier and a shared join key from day one, even for experiments you don't think you'll ever need to re analyse. Retrofitting clean exposure logging onto a test that's already running means the clean data you needed simply never existed.

Blind spot. The event log tells you what was recorded, not what was true. Ad blockers, bot traffic, and dropped requests all produce silent gaps that look identical to "this user didn't do the thing", the log cannot distinguish "didn't convert" from "we never heard about it."

The SRM (sample ratio mismatch) check.

What it is. A chi squared test comparing the observed counts in each variation against the intended split (a 50/50 test that logs 55/45 is a mismatch). It is usually the very first thing an experimentation platform's report screen shows, precisely because it has to be checked before anything else is trusted.

How it's actually used. Treated as a gate, not a footnote: if the SRM check fails, the metrics underneath it are not read, discussed, or shown to stakeholders, no matter how compelling the headline number looks. A conservative p value threshold is a common industry convention for flagging severe mismatches, the exact number varies by convention rather than being fixed by any single paper. When SRM fires, the investigation follows a four stage taxonomy: Assignment (hashing, targeting rules, overlapping experiments), Execution (SDK version, caching, a treatment that makes users leave the page faster than control), Log Processing (event dedup, dropped or delayed events, bot filtering), and Analysis (joins, filters, date windows, segment definitions). Some platforms wire this check directly into an automatic rollback for a guarded rollout, so a bad split halts the release without a human needing to notice the chart first.

One power move. Alert on SRM the same way you'd alert on an error rate spike, pipe it into on call, not just a dashboard someone might glance at. A mismatch caught on day one of a two week test saves the whole test; caught on day thirteen, it's a wasted two weeks.

Blind spot. A clean SRM check proves the count of units in each bucket matches expectation. It says nothing about whether those units are otherwise comparable, and it cannot catch a subtler imbalance that doesn't show up as a raw count mismatch, for instance a targeting rule that biases which users enter the experiment at all, evenly across both arms.

The stats engine (frequentist and Bayesian, side by side).

What it is. The layer that turns raw counts and metric values into a readout: a p value and confidence interval, a probability that one variation beats another, or both. Modern platforms increasingly ship both a frequentist and a Bayesian engine and let the experimenter pick per experiment or per organisation, because the two answer genuinely different questions, "how surprising is this data if there were no real effect" versus "given this data, how likely is it that B is actually better."

How it's actually used. The engine choice is read as part of the experiment's setup, not an afterthought applied at report time, because switching frameworks mid test or comparing results generated under two different methodologies is a common way to quietly p hack without realizing it. Confidence interval width, not just whether it crosses zero, is read as information: a wide interval that happens to exclude zero is not the same kind of evidence as a narrow one, even if both are technically "significant." Statistical significance and practical significance are also kept as two separate questions, a real, well powered, tiny effect can be statistically solid and still not worth the engineering cost of shipping it.

One power move. Confirm which methodology is used for sequential or continuously monitored reads specifically, not just for a single fixed horizon readout, because a platform can change its underlying methodology between versions, and results computed under an older method can sit right next to results computed under a newer one in the same account without any visual distinction.

Blind spot. The stats engine trusts its inputs completely. It has no way to know the split was wrong, the exposure log was inflated, or the metric was a bad proxy, it will compute a perfectly correct looking answer to the wrong question all day long.

The power / sample size calculator.

What it is. A calculator, usually built into the platform's experiment setup flow, that takes a metric's baseline value and variance, a minimum detectable effect (MDE), a desired power, and a traffic estimate, and returns either a required sample size or a required duration.

How it's actually used. Run before launch, as a design decision rather than a post hoc excuse. The output reframes the plan from "let's run this for two weeks" to "given our traffic, two weeks lets us detect a 3% lift with 80% power, is that the smallest effect we'd act on?" If the honest answer is no, the choice is to run longer, find a less noisy metric, or accept that the test can't answer the question being asked. This is also the tool that turns "the test came back flat" into a meaningful statement or an empty one, a flat result from a well powered test is evidence of no effect; a flat result from an underpowered test is evidence of nothing at all.

One power move. Recompute power using the actual observed variance partway through a test's planned horizon, not just the estimate used at design time. Real world variance is frequently higher than the estimate, silently under powering a test that looked fine on paper.

Blind spot. The calculator has no opinion on whether the metric it's sizing for is the right metric. It will happily tell you exactly how long to run a test on a proxy metric that has nothing to do with the outcome you actually care about.

CUPED / variance reduction.

What it is. A covariate adjustment technique that uses a unit's pre experiment behaviour (their value on the same or a correlated metric before the test started) to reduce the variance of the metric being measured, without touching the sample size or the traffic. Reported variance reductions in the original published work were substantial on the metrics it was tested against; it is now shipped as a built in or default option in several mainstream platforms rather than something teams implement from scratch.

How it's actually used. Reached for when traffic is the binding constraint, when running longer or getting more users isn't realistically available, but historical data on the same units already exists. It effectively buys statistical power without buying more time or more visitors, which makes it one of the few free lunches in this domain. It requires that pre experiment data exist and be joinable to the same unit identifier used for assignment, which is a real prerequisite, not a footnote, new users with no history get no benefit from it.

One power move. Check whether variance reduction is on by default in the platform being used, and understand exactly what pre period window it's drawing from, before comparing results against an experiment run on a platform where it's off. Two tests with identical raw effect sizes can report meaningfully different confidence intervals purely because one had this turned on.

Blind spot. It reduces noise; it does not reduce bias. A biased assignment or a broken exposure log will get you a tighter confidence interval around the wrong number, which is arguably worse than a wide interval around it, because it looks more trustworthy.

Guardrail metric dashboard.

What it is. The set of metrics tracked alongside the primary OEC that are not what you're trying to improve, but that must not get meaningfully worse, page load time, error rate, unsubscribe rate, support ticket volume. Read at every check, not just when something feels off.

How it's actually used. As a veto, not a footnote. A variant can win decisively on the primary metric and still not ship, because it degraded something the team pre committed to protecting. Reading guardrails after deciding you like the primary result is backwards and invites motivated reasoning, the discipline is deciding what the guardrails are and what would trigger a stop, before the data comes in, so the decision rule doesn't bend to fit a result someone is already emotionally attached to.

One power move. Pre register a specific guardrail threshold, not just "keep an eye on it." "Latency must not regress by more than 5%" is a decision rule; "watch latency" is a thing that gets rationalized away when the primary metric looks great.

Blind spot. Guardrails only catch what someone thought to guard. A genuinely novel failure mode, a variant that's fine on every tracked metric but breaks something nobody thought to measure, sails straight through this check.

The A/A test harness.

What it is. An experiment with no real treatment: both arms get identical experience, and the only thing being tested is the platform itself, hashing, logging, and statistics running against a case where the true effect is known to be exactly zero.

How it's actually used. As a calibration check before trusting a new platform, a new SDK version, or a newly defined metric with anything real. If an A/A test regularly reports statistically significant differences at a rate matching the nominal false positive rate (roughly one in twenty at the conventional 5% threshold), the pipeline is behaving. If it fires "significant" far more often than that, something in assignment, logging, or the stats engine is broken, and every live experiment run on that same pipeline is suspect until it's fixed.

One power move. Run an A/A test any time a metric definition changes materially, not only when standing up a brand new platform. A metric's join logic or filter conditions changing is just as capable of breaking trust in the pipeline as a new SDK is.

Blind spot. An A/A test that passes proves the pipeline is unbiased for the conditions it ran under. It does not prove the pipeline will stay unbiased under a different traffic mix, a different season, or a different metric, it's a snapshot of trust, not a permanent guarantee.

The feature flag / guarded rollout console.

What it is. The delivery and safety layer that sits next to, but is not the same thing as, the experimentation platform. A plain flag just turns something on for a percentage of traffic with no measurement attached. A guarded rollout adds metric monitoring on top of that gradual delivery and, on several platforms, an SRM check and automatic rollback if something regresses or the split goes wrong.

How it's actually used. As the answer to "does this need to be a full experiment, or just a monitored release?" Every experiment needs a flag underneath it to control exposure, but almost no flag needs to become a full experiment, most changes are either obviously good (ship it behind a guarded rollout and watch guardrails) or genuinely uncertain enough to deserve statistical rigor (run it as a real experiment with power analysis and a pre committed read date). Reaching for full experimentation machinery on every change is expensive in traffic, calendar time, and analyst attention that a guarded rollout would have spent more cheaply.

One power move. Decide, before rollout starts, which category a change falls into, measured experiment or monitored release, rather than defaulting to whichever tool is already open. Retrofitting statistical rigor onto a change that's already at 100% traffic is usually too late to say anything trustworthy about its effect size.

Blind spot. A guarded rollout's monitoring answers "did anything obviously break," not "what is the actual effect size, and are we confident in it." It's built for safety during delivery, not for the precision an experiment needs to answer a genuinely uncertain question.

The holdout group.

What it is. A slice of traffic deliberately excluded from a feature, or a whole family of features, for an extended period, weeks to a year, specifically so the cumulative effect of everything shipped can be measured against a group that never got any of it. This is a different question from any single experiment's readout.

How it's actually used. Individual experiments answer "did this one change help." A long running holdout answers "did the last six months of changes, taken together, actually move the number we care about", a question no sequence of individual A/B tests can answer on its own, because effects can offset, interact, or simply not add up the way the individual wins suggested. Some platforms now support scoping a holdout to a specific feature area rather than the entire product, which makes the technique usable without giving up an entire slice of users to a permanently frozen experience.

One power move. Report the holdout comparison on a fixed cadence (quarterly, say) as an organisational health check, independent of any individual team's roadmap, it's the check that catches the case where every team's dashboard shows wins but the top line number hasn't actually moved.

Blind spot. A holdout measures the aggregate; it says nothing about which individual change inside that period was responsible for how much of the effect. It's an accounting tool, not a diagnostic one.

Choosing under pressure.
"The result looks too good to be true." Check SRM first, then walk down to the assignment engine and the exposure log before you believe the stats engine. A result that looks impossible usually is, the plumbing broke somewhere below the number you're staring at.
"The test came back flat and we're about to conclude 'no effect.'" Go to the power calculator before you accept that conclusion. A flat result from an underpowered test is not evidence of anything; it's an unanswered question wearing the costume of an answer.
"Traffic is too thin to run this the normal way." Reach for CUPED or another variance reduction option before concluding the test simply can't be run. Check whether it's already on by default on the platform in use.
"We're not sure this needs a real experiment." Default to a guarded rollout unless the change is genuinely uncertain enough to justify the traffic and calendar cost of a powered test with a pre committed read date. Most changes don't need the heavier machinery.
"Individual experiments keep winning but the top line metric isn't moving." That's a holdout question, not a single experiment question, the wins may be real and still not add up, or may be cannibalising each other.
"We just adopted a new platform, SDK, or metric definition." Run an A/A test before trusting anything real on it. Calibrate the instrument before reading it under pressure.

Setup that pays rent.

The instruments above are worth almost nothing if they're wired up after a result is already in front of stakeholders. Configure these before the first real experiment runs, not during the argument about whether to trust one:
Instrument exposure logging at the point of use, for every surface you might ever test, from day one. Retrofitting clean exposure data onto a live or finished experiment means the data you needed never existed.
Wire the SRM check into an alert, not just a report screen widget. A mismatch caught on day one saves the test; caught at the end, it's a wasted run.
Run an A/A test on any new platform, SDK, or materially changed metric definition before trusting a real result on it, and keep the result on file as a calibration record.
Decide the metric, the guardrails, and the stopping rule before launch, in writing, so no one is inventing the decision rule after seeing which way the data leans.
Confirm which stats methodology (and which version of it) is active before comparing two experiments' results, especially on a platform that has changed its underlying method over time.
Stand up at least one long running holdout if the organisation ships frequently enough that individual experiment wins could plausibly be offsetting each other unnoticed.

See also.
The route up (concepts), the 10 rung ladder these tools serve.
Rubric, rate yourself 1 10.
Dictionary, every term used above, defined.
Feature Flags & Entitlements, the delivery side mirror of the guarded rollout tooling above.


Part 17. Dictionary.

Dictionary, Experimentation & A/B Testing.
Every term you'll meet across this guide, defined plainly, in one place.

Tier: Reference
Lesson handle: dictionary

Core concepts.

A/A test, An experiment where both groups get the identical experience, run to check that the randomisation, instrumentation and statistics are behaving correctly (roughly equal split, no false positive metric movement) before you trust the pipeline for real A/B tests.

A/B test, A controlled experiment that randomly splits units (usually users) into two or more groups, shows each group a different experience, and compares a metric between groups to estimate the causal effect of the difference.

Carryover effect, Contamination between a previous experiment and a current one, or between arms of the same experiment, because a unit's earlier exposure to a treatment changes how it behaves later even after the treatment is removed, a threat when reusing traffic pools too soon after a prior test.

Control, The group in an experiment that gets the existing, unchanged experience; the baseline every other group (the treatment or variations) is compared against.

Interaction effect, A situation where the effect of one experiment on a metric depends on which arm of a second, concurrent experiment a unit is also in, the reason mutual exclusion groups exist.

Novelty effect, A treatment's early lift (or dip) that comes from users noticing and reacting to change itself, not the change's actual value, and that fades as they get used to it, a reason to run experiments long enough to look past the first days.

Primacy effect, The mirror image of the novelty effect: an initial underperformance of a treatment because existing users are anchored to old habits and need time to adjust, after which the treatment's true effect shows through.

Seasonality, Metric variation driven by calendar/time patterns (day of week, holidays, paydays) rather than the treatment, a reason experiment duration should cover full cycles (commonly at least one full week, ideally more) rather than stopping mid cycle.

Treatment, Any group in an experiment that receives a different experience from control; when there's exactly one, "treatment" and "variation" are used interchangeably.

Twyman's law, Any number that looks surprisingly good, surprisingly bad, or otherwise "interesting" is probably the result of a data or measurement error, not a real effect, treat exciting results with the most suspicion, not the least. From Kohavi, Tang & Xu, Trustworthy Online Controlled Experiments (Cambridge University Press, 2020).

Unit of randomisation, The entity that gets randomly assigned to a group, typically a user, but sometimes a session, device, account, or geographic region, chosen so that no single unit can experience both control and treatment in a way that would contaminate the comparison.

Variation, A specific experience/arm in an experiment; "treatment" is a variation, and an experiment can have more than one non control variation (A/B/n testing).

Assignment & randomisation.

Assignment, The act of deciding which variation a given unit sees, typically done once via deterministic hashing so the same unit always lands in the same group for the life of the experiment.

Bootstrapped flag payload, The set of flag/experiment assignment values delivered to a client (often embedded at page load or app start) so the client can render the correct variation immediately, without waiting on a network round trip, the standard fix for flicker.

Bucket space, The numeric range (e.g., 0, 9999) that a hash function maps unit IDs into; a split ratio is implemented by carving this range into contiguous or allocated sub ranges for each variation.

bucketVersion, A version counter attached to a unit's bucketing so that when the assignment logic changes, previously bucketed users can be forced to re bucket (or kept in place) in a controlled way rather than silently shifting.

Client side assignment, Assignment logic that runs in the browser or app, after the page/app has loaded, simpler to wire up but prone to flicker and to being blocked by ad blockers or slow network requests.

Deterministic hashing, Assignment method that runs a unit's ID (plus a seed identifying the experiment) through a hash function to produce a stable, repeatable bucket number, so the same unit always gets the same variation without needing to store an explicit assignment record.

Dilution, Loss of statistical sensitivity that happens when units are included in an experiment's analysis population but never actually experienced the difference between variations (e.g., counted before ever reaching the changed page), it dilutes the measured effect toward zero.

Exposure, The moment a unit actually encounters the experience difference between variations, as distinct from merely being assigned to a group, which can happen before the unit ever sees anything.

Exposure event, The logged event that marks that a unit was exposed to a specific variation; only units with an exposure event should typically be included in the experiment's analysis, which is why exposure logging (not just assignment logging) matters.

Fallback attribute, A secondary identifier used for bucketing when the primary hashAttribute isn't available or when preserving a user's assignment across an identity change (e.g., anonymous ID before login, user ID after) is required for sticky bucketing.

Flicker, The visible flash of the control/default experience before a client side experiment's JavaScript loads and swaps in the assigned variation, a known artifact of client side assignment.

hashAttribute, The configurable field (commonly a user ID, but could be a device ID, account ID, etc.) that deterministic hashing uses as the input identifying which unit is being assigned.

Randomisation, The mechanism ensuring each unit's assignment to a group is effectively random with respect to anything that could bias the comparison, which is what makes the resulting group difference interpretable as causal.

Server side assignment, Assignment logic that runs on a server before content is sent to the client, avoiding flicker and ad blocker issues, at the cost of needing server infrastructure and often added latency.

Split ratio, The proportion of traffic allocated to each variation (e.g., 50/50, 90/10), chosen based on risk tolerance and the sample size needed to detect an effect.

Sticky bucketing, Keeping a unit in the same variation across sessions or even across identity changes (e.g., anonymous to logged in), typically implemented with a fallbackAttribute and bucketVersion, so a user's experience doesn't flip mid experiment.

Instrumentation & data hygiene.

Client side assignment, Exposure, Exposure event, Flicker, see Assignment & randomisation above.

Event deduplication, Logic (client or server side) that collapses duplicate copies of the same logged event (from retries, double fires, or older SDK bugs) before they're counted, LaunchDarkly names outdated event deduplication behavior in older SDKs as one of the three commonest causes of sample ratio mismatch.

Identity stitching, The process of recognizing that multiple identifiers (anonymous device ID, logged in user ID, cross device IDs) refer to the same real world unit, so that a user's exposure and metric events are correctly attributed to one experiment assignment rather than fragmented across several.

Metrics.

Baseline conversion rate, The current, pre experiment rate at which the primary metric occurs in the control group, a required input to sample size and power calculations, since detecting a given relative lift is harder at metrics with very low or very high baseline rates.

Guardrail metric, A metric tracked during an experiment not because it's the thing you're trying to improve, but to make sure the treatment isn't quietly breaking something else important (page load time, error rate, unsubscribe rate) even while the primary metric looks good.

Metric sensitivity, How reliably a metric detects true effects at a given sample size, a function of its variance and its baseline rate; low sensitivity metrics need larger samples or variance reduction techniques like CUPED to produce a trustworthy read.

OEC (Overall Evaluation Criterion), The single metric (or small composite) an organisation agrees in advance will determine whether an experiment is a win, chosen to represent long term value rather than something easy to move short term, a core concept from Kohavi, Tang & Xu, Trustworthy Online Controlled Experiments.

Post stratification (CUPEDps), A variance reduction technique that adjusts for imbalances between experiment groups on pre experiment strata (segments), used alongside or combined with CUPED; GrowthBook documents combining CUPED with post stratification as "CUPEDps" on its Enterprise tier.

Primary metric, The one metric (ideally the OEC or a close proxy for it) that the experiment is designed and powered to move, and that determines ship/no ship.

Proxy metric, A metric used as a faster or more measurable stand in for something you actually care about but can't measure directly or quickly enough (e.g., click through as a proxy for long term engagement), useful, but its correlation with the real outcome has to be trusted, not assumed.

Ratio metric, A metric expressed as one quantity divided by another (e.g., revenue per session, clicks per impression) rather than a simple count or rate per unit, statistically trickier to compute variance for than a metric with one row per randomisation unit, which is why platforms like PostHog explicitly support "ratio metrics" as a distinct metric type in their frequentist engine.

Secondary metric, A metric monitored for additional insight or diagnostic value during an experiment, but not the one the ship decision hinges on.

Variance, Statistical spread of a metric's values across units; higher variance makes true effects harder to detect at a given sample size, which is why variance reduction techniques like CUPED matter.

Variance reduction, Any technique (most notably CUPED, and CUPED plus post stratification) that reduces a metric's variance using information available before or alongside the raw experiment data, letting the same sample size detect smaller effects or reach significance faster.

Statistical inference.

Alpha, The significance threshold you commit to before running an experiment (commonly 0.05), the maximum acceptable probability of a type I error (a false positive) under a fixed horizon test.

Always valid inference, A statistical framework, developed for Optimizely's Stats Engine (Johari, Pekelis & Walsh, "Always Valid Inference," arXiv:1512.04922), that produces p values and confidence intervals valid to look at any time during an experiment, not just at a pre committed sample size, the theoretical basis that makes continuous peeking safe under sequential testing.

Bayesian inference, A statistical approach that updates a probability distribution over the true effect as data arrives, and reports results like "probability that variant B is better than control" rather than a p value; several major platforms (PostHog, LaunchDarkly) let you choose Bayesian or frequentist per experiment.

Chi squared test, The standard statistical test for comparing observed counts against expected counts across categories; used to detect sample ratio mismatch by testing whether the observed traffic split across variations differs from the intended split more than chance would explain.

Confidence interval, A range of plausible values for the true effect size, computed so that (under repeated experiments) it would contain the true value some stated percentage of the time (commonly 95%), read alongside the p value, since a statistically significant but tiny interval may not be practically meaningful.

False discovery rate (FDR), Among all the metrics or comparisons you called "significant," the expected proportion that are actually false positives, a correction target (as opposed to family wise error rate) that's more forgiving when you're checking many metrics at once, and is one of the two techniques (alongside mSPRT) underlying Optimizely's Stats Engine.

Family wise error rate, The probability of making at least one type I error across a whole family of comparisons or metrics, the stricter alternative to false discovery rate control, and the classic justification for corrections like Bonferroni when running many simultaneous tests.

Fixed horizon, A testing approach where the sample size (or run duration) is decided in advance and the statistical test is only valid if you wait until that pre committed point to look at results, the traditional alternative to sequential testing, and the reason peeking early under a fixed horizon test inflates false positives.

Frequentist inference, The classical statistical approach (p values, confidence intervals, null hypothesis significance testing) that treats the true effect as a fixed unknown quantity and asks how likely the observed data would be under a null hypothesis of no effect.

mSPRT (mixture Sequential Probability Ratio Test), The specific sequential testing method underlying Optimizely's Stats Engine, combined with false discovery rate control, that produces always valid p values and confidence intervals safe to check at any time. Documented in Johari, Pekelis & Walsh, "Always Valid Inference: Bringing Sequential Analysis to A/B Testing" (arXiv:1512.04922).

Null hypothesis, The default assumption in a frequentist test that there is no difference between control and treatment; the p value measures how surprising the observed data would be if the null hypothesis were true.

p value, The probability, under the null hypothesis, of observing a result at least as extreme as the one measured; a small p value (below alpha) is conventionally treated as evidence against the null hypothesis, but a p value is not the probability the null hypothesis is true.

Practical significance, Whether an effect, even if statistically significant, is large enough to actually matter for the business or product decision at hand, a statistically significant 0.01% lift can be real but practically irrelevant.

Sequential testing, Any statistical method (such as mSPRT based always valid inference) designed to remain valid even when results are checked repeatedly over the course of an experiment, rather than only at one pre committed endpoint, the antidote to the peeking problem. LaunchDarkly moved to frequentist sequential testing for mean and percentile metrics in guarded rollouts starting January 2026.

Statistical power, The probability that an experiment will correctly detect a true effect of a given size, if it exists, power is a function of sample size, baseline variance, alpha, and the effect size (MDE) you're trying to detect.

Two sample t test, A classical frequentist test comparing the means of two groups; GrowthBook's frequentist engine documents computing two sample t tests on relative percent change, and it's the general workhorse behind many "is this metric different between control and treatment" comparisons.

Type I error, A false positive: concluding there's a real effect (rejecting the null hypothesis) when there actually isn't one. Its rate is bounded by alpha in a properly run fixed horizon test.

Type II error, A false negative: failing to detect a real effect that does exist. Its probability is.

Sizing an experiment.

Minimum detectable effect (MDE), The smallest effect size an experiment is designed to reliably detect, given its sample size, power target, alpha, and the metric's baseline rate and variance, a required input you choose deliberately, not a byproduct of just "running until it feels done."

Sample size, The number of units (per group) required to reach the desired statistical power for detecting the MDE at the chosen alpha, computed from baseline rate, variance, MDE, power, and alpha before the experiment starts.

Trust checks & pitfalls.

Fabijan four stage taxonomy, A framework from Fabijan et al., KDD 2019, "Diagnosing Sample Ratio Mismatch in Online Controlled Experiments," that locates the root cause of an SRM in one of four pipeline stages: Assignment, Execution, Log Processing, or Analysis, used to systematically narrow down why a mismatch happened rather than guessing.

Family wise error rate, False discovery rate, see Statistical inference.

HARKing, "Hypothesizing After the Results are Known", presenting a post hoc finding (discovered by digging through data after the fact) as though it had been the pre registered hypothesis all along, which hides that it hasn't been validated on independent data and is prone to being a false positive.

Holdout, A group of units deliberately kept on the old/control experience for an extended period (often across many shipped features), used to measure the cumulative long run impact of a whole stream of changes rather than any single experiment.

Local holdout, A holdout scoped to specific flag rules or a specific feature area rather than an entire project's traffic, Optimizely shipped local holdouts in 2026 as a way to measure cumulative impact without holding back an entire product's traffic.

Multiple comparisons, The statistical problem that arises when you run many simultaneous tests (many metrics, many segments, many variations): the more comparisons you make, the more likely at least one shows a "significant" result purely by chance, addressed by false discovery rate or family wise error rate corrections.

Mutual exclusion group, A configuration where a set of experiments are set up so that no single unit can be a participant in more than one experiment in the group at the same time, preventing interaction effects between concurrent tests that touch the same part of the product.

Peeking, Looking at an experiment's results before its pre committed fixed horizon endpoint and making decisions (like stopping early because it looks significant) based on that early look, invalidates the statistical guarantees of a fixed horizon test unless the underlying method is a sequential/always valid one designed for it.

Post hoc segmentation, Slicing experiment results by a segment (device type, geography, user tenure) that was chosen after seeing the data, looking for where the effect shows up, informative for generating new hypotheses, but not valid evidence on its own because of the multiple comparisons problem; a real finding here should be re tested, not shipped on.

Sample ratio mismatch (SRM), A statistically significant deviation between the intended traffic split (e.g., 50/50) and the observed split of units across variations, the single most important trust/sanity check on an experiment, because if the groups themselves aren't balanced as designed, no metric comparison downstream can be trusted. Detected with a chi squared test; a conservative p 0.0005 is a commonly used (though not universally standardized) threshold for flagging severe SRM.

Feature delivery & targeting.

Feature flag, A runtime switch that turns a piece of functionality on or off (or routes users to different variants of it) without deploying new code, the underlying mechanism that both simple rollouts and full experiments are typically built on top of.

Guarded rollout, A release mechanism that sits between a plain feature flag and a full statistical experiment: it gradually shifts traffic to a new version of a feature while monitoring metrics for regressions or SRM, and can automatically pause or roll back if something looks wrong. LaunchDarkly calls this a "guarded rollout."

Kill switch, A feature flag (or dedicated mechanism) whose sole purpose is to instantly disable a feature in production if something goes wrong, without a code deploy.

OpenFeature, A CNCF (Cloud Native Computing Foundation) project providing a vendor neutral, open source API specification for feature flagging, so application code can be written against a standard interface rather than a specific vendor's SDK. Accepted into the CNCF on 17 June 2022 and promoted to Incubating maturity on 21 November 2023; licensed Apache 2.0; still at Incubating (not Graduated) maturity as of August 2026.

Personalization, Serving different experiences to different users or segments based on attributes (not necessarily as part of a controlled experiment), related to but distinct from A/B testing, since personalization rules may be applied without a control group to measure causal effect.

Targeting rule, A condition (based on user attributes, segment membership, geography, etc.) that determines which users are eligible for or routed into a particular flag, experiment, or rollout.

Vendor & tool landscape.

Product names and ownership in this space have changed substantially; use current names only.

Adobe Experience Platform Web SDK, The current recommended client side integration path for Adobe Target (the alloy.js based SDK), which Adobe now directs new customers to use instead of the older at.js library; Adobe provides an at.js 2.x becomes Web SDK migration guide.

Amplitude Experiment, Amplitude's experimentation product, which lists CUPED, holdouts, and mutual exclusion groups among its built in features. In May 2026, Amplitude took over the Statsig brand, platform, and customer base (while Statsig's engineering team remained at OpenAI); Amplitude says it will maintain the Statsig platform and converge roadmaps with Amplitude Experiment over time, though exact long term plans for the two products are not yet announced.

Eppo by Datadog, Datadog's experimentation offering, formed after Datadog acquired Eppo (announced 5 May 2025, reported $220M) and folded it into Datadog's Product Analytics, RUM, and Session Replay suite.

GrowthBook, An open source experimentation platform. Its documented v2 hashing algorithm (double FNV 32a hash into 10,000 buckets) is the recommended assignment method, replacing a v1 algorithm with a documented bias flaw. GrowthBook runs CUPED as an org wide default on its Pro/Enterprise tiers and combines it with post stratification (CUPEDps) on Enterprise; its frequentist engine computes two sample t tests on relative percent change.

Harness Feature Management & Experimentation (Harness FME), The product formerly known as Split.io, after Harness acquired Split.io in June 2024; the split.io brand still appears in places, but the product is now sold as Harness FME.

LaunchDarkly experimentation, LaunchDarkly's experimentation and guarded rollout capability. It ships both Bayesian and frequentist statistical methods; since January 2026, it uses frequentist sequential testing for mean and percentile metrics in guarded rollouts (results from before that change display under the original Bayesian method). It surfaces SRM warnings at 99% or greater probability of a rate mismatch, and can automatically roll back a guarded rollout on SRM or on failure to reach a minimum context count.

Optimizely Feature Experimentation, The current name for what was previously "Optimizely Full Stack" (renamed; legacy Full Stack was sunset 29 July 2024, with the Feature Experimentation project experience the default since February 2021). Its underlying Stats Engine uses mSPRT based sequential testing plus false discovery rate control for always valid inference.

Optimizely Web Experimentation, Optimizely's browser side (client side) experimentation product, distinct from Feature Experimentation (which targets server/full stack experiments).

PostHog experiments, PostHog's experimentation feature, which supports both frequentist (t tests/confidence intervals over funnel, mean, and ratio metrics) and Bayesian ("probability variant B is better") statistical methods, selectable as an org wide default or overridden per experiment.

Statsig, An experimentation and feature flagging platform. OpenAI acquired Statsig for approximately $1.1 billion in an all stock deal announced 2 September 2025, and Statsig's founder became OpenAI's CTO of Applications. In May 2026, Amplitude took over the Statsig brand, platform, and customer base while the Statsig engineering team remained at OpenAI, the commercial product and the team that built it are now separated. Long term product plans are not yet announced.

(Retired) Google Optimize / Optimize 360, Google's former A/B testing products; both were sunset on 30 September 2023 and no longer exist. Google directs users toward third party experimentation tools integrated with GA4 for analysis. This entry is included only so a reader doesn't mistake references to it in older material as a current option.

Going deeper.

For the statistics underpinning several terms above, always valid inference, CUPED, SRM diagnosis, see L06 P values, Intervals & the Two Engines, L07 Sample Ratio Mismatch & Trust Checks, and L08 Peeking, Sequential Testing & Multiple Comparisons. For assignment mechanics and vendor landscape, see L02 Randomisation & Assignment and L09 Flags, Guarded Rollouts, Targeting & the Landscape. See also./concepts.md and./ index.md for this guide's overview.
