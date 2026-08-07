# Browser Performance — Concepts

The route up. Ten rungs, each one lesson, each with a **Cluster** (the idea it owns) and a **Handle** (the small thing you build or measure that forces the thinking). The order is not arbitrary: this guide teaches you to *measure* before it teaches you to *optimise*, teaches you the *pipeline* before the *tricks that skip stages of it*, and teaches you *lab* numbers before *field* numbers — because every later rung is a way of moving a number an earlier rung taught you to read.

The throughline: a page feels fast when the largest thing paints early, nothing moves under the user's finger, and the main thread is free to answer input. Everything on this ladder is one of those three, from three different distances.

---

## The shape of the climb

```mermaid
flowchart TD
    subgraph M["Measure — read the numbers before touching anything"]
        R1["1. Lighthouse & Core Web Vitals<br/>the three numbers, the audit"]
        R2["2. CWV & CLS<br/>the shift-score math, resource hints"]
    end
    subgraph P["Pipeline — know what the browser is doing per frame"]
        R3["3. Critical rendering path & jank<br/>six stages, the 16ms budget"]
        R4["4. Long-task scheduler<br/>one thread, run to completion"]
    end
    subgraph O["Optimise — move the number you can now read"]
        R5["5. Loading strategy<br/>fonts, hero image, priority"]
        R6["6. Flame-chart profiler<br/>find the hot frame, not a guess"]
        R7["7. Layer explosion<br/>promotion is a trade, not a win"]
    end
    subgraph G["Govern — keep it fast after you leave"]
        R8["8. RUM, INP percentiles, memory leaks<br/>field truth at p75"]
        R9["9. Perf budgets & regression CI<br/>the constraint with teeth"]
        R10["10. Edge-streaming CWV<br/>the architecture that sets the ceiling"]
    end
    R1 --> R2 --> R3 --> R4 --> R5 --> R6 --> R7 --> R8 --> R9 --> R10
```

---

## Rung 1 — [Beginner] Lighthouse & Core Web Vitals
**Lesson:** [L01-lighthouse-cwv.md](./lessons/L01-lighthouse-cwv.md)

**Cluster: three numbers that stand in for a feeling**

Performance work starts here because you cannot optimise a feeling. LCP asks *did the page look ready*, CLS asks *did it hold still*, INP asks *did it answer me*. Lighthouse is the instrument that turns those into a measurement: it simulates a mid-tier mobile device on a throttled network, runs the page, and reports the three vitals plus FCP and Speed Index, blended into a single 0–100 score.

The critical framing at this rung is that the score is a *blend*, not the goal. Its weighting — LCP 25%, TBT 30%, CLS 25%, FCP 10%, Speed Index 10% — exists so a single number can rank pages, but you fix the metric that is failing, not the number. The four canonical repairs already appear here in miniature: lazy-load what is below the fold so the hero gets the bandwidth, ship the hero at display size in a modern format, reserve space for anything injected late, and break the long click handler into chunks. Every later rung is one of those four, done properly.

**Handle:** Run Lighthouse against a page you own, write down the three vitals and which one is worst, then make exactly one change aimed at that one metric and re-run. Record the delta on all three — including the ones you did not target.

---

## Rung 2 — [Beginner] Core Web Vitals & CLS
**Lesson:** [L02-cls-reproducer.md](./lessons/L02-cls-reproducer.md)

**Cluster: from "the page jumps" to a number you can compute**

Rung 1 gave you the vitals as labels. This rung makes one of them mechanical, and CLS is the right choice because it is the most computable and the most fixable. A shift score is `impact fraction × distance fraction` — how much of the viewport the moving elements occupied, times how far the furthest one travelled — and the page's CLS is the sum of the worst session window, not the whole page's total. That detail is why one late banner can dominate a score that otherwise looks clean.

The cause is always the same shape. HTML streams top to bottom; the browser hits an `<img>` with no dimensions, reserves zero height, and then must relayout when the response finally reveals the size. So the fix is always the same shape too: tell the browser the height *before* the bytes arrive, with `aspect-ratio`, explicit `width`/`height`, or the padding-top wrapper.

Resource hints sit here because they are the other half of "tell the browser earlier": `preload` for this page with a known URL, `prefetch` for the next page with a known URL, `preconnect` for this page when you know the origin but not the path. Over-use of `preload` causes contention — the hint is a priority statement, and everything cannot be first.

**Handle:** Build the broken/fixed pair yourself. Two identical panels, one image with reserved space and one without, revealed on a timer. Compute the broken panel's shift score by hand from the pixel movement and check it against what DevTools reports.

---

## Rung 3 — [Novice] Critical rendering path & jank
**Lesson:** [L03-crp-jank-demo.md](./lessons/L03-crp-jank-demo.md)

**Cluster: the six stages between bytes and pixels**

You now know what to measure. This rung is why the numbers move: everything the browser shows passes through parse HTML → DOM, parse CSS → CSSOM, style into the render tree, layout, paint, composite. Two facts from this pipeline drive most of the remaining guide.

First, CSS is **render-blocking** — the browser will not build the render tree until the CSSOM is complete, so a slow stylesheet delays the very first frame. Second, at 60 fps there are roughly 16 ms per frame, and where your change lands in the pipeline decides whether you fit. Animating `top` invalidates layout and drags paint and composite along behind it, every frame. Animating `transform` or `opacity` on a promoted element touches only the composite stage, which runs on the GPU thread in parallel with the main thread. That is the whole reason "only `transform` and `opacity` are free."

The honest caveat, which the lesson makes you feel with a live FPS counter: `transform` does not guarantee 60 fps. The compositor does not wait for your JavaScript, but your JavaScript can still starve rAF, so frames stop being scheduled at all.

```mermaid
flowchart LR
    HTML["HTML bytes"] --> DOM["Parse → DOM"]
    CSS["CSS bytes"] --> CSSOM["Parse → CSSOM<br/>render-blocking"]
    DOM --> RT["Style → Render tree"]
    CSSOM --> RT
    RT --> LAY["Layout (reflow)"]
    LAY --> PAINT["Paint (rasterise)"]
    PAINT --> COMP["Composite (GPU thread)"]
    COMP --> FRAME["Frame on screen"]

    T1["top / left / width / height / font-size"] -.re-runs from.-> LAY
    T2["background-color / box-shadow"] -.re-runs from.-> PAINT
    T3["transform / opacity"] -.re-runs from.-> COMP
```

**Handle:** Animate the same element two ways — `el.style.top` per rAF tick, then `el.style.transform = translateY(...)` — with an FPS meter built from `performance.now()`. Turn on paint flashing and watch one repaint the whole box every frame while the other flashes nothing.

---

## Rung 4 — [Novice] Long-task scheduler
**Lesson:** [L04-long-task-scheduler.md](./lessons/L04-long-task-scheduler.md)

**Cluster: one thread, run to completion**

Rung 3 explained frames. This rung explains why frames stop entirely. The main thread runs your JavaScript, layout, paint, and input handling, and it processes tasks **run-to-completion**: it picks one, finishes it, then looks around. Paint and input only happen *between* tasks. A task holding the thread past 50 ms is a **long task**, and if a click lands during one, that whole duration is charged to INP as input delay.

The fix does not reduce the work — it changes where the task boundaries are. Chunk the loop and yield between chunks: `scheduler.postTask(fn, { priority })` when you want explicit priority so rendering and input jump ahead of your continuation, `scheduler.yield()` when inherited priority is what you want, `setTimeout(fn, 0)` as the fallback that always exists but has no priority concept and a minimum clamp. Yielding costs a little wall-clock time per boundary; an 800 ms freeze traded for twenty 40 ms chunks is nearly always the right trade.

The chunk size is the part people get wrong. It is a measurement, not a constant: size it so a chunk fits inside the frame budget, and verify with `performance.now()` inside the loop rather than assuming.

```mermaid
sequenceDiagram
    participant U as User
    participant MT as Main thread
    participant R as Renderer
    Note over MT: Blocking — one 800ms task
    MT->>MT: process all 5M items
    U->>MT: click at 200ms
    Note over MT: click sits queued, no paint possible
    MT-->>R: paint (finally, at 800ms)
    R-->>U: response after ~600ms delay
    Note over MT: Yielded — chunks with task boundaries
    MT->>MT: chunk 1 (~40ms)
    MT-->>R: paint, progress bar updates
    U->>MT: click at 200ms
    MT->>MT: handle click at next boundary
    R-->>U: response in tens of ms
    MT->>MT: chunk N, resume background work
```

**Handle:** Run the same heavy loop twice with a rAF heartbeat counter on screen. Blocking run: the counter freezes dead. Yielded run: it keeps ticking and a progress bar advances. Log wall-clock time and max per-chunk block time for both, and confirm no chunk exceeds 50 ms.

---

## Rung 5 — [Intermediate] Loading strategy
**Lesson:** [L05-loading-strategy.md](./lessons/L05-loading-strategy.md)

**Cluster: sorting the truck — what arrives first, and how big is it**

With the pipeline and the thread understood, you can finally aim at LCP properly. Two resources dominate almost every LCP: the body font and the hero image. Both are levers of *ordering* and *size*, and this rung is about pulling them deliberately.

Ordering: the **preload scanner** is a lookahead parser that queues resources while the main parser is blocked — but it only sees what is in the static HTML, which is why a URL buried inside JavaScript is discovered late. `<link rel="preload" as="font" crossorigin>` moves a font fetch to HTML-parse time instead of waiting for CSS to download and parse. `fetchpriority="high"` on the LCP image lifts it out of the browser's default low-to-medium queue for images.

Size: `font-display` decides what the user sees while the font is in flight — `block` hides text (FOIT) and delays FCP, `swap` shows a system fallback immediately, `fallback` and `optional` trade the swap away. Subsetting to the code points the page actually uses routinely takes a font from six figures of bytes to a small fraction of that. For images, AVIF beats WebP beats JPEG at equal quality, and `srcset` + `sizes` stops a narrow viewport from downloading a desktop-width file.

And the two antipatterns worth memorising as a pair: `loading="lazy"` on an above-the-fold hero defers the fetch until after layout, which is the opposite of what you want; and lazy images without dimensions hand the CLS problem from Rung 2 straight back to you.

```mermaid
flowchart TD
    Q0{"Is this resource<br/>needed for first paint?"}
    Q0 -- No --> LAZY["loading=lazy + explicit dimensions<br/>keeps bandwidth and avoids CLS"]
    Q0 -- Yes --> Q1{"Is it the LCP<br/>candidate image?"}
    Q1 -- Yes --> HERO["eager + fetchpriority=high<br/>AVIF with WebP fallback<br/>srcset + sizes"]
    Q1 -- No --> Q2{"Is it a font used<br/>above the fold?"}
    Q2 -- Yes --> FONT["preload as=font crossorigin<br/>font-display: swap<br/>subset to used code points"]
    Q2 -- No --> Q3{"Known URL on<br/>this page?"}
    Q3 -- Yes --> PRE["preload — but sparingly,<br/>everything cannot be first"]
    Q3 -- "No, only the origin" --> CONN["preconnect to the third-party origin"]
```

**Handle:** Take one real page. Change one loading knob at a time — format, then `fetchpriority`, then font preload, then subset — and after each, confirm in the Network waterfall that the fetch actually started earlier or transferred less. Record LCP after each step so you know which knob paid.

---

## Rung 6 — [Intermediate] Flame-chart profiler
**Lesson:** [L06-flame-chart-profiler.md](./lessons/L06-flame-chart-profiler.md)

**Cluster: stop guessing which function is slow**

Rungs 1–5 are things you can do from a checklist. Rung 6 is where you stop needing one. The Performance panel samples the call stack thousands of times a second and renders it as a flame chart: **x is time, y is the call stack**, and a bar's width is its own time plus everything it called. The bar you want is the one that is *wide and low* — everything above it is just waiting.

The specific pathology this rung exists to teach is **forced synchronous layout**. Write a style, then read a geometry property (`offsetWidth`, `getBoundingClientRect`) in the same loop iteration, and the browser must recalculate layout synchronously before it can answer you. Do that 800 times and you get 800 layouts. The damning detail: those Recalculate Style and Layout bars appear *inside your call* but exist nowhere in your source, so the pattern is invisible in code review and obvious in a profile. This is precisely why profiling comes before the remaining optimisation rungs.

The fix is structural, not clever: batch all reads, then all writes. One geometry read up front, then arbitrarily many writes. Where call sites are scattered across a large codebase, a read/write queuing pattern enforces it; where you cannot hoist the read, rAF lets you defer writes to the top of the next frame.

**Handle:** Write the slow version — style write then geometry read, 800 iterations — profile it, and find the browser-inserted Layout bars. Rewrite it with the read hoisted, profile again, and record the ratio. Then flip to Bottom-Up and confirm it ranks the same frame you picked visually.

---

## Rung 7 — [Advanced] Layer explosion
**Lesson:** [L07-layer-explosion.md](./lessons/L07-layer-explosion.md)

**Cluster: the optimisation that becomes the problem**

Rung 3 told you compositing is cheap. This rung tells you what it costs. Promoting an element gives it its own GPU texture, so transform and opacity changes skip layout and paint entirely — genuinely powerful, and the reason a promoted element animates smoothly under main-thread load. But each layer is a texture living in VRAM, roughly four bytes per pixel, so a full-viewport element is measured in megabytes.

Promotion is triggered by more than `will-change`: animated `transform`/`opacity`, `position: fixed` and `sticky`, `filter`, `backdrop-filter`, `mix-blend-mode`, and the legacy `translateZ(0)` hack all do it. Properties that need layout or paint — `top`, `left`, `width`, `height`, `background-color` — cannot be promoted away; they stay on the main thread by definition.

The failure mode is organisational as much as technical. One `will-change: transform` added to a shared card component multiplies across every instance on a listing page. VRAM runs out, the browser evicts and re-uploads textures mid-scroll, and you have manufactured exactly the jank the hint was meant to prevent. That is why this rung ends with a budget: count layers and estimated memory in a headless script, and fail CI when the ceiling is breached — the same instinct that Rung 9 generalises to every metric.

**Handle:** Take a page with several animatable elements. Promote one, check the Layers panel and note the count and memory. Promote all of them, note it again, then turn on layer borders and scroll. Write a script that counts layers and fails against a declared ceiling.

---

## Rung 8 — [Advanced] RUM, INP percentiles & memory leaks
**Lesson:** [L08-rum-inp-memory-leak.md](./lessons/L08-rum-inp-memory-leak.md)

**Cluster: what real users on real devices actually got**

Everything so far was measured on your machine. This rung is the correction. **Lab** data (Lighthouse, WebPageTest) is repeatable, scriptable, and perfect for catching regressions — and it is not what happened to anyone. **Field** data (CrUX, your own RUM) is non-reproducible and segmentable and true.

Reading field data correctly is a statistics problem before it is a performance problem. INP is already a worst-case *within* a visit — the longest input-to-paint of the session, decomposed into input delay, processing time, and presentation delay. Across visits you report the **p75**, because a mean is dragged down by a mass of trivially fast interactions while a quarter of your users sit past half a second. Collection is `PerformanceObserver` on `event` entries (or the `web-vitals` library, which handles attribution), shipped with `navigator.sendBeacon` from `visibilitychange`/`pagehide` so the data survives unload. Observing `longtask` entries alongside lets you attribute input delay to a specific third-party script rather than blaming your own code.

Memory sits on this rung for a reason that only shows up in the field: an SPA never reloads, so the heap accumulates across a whole session and the page a user has had open for an hour is not the page you profiled. The classic leak is a global collection holding strong references to unmounted DOM nodes — the node is detached from the document but uncollectable. The diagnosis is mechanical (baseline snapshot, repeat the action, second snapshot, comparison view, filter detached, read the **retaining path**) and the fix is usually a single type change from a strong reference to a `WeakRef` or `WeakMap`.

```mermaid
flowchart TD
    START["A slow interaction is reported"] --> Q1{"Can you reproduce<br/>it locally?"}
    Q1 -- Yes --> LAB["Lab: profile it<br/>Performance panel, flame chart"]
    Q1 -- No --> FIELD["Field: check RUM at p75, not mean"]
    FIELD --> Q2{"Is p75 INP<br/>above 200ms?"}
    Q2 -- No --> TAIL["Look at p95 — an SLA tail issue,<br/>not a CWV failure"]
    Q2 -- Yes --> Q3{"Is the cost in input delay,<br/>processing, or presentation?"}
    Q3 -- "Input delay" --> LT["Attribute longtask entries<br/>third-party script or your own"]
    Q3 -- "Processing" --> HANDLER["Your handler — chunk it (Rung 4)"]
    Q3 -- "Presentation" --> RENDER["Paint cost — check layers and paint (Rungs 3, 7)"]
    LAB --> Q4{"Does it get worse<br/>the longer the session runs?"}
    Q4 -- Yes --> HEAP["Two heap snapshots, comparison view,<br/>filter detached, read retaining path"]
    Q4 -- No --> HOT["Find the hot frame (Rung 6)"]
```

**Handle:** Stream a realistic distribution of interaction timings — mostly fast, a meaningful slow tail — and compute p50, p75, p95, and the mean side by side. Watch the mean stay comfortable while p75 crosses the threshold. Then build the leak: a global `Map` of route to node, navigate repeatedly, snapshot, and fix it with `WeakRef`.

---

## Rung 9 — [Advanced] Performance budgets & regression CI
**Lesson:** [L09-perf-budget-regression.md](./lessons/L09-perf-budget-regression.md)

**Cluster: making it stay fast without you**

Every rung so far fixes a page once. This one keeps it fixed. A budget is just a set of maximum values — LCP, INP, CLS, TBT as the lab proxy, and JS bundle size as the leading indicator because every kilobyte must be downloaded, parsed, and compiled before the app can answer input — committed as config in the repo and reviewed like any other policy.

The loop is: on every PR, build baseline and head, measure both, diff each metric against its budget, and post a scorecard. The threshold design is the part that decides whether the gate survives contact with a real team. A tolerance band above budget before failing absorbs synthetic measurement variance, because a check that fails clean PRs gets disabled within a month. A warn zone below budget flags "you are approaching the wall" while it is still cheap to turn around. Making it a required status check is what gives it teeth; posting wins as well as regressions is what stops it being read purely as a cop.

The last piece is rhetorical and it matters: a budget defended in latency terms is an arbitrary engineering rule, and a budget defended in conversion terms is a business decision. The second one survives a roadmap argument.

**Handle:** Write the budget config for a real repo, then write the CI script that measures head and baseline and produces the scorecard as structured data. Deliberately regress the bundle and confirm the check fails and blocks. Then tune the tolerance band until clean PRs stop flapping.

---

## Rung 10 — [Master] Edge-streaming CWV
**Lesson:** [L10-edge-streaming-cwv.md](./lessons/L10-edge-streaming-cwv.md)

**Cluster: the decision that sets the ceiling on every other rung**

This is last because it is the only rung that can invalidate the others. Every metric traces the same pipeline — DNS/TCP/TLS, then TTFB, then FCP, then LCP, then INP, then CLS — and the rendering architecture decides where in that pipeline your bytes and your JavaScript land.

**CSR** ships empty HTML, so FCP waits on bundle download plus parse plus execute, LCP waits longer still because the hero URL lives inside the JavaScript, and CLS is poor because content is injected after a blank paint. **Full SSR** sends rendered HTML, which fixes FCP and LCP sharply, but server think time lands directly in TTFB and the whole bundle still ships for hydration — so INP stays bad. **Streaming SSR** flushes the shell immediately and streams chunks as boundaries resolve, and selective hydration stops one giant hydration task from owning INP. **Islands** pre-generate HTML served from a CDN near the user, shipping near-zero JS for static content, with the constraint that content must be static or fetched per-island on the client.

Edge delivery is the multiplier: proximity collapses round-trip time, which effectively removes TTFB for anything cacheable — Islands and streaming shells — while doing nothing for TTFB on strategies that require origin compute per request.

The conclusion that makes this the top rung: a client-rendered app with a large bundle cannot pass LCP on a slow connection no matter how well you execute Rungs 5, 6, and 7. When asset optimisation has run out of road, the remaining fix is architectural.

```mermaid
flowchart LR
    subgraph CSR["CSR"]
        C1["empty HTML"] --> C2["download + parse + execute JS"] --> C3["render → late FCP, later LCP, poor CLS"]
    end
    subgraph SSR["Full SSR"]
        S1["origin renders → TTFB grows"] --> S2["HTML paints early"] --> S3["full-bundle hydration → INP still poor"]
    end
    subgraph STREAM["Streaming SSR"]
        T1["shell flushed immediately"] --> T2["chunks stream as data resolves"] --> T3["selective hydration → INP recovers"]
    end
    subgraph ISL["Islands"]
        I1["prebuilt HTML from CDN → TTFB near zero"] --> I2["tiny per-island JS"] --> I3["LCP gated only on image download"]
    end
    EDGE["Edge delivery: collapses RTT"] -.helps most.-> STREAM
    EDGE -.helps most.-> ISL
    EDGE -.assets only.-> CSR
    EDGE -.assets only.-> SSR
```

**Handle:** Model all four strategies against four network profiles and compute TTFB, FCP, LCP, INP, and CLS for each of the sixteen combinations. Find the cells where no amount of asset work passes the budget, and write down, for each strategy, the constraint it imposes in exchange for the metric it buys.

---

Related: [rubric.md](./rubric.md) is the same ten rungs as a self-assessment with stuck-signals. [tools.md](./tools.md) lists the instruments, [debug.md](./debug.md) the diagnostic playbook, and [high-level-lesson.md](./high-level-lesson.md) the long-form narrative.
