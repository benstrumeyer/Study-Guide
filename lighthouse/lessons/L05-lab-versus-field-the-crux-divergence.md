# Lab vs Field — The CrUX Divergence
> **The pivotal distinction**: lab is a controlled hypothesis about performance; field is ground truth about what real users experienced.

**Tier:** Intermediate  ·  **Lesson handle:** Pull CrUX field CWV alongside a lab run for a real site, diagnose the single biggest gap, and name its likely cause.

---

## Intuition

Imagine you are a chef testing a new recipe. You cook it in your own kitchen, at home, with your own equipment, at your own pace, with ingredients you personally selected. The dish is perfect. You declare it ready.

Then the recipe goes out to a hundred households. Some have broken ovens. Some misread the instructions. Some are cooking at altitude. Some ran out of the right spice and substituted something similar. Some started cooking exhausted at midnight. A handful get the dish exactly as you intended. Most get something different — better or worse, but different. The dish your testers describe bears only a passing resemblance to what the hundred households actually ate.

Lighthouse is your home kitchen. CrUX is the hundred households.

The lab test — a single synthetic page load run on a controlled machine, with a known network throttle, a cold empty cache, and zero real user interaction — is the most honest instrument you have for understanding what is happening mechanically on your page. It isolates variables. It is reproducible (within a run; more on variance in L06). It tells you *why*.

But it cannot tell you whether real users are hurting. For that, you need the Chrome UX Report — CrUX — which aggregates the actual Core Web Vitals measurements from real Chrome users visiting real pages, across real device diversity, real network conditions, and real interaction patterns, over a rolling 28-day window. CrUX is the ground truth of user experience.

The divergence between these two sources is not a bug. It is the entire point. Understanding the gap, and knowing which source to trust for which question, is what separates a performance engineer from a score chaser.

---

## What's actually happening

### The lab run: a controlled hypothesis

When Lighthouse runs — whether from the Chrome DevTools panel, PageSpeed Insights, the CLI, or LHCI — it loads your page exactly once in a known, reproducible context:

- **Device emulation, not a real device.** A mid-range mobile profile is simulated via CPU throttling (slowing the main thread) and network throttling (capping bandwidth and adding latency). The emulation is calibrated to approximate real-world median mobile hardware as of a given Lighthouse version, but it is a mathematical approximation, not a physical device.
- **Empty cache.** The browser starts with no cached assets, no cookies (unless you pre-configure them), and no service worker state. This models a first visit, which is the worst case — but many of your real users are returning visitors with warm caches.
- **No real interaction.** Lighthouse loads the page and observes what happens during load. It does not click, scroll, or type. This means INP — Interaction to Next Paint, the Core Web Vital that measures responsiveness to real user input — cannot be measured in the lab. Lighthouse instead reports **Total Blocking Time (TBT)** as a lab proxy: TBT measures the total time the main thread is blocked during load, which correlates with INP because a blocked thread cannot respond to clicks. But TBT is a proxy, not the real signal.
- **One URL, one run, one data point.** The result is a single observation. A single observation is not a distribution.

What the lab gives you is an extraordinarily useful, deeply detailed snapshot of a single controlled load. It surfaces the waterfall, the render-blocking resources, the image decode costs, the script parse times. It tells you where the waste is and gives you estimated savings. It is indispensable for diagnosis. It is not evidence about user experience.

### Field data: what actually happened

The Chrome UX Report (CrUX) is a dataset maintained by Google that aggregates real performance measurements from Chrome users who have opted into syncing their browser history and usage statistics. When a real Chrome user on a real device visits your page, Chrome may record the Core Web Vitals for that visit and contribute it (anonymized and aggregated) to CrUX.

Key structural facts about CrUX:

**Rolling 28-day window.** CrUX data is not instantaneous. At any moment, the dataset represents the last 28 days of Chrome user visits to your page. A fix you deployed today will not fully appear in CrUX for up to 28 days, because old visits dilute the new signal. (The window is rolling: new data enters daily and old data drops off, so improvements become visible gradually — roughly a quarter of the window reflects post-fix data by day 7, and half by day 14.)

**75th percentile assessment.** CrUX does not report the average or the median. Google assesses whether a page passes Core Web Vitals at the **75th percentile** — meaning 75% of real Chrome user visits must meet the "Good" threshold for a metric to be considered passing. This is a deliberately conservative choice: you are not just optimizing for your best users, you are being held accountable to near-worst-case experiences.

**Three Core Web Vitals, all must pass.** LCP must be under 2.5 seconds, INP must be under 200 milliseconds, and CLS must be under 0.1 — all at the 75th percentile. One failing metric fails the entire CWV assessment, regardless of how well the others score.

**Origin-level vs. URL-level data.** CrUX can report data at two granularities. Origin-level data aggregates all visits to an entire domain (`https://example.com`) into a single distribution. URL-level data isolates a specific page (`https://example.com/products/widget`). URL-level data requires that individual page to receive enough Chrome traffic to meet CrUX's popularity threshold — the exact threshold is not publicly disclosed by Google, but URL-level data tends to become available only for pages with meaningful traffic (on the order of thousands of monthly visits; check current CrUX documentation for the official guidance). Low-traffic pages typically only have origin-level data, which can mask severe per-page problems.

**Eligibility criteria.** A page or origin is included in CrUX only if it is publicly discoverable (indexable) and meets the traffic threshold. Private pages, pages behind authentication walls, and low-traffic pages are excluded entirely. If PSI shows "no field data available," this is why.

### Where you access each type

**PageSpeed Insights (PSI)** is the one surface that shows you both side by side. The top of a PSI report shows the CrUX field data for that URL (or origin, if URL data is unavailable). Below it is the Lighthouse lab report with the full diagnostic suite. This juxtaposition is intentional — Google wants you to compare them. PSI is the fastest way to spot a divergence.

**The CrUX API** (`https://developer.chrome.com/docs/crux/api`) lets you query field data programmatically for any URL or origin, at both granularities, and returns the full distribution across "good," "needs improvement," and "poor" bands. It is rate-limited and requires a Google Cloud API key; check current documentation for the precise rate limits. A response for a single metric looks like this:

```json
{
  "record": {
    "key": { "url": "https://example.com/checkout" },
    "metrics": {
      "largest_contentful_paint": {
        "percentiles": { "p75": 4120 },
        "histogram": [
          { "start": 0, "end": 2500, "density": 0.42 },
          { "start": 2500, "end": 4000, "density": 0.21 },
          { "start": 4000, "density": 0.37 }
        ]
      }
    }
  }
}
```

**CrUX Vis** (`cruxvis.withgoogle.com`) is Google's newer experimental visualization tool built on the CrUX History API. It replaced the older CrUX Dashboard (which Google retired in late 2025). CrUX Vis lets you visualize a URL or origin's Core Web Vitals trend over time with weekly granularity, which is useful for confirming that a fix is moving the field metric in the right direction.

**Search Console** shows CrUX data aggregated across your entire property and groups URLs by status (Good / Needs Improvement / Poor) so you can triage which page clusters are failing CWV in the field.

**The Lighthouse CLI** and **LHCI** are lab-only. They do not query CrUX and have no visibility into field data. Always remember: a green CI pipeline is a green lab hypothesis, not a user-experience guarantee.

### Why the gap exists

The lab-field gap has several distinct structural causes, each worth understanding because each points to a different type of fix:

**1. Device diversity.** Your lab run uses one simulated device profile — typically modeled on a mid-range Android phone. Your real users are on a spectrum from low-end Android phones with 1 GB of RAM and a weak CPU to modern iPhones to desktop machines. CrUX captures all of them. A page that loads well on a mid-range emulated device can fail catastrophically on a low-end phone because the CPU throttle in the lab is a mathematical approximation, not the worst case your users actually face.

**2. Network variance.** Lighthouse throttles to a fixed simulated network profile. Real users are on 4G, 3G, WiFi, corporate proxies, satellite connections, and everything in between — and their networks vary moment to moment. CrUX reflects that full distribution. A page that loads in 1.8 s on simulated 4G may load in 5 s on a 3G connection that 20% of your users are actually on.

**3. Cache state.** The lab always runs cold — empty cache, no cached assets. Many of your real users are returning visitors. They already have your fonts, your framework JS, and your hero image cached. Their LCP fires faster than your cold-cache lab run would ever suggest. This causes a counterintuitive situation: field LCP can be *better* than lab LCP, especially for sites with effective caching and a large base of returning users. The inverse is also possible — a CDN miss on a rarely-visited URL can make field data worse than lab data.

**4. Real interactions (INP).** The lab never clicks, taps, or scrolls. INP — which replaced FID as a Core Web Vital in March 2024 — measures the latency from a real user interaction (click, keypress, or tap) to the next visual frame. Lab tools literally cannot measure it, because there are no real interactions. TBT is the best available lab proxy for INP, but the correlation is imperfect. A page can have low TBT and still have a terrible INP if, for example, a heavy event handler fires synchronously during a click on a dropdown that opens after page load — an interaction pattern Lighthouse never runs.

**5. Content personalization and A/B testing.** Lighthouse loads the page as an unauthenticated first-time visitor and may see a different variant of the page than your real users do. Authenticated content, A/B test branches, geolocation-dependent content, and session-dependent JavaScript can all cause the page your users see to be structurally different from the page Lighthouse audits.

**6. Third-party behavior.** Third-party scripts — ad networks, chat widgets, analytics, A/B testing platforms — often behave differently in synthetic environments than in production. They may detect the bot-like access pattern and serve a stripped-down response, or they may fail entirely (which can paradoxically make the lab run *faster* than real user experience). CrUX captures the full cost of every third-party that fires in a real user session.

**7. Geographic distribution.** Lighthouse runs from one location (or wherever your CI runner is). Your real users are distributed geographically. If your CDN has poor coverage in a region where 30% of your users are located, their experience will degrade — and CrUX will capture it. The lab, running from a US data center, will not.

### The correct epistemic posture

Trust CrUX to answer: *Are real users hurting right now?*

Trust lab data to answer: *Why is the page slow, and what should I change?*

Never use a lab score to make a claim about user experience. Never say "we fixed performance" based on a Lighthouse score improvement unless field data confirms it. The lab score is a leading indicator at best, and a misleading one at worst. A site can have a Lighthouse Performance score of 100 and fail all three Core Web Vitals in CrUX. This is not hypothetical — research on HTTP Archive data has found roughly half of pages with a perfect Lighthouse score fail the real-world CWV assessment. The lab and the field are measuring different things.

---

## The workflow (copy this)

This is the step-by-step procedure for performing a lab-vs-field diagnosis on a real page.

**Step 1 — Choose your target page.**
Pick a moderately trafficked public page on a site you control or can access. Homepage is fine. A product detail page or landing page is even better because they tend to have divergent metrics (more third-party load, more personalization). Make sure the page is publicly indexable.

**Step 2 — Pull field data from PSI.**
Open `https://pagespeed.web.dev/` and enter the URL. Wait for the report to load. If CrUX field data is available, you will see it at the top under "Discover what your real users are experiencing." Record:
- The overall CWV assessment (Pass / Fail)
- The 75th percentile value for each of LCP, INP, and CLS
- Whether you are seeing URL-level or origin-level data (PSI labels this)
- The device split (mobile vs. desktop — PSI defaults to mobile; always check both)

If PSI shows no field data for the URL, it may fall back to origin-level. Note which you got.

**Step 3 — Run a fresh lab audit from PSI.**
On the same PSI page, scroll past the field data section to the Lighthouse lab results. Record:
- The Performance score
- The lab values for LCP, TBT (lab proxy for INP), and CLS
- Any "Opportunities" flagged (the estimated-savings section)

**Step 4 — Identify the biggest gap.**
Compare each metric's lab value against its field value. Look for the largest absolute or proportional divergence. Common patterns:
- Field LCP >> Lab LCP → suspect real-device CPU/network conditions, cache variance, or a third-party blocking the LCP element in real sessions
- Field INP is failing, TBT is fine → suspect a post-load interaction pattern the lab never runs; look for heavy click handlers, synchronous layout recalculation during interactions, or third-party script contention
- Field CLS >> Lab CLS → suspect dynamically injected content (ad slots, cookie banners, font swap FOIT) that only appears in real sessions
- Lab LCP >> Field LCP → field data may reflect a warm-cache population of returning users; or the lab throttle is more aggressive than your median user's actual network

```mermaid
flowchart TD
    Q1{"Field LCP much higher<br/>than lab LCP?"}
    Q1 -->|Yes| A1["Suspect real-device CPU/network,<br/>cache variance, or a third-party<br/>blocking the LCP element"]
    Q1 -->|No| Q2{"Field INP failing<br/>but TBT is fine?"}
    Q2 -->|Yes| A2["Suspect a post-load interaction<br/>pattern the lab never runs"]
    Q2 -->|No| Q3{"Field CLS much higher<br/>than lab CLS?"}
    Q3 -->|Yes| A3["Suspect dynamically injected<br/>content (ads, banners, font swap)"]
    Q3 -->|No| Q4{"Lab LCP higher<br/>than field LCP?"}
    Q4 -->|Yes| A4["Field reflects warm-cache returning<br/>users, or the lab throttle is<br/>too aggressive"]
    Q4 -->|No| A5["No major divergence —<br/>trust both signals"]
```
*Decision path for diagnosing the biggest lab-vs-field gap (Step 4).*

**Step 5 — Form a hypothesis.**
Based on the gap pattern, write one sentence naming the most likely structural cause. (Example: "Field INP is failing at 340 ms despite a low TBT of 180 ms, suggesting a heavy click handler fires on an accordion element that only appears after the hero section resolves — the lab never clicks it.") Do not fix anything yet. You are diagnosing.

**Step 6 — Optionally corroborate with CrUX Vis.**
Open `cruxvis.withgoogle.com`, enter the same URL, and look at the 28-day trend for the failing metric. This tells you whether the gap is new (a regression) or chronic (a structural issue). A sudden worsening that correlates with a deploy date is a regression. A persistent gap is a design problem.

**Step 7 — Document your diagnosis.**
Fill in the artifact template below. This is the deliverable.

---

## Produce the artifact

The output of this lesson is a written lab-vs-field diagnosis. Here is the skeleton; fill it in with real data from your chosen site.

```
Lab vs Field Diagnosis
======================
Site / URL: [full URL you audited]
Date: [today]
PSI data type: [URL-level / origin-level — which did PSI show?]
Device: [Mobile / Desktop — which tab did you use?]

--- Field Data (CrUX, 75th percentile) ---
LCP:  [value, e.g. 4.1 s]   → [Good / Needs Improvement / Poor]
INP:  [value, e.g. 380 ms]  → [Good / Needs Improvement / Poor]
CLS:  [value, e.g. 0.08]    → [Good / Needs Improvement / Poor]
Overall CWV Assessment: [Pass / Fail]

--- Lab Data (Lighthouse, same PSI run) ---
Performance Score: [0–100]
LCP:  [value, e.g. 2.3 s]
TBT:  [value, e.g. 210 ms]  (lab proxy for INP — note: not the same metric)
CLS:  [value, e.g. 0.02]

--- Gap Analysis ---
Biggest divergence: [which metric, and in which direction — field worse or better?]
Magnitude:          [field value vs lab value, e.g. "field LCP is 4.1 s vs lab LCP of 2.3 s — 1.8 s gap"]

--- Hypothesis ---
Most likely cause:
[One or two sentences. Name the structural reason. Examples:
  - "Field LCP is 1.8 s worse than lab, likely because a large banner ad blocks the LCP
    element and loads asynchronously — the lab runs show a fast hero image LCP, but
    real users wait for the ad slot to resolve before the viewport settles."
  - "Field INP is failing at 380 ms while TBT is 210 ms. The lab never interacts with
    the page, but real users click the navigation dropdown, which fires a synchronous
    DOM mutation across 400 nodes — invisible to the lab, catastrophic in the field."
  - "Field LCP is better than lab (2.1 s vs 2.3 s), consistent with a large proportion
    of returning users loading cached assets — the lab's cold-cache condition is
    more aggressive than the real median experience for this site."]

--- What to do next ---
Lab action: [What to investigate in the Lighthouse waterfall/trace to confirm the hypothesis]
Field action: [What to watch in CrUX Vis over the next 14–28 days after a fix]
```

Work through this template honestly. The most valuable output is a specific, nameable hypothesis — not a vague "performance is slow on mobile."

---

## Pitfalls

### Pitfall 1: Treating the lab score as the user experience claim

**The mistake:** "We pushed optimizations and our Lighthouse score went from 67 to 89 — performance is fixed."

**Why it is wrong:** The Lighthouse score is a weighted composite of six lab metrics run in a simulated environment. It has no direct relationship to whether the 75th percentile of your real users' experiences improved. A score jump of 22 points might correspond to zero improvement in CrUX (if the bottleneck is post-load interaction, for example), or it might even hide a regression (if the optimized path is the lab-only first-visit path but you made caching worse for returning users).

**The fix:** Every performance claim must be grounded in field data. Use the lab to diagnose and to build hypotheses. Use CrUX (via PSI, CrUX Vis, or Search Console) to confirm whether real users improved.

---

### Pitfall 2: Comparing PSI runs on different devices

**The mistake:** Running PSI with the Mobile tab active, noticing the field data shows a big CLS, then switching to Desktop and claiming "the CLS is fine."

**Why it is wrong:** CrUX separates phone and desktop experiences into distinct populations. A CLS problem on mobile is a mobile-user problem. Switching to the desktop view does not fix the mobile user's experience; it shows you a different population. Most real-world CWV failures are on mobile, because that is where device and network conditions diverge most from the lab's simulated profile.

**The fix:** Always audit both device types separately and track them separately. If mobile traffic is 60% of your sessions, mobile field data is your primary signal.

---

### Pitfall 3: Assuming origin-level data represents the page you care about

**The mistake:** A marketing team runs PSI on `https://example.com` and sees a CWV Pass at the origin level. They conclude all pages are fine. The checkout page — `https://example.com/checkout` — is actually failing INP at 600 ms.

**Why it is wrong:** Origin-level CrUX aggregates every visit across every page on the domain into one distribution. A fast homepage can mask a catastrophic checkout experience. URL-level data is far more actionable for diagnosing specific pages — but it requires enough traffic to appear.

**The fix:** Always try to get URL-level data for the pages that matter most to your business (checkout, product pages, lead-capture forms). If URL-level data is unavailable, use lab tools to audit those pages directly and treat the lab results as your only available signal for that URL, knowing they are not field data.

---

### Pitfall 4: Diagnosing INP with only lab tools

**The mistake:** "Our TBT is 180 ms, which is under 200 ms — our INP should be fine."

**Why it is wrong:** TBT and INP measure different things. TBT is the total main-thread blocking time during page load, which is a reasonable proxy for INP during load. But INP captures every interaction throughout the entire page lifetime — clicks after hydration, interactions with dynamically loaded components, keystrokes in search boxes that appear after a user scrolls. A page can have excellent TBT and terrible INP if the heavy work happens in event handlers that fire after load.

**The fix:** INP is a field-only metric. Check the CrUX INP value in PSI or the CrUX API directly. If field INP is poor despite good TBT, the problem is a post-load interaction. Use browser profiling tools (the Performance panel in Chrome DevTools, with real interactions recorded in a real session) to find the long task triggered by the problematic click or keystroke — not a lab run.

---

### Pitfall 5: Forgetting the 28-day lag

**The mistake:** Deploying a fix on Monday and checking PSI on Tuesday, seeing no improvement in field data, concluding the fix did not work.

**Why it is wrong:** CrUX operates on a rolling 28-day window. One day after a fix, roughly 1/28th of the window reflects post-fix visits. The distribution barely moves. You will not see meaningful signal in field data for 7–14 days, and the full picture takes 28 days.

**The fix:** After deploying a fix, check CrUX Vis (which has weekly granularity) 7 days later for a directional signal, and treat the 28-day mark as the authoritative confirmation. Use the lab in the immediate post-deploy window to confirm the fix did what you expected mechanically.

---

### Pitfall 6: Comparing field data to a competitor's lab score

**The mistake:** "Their Lighthouse score is 95 and ours is 72 — we are underperforming them."

**Why it is wrong:** You are comparing their controlled single-run lab result to your own, while both of you have real-user experiences that may look entirely different from the lab run. Competitor lab scores are meaningless as competitive benchmarks because you do not know their device emulation settings, their caching state, their server location relative to the CI runner, or whether they have a wildly different user population.

**The fix:** Compare field data to field data. If you want to benchmark against a competitor, pull their CrUX data via PSI (if their pages are publicly indexed) and compare the 75th percentile field values. That is an apples-to-apples comparison. Lab vs lab is tolerable if you use identical run conditions — but it is still a hypothesis, not a user-experience claim.

---

### Pitfall 7: Ignoring the "no field data available" case

**The mistake:** PSI returns "no field data available" for a URL, and the team decides there is no performance problem because "there is nothing to see."

**Why it is wrong:** "No field data" means CrUX has insufficient data for that URL — either because the page is too new, too low-traffic, or not publicly indexable. It does not mean the page is fast. It means Google cannot tell you whether real users are hurting, because there are not enough data points. For a brand-new product page, this is the normal state before launch.

**The fix:** For low-traffic or new pages, fall back to lab data as your primary signal — while acknowledging explicitly that you do not have field confirmation. Set up monitoring (via the CrUX API or an RUM tool) so you will capture field data as traffic grows.

---

## A worked example: diagnosing a real divergence

To make this concrete, here is a representative diagnosis using a pattern that appears frequently in the wild (not a live audit, but reflecting real behaviors you will encounter).

**Site:** A media publisher with a moderate traffic volume.

**PSI mobile, URL-level data available:**

| Metric | Field (75th pct) | Lab | Gap |
|--------|-----------------|-----|-----|
| LCP    | 5.2 s (Poor)    | 2.7 s (Needs Improvement) | Field 2.5 s worse |
| INP    | 430 ms (Poor)   | TBT 190 ms (Good proxy) | Field failing; lab proxy passes |
| CLS    | 0.04 (Good)     | 0.03 (Good) | No meaningful gap |

**Overall CWV: Fail** (both LCP and INP are failing in the field).

**Gap analysis:**

LCP shows the largest absolute gap — 5.2 s in the field vs 2.7 s in the lab, a 2.5-second divergence. For a media publisher, the most common causes of a field LCP that is far worse than lab LCP are:

1. **Third-party ad slots blocking the LCP element.** The hero image or article thumbnail is the LCP candidate, but a synchronous ad script (loaded before the image) blocks the render thread in real sessions. In the lab, the ad network either does not respond (because it detects synthetic traffic) or is simulated away, so the lab LCP reflects the clean load without ad contention.

2. **Network conditions on real devices.** A mobile user on a congested 4G network in a rural area will experience significantly slower image loads than the simulated network profile.

3. **A large, un-optimized hero image served to real users that the lab happens to load quickly due to server location.** The lab runner may be geographically close to the origin server; real users may be distributed across regions with inconsistent CDN coverage.

The INP divergence is also significant. A TBT of 190 ms suggests the main thread is not severely blocked during load. The field INP of 430 ms suggests a post-load interaction is the problem. For a media publisher, the culprit is often a comment-section component or a social sharing widget that registers heavy synchronous event listeners and fires them on the first user click — an interaction that never happens in the lab.

**Hypothesis:**

"Field LCP is 2.5 s worse than lab LCP, most likely due to a third-party ad script that fires synchronously in real sessions but is suppressed in synthetic traffic — delaying the hero image. Field INP is failing at 430 ms while TBT suggests the load phase is acceptable; the likely cause is a post-load click handler (comment toggle or share widget) that blocks the main thread for 400+ ms — never triggered by the lab."

**What to do next:**

- For the LCP gap: Load the page in Chrome DevTools with the Network panel filtered to third-party origins. Identify which requests fire before the LCP image request and are on the critical path. Look specifically for ad scripts with `document.write` or synchronous XHR.
- For the INP gap: Open DevTools Performance panel, start a recording, interact with the most common first-click targets (article body, share button, comment section), and look for long tasks triggered by those clicks. The main-thread flame chart will show exactly which function is blocking the response.
- In the field: After deploying fixes, check CrUX Vis in 7 days for a directional improvement, and in 28 days for confirmation.

---

## Terms used

**CrUX (Chrome UX Report)**
Google's dataset of real Core Web Vitals measurements collected from opted-in Chrome users. Aggregated at the origin or URL level over a rolling 28-day window, assessed at the 75th percentile. The authoritative source for field data.

**Field data**
Performance measurements collected from real users in real conditions — variable devices, networks, cache states, and interaction patterns. CrUX is the primary public source of field data for the web.

**Lab data**
Performance measurements collected from a single controlled synthetic page load — fixed emulated device, fixed throttled network, empty cache, no real user interaction. Lighthouse produces lab data. Useful for diagnosis; not a substitute for field data.

**75th percentile**
The value at or below which 75% of the measured sessions fall. CrUX uses the 75th percentile for CWV assessment, meaning a metric only "passes" if 75% of real users meet the "Good" threshold — not just the average user.

**Rolling 28-day window**
CrUX aggregates the last 28 days of Chrome user visits at any given moment. New data enters daily; old data drops off daily. A fix deployed today will take up to 28 days to fully appear in the CrUX distribution.

**Origin-level data**
CrUX data aggregated across all pages of a domain (e.g., all of `https://example.com`). Available for any domain with sufficient traffic. Masks per-page variation.

**URL-level data**
CrUX data for a specific page URL. Requires that individual URL to meet the traffic eligibility threshold (not publicly specified; check current CrUX documentation). More actionable than origin-level for diagnosing specific page issues.

**INP (Interaction to Next Paint)**
The Core Web Vital that measures the latency from a real user interaction (click, keypress, or tap) to the next visual update. A field-only metric — cannot be measured in the lab because there are no real interactions. "Good" threshold is under 200 ms.

**TBT (Total Blocking Time)**
A lab metric that measures the total time the main thread is blocked during page load. Used as the closest available lab proxy for INP. Does not capture post-load interaction latency. Accounts for 30% of the Lighthouse Performance score.

**PSI (PageSpeed Insights)**
Google's web tool at `pagespeed.web.dev` that shows both CrUX field data and Lighthouse lab data for a given URL — the primary surface for side-by-side lab-vs-field comparison.

**CrUX Vis**
Google's experimental visualization tool at `cruxvis.withgoogle.com` that displays CrUX History API data (weekly granularity) for a URL or origin over time. Replaced the deprecated CrUX Dashboard (retired late 2025).

**CrUX API**
Google's programmatic API for querying CrUX field data for any URL or origin. Requires a Google Cloud API key. Check current documentation for rate limits and pricing.

**Popularity threshold**
The minimum traffic level a URL or origin must receive to be included in CrUX. Google does not publish the exact threshold. Pages below it appear as "no field data available" in PSI.

---

## Going deeper

The next rung — **L06: Throttling, Variance, and Reproducibility** — stays inside the lab but addresses a different trust problem: even within a single controlled environment, two runs of the same page can produce meaningfully different scores. The lesson that a single run is noise is the natural complement to this one: once you understand that lab results are hypotheses about controlled conditions (L05), you need to also understand that those hypotheses require multiple observations to be reliable (L06).

To go deeper on the field side:

- **CrUX methodology docs** (`developer.chrome.com/docs/crux/methodology`) — the authoritative source for eligibility criteria, data collection details, and dimension breakdowns.
- **web.dev/articles/vitals** — the canonical descriptions of each Core Web Vital with current thresholds.
- **Search Console Core Web Vitals report** — the best surface for understanding which *clusters* of pages on your site are failing in the field, before diving into per-URL PSI audits.
- **RUM (Real User Monitoring)** — if you need field data at higher resolution than CrUX provides (per-session, per-segment, authenticated users), a RUM tool (web-vitals.js + your own analytics pipeline, or a commercial RUM product) is the next step. CrUX is a sampled public dataset; RUM is your private first-party telemetry.

The key habit to form now: every time you open a Lighthouse report, also open PSI and check whether field data is available. If it is, look at the field numbers first — they are the answer to "are users hurting?" — and treat the lab as the explanation of why.
