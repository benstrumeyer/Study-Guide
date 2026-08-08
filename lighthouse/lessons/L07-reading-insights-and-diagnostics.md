# Reading Insights and Diagnostics

> **The report is a hypothesis list, not a fix list**: treat every estimated saving as a ranked guess to be confirmed in the trace before you write a single line of code.

**Tier:** Advanced  ·  **Lesson handle:** Take a failing report, pick the top Insight by estimated savings, trace it to the specific resource/element causing it using the trace or Performance panel, and write a before/after hypothesis with the expected metric movement.

---

## Intuition

Imagine you walk into a hospital and a triage nurse hands you a ranked list of conditions to treat, sorted by how many life-years each fix might save. The numbers look authoritative — "treating condition A saves an estimated 4.2 years." But a good doctor does not wheel the patient into surgery on the strength of that estimate alone. They order a confirmatory scan. If the scan shows the condition is already resolving on its own, or that the estimate assumed a different patient weight, they update the plan.

Lighthouse Insights work exactly the same way. The engine runs your page through a simulated browser (Project Lantern), observes what happens in the network waterfall and the rendering pipeline, and then applies a set of models to estimate how much time each detected problem is costing you. The estimates are sorted by impact so you know where to look first. But they are upper-bound projections from a simulation. The real cost depends on your actual network topology, your CDN's cache-hit rate, how your server responds under real traffic, and dozens of other factors the simulation cannot observe.

The discipline this lesson teaches is the confirmatory scan: pick the top-ranked Insight, locate the specific resource or element it is pointing at, open the DevTools Performance panel, record a trace, and verify that the problem the Insight described is actually visible in real execution — before you spend a sprint fixing it.

---

## What's Actually Happening

### The 2025 audit-to-Insights migration

Lighthouse has reorganized how it surfaces performance findings. The shift began rolling out through 2025 and reached its current steady state across two versions:

- **Lighthouse 12.6** (shipped in Chrome 137, May/June 2025): added a "Try insights" toggle in the DevTools Lighthouse panel so teams could preview the new layout while the old format was still the default.
- **Lighthouse 12.7** (Chrome 139, June 2025): made the new Insights format the default for the Performance category. PageSpeed Insights and the DevTools Lighthouse panel both switched simultaneously.
- **Lighthouse 13** (October 2025): retired the legacy audit data permanently. Teams whose CI pipelines parse the old audit IDs by name (e.g., `render-blocking-resources`, `uses-optimized-images`) need to migrate to the new audit IDs.

The old Performance audits were a flat list. Every individual check (image sizing, render-blocking resources, unused JavaScript, cache lifetimes, ...) appeared as its own row, making it easy to fix surface-level items without understanding which metric they actually affected.

The new structure has two named sections:

**Insights** — Root-cause groupings. Each Insight bundles evidence from what were previously several separate audits and presents it as a single named finding tied explicitly to the metric it affects (LCP, CLS, INP, FCP). Insights show an estimated savings in seconds or milliseconds for the specific metric they govern. As of Lighthouse 13, the canonical Insight audit IDs are:

| Insight ID | Metric it primarily governs |
|---|---|
| `lcp-discovery-insight` | LCP |
| `lcp-phases-insight` | LCP |
| `render-blocking-insight` | FCP / LCP |
| `cls-culprits-insight` | CLS |
| `interaction-to-next-paint-insight` | INP |
| `image-delivery-insight` | LCP / FCP |
| `font-display-insight` | FCP |
| `document-latency-insight` | FCP / LCP |
| `network-dependency-tree-insight` | FCP / LCP |
| `third-parties-insight` | Multiple |
| `modern-http-insight` | Multiple |
| `use-cache-insight` | Repeat-visit metrics |
| `duplicated-javascript-insight` | TBT / INP |
| `legacy-javascript-insight` | TBT / INP |
| `dom-size-insight` | TBT / INP |
| `viewport-insight` | Mobile rendering |

Note: `non-composited-animations` and `unsized-images` ended up remaining as separate Diagnostic audits rather than being folded into `cls-culprits-insight` as originally announced. Always check the current report for the actual grouping — the announced plan and the shipped plan differed slightly.

Each Insight is just another entry in the same `audits` object described in L01, with a `details` payload shaped for its Insight type rather than a flat table:

```json
"audits": {
  "lcp-discovery-insight": {
    "score": 0.2,
    "displayValue": "2.1 s potential savings",
    "details": {
      "type": "insight",
      "lcpElement": "img.hero",
      "discoveryDelayMs": 1350
    }
  }
}
```

**Diagnostics** — Unchanged technical audits. These are the audits from Accessibility, SEO, Best Practices, and a residual set of performance checks that did not migrate into Insights. They are still individually listed, still actionable, but they do not carry the consolidated root-cause framing that Insights do.

### How estimated savings are computed

Every savings figure in an Insight comes from Lantern, Lighthouse's network simulation engine. Lantern replays the page load using the real artifact data (resource timings, script execution durations, network payloads) but through a modeled graph that simulates what would happen if a given resource were removed, deferred, compressed, or cached differently.

Three things make these numbers upper-bound estimates rather than guarantees:

1. **Lantern simulates a single network topology.** It does not know your CDN's actual edge latency distribution, your server's response-time variance under load, or that your font is served from a third-party domain that sometimes adds 400 ms. The model assumes a consistent simulated connection that corresponds to the throttling preset you ran with (default: Moto G Power on a 4G connection under simulated throttling).

2. **Lantern assumes the fix is complete and clean.** If the savings estimate for `render-blocking-insight` says "remove this script to save 1.2 s," Lantern modeled the world in which that script simply does not exist. In practice your implementation may defer it (adding async dispatch overhead), move it (changing its position in the dependency graph), or partially inline it (reducing but not eliminating the block). The real gain is almost always smaller than the modeled gain.

3. **Lantern's simulation has ~6–13% inaccuracy versus DevTools throttling** for absolute metric values. For ranking purposes (is problem A worse than problem B?) it is much more reliable. Trust the rank order. Be skeptical of the exact millisecond figure.

The practical implication: a savings estimate is a triage signal. It answers "which problem is probably costing me the most?" not "if I fix this I will gain exactly X ms."

### Insights vs. the Performance panel

The DevTools **Performance** panel records a real trace — not a simulation. It captures actual main-thread task scheduling, actual network waterfall timings, actual paint and layout events. When a Lighthouse Insight points at a problem, the Performance panel is the confirmatory instrument that lets you see whether the same problem appears in a real recording.

Since Chrome 137, the Performance panel's **Insights** sidebar surfaces many of the same insight types (LCP by phase, render-blocking requests, layout shift culprits, duplicated JavaScript, legacy JavaScript) directly alongside the trace, with visual highlighting in the network and main-thread tracks. This shared codebase between Lighthouse Insights and DevTools Insights means there is a clear conceptual bridge: Lighthouse tells you what to look for, DevTools shows you where it lives in the timeline.

---

## The Workflow (copy this)

This is a repeatable procedure for a single Insight. Run it for the top one or two Insights before touching any code.

**Step 1: Run a mediated Lighthouse audit**

Do not use a single run. As L06 established, one run is noise. Take the median of at least five runs in the same environment (CLI with `--throttling-method=simulate` or LHCI), then open that median report. If you are using the DevTools Lighthouse panel, run three times and pick the middle score.

**Step 2: Open the Insights section; pick the top item by estimated savings**

Ignore the score for now. Look at the Insights section. Find the Insight with the largest estimated savings figure for the metric you care about most (usually LCP or INP for real-user impact). Note:

- The Insight ID (e.g., `render-blocking-insight`)
- The estimated savings figure (e.g., "Potential savings of 1.8 s on LCP")
- The specific resources or elements listed inside the Insight (file names, URLs, element selectors, script names)

Write these down. You are about to verify them.

**Step 3: Cross-reference with the Diagnostics section**

Before going to the trace, check whether there are Diagnostic audits that overlap. For example, if your top Insight is `lcp-discovery-insight`, the Diagnostics section may still list `preload-lcp-image` or `prioritize-lcp-image` separately. These give you additional signal about the specific resource URL and its discovery latency.

**Step 4: Open DevTools → Performance → record a fresh trace**

Navigate to the page in an incognito window (to exclude extensions and warm caches). Open DevTools, switch to the Performance tab, enable **Screenshots** and **Web Vitals** in the toolbar. Click Record, let the page fully load (wait for the LCP candidate to paint and all fonts/images to settle), then stop.

Alternatively, if you want throttled conditions comparable to what Lighthouse used: enable **CPU throttling** (4x or 6x slowdown) and **Network throttling** (Slow 4G) in the Performance panel before recording.

**Step 5: Verify the Insight in the trace**

With the trace recorded, open the **Insights** sidebar in the Performance panel. Look for the same insight type Lighthouse flagged (e.g., "Render blocking requests," "LCP by phase," "Layout shift culprits"). The sidebar will highlight the offending events directly in the timeline track.

If the Insight sidebar does not show the problem at the same severity Lighthouse did, you have your first signal that the Lighthouse estimate may not reflect real-world execution (perhaps because the resource is served from cache in the DevTools trace but not in the Lighthouse cold-start simulation).

To inspect manually:
- **For render-blocking resources:** look for the network waterfall row for the flagged resource. Render-blocking requests are marked with a red triangle in the upper right corner of their bar. Check that the resource's download bar occupies time before the **FCP** marker on the timeline.
- **For LCP discovery:** find the **LCP** marker in the Timings row. Expand the network track and locate the LCP image or text resource. The gap between navigation start and when this resource's request begins is the discovery delay. If it is large, the Insight is real.
- **For CLS culprits:** click the **Layout Shift** events in the Experience row. The summary panel will name the elements that shifted, their before/after rectangles, and the contributing animations or injected content.
- **For INP:** find the **Interaction** events in the main thread track. Expand to see input delay, processing time, and presentation delay phases. Match these against the `interaction-to-next-paint-insight` details.

**Step 6: Identify the specific offender at the resource/element level**

By the end of Step 5 you should be able to name:

- The exact URL of the offending resource (e.g., `https://fonts.googleapis.com/css2?family=Inter...`)
- The size, type, and priority of that resource
- The phase where time is lost (discovery delay, TTFB, download, execution)
- The element being affected (e.g., `<img class="hero" src="/images/hero.webp">`)

If you cannot name these, go back to Step 5. The whole point of this verification step is to end up with a specific accusation: "Resource X is blocking the render path and causing Y ms of delay before FCP."

**Step 7: Write a before/after hypothesis**

Before writing code, write the hypothesis in one structured paragraph:

```
Insight: render-blocking-insight
Offending resource: /assets/fonts/inter-subset.css (38 KB, parser-blocking <link> in <head>)
Current metric: LCP = 4.1 s (median of 5 runs)
Proposed fix: Add `media="print" onload="this.media='all'"` pattern to defer non-critical CSS;
             preload the critical subset inline.
Expected metric after fix: LCP ≤ 2.5 s (Lighthouse estimated saving: 1.8 s, discounted ~30% for
             model optimism → floor estimate ~1.3 s improvement)
Verification method: Re-run median-of-5 Lighthouse CLI after deploying to staging; confirm in
             Performance panel trace that the resource no longer appears before FCP marker.
```

This document is your contract. It forces you to discount the modeled savings (Step 7 above discounts 30% as a rule of thumb to account for Lantern optimism), and it gives you a clear pass/fail criterion before you ship.

**Step 8: Implement, re-run, compare**

Deploy to staging. Run the same median-of-5 Lighthouse protocol. Compare medians — not single runs. If the metric improved by at least the discounted floor estimate, the Insight was real and the fix worked. If it did not, go back to the trace: either the fix was incomplete or you were looking at the wrong bottleneck.

```mermaid
flowchart TD
    S1["Run median-of-5 audit"] --> S2["Pick top Insight by estimated savings"]
    S2 --> S3["Record trace in Performance panel"]
    S3 --> Q1{"Insight confirmed<br/>in the trace?"}
    Q1 -->|No| S2
    Q1 -->|Yes| S4["Name the offending resource/element"]
    S4 --> S5["Write before/after hypothesis"]
    S5 --> S6["Implement fix, deploy to staging"]
    S6 --> S7["Re-run median-of-5,<br/>compare to pass criterion"]
```
*The insight-to-verified-fix loop: an unconfirmed insight sends you back to re-audit, not to code.*

---

## Produce the Artifact

Here is a filled-in example hypothesis document for a realistic scenario. Use this as a template.

---

**Insight investigation log — E-commerce product page**
*Date: 2025-08-14 | Environment: CLI + simulated throttling | Runs: 5 | Median run: run 3*

**Baseline metrics (median)**
- LCP: 4.3 s
- CLS: 0.08
- TBT: 410 ms
- Score: 51

**Top Insight: `lcp-discovery-insight`**
Estimated savings: 2.1 s on LCP
Flagged resource: `https://cdn.example.com/images/hero-2400w.jpg`
Lighthouse finding: LCP image is not in the initial HTML; it is injected by a JavaScript carousel component that loads after the main bundle. Discovery is delayed by 1,400 ms from navigation start.

**Trace verification**
Recorded Performance panel trace (6x CPU, Slow 4G). LCP marker appears at 4.1 s. Network track shows the hero image request begins at 1,380 ms after navigation — consistent with Lighthouse finding. The image is fetched at default priority (not high), meaning the browser did not know about it during the preload scanner pass.

Insight sidebar ("LCP by phase") shows:
- Time to first byte: 120 ms (acceptable)
- Resource load delay: 1,350 ms (critical — this is the discovery gap)
- Resource load duration: 780 ms (moderate — image is 430 KB uncompressed WebP)
- Element render delay: 50 ms (negligible)

**Root cause confirmed:** The LCP element is a dynamically inserted `<img>` tag inside a React carousel component. The preload scanner cannot see it. There is no `<link rel="preload">` for the hero image.

**Proposed fix**
1. Add `<link rel="preload" as="image" href="/images/hero-2400w.jpg" fetchpriority="high">` to `<head>` for the above-the-fold hero slot.
2. Expose the hero image as a static `<img fetchpriority="high">` in server-rendered HTML and let the carousel progressively enhance it, rather than replacing it.

**Expected outcome**
- Lighthouse estimated saving: 2.1 s. Discounted floor (–30%): ≥ 1.5 s improvement.
- Expected LCP after fix: ≤ 2.8 s (from 4.3 s baseline).
- CLS and TBT not expected to change.

**Pass criterion:** Median LCP ≤ 2.8 s across 5 Lighthouse runs on staging after deploy.

---

*(Your template starts here — replace every bracketed field)*

**Insight investigation log — [Page name]**
*Date: [YYYY-MM-DD] | Environment: [CLI/DevTools/LHCI] | Runs: [N] | Median run: [N]*

**Baseline metrics (median)**
- LCP: [X s]
- CLS: [X]
- TBT: [X ms]
- Score: [N]

**Top Insight: `[insight-id]`**
Estimated savings: [X s/ms] on [metric]
Flagged resource/element: [URL or selector]
Lighthouse finding: [one sentence summary of what the Insight says]

**Trace verification**
[What you observed in the Performance panel trace. Does it confirm the Insight? What phases show the delay?]

**Root cause confirmed / not confirmed:** [one sentence verdict]

**Proposed fix**
[Numbered list of specific code or config changes]

**Expected outcome**
- Lighthouse estimated saving: [X]. Discounted floor (–[N]%): ≥ [Y] improvement.
- Expected [metric] after fix: ≤ [Z] from [baseline].

**Pass criterion:** [Specific measurable test]

---

## Pitfalls

**Pitfall 1: Treating estimated savings as a binding contract**

The most common mistake is reading "Potential savings of 2.4 s" and communicating it to stakeholders as a deliverable. Lantern's simulation has ~6–13% absolute inaccuracy, and its savings estimates assume a clean, complete version of the fix. Real fixes are messy. Always discount before quoting a number, and always restate it as a range, not a point estimate.

Fix: Use the Insight's savings figure only for prioritization (which problem to attack first). Quote results to stakeholders only after measuring the real improvement on staging.

**Pitfall 2: Fixing the Insight without verifying it appears in the trace**

If a Lighthouse Insight says "render-blocking resource: analytics.js" but a Performance panel trace shows analytics.js loading asynchronously without blocking the render path, the Insight may be a stale artifact from a previous test run, a cached version mismatch, or a quirk of how Lantern models async scripts. Fixing it produces no metric movement.

Fix: Always run Step 5 (trace verification) before Step 7 (hypothesis) and Step 8 (implementation). If you cannot see the problem in the trace, treat the Insight as unconfirmed and re-audit before acting.

**Pitfall 3: Stacking savings estimates additively**

If `render-blocking-insight` claims 1.2 s and `lcp-discovery-insight` claims 2.1 s, it is tempting to conclude "fixing both saves 3.3 s." Lighthouse savings are not additive. Removing a render-blocking resource changes the critical path, which changes what the LCP image discovery time is relative to. Savings overlap, compound, or cancel in ways the simulation does not model when you fix multiple things simultaneously.

Fix: Fix one thing at a time, re-audit, then re-read the updated Insights list. The second-pass Insights will be recalculated against the new baseline.

**Pitfall 4: Confusing Insights section with Diagnostics section**

Diagnostic audits still appear in v13 reports. They are not deprecated — they just cover things that do not map cleanly to a single Core Web Vital (Accessibility, SEO, Best Practices, and miscellaneous Performance checks). It is easy to spend time on a Diagnostic item like `dom-size` while ignoring the `lcp-phases-insight` that is actually driving your low score.

Fix: Work top-to-bottom through Insights first (these directly affect your Performance score and real-user metrics). Treat Diagnostics as a secondary pass after Insights are addressed, or as complementary evidence when investigating an Insight.

**Pitfall 5: Using a warm-cache DevTools trace to verify a cold-start Lighthouse Insight**

Lighthouse always runs cold-start. If you record a Performance trace after having visited the page several times, your browser's disk cache will serve many resources instantly. The trace will look clean even when the Insight is real. You will incorrectly conclude the Insight is a false positive.

Fix: Always record the verification trace in an Incognito window with cache disabled (Network panel → right-click → "Disable cache" checkbox, or use DevTools Settings → Preferences → "Disable cache (while DevTools is open)").

**Pitfall 6: Acting on Insights without checking CrUX field data**

Lighthouse Insights describe lab behavior. A `cls-culprits-insight` flagging a layout shift caused by a banner ad may be real in the lab, but if your field CLS (from CrUX or PageSpeed Insights field data) is 0.02 — well within the "Good" threshold — then real users are not experiencing the shift. Perhaps the ad slot is lazy-loaded and users scroll past it before it fires. Fixing a lab Insight that does not manifest in field is wasted effort.

Fix: Before committing to fix an Insight, check the corresponding field metric in CrUX (via PageSpeed Insights or Search Console's Core Web Vitals report). If the field metric is already "Good," deprioritize the lab Insight and look for where the lab/field gap originates (L05 covers this in detail).

**Pitfall 7: Forgetting that Insight IDs changed in v13**

CI pipelines that assert on specific audit IDs (e.g., checking that `render-blocking-resources` is empty) will silently pass after the migration because the old audit no longer exists in v13. The check is never triggered, so it never fails — even when the page has render-blocking resources. The gate has a hole in it.

Fix: After upgrading to Lighthouse 13, audit your assertions list and replace every retired audit ID with the corresponding new Insight ID. The mapping is not always one-to-one; `render-blocking-insight` consolidates what were previously `render-blocking-resources` and a subset of `critical-request-chains`.

---

## Terms Used

**Insight** — A named finding in the Lighthouse Performance report that bundles evidence from multiple underlying checks into a single root-cause grouping, tied to a specific Core Web Vital. Introduced as default in Lighthouse 12.7; the only format in Lighthouse 13+.

**Diagnostic** — An audit that appears in the second section of the Lighthouse report and covers checks that do not map cleanly to a single Core Web Vital: Accessibility, SEO, Best Practices, and residual performance checks (e.g., `dom-size`, `uses-passive-event-listeners`).

**Estimated savings** — The millisecond or second figure Lighthouse attaches to an Insight indicating how much the flagged metric might improve if the issue were fully resolved. Produced by Lantern's simulation model. Upper-bound; not a guarantee.

**Lantern** — Lighthouse's internal network simulation engine. It replays the page load using recorded artifact data through a modeled dependency graph to compute metric estimates and savings without needing to re-load the page on different network conditions.

**Upper-bound estimate** — A savings figure that assumes the fix is complete, clean, and applied in isolation. Real implementations are rarely all three, so the realized gain is typically smaller.

**LCP by phase** — A breakdown of Largest Contentful Paint into four sub-phases: Time to First Byte (TTFB), resource load delay (discovery gap), resource load duration (download), and element render delay. Surfaced in both `lcp-phases-insight` and the DevTools Performance panel Insights sidebar.

**Discovery delay / resource load delay** — The gap between navigation start and when the browser first issues the request for the LCP resource. A large discovery delay usually means the LCP element is not visible to the preload scanner (e.g., it is dynamically inserted by JavaScript).

**Trace** — The raw timeline of events recorded by the DevTools Performance panel: network waterfall, main-thread task scheduler, paint/layout/composite events, and user-interaction timing. The ground-truth instrument for confirming Lighthouse Insights.

**Insights sidebar** — A panel within the DevTools Performance tab (introduced as it reached parity in Chrome 137 and later) that surfaces the same Insight types as Lighthouse directly alongside the recorded trace, with visual highlighting of offending events in the timeline.

**Hypothesis document** — The written before/after artifact this lesson teaches you to produce: a structured record of which Insight you are investigating, what the trace confirmed, what fix you are proposing, the discounted expected savings, and the specific pass/fail criterion for validation.

**Discounted floor estimate** — A conservative version of the Lighthouse savings figure, reduced by a percentage (a common rule of thumb is 20–35%) to account for Lantern's simulation optimism and the typical gap between modeled and implemented fixes.

**Cold-start audit** — A Lighthouse run in which the browser has no cached resources from prior visits to the page. Lighthouse always runs cold-start. Verification traces must also be cold-start to be comparable.

---

## Going Deeper

The natural next question after "I confirmed the Insight is real and I know the fix" is: "How do I make sure no future commit reintroduces this problem?" That is the topic of L08 — Scripting Lighthouse in CI with LHCI — which covers how to stand up a pipeline that runs the same median-of-N protocol on every commit, stores the results, and surfaces regressions to the team automatically.

For deeper reading on Insights specifically:

- The Chrome Developers blog post "Lighthouse is moving to performance insight audits" (developer.chrome.com) is the canonical reference for the audit ID migration table and the v12.6/12.7/13 rollout timeline.
- The "What's new in Lighthouse 13" post documents the small deviations from the originally announced audit groupings (notably that `non-composited-animations` and `unsized-images` remained as separate Diagnostics rather than merging into `cls-culprits-insight`).
- The Lantern documentation at `lighthouse/docs/lantern.md` in the GoogleChrome/lighthouse GitHub repository explains the simulation graph model in detail and provides the accuracy figures (~6–13% inaccuracy vs. DevTools throttling) cited in this lesson.
- The DevTools Performance panel reference (developer.chrome.com/docs/devtools/performance/reference) explains how to read each track in the trace, how render-blocking requests are visually marked, and how to use the Insights sidebar for verification.
