# Browser Performance — Dictionary

Every term this guide's ten lessons actually use, defined in plain English — one or two sentences, no more. Reach for this when a lesson drops an acronym or an API name and you want the meaning without re-reading the whole page.

---

## A

**aspect-ratio**
A CSS property that reserves an element's height relative to its width before its content (typically an image) has loaded. Setting `aspect-ratio: 16 / 9` on an `<img>` container tells the browser the exact box size up front, so no layout shift occurs when the image finally arrives — the classic fix for CLS caused by dimensionless images.

**AVIF**
A modern image format that is roughly 50% smaller than JPEG at equivalent visual quality and is natively supported in all modern browsers. It's the top choice for a hero image when LCP is the bottleneck; pair it with a WebP fallback via `<picture>` or content negotiation for older browsers.

## B

**Bottom-Up view**
A tab in Chrome DevTools' Performance panel that ranks functions by **self time** rather than showing the nested call structure. Use it when a flame chart is too dense to scan visually and you just want to know which function is burning the most time on its own.

**bundle size budget**
A performance budget applied specifically to JS/CSS asset size, checked on every PR. Bundle size is treated as a leading indicator because every kilobyte shipped is a kilobyte the browser must download, parse, and compile before the page can respond to input — tools like Bundlewatch/`bundlesize` or Lighthouse CI assert it directly.

## C

**Call Tree view**
A tab in Chrome DevTools' Performance panel that ranks functions by total time (self time plus everything they called), mirroring the nested call structure. Use it alongside Bottom-Up when you need to see which call chain — not just which single function — is expensive.

**CLS (Cumulative Layout Shift)**
The Core Web Vital that measures how much visible content moves unexpectedly during a page's life. Each shift is scored as impact fraction × distance fraction, and scores are summed within the worst session window; ≤ 0.1 is "good," above 0.25 is "poor." The classic cause is content — an image, banner, or ad — loading after the surrounding layout has already painted without any space reserved for it.

**composite**
The final stage of the rendering pipeline, where the GPU assembles all layers in stacking order and draws the finished frame. Animating `transform` or `opacity` on a promoted element touches only this stage, which runs on a separate GPU thread in parallel with the main thread — the reason those two properties are the only "free" animations.

**compositor layer**
A texture the GPU can move, fade, or blend independently of the main thread. An element becomes its own compositor layer through **layer promotion**, letting transform/opacity changes on it skip layout and paint entirely.

**critical rendering path (CRP)**
The ordered sequence the browser follows to turn bytes into pixels: parse HTML → DOM, parse CSS → CSSOM, merge into the render tree, layout, paint, composite. Understanding which stage a given CSS change re-triggers is what explains why some animations are cheap and others are not.

**CrUX (Chrome UX Report)**
Google's aggregated field dataset of real Chrome users' Core Web Vitals, queryable via PageSpeed Insights or BigQuery. It's the source of truth for whether a page actually passes Core Web Vitals for real visitors, as opposed to what a single Lighthouse lab run reports.

**CSR (client-side rendering)**
A rendering strategy where the server ships nearly empty HTML and the browser must download, parse, and execute a JS bundle before anything meaningful renders. FCP and LCP are gated behind that bundle, and content injected after the blank first paint tends to produce poor CLS.

**CSSOM**
The CSS Object Model — the tree the browser builds by parsing every stylesheet and `<style>` tag. Building the CSSOM is **render-blocking**: the browser will not proceed to building the render tree until it's complete, so a large or slow stylesheet delays the very first paint.

## D

**detached DOM node**
A DOM node that has been removed from the live document but is still reachable from JavaScript (through a global collection, closure, or framework store), so the garbage collector cannot reclaim it. These are the telltale sign of an SPA memory leak and show up in a heap snapshot under the "Detached" filter.

**distance fraction**
Half of the CLS shift-score formula: how far the furthest-moving element traveled, expressed as a fraction of the viewport's relevant dimension. Multiplied by the **impact fraction** to produce the score for a single layout-shift event.

## E

**edge delivery**
Serving content from CDN nodes physically close to the user rather than a single origin server, cutting round-trip time from roughly 150–400 ms to 5–20 ms. It collapses TTFB for anything cacheable — islands architecture and streaming SSR shells especially — but does little for strategies that require origin compute on every request, like CSR or full SSR.

## F

**FCP (First Contentful Paint)**
The moment the browser first paints any text or image. It requires the HTML and CSS to be parsed and is delayed by render-blocking resources or a font in `font-display: block` mode holding text invisible.

**field data**
Performance measurements collected from real users on real devices and networks (CrUX, your own RUM). It's non-reproducible and noisy, but it's the truth — in contrast to **lab data**, which is repeatable but synthetic.

**FinalizationRegistry**
A JavaScript primitive that lets you register a cleanup callback to run after a `WeakRef`'s target has been garbage collected. Useful for evicting stale cache entries or logging when a node is actually collected during development.

**flame chart**
A visualization of a recorded profile where the x-axis is time and the y-axis is call-stack depth. A bar's width is its own time plus everything it called; a bar that is both wide and low in the stack is the **hot frame** — the actual bottleneck everything above it was waiting on.

**font-display**
A `@font-face` CSS descriptor controlling what the user sees while a web font is still downloading. `block`/`auto` hides text (causing FOIT) until the font loads or times out; `swap` shows a fallback font immediately and swaps in the real one when ready (causing FOUT); `fallback` and `optional` compromise between the two. `swap` is the common production default.

**font subsetting**
Stripping a font file down to only the Unicode code points a page actually uses. A full Latin + Cyrillic + Greek font can be 150 KB; a subset of just the characters on the page is often under 20 KB — the single easiest font-size reduction available.

**forced synchronous layout**
What happens when JavaScript writes a style property and then, in the same task, reads a geometry property like `offsetWidth` or calls `getBoundingClientRect()`. The browser must synchronously recompute layout before it can answer the read. It shows up as a "Recalculate Style" or "Layout" bar in a flame chart that has no corresponding line in your source code, which is why it's invisible in code review and obvious in a profile.

**FOIT (Flash of Invisible Text)**
The effect of `font-display: block` — text stays invisible for a period while the custom font is still loading, delaying FCP.

**FOUT (Flash of Unstyled Text)**
The effect of `font-display: swap` — a fallback system font shows immediately and is swapped for the custom font once it arrives, so text is readable right away at the cost of a visible font swap.

**frame budget**
The time available to produce one frame at a given refresh rate — roughly 16 ms at 60 fps. Any work on the main thread that pushes past this budget causes a dropped frame, felt by the user as jank.

**full SSR**
A rendering strategy where the server sends fully pre-rendered HTML. FCP and LCP improve sharply over CSR because content is present immediately, but server render time lands directly in TTFB, and the whole JS bundle still has to ship and run for hydration — which is why INP often stays poor.

## H

**heap snapshot**
A full census of the live JavaScript heap taken in DevTools' Memory panel. Comparing two snapshots (baseline, then after repeating a suspect action) and filtering by "Detached" is the standard technique for finding memory leaks; clicking a growing node reveals its **retaining path**.

**hot frame**
The wide, low bar in a flame chart — the function that actually consumed the time, as opposed to the functions above it that were merely waiting for it to return. It's the only frame worth optimizing.

**hydration**
The process of attaching JavaScript event handlers and interactivity to server-rendered HTML that has already been painted. A full-page hydration pass is a long task that blocks the main thread and is the most common cause of poor INP right after a page first appears usable.

## I

**impact fraction**
Half of the CLS shift-score formula: what fraction of the viewport was occupied by the elements that moved, combining their positions before and after the shift. Multiplied by the **distance fraction** to produce a single event's shift score.

**INP (Interaction to Next Paint)**
The Core Web Vital that measures the longest delay from any user interaction (click, tap, key press) to the browser painting the next frame in response. It replaced FID in 2024 and decomposes into input delay, processing time, and presentation delay; the almost-always culprit for a poor score is a long task blocking the main thread.

**input delay**
The portion of an INP measurement spent waiting for the main thread to become free before the event handler even starts running — usually caused by a long task already in progress, whether from your own code or a third-party script.

**islands architecture**
A rendering strategy where HTML is generated at build time and served from a CDN, with only small interactive components ("islands") shipping their own JavaScript to hydrate. TTFB is near-zero and INP/CLS are excellent by default, at the cost of requiring content to be static or fetched independently within each island.

## J

**jank**
The visible stutter that occurs when the browser fails to produce a frame within its frame budget — a dropped or delayed frame that the user perceives as choppiness rather than smooth motion.

## L

**lab data**
Performance measurements collected under controlled, repeatable conditions — a fixed device profile, throttled network, scripted interactions — as produced by Lighthouse or WebPageTest. Great for catching regressions in CI, but it does not reflect what any real user actually experienced; contrast with **field data**.

**layer borders**
A Chrome DevTools Rendering-panel overlay that draws colored borders around every compositor layer on the live page (green for tiled, orange for composited). Used to spot accidental layer explosion by scrolling and watching how many borders appear.

**layer explosion**
The failure mode where too many elements get promoted to their own compositor layer, each consuming GPU memory (VRAM) as a texture. Beyond some threshold the browser starts evicting and re-uploading textures mid-scroll, producing exactly the jank the promotion was meant to avoid.

**layer promotion**
The mechanism that gives an element its own compositor layer so that transform/opacity changes on it are handled entirely by the GPU thread, skipping layout and paint. Triggered by `will-change`, animated `transform`/`opacity`, `position: fixed`/`sticky`, `filter`, `backdrop-filter`, `mix-blend-mode`, or the legacy `translateZ(0)` hack.

**layer squashing**
The browser's mechanism for merging some layers together to avoid promoting every descendant of a promoted element into its own separate layer — one of the reasons layer counts don't always scale linearly with the number of `will-change` declarations.

**layout (reflow)**
The pipeline stage where the browser calculates the exact pixel position and size of every box in the render tree. Changing `top`, `left`, `width`, `height`, `margin`, or `font-size` invalidates layout and forces this stage to re-run.

**layout thrashing**
Repeatedly interleaving style writes and geometry reads in a loop, forcing the browser to recompute layout synchronously on every iteration instead of once. It's the pattern that produces **forced synchronous layout**; the fix is to batch all reads before all writes.

**LCP (Largest Contentful Paint)**
The Core Web Vital that measures when the largest image or text block visible in the viewport is painted and stable — a proxy for "did the page look ready?" Good is ≤ 2.5 s. The main causes of a slow LCP are oversized images, bandwidth competition from resources that should be deprioritized, and render-blocking resources that delay the first paint.

**Lighthouse**
Google's open-source automated auditing tool, runnable from Chrome DevTools, the CLI, or CI. It simulates a mid-tier mobile device on a throttled network, measures the Core Web Vitals plus lab proxies like TBT and Speed Index, and rolls them into a weighted 0–100 performance score.

**Lighthouse CI (`lhci`)**
The tool that runs Lighthouse inside a CI pipeline and asserts the results against a committed budget file. `lhci autorun` collects the scores and `lhci assert` applies the budget, exiting non-zero — and blocking the merge — on a violation.

**loading="lazy"**
An HTML attribute on `<img>` that defers the image's fetch until it's near the viewport. Correct for every below-the-fold image; an antipattern on the LCP hero image, since it delays the fetch of exactly the resource you most need to start early.

**long task**
Any task on the main thread that runs for more than 50 ms. Because the browser can only paint or respond to input between tasks, a long task directly delays both — and is the near-universal cause of a poor INP score.

**longtask entry**
The `PerformanceObserver` entry type that fires whenever a long task (>50 ms) runs on the main thread. Used in production RUM to attribute slow interactions to a specific script, including third-party code you don't control.

## M

**main thread**
The single thread that runs JavaScript, layout, paint, and input handling in the browser. It processes work as a **task queue**, one task at a time, **run-to-completion** — which is why any one task holding it for too long freezes everything else.

## N

**navigator.sendBeacon**
A browser API for sending a small payload asynchronously without blocking page navigation or unload, unlike `fetch`. It's the standard way to ship RUM data from `visibilitychange`/`pagehide` handlers, since it reliably completes even as the page is closing.

## P

**p75**
The 75th percentile of a distribution of measurements — the value at or below which 75% of samples fall. Google uses p75 of field INP (and other Core Web Vitals) as the official threshold, because it captures the typical user's experience without being masked by a mean dominated by fast requests.

**p95**
The 95th percentile of a distribution — useful for SLA-style tail monitoring, but not itself a Core Web Vitals threshold. It surfaces the worst-case experience that p75 can hide.

**paint**
The pipeline stage where each layer is rasterized to a bitmap — colors, text, images, borders, shadows. Changing `background-color` or `box-shadow` triggers paint but not layout.

**paint flashing**
A Chrome DevTools Rendering-panel overlay that tints, in green, every region the browser repaints. Turning it on while scrolling or animating quickly reveals whether an animation is secretly forcing full-region repaints instead of staying compositor-only.

**PageSpeed Insights**
A Google tool (pagespeed.web.dev) that combines a Lighthouse lab audit with real-world CrUX field data for the same URL, showing side by side whether a good lab score actually translates to a good experience for real visitors.

**performance budget**
A defined maximum acceptable value for a performance metric — LCP, INP, CLS, TBT, or bundle size — checked automatically on every PR so a regression is caught before it merges rather than discovered later.

**performance.mark / performance.measure**
JS APIs for adding named timing annotations to your own code, which then appear as labeled regions in a DevTools Performance recording or a Lighthouse trace. Used to correlate a wide bar in a flame chart with a specific phase of your app (boot, hydrate, a data fetch) instead of decoding minified function names.

**performance.now()**
A high-resolution timestamp API in JavaScript. Used to build FPS counters, measure frame timing, or size a work chunk against the frame budget without opening DevTools.

**PerformanceObserver**
The browser API underlying most modern performance measurement — you `observe()` an entry type (`longtask`, `event`, `layout-shift`, `largest-contentful-paint`) and receive a callback with matching entries as they occur. It's the primitive that libraries like `web-vitals` wrap.

**prefetch**
A resource hint (`<link rel="prefetch">`) telling the browser to fetch a resource at low priority for a future navigation — a known URL, but needed on the *next* page rather than this one.

**preconnect**
A resource hint (`<link rel="preconnect">`) telling the browser to open the TCP/TLS handshake to an origin ahead of time, when the exact URL isn't known yet but the origin is (e.g. a CDN or font host).

**preload**
A resource hint (`<link rel="preload">`) telling the browser to fetch a specific resource now, at high priority, because this page needs it — used for the LCP hero image, a critical font, or above-the-fold CSS. Overusing it causes bandwidth contention, since not everything can be first.

**preload scanner**
A secondary "lookahead" parser thread that scans the raw HTML for `<link>`, `<img>`, and `<script>` tags while the main parser is blocked on a stylesheet or script, queuing those resources early. It only discovers resources present in the static HTML — a URL that only exists inside JavaScript is missed until much later.

**presentation delay**
The portion of an INP measurement spent after an event handler finishes, before the browser actually commits the resulting paint to the screen.

**processing time**
The portion of an INP measurement spent inside your own event handler actually running, distinct from the input delay before it starts and the presentation delay after it finishes.

## R

**read/write batching**
The pattern of grouping all geometry reads (`offsetWidth`, `getBoundingClientRect`) together before any style writes, instead of interleaving them. It eliminates forced synchronous layout because the browser only needs to compute layout once, not on every iteration.

**render tree**
The tree produced by merging the DOM and CSSOM: invisible nodes are pruned and every visible node gets its computed styles attached. It's the direct input to the layout stage.

**render-blocking**
Describes a resource — most commonly a stylesheet — that the browser must fully download and parse before it will proceed to the next stage of the critical rendering path. A large or slow-loading render-blocking resource delays the very first paint.

**required status check**
A branch-protection setting in a CI system (e.g. GitHub Actions) that makes a check — such as a perf-budget gate — mandatory before a PR can merge, with no bypass path absent an explicit admin override.

**retaining path**
The chain of references DevTools' Memory panel shows from a leaked object back to the GC root that's keeping it alive — a global `Map`, a closure held by a listener, a framework store. Reading it is how you name the actual line of code responsible for a memory leak.

**RTT (round-trip time)**
The time for a network request to travel to a server and a response to return. It's the multiplier edge delivery targets: a CDN node close to the user might have an RTT of 5–20 ms versus 150–400 ms to a distant origin.

**RUM (Real User Monitoring)**
Collecting performance data directly from real users' browsers in production, as opposed to a controlled lab run. It's the source of field data and the only way to know what actual visitors, on actual devices and networks, are experiencing.

**run-to-completion**
The main thread's execution model: once it picks a task off the task queue, it runs that task fully to completion before doing anything else, including painting or handling input. This is why a single long task can freeze the whole page.

## S

**scheduler.postTask**
`scheduler.postTask(callback, { priority })` schedules a callback as a new task at an explicit priority (`user-blocking`, `user-visible`, `background`). The core primitive for **time-slicing** a long-running loop, since yielding at `background` priority lets input and rendering jump ahead before your work resumes.

**scheduler.yield()**
A newer, terser API (Chrome 129+) that yields the current task with inherited priority, giving the browser a task boundary in one line — equivalent in spirit to `await scheduler.postTask(() => {})` but with priority automatically preserved for continuations.

**selective hydration**
Hydrating only the interactive components of a server-rendered page eagerly, rather than the entire page at once. It's what lets streaming SSR keep INP low — no single giant hydration task holds the main thread hostage.

**self time**
The time a function spent executing its own code, excluding time spent inside functions it called. DevTools' Bottom-Up view ranks functions by self time to surface the actual hot frame rather than a parent that's merely wide because of what it calls.

**session window**
A grouping of layout-shift events used when computing CLS: shifts within 5 seconds of each other, with at most a 1-second gap between windows, are grouped together. The page's final CLS score is the sum of the largest such window, not the sum of every shift across the page's whole life.

**sizes**
The HTML attribute paired with `srcset` that tells the browser how wide the image will actually be displayed at different viewport widths, so it can pick the right candidate from `srcset` without downloading an oversized file.

**Speed Index**
A Lighthouse lab metric measuring how quickly the visible content of a page is populated during load. It contributes 10% of the weighted Lighthouse performance score.

**srcset**
An HTML `<img>` attribute listing multiple candidate image files at different resolutions, letting the browser choose the smallest one that satisfies the display size (as declared by `sizes`) instead of always downloading a single fixed file.

**streaming SSR**
A rendering strategy where the server flushes an initial HTML shell immediately, then streams further content chunks as data resolves (e.g. via `<Suspense>` boundaries), paired with selective hydration. It fixes full SSR's TTFB problem and its INP problem at the same time.

## T

**task queue**
The ordered list of tasks the main thread works through one at a time. Paint and input handling only happen in the gaps between tasks — never during one — which is why a task's duration directly determines how long the page is unresponsive.

**TBT (Total Blocking Time)**
A lab metric that acts as a proxy for INP: the total time the main thread was blocked by long tasks (each over 50 ms) between First Contentful Paint and the page becoming interactive. It carries the heaviest single weight (30%) in the Lighthouse performance score.

**time-slicing**
Breaking a long-running block of work into smaller chunks and yielding to the browser between them, so no single chunk exceeds the frame budget or the long-task threshold. The total work done is unchanged; the responsiveness gained is not — paint and input can happen between chunks that could never happen during one unbroken task.

**TTFB (Time to First Byte)**
How long it takes from a request being sent until the first byte of the response arrives, including server think time and network latency. It's the earliest point in the loading pipeline and directly gates everything downstream, including FCP and LCP.

## V

**VRAM**
GPU memory. Every compositor layer is a texture stored in VRAM — a full 1920×1080 layer at RGBA is roughly 8 MB — so promoting large numbers of elements can exhaust it, especially on mobile GPUs, leading the browser to evict and re-upload textures mid-scroll.

## W

**WeakMap**
A JavaScript collection whose keys are held weakly, meaning an entry does not prevent its key object from being garbage collected. Well suited for DOM-node-keyed side-channel data where you don't want the map itself to keep nodes alive.

**WeakRef**
A JavaScript object that wraps a reference to another object without preventing it from being garbage collected; calling `.deref()` returns the object, or `undefined` once it has been collected. The standard fix for a cache that was leaking DOM nodes by holding them with a strong reference.

**web-vitals**
Google's npm library for measuring Core Web Vitals directly in a user's browser (field data). Calling `onLCP`, `onCLS`, or `onINP` gives production-ready measurements, including attribution data (which element, which interaction) that you can beacon to analytics via `navigator.sendBeacon`.

**WebP**
An image format roughly 35% smaller than JPEG at equivalent quality — the safe, broadly-supported fallback to AVIF for hero images and other LCP candidates.

**will-change**
A CSS property (`will-change: transform` or `will-change: opacity`) that hints to the browser to promote an element to its own compositor layer ahead of time, avoiding a one-time promotion cost when an animation starts. Overused across many elements, it's the direct cause of layer explosion.
