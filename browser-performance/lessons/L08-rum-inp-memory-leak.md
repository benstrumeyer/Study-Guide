# RUM, INP percentiles & memory leaks

> Real User Monitoring tells you what real users experience — not what your laptop experienced in a clean Chrome tab — and the right percentile is everything; SPA memory leaks are the silent drain that degrades that experience over a session.

## Intuition

**RUM and percentiles:** Imagine you run a restaurant and you want to know how long customers wait for food. You could time a thousand tables and compute the average — but if 1 in 4 customers waited 45 minutes while everyone else waited 10, the average of ~18 minutes hides a disaster. The p75 (75th percentile) tells you: "what's the wait time at which 75% of customers were already served?" That's the number that captures whether your *typical* user had a good experience, without the long tail pulling the honest answer away.

Google uses the p75 of INP across real visits as the official Core Web Vitals threshold. The mean would be gamed by a few lightning-fast bot visits; p75 can't be.

**Memory leaks:** Picture a hotel where each guest gets a room key card. When they check out, the front desk marks the room "available" — but a broken script keeps a photocopy of every key card ever issued in a filing cabinet. The room is never re-occupied, the cabinet fills up, and eventually the hotel runs out of rooms. That filing cabinet is a global `Map` holding strong references to detached DOM nodes; the GC is the hotel's room-recycling process, which can't run because the Map still "holds the key."

## What's actually happening

### INP and why percentiles matter

**Interaction to Next Paint (INP)** is the Core Web Vitals metric that replaced FID in 2024. It measures the worst interaction latency during a page visit: from the moment a user taps, clicks, or presses a key until the browser paints the visual response. The breakdown:

- **Input delay** — how long the main thread was busy before even starting to handle the event (long tasks are the culprit).
- **Processing time** — your event handler running.
- **Presentation delay** — time for the browser to commit the paint.

Because INP is measured *per visit* (worst interaction of the session), you aggregate across thousands of visits and report the **p75** — the value at or below which 75% of visits fall. The thresholds: ≤ 200 ms is Good, ≤ 500 ms is Needs Improvement, > 500 ms is Poor.

**Field data vs lab data:**
- *Lab* (Lighthouse, WebPageTest): you control the device, network, and script of interactions. Repeatable, great for catching regressions in CI. Doesn't reflect real users.
- *Field* (CrUX, your own RUM): real devices, real connections, real interaction patterns. Non-deterministic and can't be reproduced, but it's the truth. CrUX is Google's aggregated field dataset; your own RUM is faster and can be segmented (by country, device class, user cohort).

**Third-party audit:** Scripts you don't control (ads, analytics, A/B test SDKs, chat widgets) run on your main thread. They cause long tasks that inflate input delay. A good RUM setup includes `PerformanceObserver` on `longtask` entries so you can attribute slow interactions to a specific third-party origin via the `PerformanceResourceTiming` initiator.

### SPA memory leaks

Modern SPAs never do a full page reload between routes — the JavaScript heap accumulates across the entire session. The most common leak pattern: **a global collection holds a strong reference to DOM nodes that have been unmounted**.

When a node is removed from the document (`el.remove()`, framework unmount), the GC *can* collect it — but only if nothing else holds a reference. A global `Map`, a closure captured by an event listener, a framework store, or even a DevTools console variable (!) can keep the node alive.

**Detached DOM nodes** are nodes that exist in the JavaScript heap but are not attached to the live document tree. They show up in a DevTools heap snapshot under the "Detached" filter. To find the leak:

1. Open DevTools → Memory tab.
2. Take a baseline snapshot.
3. Perform the leaky action N times (navigate, open modal, etc.).
4. Take a second snapshot and select "Comparison" view.
5. Sort by "Delta" — nodes that grew are candidates. Filter by "Detached HTMLElement".
6. Click a node to see its **retaining path** — the chain of references keeping it alive.

**The fix:** Use `WeakRef` (or `WeakMap`) for caches that map keys to DOM nodes. A `WeakRef` doesn't prevent GC; if the node has no other strong references, it's collected, and `weakRef.deref()` returns `undefined` on the next access.

```ts
// Before (leaks)
const cache = new Map<string, HTMLElement>();
cache.set(route, el); // el lives forever

// After (GC-safe)
const cache = new Map<string, WeakRef<HTMLElement>>();
cache.set(route, new WeakRef(el));
const cached = cache.get(route)?.deref(); // undefined if collected
```

## Walkthrough

The demo has two tabs.

### Tab 1 — RUM & INP percentiles

Click **"Stream RUM"** to start a simulated firehose of interaction timings (one sample every ~600 ms). Each sample has a realistic distribution: ~60% fast (40–140 ms), ~25% medium (150–350 ms), ~15% slow outliers (400–1000 ms) — matching real-world INP shapes where most interactions are fine but a tail is not.

The scoreboard shows four values live:
- **p50** — half of users saw this or better.
- **p75 INP** — the official CWV metric, highlighted with the Good / Needs Improvement / Poor color rating.
- **p95** — the tail; important for SLA monitoring, but not the CWV threshold.
- **Mean** — shown to contrast: watch it stay lower than p75 while the "poor" interactions accumulate.

The **histogram** shows the five INP buckets (0–100, 100–200, 200–300, 300–500, 500+). The bucket containing your current p75 turns amber so you can see where the distribution is centered.

**"One interaction"** adds a single sample so you can study individual data points without the stream.

The key lesson: if you only watched the mean, you'd declare victory while 25% of users experience an interaction over 500 ms.

### Tab 2 — Memory leak + heap snapshot

Toggle between **Leaking** (global `Map`) and **Fixed** (`WeakRef` cache). Then click **"Navigate"** several times to simulate SPA route transitions.

In **Leaking** mode, each navigation adds two detached DOM nodes (`<div>` and `<ul>`) to the heap — they're unmounted from the document but the global `routeCache` Map keeps a strong reference. After 3+ navigations, a red callout appears explaining the retaining path. Click **"Heap snapshot"** to see the simulated snapshot: detached nodes highlighted in red, showing their label and byte size. The total detached bytes grow unboundedly.

In **Fixed** mode, the same navigation cycle uses `WeakRef`. Old nodes are not retained by the cache; the heap stays flat. The snapshot shows only live, attached nodes. After 3+ navigations, a green callout confirms no leak.

The code snippet above each simulation shows the exact before/after change — the only diff is `Map<string, HTMLElement>` → `Map<string, WeakRef<HTMLElement>>`.

## Tools

- **`PerformanceObserver` + `event` entry type** — the browser API that measures real INP. Fires after the browser paints following an interaction. Use it in your own RUM script: `new PerformanceObserver(list => sendBeacon('/rum', list.getEntries())).observe({ type: 'event', buffered: true, durationThreshold: 16 })`.
- **`navigator.sendBeacon`** — the right way to ship RUM data. Unlike `fetch`, it survives page unload and doesn't block navigation. Use it in `visibilitychange` / `pagehide` handlers.
- **Chrome CrUX (Chrome UX Report)** — Google's field dataset, updated monthly, query via BigQuery or PageSpeed Insights API. Use it to understand your p75 INP across the real Chrome population, segmented by country or device.
- **`web-vitals` library (Google)** — `import { onINP } from 'web-vitals'` gives you a production-ready INP measurement with correct attribution, including the interaction target and type. Use in every production app.
- **DevTools → Performance panel** — record an interaction and read the flame chart: input delay is the gap before the event handler fires; long tasks show as red-bordered bars on the main thread. Use it to find *what* is causing input delay (a third-party script, a layout recalc, a React render).
- **DevTools → Memory → Heap snapshot** — take two snapshots and diff them to find detached nodes. Use "Retainers" panel to trace the exact reference chain holding a leaked node. The most powerful tool for diagnosing SPA leaks.
- **DevTools → Memory → Allocation instrumentation on timeline** — records allocations in real time as you interact; shows which call stacks allocated memory that was never freed. Use when heap snapshots show growth but the retaining path isn't obvious.
- **`WeakRef` / `WeakMap`** — JS language primitives for GC-safe references. `WeakMap` keys are weak (perfect for DOM-node-keyed side-channel data); `WeakRef` wraps any object with a `.deref()` that returns `undefined` after GC. Use when your cache should not prevent collection.
- **`FinalizationRegistry`** — lets you register a cleanup callback that fires *after* a WeakRef target is collected. Use to evict stale map entries or log when a node is GC'd in development.
- **Lighthouse (lab)** — automated lab audit scoring INP via synthetic interaction injection. Use in CI as a regression gate; understand it reflects lab conditions, not your p75 field INP.
- **WebPageTest** — richer lab environment with filmstrip, waterfall, and custom scripting. Use when Lighthouse doesn't give enough detail about the loading sequence contributing to INP.
