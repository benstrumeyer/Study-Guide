# The Compositor, Raster, and the GPU
> Commit hands a snapshot of paint output to the compositor thread, tiles get rasterized into GPU textures, and the GPU process assembles draw quads into the final frame — which is why scrolling can stay smooth even while the main thread is buried.

**Tier:** 6/10 - Compositor | **Lesson handle:** `compositor-raster-and-gpu`

## Intuition

Picture a newspaper printing operation in the pre-digital era.

The **newsroom** (the main thread) writes the stories, decides the layout, and pastes everything onto master boards. That work is slow, creative, and unpredictable — sometimes a breaking story blows the whole evening.

But the newsroom does not print the paper. When a master board is finished, it gets handed — as a complete, frozen snapshot — to the **press room** (the compositor thread). The press room's job is mechanical and relentless: break the boards into plates, ink them, and run the presses on a fixed schedule. Critically, the press room can keep running *last night's plates* even if the newsroom is in chaos. If a reader just wants to flip pages (scroll), the press room can do that all by itself: the pages are already printed. It never has to phone the newsroom to ask "may I turn this page?"

And the actual physical printing? That happens on **the presses themselves** (the GPU process) — heavy machinery in a separate building, shared by every newsroom in the company, and deliberately kept away from the journalists so that a fire in one newsroom doesn't burn down the presses.

Three takeaways to carry through this lesson:

1. **The handoff is a snapshot.** The compositor works from a frozen copy of what the main thread produced, not a live view.
2. **The press room runs on its own clock.** Scrolling, many animations, and pinch-zoom can be serviced without ever waking the newsroom.
3. **The presses are shared and isolated.** One GPU process serves every tab, and it's sandboxed away from web content.

This is the architectural reason the previous five lessons' work (parse, style, layout, paint) can be slow *sometimes* without the page feeling dead: everything after commit lives on threads and processes that don't wait for JavaScript.

## What's actually happening

### Where we are in the pipeline

Lesson 5 ended with two outputs from the main thread's rendering steps:

- a **display list** per layer — recorded drawing commands ("fill this rect with blue," "draw this glyph run here"), not pixels;
- a **layer list** plus **property trees** — the compact data structures that say which content is grouped onto which layer, and how transforms, clips, effects (opacity, filters), and scroll offsets apply to each.

None of that is pixels yet. Turning it into pixels — and doing so on a strict per-frame schedule — is the job of three cooperating actors:

| Actor | Lives in | Job |
|---|---|---|
| Main thread | Renderer process | Runs JS, style, layout, paint; produces display lists + property trees |
| Compositor thread | Renderer process (same process, different thread) | Owns the committed snapshot; handles scroll/some animations; decides which tiles to rasterize; submits frames |
| Viz / display compositor + raster | GPU process | Rasterizes tiles into GPU textures; aggregates frames from all sources; issues the actual GPU draw calls to put pixels on screen |

In Chromium these pieces have names you'll see in traces and docs: the compositor library is **cc** ("Chrome compositor," though it's really a *content* compositor), and the display compositor in the GPU process is **Viz**. Under RenderingNG, rasterization itself was moved out of the renderer and into the GPU process ("out-of-process raster"), so "raster" today means: the compositor thread *schedules* raster work, and the GPU process *executes* it via Skia.

### Commit: the frozen handoff

At the end of the main thread's rendering update — after paint — comes **commit**. Commit copies the freshly painted display lists and updated property trees over to the compositor thread's data structures.

Two properties of commit matter enormously:

**It's synchronous-ish and brief.** During commit, the main thread and compositor thread synchronize so the copy is consistent — you never get half of frame N and half of frame N+1. Both threads pay a small cost here, which is one reason "more layers" isn't free: more layers means more stuff to commit.

**After commit, the main thread is released.** The instant commit finishes, the main thread can go back to running JavaScript, handling timers, whatever. Everything downstream — raster, drawing, the actual appearance of pixels — proceeds *without it*. This is the pipelining that lets a browser start on frame N+1's JavaScript while frame N is still being rasterized.

The compositor thread keeps the committed data in a tree structure, and Chromium historically uses a **pending tree / active tree** split: newly committed content lands in the pending tree, rasterization runs against it, and only when enough of it is rasterized does it get **activated** — swapped in as the active tree that's actually drawn. This double-buffering exists so the screen never shows a half-rastered new frame; you keep drawing the old content until the new content is ready.

```mermaid
sequenceDiagram
    participant M as Main thread (renderer)
    participant C as Compositor thread (cc)
    participant G as GPU process (raster + Viz)
    M->>M: JS → style → layout → paint (display lists)
    M->>C: COMMIT (copy display lists + property trees)
    Note over M: released — free to run JS again
    C->>C: tiling: split layers into tiles, prioritize
    C->>G: raster tasks for needed tiles
    G->>G: Skia rasterizes tiles → GPU textures
    G-->>C: tiles ready
    C->>C: activate (pending tree → active tree)
    C->>G: submit CompositorFrame (draw quads)
    G->>G: Viz aggregates frames from all clients
    G->>G: GPU draw calls → screen at next VSync
```

**Bold takeaway: after the brief commit handshake, every remaining step to pixels runs off the main thread — the main thread's next job can start immediately.**

### Tiling: don't rasterize the world

A layer can be enormous — think of a long article's scrolling contents, which might be tens of thousands of CSS pixels tall. Rasterizing all of it up front would waste memory and time on content nobody may ever scroll to.

So the compositor splits each layer's content into **tiles** — fixed-size rectangles (think "chunks of a mosaic") that can be rasterized, cached, and discarded independently. Tiling buys three things:

- **Prioritization.** Tiles in or near the viewport get rasterized first; far-offscreen tiles can wait or never happen.
- **Incrementality.** When a small region is invalidated (repainted), only the tiles it touches need re-rasterization.
- **Memory control.** There's a GPU-memory budget for tiles; the compositor evicts distant tiles when the budget is tight.

The compositor can also keep low-resolution or scaled versions of tiles for fast pinch-zoom, and it rasterizes a margin *around* the viewport (pre-painting ahead of the scroll direction) so ordinary scrolling doesn't outrun the rastered area.

When scrolling *does* outrun rasterization — you fling a page faster than tiles can be produced — you see **checkerboarding**: blank or solid-color regions where content should be, filled in a beat later. Checkerboarding is the visible signature of "compositing kept up, raster didn't." It's ugly, but notice what it is *not*: it is not jank. The scroll itself stayed responsive; only the content was late. That's the architecture making an explicit trade — responsiveness over completeness.

### Raster: display list in, GPU texture out

**Rasterization** executes a display list's drawing commands to produce actual pixels. In modern Chrome this is **GPU raster**: the raster work runs in the GPU process, using Skia to translate drawing commands into GPU operations, and the output tile lives directly in GPU memory as a texture. (There's a software-raster fallback path for machines with broken or blocklisted GPU drivers, where tiles are rasterized on the CPU into bitmaps and then uploaded.)

Image decoding rides along here too: a display list doesn't contain decoded image pixels, it contains references to encoded images. Decoding large images is expensive, so the raster subsystem decodes them off the main thread and caches the decoded results, keyed to the tiles that need them.

The important mental model: **paint is recording, raster is playback.** Paint (lesson 5, main thread) is cheap-ish because it just records commands. Raster (GPU process, this lesson) is where the per-pixel cost is actually paid — and it's paid off the main thread, in parallel, tile by tile, only for tiles that matter.

### Draw: quads, CompositorFrames, and Viz

Once enough tiles are ready and the pending tree activates, the compositor thread produces the frame's final description: a list of **draw quads**. A draw quad is roughly "draw this texture (or solid color) at this position on screen, with this transform, clip, and opacity." The quads, bundled with metadata, form a **CompositorFrame** — and this is what the renderer's compositor thread submits to the GPU process.

Here's the part people miss: your tab's renderer is *not* the only thing producing CompositorFrames. The browser UI (address bar, tab strip) produces them. Every cross-origin iframe in its own renderer process produces its own. Video can have its own surface. Inside the GPU process, the **Viz display compositor** performs **surface aggregation**: it collects the latest CompositorFrame from every contributing source, resolves them into a single global list of quads, and issues the GPU commands that draw the final screen, synced to the display's refresh (VSync).

Viz is also the origin of the frame heartbeat: it sends **BeginFrame** signals to each renderer's compositor thread, telling it "a new frame interval is starting — if you have something new, submit it." (Lesson 7 builds the full per-frame lifecycle on top of this signal.)

```mermaid
graph TD
    subgraph R1 [Renderer process: your page]
        MT[Main thread<br/>JS / style / layout / paint] -->|commit| CT[Compositor thread<br/>tiles, scroll, draw quads]
    end
    subgraph R2 [Renderer process: cross-origin iframe]
        CT2[Its own compositor thread]
    end
    subgraph B [Browser process]
        UI[Browser UI compositor<br/>tab strip, omnibox]
    end
    subgraph G [GPU process]
        RA[Raster: Skia → tile textures]
        VZ[Viz display compositor<br/>surface aggregation → GPU draw]
    end
    CT -->|raster tasks| RA
    CT -->|CompositorFrame| VZ
    CT2 -->|CompositorFrame| VZ
    UI -->|CompositorFrame| VZ
    VZ -->|pixels @ VSync| S[Screen]
```

**Bold takeaway: one shared GPU process rasterizes tiles and aggregates CompositorFrames from every renderer, iframe, and the browser UI into a single on-screen frame.**

Why a separate GPU process at all? Two reasons. **Stability:** GPU drivers crash; when they do, Chrome loses the GPU process and restarts it, instead of losing your tabs. **Security:** renderer processes are tightly sandboxed and are not allowed to talk to the GPU driver directly; they send command buffers to the GPU process, which validates and executes them. The GPU process is the single, guarded doorway to the hardware.

### The payoff: why scrolling survives a busy main thread

Now assemble the pieces. Suppose the main thread is stuck in a 400 ms JavaScript task, and the user scrolls.

1. Scroll input arrives at the compositor thread (input is routed there first precisely for this reason).
2. The compositor checks: does anything on the main thread *need* to know about this scroll before it can happen? If the scrolled region has no blocking handlers, the answer is no.
3. The compositor updates the scroll offset in the **scroll property tree** — a pure transform change. No new painting is needed; the content's tiles already exist.
4. It emits a new CompositorFrame with the same tiles at shifted positions. Viz draws it. The page scrolls at full frame rate.
5. The main thread finds out about the scroll *later* (your `scroll` event fires whenever the main thread gets around to it — which is why `scroll` events are documented as async and can't be canceled).

The same off-main-thread service applies to **compositor-driven animations**: declarative animations of `transform` and `opacity` (CSS animations/transitions on those properties, and equivalent Web Animations) can be ticked entirely on the compositor thread, because they only mutate property-tree values applied to existing textures — no style, layout, paint, or raster required per frame. This is the deep reason for the advice you've heard since lesson 1: *animate transform and opacity*. It's not superstition; it's this thread boundary.

There's one classic way to forfeit the whole benefit: **non-passive event listeners**. If you register a `touchstart`, `touchmove`, or `wheel` listener without `{ passive: true }` on (or above) the scrolling region, the compositor cannot know whether your handler will call `preventDefault()` to cancel the scroll. So it must stop, forward the event to the main thread, and *wait for JavaScript to run* before scrolling. Your busy main thread is now back in the scroll path, and scrolling janks exactly as badly as everything else. `{ passive: true }` is you promising "I will never cancel this," which lets the compositor scroll immediately and inform the main thread in parallel.

```mermaid
flowchart TD
    A[User scrolls / touches] --> B{Blocking wheel or touch\nlistener on this region?}
    B -- "No, or passive: true" --> C[Compositor updates scroll offset\nin property trees]
    C --> D[New CompositorFrame from existing tiles]
    D --> E[Smooth scroll, main thread never consulted]
    B -- "Yes, non-passive" --> F[Event dispatched to main thread]
    F --> G{Main thread busy?}
    G -- Yes --> H[Scroll waits behind the long task → jank]
    G -- No --> I[JS runs, may preventDefault, then scroll proceeds]
```

**Bold takeaway: scrolling is main-thread-free by default — a single non-passive touch or wheel listener puts the main thread back on the critical path.**

> **Common misconception:** "The compositor thread runs on the GPU." No. The compositor thread is an ordinary CPU thread inside your page's renderer process — the same process as the main thread, just a different thread. What lives in the *GPU process* (a separate process, still mostly CPU code) is rasterization and the Viz display compositor, and only the final drawing commands execute on actual GPU hardware. Three distinct things: compositor **thread** (renderer, CPU), GPU **process** (separate process, CPU code driving the GPU), and the GPU **hardware** itself. Traces and docs only make sense once you keep these apart.

### What the compositor can and cannot save you from

Be honest about the limits, because "the compositor makes scrolling free" over-promises:

- **It can't invent content.** If raster falls behind (huge complex layers, tight GPU memory, low-end device), you get checkerboarding or delayed content, even though scroll positions update smoothly.
- **It can't run your layout.** If your "animation" is actually driven by JavaScript mutating `top`/`left`/`width` every frame, every frame needs the full main-thread pipeline; the compositor just faithfully displays whatever late frames it receives.
- **It can't skip commit.** If the main thread produces a new frame (any DOM/style change), the pipeline still funnels through commit, and monster layers or thousands of layers make commit and activation themselves slow.
- **Layer explosion has real costs.** Every composited layer consumes GPU memory for its textures and adds commit/activation/aggregation overhead. Promoting everything "for performance" trades a paint problem for a memory-and-commit problem — this is the tension `will-change` sits in, treated properly in lesson 9.

## The workflow (copy this)

Goal: given a real page, *observe* the commit → raster → draw machinery and verify which work is escaping the main thread. Chrome DevTools, any moderately rich page (a long news article works well).

1. **See the threads.** DevTools → Performance panel → record while scrolling the page for a few seconds → stop. In the track list, expand your page's frame: you'll see **Main** and, separately, a compositor/raster section (Chrome surfaces these as separate tracks; naming varies slightly by version — look for "Compositor," "Raster," and "GPU" tracks). Confirm scrolling activity (frame production) continues on the compositor/GPU tracks even during main-thread activity.
2. **Prove scroll independence.** In the Console, run a deliberate main-thread stall: `const t = performance.now(); while (performance.now() - t < 2000);` — and immediately try to scroll during those 2 seconds (start the scroll fling *before* running it, or bind the stall to a button). The page keeps scrolling. Rubber-ducky explain why: tiles already exist; the compositor only shifts a scroll offset.
3. **Break scroll independence.** Add `document.addEventListener('wheel', e => {}, { passive: false });` then repeat step 2 with a mouse wheel. Feel the difference. Remove it, add the same listener with `{ passive: true }`, and confirm smoothness returns. You've just toggled the compositor's fast path by hand.
4. **See the layers.** DevTools → More tools → **Layers** panel. Rotate the 3D view. Identify: the document's main scrolling layer, any layers created by `transform`/`will-change`/video/canvas, and each layer's memory estimate. Ask of every layer: *what earned this its promotion?* (Lesson 5's criteria.)
5. **Catch checkerboarding raster.** In the Performance panel record a very fast fling down a long, image-heavy page. Look for raster tasks racing during the scroll, and visually for flashes of blank content during the fling. Correlate: blank flash ↔ raster tasks still running for those tiles.
6. **Classify an animation.** Find (or make) a CSS animation on `transform`, record it, and confirm the Main track is *idle* while frames are still produced. Then change the animation to `left` and record again: now every frame lights up Main with style/layout/paint. This single A/B is the most persuasive demo of the thread boundary you will ever run.

## Produce the artifact

Build a one-page demo, `compositor-lab.html`, that makes the thread boundary undeniable, plus a short annotated writeup.

**The demo page must contain:**

1. A tall scrollable body (several viewport-heights of text/images).
2. Two visually identical animated boxes, side by side, animating the same visual motion — one via `transform: translateX(...)` (CSS animation), one via JavaScript setting `el.style.left` in a `requestAnimationFrame` loop.
3. A **"Jam the main thread"** button that busy-loops for 2 seconds (`while (performance.now() - t < 2000);`).
4. A checkbox that toggles a non-passive `wheel`/`touchmove` listener on `document` (adds it with `{ passive: false }`, removes on uncheck).

**The experiment protocol (run it, record results):**

- Press the jam button while both boxes animate. Predict, then observe: which box freezes for 2 seconds, which keeps moving?
- Scroll during the jam with the checkbox off, then on. Predict, then observe.
- Record each scenario in the Performance panel; save/screenshot the traces.

**The writeup (half a page, in your own words):** for each of the four observations, name the exact mechanism from this lesson that explains it — commit snapshot, compositor-ticked animation, property-tree scroll offset, or blocking input listener. If any observation surprised you, say which prediction was wrong and why.

You've cleared this rung when a reader of your writeup could reconstruct the renderer's thread/process diagram from your explanations alone.

## Pitfalls

- **Conflating the compositor thread with the GPU process.** They're two hops apart. Symptoms of the confusion: expecting `will-change: transform` to "use the GPU" for arbitrary work, or being baffled that a "GPU-accelerated" page still janks when the *commit* is slow.
- **Believing composited = free.** Every promoted layer costs texture memory, commit time, and aggregation work. On memory-constrained phones, layer explosion causes evictions, checkerboarding, and even renderer kills. Promote for a reason, not as a talisman.
- **Adding wheel/touch listeners at the document level "just to observe."** Analytics snippets and scroll-tracking libraries are notorious for this. One non-passive listener at the top of the tree opts your entire page out of compositor-first scrolling. Audit third-party scripts for it.
- **Assuming `scroll` events can throttle or cancel scrolling.** They fire after the fact, on the main thread, at whatever rate it can manage. Work keyed off `scroll` events (parallax via JS, sticky-header math) is inherently one-or-more frames behind compositor scrolling — which is why JS-driven parallax visually "swims" against the scroll on busy pages.
- **Reading checkerboarding as jank and "fixing" the wrong thing.** Blank tiles during a fling are a *raster throughput* problem (too much complex content per tile, giant images, low-end GPU) — not a main-thread problem. Profiling JS won't help; simplifying paint cost and image sizes will.
- **Testing scroll performance only on a dev-class machine.** Raster and GPU memory budgets are where cheap Android hardware diverges hardest from a desktop. The architecture is the same; the point at which raster falls behind is wildly different.

## Terms used

- **Commit** — the brief synchronized handoff copying display lists + property trees from the main thread to the compositor thread.
- **cc** — Chromium's compositor library, running the compositor thread inside each renderer process.
- **Pending tree / active tree** — the compositor's double buffer: new commits land in the pending tree; it activates (becomes the drawn, active tree) once sufficiently rasterized.
- **Activation** — the pending→active swap.
- **Tile** — a fixed-size rectangle of a layer's content; the unit of rasterization, caching, prioritization, and eviction.
- **Rasterization (raster)** — executing display-list drawing commands to produce actual pixels; in modern Chrome, performed in the GPU process via Skia, outputting GPU textures.
- **Checkerboarding** — visibly blank/placeholder regions shown when scrolling outruns tile rasterization.
- **Draw quad** — an instruction to draw a texture (or color) at a screen position with a given transform/clip/opacity; the atoms of a submitted frame.
- **CompositorFrame** — the bundle of draw quads + metadata a compositor submits to the GPU process for one frame.
- **Viz** — the display compositor in the GPU process; aggregates CompositorFrames from all renderers and the browser UI and issues the final GPU draw, synced to VSync.
- **Surface aggregation** — Viz's merging of frames from multiple sources (tabs, iframes, browser UI) into one screen image.
- **BeginFrame** — the per-refresh signal Viz sends to compositors saying a new frame interval has started.
- **GPU process** — the single sandboxed process that talks to the GPU driver on behalf of all renderers; isolates driver crashes and enforces security.
- **Passive event listener** — a listener registered with `{ passive: true }`, promising never to call `preventDefault()`, which keeps scrolling on the compositor fast path.
- **Compositor-driven animation** — a declarative `transform`/`opacity` animation ticked on the compositor thread with no per-frame main-thread work.

## Going deeper

- **"Inside look at modern web browser" (parts 3–4), Mariko Kosaka, Chrome developer blog** — the canonical illustrated walkthrough of renderer threads, commit, tiling, raster, and why compositor scrolling works; this lesson's spine.
- **Chrome RenderingNG architecture docs (developer.chrome.com: "RenderingNG architecture" and "RenderingNG data structures")** — the authoritative current description of cc, Viz, CompositorFrames, property trees, and the GPU-process raster design.
- **"VideoNG" and "How Chromium's display compositor works" material in the RenderingNG series** — for surface aggregation and how video and iframes contribute frames.
- **web.dev: "Rendering performance" and "Stick to compositor-only properties and manage layer count"** — the applied guidance layer over this architecture.
- **web.dev / MDN on passive event listeners** (`addEventListener` options) — the precise semantics of `passive` and why touch/wheel listeners block scrolling by default.
- **Chromium source docs: `cc/README.md`** in the Chromium repository — for when you want the engineers' own description of the compositor, trees, tiling, and activation. Denser, but primary.

## Check yourself

1. What exactly is copied at commit, from where to where — and what is the main thread free to do the moment commit completes?
2. Why does the compositor split layers into tiles instead of rasterizing each layer whole? Name at least two benefits.
3. Trace what happens, actor by actor, when a user scrolls a page whose main thread is blocked for 400 ms (no touch/wheel listeners registered). Why is no new raster work usually needed?
4. A teammate adds `document.addEventListener('touchmove', handler)` for an analytics library. What did this change about scrolling, mechanically, and what one-argument fix restores the fast path (assuming the handler never cancels scrolls)?
5. Distinguish the compositor thread, the GPU process, and the GPU hardware: where does each live, and which pipeline steps run on each?

<details><summary>Answers</summary>

1. Commit copies the freshly painted **display lists** and updated **property trees** from the main thread to the compositor thread's (pending) tree, in a brief synchronized handshake. The moment it completes, the main thread is released to run JavaScript, timers, or start the next frame's work — raster and draw proceed without it.
2. Tiles enable **prioritization** (viewport-adjacent tiles first, offscreen tiles deferred or skipped), **incremental invalidation** (a small repaint only re-rasters the tiles it touches), and **memory management** (tiles are individually cached and evicted against a GPU-memory budget). They also let scrolling reuse already-rastered content.
3. Input routing delivers the scroll to the **compositor thread**. With no blocking listeners, it doesn't consult the main thread: it updates the scroll offset in the **scroll property tree**, builds a new **CompositorFrame** referencing the *existing* tiles at shifted positions, and submits it to **Viz** in the GPU process, which aggregates and draws it at the next VSync. No new raster is needed because the visible content's tiles were already rasterized (including pre-painted margin beyond the viewport); the main thread learns about the scroll later via an async `scroll` event.
4. The listener is **non-passive by default** for `touchmove`, so the compositor can no longer scroll immediately — it must dispatch the event to the main thread and wait to learn whether `preventDefault()` cancels the scroll, putting main-thread latency (and any long task) into the scroll path. Fix: register with `{ passive: true }`, which promises never to cancel, restoring compositor-first scrolling.
5. **Compositor thread:** a CPU thread inside the page's renderer process; runs cc — commit receipt, tiling decisions, compositor-driven scroll/animations, draw-quad/CompositorFrame production. **GPU process:** a separate sandboxed process shared by all renderers; runs raster (Skia executing display lists into textures) and Viz (surface aggregation, final draw submission). **GPU hardware:** executes the actual draw/raster commands the GPU process issues via the driver. "Uses the GPU" claims are meaningful only when you say which of the three you mean.

</details>

## TL;DR

- Commit is a brief synchronized copy of display lists + property trees from main thread to compositor thread; afterward the main thread is free — everything downstream runs without it.
- The compositor double-buffers content (pending tree → activation → active tree) so the screen never shows half-rastered frames.
- Layers are split into **tiles**: rasterized by priority (viewport first), cached, and evicted under a GPU-memory budget; falling behind shows as **checkerboarding**, not jank.
- Paint records; **raster plays back** — in the GPU process, via Skia, producing GPU textures.
- The compositor emits **draw quads** in a **CompositorFrame**; **Viz** in the GPU process aggregates frames from all renderers, iframes, and browser UI, and draws the screen at VSync.
- One sandboxed **GPU process** serves everything — isolating driver crashes and guarding hardware access.
- Scrolling is compositor-native: a property-tree offset change over existing tiles, so it survives a blocked main thread.
- Declarative `transform`/`opacity` animations tick on the compositor thread with zero per-frame main-thread work — the real reason they're the "cheap" properties.
- One non-passive `touch`/`wheel` listener re-inserts the main thread into the scroll path; `{ passive: true }` restores the fast path.
- Layers aren't free: each costs texture memory plus commit/aggregation time — promote deliberately.
