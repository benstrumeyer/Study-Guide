# The Render Pipeline

> **The core mental move**: getting pixels on screen is a multi-stage pipeline — style, layout, paint, composite. Which stage your change re-triggers, and how often, is the difference between a smooth UI and a janky one.

**Tier:** Beginner  ·  **Lesson handle:** Take an animation done by animating `top`/`left` (forces layout every frame) and rewrite it to animate `transform: translate` (compositor-only). Describe which pipeline stages each version triggers per frame and why one holds 60fps while the other drops frames.

---

## Intuition

In Rung 1 you learned that the DOM is a tree the browser owns, and that touching it costs something. This rung answers the natural next question: *why* does touching it cost something, and why do some touches cost far more than others?

The answer is that the DOM tree is not the screen. Between "the tree changed" and "the pixels changed" sits a pipeline of work the browser must do: figure out what styles apply, calculate where every box goes, fill in the colors, and assemble the result. Each stage takes time. And here's the lever: *different changes restart the pipeline at different points.* Change something geometric — a width, a position — and the browser must recompute the layout of potentially the whole page, then repaint, then recomposite: the full pipeline. Change just a color and it can skip layout. Change just a `transform` or `opacity` and it can often skip layout *and* paint, handing the work to the compositor, which is so cheap it can run on the GPU at 60fps without bothering the main thread.

This is the secret behind why "the same" animation is silky in one implementation and stuttery in another. They look identical but ask the browser for completely different amounts of work per frame. Once you can see the pipeline, performance stops being mysterious folklore ("use transforms, they're faster") and becomes mechanical reasoning ("transform skips layout and paint, so it's compositor-only, so it's cheap").

---

## What's Actually Happening

### The pipeline, stage by stage

To turn the DOM + CSS into pixels, the browser runs roughly these stages:

1. **Style (recalculate styles)** — for each node, determine which CSS rules apply and compute the final value of every property (the "computed style"). Triggered when styles or the tree change.
2. **Layout (a.k.a. reflow)** — compute the *geometry*: the size and position of every box, given the computed styles and the viewport. This is global-ish: because boxes affect each other (a wider element pushes its siblings, a taller one extends its parent), changing one element's geometry can force recalculating large parts of the tree. Layout is the expensive stage.
3. **Paint** — produce the actual pixels for each element: text, colors, borders, shadows, images. The output is essentially bitmaps ("paint records") for layers of the page.
4. **Composite** — assemble the painted layers into the final image in the right order, applying layer-level transforms and opacity. This can happen on the GPU, on a separate thread (the compositor thread), independent of the main thread.

The key fact: **these stages run in order, and a change enters the pipeline at the earliest stage it affects, then everything after it must re-run.** Affect geometry → you start at layout → layout, paint, composite all redo. Affect only paint → you start at paint → paint and composite redo, layout skipped. Affect only compositing → you start at composite → only composite runs.

```mermaid
flowchart LR
    S["Style"] --> L["Layout"] --> P["Paint"] --> C["Composite"]
    Geo["Geometry change<br/>(width, top, left)"] -.->|"enters at"| L
    Vis["Visual-only change<br/>(color, box-shadow)"] -.->|"enters at"| P
    Trans["transform / opacity change"] -.->|"enters at"| C
```

*Where a change enters the pipeline determines how much of it must re-run.*

### The 60fps budget

Most screens refresh 60 times per second, so to feel smooth the browser must produce a new frame every ~16.7ms. That budget covers *everything* for that frame: running your JS (Rung 3), then whichever pipeline stages your changes triggered. Blow the budget — because layout had to recompute the whole page, or your JS ran long — and the frame is late: the browser drops it, and the user sees jank (stutter). So the performance question for any per-frame work is: *does this fit in 16.7ms?* Compositor-only changes almost always do (and can even run when the main thread is busy). Full-pipeline changes on a large page often don't.

### Why `transform` beats `top`/`left`

Animating `left` from 0 to 300px: each frame changes the element's *position*, which is geometry, which means **layout** must recompute (this element moved, do siblings/parents shift?), then **paint**, then **composite** — the full pipeline, every frame, on the main thread. On a complex page, layout alone can eat the whole budget.

Animating `transform: translateX()` from 0 to 300px: a transform doesn't change the element's box in the layout — the layout thinks it's still where it was. The browser can promote the element to its own compositor layer (painted once) and then just *move that layer* each frame during **composite**. No layout, no repaint — just the GPU sliding a pre-painted bitmap. That's why it holds 60fps even on heavy pages and even if the main thread is briefly busy. `opacity` works the same way (compositor can fade a layer without repainting it). These two — `transform` and `opacity` — are the "cheap to animate" properties precisely because they're compositor-only.

### Layout thrashing: the self-inflicted wound

A particularly nasty pattern: in a loop, you *write* to the DOM (change a style) and then *read* a layout value (`offsetHeight`, `getBoundingClientRect`). The read forces the browser to do layout *right now* to give you an accurate answer (it can't return a stale value). So write-read-write-read in a loop forces a fresh, synchronous layout on every iteration — "layout thrashing" or "forced synchronous layout." The fix is to batch: do all your reads first (one layout), then all your writes. Frameworks and libraries take pains to batch DOM writes for exactly this reason.

```mermaid
sequenceDiagram
    participant JS as Your JS loop
    participant Browser
    loop Each iteration
        JS->>Browser: Write style
        JS->>Browser: Read offsetHeight
        Browser-->>JS: Forced synchronous layout, then the value
    end
```

*Interleaving writes and reads forces a fresh layout on every single iteration.*

### The main thread does this, alongside your JS

Critically, style, layout, and paint normally happen on the **same main thread** that runs your JavaScript (Rung 3). So they compete for the same 16.7ms. Long JS delays rendering; expensive layout delays your JS's next chance to run. Compositing is the exception that can run off-thread, which is the deeper reason compositor-only animations stay smooth even when the main thread is janky — they've escaped the contention.

---

## The Workflow (copy this)

When something animates or updates and feels janky:

**Step 1: Identify what's changing per frame.** Which CSS properties or DOM attributes change on each update? List them.

**Step 2: Classify each change by pipeline entry point.** Geometry (width, height, top, left, margin, font-size, adding/removing nodes) → enters at **layout** (most expensive). Visual-only (color, background, box-shadow, visibility) → enters at **paint**. `transform`/`opacity` → **compositor-only** (cheapest). (CSS-Triggers-style references list these per property.)

**Step 3: Push the change later in the pipeline.** Can you achieve the same visual with a compositor-only property? Position via `transform: translate` instead of `top`/`left`; show/hide via `opacity` instead of layout-affecting properties; scale via `transform: scale` instead of `width`/`height`.

**Step 4: Kill layout thrashing.** Scan loops for interleaved DOM writes and layout reads. Batch: read all measurements first, then apply all writes.

**Step 5: Measure, don't guess.** Use the Performance panel: record the interaction and look for long "Layout"/"Recalculate Style"/"Paint" bars and dropped frames. Confirm your hypothesis about which stage is the cost.

**Step 6: Mind layer count.** Promoting elements to compositor layers (`will-change: transform`) helps animation but each layer uses memory; don't promote everything ("layer explosion").

---

## Produce the Artifact

The artifact is a **per-frame pipeline comparison** of the two animations.

```css
/* Version A: animate position (geometry) */
.box-a { position: absolute; left: 0; transition: left 300ms linear; }
.box-a.move { left: 300px; }

/* Version B: animate transform (compositor) */
.box-b { transform: translateX(0); transition: transform 300ms linear; }
.box-b.move { transform: translateX(300px); }
```

**Version A — animating `left`:**
- Per frame, `left` changes → the element's box position changes → **Layout** must run (did this displacement move or resize anything else?). Then **Paint** (the moved region must be repainted). Then **Composite**.
- Pipeline per frame: **Style → Layout → Paint → Composite** — the whole thing, on the main thread.
- On a simple page this might fit in 16.7ms; on a complex page with many boxes, layout alone can blow the budget, dropping frames → visible stutter. And if any JS is also running this frame, they contend.

**Version B — animating `transform`:**
- The transform doesn't alter the layout box — the browser still thinks the element is at `translateX(0)`'s position for layout purposes. It paints the element once onto its own layer, then each frame just repositions that layer.
- Pipeline per frame: **Composite** only — no style recalc of geometry, no layout, no repaint. The compositor (often GPU, often off-main-thread) slides the pre-painted layer.
- Result: trivially within budget, holds 60fps even on heavy pages, and survives a briefly busy main thread.

```mermaid
flowchart LR
    subgraph VA["Version A: animate left, per frame"]
        A1["Style"] --> A2["Layout"] --> A3["Paint"] --> A4["Composite"]
    end
    subgraph VB["Version B: animate transform, per frame"]
        B1["Composite only"]
    end
```

*Same visible motion, wildly different amounts of work per frame.*

**The conclusion (the deliverable):** the two animations are *visually identical* — a box slides 300px — but Version A asks for the full pipeline 60×/second on the main thread while Version B asks only the compositor. That single difference — which pipeline stage the change enters at — is why one is smooth and one janks. The rule generalizes: to animate cheaply, animate `transform` and `opacity`; to update cheaply in general, avoid forcing layout when paint or composite would do.

---

## Pitfalls

### Pitfall 1: Animating layout properties

Animating `top`/`left`/`width`/`height`/`margin` forces per-frame layout and janks on complex pages. The fix: animate `transform`/`opacity`; express movement and scaling as transforms.

### Pitfall 2: Layout thrashing in loops

Interleaving DOM writes with layout reads (`offsetTop`, `getBoundingClientRect`) forces a synchronous layout each iteration. The fix: batch — read all, then write all.

### Pitfall 3: Assuming "it looks simple, so it's cheap"

Visual simplicity says nothing about pipeline cost; a tiny moving dot animated via `left` still triggers full layout. The fix: classify by property, not by appearance.

### Pitfall 4: Layer explosion

Slapping `will-change: transform` on everything creates many compositor layers, ballooning memory and sometimes *hurting* performance. The fix: promote only the few elements you're actually animating, and remove the hint when done.

### Pitfall 5: Guessing instead of profiling

Optimizing the wrong stage wastes effort. The fix: record in the Performance panel and read which stage (Style/Layout/Paint) the time is actually in.

---

## Terms Used

- **Render pipeline** — the ordered stages (style → layout → paint → composite) that turn DOM + CSS into pixels.
- **Style recalculation** — computing which rules apply and the final property values per node.
- **Layout (reflow)** — computing box geometry (size/position); expensive and can cascade across the tree.
- **Paint** — producing the pixels (colors, text, borders) for laid-out boxes.
- **Composite** — assembling painted layers into the final image; can run on the GPU/off-main-thread; handles layer transforms and opacity.
- **Compositor-only property** — `transform` and `opacity`: changeable without layout or paint, hence cheap to animate.
- **Frame budget (~16.7ms)** — the time per frame at 60fps for JS plus pipeline work; exceeding it drops frames (jank).
- **Layout thrashing (forced synchronous layout)** — forcing repeated layout by interleaving DOM writes and layout reads.
- **`will-change` / layer promotion** — hinting the browser to give an element its own compositor layer; powerful but memory-costly.

---

## Going Deeper

**What to read next:**

- web.dev "Rendering performance" and "Stick to compositor-only properties and manage layer count" — the canonical, accurate explanation with the property classifications.
- The old "CSS Triggers" reference (csstriggers.com) for which properties hit layout vs paint vs composite — a handy lookup, even if not every entry is current.
- MDN "Critical rendering path" — ties the pipeline to first-load performance (relevant again at Rung 8).

**Practice:**

Build the two-box demo from the artifact, open the Performance panel, record each animation, and read the frames: you'll *see* the Layout/Paint bars in Version A and their absence in Version B. Watching it in the profiler converts the rule into intuition.

**Bridge to Rung 3:**

Layout, paint, and your JavaScript all share one main thread — which means the pipeline and your code are in constant competition for the same 16.7ms. The next rung opens up that thread: the event loop, why long JS freezes the page, and what "async" really means when there's only one thread to run on.
