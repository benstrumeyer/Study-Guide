# Critical rendering path & jank

> The browser must complete a specific pipeline before it can show you a single pixel — and every CSS file can pause that pipeline entirely.

## Intuition

Imagine a stage crew setting up before a performance. The **set must be fully built** (HTML parsed into the DOM) and the **lighting plan finalised** (CSS parsed into the CSSOM) before anyone decides which scenery is actually visible, where every piece sits, and what colours to paint it. Only then do the stagehands rush out and physically paint the floor.

Now imagine the lighting designer is still downloading their notes from the internet — the whole crew stops and waits. That is CSS being render-blocking.

Once the scene is finally painted, a separate **GPU rigging crew** (the compositor thread) handles all the smooth camera moves and spotlights. Crucially, the main crew and the GPU crew work in parallel. An animation that asks the main crew to re-measure and re-paint every frame (animating `top`) jams up the whole operation. An animation done entirely by the GPU crew (animating `transform`) never bothers the main crew at all.

## What's actually happening

The browser turns bytes into pixels through six ordered stages, together called the **critical rendering path (CRP)**:

1. **Parse HTML → DOM** — the HTML byte stream is tokenised into a tree of nodes.
2. **Parse CSS → CSSOM** — every `<link rel="stylesheet">` and `<style>` tag is parsed into the CSS Object Model. This is **render-blocking**: the browser will not proceed to the next step until the full CSSOM is built, so a large or slow-to-download stylesheet delays the first frame.
3. **Style calculation → Render Tree** — DOM + CSSOM are merged. Invisible nodes (`display:none`, `<head>`) are pruned; every visible node gets its computed styles attached.
4. **Layout (reflow)** — the browser calculates the exact pixel position and size of every box in the render tree. Changing `top`, `left`, `width`, `height`, `margin`, or `font-size` invalidates layout and forces this step to re-run.
5. **Paint** — each layer is rasterised to a bitmap: colours, text, images, borders, shadows. Changing `background-color` or `box-shadow` triggers paint but not layout.
6. **Composite** — the GPU assembles all the layers in the correct stacking order and draws the final frame on screen. Animating `transform` or `opacity` only touches this step; layout and paint are skipped entirely.

**Why it matters for animation:** at 60 fps the browser has ~16 ms per frame. If your JS animation changes `top` each frame, the browser must run layout + paint + composite before it can display the next frame — that is often more than 16 ms, causing the frame to be dropped (jank). If you use `transform: translateY()` instead, the compositor handles the move on the GPU thread while the main thread is free to do other work, easily hitting 60 fps.

The rule of thumb: **only `transform` and `opacity` are truly "free" animations** because they never leave the compositor stage.

## Walkthrough

The demo has two sections.

**CRP waterfall** — Press "Run" to step through each of the six phases in sequence. The bar for each phase is sized relative to how long that phase typically takes. The amber warning icon marks CSS parsing as render-blocking. The detail caption at the bottom explains what the browser is doing at that moment and what kinds of changes would trigger that phase to re-run. Press "Reset" to start over.

**Layout jank vs compositor animation** — Two mode buttons switch between `top` and `transform`. Press "Start" to begin animating a ball in a sine wave. The FPS counter (updated every 500 ms using `requestAnimationFrame` timestamps) shows the real cadence the browser is achieving.

- In `top` mode the animation sets `el.style.top` each rAF tick, forcing layout → paint → composite on every frame. On a loaded tab this can drop well below 60 fps.
- In `transform` mode the animation sets `el.style.transform: translateY()`, which the GPU compositor handles independently of the main thread. The FPS meter should read a stable 60 fps (or your screen's refresh rate).

Switching modes while the animation is running stops it so you can cleanly compare. Watch the FPS number change colour: green for ≥ 55 fps, amber for 30–54, red for < 30.

Edge cases to notice:
- Even `transform` may not hit 60 fps if the main thread is saturated with other JS work — the compositor does not wait for JS but JS can still block rAF from firing.
- The FPS meter itself uses rAF, so it measures the cadence at which the main thread is scheduling frames, not the raw GPU throughput.

## Tools

- **Chrome DevTools → Performance panel** — record a short interaction, look for long purple "Layout" bars and orange "Paint" bars in the flame chart; use it whenever an animation feels janky to find exactly which frame exceeded 16 ms and why.
- **Chrome DevTools → Rendering panel** (More tools → Rendering) — enable "Paint flashing" to see green overlays wherever the browser is repainting; animated `top` causes the whole box to flash every frame, animated `transform` causes no flashing at all.
- **Chrome DevTools → Layers panel** — shows which elements are promoted to their own GPU layer; use it when you suspect too many layers (layer explosion) or too few.
- **`will-change: transform`** — hint to the browser to promote an element to its own compositor layer before the animation starts, eliminating a one-time promotion cost; use sparingly — every extra layer consumes GPU memory.
- **`requestAnimationFrame`** — the correct way to drive JS animations; callbacks fire just before the browser paints, giving you one slot per frame; use instead of `setInterval`.
- **`performance.now()`** — high-resolution timestamps for FPS measurement and frame timing; use to build FPS counters or detect dropped frames in your own code.
- **Lighthouse (Performance audit)** — reports "Eliminate render-blocking resources" when stylesheets or synchronous scripts are delaying the first paint; run it in CI to catch regressions.
- **`<link rel="preload">` for CSS** — fetch a stylesheet at high priority before the parser discovers it, reducing the render-blocking window; use for above-the-fold critical CSS.
