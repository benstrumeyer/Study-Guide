---
title: "Lighthouse — Web Quality Auditing: Dictionary"
tags: [lighthouse, web-performance, core-web-vitals, study-guide]
created: 2026-06-13
---

# Lighthouse — Web Quality Auditing: Dictionary

Exhaustive, alphabetically sorted glossary of every term of art in Google Lighthouse and its surrounding ecosystem. Each entry is plain-English, 1–3 sentences, with brief examples where they add clarity. Numbers and thresholds are current as of June 2026; check official docs for any changes.

---

## A

**@lhci/cli**
The official npm package that exposes Lighthouse CI as a command-line tool. Install it globally (`npm install -g @lhci/cli`) or as a dev dependency, then invoke it with `lhci collect`, `lhci assert`, and `lhci upload`. It orchestrates the full CI pipeline — running Lighthouse, evaluating assertions, and optionally pushing results to an LHCI server or external storage.

**Accessibility audit**
One of Lighthouse's four scored categories (as of v12+). It runs a suite of automated checks — powered largely by the axe-core library — covering things like image alt text, ARIA roles, color contrast ratios, keyboard focus order, and form labels. Scores range 0–100; a score of 100 means all automated checks passed, but Lighthouse explicitly notes that automated testing catches only a subset of real accessibility issues.

**Applied throttling**
A throttling mode in which the browser's DevTools network and CPU shaping are actually engaged during the page load, so the network requests themselves are slowed in real time. Contrast with simulated throttling. Applied throttling is more realistic for complex pages that rely on streaming or time-sensitive network behavior, but it introduces more run-to-run variance because small OS and network jitter directly affects timing.

**Assertion**
In Lighthouse CI, a rule that specifies a minimum acceptable value for any Lighthouse metric, audit score, or category score. Assertions are declared in `lighthouserc.js|json|yaml` under the `assert.assertions` key and evaluated after `lhci collect`. Each assertion can be set to `warn` (logs a warning, exit 0) or `error` (fails the CI step, exit 1).

**Assertion preset**
A bundled set of assertion defaults shipped with LHCI. The most common is `lighthouse:recommended`, which turns on `warn`-level assertions for every Lighthouse audit. You can extend a preset and then override individual assertions to tighten or relax them for your project's needs.

**Audit**
A single, atomic check that Lighthouse runs against a URL. An audit has a title, a description, a result (pass/fail/not-applicable/informational), and optionally a numeric score and a list of failing items. Audits are grouped into categories (Performance, Accessibility, Best Practices, SEO) and, within Performance, further organized into metric sub-scores, Insights, and Diagnostics.

**Audit category**
A named collection of audits whose scores are combined into a single 0–100 category score displayed in the Lighthouse report. The four active categories in Lighthouse 12+ are Performance, Accessibility, Best Practices, and SEO. Each category has its own weighting scheme; within Performance, only the six metric audits contribute to the weighted score.

---

## B

**Best Practices audit**
A Lighthouse category that checks for security hygiene and modern web conventions — HTTPS usage, absence of deprecated APIs, valid JavaScript libraries without known vulnerabilities, correct use of `doctype`, absence of browser errors in the console, and similar housekeeping items. It is scored 0–100 as a simple ratio of passing checks. It does not influence the Performance score.

**budget.json**
A JSON file that defines resource-size and resource-count budgets for a page. When consumed by the Lighthouse CLI via `--budget-path=./budget.json`, Lighthouse adds budget-related audit items to the report that flag any resource type (scripts, images, fonts, etc.) that exceeds the specified size (in KiB) or count. It complements LHCI assertions but operates at the resource level rather than the metric level.

---

## C

**Chrome DevTools panel**
The built-in Lighthouse runner embedded in the Lighthouse tab of Chrome DevTools (accessed via F12 → "Lighthouse"). It runs Lighthouse against whatever page is currently loaded in the active tab, using the browser's real network connection and a user-configurable throttling mode. Results appear as an HTML report inline in DevTools and can be exported as JSON or HTML.

**Chrome UX Report (CrUX)**
Google's real-user measurement dataset, collected from opted-in Chrome users across the public web. CrUX stores aggregated field data for Core Web Vitals and other metrics at both the origin level and the URL level, updated roughly monthly on a 28-day rolling window. It is the source of the "Field Data" section in PageSpeed Insights and is also queryable directly via the CrUX API and BigQuery.

**CLS culprits insight** (also `cls-culprits-insight`)
An Insight audit introduced in Lighthouse 13 that consolidates several previously separate audits — layout-shifts, non-composited animations, and unsized images — into a single actionable entry. It identifies the specific DOM elements responsible for layout shifts and explains which shift events contributed most to the CLS score, making root-cause analysis faster.

**cls-culprits-insight**
See **CLS culprits insight**.

**Cold vs warm cache**
Lighthouse always runs pages in a cold-cache state by default: it clears browser storage, service-worker registrations, and cookies between runs so that every audit reflects a fresh first visit. A "warm cache" run (using `--disable-storage-reset`) allows service workers and cached assets to persist, measuring the repeat-visit experience. Most Lighthouse tooling defaults to cold cache because first-visit performance is the most impactful and comparable baseline.

**collect**
The first phase of the LHCI workflow, invoked as `lhci collect`. It spins up a Chrome instance (or connects to an existing one), runs Lighthouse against one or more URLs a configurable number of times (`numberOfRuns`), and writes the resulting JSON reports to a local `.lighthouseci/` directory for the subsequent `assert` and `upload` phases.

**Core Web Vitals (CWV)**
The subset of web performance metrics that Google has designated as its primary user-experience health signal, used as a ranking factor in Search. As of 2026, the three CWV metrics are Largest Contentful Paint (LCP), Cumulative Layout Shift (CLS), and Interaction to Next Paint (INP). Each has a "good," "needs improvement," and "poor" threshold; a URL "passes" CWV when at least 75% of its real-user sessions hit the "good" threshold on all three metrics.

**CPU throttling multiplier**
A numeric factor applied to slow down the CPU during a Lighthouse run, simulating a mid-range mobile device. In simulated throttling mode the multiplier is applied to the trace data mathematically after an unthrottled run; in DevTools/applied throttling mode the CPU is actually throttled during the load. The default Lighthouse mobile configuration uses a 4× CPU slowdown to approximate a typical mid-range Android phone (historically described as a Moto G4-class device).

**Cumulative Layout Shift (CLS)**
A Core Web Vital that measures the total amount of unexpected visual movement of page content during the entire lifespan of the page load. It is expressed as a unitless score: the product of the fraction of the viewport that shifted and the distance fraction it moved, summed across all layout-shift events that are not caused by user interaction. A CLS of 0.1 or less is "good"; above 0.25 is "poor." Common causes include images without explicit dimensions, late-loading ads or embeds, and dynamically injected content.

---

## D

**Diagnostics**
A section of the Lighthouse Performance report that contains non-scored informational audits — things like total byte weight, DOM size, server response time, and main-thread task durations. Diagnostics do not directly affect the Performance score but provide actionable context for understanding why metric scores are low.

---

## E

**Estimated savings**
A label Lighthouse attaches to opportunity audits (e.g., "Eliminate render-blocking resources," "Properly size images") to show approximately how many seconds or kilobytes could be saved if the recommendation were implemented. These are rough estimates derived from the simulated load model and should be treated as directional guidance rather than precise predictions.

---

## F

**Field data**
Performance data collected from real users in the browser as pages are loaded on real devices and networks, as opposed to synthetic lab measurements. In the Lighthouse ecosystem, field data comes from the Chrome UX Report (CrUX). Field data reflects actual user diversity — varying devices, network conditions, geographies — and is what Google Search uses for its CWV ranking signal.

**First Contentful Paint (FCP)**
A performance metric that measures the time from page navigation start until the browser renders the first piece of DOM content (text, image, canvas, SVG, etc.). It marks the first visual feedback to the user that the page is loading. In the Lighthouse Performance score (v12+), FCP carries a 10% weight. A "good" FCP is 1.8 seconds or under (check current docs for exact thresholds).

**First Input Delay (FID)** *(deprecated)*
A former Core Web Vital that measured the time from a user's first interaction (click, tap, key press) to the moment the browser could begin processing the event handler. FID was retired as a Core Web Vital in March 2024 and replaced by Interaction to Next Paint (INP), which measures all interactions throughout the page's lifetime rather than only the first. FID is no longer included in Lighthouse scoring.

**First Meaningful Paint** *(removed)*
A legacy Lighthouse metric that attempted to measure when the primary content of a page was visible. It was notoriously difficult to define reliably across sites and was removed in Lighthouse 13 as part of the audit overhaul.

**Form factor (mobile / desktop)**
The device profile Lighthouse uses when emulating the user agent and viewport for a test run. "Mobile" uses a narrow viewport (360 × 800 px by default), a 4× CPU slowdown, and slower network throttling. "Desktop" uses a full-width viewport, minimal CPU throttling, and faster network settings. The Lighthouse CLI defaults to mobile; PSI runs both and displays both sets of scores.

---

## G

**Good / needs improvement / poor**
The three rating bands used by Google for Core Web Vitals and Lighthouse metric scores. For CWV, thresholds are defined per metric (e.g., LCP ≤ 2.5 s is "good," > 4 s is "poor"). For the Lighthouse Performance category score, 90–100 is green (good), 50–89 is orange (needs improvement), and 0–49 is red (poor). The same three-band color scheme appears throughout the Lighthouse report UI.

---

## I

**Insight** (audit grouping)
A higher-level audit unit introduced in Lighthouse 12–13 that groups multiple related low-level audits into a single, user-facing finding with a clear explanation and fix guidance. Examples include `interaction-to-next-paint-insight` and `cls-culprits-insight`. Insights replaced many of the older scattered "opportunity" audits to reduce report noise.

**Interaction to Next Paint (INP)**
A Core Web Vital (official since March 2024) that measures the latency of the slowest interaction — click, tap, or keyboard input — across the entire page visit, expressed in milliseconds. Unlike FID, which measured only the first interaction's delay, INP captures the worst interaction throughout the session, making it a more comprehensive measure of runtime responsiveness. A "good" INP is 200 ms or under; above 500 ms is "poor."

**interaction-to-next-paint-insight**
An Insight audit in Lighthouse 12+ that surfaces the specific JavaScript tasks, event handlers, or rendering work responsible for slow INP. It replaces several older, scattered long-task and event-handler audits and gives a consolidated view of what to optimize to improve INP.

---

## L

**Lab data**
Performance measurements captured in a controlled, synthetic environment — a headless or automated Chrome instance with fixed network and CPU throttling settings. Lab data is reproducible and useful for CI regression detection, but it may not match real-user field data because it simulates a single device/network combination. Lighthouse is fundamentally a lab data tool.

**Largest Contentful Paint (LCP)**
A Core Web Vital and the most heavily weighted Lighthouse Performance metric (25% weight in v12+). It measures the render time of the largest image or text block visible in the viewport, from the start of page load. A "good" LCP is 2.5 seconds or under; above 4 seconds is "poor." Common causes of poor LCP include slow server response, render-blocking resources, slow resource load times, and client-side rendering delays.

**LHCI GitHub Action**
An official GitHub Actions workflow step (`treosh/lighthouse-ci-action` or the official `@lhci/cli` GitHub Action) that runs Lighthouse CI as part of a pull-request check. It typically runs `lhci collect`, `lhci assert`, and optionally `lhci upload`, surfacing performance regressions as PR status checks before code merges.

**LHCI server**
An optional, self-hosted web application that stores and visualizes Lighthouse CI run history over time. Teams upload reports to it via `lhci upload --target=lhci --serverBaseUrl=…`. The server provides a dashboard for comparing builds, spotting regressions, and sharing performance history across team members. It is distinct from the `@lhci/cli` package itself.

**lighthouserc config**
The configuration file consumed by the `lhci` CLI, typically named `lighthouserc.js`, `lighthouserc.json`, or `lighthouserc.yaml` and placed at the project root. It has four top-level sections: `ci.collect` (what URLs to audit, how many runs), `ci.assert` (assertion rules), `ci.upload` (where to send results), and `ci.server` (LHCI server settings). Settings can also be provided via `LHCI_`-prefixed environment variables.

**Lighthouse**
An open-source, automated web-quality auditing tool built by Google. Given a URL, it runs a set of audits in a controlled Chrome browser session and produces a scored report covering Performance, Accessibility, Best Practices, and SEO. Lighthouse is available as a Chrome DevTools panel, a CLI (`lighthouse` npm package), a Node module, and as the engine behind PageSpeed Insights.

**Lighthouse CI (LHCI)**
The continuous-integration companion to Lighthouse, implemented in the `@lhci/cli` npm package. It adds the `collect → assert → upload` pipeline that lets teams enforce performance budgets and catch regressions on every pull request or deployment. LHCI is distinct from Lighthouse itself — it orchestrates repeated Lighthouse runs and applies configurable pass/fail rules.

**Lighthouse trace**
The raw Chrome DevTools Protocol (CDP) performance trace that Lighthouse records during a page load. The trace captures every browser event (network requests, paint events, JavaScript tasks, layout, etc.) at millisecond granularity. Lighthouse derives metric values from the trace; engineers can open the same trace in the Chrome DevTools Performance panel for deeper inspection.

**log-normal scoring curve**
The mathematical function Lighthouse uses to convert a raw metric value (in milliseconds, score units, etc.) into a 0–100 sub-score for that metric. The curve is shaped using two control points derived from HTTP Archive data: roughly the 25th percentile of real-world sites maps to a score of 50, and approximately the 8th percentile maps to a score of 90. The relationship is approximately linear between scores of ~50 and ~92, with diminishing returns at the high end.

---

## M

**maxNumericValue**
An assertion property in LHCI that sets the maximum allowed raw numeric value for a metric or audit (e.g., `"lcp": [{"maxNumericValue": 2500}]` to enforce an LCP under 2.5 s). Exceeding it triggers the assertion at the configured `warn` or `error` level.

**Median of N runs**
The LHCI `collect` strategy of running Lighthouse multiple times per URL (controlled by `numberOfRuns`) and taking the median result to reduce run-to-run variance. Because Lighthouse scores can vary between runs due to CPU jitter, timing noise, and simulated-throttling differences, the median of 3 or 5 runs is more stable than a single run.

**Metric sub-score**
The per-metric 0–100 score computed via the log-normal curve for each of the five scored Performance metrics (FCP, Speed Index, LCP, TBT, CLS). Each sub-score is multiplied by the metric's weight and summed to produce the overall Performance category score.

**minScore**
An assertion property in LHCI that sets the minimum acceptable score (0–1 scale) for a category or audit. For example, `"categories:performance": [{"minScore": 0.9}]` fails the build if the Performance score drops below 90.

---

## N

**Network throttling**
The simulation or enforcement of a slower network connection during a Lighthouse run, to approximate a mobile user on a cellular network rather than the fast connection of a CI server. In simulated throttling (the default), network timing is adjusted post-hoc from the trace. In applied (DevTools) throttling, Chrome's network layer actually delays packets. The default Lighthouse mobile profile targets a "slow 4G" equivalent (approximately 150 ms TCP RTT, ~1.6 Mbps throughput).

**numberOfRuns**
The LHCI `collect` configuration field specifying how many times Lighthouse should audit each URL before taking the median. Higher values (e.g., 5) reduce variance but increase CI time. The default is typically 3.

---

## O

**Origin-level vs URL-level data**
CrUX (and by extension PSI) can report field data either for a single URL or aggregated across an entire origin (all pages under `https://example.com`). Origin-level data has a larger sample and is available for more sites, but it averages across all page types. URL-level data is more precise but may be unavailable if a specific URL has insufficient traffic. PSI falls back from URL-level to origin-level automatically when URL data is sparse.

---

## P

**PageSpeed Insights (PSI)**
Google's public web tool (`pagespeed.web.dev`) and REST API that combines Lighthouse lab data with CrUX field data for a given URL. PSI runs Lighthouse for both mobile and desktop form factors and displays CrUX field data for Core Web Vitals alongside the synthetic scores. As of October 2025, PSI is powered by Lighthouse 13. The CrUX field data in PSI covers the trailing 28-day rolling window at the 75th percentile.

**Performance budget**
A set of constraints — on metric values, resource sizes, or resource counts — that a page must stay within to be considered production-ready. Lighthouse supports performance budgets via `budget.json` (resource budgets) and via LHCI assertions (metric budgets). Exceeding a budget in CI acts as a regression gate that blocks a deploy or PR merge.

**Performance panel**
The Chrome DevTools "Performance" tab, separate from the Lighthouse tab. It records a detailed flame-chart trace of JavaScript, rendering, and network activity. Lighthouse's own trace can be loaded into the Performance panel (via "View Trace" in the Lighthouse report) for deeper investigation of long tasks and rendering bottlenecks.

**Performance score**
The single 0–100 number produced for the Lighthouse Performance category. It is a weighted sum of five metric sub-scores: FCP (10%), Speed Index (10%), LCP (25%), Total Blocking Time (30%), and CLS (25%). Each sub-score is derived from the metric's raw value via a log-normal curve. A score of 90–100 is "good" (green), 50–89 is "needs improvement" (orange), and 0–49 is "poor" (red).

**PWA category** *(retired)*
A former fifth Lighthouse category that checked for Progressive Web App requirements — HTTPS, a service worker, a Web App Manifest, offline capability, and similar criteria. It was removed in Lighthouse 12 (May 2024) as part of Chrome's updated PWA installability criteria. Teams that need PWA auditing should consult the current Chrome PWA documentation and tooling directly.

---

## R

**Regression gate**
A CI enforcement mechanism in which a failing LHCI assertion (or budget violation) causes the CI pipeline to exit with a non-zero code, blocking a pull request or deployment from proceeding. The intent is to prevent performance regressions from shipping to production unnoticed.

**Render-blocking resources**
Scripts or stylesheets that must be downloaded and processed before the browser can render any content, delaying FCP and LCP. Lighthouse flags these in a "Eliminate render-blocking resources" opportunity audit, estimating the potential time savings if they were deferred, async-loaded, or inlined. Common culprits are `<link rel="stylesheet">` in `<head>` and synchronous `<script>` tags.

**Resource size/count budget**
A `budget.json` budget type that limits either the total byte size (in KiB) or the number of requests for a resource category (scripts, images, fonts, third-party, etc.) on a page. Lighthouse surface these violations as informational audit items rather than failing CI directly — enforcement requires pairing budget.json with LHCI or a custom assertion.

**RUM (Real User Monitoring)**
The practice of instrumenting a production site to collect performance metrics from actual user sessions, typically via JavaScript APIs like `PerformanceObserver`. RUM data is field data — it reflects real device/network diversity. Tools like the Chrome UX Report represent aggregated RUM at scale. Lighthouse is a lab tool and complements but does not replace RUM.

**Run-to-run variance**
The natural variation in Lighthouse scores between repeated runs of the same URL, caused by CPU scheduling jitter, garbage collection pauses, network timing noise, and differences in how simulated throttling approximates real conditions. Variance is reduced by taking the median of multiple runs (`numberOfRuns: 3` or `5`) rather than relying on a single measurement.

---

## S

**SEO audit**
A Lighthouse category that checks whether a page is configured for search-engine discoverability — presence of a meta description, valid `robots.txt`, canonical links, legible font sizes on mobile, crawlability, and structured data validity. Like Accessibility, it is scored 0–100 as a ratio of passing checks. A perfect SEO Lighthouse score does not guarantee strong search rankings; it checks a defined checklist, not Google's full ranking algorithm.

**Simulated throttling**
The default Lighthouse throttling mode. Lighthouse runs the page load without any actual network or CPU constraints, capturing a full unthrottled trace. It then applies a mathematical model to that trace — adjusting timing based on the target device's CPU multiplier and network parameters — to estimate what the load would have looked like under throttled conditions. This approach is fast and deterministic (low variance) but less accurate for pages with complex streaming or adaptive behavior.

**Speed Index**
A Lighthouse metric that measures how quickly the visible page content is visually populated during page load, expressed in milliseconds. It is computed from a filmstrip of screenshots by measuring the "visual completeness" at each frame. In the Lighthouse Performance score (v12+), Speed Index carries a 10% weight. A lower Speed Index means the page renders content progressively rather than all at once at the end of load.

---

## T

**Time to First Byte (TTFB)**
The time from a browser initiating a network request to receiving the first byte of the server's response. While not directly a scored Lighthouse metric (it does not contribute to the weighted Performance score), TTFB is surfaced as a diagnostic ("Server response times are low (TTFB)") and is a leading indicator for LCP because slow server response delays all downstream content loading.

**Time to Interactive (TTI)**
A Lighthouse metric that estimates when the main thread is quiet enough for the page to reliably respond to user input — specifically, when there is a five-second window with no long tasks (> 50 ms) after FCP and the network is mostly idle. TTI was formerly a scored metric but was dropped from the Performance score weighting in Lighthouse 10 (it carries 0% weight as of v12+), though it may still appear in report output as an informational metric. TBT is now the primary proxy for interactivity.

**Total Blocking Time (TBT)**
The scored Lighthouse metric (30% weight — the largest single weight in v12+) that measures the total duration of all "blocking portions" of long tasks on the main thread between FCP and TTI. A long task is any main-thread task exceeding 50 ms; the blocking portion is the time beyond 50 ms. TBT is Lighthouse's lab-data proxy for INP (which only exists in field data). Reducing JavaScript execution time, splitting long tasks, and deferring non-critical scripts all reduce TBT.

**75th percentile**
The CrUX aggregation threshold Google uses to evaluate whether a URL or origin "passes" a Core Web Vital. Rather than requiring all users to have a good experience, Google defines "good" as the 75th percentile of real-user sessions being at or below the "good" threshold. This means 75% of visits must be "good" for the metric to pass.

**28-day rolling window**
The time range over which CrUX aggregates real-user field data. Each CrUX dataset update includes data from the trailing 28 days, not a fixed calendar month. The dataset is refreshed roughly monthly. This means CrUX reflects recent trends but lags real-time changes by up to a month.

---

## U

**upload**
The third phase of the LHCI workflow, invoked as `lhci upload`. It sends the collected Lighthouse JSON reports to a storage target: the LHCI server, Google Cloud Storage, or a file system path. Uploading enables historical comparison and team visibility beyond local CI logs.

---

## W

**warn vs error level**
The two severity levels available for LHCI assertions. `warn` causes `lhci assert` to print a warning message but exit with code 0, so the CI step does not fail. `error` causes `lhci assert` to exit with code 1, failing the CI step and (if configured) blocking the pull request. Teams typically start with `warn` on new assertions and promote to `error` once baselines are established.

**Weighted sum scoring**
The algorithm Lighthouse uses to combine metric sub-scores into the single Performance category score. Each of the five scored metrics has a fixed weight (TBT 30%, LCP 25%, CLS 25%, FCP 10%, Speed Index 10%); Lighthouse multiplies each metric's 0–100 sub-score by its weight, sums the products, and reports the result as the Performance score (0–100, rounded). The weights reflect the relative impact of each metric on perceived user experience, as calibrated against HTTP Archive data and user research.

---

## Appendix: Metric Weights at a Glance (Lighthouse 12+)

| Metric | Weight |
|---|---|
| Total Blocking Time (TBT) | 30% |
| Largest Contentful Paint (LCP) | 25% |
| Cumulative Layout Shift (CLS) | 25% |
| First Contentful Paint (FCP) | 10% |
| Speed Index | 10% |

> Weights may change across major Lighthouse versions. Always verify at [developer.chrome.com/docs/lighthouse/performance/performance-scoring](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring) or the [scoring calculator](https://googlechrome.github.io/lighthouse/scorecalc/).

---

## Appendix: Core Web Vitals Thresholds (as of June 2026)

| Metric | Good | Needs Improvement | Poor |
|---|---|---|---|
| LCP | ≤ 2.5 s | 2.5–4.0 s | > 4.0 s |
| INP | ≤ 200 ms | 200–500 ms | > 500 ms |
| CLS | ≤ 0.1 | 0.1–0.25 | > 0.25 |

> Evaluated at the 75th percentile of real-user sessions. Thresholds unchanged as of June 2026; check [web.dev/vitals](https://web.dev/vitals) for updates.

---

*Sources used in writing this dictionary:*
- [Lighthouse performance scoring — Chrome for Developers](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring)
- [What's new in Lighthouse 13 — Chrome for Developers](https://developer.chrome.com/blog/lighthouse-13-0)
- [Lighthouse is moving to performance insight audits — Chrome for Developers](https://developer.chrome.com/blog/moving-lighthouse-to-insights)
- [LHCI configuration docs — GoogleChrome/lighthouse-ci](https://googlechrome.github.io/lighthouse-ci/docs/configuration.html)
- [Core Web Vitals — web.dev/vitals](https://web.dev/vitals)
- [CrUX on PageSpeed Insights — Chrome for Developers](https://developer.chrome.com/docs/crux/guides/pagespeed-insights)
- [Simulated throttling — DebugBear](https://www.debugbear.com/blog/simulated-throttling)
- [Lighthouse throttling docs — GoogleChrome/lighthouse](https://github.com/GoogleChrome/lighthouse/blob/main/docs/throttling.md)
