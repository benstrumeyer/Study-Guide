# Lighthouse & Core Web Vitals

> Three numbers — LCP, CLS, INP — tell you whether a page feels fast and stable to real users; Lighthouse measures them so you know exactly what to fix.

## Intuition

Imagine you are waiting for a bus. Three things determine whether the experience was good:

- **LCP (Largest Contentful Paint)** — how long until the bus actually arrives and you can board. If it takes 8 seconds you are frustrated regardless of anything else.
- **CLS (Cumulative Layout Shift)** — you step forward to board and the door moves. Then it moves again. That lurching, shifting feeling is layout shift: content that was already painted jumps to a new position because something loaded late and shoved it.
- **INP (Interaction to Next Paint)** — you press the "door open" button and nothing happens for 600 ms. Interaction to Next Paint measures how long the page takes to visually respond after any click, key press, or tap.

All three are in the user's interest: fast first paint, stable layout, responsive input. Google weights them heavily in search ranking precisely because they correlate with users staying on the page.

## What's actually happening

**LCP** measures the render time of the largest image or text block visible in the viewport when it first becomes stable. The main causes of slow LCP are:

- Large, uncompressed images (JPEG at full resolution, no WebP/AVIF)
- Images that share bandwidth with other below-fold images that should be lazy-loaded
- Render-blocking resources (scripts/stylesheets) that delay when the browser even starts painting

The fix is usually: serve the hero image at the correct display size, encode as WebP, and add `loading="lazy"` to every image the user cannot see on first paint.

**CLS** measures how much visible content shifts during the page's life. Each shift is scored as `(fraction of viewport affected) × (distance fraction moved)`. Scores accumulate; the threshold for "good" is ≤ 0.1. The classic cause: a banner, ad, or image loads after the surrounding text has painted, and since no space was reserved, the browser re-flows everything. The fix is always to reserve the space before the content loads — with a fixed height, `min-height`, or CSS `aspect-ratio` — so the layout is stable from the first paint.

**INP** replaced FID in 2024 as the responsiveness Core Web Vital. It measures the longest time from any user interaction to when the browser paints the next frame in response. The culprit is almost always a **long task** on the main thread — JavaScript that runs synchronously for hundreds of milliseconds, blocking the browser from doing anything else, including responding to clicks. The fix is breaking the work into smaller chunks and yielding between them (via `setTimeout(fn, 0)`, `scheduler.postTask`, or `requestIdleCallback`).

**Lighthouse** is Google's open-source automated auditing tool. It runs in Chrome DevTools, as a CLI, or via CI. It simulates a mid-tier mobile device on a throttled network, runs the page, measures the three CWVs (and others), and produces a 0–100 performance score using a weighted blend:

| Metric | Weight |
|---|---|
| LCP | 25 % |
| TBT (Total Blocking Time, proxy for INP in lab) | 30 % |
| CLS | 25 % |
| FCP (First Contentful Paint) | 10 % |
| Speed Index | 10 % |

## Walkthrough

The demo presents a simulated "broken page" with four fixable problems. Each toggle represents one real code change and moves the corresponding metric toward its "good" threshold.

**Fix 1 — Add `loading="lazy"` to below-fold images.**
In a real page you add the `loading="lazy"` attribute to every `<img>` the user cannot see on first paint. The browser stops fetching those images immediately and only starts when they scroll close to the viewport. This frees bandwidth for the LCP hero image. In the demo it drops LCP by ~1.8 s.

**Fix 2 — Serve the hero image at the correct size as WebP.**
The original page serves a full-resolution 4 MB JPEG. After the fix, the image is resized to the display dimensions and encoded as WebP, cutting the transfer to ~400 KB. This is the biggest single LCP win — ~3.6 s in the simulation — because the browser simply finishes downloading it faster.

Together, fixes 1 and 2 take LCP from 8.2 s (poor) to a sub-2.5 s result (good). You can apply them independently to see which contributes more.

**Fix 3 — Reserve space for the late-loading banner.**
The broken page inserts a promotional banner after the page first paints; it shoves the article content down, producing a CLS of 0.42 — deep in "poor" territory. The fix adds `min-height` (or `aspect-ratio`) to the banner container so the browser reserves that space in the initial layout. No shift occurs. CLS drops from 0.42 to 0.02 (good).

**Fix 4 — Break up the long click handler.**
The broken page runs a 600 ms synchronous loop every time the user clicks, blocking the main thread for the entire duration. INP = 620 ms (poor). The fix splits the work into small chunks with `setTimeout(fn, 0)` pauses between them so the browser can paint a response frame after each chunk. INP drops to ~45 ms (good).

Use **"Fix all"** to watch each fix apply in sequence at 700 ms intervals — the performance score climbs from the low teens to ~97. Use **"Reset"** to start over. Clicking any row while it's active expands a short explanation of why that specific fix works.

## Tools

- **Lighthouse (Chrome DevTools → Lighthouse tab)** — run a full audit against your page; shows the performance score, CWV values, and specific "opportunities" (which images are unoptimised, which scripts are blocking, etc.). Use it as the starting diagnosis for any performance work.
- **Lighthouse CLI (`npx lighthouse <url>`)** — run the same audit in a terminal or CI pipeline; output as JSON for automated budget checks.
- **Chrome DevTools → Performance panel** — record a real interaction to see long tasks as red blocks on the main-thread flame chart; trace exactly which JavaScript is responsible for a high INP.
- **Chrome DevTools → Network panel** — filter by "Img" to see image transfer sizes and timings; compare the LCP candidate's load time before and after format/size optimisation.
- **Chrome DevTools → Elements → Rendering → Layout Shift Regions** — highlights elements that shift in real time so you can pinpoint the CLS offender visually.
- **`<img loading="lazy">`** — browser-native attribute; zero JavaScript, zero dependencies; safe to add to any image not in the initial viewport.
- **`scheduler.postTask()` / `requestIdleCallback`** — modern APIs for yielding long tasks back to the browser so it can paint and respond to input between chunks of work; use when a click handler or data-processing loop is causing high INP.
- **web-vitals npm package** — measures LCP, CLS, and INP in real users' browsers (field data); call `onLCP`, `onCLS`, `onINP` and beacon the values to your analytics to track real-world performance alongside Lighthouse's lab data.
- **PageSpeed Insights (pagespeed.web.dev)** — combines Lighthouse lab data with real-world Chrome User Experience Report (CrUX) field data; shows whether your Lighthouse score translates to good metrics for actual visitors.
