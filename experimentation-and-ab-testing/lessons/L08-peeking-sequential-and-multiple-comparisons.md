# Peeking, Sequential Testing & Multiple Comparisons

> How looking too often and slicing too finely turn a valid method into a fake-win generator, and the two legitimate fixes.

**Tier:** Advanced  ·  **Lesson handle:** Peeking, Sequential Testing & Multiple Comparisons

---

## Intuition

Imagine you flip a fair coin and keep a running tally, and you've told yourself: "I'll stop and declare the coin biased the moment heads pulls significantly ahead of tails." If you only look once, after a fixed number of flips, your chance of a false alarm is whatever you set it to be — say 5%. But if you check the tally after every single flip, and you're allowed to stop the instant you cross the significance line, something different happens. Random walks wander. A fair coin's running tally will, sooner or later, wander far enough from zero to look "significant" by pure chance — and if you're watching after every flip with permission to stop and declare victory, you will eventually catch it in that wandering moment. Give yourself enough looks and the false alarm becomes close to a certainty, not a 5% risk.

That's peeking. A fixed-horizon significance test is a promise: "I will look once, at a predetermined moment, with a predetermined sample size, and the 5% false-positive rate holds at that one look." The moment you look ten times and stop at whichever look first crosses the line, you've broken the promise the test was built on — even though every individual look, in isolation, used the identical honest formula.

The second failure mode in this lesson is a cousin, not the peeking bug itself, but caused by the same instinct: doing many tests instead of one. If you slice the same experiment into ten metrics, four variants, and twenty segments, and you go looking for the *one* comparison that turned green, you're running the coin-flip problem in a different costume. Flip a hundred coins and roughly five of them will land on "significant" at the 5% level even if every one of them is fair. The multiplicity problem is: run enough comparisons and pure noise will hand you a "winner" — reliably, predictably, on schedule.

Both problems have the same shape: a statistical tool that is correct *for one use* becomes a false-win machine when you use it many times and select on the outcome. And both have known, legitimate fixes — this lesson covers what they are, what a documented vendor implementation looks like, and where the practical damage actually happens in real experiment programs.

---

## What's actually happening

### Why peeking inflates the false-positive rate

A standard fixed-horizon significance test — the kind covered in the p-values lesson — is calibrated under one specific promise: you collect a predetermined sample, you compute the statistic once, and you compare it to a threshold once. The 5% false-positive rate (alpha) is a guarantee about that single decision point, not about a process of repeated decision points.

Here's the mechanism. As data accumulates, the running estimate of the treatment effect doesn't move in a straight line toward the truth — it wanders, the way a random walk wanders, because each new batch of data carries its own noise. Under the null hypothesis (no real effect), that wandering estimate will, over the course of collecting a full sample, cross the significance boundary and come back some non-trivial fraction of the time, purely by chance, before settling down. If you are only allowed to look at the end, you don't care about the wandering in between — you only score the final position. But if you look after every batch of new data and you're permitted to declare victory and stop the instant the wandering estimate crosses the line, you're catching every one of those chance excursions, not just the final position. The more often you look, the more chances the process has to hand you a spurious crossing, and the higher your realized false-positive rate climbs — well above the nominal 5% you thought you'd committed to.

This is not a hypothetical or an edge case. It is the empirically documented, formally proven behavior of continuous monitoring against a fixed-horizon test, described in Johari, Pekelis, Walsh & Kohavi's "Peeking at A/B Tests: Why it matters, and what to do about it" (KDD 2017). The paper's core finding is that even modest amounts of ongoing monitoring — the completely natural behavior of a team that opens the dashboard once a day to check on a live experiment — can push a nominal 5% test's realized false-positive rate substantially higher, and the more looks (and the earlier the temptation to stop on a good-looking early result), the worse it gets.

```mermaid
flowchart TD
    Start(["Experiment launches"]) --> Policy{"Monitoring policy?"}

    Policy -->|"Fixed horizon"| FH1["Day 1: dashboard checked<br/>(informational only)"]
    FH1 --> FH2["Day 2..N-1: dashboard checked<br/>(informational only, no action)"]
    FH2 --> FHTemp{"Interim result looks<br/>significant — act now?"}
    FHTemp -->|"Yes, stop early<br/>THIS IS PEEKING"| FHBad["Realized false-positive rate<br/>inflates far above nominal alpha"]
    FHTemp -->|"No, hold the line"| FHEnd["Day N: horizon reached,<br/>read result once"]
    FHEnd --> FHGood["False-positive rate matches<br/>nominal alpha, as calibrated"]

    Policy -->|"Always-valid sequential"| SEQ1["Day 1: check always-valid<br/>p-value / CI"]
    SEQ1 --> SEQ2["Day 2..N: check again,<br/>as often as wanted"]
    SEQ2 --> SEQAct{"Result crosses<br/>threshold — act now?"}
    SEQAct -->|"Yes, stop whenever<br/>this is the design"| SEQGood["False-positive rate stays bounded<br/>across the whole monitoring history"]

    classDef bad fill:#f8d7da,stroke:#b02a37,color:#58151c
    classDef good fill:#d1e7dd,stroke:#146c43,color:#0a3622
    class FHBad bad
    class FHGood,SEQGood good
```

The insidious part is that nothing about any individual look is wrong. Each computation, taken alone, is the same honest formula from the p-values lesson. The corruption comes from the *selection rule* layered on top: "stop and act the first time I see something I like." That selection rule is invisible in the number on the dashboard. A p-value of 0.03 looks identical whether it's the only look you ever took or the fortieth look in a sequence where you were secretly allowed to stop on any of the previous thirty-nine. The statistic carries no memory of how many times you checked it.

### The two legitimate fixes

There are exactly two ways to close this gap, and understanding why there are only two is the core of this lesson.

**Fix one: commit to a fixed horizon, and do not act on interim looks.** Decide the sample size (or duration) in advance, using the power and MDE math from the sample-size lesson. You are allowed to *watch* the dashboard as often as you like — watching for operational health, guardrail metric blowouts, or an outright product-breaking bug is not the same as watching for a significance crossing you intend to act on. What you may not do is stop early because the primary metric happens to look good, or extend the test because it happens to look bad and you want one more day to "let it come around." The commitment has to be behavioral, not just mathematical: the team has to actually not act on the interim number. This is harder than it sounds, because the whole point of a dashboard is that people look at it, and looking creates temptation.

**Fix two: adopt a method whose validity holds under continuous monitoring.** Instead of pretending nobody is looking, build a statistical procedure that is honest about the fact that people *will* look constantly and that accounts for that in the math itself. This is the domain of sequential testing methods, which are specifically designed so that the false-positive guarantee holds no matter when — or how many times — you check the result, because the test itself is not asking "does this cross a static boundary calibrated for one look," it's asking a question whose answer stays calibrated across the whole monitoring process.

There is no third option. You cannot use a fixed-horizon test and check it whenever you feel like it and expect the guarantee to hold — that's the exact failure mode this lesson opened with. And you cannot get sequential validity for free by using a fixed-horizon test more carefully; the mathematics of the two approaches are genuinely different, which is why "use a sequential method" is a real methodological choice with its own machinery, not just a discipline tip.

### The documented case: Optimizely Stats Engine

The one vendor implementation of "fix two" that is publicly documented in enough technical detail to describe with confidence is Optimizely's Stats Engine. It is built on **sequential testing based on mixture Sequential Probability Ratio Tests (mSPRT)**, combined with **False Discovery Rate (FDR) control**. The combination is designed to produce **always-valid p-values and confidence intervals** — meaning the numbers on the dashboard remain honestly interpretable no matter when you check them or how many times, which is exactly the property a fixed-horizon test does not have.

The underlying theory is laid out in Johari, Pekelis & Walsh, "Always Valid Inference: Bringing Sequential Analysis to A/B Testing" (arXiv:1512.04922). The core idea of mSPRT, at a conceptual level, is that instead of computing a single test statistic calibrated for one look, the method computes a quantity that behaves like a betting process — it tracks evidence for and against the null hypothesis as data arrives, in a way constructed so that the probability of that evidence ever wandering past the significance threshold, across the *entire* monitoring history, stays bounded at the stated alpha. That's the mathematical trick that makes "always valid" true: the guarantee isn't about one look, it's about the whole sequence of looks, by construction.

The FDR-control layer sits on top of that and addresses a related but distinct problem — that Optimizely's dashboards typically report on multiple metrics and multiple variants simultaneously, and even a perfectly sequential-valid test per comparison doesn't protect you from the multiplicity problem covered later in this lesson. Combining always-valid sequential testing with FDR control is what lets a team open a live experiment dashboard on day one and read the number as meaningful, rather than having to wait for a pre-committed horizon and studiously avoid looking before then.

### Do not assume any other vendor's method is "the same as mSPRT"

This is worth stating plainly because it's a very easy mistake to make, and a very costly one if you're advising a team on whether their dashboard is trustworthy to read continuously.

"Sequential testing" is a category, not a single algorithm. mSPRT is one member of that category, with specific mathematical properties (the mixture, the martingale structure that gives it the always-valid guarantee) that are documented for Optimizely's implementation. Other platforms that offer sequential testing, group-sequential designs, or "peeking-safe" monitoring may use different underlying machinery — different boundary functions, different assumptions about the metric distribution, different guarantees about what exactly stays valid (some methods guarantee the type-I error rate at a final fixed number of looks; others guarantee it at any time, indefinitely; these are not the same promise).

The safe default, absent a specific, documented technical description from the vendor, is: describe the general category ("this platform offers sequential testing" or "this platform supports continuous monitoring with statistical guarantees") without asserting the specific algorithm or claiming it is equivalent to mSPRT. If a platform's documentation doesn't spell out the method, do not fill in the gap with mSPRT by assumption, and do not assume "sequential" automatically means "always-valid at any time" — verify what specific guarantee is being made before you rely on it or advise a team to trust it.

This matters operationally, not just pedantically. If you tell a team "your dashboard supports continuous peeking because it's sequential" and the platform's specific method actually only controls error at a small number of pre-planned checkpoints, you've reintroduced the peeking bug while believing you'd fixed it.

### Multiple comparisons: the other way noise becomes a "win"

Peeking corrupts a test by looking at *one* comparison too many times. Multiple comparisons corrupts an experiment program by running *too many* comparisons and then reporting whichever one happened to look good. Same underlying arithmetic — false positive rate compounds with the number of chances you give noise to produce one — different axis.

An experiment readout typically fans out across three axes simultaneously:

- **Metrics** — primary metric, several secondary metrics, a stack of guardrails.
- **Variants** — control vs. treatment A, vs. treatment B, vs. treatment C, in a multi-arm test.
- **Segments** — new users vs. returning, mobile vs. desktop, by geography, by plan tier, and so on.

Each individual metric-by-variant-by-segment comparison, run at the standard 5% alpha, has a 5% chance of reading "significant" even when nothing real is happening. That's tolerable for *one* comparison. It stops being tolerable once you're implicitly running dozens of them and are free to report whichever one lit up. If you evaluate 20 independent comparisons at 5% alpha each and none of them reflect a real effect, you should *expect*, on average, about one of them to read significant by chance alone — not because anything unusual happened, but because that's what a 5% false-positive rate times 20 opportunities produces.

```mermaid
flowchart LR
    Exp(["One experiment"]) --> M["Metrics<br/>1 primary + 4 secondary<br/>+ 3 guardrails = 8"]
    Exp --> V["Variants<br/>control + 2 treatments<br/>= 2 pairwise comparisons"]
    Exp --> S["Segments<br/>mobile/desktop, new/returning,<br/>3 regions, 2 plan tiers = 12 cuts"]

    M --> Fan["Comparisons implied<br/>= metrics x variants x segments<br/>8 x 2 x 12 = 192"]
    V --> Fan
    S --> Fan

    Fan --> Expect["At 5% alpha per comparison,<br/>expected false positives from noise alone<br/>~= 192 x 0.05 ~= 10"]
    Expect --> Risk["Ten 'significant' results<br/>are expected even if<br/>nothing real changed"]

    classDef warn fill:#fff3cd,stroke:#997404,color:#4a3b00
    class Fan,Expect,Risk warn
```

This is why a pre-declared metric and segment list, corrected with FWER or FDR as appropriate, is not bureaucratic overhead — it's the only thing standing between "we found ten interesting results" and "we found ten pieces of noise wearing the shape of results."

**Family-wise error control** and **False Discovery Rate (FDR) control** are the two standard families of correction, and they answer different questions:

- **Family-wise error rate (FWER)** control asks: what is the probability of making *at least one* false-positive claim across the whole family of comparisons? Methods in this family (the general logic behind approaches like Bonferroni correction) tighten the significance threshold per-comparison so that the *overall* chance of even one false claim across the whole set stays at the nominal level. This is conservative — appropriate when a single false claim anywhere in the set would be costly (e.g., you're going to ship based on any one of these comparisons individually, so each one needs to be individually trustworthy).

- **False Discovery Rate (FDR)** control asks a looser question: among the comparisons you flag as significant, what proportion are expected to be false discoveries? FDR control tolerates a controlled amount of false-positive noise within the discoveries as long as the *proportion* of them that are wrong stays bounded — which gives more power to detect real effects when you're scanning many comparisons and can tolerate that some fraction of "hits" will be noise, as long as you know roughly what fraction that is. This is the family Optimizely names explicitly as the multiplicity-control layer inside Stats Engine, sitting alongside the mSPRT-based always-valid sequential testing.

Neither is universally "more correct" — FWER is the right tool when any single false claim is expensive and unacceptable; FDR is the right tool when you're intentionally scanning a wide set of comparisons and can absorb a bounded rate of noise among the hits. What's never correct is running the full fan-out of metrics × variants × segments with no correction at all and then reporting the single comparison that crossed 5% as if it had been the only comparison run.

### Post-hoc segment slicing: the top practical source of fake wins

Of the three axes — metrics, variants, segments — segment slicing is where this problem shows up most often and does the most real damage, because it's the axis with the most cells and the one most tempting to explore *after* the primary result disappoints.

The pattern: the primary metric comes back flat or slightly negative. Nobody wants to report "no effect," so someone starts slicing. Did it work for mobile users? For users in their first week? For a particular country? For users on the paid plan? Each slice is another roll of the dice, and with enough slices, one of them will read significant purely from noise — and because it's the slice that happened to look good, it gets promoted from "we checked" to "we found a real effect in this segment," with a story retrofitted to explain why that segment, specifically, makes sense.

This is exactly Twyman's law in action (see the terms section): the more interesting or surprising a segment result looks, the more likely it is to be wrong, precisely because it was the product of a search over many candidate slices rather than a single pre-specified comparison. A segment effect that was hypothesized *before* the experiment ran, tested as one of a small, pre-declared set of segments, and corrected for multiplicity, is trustworthy in a way that a segment effect discovered by clicking through a segmentation dashboard after the top-line result disappointed is not — even when the underlying number looks identical.

The fix isn't "never look at segments." It's the same discipline as everywhere else in this lesson: decide in advance which segment cuts matter and will be reported, treat any other segment slice you explore afterward as hypothesis-generating rather than hypothesis-confirming, and if a post-hoc segment finding is compelling enough to act on, say so explicitly and follow it with a fresh, pre-registered experiment targeted at that segment rather than shipping on the strength of the slice alone.

---

## The workflow (copy this)

```mermaid
stateDiagram-v2
    [*] --> Running: Experiment launches with<br/>a pre-declared monitoring policy

    Running --> InterimLookAllowed: Dashboard checked<br/>(guardrail / operational health)
    InterimLookAllowed --> Running: No harm signal,<br/>no action taken on primary metric
    InterimLookAllowed --> StoppedForHarm: Guardrail breach<br/>confirmed

    Running --> StoppingRuleMet: Fixed horizon reached,<br/>or always-valid method<br/>crosses its threshold
    StoppingRuleMet --> Stopped: Read result once,<br/>per the pre-declared rule

    Running --> StoppedForHarm: Guardrail breach<br/>confirmed at any time

    StoppedForHarm --> Stopped: Experiment ended,<br/>reason recorded as harm

    Stopped --> [*]

    note right of InterimLookAllowed
        Looking is fine.
        Acting on the primary metric here,
        outside an always-valid method,
        is peeking.
    end note
```

Use this checklist before an experiment launches, and again before you act on a result.

**Before launch:**

1. Decide the monitoring policy explicitly and write it down: fixed horizon with no early stopping, or a documented sequential/always-valid method. Don't leave it implicit — an unstated policy defaults, in practice, to "whoever is watching the dashboard decides when it's done," which is the peeking bug wearing a lab coat.
2. If fixed horizon: commit to the sample size / duration from the power analysis, and decide *now* who has authority to say "no, we're not stopping early" when the dashboard looks tempting on day three.
3. If sequential: confirm what specific guarantee the platform documents. Don't assume "sequential" means "always-valid at any time" unless the vendor says so in writing.
4. Pre-declare the metric list: one primary, a short named list of secondary and guardrail metrics. Note whether readouts across this set will use FWER or FDR correction, or neither (and if neither, say why that's acceptable for this test).
5. Pre-declare any segment cuts you intend to report on. If none, say so — and treat everything discovered later as exploratory.

**During the run:**

6. Watch the dashboard for operational and guardrail health (crashes, latency, error rates) at any time — that's not peeking, that's monitoring for harm, and it should trigger a stop regardless of the primary metric's state.
7. Do not act on the primary metric's interim reading unless your monitoring policy explicitly supports it (i.e., you're running a documented always-valid method).

**At readout:**

8. Read the primary metric against the pre-declared decision rule.
9. Read secondary/guardrail metrics with the pre-declared correction applied, not as a free-for-all scan.
10. If someone proposes a segment or metric that wasn't pre-declared, label it explicitly as post-hoc and exploratory in whatever you write up — never let it enter the readout with the same evidentiary weight as the pre-declared comparisons.

---

## Produce the artifact

Write a one-page **monitoring & multiplicity plan** for a hypothetical (or real) experiment, filled in *before* the experiment launches. It should contain:

1. **Monitoring policy** — one sentence: "Fixed horizon of N days / N units, no early stopping" or "Sequential method: [name, and the specific guarantee it documents], continuous monitoring permitted."
2. **Metric family** — the primary metric (one), the secondary metrics (named list), the guardrails (named list), and which correction (FWER, FDR, or none-and-why) applies across that set.
3. **Pre-declared segments** — the specific segment cuts, if any, that will be reported as confirmatory, and the correction applied across them.
4. **Stop-for-harm rule** — the guardrail thresholds that authorize an early stop regardless of the primary metric, independent of the monitoring policy above.
5. **Post-hoc handling clause** — one sentence committing that anything not listed in 2 or 3 above, if examined later, will be reported as exploratory and followed by a fresh confirmatory test before being acted on.

This artifact is short by design. Its value isn't length — it's that it exists *before* the data starts coming in, which is the only point at which it can actually prevent the fake-win pattern rather than just documenting it after the fact.

---

## Pitfalls

**Watching the dashboard "just to check" and then quietly acting on what you saw.** The most common real-world version of peeking isn't a formal daily significance check — it's someone glancing at the dashboard, seeing a good number, and deciding informally that the test can "probably wrap up early." The fix isn't willpower; it's structural: if you're on a fixed-horizon policy, decide who is allowed to end the test early and make sure the answer is "nobody, for this reason" — or move to a documented always-valid method if the team genuinely cannot resist checking.

**Assuming "our platform has a peeking-safe dashboard" without checking what that actually means.** Some platforms genuinely ship always-valid inference. Some ship interim monitoring boundaries that are only calibrated for a small, fixed number of pre-planned checks (which is a real and legitimate but *different* guarantee than continuous validity). Read the specific claim before relying on it, and don't default to assuming it's mSPRT-equivalent just because Optimizely's version is well documented.

**Treating a multi-armed test (control + several treatments) as a stack of independent two-way comparisons with no correction.** A three-treatment test compared pairwise against control is three comparisons, not one, and it inherits the multiplicity problem exactly as if you'd run three separate experiments. Decide the correction approach before launch, not after seeing which arm won.

**Running the guardrail metric list uncorrected and treating any guardrail breach as automatically real.** Guardrails deserve a lower bar for action than the primary metric — you want to catch harm quickly — but a large guardrail list, checked at standard alpha, will occasionally flag a guardrail that's actually fine. Distinguish "flagged, worth a closer look" from "confirmed harm, stop now" rather than treating every flagged guardrail as proven.

**Letting a post-hoc segment win get shipped without a confirmatory follow-up.** The instinct to declare victory on a compelling segment story is strong, especially when the top-line result was disappointing and the segment slice offers a face-saving narrative. The discipline is procedural: post-hoc findings become the *hypothesis* for the next experiment, not the *evidence* that ends this one.

**Confusing "we can look at the data" with "we can act on what we see."** Nothing in this lesson says the dashboard should be hidden during the run. Looking for operational health, sanity-checking the SRM diagnostics from the previous lesson, or simply satisfying curiosity is fine. The corrupting act is specifically *stopping the test and treating the interim primary-metric result as the final answer* outside of a monitoring policy designed to support that.

---

## Terms used

- **Peeking:** Repeatedly checking a fixed-horizon significance test before its planned end, and stopping (or acting on the result) the moment it crosses a significance threshold — which inflates the realized false-positive rate well above the nominal alpha the test was calibrated for.

- **Fixed-horizon test:** A significance test calibrated under the assumption that the sample size (or duration) is decided in advance and the result is read exactly once, at that predetermined point.

- **Sequential testing:** A family of statistical methods designed to remain valid under continuous or repeated monitoring, rather than being calibrated for a single fixed look. "Sequential" describes the category; specific methods within it can offer different, non-interchangeable guarantees.

- **mSPRT (mixture Sequential Probability Ratio Test):** The specific sequential-testing method underlying Optimizely Stats Engine, constructed so that the probability of a false positive stays bounded across the entire monitoring history, not just at one look — the basis of its "always-valid" property. Documented in Johari, Pekelis & Walsh, "Always Valid Inference" (arXiv:1512.04922).

- **Always-valid p-value / confidence interval:** A p-value or interval whose interpretation remains honest no matter when, or how many times, it is checked during the course of an experiment — the property a fixed-horizon test's p-value does not have under repeated peeking.

- **False Discovery Rate (FDR) control:** A multiplicity-correction approach that bounds the expected proportion of false positives among the comparisons flagged as significant, rather than bounding the probability of any false positive at all. Used inside Optimizely Stats Engine alongside mSPRT-based sequential testing.

- **Family-wise error rate (FWER):** The probability of making at least one false-positive claim across an entire family of comparisons. FWER-control methods (the logic behind approaches like Bonferroni correction) tighten the per-comparison threshold to bound this probability, at the cost of reduced power per comparison.

- **Multiple comparisons problem:** The general phenomenon that running many statistical comparisons (across metrics, variants, or segments) inflates the chance that at least one will read "significant" from noise alone, unless corrected for.

- **Multiplicity / fan-out:** The number of distinct comparisons implied by an experiment's metrics × variants × segments — the surface area across which the multiple comparisons problem accumulates.

- **Post-hoc segment slicing:** Examining subgroup results after the fact, without having pre-declared the segment as a comparison of interest — the most common practical source of fake wins in experiment programs, because it combines multiplicity (many possible segments) with selection (choosing the one that looks good).

- **Twyman's law:** The observation, from Kohavi, Tang & Xu's *Trustworthy Online Controlled Experiments*, that any figure which looks particularly interesting or surprising is usually wrong — a caution that applies directly to standout segment or metric results produced by unstructured post-hoc exploration.

- **Pre-registration / pre-declaration:** Committing, before an experiment's data is examined, to the specific metrics, segments, and decision rules that will be treated as confirmatory — the structural discipline that distinguishes a real finding from a fake one discovered by searching after the fact.

- **Stopping rule:** The pre-committed condition under which an experiment is ended and acted on — either a fixed horizon reached with no early exceptions, or the specific triggering condition of a documented sequential method.

---

## Going deeper

Read Johari, Pekelis, Walsh & Kohavi, "Peeking at A/B Tests: Why it matters, and what to do about it" (KDD 2017) for the empirical and formal case that continuous monitoring inflates false positives, including simulated and real examples of how bad the inflation gets under realistic checking behavior.

Read Johari, Pekelis & Walsh, "Always Valid Inference: Bringing Sequential Analysis to A/B Testing" (arXiv:1512.04922) for the underlying theory of mSPRT and what "always valid" precisely means as a mathematical guarantee — worth reading closely before you describe any platform's sequential method as equivalent to it.

Read the multiple comparisons and multiplicity chapters of Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments* (Cambridge University Press, 2020) for the organizational patterns around segment fishing and metric fan-out, including Twyman's law as a practical heuristic for triaging "too good to be true" results.

Cross-reference the previous lesson (L07) on SRM and trust checks: peeking and multiplicity are the two ways a pipeline that is otherwise clean — correct randomization, correct exposure logging, no SRM — can still produce a wrong headline number. Both are about the *process* of reading the result, not about any defect in the data itself.

Cross-reference L06 on p-values and the two engines: understanding exactly what alpha promises (and what it does not) is the prerequisite for understanding why repeated looks or repeated comparisons break that promise.
