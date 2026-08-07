# The Browser Rendering Pipeline

> From bytes to pixels: a 10-rung ladder through parsing, style, layout, paint, and compositing — until jank is a diagnosis, not a mystery.

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Pixels on a Schedule](./lessons/L01-pixels-on-a-schedule.md) | Every frame is a fixed pipeline racing a hard deadline — jank is just the pipeline missing its train. |
| 2 | [Parsing: DOM, CSSOM, and the Preload Scanner](./lessons/L02-parsing-dom-cssom-preload-scanner.md) | How HTML streams into a DOM incrementally, scripts freeze parsing, the preload scanner races ahead, and CSS becomes the render-blocking CSSOM. |
| 3 | [Style Recalc and the Layout Tree](./lessons/L03-style-recalc-and-the-layout-tree.md) | Selector matching produces computed styles, the layout tree diverges from the DOM, and invalidation sets keep recalc cheap. |
| 4 | [Layout and Reflow](./lessons/L04-layout-and-reflow.md) | Layout turns styled boxes into geometry, why one change cascades, and how RenderingNG freezes results into an immutable fragment tree. |
| 5 | [Paint and Layerization](./lessons/L05-paint-and-layerization.md) | Paint records display-list commands ordered by stacking contexts; layerization decides what gets its own composited layer. |
| 6 | [The Compositor, Raster, and the GPU](./lessons/L06-compositor-raster-and-gpu.md) | Commit, tiling, raster into GPU textures, and draw quads — why scrolling stays smooth while the main thread is buried. |
| 7 | [The rAF-Aligned Frame Lifecycle](./lessons/L07-raf-frame-lifecycle.md) | The fixed per-frame program (input → rAF → style → layout → paint → commit → composite) driven by VSync BeginFrame. |
| 8 | [What Triggers Layout, Paint, or Composite](./lessons/L08-layout-paint-composite-triggers.md) | Classify CSS property changes by pipeline entry stage and spot the JS reads that force the pipeline to run early. |
| 9 | [Thrashing, Forced Sync Layout, and the Escape Hatches](./lessons/L09-thrashing-and-escape-hatches.md) | Spot read-write thrashing, fix it by batching, and skip pipeline work with will-change, transforms, containment, and content-visibility. |
| 10 | [INP, CLS, and Architect-Level Judgment](./lessons/L10-inp-cls-architect-judgment.md) | Decompose INP and CLS into pipeline stages and make animation, layer, and containment decisions from the model before the profiler confirms them. |
