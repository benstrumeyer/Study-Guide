# Edge-streaming CWV simulator

> The highest-leverage rendering decision you make is not a framework choice — it is where and when HTML arrives in the browser, and how much JavaScript the browser must run before a user can see or touch anything.

## Intuition

Think of a restaurant with a kitchen at varying distances. **CSR** is ordering a fully-custom meal: the waiter hands you an empty plate (blank HTML) and you wait for every ingredient to arrive before cooking starts in front of you (the JS bundle runs in your browser). **Full SSR** is food that is cooked at a central kitchen, then trucked to you — arrives ready, but the truck trip (TTFB) is long. **Streaming SSR** is a food truck that drives to your neighborhood and starts serving appetizers the moment it arrives while the main course is still being plated. **Islands** is a vending machine next to your desk — the HTML is pre-made and cached at the edge, and only the tiny interactive bits (a date picker, a cart counter) need a power connection (JS).

Core Web Vitals (CWV) are the ruler that measures which restaurant actually fed you fastest.

## What's actually happening

Every millisecond from a user's click to "page is usable" is a pipeline:

1. **DNS + TCP + TLS** — the network round-trip before a single byte of your page arrives.
2. **TTFB (Time to First Byte)** — how long until the server sends the first response byte. Includes server think time (rendering, data fetches) and network latency.
3. **FCP (First Contentful Paint)** — when the browser first paints any text or image. Requires HTML + CSS; blocked if JS is render-blocking.
4. **LCP (Largest Contentful Paint)** — when the most visible element (usually a hero image or headline) is painted. Google's primary loading metric. Target: ≤ 2500 ms at p75.
5. **INP (Interaction to Next Paint)** — the latency from a user gesture to the next frame. Dominated by long tasks on the main thread; hydration is the biggest culprit. Target: ≤ 200 ms.
6. **CLS (Cumulative Layout Shift)** — total unexpected layout movement. Caused by content injected after initial paint (CSR especially). Target: ≤ 0.1.

**Why rendering strategy drives all of these:**

- **CSR** ships empty HTML. FCP is gated behind `<script>` download + parse + execute. On a 3G connection with a 180 KB JS bundle, that is easily 4–6 s. LCP is even later because the hero image URL lives inside JS. INP is poor because the full bundle creates long tasks. CLS is terrible because content is injected after the blank page paints.

- **Full SSR** sends pre-rendered HTML from the origin server. FCP and LCP improve sharply because the browser has content immediately after CSS. The problem: server render time adds directly to TTFB, and the full JS bundle still ships for hydration — creating a long task that blocks INP.

- **Streaming SSR** solves the TTFB problem by flushing the page shell instantly (no blocking wait for data) and streaming content chunks as `<Suspense>` boundaries resolve. Selective hydration means only the interactive components hydrate eagerly — INP drops because the main thread is not held up by hydrating the entire page at once.

- **Islands architecture** takes it further: HTML is generated at build time and served from a CDN co-located near the user (RTT 5–20 ms vs 150–400 ms from the origin). TTFB is near-zero. The JS payload is tiny because static content ships zero JS. INP and CLS are excellent by default. The constraint: content must be static or fetched client-side within each island.

**Edge delivery** amplifies all strategies. CDN proximity cuts RTT from 150–400 ms to 5–20 ms. For Islands and Streaming SSR (where the shell is cacheable), edge delivery collapses TTFB completely. For CSR and full SSR (which require origin compute), the edge does not help TTFB but does accelerate subsequent asset delivery.

## Walkthrough

The simulator has two controls and one action:

**Rendering strategy** — pick one of the four modes. Each produces a structurally accurate model of how that strategy delivers bytes to the browser:

- *CSR* — blank HTML, then JS bundle, then render. Watch TTFB look fine but FCP/LCP crater on slow networks.
- *Full SSR* — pre-rendered HTML, higher TTFB, large JS for hydration. FCP and LCP both improve, INP stays poor.
- *Streaming SSR* — shell flushed immediately, second chunk after server data resolves, selective hydration. All five metrics land in the green on good networks.
- *Islands* — CDN-cached static HTML, minimal JS. Even on slow-3G the TTFB is near-zero; LCP is gated only on image download.

**Network / delivery** — pick 4G (40 ms RTT), 3G (150 ms), Slow-3G (400 ms), or Edge-CDN (10 ms RTT, very high bandwidth). The network is the multiplier on every transfer. Slow-3G is the stress test: CSR becomes essentially unusable (LCP > 8 s), while Islands stays well within budget.

**Run simulation** — triggers a brief animated progress bar, then reveals:

- *CWV scorecards* — each of TTFB, FCP, LCP, INP, CLS with its computed value, color-coded to Google's thresholds (green = good, amber = needs improvement, red = poor).
- *Overall grade* — pass/fail at a glance.
- *Loading timeline* — ordered events with their time-from-start in milliseconds, colored by type (network, parse, render, hydrate). The indentation encodes relative timing, so you see how far out LCP lands compared to TTFB.
- *Strategy note* — a plain-language explanation of the mode's specific tradeoffs and the key constraint to watch for.

The key insight the simulator drives home: **streaming SSR and islands are not just implementation details, they are architectural decisions that determine whether you can hit CWV budgets at all on the networks your real users are on**. A CSR app with a 180 KB JS bundle cannot pass LCP on 3G no matter how much you optimize images. The only fix is a different rendering strategy.

## Tools

- **React (`useState`, `useCallback`)** — drives the simulation state and animates results; the simulation itself is a pure function so the same model runs in tests or CI.
- **Framer Motion (`AnimatePresence`, `motion.div`)** — animates timeline events appearing sequentially and the results panel sliding in; use it whenever you need physics-aware layout transitions without writing keyframes.
- **Chrome DevTools → Performance panel** — the real-world counterpart of this simulator; record a page load and read the waterfall to find where TTFB ends, when FCP fires, and which task blocks INP. Use it to validate that your rendering strategy change actually moved the needle.
- **Chrome DevTools → Network panel (throttling)** — set "Slow 3G" or "Fast 3G" to reproduce what users on mobile data see; always profile with throttling enabled, never on a dev laptop's native connection.
- **Lighthouse (lab)** — automated CWV audit in DevTools or CI; use it for before/after comparison when changing rendering strategy. `lighthouse --preset=perf --only-categories=performance`.
- **`web-vitals` library** — measures real CWV in-page and sends them to your analytics backend. The field equivalent of Lighthouse. `import { onLCP, onINP, onCLS } from 'web-vitals'`.
- **Chrome User Experience Report (CrUX)** — Google's 28-day rolling p75 field data per URL; the source of truth for search ranking. Accessible via PageSpeed Insights API or BigQuery. Use it to verify that your lab improvements show up in field data at the p75 percentile, not just p50.
- **React DevTools → Profiler** — shows which components hydrate and how long each takes; pinpoints the hydration long task that is killing INP.
- **`PerformanceObserver` API** — browser API to measure LCP, CLS, and INP in production. The primitive that `web-vitals` wraps. Use directly when you need a custom aggregation pipeline.
- **Edge runtimes (Cloudflare Workers, Vercel Edge, Fastly Compute)** — the delivery layer that makes Islands and cacheable streaming shells truly low-TTFB; the edge node runs physically closer to users than any origin server can be.
- **Astro / Next.js App Router / Qwik** — the frameworks that operationalize islands, streaming SSR, and resumability respectively; each enforces the architectural constraints the simulator models.
