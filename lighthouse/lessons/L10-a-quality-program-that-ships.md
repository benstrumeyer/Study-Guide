# A Quality Program That Ships

> **A green score is not a goal**: a quality program gates on lab, judges success by field, and prioritizes by impact — not by audit count.

**Tier:** Master  ·  **Lesson handle:** Author a one-page web-quality program doc for a team: which budgets gate CI, which CrUX metrics define success, the fix-prioritization formula, the regression/exception policy, and how lab gates and field monitoring reconcile — defensible to both an engineer and a PM.

---

## Intuition

Imagine a hospital that measures patient health only inside its own building. The nurses track every patient's vitals perfectly while they are admitted. The discharge paperwork is immaculate. But the hospital has no outpatient follow-up, no readmission tracking, no community health data. Patients walk out the front door and nobody knows whether they recovered or collapsed on the way home.

That is a Lighthouse-only performance program. The lab scores are clean. CI is green. But the score is a measurement taken in a controlled room under artificial conditions — a mid-tier Android phone, a throttled 4G connection, an empty browser cache, a datacenter in one geography. The moment real users — on an iPhone 16 Pro over fast wifi in Tokyo, or on a four-year-old Galaxy on 3G in rural Brazil — actually load the page, your lab score stops being evidence of anything.

The inverse failure is equally common: teams that read CrUX data, see that p75 LCP is 3.8 s, feel bad about it, and have no mechanism for stopping the *next* regression from shipping. Field data tells you whether users are hurting. It does not tell you which commit hurt them, or which PR to block.

A quality program that ships wires both instruments together:

- **Lab (LHCI) is the gate**: it runs on every PR, blocks regressions before they reach production, and gives engineers a fast, actionable feedback loop.
- **Field (CrUX / RUM) is the scoreboard**: it tells you whether your interventions moved the needle for real users, and it is the only honest answer to the PM question "is our product fast?"

Everything else in this lesson — prioritization, exception policy, third-party budgets, multi-page auditing, communicating to stakeholders — is scaffolding around that central distinction.

---

## What's Actually Happening

### The lab–field reconciliation loop

Lighthouse runs in a controlled synthetic environment. Every variable that makes real performance hard to measure — device heterogeneity, network variance, geographic CDN spread, browser version diversity, ad and chat scripts that load differently per session — is held constant or simulated. That is its power for catching regressions. It is also why you cannot claim a lab number as a user-experience outcome.

The Chrome UX Report (CrUX) is the complementary instrument. It is an opt-in dataset aggregated from real Chrome sessions, reported at the 75th percentile over a rolling 28-day window. The three Core Web Vitals it tracks — Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS) — are the metrics Google uses for Search ranking signals. Their "good" thresholds are:

| Metric | Good | Needs improvement | Poor |
|---|---|---|---|
| LCP | ≤ 2.5 s | 2.5 – 4.0 s | > 4.0 s |
| INP | ≤ 200 ms | 200 – 500 ms | > 500 ms |
| CLS | ≤ 0.10 | 0.10 – 0.25 | > 0.25 |

As of the May 2026 CrUX release, approximately 55.9% of tracked origins pass all three Core Web Vitals. Individual metric pass rates were roughly 68.6% for LCP, 81.3% for CLS, and 86.6% for INP — confirming that LCP remains the most commonly failed metric at scale. (Always verify current figures at [developer.chrome.com/docs/crux](https://developer.chrome.com/docs/crux/release-notes) since the rolling window updates monthly.)

CrUX has a coverage requirement: a URL or origin must have enough traffic to appear in the dataset. Low-traffic pages, pages behind authentication, and newly launched routes may have no CrUX data at all. For those, lab is not a fallback — it is the only instrument you have, and you should say so clearly to stakeholders.

```mermaid
flowchart TD
    A["PR opened"] --> B["LHCI lab gate runs<br/>on sampled URLs"]
    B -->|"Gate fails"| C["Fix or file<br/>exception request"]
    C --> B
    B -->|"Gate passes"| D["Merge and deploy"]
    D --> E["CrUX field data accumulates<br/>over rolling 28-day window"]
    E --> F["Quarterly review: compare<br/>field delta to lab delta"]
    F -->|"Field didn't move"| G["Re-examine throttling calibration<br/>and sample URL representativeness"]
    G --> B
    F -->|"Field improved"| H["Confirm thresholds still<br/>reflect real baseline"]
    H --> B
```
*The closed loop: lab gates block regressions before merge; field data confirms whether the gates actually protect users.*

### The Lighthouse v12 scoring landscape

Lighthouse 12 (released April 2024, now shipping in PageSpeed Insights and LHCI 0.15.x) made two structural changes worth internalizing:

1. **PWA category removed.** The Progressive Web App category no longer exists. If your LHCI configuration asserts on it, it will fail or silently no-op depending on how you wrote the assertion. Remove those assertions.
2. **Performance metric weights (v12):** FCP 10%, Speed Index 10%, LCP 25%, Total Blocking Time 30%, CLS 25%. TTI is no longer scored. TBT remains the lab proxy for INP — it measures main-thread blocking, which is the root cause of slow interactions, but its relationship to real INP values is correlational, not causal. Verify current weights at [developer.chrome.com/docs/lighthouse/performance/performance-scoring](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring) before setting assertion thresholds, because weights shift between major versions and each shift moves scores non-linearly.

A version upgrade to Lighthouse itself can move your score by several points with no code change on your part. This is the "scoring-change-out-from-under-you" problem. The program-level defense: pin the Lighthouse version in your LHCI config (`--lighthouse-version` or a fixed package version in CI), and establish a deliberate upgrade window — a sprint where you bump the version, re-baseline all budgets, and communicate the score change to stakeholders as infrastructure rather than regression.

### Fix prioritization: the impact-weighted ROI formula

Every audit report gives you a list of "opportunities" with estimated savings. Resist the instinct to work top-to-bottom by estimated saving. The right prioritization formula asks three questions in sequence:

```
Priority = (Weighted score impact) × (User reach) × (1 / Effort)
```

**Weighted score impact** is a function of which metric improves and by how much. Because TBT and LCP together account for 55% of the performance score, an improvement that shaves 200 ms from TBT moves the score more than the same wall-clock saving on FCP (10%). Use the scoring calculator at [unlighthouse.dev/tools/lighthouse-score-calculator](https://unlighthouse.dev/tools/lighthouse-score-calculator) to model this before committing sprint capacity.

**User reach** is the fraction of real sessions that will benefit. A fix that helps only Chrome on desktop helps ~30–40% of your traffic on a typical site; a fix that helps all browsers on all devices helps 100%. A fix to a checkout page that only 2% of users reach is lower reach than a fix to the homepage. Source this from your analytics, not intuition.

**Effort** is estimated engineer-days to implement, review, and ship safely. "Remove unused CSS" sounds cheap until you discover 40,000 lines of a legacy CSS framework are entangled with 12 product teams. Adjust effort estimates upward for any change that touches shared infrastructure.

The formula is not meant to produce a precise decimal ranking — it is a forcing function for explicit reasoning. When two engineers disagree on what to do next, fill in the formula together. The conversation it generates is more valuable than the number.

### Third-party scripts and unownable code

Third-party scripts — analytics, chat widgets, A/B testing platforms, advertising SDKs, social embeds — are the most politically charged topic in any web quality program. They often account for 30–60% of total JavaScript bytes and can introduce layout shifts, long tasks, and render-blocking behavior that you cannot fix in your own codebase.

The honest policy has two parts:

**In your budget:** Track third-party payload separately. The `budget.json` format supports a `third-party` resource type for both size and count. LHCI assertions can gate on `resource-summary:third-party:size` and `resource-summary:third-party:count`. Set these budgets to reflect what you have negotiated — not aspirational minimums that will be ignored — and include a named exception list for scripts that are business-critical and contractually locked. The exception list must be reviewed on a schedule (quarterly is a reasonable default); scripts that were business-critical two years ago are often orphaned or redundant.

**In your field monitoring:** Use CrUX or a RUM tool that can partition by URL pattern to separate pages with heavy third-party load from pages without. If your marketing-team homepage has an INP of 450 ms because of an ad-bidding script that cannot be removed, document that separately from your product's INP, and report them separately to stakeholders. Combining them gives a misleading average that satisfies no one and guides no decision.

One practical technique: load third-party scripts using `async` or `defer`, or via a facade pattern (render a static placeholder until the user interacts). This shifts the impact from load-time metrics (LCP) toward interaction-time metrics (INP), which is usually a better tradeoff. Lighthouse's "Reduce third-party usage" diagnostic identifies the specific culprits and their main-thread cost.

### Auditing at scale: multi-page programs

LHCI audits the URLs listed in your `lighthouserc.js` `urls` array. For a small site, manually maintaining that list is fine. For a large site with hundreds of routes — e-commerce product pages, CMS-driven articles, user-generated content pages — it is not.

Two tools address this:

**Unlighthouse** ([unlighthouse.dev](https://unlighthouse.dev)) is an open-source CLI that crawls your sitemap or internal links and runs Lighthouse against every discovered URL in parallel. It surfaces aggregated results in a real-time dashboard and can be integrated into CI. For a large site audit (quarterly health check, pre-launch sweep), Unlighthouse is the right tool. For PR-level gating, it is usually too slow and too broad — you gate on representative sample URLs, not all URLs.

**Sampling strategy for CI gating:** Pick three to five representative URLs that cover the performance spectrum of your product: the critical-path landing page (highest traffic), one authenticated interior route (logged-in users), one content-heavy page (article or product detail), and one conversion page (checkout or sign-up). Gate CI on those. Run a full Unlighthouse sweep on a schedule (weekly or pre-release) to catch route-specific regressions outside the CI sample.

The risk of sampling is that a regression on an un-sampled route ships undetected. Mitigate this by monitoring CrUX at the URL level (not just origin level) for your highest-traffic pages, and by expanding your CI URL sample when a new route type is introduced.

### When Lighthouse is the wrong tool

Lighthouse measures a specific thing: the load-time and interaction-readiness of a page as experienced by a simulated client on first visit. It cannot measure:

- **Server-side performance**: database query time, API latency, cold-start behavior on serverless functions. Use APM tools (Datadog, New Relic, OpenTelemetry traces) for these.
- **Sustained interaction performance**: what happens after 30 minutes of use, memory growth, frame-rate degradation on scroll, WebGL rendering stalls. Use browser profiling tools and RUM for these.
- **Real device diversity**: Lighthouse simulates one device profile. A RUM tool that collects from actual user sessions captures iPhone SE, low-end Android, older Macs, high-latency connections. CrUX approximates this at aggregate level; a proprietary RUM tool gives you segmented breakdowns.
- **Business outcomes**: Lighthouse cannot tell you whether a 200 ms LCP improvement increased conversion rate. That requires an A/B test or a before/after analysis with business metrics. The performance → business outcome link is real — Google's research and case studies on web.dev document it — but it is an inference, not a direct Lighthouse output.

When someone asks "is our product fast?", the honest answer requires CrUX or RUM data, not a Lighthouse score. The score is evidence of process quality (you have a gating mechanism, regressions are caught), not evidence of user experience quality.

---

## The Workflow (Copy This)

This is a sequenced plan for standing up a quality program from scratch. Execute in order; each step produces an artifact the next step depends on.

**Step 1: Baseline your current state (Week 1)**

Run five LHCI median runs (from L9: never use a single run) against your representative URL sample. Record the p50 value for each metric and the numeric audit values for LCP, TBT, and CLS. Also pull your CrUX origin-level p75 for LCP, INP, and CLS from PageSpeed Insights or the CrUX API. You now have two baselines: lab and field. Document them in a shared location your team can reference.

**Step 2: Set CI budgets grounded in variance (Week 1)**

Apply the L9 variance rule: your assertion thresholds should be set at `(observed p50) + (2 × observed standard deviation)`. This makes a single noisy run non-fatal while making a true regression (a shift in the distribution) a build failure. For metrics where you are already failing the "good" threshold in field data, set the lab threshold at the level you need to reach in lab to have a reasonable chance of moving field data — typically the "good" boundary minus a margin of 15–20% to account for lab-to-field divergence.

**Step 3: Write the one-page quality program doc (Week 2)**

This is the lesson's deliverable. See "Produce the Artifact" below for the full template.

**Step 4: Instrument field monitoring (Week 2)**

Set up CrUX monitoring on a schedule. The simplest approach is a weekly script that calls the CrUX API and logs origin-level and URL-level p75 values to a spreadsheet or dashboard. Google Search Console's Core Web Vitals report gives the same data with a visual interface and groups failing URLs by issue type. For teams that need segment-level data (by device type, geography, or user cohort), evaluate a paid RUM tool — DataDog, New Relic Browser, SpeedCurve, or Calibre are common choices. Check current pricing directly with each vendor.

**Step 5: Define the regression policy and exception process (Week 2)**

A regression policy answers: when a CI gate fails, who decides whether to (a) fix it before merging, (b) merge with a temporary exception, or (c) update the budget? Write this down. A policy without a decision owner is decoration. A suggested starting policy:

- **Category A (metric exceeds threshold by < 1 SD):** Automatic warning, merge allowed, engineering lead notified, fix required within one sprint.
- **Category B (metric exceeds threshold by 1–3 SD):** Build fails. Engineer must either fix or open a budget exception request.
- **Budget exception request:** A short doc naming the metric, the regressing change, the business justification, the expected field impact, and the timeline for remediation. Approved by engineering lead + PM. Tracked in your issue tracker. Maximum 30-day expiry.
- **Category C (metric exceeds threshold by > 3 SD):** Build fails, merge blocked without exception. Requires VP-level sign-off.

The exception process is not a loophole — it is a paper trail. Every exception that expires without remediation is a data point for your quarterly review.

**Step 6: Establish the quarterly review cadence (Ongoing)**

Every quarter: review all open exceptions, check whether field CrUX data moved in the direction lab changes predicted, re-run Unlighthouse on the full site, and evaluate whether the Lighthouse version should be bumped. The version bump should be treated as a planned event (budget re-baselining takes a full day), not an ad-hoc dependency update.

---

## Produce the Artifact

Below is the one-page quality program template. Fill in the bracketed sections with your project's values. Keep it to one page — if it grows beyond that, you have a design document, not a program policy. The one-page constraint forces prioritization and makes it legible to non-engineers.

```markdown
# Web Quality Program — [Project Name]
*Last updated: [date] · Owner: [name/team] · Review cadence: quarterly*

---

## Lab Gate (CI — blocks merge)

**Tool:** LHCI [version] · **Runs per URL:** 5 (median evaluated)
**URLs sampled:**
- [URL 1 — critical path]
- [URL 2 — authenticated interior]
- [URL 3 — content/detail page]
- [URL 4 — conversion page]

**Thresholds (error = build fails):**

| Metric / Audit | Threshold | Unit |
|---|---|---|
| largest-contentful-paint | [value] | ms |
| total-blocking-time | [value] | ms |
| cumulative-layout-shift | [value] | score 0–1 |
| resource-summary:script:size | [value] | bytes |
| resource-summary:third-party:count | [value] | count |

**Third-party exceptions (exempt from count budget):**
- [Script name] — [business justification] — reviewed [date]

---

## Field Scoreboard (CrUX — defines success)

**Data source:** CrUX API · **Percentile:** p75 · **Window:** rolling 28-day

**Success thresholds (all must be "good" for program health):**

| Metric | Good threshold | Current p75 | Status |
|---|---|---|---|
| LCP | ≤ 2.5 s | [value] | 🟢 / 🟡 / 🔴 |
| INP | ≤ 200 ms | [value] | 🟢 / 🟡 / 🔴 |
| CLS | ≤ 0.10 | [value] | 🟢 / 🟡 / 🔴 |

**Note:** Pages without CrUX coverage (low traffic, authenticated routes): lab is the only signal. Reported separately.

---

## Fix Prioritization (current sprint)

Priority formula: **(Weighted score impact) × (User reach) × (1 / Effort)**

| Fix | Metric affected | Score impact | Reach | Effort (days) | Priority |
|---|---|---|---|---|---|
| [Fix 1] | LCP | High | 80% | 2 | [calc] |
| [Fix 2] | TBT | Medium | 100% | 1 | [calc] |
| [Fix 3] | CLS | Low | 30% | 3 | [calc] |

---

## Regression & Exception Policy

- **< 1 SD over threshold:** Warning. Merge allowed. Fix within 1 sprint.
- **1–3 SD over threshold:** Build fails. Fix or open exception request.
- **> 3 SD over threshold:** Build blocked. Requires [name/role] sign-off.

Exception requests must name: metric, change, justification, field impact estimate, remediation timeline (max 30 days). Tracked in [issue tracker link].

---

## Lab ↔ Field Reconciliation

*How we close the loop:*
- When lab gate fires: investigate root cause in trace before estimating field impact.
- When field p75 moves: trace back to which LHCI run window corresponds; check git log for likely cause.
- Quarterly: compare field delta to lab delta. If lab changes did not move field, re-examine throttling calibration and sample URL representativeness.

**Known divergences:**
- [Page X]: heavy third-party ad stack inflates field INP; lab cannot replicate. Reported separately.

---

## When We Use Other Tools

| Question | Tool |
|---|---|
| Are real users hurting? | CrUX / RUM |
| Which PR caused it? | LHCI (lab) |
| How are all routes doing? | Unlighthouse (quarterly) |
| Is the API slow? | APM / OpenTelemetry |
| Did the fix move conversion? | A/B test / analytics |
```

---

## Pitfalls

**Pitfall 1: Reporting the lab score as user experience**

The fix: Never say "our performance is 94" to a PM or executive. Say "our lab score is 94, which means our CI gate is healthy; our field LCP is 2.1 s at p75, which means 75% of real users load the main content in under 2.1 s." The lab score is a process metric. Field p75 is the user experience metric. Keep them in separate sentences.

**Pitfall 2: Setting thresholds at "good" boundaries from day one**

If your current LCP is 3.8 s and you set the CI threshold at 2.5 s, every PR fails immediately. Nothing ships. Engineers circumvent the gate. The fix: set thresholds at `current p50 + (2 × SD)` to catch regressions from your actual state, and use the fix-prioritization formula to make a roadmap toward the "good" boundary. A gate that is never red is useless; a gate that is always red is also useless.

**Pitfall 3: Gating on the overall performance score**

The overall score is a composite of five weighted metrics. A regression in TBT can be masked by an improvement in CLS, producing the same score despite a real user-facing regression. Gate on individual metric thresholds (`largest-contentful-paint`, `total-blocking-time`, `cumulative-layout-shift`), not on `categories:performance:score`. The composite score is for trending and communication, not gating.

**Pitfall 4: Ignoring the Lighthouse version as a variable**

A major Lighthouse version bump can shift scores by 5–10 points with no code change. If you treat this as a regression, you create panic and erode trust in the gate. The fix: pin the version, plan an upgrade window, re-baseline, communicate it explicitly as "infrastructure change, not regression." See L9 for the mechanics of pinning.

**Pitfall 5: Treating third-party script budgets as aspirational**

Setting a third-party byte budget that the marketing team's tag manager immediately violates, then quietly ignoring the failure, is worse than having no budget. It signals that the gate is negotiable. The fix: negotiate the budget *before* writing it, get PM buy-in on the limit, and enforce exceptions through the documented exception process — not through silently raising the threshold.

**Pitfall 6: Conflating CrUX origin-level and URL-level data**

A high-traffic homepage can pull the origin-level LCP into "good" territory while an equally important (but lower-traffic) checkout page is in "poor." The fix: monitor URL-level CrUX data for your top ten to twenty highest-traffic and highest-conversion URLs separately. If a URL falls below the CrUX traffic threshold and drops out of the dataset, escalate it to your lab sample.

**Pitfall 7: Forgetting that INP is not in Lighthouse's scored metrics**

Lighthouse scores TBT as a proxy for INP (main-thread blocking correlates with slow interactions), but TBT and INP are not the same thing. A page can have low TBT and high real-world INP if the interaction overhead comes from JavaScript execution triggered after load (React re-renders, complex event handlers, synchronous XHR on click). Gate on TBT in lab, monitor INP in field, and use the browser's Performance panel or a RUM tool to diagnose INP-specific issues that lab cannot surface.

**Pitfall 8: Letting the exception list accumulate indefinitely**

If exceptions never expire, the exception list becomes the real budget. Set a 30-day maximum, track them in your issue tracker, and review them at every sprint demo. An exception that has renewed three times without remediation is a signal that the budget is wrong or the fix is blocked by something organizational — surface that explicitly.

---

## Terms Used

**CrUX (Chrome UX Report):** Google's public dataset of real-world web performance data, aggregated from opted-in Chrome sessions and reported at the 75th percentile over a rolling 28-day window. Covers LCP, INP, CLS, FCP, and TTFB at origin and URL level.

**p75 (75th percentile):** The value below which 75% of measured sessions fall. CrUX reports p75 because Google's "good" thresholds are evaluated at p75: a page "passes" a Core Web Vital only if the 75th percentile of real sessions meets the threshold.

**Lab data:** Performance measurements taken in a controlled synthetic environment (Lighthouse, WebPageTest). Variables like device, network, and cache state are held constant. Used for catching regressions and diagnosing causes.

**Field data:** Performance measurements collected from real user sessions in the wild (CrUX, RUM tools). Reflects actual device diversity, network conditions, and geography. Used for assessing true user experience.

**RUM (Real User Monitoring):** A category of tools that instrument the browser's performance APIs inside real user sessions and stream the data to a collection endpoint. Provides segment-level data (by device, geography, cohort) that CrUX aggregates away.

**INP (Interaction to Next Paint):** The Core Web Vital measuring the delay between a user interaction and the next frame painted in response. Replaced FID in March 2024. The "good" threshold is ≤ 200 ms at p75.

**TBT (Total Blocking Time):** Lighthouse's lab proxy for INP. Measures the total duration of long tasks (tasks exceeding 50 ms) on the main thread between FCP and TTI. Correlates with slow interactions but is not equivalent to INP.

**Fix prioritization formula:** `(Weighted score impact) × (User reach) × (1 / Effort)`. A framework for ordering fixes by expected ROI rather than by estimated saving size.

**Regression policy:** A documented decision tree specifying who decides whether a CI gate failure is fixed, excepted, or grounds for a budget update.

**Exception request:** A short structured document justifying why a regressing change may merge despite a CI gate failure. Must include a remediation timeline and expiry date.

**Unlighthouse:** An open-source tool that crawls a site's full URL set and runs Lighthouse against every discovered page in parallel, surfacing aggregated results in a dashboard. Used for site-wide audits; not a replacement for PR-level LHCI gating.

**Sampling strategy:** The practice of selecting a small representative subset of URLs for CI gating, because running Lighthouse on every page of a large site per PR is impractical. Balanced with periodic full-site sweeps via Unlighthouse.

**Version pinning:** Fixing the Lighthouse version in CI configuration so that upstream version bumps do not silently change baseline scores. Requires a planned upgrade window when bumped.

---

## Going Deeper

**Lighthouse version changelog:** [github.com/GoogleChrome/lighthouse/blob/main/changelog.md](https://github.com/GoogleChrome/lighthouse/blob/main/changelog.md) — read before every major version bump.

**CrUX API guide:** [developer.chrome.com/docs/crux/guides/chrome-ux-report-api](https://developer.chrome.com/docs/crux/guides/chrome-ux-report-api/) — covers URL-level and origin-level queries, the response shape, and how to automate monitoring.

**web.dev — The most effective ways to improve Core Web Vitals:** [web.dev/articles/top-cwv](https://web.dev/articles/top-cwv) — a prioritized fix list from Google's own research, updated periodically. Start here when the prioritization formula points at LCP or INP and you need concrete implementation options.

**web.dev — Business impact of Core Web Vitals:** [web.dev/case-studies/vitals-business-impact](https://web.dev/case-studies/vitals-business-impact) — documented case studies (Vodafone, iCook, others) mapping CWV improvements to conversion rate, revenue, and ad revenue. Essential for the PM conversation.

**LHCI configuration reference:** [googlechrome.github.io/lighthouse-ci/docs/configuration.html](https://googlechrome.github.io/lighthouse-ci/docs/configuration.html) — authoritative source for assertion syntax, budget.json format, and the `urls` sampling config.

**Unlighthouse:** [unlighthouse.dev](https://unlighthouse.dev) — for multi-page auditing and bulk Lighthouse testing documentation.

**SpeedCurve / Calibre / DebugBear:** Three commercial tools that combine synthetic monitoring (Lighthouse-based) with RUM and CrUX integration in a single dashboard. Evaluate when the manual CrUX API + LHCI combination becomes operationally expensive to maintain.

---

*This is lesson 10 of 10 in the Lighthouse — Web Quality Auditing guide. There is no next rung. The program you have built by this point — gating on lab, judging by field, prioritizing by ROI, enforcing with policy — is the complete instrument. The work now is maintaining it: quarterly reviews, version upgrades, budget renegotiations, and the ongoing practice of translating metric movement into language that engineers and PMs can both act on.*
