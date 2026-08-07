# P-values, Intervals & the Two Engines

> What the readout actually licenses: p-values and the four things they are not, confidence intervals, practical significance, and frequentist vs Bayesian engines side by side.

**Tier:** Advanced  ·  **Lesson handle:** Take one experiment's result — a lift, a confidence interval, a p-value — and write down, in plain sentences, everything that number does and does not let you claim. Then run the same underlying data through the mental model of both a frequentist and a Bayesian readout and compare the two sentences you'd actually say out loud.

---

## Intuition

Imagine a courtroom. The jury doesn't get told "the defendant is 73% likely to be guilty." That number doesn't exist in the frequentist courtroom — juries are asked a different, narrower question: *if the defendant were actually innocent, how surprising would this evidence be?* If the evidence would be wildly surprising under innocence, they convict. But "the evidence is surprising if he's innocent" is not the same statement as "he is probably guilty," even though in casual conversation people collapse the two constantly. That collapse is exactly the mistake this lesson exists to prevent, except the defendant is your button color and the jury is you at 11pm squinting at a dashboard.

A p-value is the courtroom's surprise measure. It asks: *if the change actually did nothing (the null hypothesis is true), how likely is it that random sampling alone would produce a result this extreme or more extreme?* That's it. That's the whole definition. It is a statement about the data's compatibility with a hypothesis of zero effect — not a statement about how likely your change is to be good, not a statement about how big the effect is, and not a statement about whether you should ship. People read p=0.03 and hear "97% chance this is real." That sentence is not what the math said. The gap between what a p-value literally says and what people want it to say is the single most consequential misunderstanding in applied statistics, and it is why so many teams ship changes that later evaporate.

Confidence intervals are the second half of the picture, and they carry information the p-value throws away. A p-value collapses an entire distribution of plausible effects into one pass/fail bit. A confidence interval keeps the shape: it's the range of effect sizes the data cannot rule out. An interval of [+0.1%, +0.3%] and an interval of [-5%, +8%] can both fail to cross zero-or-cross zero in ways that produce the exact same p-value threshold verdict, but they are telling you wildly different stories — one says "the effect is real but tiny," the other says "we genuinely don't know what happened here, could be anything." Reading only the star next to a p-value and ignoring the interval is like reading only the jury's verdict and ignoring how long they deliberated and how close the vote was.

Then there's a further layer that has nothing to do with statistics and everything to do with judgment: even a true, well-measured, statistically solid effect can be too small to matter. A tight interval of [+0.05%, +0.09%] on checkout conversion is a real, well-established effect — and also probably a "don't ship" for most businesses, because the engineering cost, the maintenance burden, and the opportunity cost of not testing something else outweigh a fraction of a percent. Statistical significance answers "is this probably not noise." Practical significance answers "is this worth anything." A result can pass the first test and fail the second, and a mature reader treats those as two separate questions with two separate answers, never one.

Finally, there isn't one universally agreed dialect for reporting all this. Some platforms speak frequentist — p-values, confidence intervals, the courtroom framing above. Others speak Bayesian — "there is an 87% probability that variant B is better than control," which sounds like the thing people wish the p-value said, because it is directly answering "how likely is B better," at the cost of requiring a prior belief baked into the math before you even ran the test. Modern experimentation platforms increasingly let you choose the dialect, or mix both, which means the same underlying click data can produce two differently-worded conclusions depending on which engine reads it. Knowing which dialect you're looking at — and what it can and cannot say — is not optional for anyone reading experiment dashboards for a living.

---

## What's actually happening

### The strict definition of a p-value, word by word

A p-value is: **the probability of observing data at least as extreme as what you actually observed, calculated under the assumption that the null hypothesis is true.**

Unpack every clause:

- **"Under the assumption that the null hypothesis is true"** — the p-value is not computed from reality as far as we know it. It's computed from a hypothetical world where your change had exactly zero effect. Every downstream number is a statement *about that hypothetical world*, not about the real one.
- **"Data at least as extreme as what you actually observed"** — not just the exact result you got, but that result or anything further from the null in the same direction (or both directions, for a two-sided test). This is why the p-value is a tail probability, not a point probability.
- **"The probability of observing"** — this is a statement about the sampling distribution of a statistic under repeated hypothetical experiments, not a statement about a single fixed fact.

So a p-value of 0.03 means: *if control and treatment truly performed identically, and you re-ran this exact experiment over and over, about 3% of those hypothetical re-runs would produce a gap this large or larger purely from random sampling noise.* That's a mouthful, and it's supposed to be — the awkwardness of the sentence is a feature, because every shortcut version of it introduces an error.

### What a p-value is not — four specific misreadings

**1. It is not the probability the null hypothesis is true.**
p(data | null true) is not the same quantity as p(null true | data). This is a form of the base-rate fallacy — confusing a conditional probability with its reverse. A p-value of 0.03 does *not* mean "there's a 3% chance nothing happened here." It means "if nothing happened here, this data (or more extreme) would occur about 3% of the time." Whether the null is actually likely to be true depends on things the p-value knows nothing about — how often changes like this one tend to work, how strong your prior evidence was, how many other hypotheses you tested alongside this one.

**2. It is not the probability the variant is better.**
Related to #1, but worth stating separately because it's the exact sentence people say out loud in meetings: "there's a 97% chance B is better." A frequentist p-value simply does not compute that quantity. To get a direct probability-that-B-is-better statement, you need a different framework entirely — Bayesian inference — which requires you to specify a prior belief about effect sizes before you start. Frequentist tooling and Bayesian tooling are answering genuinely different questions; you cannot get a Bayesian-flavored sentence out of frequentist math by force of hoping.

**3. It is not an effect size.**
A p-value tells you nothing about how big or how business-relevant the observed difference is. A p-value of 0.001 can come from a trivial 0.02% lift measured on ten million users — huge sample, tiny true effect, still statistically distinguishable from zero. A p-value of 0.08 can come from a genuinely large 8% lift measured on a small, noisy sample that just didn't run long enough to nail it down. Smaller p-value does not mean bigger effect. Reading the p-value as a magnitude is the same mistake as reading a thermometer as a speedometer — both are numbers, both come off a dashboard, neither tells you what the other one tells you.

**4. It is not a business decision.**
Even a p-value that is unambiguously small, attached to a confidence interval that is unambiguously tight and unambiguously excludes zero, still leaves open every question about whether shipping is the right call: engineering cost, maintenance burden, interaction with other features, whether the metric that moved is the metric that matters, whether the win generalizes past the population that was tested. The p-value closes exactly one question — "is this probably not pure noise" — and leaves every other question on the table. Treating "p < 0.05, ship it" as a complete decision procedure is outsourcing judgment to a threshold that was never designed to carry that weight.

### Reading a confidence interval as "what's not ruled out"

The most useful way to read a confidence interval is not "the true effect is probably in here" (that's a subtly Bayesian-sounding sentence a strict frequentist confidence interval doesn't license either — the correct frequentist reading is about the *procedure*: if you ran this experiment many times and built an interval the same way each time, about 95% of those intervals would contain the true effect). The practically useful reading, day to day, is simpler: **the interval is the set of effect sizes the data has not ruled out.**

Everything outside the interval is implausible given the data. Everything inside is still on the table. This reframing does two things for you immediately:

- A **narrow interval** means the data was informative — you've pinned the effect down to a tight band, whether that band includes zero or not.
- A **wide interval** means the data was uninformative — you genuinely don't know, and the honest thing to say is "we don't have enough signal yet," not "there's no effect."

This distinction — no effect vs. no information — is exactly the one dashboards with a single p-value threshold erase, and it's exactly the one a confidence interval restores. A test that stops early with a wide interval spanning both a large loss and a large gain has told you nothing about whether the change works. A test that runs long enough to produce a tight interval hugging zero has told you something real and specific: this change, whatever else it does, does not move this metric by a meaningful amount. Those are opposite conclusions that a naive "not significant" label would report identically.

### Statistical significance vs. practical significance

Statistical significance is a claim about noise: is the observed gap larger than sampling variation would plausibly produce by chance. Practical significance is a claim about consequence: does the size of that gap matter to the business, the user, or the roadmap. They are orthogonal axes, and every experiment result lives somewhere on the plane formed by crossing them.

- **Significant and meaningful** — the clean win. Real effect, big enough to matter. Ship.
- **Significant and trivial** — a real, well-measured, tiny effect. This is the trap: the significance stars make it look like a decisive result, but the interval is tight around a number too small to justify the engineering cost, the added complexity, or the opportunity cost of the roadmap slot. The correct call is usually no-ship even though the statistics are clean.
- **Not significant and would-be-meaningful** — the interval is wide and spans both "big loss" and "big win." This is not evidence of no effect; it's an inconclusive test that needs more sample, more time, or a redesign (see L05 on power and MDE). Calling this "no difference found" and moving on is a common, expensive misreading.
- **Not significant and trivial-if-real** — the interval is tight and centered near zero. This is the one case where "no meaningful effect" is actually the well-supported conclusion — you have both a lack of statistical signal *and* an interval narrow enough to rule out anything that would matter.

Only one of these four cells is a clean "the effect is both real and worth acting on." The other three all require a human to add judgment the p-value alone cannot supply — which is the whole reason this axis has to be checked explicitly and not inferred from a single asterisk.

```mermaid
flowchart TD
    Start(["Experiment result in hand"]) --> Q1{"Statistically significant?"}
    Q1 -- "Yes" --> Q2{"Practically meaningful?"}
    Q1 -- "No" --> Q3{"Practically meaningful?"}

    Q2 -- "Yes" --> A["Significant + meaningful<br/>Clean win -> ship"]
    Q2 -- "No" --> B["Significant + trivial<br/>Real effect, too small to matter -> usually no-ship"]

    Q3 -- "Yes" --> C["Not significant + would-be-meaningful<br/>Interval wide, spans a real win and a real loss -> inconclusive, gather more data"]
    Q3 -- "No" --> D["Not significant + trivial<br/>Interval tight around zero -> no meaningful effect, supported"]

    classDef ship fill:#1a7f37,color:#fff,stroke:#14532d
    classDef noship fill:#b45309,color:#fff,stroke:#7c2d12
    classDef unknown fill:#6b7280,color:#fff,stroke:#374151
    class A ship
    class B noship
    class C unknown
    class D noship
```

Only the top-left path is an unambiguous ship. Every other path needs a human decision the significance test alone cannot make — and the "not significant" branches split into two conclusions ("we don't know yet" vs. "we know it's nothing") that a single p-value threshold collapses into one undifferentiated label.

### Interval shape tells you which world you're in

Two intervals can attach to results that both clear (or both miss) a significance threshold, and still mean completely different things once you look at their shape.

```mermaid
flowchart LR
    subgraph Tight["Tight interval around a nonzero value"]
        direction LR
        Z1["0"] --- L1["+0.4%"] --- M1(("+0.6%")) --- U1["+0.8%"]
    end
    subgraph TightZero["Tight interval around zero"]
        direction LR
        L2["-0.2%"] --- M2(("0.0%")) --- U2["+0.2%"] --- Z2["0"]
    end
    subgraph Wide["Wide interval spanning zero"]
        direction LR
        L3["-8%"] --- M3(("+3%")) --- Z3["0"] --- U3["+14%"]
    end

    Tight -.->|"data was informative,<br/>effect is real but check size"| C1["Read: probably real,<br/>check practical significance"]
    TightZero -.->|"data was informative,<br/>effect is near zero"| C2["Read: probably no effect<br/>-- a genuine null finding"]
    Wide -.->|"data was NOT informative"| C3["Read: inconclusive --<br/>could be a big win or a big loss"]
```

The tight interval hugging a nonzero value and the tight interval hugging zero are both *informative* — the experiment told you something real, just opposite somethings. The wide interval spanning zero told you almost nothing regardless of where its midpoint happens to sit, and treating its midpoint as "the answer" is the mistake covered in Pitfall 6 below.

### The two-engine reality

Statistical significance testing comes in (at minimum) two competing philosophical traditions, and modern experimentation platforms increasingly expose both and let a team pick — sometimes per organization, sometimes per experiment.

**Frequentist inference** treats the true effect as a fixed, unknown constant and asks what the *data* would look like under repeated sampling if a hypothesis about that constant (usually "effect = 0") were true. Its native outputs are p-values, significance thresholds, and confidence intervals. It does not require you to state a prior belief about the effect before running the test.

**Bayesian inference** treats the true effect itself as uncertain and describes that uncertainty as a probability distribution, updated from a prior distribution using the observed data via Bayes' rule. Its native outputs are things like "the posterior probability that variant B beats control is 87%" or a credible interval, which — unlike a confidence interval — really can be read as "there's a 95% probability the true effect lies in this range," because that's the quantity Bayesian math is actually computing. The cost is that you have to specify a prior, and a poorly chosen or too-informative prior can bias results toward whatever you already believed.

Neither engine is "more correct" in the abstract; they answer different questions and carry different assumptions. What matters practically is knowing which one produced the sentence in front of you, because the two sentences sound similar and are not interchangeable:

- Frequentist: "the gap between control and treatment is statistically significant at p < 0.05" — a statement about how surprising this data would be under a null of zero effect.
- Bayesian: "there is an 87% probability that variant B is better than control" — a direct statement about the probability of a hypothesis, conditioned on a prior.

The same underlying exposure and conversion data can be routed through either engine and come back phrased in two genuinely different vocabularies:

```mermaid
sequenceDiagram
    participant Data as Raw experiment data<br/>(exposures, conversions)
    participant Freq as Frequentist engine
    participant Bayes as Bayesian engine
    participant ReaderF as Reader of frequentist output
    participant ReaderB as Reader of Bayesian output

    Data->>Freq: same control and treatment counts
    Data->>Bayes: same control and treatment counts

    Freq->>Freq: run two-sample t-test against null of zero effect
    Freq->>ReaderF: "p = 0.03, 95% CI [+0.2%, +1.8%]"
    ReaderF->>ReaderF: correct reading, if data this extreme were pure noise it would occur ~3% of the time

    Bayes->>Bayes: combine prior with observed data via Bayes rule
    Bayes->>ReaderB: "88% probability variant B beats control"
    ReaderB->>ReaderB: correct reading, direct probability statement about which variant is better

    Note over ReaderF,ReaderB: Same data, two different questions answered.<br/>Neither number converts directly into the other's vocabulary.
```

Confirmed vendor behavior on this split, without inventing anything beyond what's documented:

- **PostHog** lets an organization set a default statistical method at **Settings → Organization → General**, and that default can be overridden per experiment. Its frequentist method runs t-tests and confidence intervals over funnel, mean, and ratio metrics. Its Bayesian method reports the more colloquial "probability variant B is better" framing.
- **LaunchDarkly** ships both frequentist and Bayesian methods as options.
- **GrowthBook's** frequentist engine computes two-sample t-tests on the relative percent change between variants.

### The mixed-vintage trap: LaunchDarkly's January 2026 methodology change

This is a concrete, dated example of why "which engine produced this number" is not a pedantic question. In January 2026, LaunchDarkly changed the statistical methodology it uses for mean and percentile metrics in guarded rollouts, moving to **frequentist sequential testing**. Results computed from data collected *before* that change still display under the original **Bayesian** method the account was using at the time. That means two guarded rollouts sitting side by side in the same account — one older, one newer — can show results computed by genuinely different statistical engines, phrased in genuinely different vocabularies, without any obvious visual flag telling you which is which unless you know to check.

The practical hazard: someone comparing "this rollout showed 92% probability of improvement" against "this rollout showed p = 0.02" is not comparing two data points on the same scale. They are reading two different dialects and mentally averaging across a language barrier. The fix is not statistical, it's procedural — when comparing results across time in a system that has changed methodology, note which vintage (which engine) each result came from before drawing any conclusion from the comparison.

### What this lesson deliberately does not claim

To keep the ground under this lesson solid: the specific statistical defaults, engines, or methodologies used by Statsig, Eppo (now Eppo by Datadog), VWO, AB Tasty, Kameleoon, or Convert are not asserted here, because they were not confirmed. If your organization uses one of those platforms, read its current documentation for which engine it runs and whether it's configurable — do not assume it matches PostHog, LaunchDarkly, or GrowthBook's documented behavior above.

---

## The workflow (copy this)

This is the checklist to run against any experiment readout before you say a sentence about it out loud in a meeting.

**Step 1: Identify which engine produced the number.**
Frequentist output looks like p-values, significance stars, and confidence intervals. Bayesian output looks like "probability B is better than A" or a credible interval. If the platform lets you choose per-experiment or per-org (as PostHog and LaunchDarkly do), check the setting rather than assuming — and if you're comparing results across a time window where the platform is known to have changed methodology (as with LaunchDarkly's January 2026 shift), note the vintage of each result explicitly.

**Step 2: Write the p-value sentence correctly, out loud, before interpreting anything else.**
"If this change truly did nothing, data this extreme would appear about X% of the time by chance alone." If you cannot make yourself say that full sentence, you don't yet have license to say anything shorter about it.

**Step 3: Pull the confidence (or credible) interval, not just the point estimate or the threshold verdict.**
Ask: is this interval narrow or wide? Does it cross zero? A verdict of "significant" or "not significant" alone throws away exactly the information the interval carries — write down the interval's bounds before you decide anything.

**Step 4: Classify the result into the four-quadrant grid — significant/not crossed with practically meaningful/not.**
Don't skip this even when the significance test passes. A statistically clean result that lands in the "significant and trivial" quadrant is a no-ship as often as it's a ship, and you cannot tell which without doing this step.

**Step 5: State the practical-significance threshold *before* you look at the result, not after.**
What lift, in absolute terms, would be worth the engineering and roadmap cost of shipping this? If that number was not written down before the readout, write down honestly whether the number chosen after the fact is the real threshold or a threshold reverse-engineered to justify the result you already wanted.

**Step 6: If the interval is wide, name it "inconclusive," not "no effect."**
A wide interval spanning a plausible loss and a plausible gain means the test was underpowered or stopped too early relative to the true effect size — see L05 on power and MDE. "No effect found" and "no information gathered" are different findings; conflating them is one of the most common experiment-readout errors.

**Step 7: If comparing two results, confirm they come from the same engine and the same methodology vintage.**
Especially in any platform that has changed statistical methods over time. Comparing a frequentist p-value against a Bayesian posterior probability, or a pre-change Bayesian result against a post-change frequentist one, is comparing numbers that are not on the same scale.

---

## Produce the artifact

Take one real (or realistic) experiment result and write a one-page readout memo with these exact sections filled in. This forces every step of the workflow above into a durable, reviewable document instead of a verbal impression that evaporates by the next meeting.

```
EXPERIMENT: <name>
METRIC: <primary metric>
ENGINE: <frequentist | Bayesian> — <platform, and setting location if known>

RAW RESULT
  Point estimate (lift): ____
  Frequentist output: p = ____ , 95% CI = [____ , ____]
    -- or --
  Bayesian output: P(B > A) = ____ % , 95% credible interval = [____ , ____]

THE P-VALUE SENTENCE (write in full, do not abbreviate)
  "If the true effect were zero, data this extreme (or more) would occur
   about ___% of the time by chance alone."

INTERVAL READ
  Width: [narrow | wide]
  Crosses zero: [yes | no]
  Conclusion licensed by the interval alone: ____________________

PRACTICAL SIGNIFICANCE THRESHOLD (set BEFORE seeing this result — cite when it was set)
  Minimum lift worth shipping: ____
  Set on: <date, before or after readout — be honest>

QUADRANT
  [ ] Significant + meaningful  -> ship
  [ ] Significant + trivial     -> no-ship, note why
  [ ] Not significant + would-be-meaningful -> inconclusive, more sample needed
  [ ] Not significant + trivial -> no effect, supported conclusion

FOUR THINGS THIS RESULT DOES NOT SAY (fill in the actual number each time, don't leave generic)
  1. NOT the probability the null is true: ____
  2. NOT the probability the variant is better: ____
  3. NOT the effect size on its own: ____
  4. NOT a business decision on its own: ____

DECISION: [ship | no-ship | run longer | redesign]
REASONING (one paragraph, must reference the quadrant and the threshold above):
```

Fill this out for at least one clean win, one "significant but trivial" case, and one wide, inconclusive interval. The point of doing three is that the workflow feels identical for the first one (where the easy answer and the correct answer happen to agree) and diverges sharply for the other two — that divergence is the actual skill this lesson is building.

---

## Pitfalls

### 1. Treating p < 0.05 as "97.5% chance this is real"
The threshold of 0.05 is a convention for how much false-positive risk you're willing to accept under repeated testing, not a probability the effect is real. Restating it as a probability-of-truth number is the single most common misreading covered in this lesson (misreading #1 and #2 above), and it happens constantly in casual reporting even from people who technically know better under pressure.

### 2. Reading "not significant" as "proven no effect"
A wide confidence interval that fails to reach significance is frequently a data-starved result, not a genuine null finding. Before writing off a change as "doesn't work," check whether the interval is narrow (informative — genuinely looks like no effect) or wide (uninformative — you just don't know yet). Shipping on "not significant, and the interval is wide but leaned positive" is a policy call, not a statistical inevitability — but declaring the change dead because it "wasn't significant" without checking interval width is throwing away real information.

### 3. Shipping a statistically significant but practically trivial win
A huge sample size can make a genuinely irrelevant effect statistically distinguishable from zero. Teams under pressure to show wins will sometimes ship anything with a green checkmark regardless of magnitude. Set the practical-significance threshold before the readout, and hold to it even when the p-value looks clean — a 0.03% lift with p = 0.001 is still a 0.03% lift.

### 4. Comparing a frequentist p-value against a Bayesian posterior probability as if they're the same scale
"p = 0.04" and "88% probability B is better" are not two points on the same number line, and treating a smaller p-value as "more confident" than a lower posterior probability (or vice versa) mixes two different mathematical objects. If your organization runs experiments on multiple platforms, or one platform with a configurable engine, confirm which engine produced each number before comparing across experiments.

### 5. Not noticing a mid-history methodology change
As documented for LaunchDarkly's January 2026 shift to frequentist sequential testing for guarded rollouts, a platform can change its underlying statistical method while old results keep displaying under the old method. Anyone building a longitudinal view — "how many of our last twenty guarded rollouts moved the needle" — needs to check whether all twenty were scored the same way, or whether the answer silently mixes two incompatible scoring systems.

### 6. Assuming an interval's midpoint is the "real" effect and ignoring its width entirely
People anchor hard on the point estimate — the single number in the middle of the interval — and treat the interval itself as decorative error bars to skim past. The interval is not decoration; its width is a direct measurement of how much the data actually told you. A point estimate of +5% sitting inside a [-10%, +20%] interval is not a confident 5% win, it's a coin flip that happened to land on 5% this time.

### 7. Choosing the practical-significance threshold after seeing the result
If "worth shipping" is defined only after the readout comes in, the threshold will tend to bend toward whatever answer the team already wants. Committing the minimum-lift-worth-shipping number to paper before unblinding the result is the only real defense against this, and it costs nothing but two minutes of writing it down early.

---

## Terms used

**p-value**
The probability of observing data at least as extreme as what was actually observed, calculated under the assumption that the null hypothesis (typically "no effect") is true. Not the probability the null is true, not the probability the variant is better, not an effect size, and not a decision.

**null hypothesis**
The hypothesis a p-value is computed against — typically that the treatment has no effect on the metric in question, i.e., the true difference between control and variant is zero.

**Type I error / false positive**
Rejecting the null hypothesis (concluding there's an effect) when the null is actually true. The significance threshold (commonly 0.05) is a stated tolerance for how often this is allowed to happen under repeated testing.

**confidence interval**
A frequentist range of effect sizes constructed such that, under repeated identical experiments, a stated proportion (commonly 95%) of intervals built this way would contain the true effect. Practically read as "the set of effect sizes the data has not ruled out" — a wide interval means the data was uninformative, a narrow interval means the data pinned the effect down whether or not it crosses zero.

**credible interval**
The Bayesian analogue of a confidence interval — a range that, given the model and the observed data, has a stated probability (e.g. 95%) of containing the true effect. Unlike a confidence interval, this probability-of-containing-the-truth reading is what Bayesian math is actually computing, which is why it can be worded more directly.

**statistical significance**
A claim that the observed gap between control and treatment is larger than sampling noise would plausibly produce by chance, typically operationalized as p below a chosen threshold. A claim about noise, not about magnitude or business value.

**practical significance**
A separate, non-statistical judgment about whether the size of an effect is large enough to be worth acting on given engineering cost, maintenance burden, and opportunity cost. Must be set as a threshold independent of, and ideally before, the statistical readout.

**frequentist inference**
A statistical tradition that treats the true effect as a fixed unknown constant and reasons about the probability of observed data under hypotheses about that constant, via repeated-sampling logic. Produces p-values and confidence intervals; does not require specifying a prior belief.

**Bayesian inference**
A statistical tradition that treats the true effect as uncertain and represents that uncertainty as a probability distribution, updated from a prior distribution using observed data via Bayes' rule. Produces posterior probabilities (e.g. "probability B is better than A") and credible intervals; requires specifying a prior.

**posterior probability**
In Bayesian inference, the updated probability of a hypothesis (e.g. "variant B truly has a higher conversion rate than control") after combining a prior belief with the observed experiment data.

**prior**
In Bayesian inference, the probability distribution over possible effect sizes assumed before observing any experiment data. A poorly chosen or overly informative prior can bias the posterior result toward what was already believed going in.

**sequential testing**
A statistical approach designed to let results be checked repeatedly over the course of an experiment without inflating the false-positive rate the way naively re-checking a fixed-sample p-value would. Covered in depth in L08; mentioned here because LaunchDarkly's January 2026 methodology change specifically moved mean and percentile metrics in guarded rollouts to a frequentist sequential testing approach.

**guarded rollout**
LaunchDarkly's term for a flag-plus-metrics safety mechanism that monitors a release for regressions as traffic ramps, sitting between a plain feature flag and a full statistical experiment. Covered fully in L09; relevant here because it's the specific surface where LaunchDarkly's January 2026 methodology change applies.

---

## Going deeper

Everything in this lesson assumes you're looking at a single, honestly-computed readout — one metric, one comparison, checked once, at the end of a pre-planned experiment duration. That assumption is fragile in practice. Teams peek at results early, check dozens of secondary metrics for anything that moved, and re-run tests that failed the first time with minor tweaks until something clears the threshold. Every one of those habits inflates the real false-positive rate far above the 5% the significance threshold advertises, even though each individual p-value, read in isolation, is computed correctly.

**Lesson 7 — Sample Ratio Mismatch & Trust Checks** comes first in the ladder because before you trust any p-value or interval at all, you need to confirm the experiment's plumbing wasn't broken — that users actually landed in the buckets they were supposed to, at the ratio they were supposed to. A perfectly-reasoned p-value computed on top of a broken randomization is worthless, no matter how carefully you read it.

**Lesson 8 — Peeking, Sequential Testing & Multiple Comparisons** is the direct sequel to this one: it's about what happens to everything you just learned when you check results more than once, or check more than one metric, without the mathematical corrections that make repeated or multiple checking valid. The p-value definition doesn't change — but the probability that at least one of your checks turns up a false positive by pure chance climbs fast, and that lesson is where you learn the two legitimate fixes.
