# Scores as Distributions, Not Grades
> **The number is a position on a curve, not a letter grade**: understanding this single idea explains every counterintuitive thing Lighthouse ever does to you.

**Tier:** Beginner  ·  **Lesson handle:** Take one real report and hand-trace how a single metric's raw value (e.g. an LCP in milliseconds) becomes its 0–1 sub-score using the published scoring curve, then explain in writing why shaving 200ms barely moved the score.

---

## Intuition

Imagine a school that grades on a strict curve calibrated against every student who has ever taken the exam in the country. Getting a 90 does not mean you answered 90% of questions correctly. It means you performed better than roughly the bottom 90% of all test-takers historically. The distance between a 70 and an 80 is completely different from the distance between a 90 and a 95 — the top of the curve is incredibly crowded, and tiny improvements there require enormous effort.

Lighthouse works exactly like that school.

The performance score is not a percentage of work completed. It is a position on a statistical curve built from real-world data — specifically from the HTTP Archive, a periodic crawl of hundreds of thousands of real websites. The Lighthouse team looked at how fast (or slow) real pages load across a range of performance metrics, fit a log-normal distribution to that population, and then drew a curve that maps your raw millisecond measurements to a 0–100 position on that curve.

A 65 does not mean "you're 65% of the way there." It means your page is slower than roughly 50–65% of pages that have ever been measured. A 95 means you are faster than almost every page in the corpus — and to get from 95 to 98, you are fighting for fractions of a percentile point against the world's best-optimized sites.

That is the fundamental mental model. Everything else in this lesson is a precise description of how it works mechanically.

---

## What's Actually Happening

### Step 1 — Lighthouse collects raw metric values

When Lighthouse runs a performance audit, it loads your page in a controlled browser environment and measures five quantities (as of Lighthouse v12, released August 2024):

| Metric | What it measures | Weight |
|---|---|---|
| **LCP** — Largest Contentful Paint | When the biggest visible element renders | 25% |
| **TBT** — Total Blocking Time | Sum of long-task blocking on the main thread | 30% |
| **CLS** — Cumulative Layout Shift | Visual instability (unitless score) | 25% |
| **FCP** — First Contentful Paint | When the first text or image appears | 10% |
| **SI** — Speed Index | How quickly the visual area fills in | 10% |

These weights change with major Lighthouse versions as the team gathers new evidence about what correlates with user experience. Always verify the current weights against the official scoring calculator at `googlechrome.github.io/lighthouse/scorecalc/` or the `docs/scoring.md` file in the Lighthouse GitHub repository — do not rely on memorized numbers.

### Step 2 — Each raw value is mapped to a 0–1 sub-score via a log-normal curve

This is the most important step, and the one almost nobody reads carefully.

Lighthouse does not linearly interpolate your millisecond value between "worst" and "best." It runs your value through a **log-normal cumulative distribution function** whose parameters were fit to real HTTP Archive data.

The shape of the curve is defined by two control points chosen from the HTTP Archive data set:

- **The median control point** — set at approximately the 25th percentile of real-world sites. A metric value at this point earns a score of roughly 50. (The curve is parameterized so that the median of the distribution maps to 50.)
- **The good control point** — set at approximately the 8th percentile of real-world sites, i.e., you are faster than about 92% of sites. This earns a score of roughly 90.

Because the underlying distribution is log-normal (not linear), the curve has a characteristic shape:

```
Score
100 |                                        .---------
 90 |                               .-------'
 80 |                        .-----'
 70 |                  .----'
 60 |           .-----'
 50 |     .----'
 40 | .--'
 30 |'
  0 +-------------------------------------------> Raw value (ms)
       Slow          Middling           Fast
```

The curve is steep in the middle (where most sites live) and flat at both extremes. This has two consequences:

1. **Mediocre-to-decent improvements pay well.** Moving from a bad LCP to a reasonable LCP crosses the steep part of the curve and can buy many score points per millisecond saved.
2. **Good-to-great improvements pay poorly.** Once you are in the top 10–15% of sites, you are on the flat top of the curve. Shaving 200ms off an already-fast LCP might move the score by 0 to 2 points. The improvement is real and matters to users; the score just stops reflecting it proportionally.

A concrete illustration: the official Lighthouse documentation notes that top-performing sites render LCP in roughly 1,220ms, and that value maps to a score of approximately 99. Getting from a 1,400ms LCP (score ~97) to a 1,200ms LCP (score ~99) is two points of effort. Getting from a 3,000ms LCP (score ~50) to a 2,600ms LCP (score ~60) might also be "two points" of engineering effort — but those two score points are earned at completely different absolute levels of improvement. The curve does not care about your effort; it cares about your position in the global distribution.

### Step 3 — Weighted-sum aggregation

After each metric has a 0–1 sub-score, Lighthouse multiplies each sub-score by its weight and sums the results:

```
Performance score = 
    (LCP_subscore  × 0.25)
  + (TBT_subscore  × 0.30)
  + (CLS_subscore  × 0.25)
  + (FCP_subscore  × 0.10)
  + (SI_subscore   × 0.10)
```

The result is a 0–1 value that Lighthouse then multiplies by 100 and rounds to the nearest integer. This integer is what you see in the report.

### Step 4 — Color banding

The integer score is bucketed into one of three color bands:

| Color | Range | Label |
|---|---|---|
| Red | 0–49 | Poor |
| Orange | 50–89 | Needs improvement |
| Green | 90–100 | Good |

These bands apply to the overall category score and to individual metric sub-scores within the report. The bands are purely cosmetic — they do not change the underlying math.

### The scored vs. informational distinction

Not every item in a Lighthouse report feeds the score. There are two fundamentally different kinds of audit result:

- **Metric audits (scored):** The five metrics above. These are the only things that contribute points to the Performance category score. Each has a log-normal curve, produces a sub-score, and participates in the weighted sum.
- **Opportunities and Diagnostics (informational):** These are findings like "Eliminate render-blocking resources" or "Serve images in next-gen formats." They appear in the report with estimated savings in milliseconds or kilobytes, but they **do not directly add or subtract from the Performance score**. They are hypotheses about what is causing your metric values to be slow. Fixing an opportunity will eventually move a metric, which will move the score — but the opportunity itself has no direct score weight.

This distinction trips up almost everyone. "The report says I could save 1.2 seconds by fixing render-blocking resources — why didn't fixing it move my score?" Because the estimated saving is a model, not a guarantee, and because the actual metric that captures render blocking (likely FCP or LCP) may have moved less than the model predicted, or may have moved entirely on the flat part of the scoring curve. The score reflects the metric value; the metric value reflects user experience; opportunities are guesses about causes.

---

## The Workflow (copy this)

This is a concrete procedure for hand-tracing a single metric from raw value to final score contribution. Do this once for every new site you audit. It makes the score legible.

1. **Run a Lighthouse report** in Chrome DevTools (Lighthouse tab) or via `npx lighthouse <url> --output json --output-path report.json`. Use the default Simulated Throttling preset.

2. **Open the report and locate the five metric rows** at the top of the Performance section. Write down the raw value for each one. For time-based metrics this is in milliseconds. For CLS it is a dimensionless number.

3. **For one metric (start with LCP), visit the official scoring calculator** at `googlechrome.github.io/lighthouse/scorecalc/`. Enter your raw LCP value. Read off the sub-score the calculator shows for LCP.

4. **Read the sub-score color.** Is it red, orange, or green? This tells you where on the distribution curve your page sits for that one metric.

5. **Compute the weight contribution by hand.** Multiply the displayed 0–100 LCP sub-score by 0.25. That decimal is LCP's contribution to your final performance score. Write it down.

6. **Repeat for all five metrics.** Sum the five weighted contributions. Confirm the total matches (within rounding) the score shown in the report header.

7. **Now run a thought experiment using the calculator.** Pick your worst-performing metric. Dial it to a 10% better value and observe how much the sub-score changes. Then dial it to a 30% better value. Notice whether you are on the steep or flat part of the curve. This is your prioritization signal.

8. **Write a one-paragraph explanation** (see artifact below) of why a specific improvement did or did not move the score significantly. This forces clarity and catches misunderstandings before they drive real engineering decisions.

---

## Produce the Artifact

After running through the workflow, write the following short analysis. Fill in the bracketed sections with your real numbers:

---

**Site:** [URL or name]  
**LH version:** [e.g. 12.x]  
**Throttling preset:** [Simulated 4G / Applied / None]

**Raw metric values:**

| Metric | Raw value | Sub-score (0–100) | Weight | Weighted contribution |
|---|---|---|---|---|
| LCP | [ms] | [score] | 0.25 | [score × 0.25] |
| TBT | [ms] | [score] | 0.30 | [score × 0.30] |
| CLS | [unitless] | [score] | 0.25 | [score × 0.25] |
| FCP | [ms] | [score] | 0.10 | [score × 0.10] |
| SI | [ms] | [score] | 0.10 | [score × 0.10] |
| | | | **Total** | **[sum]** |

**Curve position analysis:**

> My LCP is [X]ms, which maps to a sub-score of [Y]. This means my page's LCP is faster than roughly [Z]% of the real-world pages in the HTTP Archive corpus that Lighthouse's curve was calibrated against. The curve at this point is [steep / near its inflection / on the flat top], which means a 200ms improvement to LCP would change the sub-score by approximately [estimated delta] points and move the overall Performance score by approximately [delta × 0.25] points.

**The 200ms experiment:**

> Dialing LCP from [X]ms to [X − 200]ms in the scoring calculator changes the LCP sub-score from [before] to [after], a delta of [Δ]. Multiplied by the LCP weight (0.25), this moves the overall score by [Δ × 0.25] points. [This is barely perceptible / this is significant] because I am [on the flat top of the curve / crossing the steep middle of the curve].

---

This artifact is the core deliverable for L02. Keep it. You will reference it in L06 (variance) when you learn that a single run's number is already noise at this scale.

---

## Pitfalls

### Pitfall 1 — Treating the score as a percentage-complete

**Mistake:** "My score is 72 so I'm 72% of the way to a perfect page."

**Why it's wrong:** 72 means your page is roughly in the middle of the real-world distribution. Getting to 90 requires leapfrogging a large swath of the world's websites. Getting from 90 to 100 requires competing with the best-optimized pages on the internet. The denominator is not "perfect behavior" — it is the HTTP Archive population.

**Fix:** Reframe 90 as "I am faster than ~92% of real sites" and 72 as "I am roughly average." Ask whether "average" or "top-8%" is the right target for your product, then resource accordingly.

---

### Pitfall 2 — Celebrating or panicking over single-point swings

**Mistake:** "The score went from 87 to 86! Something broke!" or "We shipped the image optimization and went from 78 to 79. Disappointing."

**Why it's wrong:** At this level you are looking at the flat part of the curve for some metrics and the rounding behavior of integer display. A one-point move can be pure noise from a single run's variance (covered in depth in L06). It can also reflect a genuine but small metric improvement that the weighted sum correctly reports as minor.

**Fix:** Never draw conclusions from a single-point change on a single run. Establish a median-of-N baseline first (L06), then compare medians. Single-point moves below the noise floor are invisible to the methodology.

---

### Pitfall 3 — Optimizing an Opportunity instead of a Metric

**Mistake:** "The report says eliminating render-blocking resources saves 900ms, so let's fix that and expect a big score gain."

**Why it's wrong:** The 900ms is a model-estimated saving on a synthetic waterfall. After you fix the audit, the actual metric movement depends on whether that resource was truly on the critical path for LCP or FCP, whether the throttling environment modeled the dependency correctly, and whether other bottlenecks absorb the freed time. Opportunities are ranked hypotheses, not committed transactions.

**Fix:** After fixing an opportunity, re-run the audit and look at metric values — not the opportunity list. Ask "did the metric move?" and "did it move proportionally to the estimated saving?" If not, investigate the trace. The opportunity row disappearing from the report is not evidence of improvement; the metric moving is.

---

### Pitfall 4 — Mixing Lighthouse versions

**Mistake:** Comparing a score from last quarter (Lighthouse v11) with a score from today (v12) and attributing the delta to engineering work.

**Why it's wrong:** Between major versions, the Lighthouse team recalibrates metric weights (as happened between v10 and v12) and sometimes adjusts the scoring curves as the HTTP Archive dataset grows. A score change across a version boundary reflects the recalibration of the measuring instrument, not necessarily a change in your page's behavior.

**Fix:** Always record the Lighthouse version alongside every score. When comparing over time, confirm both measurements used the same version. The official changelog notes weight changes for every major release.

---

### Pitfall 5 — Confusing the color bands with user experience thresholds

**Mistake:** "We hit green (90+) so we're done."

**Why it's wrong:** The green band is calibrated to the top ~10% of HTTP Archive sites. Hitting green means your page is genuinely fast — but "done" depends on your product context. A media-heavy site where users make purchase decisions based on perceived speed may need to maintain a score well above 90 to match competitors. A server-rendered internal tool accessed only on fast corporate Wi-Fi may be "done" at 75. The color bands are a communication shorthand, not a product requirement.

**Fix:** Establish a target score based on competitive benchmarks and your actual CrUX data (covered in L05). Let the target drive the decision, not the band color.

---

### Pitfall 6 — Ignoring CLS because it has no milliseconds

**Mistake:** Focusing exclusively on time-based metrics (LCP, TBT, FCP, SI) because those are in milliseconds and feel concrete.

**Why it's wrong:** CLS carries 25% of the Performance score weight — equal to LCP. A CLS score of 0.25 (visually jarring layout shifts that users notice immediately) maps to a very low sub-score and drags the overall score significantly. Because CLS has no millisecond unit, it is easy to overlook.

**Fix:** Convert CLS to a sub-score in the scoring calculator and weight it explicitly in your artifact table. Treat it as a first-class metric when reading reports.

---

## Terms Used

**Log-normal distribution**
A probability distribution where the logarithm of the variable is normally distributed. Used by Lighthouse because real-world page-load times cluster around a geometric mean with a long right tail — a few very slow pages skew the distribution. The log transformation makes this workable as a smooth scoring curve.

**Sub-score**
The 0–100 score for a single metric after mapping through its log-normal curve. Distinct from the overall Performance category score, which is a weighted average of sub-scores.

**Weighted-sum aggregation**
The formula that combines metric sub-scores into the final Performance score: each sub-score is multiplied by its weight (e.g., TBT × 0.30) and the products are summed. The result is multiplied by 100 and rounded.

**HTTP Archive**
A periodic crawl of hundreds of thousands of real websites that records page-load timing data. Lighthouse's scoring curves are calibrated against this corpus, making the score a position in a real-world distribution rather than an arbitrary scale.

**Control points**
The two (metric value, score) pairs that parameterize each metric's log-normal curve. Approximately: (25th-percentile HTTP Archive value → score 50) and (8th-percentile HTTP Archive value → score 90). These are recalibrated as the HTTP Archive dataset updates.

**Color bands**
The three display ranges — red (0–49), orange (50–89), green (90–100) — applied to both the overall Performance score and individual metric sub-scores. Cosmetic bucketing on top of the continuous 0–100 scale.

**Metric audit**
An audit that produces a quantitative sub-score that feeds into the weighted-sum Performance calculation. As of Lighthouse v12: LCP, TBT, CLS, FCP, SI.

**Opportunity**
An audit that estimates how much time a specific change could save. Displayed separately from metrics with an estimated saving in milliseconds or kilobytes. Does not directly contribute points to the Performance score.

**Diagnostic**
An audit that flags a potential problem (e.g., "Avoid enormous network payloads") without a direct estimated saving tied to a specific metric. Informational only; does not contribute to the score.

**Point of diminishing returns (PoDR)**
The region at the top of the scoring curve (approximately score 96+) where the curve flattens sharply. Above PoDR, large raw-value improvements produce very small score gains. The Lighthouse documentation uses this term to explain why "chasing 100" is rarely worth the engineering investment.

**Scoring calculator**
The interactive tool at `googlechrome.github.io/lighthouse/scorecalc/` that lets you input raw metric values and see the resulting sub-scores and overall score. The canonical reference for hand-tracing your numbers.

---

## Going Deeper

**Source code:** The exact curve parameters for every metric live in the Lighthouse source at `lighthouse-core/audits/metrics/` — each metric file exports a `p10` and `median` value that parameterize the log-normal curve. Reading these directly tells you the exact control points in force for your Lighthouse version.

**The scoring.md explainer:** `github.com/GoogleChrome/lighthouse/blob/main/docs/scoring.md` is the authoritative prose explanation of the math. Read it once in full. It is short and precise.

**Scoring calculator deep dive:** Spend twenty minutes with `googlechrome.github.io/lighthouse/scorecalc/` dragging metric sliders. Notice at what raw values the sub-score changes fastest (steep) vs. barely at all (flat). Build the curve shape into muscle memory before you look at another report.

**What to study next — L03: The Performance Weighting Model:** Now that you understand how raw values become sub-scores, the next rung turns the weighted-sum formula into a prioritization tool. You will learn to look at a report and immediately identify which metric gives you the most score per engineering hour — replacing "optimize everything" with "optimize the high-weight, low-sub-score metric first." That lesson treats the score as a lever map, and the lever positions only make sense once you have the curve intuition from this lesson.
