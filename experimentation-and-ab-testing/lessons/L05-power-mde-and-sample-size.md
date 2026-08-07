# Power, MDE & Sample Size

> Sizing a test before launch: variance, power, minimum detectable effect, duration, and CUPED as a way to buy power without buying traffic.

**Tier:** Intermediate
**Lesson handle:** Given a real baseline rate, real traffic volume, and a claimed effect size, produce a sizing worksheet — required sample size, power, minimum detectable effect, and calendar duration — and a one-line verdict: launch, shrink the ask, or refuse.

---

## Intuition

Picture a metal detector on a beach. Its job is to tell you whether there's a coin buried in the sand ahead of you. Two things determine whether it can do that job: how strong a signal the coin gives off, and how much interference the detector has to work through — mineralized sand, nearby power lines, a phone in your pocket.

A cheap detector swept quickly over a small patch of sand, in ground full of interference, will miss a real coin most of the time. It isn't broken — it's underpowered for the conditions. It will also, from time to time, beep at nothing: a fragment of foil, a patch of iron-rich sand, plain electrical noise it can't distinguish from a coin. Worse than the misses, the false beeps are the trap: a hobbyist who trusts every beep will dig two hundred holes and find four coins and sixty bottle caps, and worse, will start believing patterns in where the bottle caps cluster.

Statistical power is exactly this: the probability your test correctly detects a real effect of a given size, if that effect is really there. An underpowered A/B test is the underpowered detector. It sweeps too little traffic, for too short a time, over a metric too noisy to hear a whisper of a true signal — and when it comes back with "no significant difference," that result tells you almost nothing, because the test was never capable of finding the difference even if it existed. Worse, when it does occasionally flash a "significant win," you cannot trust it, because underpowered tests inflate the winner's curse: among the subset of underpowered tests that do cross the significance threshold, a disproportionate share are noise that got lucky, and the ones that are real effects have their sizes wildly overestimated. An underpowered test that says "no effect" wastes the traffic and teaches you nothing. An underpowered test that says "we won" teaches you something false and confident. Both are worse than not running the test at all, because a null result should mean "we looked carefully and found nothing," and instead it means "we didn't look hard enough to know."

This is why sizing happens before you launch, not after you're staring at a chart wondering if the bump is real. You decide, in advance: how big an effect matters to us? How much traffic and time can we actually spend? Given those two numbers, can the test even succeed — or are we about to bury a coin in ground our detector cannot possibly hear through? If the honest answer is "this cannot finish in a season, and we cannot make the ask smaller," the correct move is to refuse to run it, not to run it anyway and hope the beach gets quieter.

The rest of this lesson is the arithmetic of that beach: what determines how loud the ground noise is, what determines how faint the coin's signal can be before you give up, how to turn "we need this many detections" into "this many weekends," and — because traffic is expensive and finite — how to make the detector quieter without buying a bigger beach. That last part is CUPED, and it is the single highest-leverage idea in this lesson.

---

## What's actually happening

### Power, in one sentence and then unpacked

**Statistical power** is the probability that a test correctly detects a real effect of a specified size, given the test's sample size and the metric's variance. Conventionally you design for 80% power (sometimes 90% for a decision that's expensive to get wrong), meaning: if the true effect is exactly the size you designed around, you have an 80% chance the test will come back significant, and a 20% chance it will come back null even though the effect is real. That 20% is not a rounding error — it is a designed-in miss rate you accepted at the planning stage in exchange for a smaller, cheaper test.

Power lives alongside two other numbers that are easy to conflate, so it's worth pinning all three down together:

- **Significance level (α)**, conventionally 0.05: the rate at which you'll call a result significant when there is actually no effect — a false positive, a false alarm.
- **Power (1 − β)**, conventionally 0.80: the rate at which you'll correctly call a result significant when there is a real effect of the size you designed around — the true-positive rate.
- **β** itself, conventionally 0.20: the miss rate — the rate at which a real effect of that size slips past you as a null result.

These three numbers, plus the metric's baseline value and variance, plus your sample size, are all linked by one equation. Fix any four and the fifth is determined. Sizing a test is choosing which four you're willing to commit to and solving for the one you need — almost always, you fix α, power, baseline, and variance, and solve for sample size.

### Why underpowered is worse than not testing

An underpowered test doesn't fail safely. It fails in a way that looks like information but isn't.

If the test comes back non-significant, the honest interpretation of an underpowered test is "we don't know" — but the number sitting on the dashboard doesn't say "we don't know," it says "no effect," and those two statements get treated as the same thing by whoever reads the readout next. A genuinely valuable change gets shelved because the test that was sized to detect only large effects was, unsurprisingly, unable to detect the moderate one that was actually there. The team learns the wrong lesson — "that idea didn't work" — when the true lesson was "we never gave the idea a fair hearing."

If the test comes back significant, the underpowered case is arguably worse. Statistical power and the reliability of a significant result are linked: a test with low power that does cross the significance threshold is disproportionately likely to be a lucky fluctuation of noise rather than a real effect, and even when the effect is real, low power systematically overestimates its magnitude — this is sometimes called the winner's curse or effect-size inflation. Teams that ship on underpowered "wins" build a track record of effects that mysteriously shrink or vanish when re-tested at proper scale, and lose trust in experimentation generally, for the wrong reason — the method wasn't broken, the sizing was.

Either way, real traffic was diverted into a treatment arm, real engineering time was spent building and monitoring it, and the organization walks away with an answer it cannot trust in either direction. That is strictly worse than the honest alternative — refusing to run the test, or running a larger/longer one that can actually answer the question — because "we didn't test it" at least doesn't masquerade as knowledge.

### The levers of the minimum detectable effect

The **minimum detectable effect (MDE)** is the smallest true effect size your test is capable of reliably detecting, given its power and sample size — the faintest signal your detector can hear through the ground noise. Five things move it, and it helps to think of them as levers you can push in either direction, with real costs attached to each direction.

**Baseline rate.** For a proportion metric (conversion rate, click-through rate), the variance of the metric is a function of the baseline itself — for a rate near 0.5, variance is near its maximum; for a rate near 0 or near 1, variance shrinks. A metric converting at 50% needs a smaller relative sample to detect the same relative lift than one converting at 2%, holding everything else constant. This is why a checkout-completion test (often a large baseline rate) and a "click this rarely-seen upsell banner" test (a tiny baseline rate) behave completely differently in required sample size, even at the same traffic volume — the rare-event test needs dramatically more units to reach the same power.

**Metric variance.** Beyond what the baseline rate implies for a proportion, metrics that are continuous or heavy-tailed (revenue per user, session duration, items per cart) can have enormous variance driven by a small number of extreme values — a handful of very large orders swamp the signal from thousands of ordinary ones. Higher variance directly enlarges the required sample size for a given MDE; it is, alongside baseline rate, the primary reason revenue-per-user tests are notoriously hard to power without a huge amount of traffic or without variance-reduction techniques (covered below).

**Sample size.** More units narrows your MDE — you can detect smaller effects — but at a direct cost: more users diverted into a treatment arm, for longer, is exposure risk if the treatment turns out to be bad, and it's opportunity cost against every other experiment competing for the same traffic pool. Sample size and MDE trade off directly: halving the MDE roughly quadruples the required sample size, because the required-N formula scales with the inverse square of the effect size. This is the single most important piece of arithmetic intuition in this lesson — small effects are disproportionately expensive to detect reliably.

**Duration.** Sample size translates into calendar time only through the traffic you actually have. A test needing 200,000 units per arm on a page that sees 5,000 daily visitors runs for weeks; the same requirement on a page seeing 500,000 daily visitors runs for hours. Duration is also bounded from below for a separate reason — you generally want a test to run for at least one full business cycle (commonly at least one full week, ideally more) so that day-of-week effects don't bias the readout, independent of whatever the raw sample-size math says.

**Split ratio.** The traffic split between control and treatment (50/50, 90/10, or otherwise) affects statistical efficiency. A 50/50 split is the most efficient use of a fixed total sample size for detecting a given effect — any deviation from 50/50 requires more total traffic to hit the same power, because the variance of the difference between two arms is minimized when the arms are equal in size. Unequal splits are still common and defensible for other reasons — limiting exposure to a risky treatment, running many treatment variants against one control, or protecting a metric that's expensive to degrade — but that choice should be made knowingly, understanding it costs statistical efficiency in exchange for those other goals.

```mermaid
flowchart TD
    MDE["Minimum Detectable Effect<br/>(the faintest true effect<br/>you can reliably catch)"]

    B["Baseline rate"] -->|"Baseline closer to 50%<br/>→ variance up<br/>→ MDE gets worse"| MDE
    B2["Baseline near 0% or 100%"] -->|"variance down<br/>→ MDE gets better"| MDE

    V["Metric variance<br/>(heavy tails, outliers)"] -->|"Higher variance<br/>→ MDE gets worse"| MDE

    N["Sample size (N)"] -->|"More units<br/>→ MDE gets better<br/>(but ~N grows as 1/MDE^2)"| MDE

    D["Duration"] -->|"Longer run<br/>→ more N accrues<br/>→ MDE gets better"| MDE
    D2["Real traffic volume caps<br/>how fast N accrues"] --> D

    S["Split ratio"] -->|"Closer to 50/50<br/>→ MDE gets better"| MDE
    S2["Skewed split<br/>(e.g. 90/10)"] -->|"→ MDE gets worse<br/>for same total N"| MDE

    classDef worse fill:#5a2020,stroke:#a04040,color:#fff
    classDef better fill:#1f4a2e,stroke:#3a8a55,color:#fff
    class B,V,S2 worse
    class B2,N,D,S better
```

### Turning a required sample size into a calendar duration

The sample-size formula gives you a number of units per arm. That number is inert until you attach real traffic to it. The conversion is simple arithmetic, but it is the step most often skipped, and skipping it is how teams end up mid-test with a launch date already promised and a test that mathematically cannot finish in time.

The workflow: take the required N per arm from your power calculation. Multiply by the number of arms to get total required units. Divide by your actual daily eligible traffic — not total site traffic, but the traffic that will actually pass through the specific surface being tested and qualify for randomization (see rung 3 on exposure for why this number is almost always smaller than people assume). That gives days required. Compare that to how long you're willing to let the test run, factoring in the business-cycle minimum from above.

If the days-required number is smaller than your patience and smaller than any hard deadline, the test is feasible — schedule it. If it's larger, you have exactly three honest options: run it longer than you'd like, accept a larger MDE (meaning you can only reliably detect a bigger effect than the one you originally cared about, which may or may not still be useful), or don't run it. There is a fourth, dishonest option — run it for the time you have and interpret whatever comes out — which is precisely how underpowered tests happen. **Refusing to launch a test that cannot finish in the time available is not a failure of nerve; it is the correct application of the same discipline that makes the tests you do run trustworthy.**

### Variance reduction as the lever that buys power without more traffic

Every lever discussed so far trades against traffic or time. There is one lever that doesn't: reduce the metric's variance directly, and the same sample size yields more power (equivalently, the same power requires less sample size), without touching how many users you expose or how long you wait.

The leading technique is **CUPED — Controlled-experiment Using Pre-Experiment Data**, from Deng, Xu, Kohavi & Walker, "Improving the Sensitivity of Online Controlled Experiments by Utilizing Pre-Experiment Data" (WSDM 2013, pp. 123–132). The idea: for each user, you already know something about their pre-experiment behavior on the same metric — their revenue last month, their session count last week, their historical conversion rate — before the experiment ever starts. Much of the variance you observe during the experiment is just each user's ordinary, persistent variability, the fact that some users always spend more than others regardless of what you show them. CUPED uses that pre-period value as a covariate and statistically adjusts the in-experiment metric to strip out the portion of variance explained by pre-existing differences between users, leaving a metric that isolates the treatment effect more cleanly. The original paper reported roughly 50% variance reduction on metrics at Bing — which, given the inverse-square relationship between MDE and sample size, translates into needing dramatically less traffic (or being able to detect a dramatically smaller effect) for the same statistical power.

The mechanism only works because randomization already guarantees control and treatment start from the same distribution of pre-period behavior — CUPED isn't correcting for imbalance, it's removing a source of noise that both arms share equally, so subtracting it out cannot introduce bias, only precision.

```mermaid
flowchart LR
    subgraph pre["Pre-experiment period"]
        X["Each user's pre-period<br/>value on the same metric<br/>(e.g. last month's revenue)"]
    end

    subgraph during["During the experiment"]
        Y["Raw in-experiment metric<br/>(high variance:<br/>persistent user differences<br/>+ treatment effect + noise)"]
    end

    X -->|"used as covariate"| Adj["CUPED-adjusted metric<br/>Y_adj = Y − θ(X − mean(X))"]
    Y --> Adj

    Adj --> Out["Lower variance,<br/>same expected treatment effect<br/>→ more power at same N<br/>→ or same power at smaller N"]

    classDef raw fill:#4a3520,stroke:#a07830,color:#fff
    classDef result fill:#1f4a2e,stroke:#3a8a55,color:#fff
    class Y raw
    class Out result
```

CUPED is no longer a research-paper technique you have to implement from scratch. It is now a shipped platform feature on several major experimentation tools: GrowthBook runs CUPED as an org-wide default on its Pro and Enterprise tiers, and on the Enterprise tier combines it with post-stratification (referred to as CUPEDps) for a further precision gain; Amplitude Experiment lists CUPED among its built-in statistical features. In practice this means the variance-reduction decision is often a configuration toggle plus making sure the pre-period covariate data is available to the platform, not a custom statistics implementation — but it is still worth understanding what the toggle is doing, because it changes what "the metric" means during analysis (an adjusted value, not the raw one), and because it depends on having clean, available pre-period data for the population you're randomizing, which is not guaranteed for brand-new users with no history.

Variance reduction is not a substitute for the other levers — you still need enough real traffic to run a valid test at all, and CUPED does nothing for a metric where no meaningful pre-period data exists (a brand-new signup flow, a metric that only exists for users who've never been observed before). But wherever pre-period data exists, it is close to a free lunch: the same experiment, the same traffic, the same duration, more power — which is why it's worth checking, before accepting a test as infeasible, whether variance reduction alone closes the gap.

### The pre-launch sizing gate

Put the pieces together and sizing a test becomes a small state machine every proposed test should pass through before it's allowed to launch.

```mermaid
stateDiagram-v2
    [*] --> Proposed

    Proposed --> Sizing: baseline, variance,<br/>MDE, power target specified

    Sizing --> Sized: required N per arm<br/>computed

    Sized --> CheckDuration: N ÷ daily eligible traffic<br/>= days required

    CheckDuration --> Feasible: fits within<br/>patience/deadline<br/>and business-cycle minimum
    CheckDuration --> TryVarianceReduction: doesn't fit

    TryVarianceReduction --> Feasible: CUPED or other<br/>reduction closes the gap
    TryVarianceReduction --> TryLargerMDE: still doesn't fit

    TryLargerMDE --> Feasible: stakeholder accepts<br/>a larger minimum effect
    TryLargerMDE --> Refused: no adjustment<br/>makes it feasible

    Feasible --> Launched
    Refused --> [*]
    Launched --> [*]
```

The gate is deliberately unforgiving about one thing: there is no path from "doesn't fit" straight to "Launched" without either variance reduction, a larger accepted MDE, or a longer runway. The dishonest fourth option from the previous section — launch anyway and hope — is not a state in this machine, because it isn't a legitimate outcome of sizing; it's sizing being skipped.

---

## The workflow (copy this)

**Step 1: State the claimed effect size and why it matters.** Before touching a calculator, write down the smallest lift that would be worth shipping — not the effect you hope for, the effect below which you genuinely wouldn't care. This becomes your target MDE. If nobody can state this number, that's a signal the test isn't ready to be sized yet — go back to rung 4 and pin down the OEC first.

**Step 2: Pull the real baseline and real variance for the metric.** Query historical data for the actual current value of the metric on the actual surface being tested, over a representative recent period (not a cherry-picked good week). For a proportion metric, the baseline rate is enough to derive variance. For a continuous or ratio metric, pull the actual variance or standard deviation — don't assume a textbook shape.

**Step 3: Choose α and power.** Default to α = 0.05 and power = 0.80 unless the decision at stake justifies a stricter bar (90% power for a launch-blocking decision; a tighter α for a change with irreversible cost).

**Step 4: Compute required N per arm.** Using the baseline, variance, target MDE, α, and power, compute the required sample size per arm. Use your experimentation platform's built-in calculator where available, or a standard sample-size formula for the metric type (proportion vs. continuous) — this lesson does not fabricate a specific formula or tool name; use whichever your organization's platform documents for its metric type.

**Step 5: Pull real eligible daily traffic and convert to duration.** Not total site traffic — the actual volume that reaches the specific surface and qualifies for randomization. Divide total required units by daily eligible traffic per arm to get days required.

**Step 6: Check duration against patience, deadline, and the business-cycle minimum.** If days-required fits comfortably within an acceptable runway and covers at least one full business cycle, proceed to Step 8.

**Step 7: If it doesn't fit, work the legitimate levers in order.** First check whether variance reduction (CUPED, if pre-period data exists for this metric and population) closes the gap. If not, check whether stakeholders will accept a larger MDE (a bigger minimum effect, meaning the test can only promise to catch bigger wins). If neither closes the gap and the deadline can't move, the test is infeasible as specified.

**Step 8: Write the verdict.** One line: Launch (with the sizing numbers attached), Shrink the ask (smaller surface, larger MDE, or narrower population, re-sized), or Refuse (with the reason: cannot reach required N within the available runway even after variance reduction).

---

## Produce the artifact

A sizing worksheet, filled out before the test is scheduled, kept alongside the experiment's spec:

```
Sizing Worksheet — <experiment name>

Metric: <primary OEC metric, e.g. checkout completion rate>
Metric type: <proportion / continuous / ratio>
Baseline value: <real, pulled from data, with date range>
Baseline variance / std dev: <real, pulled from data>

Target MDE: <smallest effect worth shipping, e.g. relative +2%>
Significance level (α): <e.g. 0.05>
Power target: <e.g. 0.80>
Split ratio: <e.g. 50/50>
Number of arms: <e.g. 2>

Required N per arm: <computed>
Daily eligible traffic per arm: <real, from real traffic on the actual surface>
Days required: <required N per arm ÷ daily eligible traffic per arm>
Business-cycle minimum satisfied: <yes/no, and why>

Variance reduction applied: <none / CUPED / other, and effect on required N if applied>

Verdict: <Launch as specified / Shrink the ask (state new MDE or scope) / Refuse (state why)>
```

---

## Pitfalls

**Pitfall 1: Sizing off an assumed baseline instead of the real one.** Teams often plug in a round-number baseline ("let's say 10% conversion") because pulling the real number takes an extra query. If the real baseline is meaningfully different, the whole sizing calculation is wrong before it starts — a metric converting at 3% behaves very differently than one at 10%. Always pull the real number from real recent data on the real surface.

**Pitfall 2: Backing into the MDE from the traffic you have, instead of the effect you care about.** This runs the workflow backwards: instead of asking "what effect matters, and can we detect it," teams ask "how much traffic do we have for two weeks, and what MDE does that imply" — then quietly redefine "what matters" to match whatever the traffic can support. This produces a test that will always look feasible and is often powered only to detect effects so large they were never realistic to expect from the change being tested.

**Pitfall 3: Using total site traffic instead of real eligible traffic in the duration calculation.** The eligible population for a given experiment is almost always a fraction of total traffic — only users who reach the specific page, pass through the specific flow, or meet the specific eligibility criteria ever get randomized. Using the bigger, wrong denominator produces an optimistic duration estimate that the real traffic can't actually deliver, and the test runs far longer than planned or never reaches its required N.

**Pitfall 4: Treating "no significant difference" as "we proved there's no effect" without checking the test was ever powered to see one.** A null result from an underpowered test and a null result from a well-powered test look identical on a dashboard, but license completely different conclusions. Before accepting a null result as meaningful, check what MDE the test was actually powered to detect and whether the change being tested was plausibly larger or smaller than that.

**Pitfall 5: Skewing the split ratio for convenience without accounting for the efficiency cost.** A 90/10 split "to limit risk" is a reasonable business decision, but it requires more total sample size to reach the same power as 50/50 — teams that pick a skewed split and then plug the same total-traffic estimate into a 50/50 sample-size calculator will underestimate how long the test needs to run.

**Pitfall 6: Reaching for CUPED on a metric or population with no real pre-period data.** Variance reduction techniques adjust based on a user's prior behavior on the same metric — a new signup funnel, a newly launched feature, or a population of first-time users has no meaningful pre-period value to adjust on. Applying CUPED here either does nothing useful or, if implemented carelessly, can distort the estimate. Confirm pre-period data genuinely exists and is populated for the relevant users before counting on the variance reduction to close a feasibility gap.

**Pitfall 7: Launching anyway when the honest sizing says refuse.** The single most damaging pitfall in this lesson is procedural, not mathematical: doing the sizing work correctly, discovering the test cannot reach required power in the available time, and launching it anyway because the launch was already promised. This produces exactly the underpowered-test failure mode described in the intuition section — a confident-looking result that cannot be trusted in either direction — and it is far more common than any arithmetic error in the sizing itself.

---

## Terms used

- **Statistical power (1 − β)** — the probability a test correctly detects a real effect of a specified size, given its sample size and the metric's variance; conventionally targeted at 0.80 or 0.90.
- **Significance level (α)** — the false-positive rate a test is designed to tolerate; conventionally 0.05.
- **β (beta)** — the miss rate; the probability a real effect of the designed-for size fails to reach significance. β = 1 − power.
- **Minimum detectable effect (MDE)** — the smallest true effect size a test, at its planned sample size and power, is capable of reliably detecting.
- **Baseline rate** — the current, real value of the metric being tested, pulled from actual recent data on the actual surface; determines variance for proportion metrics and anchors the whole sizing calculation.
- **Metric variance** — the spread of a metric's values across units; higher variance (heavy tails, outliers, extreme values) enlarges the required sample size for a given MDE.
- **Split ratio** — the proportion of traffic assigned to each arm; a 50/50 split is the most statistically efficient use of a fixed total sample size.
- **Winner's curse / effect-size inflation** — the tendency for underpowered tests that do reach significance to overestimate the true size of the effect, because only unusually large observed effects clear the bar at low power.
- **Business-cycle minimum** — the practice of running a test for at least one full recurring cycle (commonly at least a week) regardless of what raw sample-size math implies, so day-of-week or similar cyclical effects don't bias the readout.
- **CUPED (Controlled-experiment Using Pre-Experiment Data)** — a variance-reduction technique that uses each unit's pre-experiment value on the same or a correlated metric as a covariate to statistically remove a portion of in-experiment variance unrelated to the treatment, increasing power without increasing sample size. From Deng, Xu, Kohavi & Walker, WSDM 2013.
- **Post-stratification** — a variance-reduction technique, sometimes combined with CUPED (as "CUPEDps"), that adjusts estimates using known population strata to further reduce variance.
- **Pre-launch sizing gate** — the practice of formally checking, before a test is scheduled, whether the required sample size is reachable in an acceptable calendar duration, and refusing or reshaping the test if it is not.

---

## Going deeper

The foundational text for the sample-size and power arithmetic used throughout online experimentation, along with the vocabulary of OEC and Twyman's law referenced elsewhere in this guide, is Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing* (Cambridge University Press, 2020). It's worth reading the sizing chapters directly rather than relying on secondhand summaries — the book works through the tradeoffs between MDE, power, and sample size with real numeric examples drawn from organizations running experiments at very large scale.

The CUPED paper itself — Deng, Xu, Kohavi & Walker, "Improving the Sensitivity of Online Controlled Experiments by Utilizing Pre-Experiment Data," WSDM 2013, pp. 123–132 — is short, readable, and worth going to directly rather than trusting a paraphrase, especially the sections explaining why the adjustment cannot introduce bias given randomization.

Practically: pick one live or recently-run experiment you have real data for. Pull its actual baseline, actual variance, and actual eligible daily traffic, and run the sizing workflow in this lesson against it as if you were deciding whether to launch it. Compare the required duration your worksheet produces against how long the test actually ran. If it ran shorter than your worksheet says it needed, that's a concrete, personal example of exactly the risk this lesson is about.

This lesson assumed you already know what metric you're sizing and why it's the right one — that decision is [Metrics, OEC & Guardrails](./L04-metrics-oec-and-guardrails.md), one rung down. Once a test is sized and running, the next question is what its readout is actually licensed to claim — covered in [P-values, Intervals & the Two Engines](./L06-p-values-intervals-and-the-two-engines.md), the next rung up.
