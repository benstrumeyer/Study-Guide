---
title: "Lighthouse — Web Quality Auditing: CONCEPTS Ladder"
tags: [lighthouse, web-performance, core-web-vitals, study-guide, concepts]
---

# Lighthouse — Web Quality Auditing: CONCEPTS Ladder

Lighthouse is Google's open-source automated tool for measuring and improving the quality of web pages. It produces audits across Performance, Accessibility, Best Practices, and SEO — and the results feed directly into how engineers prioritize work, how CI pipelines gate deploys, and how product teams track real-user outcomes. This ladder takes you from "I've never opened the panel" to "I can design and defend a quality program for an engineering org." Each rung names its concept cluster, explains the core ideas in 2–4 sentences, and ends with a hands-on handle that makes the concept stick.

---

## Rung 1 — [Beginner] Running Your First Audit

**Cluster: What Lighthouse is and is not; the four current categories; three ways to run it; anatomy of a report; form factor choice.**

Lighthouse audits a single URL and scores it across four categories: Performance, Accessibility, Best Practices, and SEO. The PWA category was retired in v12 (released April 22, 2024) after Chrome updated its installability criteria, so any documentation or tutorial that still shows five tabs is out of date. You can run an audit three ways: the Chrome DevTools **Lighthouse panel** (F12 → Lighthouse tab), the **CLI** via `npx lighthouse <url> --view` (no global install needed), and **PageSpeed Insights** (PSI) at pagespeed.web.dev, which is Google's hosted wrapper. Each run produces a report whose anatomy is: category score circles at the top, a metrics strip showing the six performance sub-values, an Insights/Diagnostics section with grouped findings, and a Passed Audits accordion at the bottom — and every run lets you choose mobile (the default, with CPU and network throttling applied) or desktop (lighter throttling, wider viewport).

**Handle:** Audit one real public page all three ways — DevTools, `npx lighthouse <url> --view`, and PSI — then write a paragraph explaining why the same URL produced three slightly different scores (hint: throttling presets, Chrome version, and whether the page is behind auth all play a role).

---

## Rung 2 — [Beginner] Scores as Distributions, Not Grades

**Cluster: 0–100 scoring and color bands; log-normal curve calibration; weighted-sum aggregation; why two high scores can be equivalent; metric vs diagnostic.**

Each category score is 0–100, color-coded red (0–49), orange (50–89), and green (90–100) — but these are not letter grades. For the Performance category specifically, each metric's raw millisecond value is mapped through a log-normal curve calibrated against real-site data from the HTTP Archive: the curve is tuned so that the 25th-percentile HTTPArchive value maps to a sub-score of 50, and the 8th-percentile value maps to roughly 90. That means the relationship between raw time and sub-score is roughly linear in the middle of the range but flattens sharply near the top — shaving 200 ms from an already-fast LCP barely moves the needle, while the same 200 ms saved on a slow site can jump a score by many points. Audits in the report that show a numeric value and contribute to the score are called **metric audits**; findings that surface useful information but do not affect the score are called **diagnostics** (or, in v12+, grouped under **Insights**).

**Handle:** Open a real Lighthouse JSON report, find the raw millisecond value for one metric (e.g. LCP), look up its log-normal curve parameters from the [scoring calculator](https://googlechrome.github.io/lighthouse/scorecalc/), hand-trace the conversion to a 0–1 sub-score, then write one paragraph explaining why a 200 ms improvement at that value produced less score movement than you expected.

---

## Rung 3 — [Novice] The Performance Weighting Model

**Cluster: Five metrics and their weights; why TBT and LCP dominate; the scoring calculator as a what-if tool; identifying the drag metric; weight × sub-score optimization.**

As of Lighthouse v12 (the current major line as of mid-2025), the five Performance metrics and their weights are: **Total Blocking Time (TBT) 30%, Largest Contentful Paint (LCP) 25%, Cumulative Layout Shift (CLS) 25%, First Contentful Paint (FCP) 10%, Speed Index (SI) 10%** — confirm exact figures against the [current scoring docs](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring) before acting on them, as weights have shifted between major versions and may shift again. TBT and LCP together account for 55% of the score, making them the dominant levers; a poor sub-score on either costs more than a perfect sub-score on FCP or SI can recover. The [Lighthouse Scoring Calculator](https://googlechrome.github.io/lighthouse/scorecalc/) lets you plug in hypothetical metric values and watch the overall score move in real time, which is the fastest way to find which single metric improvement is worth the most points on a given page. The general optimization principle: rank metrics by `(1 − current_sub_score) × weight`; whichever product is largest is the metric where improvement buys the most score.

**Handle:** Load a target site's Lighthouse report into the scoring calculator, then write a ranked list of which two metrics — if improved to "good" — would buy the most score points, with the arithmetic shown.

---

## Rung 4 — [Novice] Core Web Vitals and the Full Metric Set

**Cluster: What each metric measures and its root causes; lab-only vs field-eligible; CWV thresholds; TBT as a lab proxy for INP; CWV as a subset of Lighthouse.**

Lighthouse reports six performance metrics, three of which overlap with Google's **Core Web Vitals (CWV)** program. LCP (Largest Contentful Paint) measures when the largest image or text block in the viewport finishes rendering — caused most often by slow server response, render-blocking resources, or unoptimized images. CLS (Cumulative Layout Shift) measures unexpected visual movement during load — caused by images without explicit dimensions, late-injected content, or web fonts swapping. INP (Interaction to Next Paint, which replaced FID in March 2024) measures the latency of the worst discrete interaction on the page — caused by long JavaScript tasks on the main thread. In Lighthouse, INP does not appear directly; instead, **TBT (Total Blocking Time)** serves as its lab proxy, measuring the total time the main thread was blocked beyond 50 ms between FCP and TTI. FCP (First Contentful Paint) and Speed Index round out the lab set but are not part of CWV. The published CWV thresholds (verify against [web.dev/vitals](https://web.dev/vitals) before use): LCP good ≤ 2.5 s / poor > 4.0 s; INP good ≤ 200 ms / poor > 500 ms; CLS good ≤ 0.1 / poor > 0.25. These thresholds apply to the 75th percentile of real-user field data, not lab results.

**Handle:** Produce a one-page reference table mapping each of the six Lighthouse metrics to: (a) what it measures, (b) its current good/poor thresholds (from current docs — note that lab-only metrics like TBT and Speed Index do not have CWV thresholds), (c) the top two root causes, and (d) whether it appears in lab data, field data, or both.

---

## Rung 5 — [Intermediate] Lab vs Field — The CrUX Divergence

**Cluster: Lab vs field data definitions; why a green lab score can coexist with failing CWV; what the lab can't see; where each surfaces; origin vs URL-level CrUX.**

A **lab run** is a single synthetic request from a controlled environment — one device emulation, one network throttle, a cold cache, no user interaction. **Field data** comes from real Chrome users, aggregated by the Chrome UX Report (CrUX) into a rolling 28-day window at the 75th percentile. A page can score green in Lighthouse and still fail CWV in CrUX because the lab cannot observe device diversity (mid-tier Android phones common in real populations are slower than emulation implies), variable network conditions, warm-cache return visits, or interaction patterns that trigger INP. PSI shows both lab and field data side by side on the same page — the CLI and DevTools panel are lab-only. CrUX data is available at two granularities: **origin-level** (aggregated across all pages on a domain, more likely to have sufficient data) and **URL-level** (per-page, only available when a URL has enough Chrome traffic to clear the statistical eligibility threshold — the exact minimum is not publicly documented; check the [CrUX methodology docs](https://developer.chrome.com/docs/crux/methodology) for current guidance).

**Handle:** Pick a moderately trafficked site, pull its CrUX field CWV via PSI or the [CrUX dashboard](https://lookerstudio.google.com/c/reporting/55bc8fad-44c2-4280-aa0b-5f3f0cd3d2d7), run a fresh lab audit, then write a diagnosis of the single biggest lab-vs-field gap and its most likely cause (e.g. a real-user INP problem invisible to TBT because it requires actual interaction).

---

## Rung 6 — [Intermediate] Throttling, Variance, and Reproducibility

**Cluster: Simulated vs applied (DevTools) vs no throttling; CPU and network multipliers; sources of run-to-run variance; median of N runs; warm vs cold cache; CI amplification.**

Lighthouse's default throttling mode is **simulated**: it performs an unthrottled collection pass, then uses a network simulation model (called Lantern) and a CPU slowdown multiplier to project what the metrics would have been on a slower device — currently a 4× CPU slowdown and a slow-4G network profile for the mobile preset. This is fast and produces lower variance than applying throttling directly, but it is a model, not a measurement. **Applied (DevTools) throttling** actually slows the connection at request level during the run, which is more intuitive but introduces more variance because real network timing is noisier. Sources of run-to-run variance include server response jitter, third-party script timing, JavaScript non-determinism, and CPU contention on the host machine — all of which are amplified on shared CI runners. The standard mitigation is to run **3–5 times and take the median**; outliers from a single unlucky run are discarded automatically. Warm cache (page visited before) vs cold cache (storage cleared) also shifts metrics, particularly FCP and LCP, so consistency requires explicitly controlling this state.

**Handle:** Run the same URL 5 times under simulated throttling (the default), record each LCP, compute the median and the range, then run once under applied (`--throttling-method=devtools`) and write up which method is more reproducible run-to-run and why simulated throttling is the default despite being a model.

---

## Rung 7 — [Advanced] Reading Insights and Diagnostics

**Cluster: The v12.7/v13 Insights migration; Insights vs Diagnostics sections; estimated savings as upper-bound models; mapping an insight to a specific resource or element; using the trace to confirm.**

In 2025, Lighthouse reorganized its findings from flat audit lists into grouped **Insights**: root-cause clusters that consolidate previously separate audits into one actionable unit. Key Insights introduced or renamed include `lcp-discovery-insight` and `lcp-phases-insight` (LCP root-cause breakdown), `cls-culprits-insight` (consolidates layout-shifts, unsized-images, and non-composited-animations), `interaction-to-next-paint-insight` (INP root causes), `document-latency-insight` (redirects + TTFB + compression), `image-delivery-insight` (format, sizing, efficiency), and `third-parties-insight`. The new format became the default in **Lighthouse 12.7 (June 2025)**; the old audit structure was removed in **Lighthouse 13 (October 2025)**. The **Diagnostics** section remains and surfaces findings that don't map neatly to a single metric. Critically, estimated savings in Insights are **upper-bound model outputs**, not guarantees — they assume best-case conditions and should be treated as triage signal, not precise predictions. To validate an insight before investing engineering time, open the DevTools **Performance panel**, record a trace, and find the specific LCP element, layout-shift source, or long task that Lighthouse flagged.

**Handle:** Take a failing report in Lighthouse 12.7+, identify the top Insight by estimated savings, trace it to the specific resource or element using the Performance panel trace, then write a before/after hypothesis stating: the root cause, the fix, the metric that should move, and the expected magnitude — with "estimated savings" treated as an upper bound, not a promise.

---

## Rung 8 — [Advanced] Scripting Lighthouse in CI with LHCI

**Cluster: The `@lhci/cli` lifecycle; lighthouserc config; numberOfRuns and median aggregation; running against a build or server; GitHub Action integration; storage options; reports as artifacts without failing the build.**

`@lhci/cli` wraps Lighthouse into a three-phase CI lifecycle: **collect** (run Lighthouse N times against a URL or static build), **assert** (check results against configured thresholds), and **upload** (push reports to temporary public storage or a self-hosted LHCI server for historical trending). Configuration lives in `lighthouserc.js` or `lighthouserc.json` at the repo root; the key setting is `numberOfRuns` (typically 3–5) which lets LHCI automatically take the median across runs, smoothing out CI variance. You can collect against a static build directory (LHCI spins up a local server) or a running server URL. The GitHub Action approach is straightforward — install `@lhci/cli`, run `lhci autorun`, upload the `.lighthouseci/` directory as an artifact, and optionally post a PR status via the LHCI GitHub App. **Temporary public storage** (`--upload.target=temporary-public-storage`) is zero-config but reports expire quickly and are publicly accessible; a **self-hosted LHCI server** is required for durable historical trend data. A practical early configuration posts reports and a status check but does not yet fail the build — you gather baseline data for several weeks before tightening thresholds to gates.

**Handle:** Wire `@lhci/cli` into a real repo's CI so every PR runs at least 3 audits, uploads the report as an artifact, and posts a GitHub status check — then capture two consecutive PR runs to demonstrate the median is stable enough to trend on.

---

## Rung 9 — [Expert] Budgets and Assertions as Gates

**Cluster: budget.json (resource size/count) vs LHCI assertions (metric scores, numeric values); assertion presets; warn vs error levels; minScore / maxNumericValue / maxLength; realistic thresholds from baseline ± variance; per-page assertions; failing CI defensibly.**

Lighthouse supports two complementary budget mechanisms. **Resource budgets** (`budget.json`) set limits on the size (in KB) or count of network requests by resource type — they gate on what ships over the wire. **LHCI assertions** are more powerful: they let you assert on any audit result using `minScore` (0–1 float), `maxNumericValue` (bytes, milliseconds — note units vary by audit; check current docs before assuming), or `maxLength` (for array-type audits), at either `warn` (non-blocking) or `error` (build-failing) severity. Preset configurations like `lighthouse:recommended` give you a starting baseline, and `lighthouse:no-pwa` is the appropriate preset post-v12 since the PWA category no longer exists. The most common mistake is setting arbitrary thresholds (e.g. score ≥ 90) without grounding them in your actual measured baseline and run variance — this produces either false failures or gates that never catch real regressions. The right approach: measure your current median and spread across N runs, set the error threshold at `median − (2 × typical_spread)`, so only genuine regressions trigger failure. Per-page configurations are critical for sites with distinct route types (e.g. a homepage vs a product page vs a checkout flow) because their performance profiles differ enough to warrant separate budgets.

**Handle:** Define a `budget.json` plus an LHCI assertions config for one repo that would fail CI on a defensible regression — derive the threshold from an actual measured baseline, not a round number — then prove it by pushing a deliberately regressing commit (e.g. adding a large synchronous script) and watching CI go red.

---

## Rung 10 — [Master] A Quality Program That Ships

**Cluster: Closing the lab→field loop; prioritizing by impact × reach × effort; org-wide budgets and regression policy; third-party handling; multi-route auditing at scale; communicating quality to non-engineers; knowing Lighthouse's limits; version drift.**

A mature quality program treats lab gates and field monitoring as **two halves of a closed loop**: lab budgets in CI catch regressions before they ship; CrUX monitoring (via PSI, the CrUX BigQuery dataset, or a RUM tool) confirms whether the fix produced a real-user outcome. Prioritization should be driven by a formula, not gut feel — something like `weighted_score_impact × user_reach_of_route × (1 / effort_estimate)` — so engineering time flows to fixes that actually move the 75th-percentile CWV for real users, not just the lab number on a route few people visit. Third-party scripts are a recurring challenge: they appear in diagnostics but your team doesn't own them, so your regression policy needs an explicit carve-out (e.g. third-party audits assert at `warn`, not `error`) and a periodic review cadence rather than a blanket exemption. At scale, you'll need to audit across all meaningful route types — homepage, category page, product page, checkout — not just one URL; tools like Unlighthouse or custom LHCI `url` arrays make this tractable. When communicating to non-engineers, anchor on user outcomes ("75% of real visitors see the page's main content in under 2.5 seconds") not tool scores ("we got a 94"); scores are an internal diagnostic, not a business metric. Finally, know when Lighthouse is the wrong tool: for server-side performance, availability, or API latency you need server-side monitoring; for nuanced real-user interaction patterns you need a RUM solution (e.g. web-vitals.js + your analytics pipeline). And budget for periodic recalibration — Lighthouse scoring weights, metric definitions, and audit groupings shift between major versions, which can move scores without any change to your code.

**Handle:** Author a one-page web-quality program document for a team covering: (1) which LHCI assertions gate CI and how thresholds were derived, (2) which CrUX metrics define field success and at what p75 targets, (3) the fix-prioritization formula, (4) the regression and third-party exception policy, and (5) how lab gates and field monitoring are reconciled quarterly — written to be defensible to both an engineer reviewing a failing build and a PM asking why the score went down after a deploy.
