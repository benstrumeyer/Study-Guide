# Lighthouse — Web Quality Auditing: A Complete Mini-Course

Lighthouse is Google's open-source tool for auditing the quality of a web page. Point it at a URL and it hands back four 0–100 scores — Performance, Accessibility, Best Practices, SEO — plus a pile of diagnostic detail explaining why. Those numbers quietly run the show behind the scenes of modern web engineering: they gate CI pipelines, they feed Google's search-ranking signals via Core Web Vitals, and they're the first thing a PM screenshots when a page "feels slow." This course takes you from never having opened the panel to being able to design and defend a full web-quality program for an engineering org.

By the end you will be able to: run an audit three different ways and explain why the numbers differ; read a Performance score as a position on a statistical curve rather than a grade; identify which single metric improvement buys the most score for the least effort; name every metric Lighthouse reports and what user harm each one detects; distinguish lab data from real-user field data and know which to trust for which question; produce a reproducible, low-noise measurement instead of a single noisy run; verify a diagnostic finding against a real trace before spending engineering time on it; wire Lighthouse into CI so every pull request is audited automatically; set defensible pass/fail gates instead of arbitrary round numbers; and finally, run the whole thing as an organizational program that closes the loop between lab measurement and real-user outcomes.

The ten levels build strictly on each other. Levels 1–2 give you the vocabulary and the correct mental model for the score itself. Levels 3–4 turn the metric list into a prioritization tool. Levels 5–6 introduce the two axes of doubt — is this measurement even representative of real users, and is it even reproducible in the lab? Levels 7–9 turn diagnosis into automated enforcement. Level 10 assembles everything into a program a real team can run.

## How to use this lesson

Read it top to bottom once — it's built to be read in order, each level assumes the last. Then use it as a reference: ask to go deeper on any single level, or ask me to quiz you against the "Prove it" tasks. Numbers and version details here are correct as of mid-2026 per the source material, but Lighthouse's weights and thresholds shift between major versions — treat cited numbers as "as of now, verify before betting a CI gate on them."

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Run an audit three ways (DevTools, CLI, PSI); read report anatomy; know the four categories |
| 2 | Beginner | Understand the score as a log-normal curve position, not a percentage |
| 3 | Novice | Use the metric weighting model to find the highest-leverage fix |
| 4 | Novice | Know every metric, its root causes, and whether it's lab, field, or both |
| 5 | Intermediate | Distinguish lab data from CrUX field data and diagnose their divergence |
| 6 | Intermediate | Control throttling mode and run-to-run variance to get a reproducible number |
| 7 | Advanced | Read Insights/Diagnostics critically and verify them against a real trace |
| 8 | Advanced | Script Lighthouse into CI with LHCI (collect → assert → upload) |
| 9 | Expert | Turn budgets and assertions into defensible, variance-grounded CI gates |
| 10 | Master | Run a full quality program: lab gates + field monitoring + prioritization + policy |

---

## Level 1 — Running Your First Audit

**Capability:** You can explain what Lighthouse is and isn't, name its four categories, run it three different ways, and read the anatomy of a report.

**Concepts in this level's cluster:** what Lighthouse is and is not; the four current categories; three ways to run it; anatomy of a report; form factor choice (mobile vs desktop).

### Teaching

Lighthouse is an open-source auditing *engine* maintained by Google's Chrome team — you never talk to the engine directly, you always go through a *front-end*. There are three: the **Chrome DevTools Lighthouse panel** (F12 → Lighthouse tab, runs on your machine against whatever Chrome version you have installed), the **CLI** (`npx lighthouse <url> --view`, no permanent install needed, exposes every configuration flag, and is the front-end used for automation), and **PageSpeed Insights** (PSI, at pagespeed.web.dev — Google's hosted wrapper that runs Lighthouse on Google's own servers and, uniquely, overlays real-user field data from CrUX alongside the synthetic lab result). All three front-ends run the *same underlying engine*, so they agree on the big picture, but they run on different hardware, potentially different Chrome/Lighthouse versions, and with different network paths — producing score differences of 5–20 points on Performance alone, routinely, for the same URL on the same day. This is the first mental model to internalize: the measurement *context* — hardware, throttling, version — is part of the result, not noise to be dismissed.

As of Lighthouse v12 (released May 2024), there are exactly **four scored categories**: **Performance** (a weighted-sum score built from timing metrics — the subject of Levels 2–4), **Accessibility** (WCAG-style automated checks, largely powered by axe-core — alt text, ARIA roles, contrast, keyboard order; note the tool explicitly warns that a 100 catches only a *subset* of real accessibility issues), **Best Practices** (security/modern-web hygiene: HTTPS, no deprecated APIs, no console errors), and **SEO** (crawlability, meta descriptions, legible mobile font sizes). A fifth category, **PWA**, existed before v12 and was retired — if you see five tabs, the tool is stale or pre-v12.

Every run walks the same lifecycle regardless of front-end: Chrome launches in a clean, throttled state → navigates and waits for "load complete" → collects artifacts (network requests, CPU traces, DOM snapshots) → runs auditors against those artifacts → rolls audits into category scores → renders a report. Steps 1–3 are environment-sensitive (your CPU speed, RAM, network jitter all leak into the timing artifacts); Lighthouse's simulated throttling (Level 6) reduces but never eliminates this.

Every report has the same anatomy: category score circles at top, a **metrics strip** (the timing metrics with color-coded status), an **Insights and Diagnostics** section (grouped, actionable findings — see Level 7 for how this evolved in 2025), and a collapsed **Passed Audits** accordion worth opening once to confirm expected things actually pass. Every run also forces a **form factor** choice: **Mobile** (the default — narrow viewport, 4× CPU slowdown, slow-4G network throttle) or **Desktop** (wider viewport, lighter throttling). These are not comparable numbers — "our score is 61" is ambiguous; "our mobile score is 61" is a measurement.

### Prove it

Audit one real public page all three ways — DevTools, `npx lighthouse <url> --view`, and PSI — then write a paragraph explaining why the same URL produced three slightly different scores (hint: throttling presets, Chrome/Lighthouse version, and hardware all play a role).

---

## Level 2 — Scores as Distributions, Not Grades

**Capability:** You understand that the 0–100 score is a position on a calibrated real-world distribution, not a percentage of "correctness," and you know why identical-looking score gaps can mean wildly different things.

**Concepts in this level's cluster:** 0–100 scoring and color bands; log-normal curve calibration; weighted-sum aggregation; why two high scores can be equivalent; metric vs. diagnostic audits.

### Teaching

Imagine a school that grades on a curve built from *every student who has ever taken the exam nationally*. A 90 doesn't mean "90% correct" — it means you beat roughly 90% of the historical population. Lighthouse's Performance score works exactly like this. Each of the five (as of v12) Performance metrics is measured in its natural unit (mostly milliseconds), and that raw value is passed through a **log-normal scoring curve** — a mathematical function whose two control points are calibrated against real crawl data from the **HTTP Archive** (hundreds of thousands of real sites). Roughly the **25th percentile** of that real-world data maps to a sub-score of **50**; roughly the **8th percentile** maps to a sub-score of **90**. Because the underlying distribution is log-normal, the curve is *steep in the middle and flat at both extremes*. Concretely: moving your LCP from a bad value to a middling one crosses the steep part of the curve and buys many points cheaply; shaving the same 200 ms off an already-fast LCP happens on the flat top of the curve and buys almost nothing. This is why a 99 and a 92 are functionally near-identical in practice, while a 55 and a 65 represent a real, felt difference — the curve does not scale linearly with effort, it scales with your position in the world population of sites.

Once every metric has a 0–100 sub-score, Lighthouse combines them via **weighted-sum aggregation**: multiply each sub-score by its fixed weight, sum the products, multiply by 100, round — that integer is the score you see. The result gets bucketed into **color bands**: red 0–49 (poor), orange 50–89 (needs improvement), green 90–100 (good) — purely cosmetic labels on top of the continuous scale, applied to both the overall score and individual sub-scores.

The other essential distinction in this level is **metric audits vs. diagnostics** (also called opportunities, or in v12+, folded under "Insights" — see Level 7). Metric audits are the handful of scored quantities that feed the weighted sum directly. Diagnostics/opportunities are informational findings ("Eliminate render-blocking resources," estimated savings: 900 ms) that *do not* directly move the score. This trips up nearly everyone: fixing a diagnostic item that "estimates 900ms saved" and then seeing the score barely move is *expected*, not broken — the estimate is a model of a hypothetical fix, and the actual metric movement depends on whether that resource was truly on the critical path, whether other bottlenecks absorb the freed time, and how much of the savings lands on the flat vs. steep part of that metric's curve.

### Prove it

Open a real Lighthouse JSON report, find the raw millisecond value for one metric (e.g. LCP), look up its log-normal curve parameters from the [scoring calculator](https://googlechrome.github.io/lighthouse/scorecalc/), hand-trace the conversion to a 0–1 sub-score, then explain why a 200 ms improvement at that value produced less score movement than expected.

---

## Level 3 — The Performance Weighting Model

**Capability:** You can rank Lighthouse's five Performance metrics by leverage and tell someone exactly which single fix buys the most score.

**Concepts in this level's cluster:** five metrics and their weights; why TBT and LCP dominate; the scoring calculator as a what-if tool; identifying the drag metric; weight × sub-score-gap optimization.

### Teaching

Think of your Performance score like a course grade built from unequally-weighted assignments: bombing the 30%-weighted final and spending your remaining study time perfecting a 10%-weighted quiz is a bad trade, even though the syllabus was public the whole time. Lighthouse's "syllabus," as of v12, is: **Total Blocking Time (TBT) 30%, Largest Contentful Paint (LCP) 25%, Cumulative Layout Shift (CLS) 25%, First Contentful Paint (FCP) 10%, Speed Index (SI) 10%** — always verify current weights at the official [scoring docs](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring), since these have shifted at major version boundaries before (TTI used to dominate pre-v8) and may shift again. TBT and LCP alone account for **55%** of the score; add CLS and you're at 80%. FCP and SI split the remaining 20% and, while never wrong to improve, are the "hood ornament on a car with a flat tire" if TBT is a disaster.

TBT dominates because it's the lab proxy for real-world interactivity (see Level 4) and because JavaScript-heavy pages commonly land in the steep part of its curve, where improvements pay disproportionately well. LCP is equally weighted but usually harder to move in large single increments (it depends on server response, network waterfalls, image weight). CLS improvements tend to be near-binary — either the shifting element now reserves space, or it doesn't.

The practical tool here is the **scoring calculator** (`googlechrome.github.io/lighthouse/scorecalc/`), which runs the exact same math Lighthouse itself uses. Enter your current raw metric values, then drag one slider at a time to see the composite move — this is a real-time what-if sandbox, not a toy. The prioritization heuristic taught here (informal, not an official Lighthouse term) is:

```
Priority = Weight × (100 − Sub-score)
```

Higher priority = more room for improvement, weighted by how much that room matters. Worked example: TBT weight 30, sub-score 22 → priority 30×78=2,340; LCP weight 25, sub-score 48 → priority 25×52=1,300; CLS weight 25, sub-score 71 → priority 25×29=725; FCP weight 10, sub-score 55 → priority 450; SI weight 10, sub-score 60 → priority 400. TBT wins clearly, LCP is second — that's where engineering time goes first. Then set a *realistic* target raw value (not "what score do I want" — "what raw value is achievable," using the metric's published "good" threshold as an optimistic ceiling and roughly half the improvement distance as a conservative first target), plug it back into the calculator, and read off the projected score delta.

Common failure modes: treating sub-score gaps as linearly interpolable from raw-value gaps (they aren't — the curve is nonlinear, always use the calculator with actual raw values); using a stale calculator version against a newer Lighthouse report; chasing FCP/SI because they're "easy" while TBT sits at a 20; reading the metric's green/amber/red color (a user-experience threshold) as if it were the same thing as its score contribution (a distribution position) — a metric can be "green" in absolute terms while still dragging the composite because its sub-score is only 70 at a 25% weight.

### Prove it

Load a target site's Lighthouse report into the scoring calculator, then write a ranked list of which two metrics — if improved to "good" — would buy the most score points, with the arithmetic shown.

---

## Level 4 — Core Web Vitals and the Full Metric Set

**Capability:** You can name what every Lighthouse metric measures, its root causes, its thresholds, and whether it's a lab metric, a field metric, or both — and you know Core Web Vitals is a curated three-metric subset of the six Lighthouse reports.

**Concepts in this level's cluster:** what each metric measures and its root causes; lab-only vs. field-eligible; CWV thresholds; TBT as a lab proxy for INP; CWV as a subset of Lighthouse.

### Teaching

Think of a movie screening ruined three distinct ways: a black screen for thirty seconds (loading), a mid-scene four-second freeze (responsiveness), a title card that jumps two inches mid-word (visual stability). A single score can't distinguish these; you need names for each harm before you can fix the right one. As of mid-2026, **Core Web Vitals (CWV)** — the metric subset Google uses as a page-experience/ranking signal — is exactly three metrics: **LCP, CLS, INP**. Lighthouse reports three more (FCP, Speed Index, TBT — plus the largely de-emphasized TTI) that are genuinely useful diagnostically but are *not* ranking signals.

**LCP (Largest Contentful Paint)** — time until the largest visible image/text block finishes rendering; answers "when did the main content arrive?" Both lab and field. Good ≤2,500 ms / poor >4,000 ms. Top causes: slow TTFB/unprimed CDN; render-blocking resources or an unpreloaded LCP image (especially when the image URL only lives inside CSS, invisible to the browser's preload scanner).

**CLS (Cumulative Layout Shift)** — sum of unexpected layout-shift events (each = impact fraction × distance fraction) across the page's life, excluding shifts within 500ms of real user input. Unitless — not milliseconds. Both lab and field, though field CLS covers the *whole session* while lab only covers load, so field CLS often surfaces shifts (accordion clicks, late ad injection) the lab never sees. Good ≤0.1 / poor >0.25. Top causes: images/iframes missing explicit width/height (browser can't reserve space, collapses then reflows); late-injected above-the-fold content (ads, cookie banners).

**INP (Interaction to Next Paint)** — replaced FID as the responsiveness CWV in March 2024. Measures the latency of the *worst* interaction across an entire visit (not just the first, which was FID's flaw), from user action to next painted frame. **Field-only** — you cannot synthetically replay a meaningful distribution of real user gestures, so Lighthouse can't measure it directly. Good ≤200 ms / poor >500 ms. Top causes: long main-thread JS tasks in event handlers; forced synchronous layout (reading `offsetHeight` right after a DOM mutation, which forces a synchronous reflow before paint).

**FCP (First Contentful Paint)** — time to first pixel of *anything*, not necessarily meaningful content — the earliest "something is happening" signal. Not a CWV. Good ≤1,800 ms. Causes: render-blocking `<head>` resources; slow TTFB.

**Speed Index** — how quickly the visible area fills in during load, derived from filmstrip/video-frame analysis; rewards progressive rendering over "blank then snap complete." Lab only, not a CWV. Good ≤3,400 ms.

**TBT (Total Blocking Time)** — sum of the *blocking portions* (time beyond 50 ms) of every long main-thread task between FCP and TTI. Lab only; it is Lighthouse's proxy for INP because both reflect main-thread congestion. **Critical nuance:** TBT and INP correlate but are not the same measurement — a page can hydrate fast (low TBT) yet have expensive post-load re-renders triggered by real clicks (bad INP), invisible to a lab run that never clicks anything. Never treat a green TBT as proof of a healthy INP; verify field INP separately.

**TTI (Time to Interactive)** — time until visually complete AND 5 continuous seconds without a long task. Lab only, de-emphasized since INP replaced FID, noisy (a single stray post-load task can spike it dramatically), still contributes to the score but rarely the first thing to chase.

The organizing rule: CWV membership requires real user-facing harm, reliable field measurability via CrUX, and enough developer tooling to diagnose it. Think of CWV as the health-checkup metrics your doctor bills for, and the Lighthouse-only metrics as the supplementary bloodwork explaining *why* a CWV result came back abnormal.

### Prove it

Produce a one-page reference table mapping each of the six Lighthouse metrics to: what it measures, its current good/poor thresholds, its top two root causes, and whether it appears in lab data, field data, or both.

---

## Level 5 — Lab vs. Field: The CrUX Divergence

**Capability:** You can explain why a green Lighthouse score can coexist with a failing real-world Core Web Vitals assessment, and you know which data source answers which question.

**Concepts in this level's cluster:** lab vs. field data definitions; why a green lab score can coexist with failing CWV; what the lab can't see; where each surfaces; origin-level vs. URL-level CrUX.

### Teaching

Picture a chef perfecting a recipe alone in their own kitchen — controlled conditions, hand-picked ingredients, the dish comes out perfect. Then it ships to a hundred households with broken ovens, substituted spices, exhausted midnight cooks. Lighthouse is the home kitchen. **CrUX (Chrome UX Report)** is the hundred households — Google's dataset of real, aggregated, opted-in Chrome-user measurements, over a **rolling 28-day window**, assessed at the **75th percentile**. A page "passes" CWV only when at least 75% of real sessions hit the "good" threshold on *all three* CWV metrics simultaneously; failing even one fails the whole assessment.

A **lab run** — device emulation (not a real device), empty/cold cache (models worst-case first visit, but many real users are warm returning visitors), zero real interaction (so INP literally cannot be measured — TBT is the best available proxy, imperfect as shown in Level 4), and a single data point from a single controlled context. It is reproducible and superb for diagnosis; it is not evidence of user experience.

The gap between lab and field has concrete structural causes, each pointing at a different kind of fix: **device diversity** (your emulated mid-tier profile is faster than the low-end phones a real population actually uses); **network variance** (one fixed simulated throttle vs. the full real spread of 4G/3G/wifi/corporate-proxy); **cache state** (lab is always cold; real returning visitors have warm caches — field LCP can actually be *better* than lab LCP for well-cached sites, or worse for CDN-miss-prone rarely-visited pages); **real interactions** (INP requires clicks the lab never performs — a heavy click handler on a dropdown that only real users open is invisible to Lighthouse); **personalization/A/B tests** (the lab sees the unauthenticated default variant, not what logged-in or bucketed users see); **third-party behavior** (ad/analytics scripts sometimes detect bot-like synthetic traffic and behave differently — occasionally making the lab run *faster* than reality); **geography** (one CI/lab location vs. a distributed real population, especially painful if CDN coverage is uneven).

Research on HTTP Archive data has found roughly **half** of pages with a perfect Lighthouse score fail the real-world CWV assessment — this is not a hypothetical edge case, it is common. The correct posture: trust **CrUX to answer "are real users hurting right now?"** and trust the **lab to answer "why, and what should I change?"** Never claim "we fixed performance" from a lab score alone — confirm it moved the field number.

Data surfaces differently by tool: **PSI** shows CrUX field data and Lighthouse lab data side by side — the fastest way to spot a divergence. The **CrUX API** lets you query field data programmatically (rate-limited, needs a Google Cloud key). **CrUX Vis** (`cruxvis.withgoogle.com`, successor to the retired CrUX Dashboard) shows weekly-granularity trend visualization. **Search Console** aggregates CrUX across your whole property, grouped by pass/fail status. The **CLI and LHCI are lab-only** — they never touch CrUX. Data also comes at two granularities: **origin-level** (all pages on a domain — larger sample, more likely to exist, but can mask a catastrophic single page like checkout behind a fast homepage average) and **URL-level** (a specific page, but only available if that specific URL clears an undisclosed Google traffic-eligibility threshold — low-traffic pages fall back to origin-level, or show "no field data available" entirely, which does *not* mean the page is fast, it means Google can't tell you).

Also remember the **28-day lag**: deploying a fix and checking CrUX the next day shows almost no movement, because roughly 1/28th of the rolling window reflects post-fix visits. Wait 7–14 days for a directional signal, 28 for full confirmation.

### Prove it

Pick a moderately trafficked site, pull its CrUX field CWV via PSI, run a fresh lab audit, then diagnose the single biggest lab-vs-field gap and its most likely cause.

---

## Level 6 — Throttling, Variance, and Reproducibility

**Capability:** You know the three throttling modes and their tradeoffs, and you never trust a single Lighthouse run again.

**Concepts in this level's cluster:** simulated vs. applied (DevTools) vs. no throttling; CPU and network multipliers; sources of run-to-run variance; median of N runs; warm vs. cold cache; CI amplification.

### Teaching

Timing a single drive to the airport and reporting "38 minutes" to a friend catching a flight is misleading — that run happened to hit a green light. You'd drive it a few times, take the middle result, and be explicit about conditions ("38 minutes on a quiet Sunday" is a different claim than "44 minutes at Tuesday rush hour"). Lighthouse numbers work exactly this way, and the throttling mode is the "time of day and route" you must declare alongside any number you report.

**Simulated throttling** is the default everywhere (CLI, DevTools default, PSI). Chrome loads the page at *full, unthrottled* speed while recording a detailed trace; an internal model called **Lantern** then mathematically re-times that trace as if network and CPU had been throttled to target parameters (roughly a 4× CPU slowdown and a slow-4G network profile for mobile — exact figures shift between versions and PSI itself lowered its CPU multiplier around December 2024; always check current docs). Because the real load runs at full speed, this mode is fast (~15–20s) and **highly deterministic** — same trace through the same model produces the same answer. The tradeoff is modeling error: Lantern can't perfectly replicate real network pressure for every page pattern.

**Applied (DevTools) throttling** actually engages network delays and CPU slowdown during the real page load via the DevTools Protocol — the recorded numbers reflect a genuinely throttled experience, more realistic in character, but now every source of real-world noise (OS scheduler jitter, GC pauses, DNS variance, TCP slow-start randomness) leaks directly into the timing. More realistic, less reproducible.

**No throttling** (`--throttling-method=provided`) inherits whatever throttling state an external caller already set — niche tooling use, avoid for everyday auditing since the numbers are meaningless without knowing the exact network state.

Treat the CPU multiplier and network target as *axes on a graph*, not a dial: changing from 4× to 1× measures a completely different device class. "Our score is 80" is incomplete; "our score is 80 under simulated throttling at 4× CPU" is a measurement.

Even under the most deterministic mode, run-to-run variance persists from: **server-side non-determinism** (A/B tests, personalization returning different HTML); **third-party timing** (external ad/analytics/chat scripts with their own latency distributions); **JavaScript non-determinism** (timers, `Date.now()`, requestAnimationFrame — TBT is especially sensitive since it sums "over 50ms" portions); **Chrome's tiered JIT compilation** (a function interpreted on first call, compiled on a later run); **machine contention** (anything else competing for CPU/IO, chronic on shared CI runners); **warm vs. cold cache** — Lighthouse itself always cold-starts the *browser* cache, but your *server-side* caches (CDN, origin) may be warm or cold independently of that, and a CDN cache-miss on run 1 followed by warm runs 2–5 is a CDN-warmup artifact, not a real improvement.

CI amplifies all of this: variable hardware/thermal state per job, shared multi-tenant hosts, variable network paths, cold starts with no warm DNS/OS caches. The mitigation is statistical, not technical: **run 3–5 times and report the median** (not the mean — Lighthouse distributions have long right tails from occasional bad-run outliers, and the median ignores them without discarding data). The official docs note the median of 5 runs is roughly twice as stable as a single run — a single-run standard deviation of ±8 points typically shrinks to roughly ±4 for the median of 5. This is *why* LHCI (Level 8) runs multiple times by default and why naive single-run CI pipelines produce false failures.

Do not fan out parallel Lighthouse runs to "save time" — multiple simultaneous Chrome instances compete for the same machine's resources and inflate variance dramatically; run sequentially. And don't confuse *reproducibility* with *accuracy* — simulated throttling's narrow spread is precise, not necessarily unbiased; periodically calibrate your simulated median against CrUX field p75 to check for systematic optimism.

### Prove it

Run the same URL 5 times under simulated throttling, record the median and range, then run once under applied throttling and write up which method is more reproducible and why simulated is nonetheless the default.

---

## Level 7 — Reading Insights and Diagnostics

**Capability:** You treat every estimated-savings figure as an upper-bound hypothesis to be confirmed in a real trace, not a promise to be committed to a roadmap.

**Concepts in this level's cluster:** the v12.7/v13 Insights migration; Insights vs. Diagnostics; estimated savings as upper-bound models; mapping an insight to a resource/element; using the trace to confirm.

### Teaching

Imagine a triage nurse handing you a list of conditions ranked by estimated life-years saved if treated — a good doctor still orders a confirmatory scan before surgery, because the estimate assumed a generic patient weight that might not be yours. Lighthouse Insights are exactly this triage list, and the DevTools Performance panel trace is your confirmatory scan.

Through 2025, Lighthouse reorganized its report structure in three stages: **Lighthouse 12.6** (May/June 2025) added a preview toggle for the new grouped format; **Lighthouse 12.7** (June 2025) made it the *default*; **Lighthouse 13** (October 2025) **retired the legacy flat-audit-list structure entirely**. The old format was a flat list — every individual check its own row, easy to fix surface items without understanding which metric they actually moved. The new **Insights** section groups multiple related low-level checks into a single root-cause finding explicitly tied to the Core Web Vital it governs — e.g. `lcp-discovery-insight` and `lcp-phases-insight` (LCP root-cause breakdown by phase: TTFB, resource load delay, resource load duration, element render delay), `cls-culprits-insight` (layout-shift sources — though `non-composited-animations` and `unsized-images` ended up staying as separate Diagnostics rather than folding in, despite the original announcement — always check the actual shipped grouping, not the plan), `interaction-to-next-paint-insight`, `document-latency-insight`, `image-delivery-insight`, `third-parties-insight`, among others. The **Diagnostics** section remains for checks that don't map cleanly to one metric (Accessibility, SEO, Best Practices, and residual performance items like `dom-size`).

Every Insight's estimated savings comes from **Lantern**, the same network-simulation engine from Level 6, replaying your recorded artifacts through a modeled dependency graph of "what if this resource were removed/deferred/compressed." Three reasons these are **upper-bound estimates, not guarantees**: Lantern simulates one fixed network topology, not your CDN's real edge-latency distribution; Lantern assumes the fix is *complete and clean* (your real implementation might defer instead of remove, adding overhead, so the realized gain is almost always smaller than modeled); and Lantern's simulation carries roughly 6–13% inaccuracy versus real DevTools-throttled measurement for absolute values — trust the *rank order* of problems, be skeptical of the exact millisecond figure.

Since Chrome 137, the DevTools **Performance panel** itself gained an **Insights sidebar** sharing the same taxonomy (LCP by phase, render-blocking requests, layout-shift culprits) directly alongside a real recorded trace — this is the deliberate bridge: Lighthouse tells you *what* to look for, the Performance panel trace shows you *where it lives in real execution*. The correct workflow: run a mediated (median-of-5) audit → open the top Insight by estimated savings and note the specific flagged resource/element → cross-reference the Diagnostics section for supplementary detail → record a fresh trace in an **incognito window with cache disabled** (critical — a warm-cache trace will falsely look clean even when the Insight is real) → verify the same problem appears in the trace's Insights sidebar or manually in the waterfall/main-thread track → write a structured before/after hypothesis naming the exact offending resource, the fix, the expected metric movement discounted for Lantern optimism (a common rule of thumb: discount the estimate by 20–35%), and a specific pass/fail criterion → implement → re-run the same median-of-5 protocol and compare medians, not single runs.

Pitfalls worth internalizing: treating a savings figure as a stakeholder-facing commitment (discount before quoting, and only quote *measured* staging results as the real number); fixing an Insight without trace verification (a stale or cache-mismatched Insight produces zero metric movement); stacking multiple Insights' savings *additively* (they're not additive — fixing one changes the critical path, invalidating the other's estimate; fix one at a time and re-audit); acting on a lab Insight without checking whether the corresponding field CrUX metric is already "good" (fixing a lab-only problem invisible to real users wastes effort — always cross-check Level 5's field data first); and forgetting that Insight IDs changed entirely in v13, so CI assertions still targeting old audit IDs (`render-blocking-resources`) will silently stop firing rather than erroring — a gate with a hole in it.

### Prove it

Take a failing report, identify the top Insight by estimated savings, trace it to the specific resource/element using the Performance panel, then write a before/after hypothesis: root cause, fix, metric expected to move, and magnitude — with "estimated savings" explicitly treated as an upper bound.

---

## Level 8 — Scripting Lighthouse in CI with LHCI

**Capability:** You can wire `@lhci/cli` into a real repository so every PR is audited automatically, without yet failing the build.

**Concepts in this level's cluster:** the `@lhci/cli` lifecycle; lighthouserc config; `numberOfRuns` and median aggregation; running against a build or server; GitHub Action integration; storage options; reports as artifacts without failing the build.

### Teaching

A single thermometer reading tells you almost nothing about the climate — what makes a weather station useful is repeated readings on a fixed schedule, logged, and posted somewhere visible. `@lhci/cli` is that weather station for Lighthouse. It wraps three commands into a lifecycle: **`lhci collect`** (spins up headless Chromium, runs Lighthouse `numberOfRuns` times per URL — default 3, saves raw JSON to `.lighthouseci/`, nothing uploaded yet), **`lhci assert`** (checks the collected results against config-declared thresholds, exit 0 pass / 1 fail — the gating mechanism, covered properly in Level 9), and **`lhci upload`** (ships JSON to a storage backend for historical trending). `lhci autorun` runs all three in sequence and is the fast-start path.

Config lives in `lighthouserc.js/.cjs/.json` at the repo root, mirroring the three-phase structure under `ci.collect` / `ci.assert` / `ci.upload`. Two ways to serve your site during collection: **`staticDistDir`** (LHCI serves a pre-built folder with its own file server — zero-config, correct for any SPA/static build), or **`startServerCommand`** (LHCI runs a shell command to start a real server process, waits for the port, audits, then kills it — correct for SSR apps).

`numberOfRuns` (default 3, recommended 3–5) is Level 6's median-of-N practice made automatic: LHCI runs your set N times and assertions apply against the **median** by default (specifically LHCI's "representative run" — the run whose aggregate score is closest to the median, recorded in `manifest.json` as `isRepresentativeRun: true`). Two upload targets matter: **`temporary-public-storage`** (a Google-hosted bucket, zero-auth, reports expire in roughly a week — good for bootstrapping) and a **self-hosted LHCI Server** (SQLite/MySQL/Postgres-backed, a dashboard, durable history across weeks/months — the right choice once you want trend charts).

GitHub integration has two paths: rolling your own workflow calling `@lhci/cli` directly (full control, portable to any CI system — GitLab, CircleCI, Jenkins all work the same way, `lhci` is shell-agnostic), or the pre-built `treosh/lighthouse-ci-action` Marketplace action (faster bootstrap, wraps the same lifecycle with defaults). For either, PR status checks require a **GitHub App token** (`LHCI_GITHUB_APP_TOKEN` secret) — and critically, the checkout step must use `ref: ${{ github.event.pull_request.head.sha }}` rather than the default synthetic merge commit, or the status check will not attach to the visible PR conversation. Also upload the raw `.lighthouseci/` directory as a plain CI artifact (`if: always()`, so it survives even a failed step) — temporary storage links expire, but the artifact is durable proof independent of any upload target.

The practical early-stage posture: configure assertions at `warn` (advisory, non-blocking) rather than `error` — you are establishing what "normal" looks like for several weeks before tightening to a real gate. Setting the preset to `'lighthouse:no-pwa'` avoids failing on the retired PWA audit category.

Common mistakes: auditing a dev server instead of a production build (unminified source maps, HMR overhead, unrepresentative scores — always run the real `build` step first); setting `numberOfRuns: 1` to save time (reintroduces exactly the single-run noise problem this whole apparatus exists to solve); using an overly strict preset (`lighthouse:all`) on day one, which fails on dozens of non-actionable checks and teaches the team to ignore the pipeline; leaving assertions at `warn` forever with no calendar reminder to promote critical ones to `error`; forgetting `fetch-depth: 0` on checkout when uploading to a self-hosted LHCI Server (a shallow clone truncates the git ancestry LHCI needs to find the comparison build, breaking the "changes since last build" chart); and running LHCI only on `pull_request` with no `push`-to-`main` runs, leaving the server with nothing to compare PRs against.

### Prove it

Wire `@lhci/cli` into a real repo's CI so every PR runs at least 3 audits, uploads the report as an artifact, and posts a GitHub status check — then capture two consecutive PR runs to demonstrate the median is stable enough to trend on.

---

## Level 9 — Budgets and Assertions as Gates

**Capability:** You can turn measurement into enforcement — defensible CI gates derived from your own baseline and variance, not arbitrary round numbers.

**Concepts in this level's cluster:** `budget.json` (resource size/count) vs. LHCI assertions (metric scores, numeric values); assertion presets; warn vs. error levels; `minScore`/`maxNumericValue`/`maxLength`; realistic thresholds from baseline ± variance; per-page assertions; failing CI defensibly.

### Teaching

A manufacturing quality line has two kinds of checks: a **go/no-go gauge** (a part either physically fits the tolerance or it doesn't — binary, no nuance) and a **process control chart** (measurements plotted over time, flagged only when a reading falls outside control limits derived from *that line's own historical variance*, never from a generic handbook). `budget.json` is the go/no-go gauge — it checks resource **sizes (in KB)** and **counts** by resource type against fixed limits, using robots.txt-style path globs to scope different budgets to different route types. **LHCI assertions** are the process control chart — they can check *any* audit's `score` (0–1 float, via `minScore`), `numericValue` (via `maxNumericValue` — note the units vary: **milliseconds for timing metrics, but bytes for size audits**, while `budget.json` uses kilobytes — this unit mismatch is the single most common config bug in this whole topic), or `details.items.length` (via `maxLength`, e.g. counting render-blocking resources). The two mechanisms are architecturally separate and mutually exclusive within a single `assert` config block — pick one, or if you need both resource-level and score-level gating, do it all through assertions (`resource-summary:script:size` as `maxNumericValue` in bytes covers the resource-budget case without a separate file).

Three built-in **presets**: `lighthouse:all` (every audit must score 1.0 — extremely strict, rarely usable as-is), `lighthouse:recommended` (non-performance audits must be perfect, performance warns below 0.9 — the practical starting point), `lighthouse:no-pwa` (same, minus retired PWA audits — the right choice post-v12). Presets are additive baselines you then selectively override.

Because you're running N runs per commit (Level 8), assertions need an **`aggregationMethod`**: `optimistic` (default — uses the *best* run, meaning you pass if *any* run was good; usually the wrong choice for gating, since it lets a real regression hide behind one lucky run), `pessimistic` (worst run — strictest, catches real regressions but can flag pure noise if variance is high), or **`median-run`** (selects the single run whose performance score is closest to the median and uses all its metrics together — preserves metric correlation since they all come from one real page load, and is the recommended, defensible choice for gating).

The core discipline of this level is **setting the threshold from your own measured baseline plus your own measured variance, never from a round number**. Run 5+ times, record the median and the spread (max−min) for each metric you plan to gate. A defensible ceiling for a `maxNumericValue` gate (remember: you're setting a ceiling that catches *worsening*, not a floor of aspiration) sits at roughly `observed_max_on_green_commits + small_buffer` — e.g. if median LCP is 2,100 ms with a 600 ms spread, a ceiling around 2,700 ms catches genuine regressions without failing on ordinary noise. Setting `minScore: 0.9` when your real current score is 0.78 doesn't create a regression gate — it creates a gate that fails every single build until someone fixes the whole app, which teaches engineers to ignore or route around it.

**`matchingUrlPattern`** (inside an `assertMatrix` array) lets you set per-route thresholds — a marketing homepage's aggressive LCP ceiling shouldn't silently apply to (or be silently satisfied by) an authenticated dashboard with legitimately different performance characteristics.

The step that separates a real gate from theater: **prove it fires**. Introduce a deliberate regression (import an unnecessary large library, delay LCP with a CSS animation-delay), push, and watch CI actually go red. Teams that skip this step routinely discover months later that a `budgetPath` pointed at a nonexistent file, or an assertion targeted a typo'd audit ID that LHCI silently skipped — the gate looked green because it was never evaluating anything.

Other pitfalls: mixing budget.json's KB with an assertion's bytes (a factor-of-1000 error that silently neuters the gate in one direction or the other — write the conversion as a code comment); gating on the *overall composite* `categories:performance:score` rather than individual metrics (a TBT regression can be masked by a simultaneous CLS improvement, producing an unchanged composite despite a real user-facing regression — gate on individual metrics, use the composite only for trending/communication); PWA-preset audits failing on a non-PWA app (use `no-pwa`); and per-page thresholds too coarse to catch route-specific regressions (a shared ceiling calibrated to your slowest route lets a regression on your fastest route pass silently).

### Prove it

Define a `budget.json` plus an LHCI assertions config that would fail CI on a defensible regression — threshold derived from an actual measured baseline, not a round number — then prove it by pushing a deliberately regressing commit and watching CI go red.

---

## Level 10 — A Quality Program That Ships

**Capability:** You can design and defend a full organizational web-quality program: lab gates and field monitoring as one closed loop, impact-driven prioritization, an explicit regression/exception policy, and honest communication to non-engineers.

**Concepts in this level's cluster:** closing the lab→field loop; prioritizing by impact × reach × effort; org-wide budgets and regression policy; third-party handling; multi-route auditing at scale; communicating quality to non-engineers; knowing Lighthouse's limits; version drift.

### Teaching

A hospital that perfectly tracks every admitted patient's vitals but has zero outpatient follow-up doesn't actually know whether patients recover — they just know the paperwork inside the building was clean. A Lighthouse-only program is that hospital: CI is green, but green lab scores from a mid-tier emulated phone on one throttled connection say nothing about the iPhone-on-fast-wifi-in-Tokyo user or the four-year-old-Android-on-3G-in-rural-Brazil user. The inverse failure is just as common: teams that stare at a bad CrUX p75 number, feel appropriately concerned, and have no mechanism to identify *which commit* caused it or block the next one like it.

A mature program wires both instruments together deliberately: **lab (LHCI) is the gate** — runs every PR, blocks regressions before shipping, gives engineers a fast feedback loop; **field (CrUX/RUM) is the scoreboard** — the only honest answer to "is our product actually fast for users," and the confirmation that a lab fix produced a real outcome. As of the source data (May 2026 CrUX release), roughly **55.9%** of tracked origins pass all three CWV, with individual pass rates around 68.6% LCP, 81.3% CLS, 86.6% INP — LCP remains the most commonly failed metric industry-wide, so it's a reasonable default first-suspect when triaging an unfamiliar site.

**Prioritization is a formula, not gut feel or "biggest estimated savings number":**

```
Priority = (Weighted score impact) × (User reach) × (1 / Effort)
```

Weighted score impact leans on Level 3's weighting (a TBT fix moves more score than the same wall-clock saving on FCP). User reach is the fraction of real sessions that benefit — a checkout-page fix reaching 2% of traffic ranks below a homepage fix reaching everyone, sourced from real analytics, not intuition. Effort is realistic engineer-days, adjusted upward for anything touching shared infrastructure ("remove unused CSS" sounds cheap until it's entangled with 12 product teams). The formula's real value is as a *forcing function for explicit reasoning* between engineers who disagree, not a precise decimal ranking.

**Third-party scripts** — analytics, chat widgets, ad SDKs — routinely account for 30–60% of total JS weight and cause problems you don't own. The honest policy has two halves: track third-party payload *separately* in budgets (`resource-summary:third-party:size`/`:count`), with a named, quarterly-reviewed exception list for business-critical contractually-locked scripts (an unreviewed exception list rots — a script critical two years ago is often orphaned); and monitor field metrics partitioned by URL pattern so a heavy-third-party marketing page's bad INP doesn't get silently averaged against a clean product page. A practical mitigation: load third parties `async`/`defer` or behind a facade pattern, shifting their cost from load-time metrics toward interaction-time metrics — usually the better tradeoff.

**Auditing at scale**: LHCI gates on whatever URLs you list — fine for a handful of routes, impractical for hundreds. **Unlighthouse** crawls a sitemap and runs Lighthouse against every discovered URL in parallel with a dashboard — right for a quarterly full-site sweep, too slow/broad for per-PR gating. The practical split: gate CI on **3–5 representative sampled URLs** (critical-path landing page, one authenticated interior route, one content-heavy page, one conversion page) and run a full Unlighthouse sweep on a schedule to catch regressions on un-sampled routes; mitigate the sampling gap by monitoring CrUX at URL-level (not just origin) for your highest-traffic pages.

**Communicating to non-engineers**: never say "our score is 94" as if it were a user-experience claim — say "our lab score is 94, meaning our CI gate is healthy; our field LCP is 2.1s at p75, meaning 75% of real users see the main content in under 2.1s" — two separate sentences, because they are two separate facts. A 90 on a page with a 500ms LCP and a 90 on a page with a 2.4s LCP are not equally good real experiences; the score is a relative distribution position (Level 2), not an absolute grade.

**Know when Lighthouse is the wrong tool entirely**: server-side performance, database query time, cold-start latency need APM/OpenTelemetry, not Lighthouse; sustained interaction performance over a long session (memory growth, frame-rate decay) needs browser profiling and RUM; real device diversity at segment granularity needs a proprietary RUM tool, since CrUX only approximates it in aggregate; and the link from a performance fix to a business outcome (conversion rate, revenue) is an inference from A/B testing or before/after analysis, never a direct Lighthouse output.

**Version drift** is a program-level risk, not just a metric-level curiosity: a major Lighthouse version bump (weight changes, metric retirements like FID→INP, the whole Insights migration) can shift scores by several points with zero code change. The defense is to **pin the Lighthouse version** in CI config and treat upgrades as a planned, calendared event — a sprint where you bump, re-baseline every budget, and explicitly communicate the resulting score shift to stakeholders as "infrastructure change," never let it read as a silent regression or a mysterious improvement.

Put together, a working **regression and exception policy** needs named severity tiers (e.g. under 1 standard deviation over threshold → warn, merge allowed, fix within a sprint; 1–3 SD over → build fails, fix or file a time-boxed exception request naming the metric, the change, the business justification, expected field impact, and a max-30-day remediation deadline, approved by an engineering lead and a PM; over 3 SD → build blocked outright, requires senior sign-off) and a **quarterly reconciliation cadence**: review every open exception, check whether field CrUX actually moved in the direction lab changes predicted, re-run the full-site Unlighthouse sweep, and decide whether a version bump is due. An exception that's been silently renewed three times without remediation is itself a signal — usually that the budget is miscalibrated or the fix is blocked by something organizational, and that should be surfaced explicitly rather than quietly re-extended.

### Prove it

Author a one-page web-quality program document covering: which LHCI assertions gate CI and how thresholds were derived; which CrUX metrics define field success and at what p75 targets; the fix-prioritization formula; the regression and third-party exception policy; and how lab gates and field monitoring are reconciled quarterly — written to be defensible to both an engineer reviewing a failing build and a PM asking why the score dropped after a deploy.

---

## Glossary

**@lhci/cli** — The official npm package exposing Lighthouse CI as a command line tool (`lhci collect`, `lhci assert`, `lhci upload`, or `lhci autorun` for all three in sequence).

**Accessibility audit** — One of Lighthouse's four categories; automated WCAG-style checks (largely via axe-core) covering alt text, ARIA, contrast, keyboard order. A 100 catches only a subset of real accessibility issues.

**Aggregation method** — How LHCI combines multiple runs before evaluating an assertion: `optimistic` (best run, default, usually wrong for gating), `pessimistic` (worst run), `median-run` (run closest to median — recommended for gates).

**Applied (DevTools) throttling** — Throttling mode where the network/CPU are genuinely slowed during the run via the DevTools Protocol. More realistic, more variance.

**Assertion / assertion preset** — An LHCI rule (`lighthouserc.js`) checking a minimum/maximum value for any audit, score, or category. Presets (`lighthouse:recommended`, `lighthouse:no-pwa`, `lighthouse:all`) bundle defaults you override.

**Audit** — A single atomic Lighthouse check with a result (pass/fail/informational) and optionally a numeric score.

**Best Practices audit** — Lighthouse category checking security/modern-web hygiene (HTTPS, deprecated APIs, console errors).

**budget.json** — A JSON file defining resource size (KB) and count budgets by resource type and URL path pattern, consumed via `--budget-path`.

**CLS (Cumulative Layout Shift)** — Core Web Vital measuring unexpected visual movement (impact fraction × distance fraction, summed). Good ≤0.1 / poor >0.25. Unitless.

**Cold vs. warm cache** — Lighthouse's browser cache is always cleared before a measured run (cold). Server-side/CDN caches may independently be warm or cold, adding a separate source of variance.

**Color bands** — Red (0–49) / orange (50–89) / green (90–100), applied to overall and per-metric scores. Cosmetic bucketing on the continuous scale.

**Core Web Vitals (CWV)** — The three-metric subset (LCP, CLS, INP) Google uses as a page-experience ranking signal, assessed at p75 of real field sessions.

**CPU throttling multiplier** — The scalar (e.g. 4×) simulated throttling applies to CPU task durations to emulate a slower device.

**CrUX (Chrome UX Report)** — Google's real-user field dataset, aggregated at origin or URL level over a rolling 28-day window, assessed at p75.

**Diagnostics** — Report section for informational/non-metric-mapped audits; does not directly contribute to score.

**Estimated savings** — Lantern-modeled figure attached to an Insight/opportunity showing potential time/byte savings if fixed. An upper-bound model output, not a guarantee.

**Field data** — Performance measurements from real users in real conditions (CrUX, RUM). The ground truth of user experience.

**Form factor** — Mobile (default, narrow viewport, 4× CPU slowdown, slow network) vs. Desktop (wide viewport, light throttling).

**HTTP Archive** — The real-world site crawl dataset used to calibrate Lighthouse's log-normal scoring curves.

**Insight** — A grouped, root-cause finding (Lighthouse 12.7+ default, only format in v13+) bundling multiple prior audits into one metric-tied unit with estimated savings.

**Lab data** — Measurements from a single controlled synthetic run (Lighthouse). Reproducible, diagnostic, not a user-experience guarantee.

**Lantern** — Lighthouse's internal simulation engine powering simulated throttling and Insight savings estimates.

**Largest Contentful Paint (LCP)** — Time until the largest visible element renders. 25% weight, a Core Web Vital. Good ≤2,500 ms / poor >4,000 ms.

**LHCI (Lighthouse CI)** — The `@lhci/cli`-driven collect→assert→upload pipeline for automated, repeated, gated auditing.

**LHCI Server** — Self-hosted persistent storage/dashboard for LHCI report history, as opposed to temporary public storage.

**Log-normal scoring curve** — The function converting a raw metric value into a 0–100 sub-score, calibrated so ~25th percentile HTTP Archive data → 50 and ~8th percentile → 90. Steep in the middle, flat at the extremes.

**Long task** — Any main-thread task exceeding 50 ms; contributes `(duration − 50ms)` to TBT.

**maxNumericValue / minScore / maxLength** — LHCI assertion properties checking an audit's raw value (units vary!), 0–1 score, or item-array length respectively.

**Median of N runs** — The practice of running Lighthouse repeatedly (3–5×) and using the middle value to suppress single-run noise; foundational to both manual auditing (L6) and LHCI's default behavior (L8–9).

**numberOfRuns** — LHCI collect setting controlling runs per URL before median aggregation; default 3.

**Origin-level vs. URL-level (CrUX)** — Domain-wide aggregate data vs. single-page data; URL-level requires sufficient traffic and can be unavailable for low-traffic pages.

**PageSpeed Insights (PSI)** — Google's hosted tool showing both Lighthouse lab data and CrUX field data side by side for a URL.

**Performance score** — The weighted-sum 0–100 category score: TBT 30%, LCP 25%, CLS 25%, FCP 10%, Speed Index 10% (Lighthouse v12 weights — verify current).

**PWA category** *(retired)* — Former fifth Lighthouse category, removed in v12 (2024).

**Regression gate** — A CI mechanism where a failing assertion/budget causes a non-zero exit, blocking merge/deploy.

**RUM (Real User Monitoring)** — First-party instrumentation collecting field performance data from actual sessions at higher resolution than CrUX.

**Simulated throttling** — Default Lighthouse mode: unthrottled full-speed load, then Lantern mathematically re-times the trace under target throttle parameters. Fast, deterministic, modeled.

**Speed Index** — Lab-only metric of how quickly visible content fills in, derived from filmstrip analysis.

**TBT (Total Blocking Time)** — Sum of blocking (>50ms) portions of long tasks between FCP and TTI. 30% weight, lab-only, the proxy for INP.

**TTI (Time to Interactive)** — Time until visually complete plus 5s of main-thread quiet. Lab-only, de-emphasized, noisy.

**75th percentile (p75)** — The CrUX assessment threshold: a metric "passes" only if 75% of real sessions meet the "good" bar.

**28-day rolling window** — CrUX's aggregation period; a fix takes up to 28 days to fully surface in the field data.

**Unlighthouse** — Open-source site-wide crawl tool running Lighthouse against every discovered URL in parallel; used for periodic full-site sweeps, not per-PR gating.

**warn vs. error** — LHCI assertion severities: `warn` logs but exits 0 (build continues); `error` exits 1 (build fails).

**Weighted-sum aggregation** — The algorithm combining metric sub-scores (each × its fixed weight) into the final Performance score.
