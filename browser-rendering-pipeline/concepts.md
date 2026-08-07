# The Browser Rendering Pipeline — The Route Up

Ten rungs from "the screen just updates" to architect-level judgment about how bytes become pixels. Each rung assumes only the rungs below it. Canon sources: Chrome's "Inside look at modern web browser" series, the RenderingNG docs, and web.dev's rendering-performance guides.

## Rung 1 — Frame Watcher
**Concepts:** frames and refresh rate, the ~16.7 ms frame budget at 60 Hz, jank as a missed deadline, the bird's-eye pipeline (bytes → DOM → style → layout → paint → composite), main thread vs other threads at a glance.

**Handle:** *The browser is a flipbook artist with a 16-millisecond deadline per page.*

Lesson: [L01 — Pixels on a Schedule](./lessons/L01-pixels-on-a-schedule.md)

## Rung 2 — Parser
**Concepts:** tokenization and DOM tree construction, parser-blocking scripts, `defer`/`async`, the preload scanner and speculative fetching, CSS parsing into the CSSOM, render-blocking vs parser-blocking resources.

**Handle:** *Scripts stop the parser, but a scout runs ahead fetching everything it can see.*

Lesson: [L02 — Parsing: DOM, CSSOM, and the Preload Scanner](./lessons/L02-parsing-dom-cssom-preload-scanner.md)

## Rung 3 — Stylist
**Concepts:** style recalculation, selector matching and computed style, the layout tree vs the DOM (`display: none`, pseudo-elements, anonymous boxes), style invalidation and why the browser recalcs subtrees rather than the world.

**Handle:** *Style recalc is a courtroom: every element stands trial against every selector, and the computed style is the verdict.*

Lesson: [L03 — Style Recalc and the Layout Tree](./lessons/L03-style-recalc-and-the-layout-tree.md)

## Rung 4 — Surveyor
**Concepts:** layout (reflow), box geometry, containing blocks, why one size change can cascade page-wide, dirty bits and incremental layout, layout-triggering properties, the fragment tree as RenderingNG's immutable layout output.

**Handle:** *Layout is surveying: move one fence post and every neighbor's property line gets re-measured.*

Lesson: [L04 — Layout and Reflow](./lessons/L04-layout-and-reflow.md)

## Rung 5 — Painter
**Concepts:** paint as recording a display list (paint records), paint order and stacking contexts, paint invalidation and damage rects, layerization — what gets promoted to its own composited layer and what that costs in memory.

**Handle:** *Paint writes the recipe; nothing hits the pan yet — and some ingredients get their own pan entirely.*

Lesson: [L05 — Paint and Layerization](./lessons/L05-paint-and-layerization.md)

## Rung 6 — Compositor
**Concepts:** the compositor thread, commit (main thread hands the compositor a snapshot), tiling and rasterization, the GPU process and textures, draw quads and the display compositor, why scrolling survives a busy main thread.

**Handle:** *The compositor is a collage artist on another thread: it can slide the pre-rastered pieces around even while the painter is stuck.*

Lesson: [L06 — The Compositor, Raster, and the GPU](./lessons/L06-compositor-raster-and-gpu.md)

## Rung 7 — Frame Conductor
**Concepts:** the full per-frame lifecycle in order (input → rAF → style → layout → paint → commit → composite), VSync and BeginFrame scheduling, where requestAnimationFrame sits and why it beats setTimeout for visual work, dropped frames and checkerboarding.

**Handle:** *Every frame is the same concert program in the same order, and VSync is the conductor's baton.*

Lesson: [L07 — The rAF-Aligned Frame Lifecycle](./lessons/L07-raf-frame-lifecycle.md)

## Rung 8 — Trigger Tracker
**Concepts:** the three change classes — layout+paint+composite, paint+composite, composite-only; why transform and opacity are compositor-friendly; property-to-pipeline mapping for the common properties; JS reads that force early pipeline work (offsetHeight, getBoundingClientRect, getComputedStyle).

**Handle:** *Every property change enters the pipeline at some floor and rides it all the way down — the cheap ones board at the bottom.*

Lesson: [L08 — What Triggers Layout, Paint, or Composite](./lessons/L08-layout-paint-composite-triggers.md)

## Rung 9 — Jank Surgeon
**Concepts:** forced synchronous layout, layout thrashing and the read-write interleave, batching reads before writes, will-change done right (and layer explosion done wrong), transform-based and off-main-thread animation, CSS containment and content-visibility as work-skipping contracts.

**Handle:** *Never ask the surveyor a question right after moving a fence post — batch your questions, then your moves.*

Lesson: [L09 — Thrashing, Forced Sync Layout, and the Escape Hatches](./lessons/L09-thrashing-and-escape-hatches.md)

## Rung 10 — Pipeline Architect
**Concepts:** INP mechanics (input delay, processing duration, presentation delay mapped to pipeline stages), CLS mechanics (layout shift detection, impact fraction × distance fraction), RenderingNG's architecture as a predictive model, architect-level calls: animation strategy, layer budgets, containment vs virtualization, reasoning before profiling.

**Handle:** *INP and CLS are not scores, they are stack traces of the pipeline — read them like one.*

Lesson: [L10 — INP, CLS, and Architect-Level Judgment](./lessons/L10-inp-cls-architect-judgment.md)
