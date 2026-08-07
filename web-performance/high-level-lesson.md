# Web Performance — Core Web Vitals & the Frontend Critical Path

Web performance is the discipline of optimizing what a user actually *feels* — how fast a page paints, how quickly it answers a tap, whether it lurches under a thumb — not the number a tool prints. This is a ten-level ladder: it climbs from naming which of three distinct harms a page inflicts, up through the browser's load sequence, the critical rendering path, images and fonts, JavaScript bundles, loading strategy, runtime responsiveness, rendering cost and hydration, field measurement, and finally the organizational systems that keep performance fast over time. After level 10 you should be able to look at a slow page and, within a minute, know which of a dozen mechanisms is the bottleneck, know which fix repays the effort, instrument real users to find the truth, and build a system so a whole team can't accidentally erode it.

Each level builds strictly on the last: you can't reason about loading strategy before you understand the critical path; you can't fix INP before you can read a flame chart; you can't run a performance culture before you can measure the field. Where a level names a specific numeric threshold or browser API, treat it as a pointer to verify against current web.dev/browser documentation — thresholds get recalibrated and APIs evolve.

**How to use this lesson:** Read it top to bottom once for the full arc, then use it as a reference you can ask me to go deeper on any level, term, or tradeoff — I have all ten levels loaded and can go as deep as you want on any one mechanism, walk through your own page's numbers, or drill a level's hands-on exercise with you.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Name the three Core Web Vitals as felt harms; know lab vs. field and the 75th percentile |
| 2 | Beginner | Narrate the page-load sequence from request to paint; read a network waterfall |
| 3 | Novice | Identify render-blocking/parser-blocking resources; shorten the critical rendering path |
| 4 | Novice | Fix the heavy bytes: modern image formats/sizing, CLS-safe space reservation, font-loading strategy |
| 5 | Intermediate | Read a bundle treemap; make tree-shaking work; code-split without over-splitting |
| 6 | Intermediate | Design a deliberate loading strategy with resource hints and Fetch Priority |
| 7 | Advanced | Diagnose and fix INP: long tasks, yielding, workers, re-render costs |
| 8 | Advanced | Reason about the rendering pipeline, compositor-only animation, layout thrashing, hydration cost |
| 9 | Expert | Instrument real users (RUM + attribution), reconcile lab vs. field, isolate first- vs third-party cost |
| 10 | Master | Build budgets, CI gates, fast-by-construction guardrails, and a closed measurement loop |

---

## Level 1 — What the User Feels

**Capability:** Open a real page on a throttled connection or mid-tier phone and, in plain words before touching any tool, name which of the three Core Web Vitals feels worst and the exact moment it happened.

**Concepts in this level's cluster:** the three Core Web Vitals as felt harms (LCP, INP, CLS); lab vs. field measurement; the 75th percentile; scores as summaries, not the thing itself.

### Teaching

There are three genuinely distinct ways a page can fail a person, and you need names for them before any mechanism matters. **Largest Contentful Paint (LCP)** is the loading harm: the largest image or text block visible in the viewport takes too long to finish rendering, and the user stares at blankness or a spinner. It is not about the first pixel or a logo — it's about the thing the user actually came for. The LCP candidate can change as the page loads (an image can supersede a paragraph as "largest"), and LCP freezes the instant the user interacts, because after that the loading experience is effectively over from a UX standpoint.

**Interaction to Next Paint (INP)** is the responsiveness harm: the latency from a discrete interaction — a tap, click, or keypress — to the next visual update the browser presents in response. It is reported as the worst (with light statistical trimming) interaction across the whole visit, not just the first one — this is why INP replaced the older First Input Delay (FID) metric, which only measured the first interaction and missed pages that degrade as more script runs later in the session. The felt harm is the frozen-button feeling: you tapped and nothing happened.

**Cumulative Layout Shift (CLS)** is the stability harm — not a duration but an accumulation of unexpected movement of already-painted content: an image placeholder that expands late, an ad that pushes a paragraph down, a cookie banner that appears over the button you were about to tap. CLS accumulates across the entire session, not just load, and the worst version is a shift that lands right as your finger descends, so you tap the wrong thing.

Why these three and not a dozen others (TTFB, FCP, TBT, TTI)? Because they map to three genuinely distinct perceptual events — "has the thing I came for appeared," "does it respond when I touch it," "does it stay where I can act on it" — and a blended average would hide which promise is being broken. Every other metric you'll encounter (TTFB, FCP, TBT) is a *diagnostic* that helps explain a bad CWV; the three vitals are the scoreboard.

Two more foundational ideas. First, **lab vs. field**: lab data is one synthetic, controlled, repeatable load (Lighthouse, WebPageTest) — like a flight simulator, useful for reproducing and debugging, but nobody real ever experienced it. Field data (Real User Monitoring, RUM) is real visitors' real devices and conditions, aggregated over time — the black-box recorder, the ground truth. They will disagree, and when they do, **field wins** — a great lab score with a failing field score means your lab conditions don't reflect what your real users experience, not that the field data is wrong.

Second, the **75th percentile (p75)**: Core Web Vitals are judged not by average but by the 750th-fastest of 1000 sorted visits — at least three of four real visits must be "good." This forces you to optimize a distribution, not a typical case; a page fast for 900 users and terrible for 100 doesn't get to average those away. Watch p95/p99 too — a passing p75 can hide a genuinely miserable tail.

Finally: a single performance score (a Lighthouse number, a letter grade) is a summary, an alarm — not a diagnosis. Two pages can share a score while feeling opposite: one snappy-but-slow-to-arrive, one instant-but-freezes-on-tap. Always drill into the three individual vitals.

**Prove it:** On a throttled connection or mid-tier phone, interact with a real page and write a paragraph — before opening any measurement tool — naming which vital felt worst and the exact moment you felt it.

---

## Level 2 — The Page Load Story

**Capability:** Narrate what happens between a URL request and visible content; read a network waterfall and identify the HTML document, CSS, scripts, and images with their rough order.

**Concepts in this level's cluster:** request to paint; HTML as a stream; DOM and CSSOM to render tree to layout to paint; TTFB; the network waterfall.

### Teaching

A page assembles in a strict sequence, and every optimization boils down to one of two moves: get an important byte here sooner, or make the browser do less work before it can paint. It starts with **Time to First Byte (TTFB)** — the gap between the browser sending the HTML request and the first byte of the response arriving. Inside that gap: DNS resolution, TCP handshake, TLS negotiation, and server processing time — all four are backend/network concerns, not frontend ones. A long flat gap at the start of a waterfall before anything else happens is slow TTFB, and no amount of bundle optimization fixes it.

Once the first byte lands, HTML is parsed as a **stream**, not a file — the parser works top to bottom building the **DOM** incrementally as bytes arrive, discovering resources as it goes. A **preload scanner** races ahead of the main parser, reading raw HTML bytes to kick off fetches for `<link>`, `<script src>`, and `<img>` early — its blind spot is anything injected by JavaScript after the fact, since it only sees raw HTML bytes, not the results of script execution.

Stylesheets build the **CSSOM** in parallel. The browser will not combine DOM and CSSOM into a **render tree** — and therefore will not paint anything — until all applicable stylesheets are downloaded and parsed. This is why CSS is render-blocking: the browser refuses to show a flash of unstyled chaos, so it waits. The render tree contains only elements that will actually display (`display:none` nodes excluded). From the render tree, **layout (reflow)** computes every element's position and size — expensive because element sizes are interdependent, a parent's width can ripple into every child. **Paint** rasterizes styled elements into pixel layers; **composite** (typically on the GPU) assembles those layers into the final frame — transform/opacity changes can happen here without touching layout or paint, which is why they're cheap.

Synchronous `<script>` tags interrupt this whole sequence: because a script might call `document.write` and rewrite the DOM mid-parse, the browser stops parsing entirely, fetches, executes, and only then resumes. `async` and `defer` loosen this: both download in parallel with parsing, but `async` executes immediately on arrival (any order), while `defer` waits for parsing to finish and preserves source order.

The **network waterfall** is the literal receipt of this sequence: one horizontal bar per request, offset by start time, colored by phase (DNS, connect, TLS, waiting/TTFB, download). Two shapes to recognize immediately: a **long flat gap** at the start (slow TTFB, a backend problem) and a **staircase** where each request only starts after the previous finishes (a **request chain** — e.g., CSS that `@import`s more CSS) — each link in a chain is a full round trip that cannot overlap with anything else.

**Prove it:** Record a network waterfall for a real page; annotate it to label the HTML document, render-blocking CSS, each script (sync/async/defer), and the LCP image, marking where TTFB ends and parsing begins.

---

## Level 3 — Render-Blocking and the Critical Path

**Capability:** Identify every render-blocking resource on a page and shorten the critical rendering path deliberately.

**Concepts in this level's cluster:** why CSS blocks rendering; why sync scripts block parsing; async vs. defer; the critical rendering path; request chains; inlining and deferring.

### Teaching

The browser makes two blocking commitments. First: **no paint without styles** — every stylesheet the browser discovers with no `media` attribute (or a matching one) is render-blocking, because the render tree needs a complete CSSOM. The `media` attribute is an underused escape hatch: `<link rel="stylesheet" href="print.css" media="print">` still downloads but never blocks screen rendering, and the same trick works for breakpoint-specific CSS via `media="(min-width: 900px)"`.

Second: **no parsing past a sync script**. A `<script>` with no `async`/`defer` halts the parser completely because it might call `document.write`. Worse, a sync script in the `<head>` must also wait for all preceding stylesheets to finish (in case it queries computed styles), so the delays are additive: CSS download → CSS parse → script download → script execution → parse resumes → DOM complete → render tree → layout → paint, one long unbreakable chain.

`defer` and `async` are the two release valves. **`defer`**: download in parallel, execute after parsing completes, preserve source order — the right default for almost all application scripts, since they typically depend on the DOM and on each other executing in order. **`async`**: download in parallel, execute the instant it arrives regardless of order — correct only for genuinely independent tags like analytics pixels. Using `async` on ordered application scripts causes intermittent race-condition bugs that vary with network timing.

The **critical rendering path** is the minimal chain of resources — the HTML document, every render-blocking stylesheet, every sync script in the head — that must arrive and process before first meaningful paint. Shortening it means two things: fewer blocking resources, and smaller ones. Three concrete moves:

1. **Inline critical CSS** — the small slice (5-15KB) needed for the above-the-fold view, placed directly in a `<style>` tag so there's no extra round trip; load the rest with a preload-then-swap pattern (`<link rel="preload" as="style" onload="this.rel='stylesheet'">` with a `<noscript>` fallback). The tradeoff: inlined CSS can't be cached separately, so keep it small — inlining 40KB "critical" CSS is a sign your extraction is too broad.
2. **Defer or async everything else** — audit every script tag and ask whether it needs the DOM ready (defer) or is truly independent (async); a sync script in the head with no attribute is almost always wrong.
3. **Flatten request chains** — CSS `@import` is the classic offender: the browser can't discover `typography.css` until it's fetched and parsed `main.css`, and the preload scanner can't see into `@import`s at all. Merge at build time or use parallel `<link>` tags instead. The same pattern (a script that fetches config, which fetches the real script) appears in JS.

The preload scanner's blind spot matters here too: resources injected by JavaScript (`document.createElement('script')`, a JS-rendered `<img>`) are invisible to it — the fix is either putting the resource in server-rendered HTML or explicitly adding a `<link rel="preload">`.

**Prove it:** For a real page, list every render-blocking resource and its place in the critical path, then write a concrete plan — inline critical CSS, defer the rest, fix script attributes, flatten one request chain — naming the expected effect on first paint for each change.

---

## Level 4 — Images and Fonts, the Heavy Bytes

**Capability:** Audit a real page's images and fonts and produce a per-asset fix list.

**Concepts in this level's cluster:** modern image formats; correct sizing and srcset/sizes; reserving space to prevent CLS; lazy-loading and fetchpriority; font-display, preloading, self-hosting, subsetting.

### Teaching

Images and fonts carry most of a page's weight, and each has a small repertoire of high-leverage fixes. For images: prefer **WebP or AVIF** over JPEG/PNG for photographic content (AVIF generally compresses hardest, WebP has broader legacy support) — but keep PNG/WebP-lossless for logos, sharp UI screenshots, and anything needing transparency or pixel-precise edges, where lossy artifacts show. Size the asset to its actual display slot, accounting for **device pixel ratio (DPR)** — a 400 CSS-pixel slot on a 2× retina display wants an 800-physical-pixel image, not 400 and not 3000. `srcset`/`sizes` let the browser pick the right variant per device: `srcset` lists width candidates, `sizes` tells the browser how wide the slot actually is at each breakpoint (without `sizes`, the browser assumes 100vw and grabs the largest candidate, defeating the point). `<picture>` extends this for art direction (different crops per breakpoint) and format negotiation via `<source type="image/avif">` with a final `<img>` fallback.

**Always reserve space** — `width`/`height` attributes or CSS `aspect-ratio` — so the browser holds the layout slot before the image arrives; skipping this is one of the two primary causes of CLS (images shipped without dimensions push content around when they load).

Priority tools: `loading="lazy"` defers offscreen images so they don't compete with on-screen content for bandwidth — safe and free for anything below the fold. But **never** apply it to the LCP image: doing so tells the browser to wait until the user scrolls near it before even requesting it, directly delaying the metric the page is measured on. This is one of the most common self-inflicted wounds in web performance. The opposite treatment for the LCP image: `fetchpriority="high"` nudges it up the browser's internal priority queue, and if it's referenced somewhere the preload scanner can't see (a `background-image` in CSS, a JS-rendered `<img>`), a `<link rel="preload" as="image">` in the head is the stronger signal. Preloading more than one or two images is almost always a regression, since every preload competes with the others.

Fonts cause two distinct harms. **Flash of Invisible Text (FOIT)**: the browser hides text entirely (often for ~3 seconds by default) while a web font downloads — devastating for LCP if the LCP element is text. **Flash of Unstyled Text (FOUT)**: fallback text shows immediately, then swaps to the web font when it arrives, which can shift layout if the fallback and web font have different metrics. `font-display` is the control knob: `block` (FOIT, avoid), `swap` (nearly always visible text, swap-induced shift possible — the pragmatic default), `fallback` (short block, short swap window, then commit to fallback for the session), `optional` (browser decides based on network conditions — zero CLS risk, but the web font may never show on a given visit).

Three cost-cutters beyond `font-display`: **preload** the one or two critical fonts (the browser only discovers `@font-face` after parsing CSS, which can be late) — always with `crossorigin`, even for same-origin fonts, because fonts fetch in anonymous CORS mode and a mismatched preload causes a silent duplicate fetch; **self-host** instead of a third-party font CDN to eliminate an entire DNS+TCP+TLS round trip (use `preconnect` if you must stay third-party); and **subset** the font file to only the glyphs your page actually uses, cutting a full character set down to what an English page (for example) really needs.

**Prove it:** Audit a real page's images and fonts and produce a fix list naming, per asset: the format/size change, whether dimensions are reserved, the loading/priority attribute, and for fonts the font-display value plus preload/self-host/subset decisions.

---

## Level 5 — Bundle Size, Code-Splitting, and Tree-Shaking

**Capability:** Read a bundle analyzer, remediate the top weight contributors, and split at least one route out of the initial bundle.

**Concepts in this level's cluster:** JS as the most expensive byte (download, parse, compile, execute); bundle analysis; tree-shaking and what defeats it; route- and component-level splitting; the bytes-vs-requests tradeoff; deferred cost is still cost.

### Teaching

JavaScript carries four distinct costs — **download**, **parse**, **compile**, **execute** — and unlike an image (which only needs decoding, off the main thread), all four of the JS costs after download happen on the main thread, competing directly with user input. A 200KB image and a 200KB JS file cost the same over the wire, but the JS file also has to be parsed into an AST, compiled (JIT engines start with fast unoptimized interpretation, then recompile hot paths), and executed — and a file that parses in 10ms on your MacBook can take 60-80ms on a median phone. Compression (gzip/Brotli) only helps the download number; parse/compile/execute scale with uncompressed size, which is why "gzip size" alone is a misleading budget unit.

A **bundle analyzer treemap** turns a vague "the app is big" into a ranked list: rectangle area = module weight. Four patterns to look for: a **heavyweight monolith** (a date/utility library imported wholesale, often with unused locale data); a **lighter alternative ignored** (a smaller library or a native platform API covering the same need); an **entire icon library imported for three icons** (often via a barrel file defeating tree-shaking); and a **duplicated dependency** (two versions of React or lodash from conflicting semver resolutions).

**Tree-shaking** is dead-export elimination via static analysis of the import graph — the bundler traces what's reachable from the entry point and drops the rest. It needs three things to work: **ES modules** (not CommonJS `require`, which is dynamically evaluated and opaque to static analysis); honest **`sideEffects` metadata** in `package.json` (`"sideEffects": false` tells the bundler it's safe to drop unused modules; without it the bundler must conservatively assume every module might do something on import); and **named imports of specific members**, not namespace imports (`import * as X`) or dynamic property access (`icons[iconName]`), both of which force the bundler to keep everything. **Barrel files** — an `index.js` re-exporting an entire directory — are a classic silent defeater: importing one component through a barrel can pull in the whole re-exported set if `sideEffects` isn't accurate.

**Code-splitting** goes further than tree-shaking: it physically separates code into chunks loaded on demand via dynamic `import()`. **Route-level splitting** is the highest-leverage form — a homepage visitor shouldn't ship the checkout flow's code. **Component-level splitting** targets heavy below-the-fold widgets (a rich text editor, a charting library). **Vendor/runtime chunk separation** is a caching play: isolating rarely-changing dependencies (React, the router) into their own chunk means a deploy that only touches app code doesn't invalidate the vendor cache for returning visitors.

The **bytes-vs-requests tradeoff** is real: each lazy chunk is an extra HTTP request, and past a point, splitting granularity costs more in round trips than it saves in bytes — a rule of thumb is that a split saving under ~20-30KB from the initial bundle should be verified, not assumed, to be a net win.

The most-missed conceptual point: **a small initial bundle is not a small total cost.** Code moved to a lazy chunk isn't deleted — a user who reaches that route still pays the full parse/compile/execute cost, just later. There are two separate, real wins here (users who never reach the route pay nothing; users who do reach it pay after the page is already interactive, which is less harmful) but neither substitutes for shrinking the code itself. Measure per-route bundle size for your critical routes, not just the initial chunk.

**Prove it:** Run a bundle analyzer on a real app, produce a ranked top-weight-contributors list with a specific remedy per item (replace/tree-shake/split/remove), and split one route out of the initial bundle, noting before/after initial-bundle size.

---

## Level 6 — Loading Strategy: Lazy, Preload, Prefetch, Priority

**Capability:** Design a deliberate loading strategy for a page instead of accepting the browser's default heuristics uncritically.

**Concepts in this level's cluster:** the resource-hint family (preload, prefetch, preconnect, dns-prefetch, modulepreload); the browser priority model and fetchpriority; over-preloading as a failure mode; intent-driven speculative loading; lazy-load is not free.

### Teaching

The browser's default **priority model** is usually right: the document is highest, render-blocking CSS is high, images are medium-low, async scripts and prefetched resources are low. It breaks down in three specific cases: an LCP image hidden in a CSS `background-image` (invisible to the preload scanner until the CSSOM is built); a critical web font discovered late via `@font-face`; and an LCP `<img>` competing with lower-priority scripts and tags that happen to crowd it out. These are the cases worth manual intervention — everything else, leave alone.

**`preload`** fetches a critical resource now, before the parser would naturally discover it. The `as` attribute is load-critical, not decoration: it sets the right priority, the right `Accept` header, and lets the browser match the preload to the eventual fetch — mismatch the `as` (or omit `crossorigin` for fonts) and you get a wasted duplicate fetch. Best targets: the LCP image when it's CSS-referenced, a critical font, or a critical JS chunk in a code-split app. Preloading something the preload scanner already finds in raw HTML (`<img src>`, a normal `<link rel="stylesheet">`) is redundant.

**`prefetch`** fetches a resource for a *likely next navigation* at the lowest priority, using idle bandwidth so the next page feels instant — appropriate for navigation-level assets backed by real analytics evidence ("80% of cart sessions go to checkout"), not for speculatively downloading the whole app.

**`preconnect`** warms DNS+TCP+TLS to a third-party origin ahead of the real request, hiding a handshake that can cost 200-500ms on mobile — cap this at two or three high-confidence origins (font CDNs, your main analytics origin) since each one allocates real OS socket/TLS resources; more than that and idle warm connections cost more than they save (they also expire after a few idle seconds). **`dns-prefetch`** is the cheaper cousin — DNS resolution only — appropriate for origins you're less certain you'll need.

**`modulepreload`** is preload for ES modules with a bonus: it recursively fetches and parses the module's *entire static import graph*, avoiding serial round trips that a plain preload (bytes only, no import resolution) wouldn't prevent.

**`fetchpriority="high"`/`"low"`** nudges a resource's rank directly without changing what or when it's fetched — the canonical use is `fetchpriority="high"` on the LCP `<img>`, since images default to medium-low priority. Apply it to at most one or two elements; applying it to ten defeats the purpose since priority is meaningful only relative to what it's competing against.

The single most important — and most often violated — principle: **priority and bandwidth are zero-sum.** The browser has finite simultaneous connection slots. Preloading five resources when only one mattered creates four phantom emergencies crowding out the real one. The diagnostic: if you preload the LCP image and LCP doesn't improve (or worsens), you likely have over-preloading elsewhere. Treat resource hints as a tight budget — roughly two or three meaningful preloads before returns invert.

**Intent-driven speculative loading** sharpens plain prefetch with behavioral evidence: hover-triggered prefetch (a ~100-200ms dwell window before click is enough to fire a fetch), viewport-proximity prefetch (an IntersectionObserver on nav links), or route predictors based on observed navigation patterns. The Speculation Rules API is a native declarative direction for this — check current browser support before relying on it.

Finally, **lazy-loading is not free**: it converts an idle-time background byte into a round trip the user waits on at the moment of need. Correct for images genuinely below the fold; catastrophic on the LCP element, where the browser's un-annotated default (eager) was already correct.

**Prove it:** Document a loading strategy for one real page: every resource hint you'd add (with `as` type and rationale), the one or two things to preload and why, anything currently over-preloaded, and one intent-driven prefetch with its trigger.

---

## Level 7 — Runtime Performance: Long Tasks, Re-Renders, and INP

**Capability:** Profile a slow interaction, attribute its latency correctly, and ship a targeted fix.

**Concepts in this level's cluster:** the single main thread; long tasks (>~50ms) and input blocking; INP decomposed into input delay, processing, presentation; reading a flame chart; yielding and Web Workers; framework re-render diagnosis; memoization as a costed tool.

### Teaching

Everything before this level was about getting pixels on screen; this level is about staying responsive afterward, where INP lives. The browser runs one **main thread** for JavaScript execution, style recalculation, layout, paint, composite, *and* input handling — this isn't a fixable design flaw, it's a consequence of the DOM not being thread-safe, so the browser deliberately gives JS exclusive access and pays for it with a single serial queue. A **long task** — roughly >50ms of continuous main-thread occupation — means the browser cannot service a tap during that window; the input isn't dropped, but the delay before its handler even starts is the task's full duration. The 50ms threshold comes from wanting headroom within a ~100ms window that still feels instant to a human.

INP decomposes into three parts, and confusing them wastes days: **input delay** (the main thread was busy with something else — a long task, an unintended microtask chain, a recurring timer — when the user acted; fixed by chunking background work and deferring third-party init, not by touching the handler itself), **processing time** (how long the handler itself ran once it started; fixed by chunking the handler's own work or offloading it), and **presentation delay** (the render triggered by the interaction — style recalc, layout, paint, composite — after the handler finished; this is where you cross into Level 8's territory of rendering-pipeline cost). A handler can be a blazing 3ms and still produce a terrible INP if it triggers an expensive style recalc across ten thousand nodes.

The **flame chart** in DevTools Performance is the diagnostic tool: record the interaction, find the long task (marked with a red corner triangle), and walk down the call tree looking for the widest leaf-level bar — that's your culprit. Color coding matters: yellow is JS execution, purple is style/layout, green is paint/composite. Mostly-purple long tasks mean the bottleneck isn't your JS at all — it's rendering work (Level 8's fix). The Interactions lane shows each discrete interaction's input-delay/processing/presentation breakdown directly.

Two fix families for the JavaScript side. **Yielding**: break a long task into slices, handing control back to the browser's scheduler between them so queued input gets serviced — `setTimeout(fn, 0)` is the classic imprecise version; `scheduler.postTask` adds explicit priority levels (`user-blocking`, `user-visible`, `background`); `scheduler.yield()` is the newer, cleanest explicit yield point (verify support before relying on it); `isInputPending()` lets you skip unnecessary yields when nothing is actually contesting the thread. Yielding doesn't delete work — it interleaves it with input handling. It's the right fix for long processing time or for a background task blocking input. **Web Workers**: for computation that's both expensive *and* doesn't need DOM access (sorting/filtering large datasets, JSON parsing, search indexing, crypto), move it entirely off the main thread via `postMessage`/`onmessage` — the main thread stays fully free the whole time. The catch: workers cannot touch the DOM at all, so any DOM writes still have to happen on the main thread after the worker hands back a result; use Transferable objects (like ArrayBuffers) for large payloads to avoid a serialize-and-copy cost.

In component frameworks, excessive **re-rendering** is the other major runtime cost driver: **unstable callback/object identity** (a function or object literal recreated inline every render defeats `React.memo` on a child, since the reference changed even though behavior didn't — fixed with `useCallback`/`useMemo`, but only after measuring the cost is real), **state placed too high** (a state update near the tree's root re-renders the whole subtree beneath it — move state down to its actual consumer), **context churn** (a new context value object every render re-renders every consumer), and **lists without stable keys** (forces the reconciler to destroy and rebuild DOM nodes that merely moved position, instead of reusing them). **Memoization** is the tool for diagnosed re-render cost, not a default: every memoized component pays a shallow-comparison cost on every parent render, and blanket-applying it to trivial components can make things *slower* than no memoization at all. Profile first (React DevTools Profiler names the exact component and the exact changed prop), memoize precisely, re-profile to confirm.

**Prove it:** Profile a slow interaction on a real app, capture the flame chart, attribute the latency to input delay/processing/presentation, and ship a fix (yield, worker, or re-render reduction) with before/after interaction timing.

---

## Level 8 — Rendering Cost: Layout, Paint, Composite, and Hydration

**Capability:** Rework an expensive animation to stay on the compositor, fix a layout-thrashing loop, and judge whether a page's hydration model fits its interactivity.

**Concepts in this level's cluster:** the style→layout→paint→composite pipeline; cheap (transform/opacity) vs. expensive (width/top/shadow) animation; will-change, content-visibility, contain; layout thrashing and read/write batching; hydration cost; partial/progressive/selective hydration, islands, streaming SSR.

### Teaching

Below the JavaScript layer, the browser runs a four-stage pipeline, and which CSS property you touch decides how far back in it the browser must restart. **Recalculate style** resolves computed values from CSS rules — generally fast unless selectors or the DOM are huge. **Layout (reflow)** computes every box's position and size — expensive because sizes cascade (a parent's width change can ripple through every descendant), and it's the stage JavaScript can *force* to run synchronously mid-script. **Paint** rasterizes styled elements into pixel layers — cost scales with painted area and effect complexity (gradients, blur). **Composite** assembles layers on the GPU, handling translation/rotation/scale/opacity as cheap matrix math without touching pixel data.

The practical map: properties like `width`, `height`, `top`, `left`, `margin`, `padding`, `display`, `flex-*`, `font-size` trigger **layout** — the most expensive tier, since they can cascade to ancestors and siblings. Properties like `color`, `background-color`, `box-shadow`, `text-shadow` trigger **paint** but skip layout. `transform` (translate/scale/rotate), `opacity`, and (with restrictions) `filter` can be handled **compositor-only** — off the main thread entirely, on the GPU. This is why an element animating with `transform` glides at 60fps even while the main thread is buried in unrelated work, while the same motion done via `left` stutters the instant any script runs, because `left` forces layout on the main thread that's currently busy.

`will-change` promotes an element to its own compositor layer *before* an animation starts, avoiding first-frame jank — but it's a cost, not a free upgrade: apply it narrowly and only shortly before an actual animation, then remove it, because every promoted layer consumes GPU memory, and blanket application across many elements causes **layer explosion** — GPU memory exhaustion that forces a fallback to slower software rendering, which is worse than never using the hint. `content-visibility: auto` lets the browser skip layout/paint entirely for off-screen subtrees — powerful on long pages, but it requires `contain-intrinsic-size` as a placeholder (otherwise skipped elements collapse to zero height and the scrollbar goes wild), and it must never be applied to above-the-fold or LCP-candidate content, where it can actively delay the metric it's supposed to help nothing with. `contain` (`layout`, `paint`, or `strict`) declares an isolation boundary around a subtree so internal changes don't force recalculation of the rest of the page — valuable for independent, repeated components like cards or chat bubbles.

**Layout thrashing** is one of the most damaging, invisible JS performance bugs: the browser normally batches pending style writes and runs layout once before paint, but any JS *read* of a layout property (`offsetHeight`, `getBoundingClientRect()`, `scrollTop`) forces an immediate flush of pending writes and a synchronous recalculation — because the read must return an accurate answer right now. Interleaving reads and writes in a loop (`read → write → read → write...`) turns one layout pass into N forced synchronous reflows. The fix is always the same: batch all reads first, collect the values, then perform all writes second — reducing N forced reflows to zero (or one).

**Hydration** is the SSR-specific cost: the server ships HTML the user can *see* immediately, but the page isn't *usable* until the client JS bundle downloads, parses, executes, walks the whole server-rendered DOM, and attaches event listeners. The dead window between paint and hydration completion — where the page looks interactive but responds to taps with silence — is a major source of poor INP and high Total Blocking Time; a bigger bundle and a more complex component tree both widen this window. Architectural responses each trade complexity for a shorter or reordered version of this cost: **partial hydration** hydrates only genuinely interactive components, leaving static markup as plain HTML; **progressive hydration** hydrates in priority order over time rather than all at once; **selective hydration** defers a component's hydration until the user actually interacts with it (introducing a small first-interaction delay in exchange for never paying the cost at all for components never touched); **islands architecture** treats most of the page as static HTML with independently hydrated interactive "islands" (best for content-heavy sites with well-defined, mostly-independent interactive regions — the constraint being that islands don't share state directly); **streaming SSR** changes the delivery model, sending HTML in chunks so the browser can start parsing and hydrating the first pieces while the server computes later ones. None is free, and none substitutes for shrinking the bundle in the first place — streaming improves *when* content arrives, not how much JS eventually has to execute.

**Prove it:** Rework one expensive animation or a janky scroll to stay compositor-only (or correctly apply `content-visibility`/`contain`), fix one read-after-write layout-thrash loop by batching, and write a short note judging whether the page's hydration model fits its interactivity profile.

---

## Level 9 — Measurement: Field RUM, Lab Profiling, and Attribution

**Capability:** Instrument real users, find the single worst real metric, reproduce it in a controlled lab trace, and diagnose it down to a specific element/interaction and its owner.

**Concepts in this level's cluster:** instrumenting real users with the web-vitals library and attribution; distributions and the 75th percentile; reconciling clean lab with failing field; controlled lab investigation (traces, interaction track, layout-shift regions, coverage); first-party vs. third-party attribution.

### Teaching

At this level, performance stops being intuition and becomes a measured loop, and the sequence matters: **field first, then lab** — never the reverse. **Real User Monitoring (RUM)** instruments actual visitor sessions across the full diversity of real devices, networks, and interaction sequences your lab can never script. Google's **web-vitals** library captures LCP, INP, and CLS using the same logic Chrome uses internally, so your numbers are comparable to CrUX/PageSpeed Insights; a basic integration registers `onLCP`/`onINP`/`onCLS` callbacks that fire a `name`/`value`/`rating`/`id` object per metric.

The real power is the **attribution build** (`web-vitals/attribution`), which turns "LCP is 3.8s" into a diagnosis. LCP attribution decomposes into `timeToFirstByte`, `resourceLoadDelay` (often the preload scanner missing a dynamically injected resource), `resourceLoadDuration`, and `elementRenderDelay` (often main-thread contention) — these four sum to the total and each points at a different fix. INP attribution names the `interactionTarget` element plus the input-delay/processing/presentation breakdown and the `longAnimationFrameEntries` — the actual scripts running during the delay, including third-party ones. CLS attribution names the `largestShiftTarget` node, its value, and whether the shift happened during load or later.

Correct **beaconing** matters: metrics that finalize at session end (INP, CLS) must ship via `navigator.sendBeacon()` on `visibilitychange` turning `"hidden"` — not `unload` (unreliable on mobile) and not a blocking `fetch` (which can be cancelled on navigation and can block the back-forward cache). Keep the callback itself lean — no heavy serialization or DOM reads inside it, or your instrumentation becomes a contributor to the very metric it measures.

Read field data as **distributions, not averages**: an average LCP of 2.2s could mean everyone gets 2.2s or 90% get 1.5s while 10% get 7s — radically different experiences, identical average. **p75** is the pass/fail bar; watch **p95/p99** as health indicators for the tail, since a passing p75 can coexist with a catastrophic tail affecting your slowest devices and networks. Slice by dimension — route, device class, country, first-visit vs. return-visit — because a global p75 blends distinct bottlenecks into a meaningless composite.

The central expert skill is reconciling **clean lab, failing field**. A lab run structurally cannot see: **device diversity** (a 4x CPU throttle on a fast dev machine isn't the same as a genuinely low-end device, especially regarding GC pauses and thermal throttling); **real interaction sequences** (users click while a background fetch is still running, resize mid-animation — contention patterns a scripted test never produces); **warm-cache return visits** (a lab run is always cold-cache); **third-party variance** (CDN latency by region and time of day); and **genuine bursty network conditions** (packet loss causing TCP retransmits that a smooth throttle preset can't reproduce). None of this means distrust the lab — it means the lab's correct role is *reproduction and diagnosis of a field failure you already know about*, not evidence collection.

**Controlled lab investigation** follows a protocol once field data gives you a hypothesis: throttle CPU/network to match the affected slice, record a Performance trace of the exact named interaction, read the **Interactions lane's** breakdown, walk the flame chart for the responsible long task, check **layout-shift regions** for a named CLS culprit, and use the **Coverage tool** to quantify unused CSS/JS (a file with 70-90% unused code is a splitting/removal candidate — especially relevant when `elementRenderDelay` is large, meaning the main thread was busy parsing/compiling JS during what should have been paint time).

Finally, **first-party vs. third-party attribution** decides who fixes what: the `longAnimationFrameEntries` name which scripts contributed to a long frame, and you can confirm the split empirically by running a baseline trace, then a second trace with all third-party URL patterns blocked (via DevTools URL blocking or Lighthouse's `blockedURLPatterns`), and comparing. Teams frequently discover a single vendor script accounts for the majority of their INP budget — a finding no amount of first-party optimization would have surfaced.

**Prove it:** Instrument a real app with the web-vitals library including attribution, capture a few days of field data, pick the single worst real-user metric, reproduce it in a throttled lab trace, and write a diagnosis naming the responsible element/interaction, whether it's first- or third-party, and the fix.

---

## Level 10 — A Performance Culture That Holds the Line

**Capability:** Author a one-page performance program that survives a growing team and a year of feature pressure without your continued intervention.

**Concepts in this level's cluster:** performance budgets from measured baselines enforced in CI; first-party vs. third-party weight; prioritization by impact × reach × inverse-effort; fast-by-construction systems; architectural levers (SSR/SSG/CSR/streaming, edge, server components, CDN); communicating in user outcomes; closing the field→fix→budget→field loop.

### Teaching

Individual fixes are plants; this level builds the fence. A **performance budget** is an enforced upper limit on a measurable quantity, and "measurable" is doing real work — a budget you can't check automatically is a wish. Budget two kinds of quantities: **proxy metrics** (initial JS size, image weight, lab LCP, Total Blocking Time — cheap to measure in CI without real users) and **field metric thresholds** (actual p75 LCP/INP/CLS, which can't gate a PR since they only exist after users have loaded the shipped code, but can trigger an investigation ticket when crossed). Budgets must be **derived from a measured baseline**, not a round number: if your CI-measured LCP baseline is 1.8s with ±0.12s run-to-run variance, a threshold of `1.8 + 2×0.12 = 2.04s` catches real regressions without firing on noise; a round "2.5s" catches nothing real, and a round "1.85s" fires on noise and teaches the team to ignore the gate.

**CI gates** compare a measurement against budget and — critically — *fail* the PR, not just report. Roll out in two severities: **warn** (visible but non-blocking) for the first four to eight weeks while you calibrate for tool-variance false alarms, then **error** (blocking) once a budget has proven stable. The single most common CI-gate failure mode is **gating on third-party weight** — a marketing team's new analytics tag pushes total payload over budget, an unrelated feature PR gets blocked, an exception gets created, and within months every gate has an exception and the team routes around the whole system. The fix: gate **first-party weight** (your code, your images, your fonts — you own it, error severity) separately from **third-party weight** (analytics, chat widgets, ad tags — tracked and reported on a cadence, escalated as a negotiation with the owning team, never blocking an unrelated PR). The same first-party/third-party split applies to field regressions: if attribution shows a slow TTFB is a backend database problem, hand it to backend with the data rather than chasing it with frontend tricks.

**Prioritization** should be a defensible formula, not the loudest voice or the most exciting ticket: **Score = User-Facing Impact × Reach × Inverse Effort**. Impact is how much a fix moves the field p75 for the primary metric on the affected route (requires Level 9's measurement to even calculate); Reach is the fraction of real traffic hitting that route (from analytics, not guesses); Effort as the denominator means a fast, moderate win beats a slow, larger win, because the freed time compounds into the next fix. Writing this down converts "this is strategically important" from an override into an input — strategic importance increases Reach, backed by data.

The deepest, most durable move is **fast by construction**: design the system so the wrong choice is *harder* to make than the right one, rather than relying on every engineer remembering every rule. Concrete guardrails: an `<Image>` component that requires explicit `width`/`height` and auto-applies `loading="lazy"`/`fetchpriority="high"` correctly, so unsized or unoptimized images become structurally impossible; a routing layer that code-splits every route by default, so a new route can't accidentally land in the initial bundle without an explicit opt-out; a font strategy centralized in the design system (correct `font-display`, subsetted, self-hosted, preloaded) so adding a typeface automatically gets the right treatment; and lint rules against barrel-file imports, so tree-shaking can't be silently defeated. None of these are free to build, but each pays out forever without requiring the performance expert to be in the room.

Above the code sit **architectural levers**, chosen for what they do to the *felt* critical path, not for fashion: **CSR** has the longest critical path (blank shell, then JS fetches and renders content); **SSR** puts real content in the initial HTML (faster LCP, higher TTFB, but introduces hydration cost that can hurt INP); **SSG** pre-renders at build time for the best possible TTFB and LCP when content doesn't vary per request; **streaming SSR** sends HTML in chunks so early sections paint (and can hydrate) while later ones are still computing server-side; **server components** ship zero client JS for components that don't need interactivity, cutting both bundle size and hydration cost directly; **edge rendering** moves server compute physically closer to users, cutting the latency portion of TTFB. None is universally "better" — SSG isn't superior to SSR in the abstract, it's superior for content that doesn't vary per user.

Mastery includes knowing **the frontier** — recognizing when a regression is not yours to fix. If field attribution shows p75 TTFB dominated by server processing time while median network RTT is trivial, that's a backend problem no frontend optimization touches; hand it off with the data rather than burning cycles chasing it.

**Communicate in user outcomes**, not metrics: "our Lighthouse score went from 67 to 84" motivates nobody outside engineering; "three of four visitors now see the main content in under two and a half seconds" does. Translate every percentile into a fraction of real people and every millisecond into a felt experience.

Finally, this is a **closed loop**, run on a cadence (quarterly is reasonable), not a one-time setup: measure the field and find the worst real experience; find the mechanism via attribution and lab reproduction; fix the mechanism *and* ask what guardrail would have prevented it, building that guardrail too; ship the fix behind a budget derived from the new baseline; confirm the field actually moved after enough time has passed; and re-tighten the budget to the improved baseline so the gate stays sensitive as the product gets better. A budget that never tightens as the product improves eventually catches nothing real.

**Prove it:** Author a one-page web-performance program covering the CI-gating budgets and how their thresholds were derived from a baseline, the first-party/third-party policy, the fix-prioritization formula, two or three fast-by-construction guardrails, and how field measurement and CI gates close the loop quarterly — written to satisfy both an engineer staring at a failing build and a PM asking why a number moved.

---

## Glossary

- **aspect-ratio** — CSS property (or derived from width/height attributes) that reserves an image's display space before load, preventing the layout shift that occurs when a late image pushes content around.
- **async** — script attribute: downloads in parallel with parsing, executes the instant it arrives regardless of order; suited to independent third-party tags.
- **Attribution data** — diagnostic detail attached to a web-vitals metric naming which element/interaction/node was responsible and how its time split.
- **Barrel file** — an index module re-exporting many sibling modules; importing through it can pull in the whole set and defeat tree-shaking.
- **Beacon (sendBeacon)** — browser API for sending performance data to analytics in the background without blocking page unload.
- **blockedURLPatterns** — a DevTools/Lighthouse mechanism for blocking URL patterns during profiling, used to isolate third-party cost.
- **Browser priority model** — the browser's internal heuristics ranking resource fetches given finite bandwidth; document and CSS highest, images medium-low, async scripts low.
- **Bundle / Bundle analyzer (treemap)** — the bundler's combined JS output (initial + lazy chunks); a treemap visualizes module weight as rectangle area to find specific culprits.
- **CDN** — geographically distributed servers caching/serving assets near users, cutting latency.
- **CI gate** — a continuous-integration check that fails a PR when a performance budget is exceeded.
- **Client-Side Rendering (CSR)** — the server sends a near-empty shell; the browser builds the page via JS. Longest felt critical path.
- **Code-splitting** — dividing a bundle into on-demand chunks, typically via dynamic `import()`.
- **CommonJS** — the `require`/`module.exports` module system; dynamic nature defeats static-analysis tree-shaking.
- **Compositor-only animation** — animating `transform`/`opacity` so work stays on the compositor thread, off the main thread.
- **contain** — CSS property declaring a subtree's isolation boundary so internal changes don't invalidate the whole page.
- **content-visibility** — CSS property skipping rendering work for off-screen subtrees; paired with `contain-intrinsic-size`; wrong on always-visible elements.
- **Core Web Vitals (CWV)** — LCP, INP, CLS: Google's three user-centric metrics, each mapping to a distinct felt harm.
- **CPU and network throttling** — DevTools settings simulating slower devices/connections to bring a lab trace closer to real conditions.
- **Critical CSS** — the minimal styles needed for the initial viewport, typically inlined to avoid a blocking round trip.
- **Critical rendering path** — the minimal resource chain (HTML, blocking CSS, blocking scripts) that must complete before first paint.
- **CSSOM** — the parallel style tree built from stylesheets; combined with the DOM to form the render tree; makes CSS render-blocking.
- **Cumulative Layout Shift (CLS)** — the stability vital; accumulated score of unexpected content movement.
- **defer** — script attribute: downloads in parallel, executes after parsing completes, preserves order; the default for app scripts.
- **Deferred cost** — code moved to a lazy chunk isn't deleted; a user who reaches that route still pays full cost.
- **dns-prefetch** — resolves DNS for an origin ahead of time; cheaper than preconnect.
- **DOM** — the node tree built by parsing HTML, built incrementally as HTML streams in.
- **Dynamic import()** — runtime module loading that produces a separate chunk; the mechanism for code-splitting.
- **Edge rendering** — running server logic at CDN edge locations near users, cutting TTFB.
- **Fast by construction** — designing systems so the correct performance behavior is structurally enforced, not remembered.
- **fetchpriority** — attribute (`high`/`low`/`auto`) nudging a resource's rank in the browser's priority queue.
- **Field data / Lab data** — real-user aggregated measurements (ground truth) vs. one synthetic controlled load (reproducible but hypothetical).
- **First Contentful Paint (FCP)** — when any content first paints; an early milestone, not itself a Core Web Vital.
- **First-party vs. third-party weight** — code/assets you own and can fix vs. vendor scripts you can only negotiate or remove.
- **Flame chart** — the DevTools call-stack-over-time visualization used to find long tasks and their responsible functions.
- **FOIT / FOUT** — Flash of Invisible Text (blank while font loads) / Flash of Unstyled Text (fallback shows, then swaps, possibly shifting layout).
- **font-display** — `@font-face` descriptor controlling the invisible-text vs. swap-shift tradeoff (`block`/`swap`/`fallback`/`optional`).
- **Font subsetting** — reducing a font file to only the glyphs actually used.
- **Forced reflow (forced synchronous layout)** — JS reading a layout property right after a style write, forcing synchronous layout recalculation.
- **hydration** — attaching JS event listeners/state to server-rendered HTML to make it interactive; the pre-completion gap harms INP.
- **INP (Interaction to Next Paint)** — the responsiveness vital; latency from a discrete interaction to the next visual update, decomposed into input delay, processing time, presentation delay.
- **Islands architecture** — mostly-static HTML with independently hydrated interactive regions.
- **isInputPending** — API checking whether input is queued, used to decide when to yield.
- **Largest Contentful Paint (LCP)** — the loading vital; time until the largest viewport element finishes rendering.
- **Layer explosion** — GPU memory exhaustion from excessive `will-change`/layer promotion.
- **Layout (reflow)** — the pipeline stage computing every element's position/size; expensive due to interdependence.
- **Layout thrashing** — interleaving DOM reads/writes in a loop, forcing repeated synchronous layout; fixed by batching reads then writes.
- **loading=lazy** — defers an image fetch until near the viewport; must never be applied to the LCP image.
- **Long task** — main-thread occupation over ~50ms, during which input cannot be handled.
- **Main thread** — the single browser queue handling script, style, layout, paint, and input.
- **Memoization** — caching a component/callback/value to skip recomputation; a costed tool, not a default.
- **modulepreload** — early-fetches an ES module and its full static import graph.
- **Network waterfall** — a chart of one bar per request, revealing TTFB, blocking, and request chains.
- **Over-preloading** — preloading too many resources, demoting the one that actually mattered (priority is zero-sum).
- **Paint** — the pipeline stage rasterizing elements into pixels; triggered by visual (non-geometric) property changes.
- **Parser-blocking script** — a sync `<script>` that halts HTML parsing while it downloads and executes.
- **Percentile tail (p95/p99)** — the slow end of the field distribution; a passing p75 can hide a miserable tail.
- **Performance budget** — an enforced, baseline-derived limit on a measurable performance attribute.
- **Preload scanner** — a browser lookahead that discovers and fetches resources from raw HTML bytes before the main parser arrives; blind to JS-injected resources.
- **preconnect** — warms DNS/TCP/TLS for a third-party origin ahead of the real request.
- **prefetch** — low-priority fetch of a resource likely needed for the next navigation.
- **preload** — high-priority fetch of a critical resource ahead of normal discovery; requires correct `as`/`crossorigin`.
- **Presentation delay / Processing time / Input delay** — the three components of INP: render cost after the handler, handler execution time, and main-thread-busy time before the handler could start, respectively.
- **Progressive hydration** — hydrating components in priority order over time.
- **Real User Monitoring (RUM)** — instrumenting real visitor sessions for field performance data.
- **Reconciliation / Re-render / Stable key** — a framework's diff-and-patch process; re-executing a component's render; the identity used so reconciliation reuses rather than rebuilds DOM nodes.
- **Render tree** — DOM + CSSOM combined, containing only elements that will display.
- **Render-blocking resource** — chiefly CSS, that the browser won't paint without.
- **Rendering pipeline** — style → layout → paint → composite.
- **Request chain** — a serial fetch dependency (e.g., CSS `@import`ing CSS) that adds a full round trip per link.
- **scheduler.postTask / scheduler.yield** — APIs for prioritized scheduling and explicit main-thread yielding.
- **Selective hydration** — deferring a component's hydration until the user actually interacts with it.
- **Self-hosting (fonts)** — serving fonts from your own origin to eliminate a third-party connection.
- **Server components** — components rendered only server-side, contributing zero client JS.
- **Server-Side Rendering (SSR) / Static Site Generation (SSG)** — per-request vs. build-time HTML generation.
- **sideEffects** — `package.json` field declaring which modules have import-time side effects, enabling safe tree-shaking.
- **Speculative loading** — fetching resources ahead of predicted intent (hover, viewport proximity, route prediction).
- **srcset / sizes** — declare multiple image width candidates and the display slot width per breakpoint.
- **Streaming SSR** — sending server-rendered HTML in progressive chunks.
- **Time to First Byte (TTFB)** — the gap between request and first response byte; a backend/network concern.
- **Total Blocking Time (TBT)** — a lab-only sum of main-thread blockage beyond 50ms; a proxy for INP.
- **Tree-shaking** — dead-code elimination via static import-graph analysis.
- **75th percentile (p75)** — the Core Web Vitals pass/fail threshold: three of four real visits must be good.
- **Web Worker** — a background thread with no DOM access, used to offload pure computation.
- **web-vitals library** — Google's library for capturing LCP/INP/CLS (with an attribution build) from real users.
- **WebP / AVIF** — modern image formats offering smaller files than JPEG/PNG at comparable quality.
- **will-change** — a CSS hint promoting an element to its own compositor layer ahead of an animation; overuse causes layer explosion.
- **Yielding** — breaking a long task into slices, returning control to the browser between them so input can be serviced.
