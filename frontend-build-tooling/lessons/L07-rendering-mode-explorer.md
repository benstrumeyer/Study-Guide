# Rendering-mode explorer

> CSR, SSG, SSR, and Streaming SSR are not competing religions — they are four different tradeoffs between when HTML is produced, who produces it, and what the browser receives first.

## Intuition

Think about a restaurant menu.

- **CSR** is a blank table with a QR code. You download the menu app, it fetches today's specials, and only *then* do you see anything. Fast for the kitchen, slow for you.
- **SSG** is a printed laminated menu. Prepared once in the morning and handed to everyone all day. Instantly readable, but yesterday's specials are gone and it can't say "Hi Alice."
- **SSR** is a waiter who disappears into the kitchen, prepares your personal menu from scratch, and comes back with it. Fresh and personalized, but you wait at the table while they work.
- **Streaming SSR** is a waiter who hands you bread and the drink menu the moment you sit down, then brings the printed dinner menu once the kitchen is done. You have *something* immediately, and the slow part arrives without blocking the fast parts.

The browser does not care which one your framework uses — it cares about **when the first meaningful byte arrives** (TTFB) and **when the largest visible element is painted** (LCP).

## What's actually happening

### The four modes

**CSR (Client-Side Rendering)**
The server sends a nearly-empty HTML file — just a `<div id="root">` and a `<script>` tag. The browser downloads, parses, and *executes* your entire JavaScript bundle before a single content element can be painted. TTFB is low because the server does nothing; LCP is high because the browser does everything.

**SSG (Static-Site Generation)**
At *deploy time* (not request time) a build tool — Vite, Next.js, Astro — runs your component tree with pre-fetched data and writes out `.html` files. Those files are pushed to a CDN. Every request hits the CDN edge, gets a complete HTML document in ~15ms, and paints content almost immediately. The tradeoff: content is frozen at build time.

**SSR (Server-Side Rendering)**
Every request hits a Node server (or edge worker). The server fetches data, renders your component tree to an HTML string, and streams that string back. The browser gets complete HTML — great for LCP — but TTFB is dominated by your slowest data fetch, because the server must finish *all* rendering before sending the first byte.

**Streaming SSR**
React 18's `renderToPipeableStream` and Next.js App Router's `<Suspense>` boundaries split the response. The server flushes the shell (nav, layout, above-the-fold content) immediately, then streams each `<Suspense>` boundary as its data resolves. The browser receives and paints the shell in ~60ms; slow sections arrive later without blocking the initial paint. React injects a small `<script>` that swaps placeholders for real content client-side.

### The two metrics

**TTFB (Time to First Byte)** — milliseconds from the request until the browser receives byte 1 of the response. For SSR this is dominated by server think-time. For CSR and SSG it is dominated by network latency to the CDN.

**LCP (Largest Contentful Paint)** — milliseconds until the largest above-the-fold element is visible. For CSR the gap between TTFB and LCP is huge (JS must execute). For SSG/SSR the HTML already contains content, so parsing alone closes the gap.

### When each wins

| Mode | Best when |
|---|---|
| CSR | Dashboards, admin tools, content behind auth — SEO does not matter, personalization is the norm |
| SSG | Marketing pages, blogs, docs — content changes infrequently, global CDN matters |
| SSR | Personalized pages (user dashboards, search results) that need fresh data *and* good SEO |
| Streaming | Any SSR page where one slow query shouldn't block the whole page from loading |

## Walkthrough

The PoC gives you four interactive panels — one per mode. Each panel shows:

1. **Mode description** — what the server sends and when.
2. **TTFB / LCP badges** — simulated numbers that reflect the real relative costs of each mode (SSG fastest TTFB, SSR highest TTFB, CSR highest LCP).
3. **Pros / Cons panel** — the engineering tradeoffs you'd weigh when choosing.
4. **HTML preview** — the actual shape of the document the browser receives. CSR shows an empty shell; SSG and SSR show fully-populated HTML; Streaming shows the shell with a `<!--$?-->` Suspense placeholder that React replaces later.
5. **Loading timeline** — a horizontal timeline of every event from "Request sent" to "Interactive." Dots are color-coded by phase (network, server, parse, render, interactive). This makes the TTFB→LCP gap visible: in CSR you see a long parse+execute phase; in SSG TTFB and LCP are nearly adjacent.
6. **All-modes LCP bar chart** — at the bottom, all four LCP values render as animated bars so you can see the relative cost at a glance. SSG is the clear winner; CSR's LCP is the worst because of JS execution time.

Clicking a mode tab re-runs the timeline animation so you can compare step-by-step. The "Replay" button resets the animation without changing the selected mode.

## Tools

- **React (`useState`, `useEffect`)** — drives mode selection, animation gating, and cleanup of pending timeouts; use for any UI that needs explicit state transitions.
- **Framer Motion (`motion`, `AnimatePresence`)** — animates bar growth, timeline dot entry, and panel transitions; use whenever you want physics-based or keyframe animation without managing `requestAnimationFrame` by hand.
- **Chrome DevTools → Network panel** — the real-world equivalent of the PoC's timeline; filter by `Doc` to see TTFB on the first HTML document, and by `JS` to see bundle download time contributing to CSR's LCP gap.
- **Chrome DevTools → Performance panel** — record a page load and look for the green "LCP" marker in the Timings row; the gap between the first blue network bar and the LCP marker is what this PoC models.
- **Lighthouse** — run it against any URL to get measured TTFB and LCP; use the "Opportunities" section to see which rendering mode changes would move the needle.
- **WebPageTest** — multi-step waterfall viewer; the "Start Render" and "LCP" rows map directly to the PoC's timeline dots; use for real-network testing across geographies.
- **Next.js `next build --debug` + `NEXT_ANALYZE=true`** — see which pages are rendered as static (SSG), server (SSR), or edge-streamed; use when diagnosing why a page is slower than expected.
- **React DevTools Profiler** — shows the hydration cost after SSG/SSR; use when Time-to-Interactive is high even though LCP looks good.
