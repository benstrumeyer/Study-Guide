# The Performance Weighting Model
> **Optimize the lever, not the list**: knowing which metric carries the most weight turns "fix everything" into a ranked action plan.

**Tier:** Novice  ·  **Lesson handle:** Use the Lighthouse Scoring Calculator to reverse-engineer a target site's score, then write a ranked list of which two metrics, if improved, would buy the most points — with the math shown.

---

## Intuition

Imagine you are a student whose final grade is calculated from five assignments, but the assignments are not worth equal credit. The final exam is worth 30 percent of the grade, the midterm 25 percent, the lab project 25 percent, and the two short quizzes only 10 percent each. If you bombed the final and the midterm, spending your study time re-doing quiz one will not save you. The grade math is not hidden — it is on the syllabus — but most students never read the syllabus carefully, so they grind on tasks that barely move the needle.

Lighthouse works exactly the same way. Your Performance score is not an average of five equal metrics. Each metric carries a specific weight, and the two heaviest metrics together account for more than half your score. If those two are in bad shape, no amount of heroic work on the lighter metrics will get you past 70.

The syllabus is public. The official Scoring Calculator at `https://googlechrome.github.io/lighthouse/scorecalc/` will show you the math live, as you drag sliders. This lesson teaches you to read that syllabus, plug in your own site's numbers, and produce a concrete ranked list: *"If I improve X from Y ms to Z ms, the score moves by N points — and that beats improving anything else."*

That is the whole skill. Everything else is detail.

---

## What's actually happening

### The five metrics and their current weights

As of Lighthouse v12 (current as of mid-2026 — always verify at the Chrome for Developers docs page linked in Going Deeper, because weights have shifted at major releases):

| Metric | Abbreviation | Weight |
|---|---|---|
| Total Blocking Time | TBT | **30%** |
| Largest Contentful Paint | LCP | **25%** |
| Cumulative Layout Shift | CLS | **25%** |
| First Contentful Paint | FCP | 10% |
| Speed Index | SI | 10% |

TBT and LCP together account for 55 percent. Add CLS and you are at 80 percent. FCP and Speed Index share the remaining 20 percent equally.

> **Version note:** Before Lighthouse v8, Time to Interactive (TTI) held a large share of the weight and TBT was absent. The current table replaced that model. If you find older blog posts quoting TTI as a major factor, they are describing a scoring version that is no longer in use. Always check current docs for the exact figures before making decisions.

### Two-stage scoring: raw value → sub-score → weighted sum

The calculation happens in two stages, and understanding both stages is what separates "I know the weights" from "I can actually predict point movements."

**Stage 1 — raw value to sub-score (0–100)**

Each metric is measured in its natural unit (milliseconds for TBT, LCP, FCP, SI; unitless ratio for CLS). That raw value is then converted into a sub-score between 0 and 100 using a log-normal distribution curve. The curve shape is calibrated against real-world HTTP Archive data: roughly, the 8th percentile of real-site performance maps to a sub-score of 90, and the 25th percentile maps to a sub-score of 50.

The practical consequence is that the curve is not linear. At the very fast end (sub-scores in the 90s), squeezing out a few more milliseconds barely moves the sub-score needle — you are fighting for fractions on the flat top of the curve. At the slow end (sub-scores in the 20s and 30s), the same number of milliseconds of improvement maps to a much larger jump in sub-score because you are climbing the steep part of the curve. This is why a site with a 25 LCP sub-score can gain 15 sub-score points by shaving 800 ms off LCP, while a site with a 75 LCP sub-score might only gain 4 points for the same effort.

**Stage 2 — weighted sum**

Once every metric has a sub-score, the Performance score is:

```
Performance = (TBT_score × 0.30)
            + (LCP_score × 0.25)
            + (CLS_score × 0.25)
            + (FCP_score × 0.10)
            + (SI_score  × 0.10)
```

The result is multiplied by 100 and rounded to the nearest integer.

### Why TBT dominates

TBT is the lab proxy for interactivity. It measures the total duration of all long tasks (tasks over 50 ms) on the main thread during page load, minus the 50 ms "budget" that each task is allowed without penalty. A single 300 ms long task contributes 250 ms of TBT. Because long tasks are common on JavaScript-heavy pages, and because TBT's curve is steep in the range where most sites actually land, TBT improvements almost always produce the biggest score jumps. It is the most reliably high-leverage metric in the set.

LCP (how long until the largest image or text block appears) is equally weighted at 25 percent but is usually harder to move in large increments — it depends on network waterfalls, server response times, and image optimization — so it tends to require more effort per point gained than TBT. However, when LCP is catastrophically bad (sub-score below 20), fixing it is just as critical.

CLS (the fraction of the viewport that shifts unexpectedly during load) is also 25 percent. CLS improvements are often binary: either an element that was shifting is now reserved, or it is not. This makes CLS either easy or maddening depending on the root cause.

FCP and Speed Index are 10 percent each. They matter, and improving them is never wrong, but chasing them while TBT is a disaster is like polishing the hood ornament on a car with a flat tire.

### The Scoring Calculator as a what-if sandbox

The official Lighthouse Scoring Calculator (`https://googlechrome.github.io/lighthouse/scorecalc/`) is not just a curiosity — it is the primary tool for the workflow in this lesson. You can:

- Select the Lighthouse version to ensure you are using the correct weight table.
- Enter your current raw metric values in the input boxes.
- Watch the composite score update instantly.
- Drag a single slider to see how improving just that metric moves the number.
- Run a "what if" comparison: what score would you reach if TBT dropped from 1,800 ms to 400 ms, while everything else stayed fixed?

The calculator performs the same log-normal math that Lighthouse itself uses, so its predictions are reliable. DebugBear and Unlighthouse both offer similar calculators if you want a second opinion, but the canonical one is the Chrome team's own.

---

## The workflow (copy this)

This is the procedure to run every time you are handed a site and asked "where should we focus?"

**Step 1 — Run a baseline audit and collect raw metric values.**

Open DevTools → Lighthouse panel (or run `npx lighthouse <url> --output json`). Run the audit in incognito, throttled, with no extensions. Record the five raw metric values:

- TBT: ___ ms
- LCP: ___ ms
- CLS: ___ (unitless, e.g. 0.24)
- FCP: ___ ms
- SI: ___ ms

Also record the five sub-scores Lighthouse reports for each metric (shown in the report alongside the raw values). You will use these in Step 3.

**Step 2 — Open the Scoring Calculator and reproduce the current score.**

Go to `https://googlechrome.github.io/lighthouse/scorecalc/`. Select the Lighthouse version that matches the version in your report header (visible at the top of the report, e.g. "Lighthouse 12.x"). Enter your raw values. Confirm the composite score shown in the calculator matches the score in your report within ±1 point. If it does not match, check the version selector — this is almost always the cause.

**Step 3 — Identify the two highest-weight, lowest-sub-score metrics.**

Sort your five metrics by a simple priority formula:

```
Priority = Weight × (100 − Sub-score)
```

Higher Priority = more room for score improvement per percentage-point of weight. For example:

- TBT: weight 30, sub-score 22 → Priority = 30 × 78 = **2,340**
- LCP: weight 25, sub-score 48 → Priority = 25 × 52 = **1,300**
- CLS: weight 25, sub-score 71 → Priority = 25 × 29 = **725**
- FCP: weight 10, sub-score 55 → Priority = 10 × 45 = **450**
- SI:  weight 10, sub-score 60 → Priority = 10 × 40 = **400**

In this example, TBT is the clear leader and LCP is second. That is where you focus.

**Step 4 — Set a realistic target value for your top two metrics.**

This is not the same as asking "what score do I want?" It is asking "what raw value is actually achievable?" Consult the Chrome for Developers documentation for the "good" threshold of each metric (these are the green cutoffs on the Lighthouse report). Use the green threshold as an optimistic ceiling, and 50 percent of the improvement distance as a conservative first target.

For example, if your current LCP is 4,800 ms and the "good" threshold is 2,500 ms, a conservative first target is somewhere around 3,600 ms.

**Step 5 — Run the what-if calculation in the calculator.**

Go back to the Scoring Calculator. Change *only* the top-priority metric to your target value. Note the new composite score. Then reset it and change *only* the second-priority metric. Note that score. Finally, change both simultaneously.

Write down the deltas:
- "Improving TBT alone from X to Y → score moves from A to B (gain: C points)"
- "Improving LCP alone from X to Y → score moves from A to B (gain: C points)"
- "Improving both simultaneously → total gain: D points"

**Step 6 — Write the ranked list as your deliverable.**

The output is a short memo, not a slides deck. Two or three paragraphs with the numbers shown. The math must be visible so a colleague or manager can sanity-check it without trusting you blindly. This is the artifact you produce at the end of this lesson.

---

## Produce the artifact

Below is an example artifact for a hypothetical site. Fill in your own numbers by replacing the placeholders.

---

**Performance Score Lever Analysis — [Site Name]**
*Lighthouse v12 · [Date] · Mobile Throttled*

**Baseline**

| Metric | Raw Value | Sub-score | Weight | Priority Score |
|---|---|---|---|---|
| TBT | 1,840 ms | 19 | 30% | 2,430 |
| LCP | 5,100 ms | 14 | 25% | 2,150 |
| CLS | 0.08 | 82 | 25% | 450 |
| FCP | 2,300 ms | 52 | 10% | 480 |
| SI | 4,200 ms | 44 | 10% | 560 |

Current composite score: **31**

**What-if analysis (Scoring Calculator)**

*Scenario A — TBT reduced to 300 ms (realistic with long-task elimination):*
TBT sub-score moves from 19 → ~91. New composite score: **52**. Gain: **+21 points.**

*Scenario B — LCP reduced to 2,500 ms (realistic with preload + image optimization):*
LCP sub-score moves from 14 → ~70. New composite score: **48**. Gain: **+17 points.**

*Scenario C — Both improved simultaneously:*
New composite score: **69**. Gain: **+38 points.**

**Recommendation**

Focus first on TBT, which has the highest Priority Score (2,430) and delivers the largest single-metric gain (+21 points). The main-thread profiler in the Performance panel will identify which long tasks are responsible — likely third-party scripts and large JS bundles. Target TBT < 300 ms (the Lighthouse "good" threshold).

Pursue LCP in parallel if engineering capacity allows. The primary levers are server response time (TTFB), preloading the hero image with `<link rel="preload">`, and serving a next-gen format at an appropriate size.

CLS, FCP, and Speed Index are already at acceptable levels or have low Priority Scores. Revisit after the first two are addressed.

---

## Pitfalls

**Pitfall 1: Treating sub-scores as linear**

A common mistake is thinking "my TBT sub-score is 40, I need to get it to 80, so I need to improve TBT by 40 percentage points of its current raw value." That is not how the log-normal curve works. The raw-value change needed to move from sub-score 40 to sub-score 80 is very different from the change needed to move from sub-score 70 to sub-score 90 — even though both are 40 sub-score points. Always use the calculator with actual raw values. Do not interpolate sub-scores arithmetically.

**Pitfall 2: Ignoring the version selector in the calculator**

The weights changed significantly between Lighthouse versions. If you run a v12 audit and use the v8 calculator, your predictions will be wrong. Always match the calculator version to the version in the audit report. The version is shown in the Lighthouse report header.

**Pitfall 3: Optimizing FCP and Speed Index first because they are "easy"**

FCP and Speed Index often improve as side effects of other work (faster server, optimized images). This can feel productive. But if TBT is 2,000 ms, fixing FCP from a sub-score of 55 to 85 buys you 30 × 0.10 = 3 composite points. The same time spent on TBT could buy 20+ points. Do not mistake "easy to fix" for "high leverage."

**Pitfall 4: Conflating sub-score with the raw metric threshold colors**

In the Lighthouse report, each metric shows a colored dot (green/amber/red) based on its raw value against a fixed threshold (e.g., LCP is green below 2,500 ms). That coloring reflects user-experience thresholds, not contribution to the composite score. A metric can be in the green band (raw value is fine) while still dragging the score because its sub-score is only 70 and it carries 25% weight. Read the sub-score number, not just the color.

**Pitfall 5: Using the score prediction to make commitments**

The Scoring Calculator shows you what the score *would be* if the raw metric improved to your target, *all else equal*. In practice, engineering changes rarely move exactly one metric. Preloading the LCP image might also reduce FCP. Removing a blocking script will reduce TBT and often FCP. The predicted gain is a planning tool, not a contract. Commit to the engineering work, not the exact score delta.

**Pitfall 6: Anchoring on 100 as the goal**

A score of 100 requires all five metrics to land in the absolute top percentiles of real-world HTTP Archive data. That is not a reasonable goal for most commercial sites, and obsessing over the gap between 92 and 100 consumes engineering effort that should go toward features. Use the Priority Score framework to find the highest-leverage improvements and stop when the returns diminish. The lesson coming up on Lab vs Field will show you how to tell when a score improvement is actually reaching real users.

---

## Terms used

**Sub-score**
The 0–100 score Lighthouse assigns to a single metric after mapping its raw value through the log-normal distribution curve. Not the same as the raw value or the color-coded threshold indicator.

**Weight**
The fixed fraction assigned to each metric in the weighted-sum formula. Weights are set by the Lighthouse team based on research and can change between major Lighthouse versions. As of v12: TBT 30%, LCP 25%, CLS 25%, FCP 10%, SI 10%.

**Composite score (Performance score)**
The final 0–100 score shown at the top of a Lighthouse Performance report. Computed as the weighted sum of all five metric sub-scores.

**Log-normal distribution**
The mathematical curve used to convert a raw metric value into a sub-score. Calibrated against HTTP Archive data so that top-percentile real-world performance maps to a sub-score of 90+. Causes the curve to be steep in the middle and flat at the extremes, meaning identical raw-value improvements yield different sub-score gains depending on where on the curve you currently sit.

**Priority Score (informal)**
The shorthand formula `Weight × (100 − Sub-score)` used in this lesson to rank which metric improvement will deliver the most composite-score gain. Higher is higher leverage. Not an official Lighthouse term — it is a planning heuristic.

**Scoring Calculator**
The official interactive tool at `https://googlechrome.github.io/lighthouse/scorecalc/` that lets you enter raw metric values and see the resulting composite score in real time, using the same math as Lighthouse itself.

**HTTP Archive**
A public dataset of crawled web page metrics, maintained by the Web Performance Working Group. Lighthouse uses it to calibrate the log-normal curves and define what "fast" looks like relative to real-world pages.

**Long task**
A JavaScript task on the main thread that takes longer than 50 ms. Each long task contributes `(duration − 50 ms)` to TBT. Eliminating long tasks is the primary engineering lever for improving TBT.

**TBT (Total Blocking Time)**
The sum of the "blocking" portions of all long tasks between First Contentful Paint and Time to Interactive. The highest-weighted metric in the current Lighthouse scoring model (30%).

**LCP (Largest Contentful Paint)**
The time at which the largest image or text block visible in the viewport has finished rendering. Second-highest weight (25%) and a Core Web Vital with a field-measurement equivalent.

**CLS (Cumulative Layout Shift)**
A measure of visual instability: how much visible content unexpectedly shifts during load. Third-highest weight (25%), measured as a unitless score rather than in milliseconds.

**FCP (First Contentful Paint)**
The time at which the first text or image is rendered. Weight: 10%.

**Speed Index**
A visual completeness metric: how quickly the page's visible content populates over time, derived from a video-analysis model. Weight: 10%.

---

## Going deeper

**Verify the current weights.** Before making engineering decisions based on this lesson, visit the authoritative source: [Lighthouse performance scoring — Chrome for Developers](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring). The weights table there is updated whenever the Lighthouse team ships a major version.

**Play with the calculator.** Spend twenty minutes at `https://googlechrome.github.io/lighthouse/scorecalc/` dragging sliders on a real site you have access to. Intuition about the curve shape comes from hands-on experimentation, not reading.

**Understand what the metrics actually measure.** The next rung, L04: Core Web Vitals and the Metric Set, connects each metric name to the physical page behavior it captures and explains why TBT is a lab proxy for INP (the real field signal for interactivity) rather than a direct measurement. Knowing what each metric is measuring is the prerequisite for knowing how to engineer its improvement.

**DebugBear's metric documentation.** [DebugBear's Lighthouse performance score page](https://www.debugbear.com/docs/metrics/lighthouse-performance) includes a breakdown of how each metric's scoring curve behaves at different raw values, which is useful when you are trying to estimate how much raw-value improvement is needed to reach a target sub-score.

**The HTTP Archive.** If you are curious about the calibration data behind the curves, [httparchive.org](https://httparchive.org) publishes the crawl data that Lighthouse uses to set the 50th- and 90th-percentile control points. Useful context, not required for day-to-day auditing.

---

*Next lesson → L04: Core Web Vitals and the Metric Set — what each metric is actually measuring, which ones are lab proxies versus real field signals, and why that distinction will matter when you reach the Lab vs Field rung.*
