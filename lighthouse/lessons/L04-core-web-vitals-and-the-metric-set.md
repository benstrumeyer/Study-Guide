# Core Web Vitals and the Metric Set
> **Names map to harms**: every metric name is shorthand for a specific moment where a real user can feel the page failing them.

**Tier:** Novice  ·  **Lesson handle:** Produce a one-page reference table mapping each metric to (a) what it measures, (b) its current good/poor thresholds, (c) the top two root causes, and (d) whether it is lab, field, or both.

---

## Intuition

Imagine you are sitting in a movie theater waiting for a film to start. Several distinct bad experiences could ruin the evening, and they are not the same experience:

- The screen stays black for thirty seconds before anything appears. *(loading)*
- The film starts, then freezes for four seconds while the projector catches up. *(responsiveness)*
- The opening title card shifts two inches to the left mid-sentence because the projector recalibrated. *(visual stability)*

A performance score summarizes all of these into one number, but the underlying problems are completely different. Optimizing the projector's warm-up speed does nothing if the freeze is caused by reel-loading lag. You need names for each distinct problem before you can fix the right one.

That is exactly what the Lighthouse metric set gives you. Each metric is a precisely scoped measurement of one category of user-facing harm. Some of those measurements are taken in a controlled lab environment (Lighthouse itself), some are gathered from real browsers in the field (the Chrome User Experience Report, CrUX), and some appear in both contexts under different names.

The subset of metrics that Google has designated as ranking signals — and which form the foundation of the "page experience" assessment — is called **Core Web Vitals**. As of mid-2026, Core Web Vitals consists of exactly three metrics: LCP, CLS, and INP. Lighthouse reports additional metrics (FCP, Speed Index, TBT, TTI) that matter for diagnosis but are not Core Web Vitals.

Understanding which metric is which, and what each one actually measures, is the prerequisite for every debugging and optimization conversation that follows.

---

## What's actually happening

### The two measurement contexts

Before walking through each metric, fix this distinction firmly in mind. It will appear again in L05, but you need a preview now because it determines how to read the table below.

**Lab measurement** is what Lighthouse does: a single synthetic page load, in a controlled environment, with a simulated network and CPU. The result is perfectly reproducible given the same inputs, but it is one hypothetical user under one set of conditions.

**Field measurement** is what CrUX does: aggregate real page loads from actual Chrome users, collected over a rolling 28-day window. It reflects the true distribution of conditions your users experience — but it only exists for pages with enough traffic, and you cannot control or replay the conditions.

Some metrics only make sense in the lab (you cannot define "total blocking time" meaningfully across millions of varied user sessions in aggregate). Some only make sense in the field (you cannot simulate the full distribution of interaction patterns in a synthetic load). A few are reported in both contexts but under different names, and the lab proxy is an approximation of the field truth, not the same thing.

### The Core Web Vitals

#### LCP — Largest Contentful Paint

**What it measures:** The time from when the page navigation starts until the largest image or text block visible in the viewport is fully rendered. "Largest" is determined by element surface area at the moment it renders. Common candidates: hero images, above-the-fold `<h1>` blocks, video poster frames, background images loaded via CSS.

LCP answers the question: *When did the main content arrive?* It is the closest proxy the browser can compute for "the user can see what they came for."

**Why it matters:** A user who sees a blank or spinner-only page for three seconds has a fundamentally different experience than one who sees the hero content in one second. LCP captures the moment the page stops feeling empty.

**Measurement context:** Both lab and field. Lighthouse measures it in a single synthetic run. CrUX aggregates it across real users.

**Thresholds (check web.dev for the authoritative current values):**
- Good: ≤ 2,500 ms (2.5 s)
- Needs improvement: 2,500 ms – 4,000 ms
- Poor: > 4,000 ms (4.0 s)

The "good" threshold at the 75th percentile means: at least 75% of your real users must load the LCP element within 2.5 seconds for the page to pass.

**Top root causes:**
1. **Slow server or unprimed CDN.** The HTML itself arrives late (high Time to First Byte), so the LCP element cannot even start loading. Fix: reduce TTFB via caching, CDN, or server-side rendering.
2. **Render-blocking resources or unpreloaded LCP image.** The browser discovers the LCP image late because a stylesheet or script is blocking the parser, or because the image URL is in CSS rather than HTML and therefore not discoverable during preload scanning. Fix: add `<link rel="preload" as="image">` for the LCP image; eliminate render-blocking scripts above the fold.

---

#### CLS — Cumulative Layout Shift

**What it measures:** The sum of all unexpected layout shift scores that occur during the entire lifespan of a page. A single shift score is computed as: *impact fraction* (how much of the viewport the element moved through) × *distance fraction* (how far it moved relative to the viewport). CLS accumulates these across all shifts that are not triggered by user input within 500 ms of the interaction.

CLS answers the question: *Did the page move under the user's cursor?* It is the only metric that measures visual stability rather than timing.

**Why it matters:** Layout shifts cause mis-clicks — the user aims for a button, the page jumps, they tap an ad. They also cause reading interruption and a general feeling that the page is not in control of itself. The user harm is physical: they take the wrong action or lose their place.

**Measurement context:** Both lab and field. Lighthouse simulates a page load and captures shifts during load. CrUX captures shifts across the full session (not just load), which is why field CLS often differs from lab CLS.

**Thresholds:**
- Good: ≤ 0.1
- Needs improvement: 0.1 – 0.25
- Poor: > 0.25

CLS is unitless — it is a score, not a duration.

**Top root causes:**
1. **Images and iframes without explicit width/height attributes.** The browser does not know how much space to reserve, so it collapses to zero, renders the image, then reflows. Fix: always set `width` and `height` attributes (or CSS `aspect-ratio`) on every image and iframe.

```html
<img src="/images/hero.webp" width="1600" height="900" alt="Product hero shot">
```

The browser now reserves a 1600×900 box the instant the tag is parsed, before the image bytes ever arrive, so nothing shifts when it loads.

2. **Late-injected content above existing content.** Ads, cookie banners, and dynamically injected components that appear above the fold after the page has painted push existing content downward. Fix: reserve space with a fixed-height placeholder before the content loads, or inject below the fold.

---

#### INP — Interaction to Next Paint

**What it measures:** The latency of all user interactions during a page visit — clicks, taps, and keyboard input — measured from the moment the user acts to the moment the browser paints the next frame in response. INP takes the worst interaction (or near-worst, with an outlier allowance for very long sessions) and reports that as the page's INP.

This is not a load-time metric. It measures responsiveness throughout the entire page visit: a user clicking a filter button thirty seconds after load, opening a modal, submitting a form. INP captures all of it.

INP answers: *When the user did something, how long did they wait to see anything change?*

**Why it matters:** FID, the metric INP replaced in March 2024, measured only the input delay of the *first* interaction. A page could pass FID with a good first-click but then freeze for a second every time the user opened a dropdown. INP closes that gap by aggregating all interactions, making it impossible to game with a fast first paint alone.

**Measurement context:** Field only (for Core Web Vitals purposes). INP requires real user interactions — you cannot synthetically replay a meaningful distribution of user gestures. Lighthouse reports a related lab metric (TBT) as a proxy; see the TBT section below for why they are correlated but not identical.

**Thresholds:**
- Good: ≤ 200 ms
- Needs improvement: 200 ms – 500 ms
- Poor: > 500 ms

**Top root causes:**
1. **Long tasks on the main thread during interaction.** JavaScript event handlers that run for more than 50 ms block the browser from painting. Fix: break up long tasks with `scheduler.yield()` or `setTimeout(0)` chunking; defer non-critical work.

```javascript
async function processLargeList(items) {
  for (let i = 0; i < items.length; i++) {
    doWork(items[i]);
    if (i % 50 === 0) await scheduler.yield(); // let the browser paint every 50 items
  }
}
```

2. **Excessive DOM size or forced synchronous layout in event handlers.** Reading layout properties (e.g., `offsetHeight`) after a DOM mutation forces the browser to synchronously reflow before it can paint, adding hundreds of milliseconds. Fix: batch DOM reads before writes; use CSS transitions instead of JS-driven layout reads.

---

### The Lighthouse-only metrics

These metrics appear in Lighthouse's performance report and contribute to the overall score (see L03 for the weighted-sum model), but they are **not** Core Web Vitals. They do not appear in CrUX, they are not ranking signals in their own right, and they are best understood as diagnostic instruments rather than outcome measurements.

#### FCP — First Contentful Paint

**What it measures:** The time from navigation start until the browser renders the first pixel of text, image, canvas, or SVG. It is the earliest signal that *something* has appeared — not necessarily the main content.

**Why it matters:** A long FCP means the user is staring at a blank white screen. It is a leading indicator of a slow server or render-blocking resources. FCP is earlier and cheaper to measure than LCP, and it often points at the same underlying problems.

**Measurement context:** Both lab (Lighthouse) and field (CrUX reports FCP as an additional metric, but it is not a Core Web Vital).

**Thresholds (Lighthouse):**
- Good: ≤ 1,800 ms
- Needs improvement: 1,800 ms – 3,000 ms
- Poor: > 3,000 ms

**Top root causes:**
1. Render-blocking stylesheets and synchronous scripts in `<head>`.
2. Slow TTFB (server response time), which delays the HTML from arriving at all.

---

#### Speed Index

**What it measures:** How quickly the visible area of the page fills in during load, expressed in milliseconds. It is computed by analyzing a video of the page loading (Lighthouse literally captures frames) and integrating the area between a "fully loaded" line and the actual visual completeness curve. A page that fills in linearly gets a lower (better) score than one that shows nothing and then snaps complete all at once.

**Why it matters:** Speed Index rewards pages that progressively render — showing *something* useful early — rather than pages that batch everything and render at once. It is sensitive to above-the-fold loading strategy.

**Measurement context:** Lab only. The video-frame analysis requires a controlled synthetic load; it has no field equivalent.

**Thresholds (Lighthouse):**
- Good: ≤ 3,400 ms
- Needs improvement: 3,400 ms – 5,800 ms
- Poor: > 5,800 ms

**Top root causes:**
1. Server-side rendering disabled or deferred — the browser must execute JS before anything renders.
2. Large render-blocking CSS that delays all paint until fully downloaded and parsed.

---

#### TBT — Total Blocking Time

**What it measures:** The sum of the *blocking portions* of all long tasks that occur between FCP and TTI. A task is "long" if it exceeds 50 ms. The blocking portion is everything beyond the 50 ms threshold — so a 200 ms task contributes 150 ms to TBT, while a 40 ms task contributes 0 ms.

TBT is the most important lab metric for diagnosing main-thread congestion. It answers: *How much time during load was the main thread so busy that it could not respond to input?*

**The TBT–INP relationship (critical):** TBT and INP are correlated because both reflect main-thread load. A page with high TBT tends to have high INP, because the same long tasks that block input during load are usually symptoms of the same JavaScript architecture that blocks input during interaction. But they are not the same measurement. TBT is a load-phase lab metric; INP is a session-long field metric. You can improve TBT without moving INP (if your interactions have different hot paths than your load), and you can have good TBT but poor INP (if your long tasks occur after TTI, outside the TBT measurement window). Always verify INP in CrUX before claiming the problem is fixed.

**Measurement context:** Lab only. TBT is Lighthouse's proxy for the responsiveness dimension that INP covers in the field.

**Thresholds (Lighthouse):**
- Good: ≤ 200 ms
- Needs improvement: 200 ms – 600 ms
- Poor: > 600 ms

**Top root causes:**
1. Large JavaScript bundles parsed and executed synchronously on load.
2. Third-party scripts (analytics, chat widgets, ad loaders) running on the main thread during page initialization.

---

#### TTI — Time to Interactive

**What it measures:** The time from navigation start until the page is both visually complete (no more significant paints) and the main thread is quiet (no long tasks for at least 5 seconds). It is designed to mark the moment the page is "reliably interactive."

**Why it matters (and why it's less prominent now):** TTI was important when FID was the responsiveness Core Web Vital, because TBT and TTI together predicted FID well. Now that INP is the field signal, TTI is less central. It still matters in Lighthouse's weighted scoring (it contributes to the score calculation) and as a coarse sanity check, but it is rarely the first metric to optimize.

TTI is also known for being sensitive to noise — a single stray long task in the post-load window can push it dramatically. This makes it less useful for trending and comparison.

**Measurement context:** Lab only.

**Thresholds (Lighthouse):**
- Good: ≤ 3,800 ms
- Needs improvement: 3,800 ms – 7,300 ms
- Poor: > 7,300 ms

**Top root causes:**
1. Heavy JavaScript that executes long after the visible content has loaded.
2. Third-party scripts with deferred but still synchronous execution patterns.

---

### The CWV subset relationship

Core Web Vitals is a curated subset. Google has said publicly that it will evolve CWV over time — FID was replaced by INP in March 2024 as a more comprehensive responsiveness measure, and future metrics may be added or substituted. The criteria for inclusion are: the metric must reflect a real user-facing harm, have reliable field measurement via CrUX, and have enough tooling support for developers to diagnose and fix issues.

Lighthouse reports more than just CWV because the additional metrics (FCP, Speed Index, TBT, TTI) are genuinely useful for diagnosis even if they are not ranking signals. Think of CWV as the health checkup your doctor bills you for, and the Lighthouse-only metrics as the additional bloodwork that helps explain *why* a result came back abnormal.

---

## The workflow (copy this)

Use this procedure when you open a Lighthouse report for the first time on any page:

1. **Identify the CWV trio first.** Find LCP, CLS, and INP in the report. Note which are red or orange. These are the ones that affect field rankings — prioritize understanding them before anything else.

2. **Map each failing CWV to its harm category.** LCP = loading. CLS = visual stability. INP = interaction responsiveness. Name the harm aloud: "Users are waiting too long for the main content to appear." This keeps you grounded in user experience rather than metric abstraction.

3. **Check whether the CWV score is from lab or field.** In Lighthouse alone, INP may not appear (it requires real interactions). PageSpeed Insights shows both lab and field data on the same page — the field data comes from CrUX. If they disagree significantly, trust field for "is this a real problem?" and lab for "where do I look?"

4. **Read TBT as a proxy for INP trouble.** If TBT is high (orange or red), that is a strong signal that main-thread congestion is the INP culprit. Confirm in CrUX or with a real-device interaction trace before committing to a fix.

5. **Use FCP and Speed Index for load-phase diagnosis.** A slow FCP almost always means TTFB or render-blocking resources. A high Speed Index with an acceptable FCP often means all content is loaded in a single burst rather than progressively.

6. **Do not optimize TTI in isolation.** TTI is noisy and no longer directly tied to a CWV. If TTI is high, check TBT and INP first — fixing those will typically improve TTI as a side effect.

---

## Produce the artifact

Fill in this reference table and keep it. The values below reflect the thresholds as documented on web.dev as of mid-2026; always verify against the current official docs before citing them formally.

| Metric | Full name | What it measures | Good threshold | Poor threshold | Lab / Field | Top root cause 1 | Top root cause 2 | CWV? |
|--------|-----------|-----------------|----------------|----------------|-------------|-----------------|-----------------|------|
| LCP | Largest Contentful Paint | Time until the largest above-fold element renders | ≤ 2,500 ms | > 4,000 ms | Both | Slow TTFB / unprimed CDN | Unpreloaded LCP image / render-blocking resources | Yes |
| CLS | Cumulative Layout Shift | Sum of unexpected layout shift scores (impact × distance) | ≤ 0.1 | > 0.25 | Both | Images/iframes without explicit dimensions | Late-injected above-fold content (ads, banners) | Yes |
| INP | Interaction to Next Paint | Latency of worst interaction → next paint, across full session | ≤ 200 ms | > 500 ms | Field only | Long JS tasks in event handlers | Forced synchronous layout in interaction handlers | Yes |
| FCP | First Contentful Paint | Time until first pixel of text or image renders | ≤ 1,800 ms | > 3,000 ms | Both (not CWV in field) | Render-blocking `<head>` resources | Slow TTFB | No |
| Speed Index | Speed Index | How quickly visible area fills in during load (video analysis) | ≤ 3,400 ms | > 5,800 ms | Lab only | No SSR / JS-gated render | Large render-blocking CSS | No |
| TBT | Total Blocking Time | Sum of blocking portions of long tasks between FCP and TTI | ≤ 200 ms | > 600 ms | Lab only (INP proxy) | Large synchronous JS bundles at load | Third-party scripts on main thread | No |
| TTI | Time to Interactive | Time until visually complete + 5 s main-thread quiet window | ≤ 3,800 ms | > 7,300 ms | Lab only | Heavy post-load JS execution | Third-party deferred-but-synchronous scripts | No |

**Note on the 75th-percentile rule for CWV:** For a page to pass a Core Web Vital in field data, at least 75% of real user sessions must record a "good" score for that metric. All three CWV (LCP, CLS, INP) must pass for the page to receive an overall "good" CWV assessment.

---

## Pitfalls

### Pitfall 1: Treating TBT as INP

The mistake: "My TBT is green, so my INP is fine."

The fix: TBT measures main-thread blocking *during load*, specifically between FCP and TTI. INP measures *all interactions across the full session*. A React app that hydrates quickly (low TBT) but runs expensive re-renders on every state update can have excellent TBT and terrible INP. Always check INP in CrUX or via the `web-vitals` library before closing the responsiveness investigation.

### Pitfall 2: Conflating FCP and LCP

The mistake: "FCP is fast, so loading is fine."

The fix: FCP fires on the first pixel of *anything* — it could be a one-word navigation link rendered before the hero image. LCP is the *largest* element, which is typically the thing the user came to see. A page can have FCP at 0.8 s and LCP at 5 s if a large unoptimized hero image loads late. Both metrics matter, but LCP is the one that reflects "did the main content arrive?"

### Pitfall 3: Using lab LCP as a field claim

The mistake: "Lighthouse shows LCP at 1.8 s, so our LCP is 1.8 s."

The fix: Lighthouse runs on one simulated device under one throttling condition. Real users have different devices, network conditions, geographic distances from your servers, and browser extensions. The field 75th-percentile LCP from CrUX is the number that matters for rankings and for actual user experience. Lab LCP is a diagnostic hypothesis. The distinction is the full subject of L05.

### Pitfall 4: Ignoring CLS during interaction

The mistake: Running Lighthouse and seeing CLS = 0.0, concluding visual stability is fine.

The fix: Lighthouse captures layout shifts during the synthetic page load. Shifts triggered by user interaction — opening an accordion, clicking a filter that reflows content — happen after load and may not appear in the lab score. CrUX CLS covers the full session, which is why field CLS sometimes surfaces problems that lab misses entirely. If users are complaining about content jumping, check field CLS and reproduce with real interaction.

### Pitfall 5: Optimizing a non-CWV metric thinking it affects rankings

The mistake: "We need to fix our Speed Index to improve SEO."

The fix: Speed Index is a Lighthouse-internal diagnostic metric. It affects the Lighthouse performance score, but it is not a Google Search ranking signal. Core Web Vitals (LCP, CLS, INP) are the ranking signals. Speed Index is useful for understanding *why* LCP might be slow, but optimizing Speed Index in isolation — without moving LCP, CLS, or INP in the field — will not change your search ranking.

### Pitfall 6: Misreading the CLS unit

The mistake: "Our CLS is 0.15 ms" (or other time-unit confusion).

The fix: CLS is dimensionless. It is a score derived from geometric proportions of the viewport, not a time measurement. The "good" threshold of 0.1 is just 0.1 — no unit. A CLS of 0.25 means roughly 25% of the viewport area shifted through 100% of the viewport height (or some equivalent combination). Treating it as milliseconds leads to misinterpretation of severity.

---

## Terms used

**Core Web Vitals (CWV):** The subset of web performance metrics that Google designates as ranking signals and page experience indicators. As of 2024 onward: LCP, CLS, INP.

**LCP (Largest Contentful Paint):** The render time of the largest visible image or text block in the viewport, measured from navigation start.

**CLS (Cumulative Layout Shift):** The sum of all unexpected layout shift scores during the page's lifetime. Each shift score = impact fraction × distance fraction.

**INP (Interaction to Next Paint):** The latency of the worst (or near-worst) user interaction during a page visit, measured from input to next paint. Replaced FID as a CWV in March 2024.

**FID (First Input Delay):** INP's predecessor metric. Measured only the input delay of the first user interaction. Deprecated March 2024.

**FCP (First Contentful Paint):** Time until the browser renders the first pixel of text, image, canvas, or SVG. Not a CWV, but a Lighthouse score component and CrUX diagnostic metric.

**Speed Index:** A Lighthouse-internal metric computed from video-frame analysis of how quickly the visible area fills in during load. Lab only.

**TBT (Total Blocking Time):** The sum of blocking portions (beyond 50 ms) of all long tasks between FCP and TTI. Lab only. The closest lab proxy for INP.

**TTI (Time to Interactive):** The time until the page is visually stable and the main thread is quiet for at least 5 consecutive seconds. Lab only.

**Long task:** Any main-thread task that takes longer than 50 ms. Long tasks block the browser from responding to input.

**75th-percentile rule:** CWV pass/fail is assessed at the 75th percentile of field sessions. Passing means 75% of real users experience a "good" score.

**CrUX (Chrome User Experience Report):** Google's dataset of real-world performance metrics aggregated from opted-in Chrome users. The source of field data in PageSpeed Insights and the basis for CWV ranking assessments.

**Impact fraction:** In CLS calculation, the percentage of the viewport area that a shifted element occupied in its combined before-and-after positions.

**Distance fraction:** In CLS calculation, the maximum distance any shifted element moved, expressed as a proportion of the viewport dimension.

---

## Going deeper

**Verify thresholds against the source.** The numbers in this lesson reflect web.dev documentation as of mid-2026, but Google has updated thresholds before (INP replaced FID in March 2024; threshold definitions have been refined). Before citing any threshold in a technical report or CI gate, read the current web.dev articles for each metric directly: `web.dev/articles/lcp`, `web.dev/articles/cls`, `web.dev/articles/inp`.

**Study the INP anatomy in detail.** INP has three internal phases: *input delay* (time from interaction until the event handler starts), *processing time* (the event handler itself), and *presentation delay* (time from handler completion to next paint). Understanding which phase is dominant in your INP breakdown determines the fix — they have completely different root causes and solutions.

**Next rung — L05: Lab vs Field — The CrUX Divergence.** This lesson introduced the lab/field distinction as a property of each metric. L05 makes it the central subject: why lab and field numbers routinely disagree, which one to trust for which decision, and how to use CrUX data to confirm or refute what Lighthouse is telling you. The single most important professional habit in web performance work lives in that lesson.
