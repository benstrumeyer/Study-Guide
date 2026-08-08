# Lesson 9: Measurement — Field RUM, Lab Profiling, and Attribution

> **The ground truth problem**: a clean lab profile means nothing if real users are suffering — field data is the only evidence that matters, and attribution is how you find out why.

**Tier:** Expert  ·  **Lesson handle:** A real app instrumented with the web-vitals library including attribution, a few days of captured field data, the single worst real-user metric reproduced in a throttled lab trace, and a written diagnosis naming the responsible element/interaction, whether it is first- or third-party, and the fix.

---

## Intuition

Imagine a doctor who has been treating a patient for months based purely on what the patient describes in the waiting room. The patient says they feel tired. The doctor prescribes iron supplements. The patient still feels tired. So the doctor tries a different supplement. Still tired. The problem, of course, is that the doctor has been guessing from reported symptoms rather than ordering a blood test. The blood test would reveal that the patient's thyroid is underactive — a finding that no amount of symptom-guessing would reach, because the surface presentation is the same for a dozen different conditions.

Performance optimization without field data is that doctor. You profile your page on your M2 MacBook on a 500 Mbps office connection, watch the waterfall come in at 1.1 seconds, run Lighthouse and see a green score, and conclude the page is fast. Meanwhile, a significant fraction of your actual users — the ones on mid-tier Android phones with two-year-old chipsets, sitting in a car park with intermittent 4G — are watching your Largest Contentful Paint come in at four and a half seconds. They are not imaginary. They are in your field data. But you cannot see them if you are not collecting field data.

The blood test for a web page is Real User Monitoring. It collects the vital signs — LCP, INP, CLS — from actual browsers, actual devices, actual network conditions, and actual interaction sequences that you never would have scripted. It tells you what is actually happening in your population, not what happens on your machine. And like a good blood panel, it does not just tell you the number is bad — with attribution data it names the cause, the organ, the specific marker that is out of range.

This lesson is about closing that gap: instrumenting the page correctly, reading the data as a distribution rather than a single number, understanding what makes the lab fundamentally blind to certain problems, and then using the lab as a precision tool to reproduce and diagnose a specific field failure you already know exists. The sequence matters: field first, then lab. Not lab first, then hope the field agrees.

---

## What's actually happening

### Real User Monitoring defined

Real User Monitoring is the practice of instrumenting actual visitor sessions to collect performance metrics from their real browsers, devices, networks, and interaction patterns. Unlike a synthetic lab run — which is one controlled load on one simulated device — RUM aggregates thousands or millions of individual data points across the full diversity of conditions your users actually experience.

The distinction matters enormously. A lab run is, by design, a best-case scenario: you control the device, you control the network profile, you control the starting state of the browser, and you reload the page fresh. Real users arrive from search results on a phone they have been using for two years with fifty tabs open, on a network that briefly drops packets, after following a link that means the browser has a warm DNS cache for some origins but not others. These are not edge cases. They are the normal. Your p75 field threshold — the bar Google uses to determine whether a Core Web Vital passes — is computed from these real experiences, not from your laptop.

RUM is the evidence layer. Everything else — Lighthouse scores, DevTools traces, bundle analysis — is the debugging layer. You use the evidence to know what is actually broken, and the debugging layer to understand why.

### The web-vitals library

Google publishes an open-source JavaScript library called `web-vitals` that measures LCP, INP, and CLS (and the supporting metrics FCP and TTFB) from real user sessions with the same logic the Chrome browser uses internally. This matters: using the library means your field numbers will be comparable to what Chrome UX Report and PageSpeed Insights show, because they share the underlying implementation.

The basic usage pattern is simple. You import the metric functions and register a callback that fires when each metric is ready to report:

```js
import { onLCP, onINP, onCLS } from 'web-vitals';

function sendToAnalytics(metric) {
  // Send metric.name, metric.value, metric.rating, and metric.id
  // to your analytics pipeline
}

onLCP(sendToAnalytics);
onINP(sendToAnalytics);
onCLS(sendToAnalytics);
```

Each callback receives a metric object with a `name` (e.g. `"LCP"`), a `value` (the raw measurement in milliseconds for LCP and INP, a unitless score for CLS), a `rating` (`"good"`, `"needs-improvement"`, or `"poor"`), and an `id` that uniquely identifies this metric instance for deduplication.

A critical timing nuance: metrics report at different moments. LCP is reported when the browser determines the largest contentful element has finished loading — typically shortly after the page becomes interactive. INP is reported on `visibilitychange` or `pagehide` because it accumulates across the whole session and the worst interaction may happen late. CLS accumulates across session windows and is similarly reported at unload. Your collection pipeline must handle reports that arrive when the user is navigating away, which is why beaconing strategy matters.

### Attribution: the upgrade that makes RUM debuggable

The base `web-vitals` library tells you that your LCP is 3.8 seconds. That is useful for knowing you have a problem. It does not tell you which element was the LCP, why it was slow, or what part of the pipeline caused the delay. For that you need attribution.

The library ships an attribution build (imported from `web-vitals/attribution`) that populates an `attribution` object on each metric. The attribution data is different for each metric, and each piece of it is a diagnostic clue:

**LCP attribution** includes `element` (a CSS selector identifying the LCP node), `url` (if it is an image, the image URL), `timeToFirstByte` (how long the document TTFB took), `resourceLoadDelay` (the gap between TTFB and when the LCP resource started loading — often caused by the preload scanner missing a dynamically injected image), `resourceLoadDuration` (how long the image itself took to download), and `elementRenderDelay` (how long after the resource loaded before the element actually painted — often caused by main-thread contention). These four numbers sum to the total LCP value, and each one points at a different fix.

```mermaid
flowchart LR
    A["Navigation start"] --> B["Time to First Byte<br/>(timeToFirstByte)"]
    B --> C["Resource Load Delay<br/>(resourceLoadDelay)"]
    C --> D["Resource Load Duration<br/>(resourceLoadDuration)"]
    D --> E["Element Render Delay<br/>(elementRenderDelay)"]
    E --> F["LCP painted"]
```
*The four attribution components sum to the total LCP value, and each one points at a different fix.*

**INP attribution** includes `interactionTarget` (a CSS selector for the element that was interacted with), `interactionType` (pointer or keyboard), and the three INP time components: `inputDelay` (how long the main thread was busy before the handler started), `processingTime` (how long the event handler ran), and `presentationDelay` (how long the render triggered by the interaction took). The attribution also includes `longAnimationFrameEntries`, which are the long animation frames that contributed to the delay — these point directly at the scripts running during the interaction, including third-party scripts.

```mermaid
flowchart LR
    A["User interaction<br/>(click or keypress)"] --> B["Input Delay<br/>(main thread busy)"]
    B --> C["Processing Time<br/>(handler runs)"]
    C --> D["Presentation Delay<br/>(render appears)"]
    D --> E["Next paint"]
```
*Each of the three phases names a different suspect, from main-thread contention to a slow handler to slow rendering.*

**CLS attribution** includes `largestShiftTarget` (the DOM node that moved the most), `largestShiftValue` (its contribution to the score), `largestShiftTime` (when it happened), and `loadState` (whether the shift happened during initial load or later, e.g. after a lazy-loaded element arrived). Knowing the exact node that shifted and whether it happened during load or in response to a late-arriving resource is usually sufficient to identify the fix immediately.

Using the attribution build looks like this:

```js
import { onLCP, onINP, onCLS } from 'web-vitals/attribution';

onLCP(({ name, value, attribution }) => {
  sendToAnalytics({
    metric: name,
    value,
    element: attribution.element,
    resourceLoadDelay: attribution.resourceLoadDelay,
    resourceLoadDuration: attribution.resourceLoadDuration,
    elementRenderDelay: attribution.elementRenderDelay,
    ttfb: attribution.timeToFirstByte,
  });
});

onINP(({ name, value, attribution }) => {
  sendToAnalytics({
    metric: name,
    value,
    interactionTarget: attribution.interactionTarget,
    interactionType: attribution.interactionType,
    inputDelay: attribution.inputDelay,
    processingTime: attribution.processingTime,
    presentationDelay: attribution.presentationDelay,
  });
});

onCLS(({ name, value, attribution }) => {
  sendToAnalytics({
    metric: name,
    value,
    largestShiftTarget: attribution.largestShiftTarget,
    largestShiftTime: attribution.largestShiftTime,
    loadState: attribution.loadState,
  });
});
```

This attribution data, aggregated across thousands of sessions, gives you a ranked list of specific causes rather than a vague performance score. You move from "INP is bad" to "the add-to-cart button click has a 280ms input delay caused by a third-party analytics script, in 83% of poor sessions."

### Beaconing: sending metrics without harming the page

There is a trap in naive metric collection: if you send your metrics data via a regular `fetch()` call and the user navigates away, the browser may cancel the request. More insidiously, if you beacon on `unload` or `beforeunload`, you can block the browser from being able to use the back-forward cache, which is itself a significant performance win for return visits.

The correct approach uses two mechanisms together. For metrics that report during page load (FCP, TTFB, sometimes LCP), you can use a simple `fetch()`. For metrics that report at session end (INP, CLS), you use `navigator.sendBeacon()`, which is specifically designed for this use case: it sends the request asynchronously, does not block navigation, does not cancel when the page unloads, and does not require keeping the page alive. The beacon has a size limit (typically around 64KB), but a small JSON payload with metric data is far below that.

The correct event to trigger your beacon is `visibilitychange` when the `document.visibilityState` becomes `"hidden"`. This fires reliably on mobile when a user switches apps, as well as on desktop tab switches and navigations. It is more reliable than `unload` (which does not fire on mobile) and does not block the back-forward cache.

```js
function sendToAnalytics(metric) {
  const body = JSON.stringify(metric);
  if (navigator.sendBeacon) {
    navigator.sendBeacon('/analytics', body);
  } else {
    fetch('/analytics', { body, method: 'POST', keepalive: true });
  }
}
```

The `keepalive: true` flag on the `fetch` fallback is the equivalent of sendBeacon for environments that do not support it — it tells the browser to continue the request even after the page unloads.

One more trap: do not add any significant computation inside your metric callbacks. If you do heavy processing (serialization, filtering, aggregation) synchronously in the INP callback, you are harming the very metric you are trying to measure. Keep callbacks lean. Do any enrichment asynchronously or server-side.

### Reading distributions, not averages

Once you have field data flowing, the single most important shift in how you read it is to stop looking at averages and start looking at percentiles. An average LCP of 2.2 seconds tells you almost nothing useful. It could mean every single user has a 2.2s LCP, or it could mean 90% of users have a 1.5s LCP and 10% have a 7-second LCP. The average is identical in both cases. The user experience is radically different.

The Core Web Vitals thresholds are specified at the 75th percentile (p75): at least three out of four visits must be in the "good" range for a page to pass. This is the number you optimize toward. But passing p75 is a floor, not a ceiling.

Look at your p95 and p99 as well. These are the people in the tail — the worst real experiences — and they are often on the devices and networks that matter most to equity: users in regions with slower infrastructure, users on older devices, users who cannot easily afford to upgrade. A passing p75 with a catastrophic p99 means you have satisfied Google's ranking signal while leaving your slowest users in misery. Whether that tradeoff is acceptable depends on who those slow users are relative to your product's purpose.

Operationally, watch p75 as your primary target and p95/p99 as health indicators. If p75 improves but p99 stays flat or gets worse, you have optimized the median at the expense of the tail — a common failure mode of changes that add complexity that slow devices disproportionately bear.

### Slicing by dimension

A global p75 number is often the least useful slice of your data. Regressions and wins almost always live in a specific dimension: a particular route, a device class, a country, a connection type.

The dimensions that matter most in practice:

**Route / page type**: A blog post and a checkout flow are different pages with different bottlenecks. Global INP averages that blend them obscure both. Instrument and track CWV per route.

**Device class**: The divide between high-end and low-end devices is enormous. A user on a flagship phone has multiple cores, a GPU with dedicated memory, and fast flash storage. A user on a sub-$150 Android phone from three years ago has a single-core equivalent effective performance budget, shared memory, and much slower storage. JavaScript parse-and-compile times alone can differ by a factor of four or five. If your INP is failing on slow devices and passing on fast ones, optimizing your MacBook trace will not help.

**Country and connection**: Users in regions with higher latency or lower bandwidth see TTFB and LCP affected by network conditions you cannot reproduce in a local lab run without explicitly throttling. A passing global LCP p75 can coexist with a failing LCP p75 in a specific country where your CDN coverage is thinner.

**First-visit versus return-visit**: First visits pay the cold-cache cost — no cached assets, no preconnects already open, no service worker pre-cached content. Return visits may load almost entirely from cache. If you are optimizing primarily from first-visit lab runs but a large fraction of your traffic is return visits, you are missing the picture.

Your analytics pipeline should tag each beacon with enough dimensions to slice on at least route, device class (derived from the User-Agent string or the `navigator.hardwareConcurrency` value, which is a rough proxy), and country. With those three dimensions you can isolate almost any regression.

### The central expert problem: clean lab, failing field

Here is the scenario every experienced performance engineer encounters eventually. You load the page in DevTools with CPU 4x slowdown and Fast 3G. Lighthouse scores 82. LCP is 1.9 seconds. You ship the change, wait two days for field data to accumulate, and your INP p75 is 340ms — firmly in the "poor" range. Your lab said nothing was wrong. What happened?

This gap is not a mystery. It is the predictable result of what a lab run structurally cannot see.

**Device diversity**: A 4x CPU throttle in DevTools simulates a slower CPU, but the throttle is applied as a multiplier on your development machine's clock speed. A 4x throttle on an M2 MacBook produces something closer to a mid-tier phone, not a bottom-quartile Android. Your actual slow users are on devices that are slower still — and more importantly, they are running your JavaScript on a device where garbage collection pauses, memory pressure, and thermal throttling interact in ways a desktop CPU throttle cannot replicate.

**Real interaction sequences**: Your lab run tests one page load in isolation from a clean state. Real users navigate from other pages, have other tabs consuming memory, and interact with the page in sequences you did not predict. They click the autocomplete dropdown while a background data fetch is still completing. They resize the window while a carousel is mid-animation. These interactions create main-thread contention patterns that never appear in a synthetic test.

**Warm-cache return visits**: A lab run is always a cold cache, fresh page load. Real return visits may have all assets cached, which changes which resources are blocking and where the bottleneck moves. An LCP that is slow on first load due to network can be fast on return load but then become slow again because the LCP element is now a dynamically rendered component that waits for hydration.

**Third-party variance**: Your lab run hits the third-party CDN from your office network at 10 AM. Real users hit it from all geographies, at all times of day, including when that CDN has elevated latency in a specific region, or when a third-party ad auction adds 200ms to its bidding time. This variance is invisible in a lab run unless you specifically test for it.

**Genuine network conditions**: A network throttle preset simulates a specific bandwidth and latency, but real 4G is not a smooth bandwidth cap. It is bursty, variable, and sometimes briefly drops to zero. A packet loss rate of a few percent can cause TCP retransmits that add unpredictable latency to resource loads. These tail cases push users into slow experiences that no smooth throttle setting reproduces.

Understanding this gap is not a reason to distrust your lab tools. It is a reason to understand their correct role: the lab is a reproduction and diagnosis environment. It is not the evidence collector. Field data collects the evidence. The lab reproduces specific failures you have already identified in the field.

### Controlled lab investigation: reproducing a field report

Once your field data tells you that, for example, INP p75 on the product detail page on mid-tier Android devices is 380ms, with the worst interactions being taps on the "Add to cart" button, with a median input delay of 180ms and a median processing time of 120ms — now you open DevTools with a specific hypothesis to test.

The protocol for a controlled reproduction:

**CPU and network throttling**: Open DevTools Performance panel. Set CPU throttling to 4x or 6x (experiment to match the severity of what your field data shows). Set network to a preset that matches the connection type your affected users are on — if they are on 4G, use the Slow 4G preset. You are not simulating average conditions; you are trying to reproduce the worst-affected slice.

**Record an interaction trace**: Start a performance recording. Perform the exact interaction that your attribution data named — click the "Add to cart" button, as naturally as you would as a user. Stop recording. You now have a flame chart of everything that happened during that interaction.

**Read the interaction track**: In a modern DevTools Performance panel, interactions are shown as a dedicated track. Find the interaction event that corresponds to your button click. It will show the total duration and, if you look at the main thread below it, you can see the tasks that were running during the input delay, the event handler execution during processing time, and the rendering work during presentation delay.

**Walk the flame chart for input delay**: If input delay is large, there was a long task running on the main thread when the click arrived. Find that task in the flame chart — it will be a wide bar immediately before the event handler. Walk down its call stack by clicking into it. This is where you will find the function responsible: it might be your own JavaScript (a large render cycle, a filter over a big list), or it might be a third-party script (an analytics event flush, an ad library polling).

**Check layout-shift regions for CLS**: If CLS is your problem metric, record a trace and look for layout shift events in the Experience track. Each shift shows which elements moved and by how much. The attribution data from your field RUM will have already named the `largestShiftTarget` — use the DevTools Elements panel to find that node and understand why it moved. Was it a late-loading image without a reserved size? A lazy-loaded ad slot? An injected cookie banner?

**Coverage tool for unused code**: Open the Coverage tool (from the DevTools command palette). Record a page load and interaction sequence. The tool shows you what percentage of each JavaScript and CSS file was actually executed. Files with 70–90% unused code are candidates for code splitting or removal. This is especially useful when your LCP `elementRenderDelay` is large — it often means the main thread was busy parsing and compiling JavaScript during what should have been paint time.

### First-party versus third-party attribution

One of the most practically important — and most commonly skipped — steps in a performance investigation is determining whether the problem is in code you own or code from a vendor. This determines everything: who fixes it, how fast it can be fixed, and whether the fix is "change this function" or "negotiate with a vendor or remove their tag."

Your INP attribution data will include `longAnimationFrameEntries`. Each entry has a list of scripts that contributed to the long frame. Scripts served from your own origin are first-party. Scripts served from external domains (ad platforms, analytics vendors, A/B testing tools, customer data platforms, live chat widgets) are third-party. If the dominant contributors are third-party scripts, the fix is not in your codebase — it is in vendor configuration, tag management, or the decision to remove the tag.

To isolate first-party cost from third-party cost in a lab trace, DevTools supports URL blocking. In the Network panel, you can right-click any request and block its URL pattern. Alternatively, Lighthouse has a `blockedURLPatterns` option you can use in a programmatic audit. The technique is: run a baseline trace, then run a second trace with all third-party script patterns blocked, and compare the INP and LCP numbers. The difference is the cost attributable to third parties.

This is not an academic exercise. Teams frequently spend weeks optimizing their own JavaScript only to discover that a single third-party script is responsible for 60% of their INP budget. The attribution data makes this visible; blocking is how you confirm it. Once confirmed, the conversation with the business becomes factual: "This vendor's script costs our users Xms of input delay. We need to either work with the vendor to improve it, load it with different timing, or evaluate whether the business value justifies the cost."

A particularly common first-party failure mode in the INP attribution data is a large processing time concentrated in framework rendering. If you see 80ms of processing time every time a user interacts with a search box, and the flame chart shows React reconciling a large component tree on each keystroke, the fix is memoization, debouncing, or virtualization — all within your codebase. The attribution data's `interactionTarget` selector will name the input element; the processing time component will quantify what the handler cost; the flame chart will name the function.

---

## The workflow (copy this)

Follow this sequence in full. Starting at step 4 without completing steps 1–3 is the most common expert mistake.

1. **Install the web-vitals attribution build.** Add `web-vitals` to your project. Import from `web-vitals/attribution`. Register callbacks for `onLCP`, `onINP`, and `onCLS`.

2. **Instrument your beacon.** Send attribution fields for each metric to your analytics endpoint using `navigator.sendBeacon` on the `visibilitychange` (hidden) event. Tag each beacon with route, a device-class signal, and country (from server-side GeoIP or a header). Keep the callback lean — no heavy computation.

3. **Collect for a meaningful window.** Wait at least 48–72 hours before drawing conclusions. You need enough volume that p75 and p95 are stable (not jumping with each new session). For low-traffic pages, you may need a week. Do not act on a p75 derived from twenty data points.

4. **Find the worst real metric and its slice.** Query your analytics by metric, percentile, and dimension. Identify the metric with the worst p75 relative to its threshold. Then slice: which route, which device class, which country? The intersection of metric + route + device class is your investigation target. Note the attribution fields for the worst sessions in that slice: which element (LCP), which interaction and its time breakdown (INP), which node (CLS).

5. **Open DevTools with a hypothesis.** You are not exploring. You know the interaction target, the metric component breakdown, and roughly what device class is affected. Set CPU throttle to match the affected device tier. Set network throttle to match the connection type. Navigate to the specific route.

6. **Reproduce the field failure in a trace.** Record a performance trace while performing the exact interaction named in your attribution data. Confirm you can reproduce a similar value to the field p75. If the lab cannot reproduce it at all, increase throttle severity or check whether the issue is conditional on state you are not replicating.

7. **Walk the flame chart.** Find the interaction event. Identify which phase (input delay, processing, presentation) dominates. Walk down the call stack of the responsible task. Note which scripts are contributing.

8. **Run a third-party isolation test.** Block all third-party URL patterns and repeat the trace. Compare the two numbers. Attribute the delta to third-party cost.

9. **Write your diagnosis.** One written paragraph: the metric, the route, the device class, the responsible element or interaction, whether it is first- or third-party, the phase breakdown, the specific function or script responsible, and the proposed fix. This is the artifact.

10. **Fix and verify in field.** Ship the fix. Wait 48–72 hours. Verify the p75 in the same slice moved in the right direction. Repeat.

```mermaid
flowchart TD
    S1["1. Install web-vitals<br/>attribution build"] --> S2["2. Instrument beacon<br/>(sendBeacon on visibilitychange)"]
    S2 --> S3["3. Collect 48-72+ hours"]
    S3 --> S4["4. Find worst metric + slice"]
    S4 --> S5["5. Open DevTools<br/>with a hypothesis"]
    S5 --> S6["6. Reproduce field failure<br/>in a trace"]
    S6 --> S7["7. Walk the flame chart"]
    S7 --> S8["8. Run third-party<br/>isolation test"]
    S8 --> S9["9. Write diagnosis"]
    S9 --> S10["10. Fix and verify in field"]
```
*Starting at step 4 without completing steps 1-3 is the most common expert mistake.*

---

## Produce the artifact

The artifact is a diagnosis document and the instrumentation code that enabled it. Here is the template:

```markdown
## Performance Diagnosis — [Date]

### Field observation
- **Metric**: INP (or LCP / CLS)
- **Page / route**: /product/:id
- **Device slice**: Mid-tier Android (hardwareConcurrency ≤ 4)
- **Country**: [Country]
- **Field p75**: 380ms  (threshold: 200ms — POOR)
- **Field p95**: 640ms
- **Attribution (median of poor sessions)**:
  - Interaction target: `button[data-action="add-to-cart"]`
  - Input delay: 180ms
  - Processing time: 120ms
  - Presentation delay: 80ms
  - Top script in longAnimationFrameEntries: [vendor script URL or own bundle chunk]

### Lab reproduction
- **DevTools CPU throttle**: 6x
- **DevTools network throttle**: Slow 4G
- **Reproduced INP**: 350ms (close to field p75 — confirmed)
- **Flame chart finding**: [describe the specific long task visible before the handler]

### First-party / third-party isolation
- **With third-party scripts blocked**: INP = 190ms
- **Attribution**: ~160ms of input delay is caused by [vendor name] script polling
- **Conclusion**: Third-party

### Proposed fix
[Remove / defer / negotiate async execution of vendor script.
OR: Memoize component X to reduce processing time.
OR: Add width/height to image Y to eliminate CLS.]

### Owner
[Name or team — first-party: you; third-party: vendor/tag management team]
```

---

And the instrumentation code to produce the field data in the first place:

```js
// web-vitals-instrumentation.js
import { onLCP, onINP, onCLS } from 'web-vitals/attribution';

function sendMetric(payload) {
  const body = JSON.stringify(payload);
  if (navigator.sendBeacon) {
    navigator.sendBeacon('/api/metrics', body);
  } else {
    fetch('/api/metrics', { method: 'POST', body, keepalive: true });
  }
}

onLCP(({ name, value, rating, attribution }) => {
  sendMetric({
    name,
    value,
    rating,
    route: window.__route ?? location.pathname,
    element: attribution.element,
    url: attribution.url,
    timeToFirstByte: attribution.timeToFirstByte,
    resourceLoadDelay: attribution.resourceLoadDelay,
    resourceLoadDuration: attribution.resourceLoadDuration,
    elementRenderDelay: attribution.elementRenderDelay,
  });
});

onINP(({ name, value, rating, attribution }) => {
  sendMetric({
    name,
    value,
    rating,
    route: window.__route ?? location.pathname,
    interactionTarget: attribution.interactionTarget,
    interactionType: attribution.interactionType,
    inputDelay: attribution.inputDelay,
    processingTime: attribution.processingTime,
    presentationDelay: attribution.presentationDelay,
    // Include the top contributing script if available
    topScript: attribution.longAnimationFrameEntries?.[0]?.scripts?.[0]?.sourceURL ?? null,
  });
});

onCLS(({ name, value, rating, attribution }) => {
  sendMetric({
    name,
    value,
    rating,
    route: window.__route ?? location.pathname,
    largestShiftTarget: attribution.largestShiftTarget,
    largestShiftValue: attribution.largestShiftValue,
    largestShiftTime: attribution.largestShiftTime,
    loadState: attribution.loadState,
  });
});
```

---

## Pitfalls

**Pitfall 1: Trusting the lab over the field**
The tell: you ship a Lighthouse score improvement and declare the page faster, without waiting for field data to confirm. The next sprint's field data shows no change or a regression.
Fix: Treat lab scores as hypotheses, not conclusions. The only evidence of user impact is field data moving in the right direction after the change ships. Build a habit of "ship, wait, verify in field" before claiming a win.

**Pitfall 2: Optimizing the average**
The tell: you look at mean INP across all sessions, see it improve, and call the work done. A week later a user complains the page is unresponsive on their phone.
Fix: Never optimize an average. Always work with p75 as your primary target and monitor p95/p99 as health indicators. Improvements that help the mean but worsen the tail are often regressions in disguise — they typically shift easy cases to "great" while ignoring the hard cases where users are suffering most.

**Pitfall 3: Ignoring the tail**
The tell: p75 passes the threshold. p95 is three times the "poor" boundary. You ship and move on.
Fix: Set a secondary alert on p95 or p99. While the primary SLO is p75 (it is what Google's algorithm uses), your p99 users are real people. If your p99 LCP is eight seconds, roughly one in a hundred visitors is staring at a blank page for eight seconds. That is not acceptable for most products even if the p75 passes.

**Pitfall 4: Attributing without isolating third parties**
The tell: you identify a large input delay in your INP attribution data, spend two weeks rewriting your event handler architecture, ship the change — and the field p75 barely moves. The problem was a third-party script you never isolated.
Fix: Before any first-party optimization work, run the third-party isolation test (block all third-party URLs in a lab trace, compare INP numbers). If the improvement with all third-party scripts blocked is larger than the improvement you are planning to make first-party, start with third-party investigation.

**Pitfall 5: Sampling so thin that the tail is invisible**
The tell: you sample 1% of sessions to reduce data volume and storage costs. Your p99 is computed from a handful of data points and jumps wildly between days with no corresponding real change.
Fix: Statistically, the tail requires more samples than the median to be stable — the p99 of a 1% sample of 10,000 users is computed from about 10 data points, which is too few to trust. Use a higher sample rate (5–10%) for CWV metrics, which are lightweight to collect and store. If storage cost is a real constraint, apply higher sampling to known-poor slices (slow devices, specific routes) where you need the resolution most.

**Pitfall 6: A beacon that harms the metric it measures**
The tell: after instrumenting with web-vitals, your field INP p75 worsens slightly. Your own metric collection is a contributing factor.
Fix: Never do synchronous heavy work in a web-vitals callback. No JSON serialization of large objects, no array filtering, no DOM reads. Keep callbacks to a single lean `sendBeacon` call. Prepare the payload data asynchronously if you need enrichment. Test your instrumentation's own overhead by profiling a page with and without the instrumentation and comparing INP values.

---

## Terms used

- **Real User Monitoring (RUM)**: Instrumenting actual visitor sessions to collect performance metrics from their real browsers, devices, and network conditions — as opposed to synthetic lab measurements.

- **web-vitals library**: Google's open-source JavaScript library that captures LCP, INP, and CLS in real user sessions using the same implementation Chrome uses internally; the attribution build adds diagnostic detail to each metric.

- **Attribution data**: The diagnostic detail accompanying a field metric: for LCP, which element and the four time components; for INP, which interaction element and the three time components plus contributing scripts; for CLS, which node shifted and when.

- **Beacon (sendBeacon)**: A browser API for sending small data payloads (typically performance metrics) to an analytics endpoint asynchronously without blocking page unload or harming the back-forward cache.

- **75th percentile (p75)**: The Core Web Vitals threshold: at least three out of four real visits must be in the "good" range for a metric to pass; this is the primary optimization target.

- **Percentile tail (p95/p99)**: The slow end of the distribution representing the worst real experiences; a passing p75 can coexist with a catastrophic tail hiding miserable real users.

- **Largest Contentful Paint (LCP)**: The loading vital — time until the largest image or text block in the viewport finishes rendering; the felt harm is staring at a blank page or spinner.

- **Interaction to Next Paint (INP)**: The responsiveness vital — latency from a discrete user interaction to the next visual update; composed of input delay, processing time, and presentation delay.

- **Cumulative Layout Shift (CLS)**: The stability vital — a score for unexpected movement of already-painted content; the felt harm is content lurching so you mis-tap.

- **Input delay**: The INP component where the main thread was busy when the user acted, so the handler could not start promptly.

- **Processing time**: The INP component measuring how long the event handler itself ran.

- **Presentation delay**: The INP component measuring how long the render triggered by the interaction took to appear.

- **Flame chart**: The DevTools Performance visualization of the call stack over time; used to find the long task and walk down to the responsible function.

- **Long task**: Any task occupying the main thread for more than approximately 50 milliseconds, during which the browser cannot respond to user input.

- **CPU and network throttling**: DevTools settings that simulate slower devices and connections so a lab trace reproduces what slower real users experience.

- **blockedURLPatterns**: A DevTools and Lighthouse mechanism to block specific URL patterns during a run, used to isolate first-party cost from third-party scripts.

- **Coverage tool**: The DevTools panel that quantifies unused CSS and JavaScript shipped to the page, surfacing waste to trim.

- **First-party vs third-party weight**: The distinction between code you own and can optimize versus vendor scripts you can only negotiate or remove, governing both budget policy and investigation routing.

- **Lab data**: Performance from one synthetic, controlled, repeatable load — ideal for reproducing and debugging but hypothetical.

- **Field data**: Performance from real users in their real conditions, aggregated over time; the ground truth that ultimately matters.

- **Core Web Vitals (CWV)**: Google's three user-centric metrics (LCP, INP, CLS), each mapping to a distinct moment a real user feels something go wrong.

---

## Going deeper

**Read:**
- The web-vitals library README and attribution documentation (the GitHub repo is the authoritative source for the current attribute shapes; they evolve with browser API changes).
- The web.dev articles on "Debug performance in the field" and "Debug INP with Long Animation Frames" — these walk through the same attribution patterns this lesson covers using concrete before/after examples.
- The Chrome User Experience Report documentation to understand how Google aggregates your field data and what it considers a "origin-level" versus "URL-level" assessment.

**Practice:**
- Instrument a real app (even a side project) with the attribution build. Connect it to any analytics sink that lets you query percentiles (even a simple database you query with SQL). Wait 72 hours. Query p75, p95, p99 by route. Find the single worst number and trace it to its attribution fields.
- Run a controlled third-party isolation experiment: profile a page with all third-party scripts blocked versus unblocked. Write down the before/after numbers for LCP and INP. This exercise alone reveals more than most teams know about their vendor costs.
- Practice reading flame charts under throttle until it feels natural. The cognitive overhead of flame chart reading is the main barrier for most developers; it drops sharply after five or ten real sessions of use.

**Bridge to Rung 10 — A Performance Culture That Holds the Line:**
Measuring, attributing, and fixing one regression is satisfying. It is also temporary. In a team of five engineers shipping daily, one fixed regression will be followed by three new ones unless something structural prevents them from shipping. Rung 10 is about making what you learned in Rung 9 durable: turning your measured baselines into enforced budgets, putting those budgets in CI so regressions fail before they reach users, designing systems that are fast by construction so the default choice is the fast choice, and building the prioritization and review practices that keep performance work visible and funded across a full product cycle. The measurement skills you developed here are the evidence layer that Rung 10's culture layer sits on top of — without them, a performance culture has no feedback loop and no way to know whether its work is succeeding.
