# Dictionary — Experimentation & A/B Testing

> Every term you'll meet across this guide, defined plainly, in one place.

**Tier:** Reference
**Lesson handle:** dictionary

## Core concepts

**A/A test** — An experiment where both groups get the identical experience, run to check that the randomisation, instrumentation and statistics are behaving correctly (roughly equal split, no false-positive metric movement) before you trust the pipeline for real A/B tests.

**A/B test** — A controlled experiment that randomly splits units (usually users) into two or more groups, shows each group a different experience, and compares a metric between groups to estimate the causal effect of the difference.

**Carryover effect** — Contamination between a previous experiment and a current one, or between arms of the same experiment, because a unit's earlier exposure to a treatment changes how it behaves later even after the treatment is removed — a threat when reusing traffic pools too soon after a prior test.

**Control** — The group in an experiment that gets the existing, unchanged experience; the baseline every other group (the treatment or variations) is compared against.

**Interaction effect** — A situation where the effect of one experiment on a metric depends on which arm of a second, concurrent experiment a unit is also in — the reason mutual exclusion groups exist.

**Novelty effect** — A treatment's early lift (or dip) that comes from users noticing and reacting to *change itself*, not the change's actual value, and that fades as they get used to it — a reason to run experiments long enough to look past the first days.

**Primacy effect** — The mirror image of the novelty effect: an initial *underperformance* of a treatment because existing users are anchored to old habits and need time to adjust, after which the treatment's true effect shows through.

**Seasonality** — Metric variation driven by calendar/time patterns (day of week, holidays, paydays) rather than the treatment — a reason experiment duration should cover full cycles (commonly at least one full week, ideally more) rather than stopping mid-cycle.

**Treatment** — Any group in an experiment that receives a different experience from control; when there's exactly one, "treatment" and "variation" are used interchangeably.

**Twyman's law** — Any number that looks surprisingly good, surprisingly bad, or otherwise "interesting" is probably the result of a data or measurement error, not a real effect — treat exciting results with the most suspicion, not the least. From Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments* (Cambridge University Press, 2020).

**Unit of randomisation** — The entity that gets randomly assigned to a group — typically a user, but sometimes a session, device, account, or geographic region — chosen so that no single unit can experience both control and treatment in a way that would contaminate the comparison.

**Variation** — A specific experience/arm in an experiment; "treatment" is a variation, and an experiment can have more than one non-control variation (A/B/n testing).

## Assignment & randomisation

**Assignment** — The act of deciding which variation a given unit sees, typically done once via deterministic hashing so the same unit always lands in the same group for the life of the experiment.

**Bootstrapped flag payload** — The set of flag/experiment assignment values delivered to a client (often embedded at page load or app start) so the client can render the correct variation immediately, without waiting on a network round trip — the standard fix for flicker.

**Bucket space** — The numeric range (e.g., 0–9999) that a hash function maps unit IDs into; a split ratio is implemented by carving this range into contiguous or allocated sub-ranges for each variation.

**bucketVersion** — A version counter attached to a unit's bucketing so that when the assignment logic changes, previously-bucketed users can be forced to re-bucket (or kept in place) in a controlled way rather than silently shifting.

**Client-side assignment** — Assignment logic that runs in the browser or app, after the page/app has loaded — simpler to wire up but prone to flicker and to being blocked by ad blockers or slow network requests.

**Deterministic hashing** — Assignment method that runs a unit's ID (plus a seed identifying the experiment) through a hash function to produce a stable, repeatable bucket number, so the same unit always gets the same variation without needing to store an explicit assignment record.

**Dilution** — Loss of statistical sensitivity that happens when units are included in an experiment's analysis population but never actually experienced the difference between variations (e.g., counted before ever reaching the changed page) — it dilutes the measured effect toward zero.

**Exposure** — The moment a unit actually encounters the experience difference between variations — as distinct from merely being assigned to a group, which can happen before the unit ever sees anything.

**Exposure event** — The logged event that marks that a unit was exposed to a specific variation; only units with an exposure event should typically be included in the experiment's analysis, which is why exposure logging (not just assignment logging) matters.

**Fallback attribute** — A secondary identifier used for bucketing when the primary hashAttribute isn't available or when preserving a user's assignment across an identity change (e.g., anonymous ID before login, user ID after) is required for sticky bucketing.

**Flicker** — The visible flash of the control/default experience before a client-side experiment's JavaScript loads and swaps in the assigned variation — a known artifact of client-side assignment.

**hashAttribute** — The configurable field (commonly a user ID, but could be a device ID, account ID, etc.) that deterministic hashing uses as the input identifying which unit is being assigned.

**Randomisation** — The mechanism ensuring each unit's assignment to a group is effectively random with respect to anything that could bias the comparison, which is what makes the resulting group difference interpretable as causal.

**Server-side assignment** — Assignment logic that runs on a server before content is sent to the client, avoiding flicker and ad-blocker issues, at the cost of needing server infrastructure and often added latency.

**Split ratio** — The proportion of traffic allocated to each variation (e.g., 50/50, 90/10) — chosen based on risk tolerance and the sample size needed to detect an effect.

**Sticky bucketing** — Keeping a unit in the same variation across sessions or even across identity changes (e.g., anonymous-to-logged-in), typically implemented with a fallbackAttribute and bucketVersion, so a user's experience doesn't flip mid-experiment.

## Instrumentation & data hygiene

**Client-side assignment**, **Exposure**, **Exposure event**, **Flicker** — see *Assignment & randomisation* above.

**Event deduplication** — Logic (client- or server-side) that collapses duplicate copies of the same logged event (from retries, double-fires, or older SDK bugs) before they're counted — LaunchDarkly names outdated event deduplication behavior in older SDKs as one of the three commonest causes of sample ratio mismatch.

**Identity stitching** — The process of recognizing that multiple identifiers (anonymous device ID, logged-in user ID, cross-device IDs) refer to the same real-world unit, so that a user's exposure and metric events are correctly attributed to one experiment assignment rather than fragmented across several.

## Metrics

**Baseline conversion rate** — The current, pre-experiment rate at which the primary metric occurs in the control group — a required input to sample-size and power calculations, since detecting a given relative lift is harder at metrics with very low or very high baseline rates.

**Guardrail metric** — A metric tracked during an experiment not because it's the thing you're trying to improve, but to make sure the treatment isn't quietly breaking something else important (page load time, error rate, unsubscribe rate) even while the primary metric looks good.

**Metric sensitivity** — How reliably a metric detects true effects at a given sample size — a function of its variance and its baseline rate; low-sensitivity metrics need larger samples or variance-reduction techniques like CUPED to produce a trustworthy read.

**OEC (Overall Evaluation Criterion)** — The single metric (or small composite) an organisation agrees in advance will determine whether an experiment is a win, chosen to represent long-term value rather than something easy to move short-term — a core concept from Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments*.

**Post-stratification (CUPEDps)** — A variance-reduction technique that adjusts for imbalances between experiment groups on pre-experiment strata (segments), used alongside or combined with CUPED; GrowthBook documents combining CUPED with post-stratification as "CUPEDps" on its Enterprise tier.

**Primary metric** — The one metric (ideally the OEC or a close proxy for it) that the experiment is designed and powered to move, and that determines ship/no-ship.

**Proxy metric** — A metric used as a faster or more measurable stand-in for something you actually care about but can't measure directly or quickly enough (e.g., click-through as a proxy for long-term engagement) — useful, but its correlation with the real outcome has to be trusted, not assumed.

**Ratio metric** — A metric expressed as one quantity divided by another (e.g., revenue per session, clicks per impression) rather than a simple count or rate per unit — statistically trickier to compute variance for than a metric with one row per randomisation unit, which is why platforms like PostHog explicitly support "ratio metrics" as a distinct metric type in their frequentist engine.

**Secondary metric** — A metric monitored for additional insight or diagnostic value during an experiment, but not the one the ship decision hinges on.

**Variance** — Statistical spread of a metric's values across units; higher variance makes true effects harder to detect at a given sample size, which is why variance-reduction techniques like CUPED matter.

**Variance reduction** — Any technique (most notably CUPED, and CUPED plus post-stratification) that reduces a metric's variance using information available before or alongside the raw experiment data, letting the same sample size detect smaller effects or reach significance faster.

## Statistical inference

**Alpha** — The significance threshold you commit to before running an experiment (commonly 0.05) — the maximum acceptable probability of a type I error (a false positive) under a fixed-horizon test.

**Always-valid inference** — A statistical framework, developed for Optimizely's Stats Engine (Johari, Pekelis & Walsh, "Always Valid Inference," arXiv:1512.04922), that produces p-values and confidence intervals valid to look at *any time* during an experiment, not just at a pre-committed sample size — the theoretical basis that makes continuous peeking safe under sequential testing.

**Bayesian inference** — A statistical approach that updates a probability distribution over the true effect as data arrives, and reports results like "probability that variant B is better than control" rather than a p-value; several major platforms (PostHog, LaunchDarkly) let you choose Bayesian or frequentist per experiment.

**Chi-squared test** — The standard statistical test for comparing observed counts against expected counts across categories; used to detect sample ratio mismatch by testing whether the observed traffic split across variations differs from the intended split more than chance would explain.

**Confidence interval** — A range of plausible values for the true effect size, computed so that (under repeated experiments) it would contain the true value some stated percentage of the time (commonly 95%) — read alongside the p-value, since a statistically significant but tiny interval may not be practically meaningful.

**False discovery rate (FDR)** — Among all the metrics or comparisons you called "significant," the expected proportion that are actually false positives — a correction target (as opposed to family-wise error rate) that's more forgiving when you're checking many metrics at once, and is one of the two techniques (alongside mSPRT) underlying Optimizely's Stats Engine.

**Family-wise error rate** — The probability of making *at least one* type I error across a whole family of comparisons or metrics — the stricter alternative to false discovery rate control, and the classic justification for corrections like Bonferroni when running many simultaneous tests.

**Fixed horizon** — A testing approach where the sample size (or run duration) is decided in advance and the statistical test is only valid if you wait until that pre-committed point to look at results — the traditional alternative to sequential testing, and the reason peeking early under a fixed-horizon test inflates false positives.

**Frequentist inference** — The classical statistical approach (p-values, confidence intervals, null hypothesis significance testing) that treats the true effect as a fixed unknown quantity and asks how likely the observed data would be under a null hypothesis of no effect.

**mSPRT (mixture Sequential Probability Ratio Test)** — The specific sequential-testing method underlying Optimizely's Stats Engine, combined with false discovery rate control, that produces always-valid p-values and confidence intervals safe to check at any time. Documented in Johari, Pekelis & Walsh, "Always Valid Inference: Bringing Sequential Analysis to A/B Testing" (arXiv:1512.04922).

**Null hypothesis** — The default assumption in a frequentist test that there is no difference between control and treatment; the p-value measures how surprising the observed data would be if the null hypothesis were true.

**p-value** — The probability, under the null hypothesis, of observing a result at least as extreme as the one measured; a small p-value (below alpha) is conventionally treated as evidence against the null hypothesis, but a p-value is not the probability the null hypothesis is true.

**Practical significance** — Whether an effect, even if statistically significant, is large enough to actually matter for the business or product decision at hand — a statistically significant 0.01% lift can be real but practically irrelevant.

**Sequential testing** — Any statistical method (such as mSPRT-based always-valid inference) designed to remain valid even when results are checked repeatedly over the course of an experiment, rather than only at one pre-committed endpoint — the antidote to the peeking problem. LaunchDarkly moved to frequentist sequential testing for mean and percentile metrics in guarded rollouts starting January 2026.

**Statistical power** — The probability that an experiment will correctly detect a true effect of a given size, if it exists — power is a function of sample size, baseline variance, alpha, and the effect size (MDE) you're trying to detect.

**Two-sample t-test** — A classical frequentist test comparing the means of two groups; GrowthBook's frequentist engine documents computing two-sample t-tests on relative percent change, and it's the general workhorse behind many "is this metric different between control and treatment" comparisons.

**Type I error** — A false positive: concluding there's a real effect (rejecting the null hypothesis) when there actually isn't one. Its rate is bounded by alpha in a properly run fixed-horizon test.

**Type II error** — A false negative: failing to detect a real effect that does exist. Its probability is `1 − statistical power`.

## Sizing an experiment

**Minimum detectable effect (MDE)** — The smallest effect size an experiment is designed to reliably detect, given its sample size, power target, alpha, and the metric's baseline rate and variance — a required input you choose deliberately, not a byproduct of just "running until it feels done."

**Sample size** — The number of units (per group) required to reach the desired statistical power for detecting the MDE at the chosen alpha — computed from baseline rate, variance, MDE, power, and alpha before the experiment starts.

## Trust checks & pitfalls

**Fabijan four-stage taxonomy** — A framework from Fabijan et al., KDD 2019, "Diagnosing Sample Ratio Mismatch in Online Controlled Experiments," that locates the root cause of an SRM in one of four pipeline stages: Assignment, Execution, Log Processing, or Analysis — used to systematically narrow down why a mismatch happened rather than guessing.

**Family-wise error rate**, **False discovery rate**, — see *Statistical inference*.

**HARKing** — "Hypothesizing After the Results are Known" — presenting a post-hoc finding (discovered by digging through data after the fact) as though it had been the pre-registered hypothesis all along, which hides that it hasn't been validated on independent data and is prone to being a false positive.

**Holdout** — A group of units deliberately kept on the old/control experience for an extended period (often across many shipped features), used to measure the cumulative long-run impact of a whole stream of changes rather than any single experiment.

**Local holdout** — A holdout scoped to specific flag rules or a specific feature area rather than an entire project's traffic — Optimizely shipped local holdouts in 2026 as a way to measure cumulative impact without holding back an entire product's traffic.

**Multiple comparisons** — The statistical problem that arises when you run many simultaneous tests (many metrics, many segments, many variations): the more comparisons you make, the more likely at least one shows a "significant" result purely by chance — addressed by false discovery rate or family-wise error rate corrections.

**Mutual exclusion group** — A configuration where a set of experiments are set up so that no single unit can be a participant in more than one experiment in the group at the same time, preventing interaction effects between concurrent tests that touch the same part of the product.

**Peeking** — Looking at an experiment's results before its pre-committed fixed-horizon endpoint and making decisions (like stopping early because it looks significant) based on that early look — invalidates the statistical guarantees of a fixed-horizon test unless the underlying method is a sequential/always-valid one designed for it.

**Post-hoc segmentation** — Slicing experiment results by a segment (device type, geography, user tenure) that was chosen *after* seeing the data, looking for where the effect shows up — informative for generating new hypotheses, but not valid evidence on its own because of the multiple comparisons problem; a real finding here should be re-tested, not shipped on.

**Sample ratio mismatch (SRM)** — A statistically significant deviation between the intended traffic split (e.g., 50/50) and the observed split of units across variations — the single most important trust/sanity check on an experiment, because if the groups themselves aren't balanced as designed, no metric comparison downstream can be trusted. Detected with a chi-squared test; a conservative p < 0.0005 is a commonly used (though not universally standardized) threshold for flagging severe SRM.

## Feature delivery & targeting

**Feature flag** — A runtime switch that turns a piece of functionality on or off (or routes users to different variants of it) without deploying new code — the underlying mechanism that both simple rollouts and full experiments are typically built on top of.

**Guarded rollout** — A release mechanism that sits between a plain feature flag and a full statistical experiment: it gradually shifts traffic to a new version of a feature while monitoring metrics for regressions or SRM, and can automatically pause or roll back if something looks wrong. LaunchDarkly calls this a "guarded rollout."

**Kill switch** — A feature flag (or dedicated mechanism) whose sole purpose is to instantly disable a feature in production if something goes wrong, without a code deploy.

**OpenFeature** — A CNCF (Cloud Native Computing Foundation) project providing a vendor-neutral, open-source API specification for feature flagging, so application code can be written against a standard interface rather than a specific vendor's SDK. Accepted into the CNCF on 17 June 2022 and promoted to Incubating maturity on 21 November 2023; licensed Apache-2.0; still at Incubating (not Graduated) maturity as of August 2026.

**Personalization** — Serving different experiences to different users or segments based on attributes (not necessarily as part of a controlled experiment) — related to but distinct from A/B testing, since personalization rules may be applied without a control group to measure causal effect.

**Targeting rule** — A condition (based on user attributes, segment membership, geography, etc.) that determines which users are eligible for or routed into a particular flag, experiment, or rollout.

## Vendor & tool landscape

Product names and ownership in this space have changed substantially; use current names only.

**Adobe Experience Platform Web SDK** — The current recommended client-side integration path for Adobe Target (the `alloy.js`-based SDK), which Adobe now directs new customers to use instead of the older at.js library; Adobe provides an at.js 2.x → Web SDK migration guide.

**Amplitude Experiment** — Amplitude's experimentation product, which lists CUPED, holdouts, and mutual exclusion groups among its built-in features. In May 2026, Amplitude took over the Statsig brand, platform, and customer base (while Statsig's engineering team remained at OpenAI); Amplitude says it will maintain the Statsig platform and converge roadmaps with Amplitude Experiment over time, though exact long-term plans for the two products are not yet announced.

**Eppo by Datadog** — Datadog's experimentation offering, formed after Datadog acquired Eppo (announced 5 May 2025, reported ~$220M) and folded it into Datadog's Product Analytics, RUM, and Session Replay suite.

**GrowthBook** — An open-source experimentation platform. Its documented v2 hashing algorithm (double FNV-32a hash into 10,000 buckets) is the recommended assignment method, replacing a v1 algorithm with a documented bias flaw. GrowthBook runs CUPED as an org-wide default on its Pro/Enterprise tiers and combines it with post-stratification (CUPEDps) on Enterprise; its frequentist engine computes two-sample t-tests on relative percent change.

**Harness Feature Management & Experimentation (Harness FME)** — The product formerly known as Split.io, after Harness acquired Split.io in June 2024; the split.io brand still appears in places, but the product is now sold as Harness FME.

**LaunchDarkly experimentation** — LaunchDarkly's experimentation and guarded-rollout capability. It ships both Bayesian and frequentist statistical methods; since January 2026, it uses frequentist sequential testing for mean and percentile metrics in guarded rollouts (results from before that change display under the original Bayesian method). It surfaces SRM warnings at 99%-or-greater probability of a rate mismatch, and can automatically roll back a guarded rollout on SRM or on failure to reach a minimum context count.

**Optimizely Feature Experimentation** — The current name for what was previously "Optimizely Full Stack" (renamed; legacy Full Stack was sunset 29 July 2024, with the Feature Experimentation project experience the default since February 2021). Its underlying Stats Engine uses mSPRT-based sequential testing plus false discovery rate control for always-valid inference.

**Optimizely Web Experimentation** — Optimizely's browser-side (client-side) experimentation product, distinct from Feature Experimentation (which targets server/full-stack experiments).

**PostHog experiments** — PostHog's experimentation feature, which supports both frequentist (t-tests/confidence intervals over funnel, mean, and ratio metrics) and Bayesian ("probability variant B is better") statistical methods, selectable as an org-wide default or overridden per experiment.

**Statsig** — An experimentation and feature-flagging platform. OpenAI acquired Statsig for approximately $1.1 billion in an all-stock deal announced 2 September 2025, and Statsig's founder became OpenAI's CTO of Applications. In May 2026, Amplitude took over the Statsig brand, platform, and customer base while the Statsig engineering team remained at OpenAI — the commercial product and the team that built it are now separated. Long-term product plans are not yet announced.

**(Retired) Google Optimize / Optimize 360** — Google's former A/B testing products; both were sunset on 30 September 2023 and no longer exist. Google directs users toward third-party experimentation tools integrated with GA4 for analysis. This entry is included only so a reader doesn't mistake references to it in older material as a current option.

## Going deeper

For the statistics underpinning several terms above — always-valid inference, CUPED, SRM diagnosis — see [L06 P-values, Intervals & the Two Engines](./lessons/L06-p-values-intervals-and-the-two-engines.md), [L07 Sample Ratio Mismatch & Trust Checks](./lessons/L07-sample-ratio-mismatch-and-trust-checks.md), and [L08 Peeking, Sequential Testing & Multiple Comparisons](./lessons/L08-peeking-sequential-and-multiple-comparisons.md). For assignment mechanics and vendor landscape, see [L02 Randomisation & Assignment](./lessons/L02-randomisation-and-assignment.md) and [L09 Flags, Guarded Rollouts, Targeting & the Landscape](./lessons/L09-flags-guarded-rollouts-and-targeting.md). See also [../concepts.md](./concepts.md) and [../_index.md](./_index.md) for this guide's overview.
