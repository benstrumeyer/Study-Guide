# Paint and Layerization
> Paint doesn't draw pixels — it records drawing commands into a display list ordered by stacking contexts, and layerization then decides which slices of that recording deserve their own composited layer.

**Tier:** 5/10 - Painter | **Lesson handle:** `paint-and-layerization`

## Intuition

Imagine a courtroom sketch artist who never touches paper during the trial. Instead, she dictates instructions into a recorder: "rectangle, 200 by 60, fill it navy. Text, 'Objection!', 16-pixel serif, white, at offset 12,8. Rounded border, 2 pixels, gray." Later, an assistant in another room plays back the tape and produces the actual drawing — and can replay it as many times as needed, at any zoom level, without the artist being present.

That's paint. The main thread doesn't put pixels anywhere. It walks the layout tree and *records* a list of drawing commands — a **display list**. The actual pixel-pushing (rasterization) happens later, on other threads, from the recording.

Now imagine the drawing isn't one sheet of paper but a stack of transparency films, like old-school animation cels. The background scene is painted on one film, the moving character on another laid on top. When the character moves, nobody repaints the background — you just slide the character's film. Deciding *which content gets its own film* is **layerization**. Get it right and animation is nearly free. Get it wrong — one film per leaf on every tree — and you drown in acetate: every film costs memory, and shuffling a thousand films is slower than just redrawing the scene.

Two decisions, then, and this whole lesson is about them:

1. **What order do things get recorded in?** (Answer: stacking contexts and paint order — not DOM order.)
2. **What content earns its own film?** (Answer: layerization, driven by compositing reasons — and it's a cost-benefit call, not a free upgrade.)

## What's actually happening

### Where we are in the pipeline

By the time paint runs, the pipeline has already produced everything geometric. Style recalc gave every element its computed style (Lesson 3). Layout produced the fragment tree — every box's size and position (Lesson 4). Paint's job is the next question: *given these boxes with these styles at these positions, what drawing operations, in what order, produce the correct picture?*

The output is not pixels. It is:

- a **display list** (in Chromium, a `DisplayItemList` holding paint operations — `PaintOp`s like `DrawRect`, `DrawTextBlob`, `DrawImage`, `Save`/`Restore`, clip and transform ops), and
- a set of **property trees** — separate trees for transforms, clips, effects (opacity, filters, masks), and scrolling — that describe *how* recorded content is positioned, clipped, faded, and scrolled, without baking those facts into the drawing commands themselves.

This split is one of RenderingNG's central ideas: the display list says *what* to draw; the property trees say *where and under what conditions*. Because a transform lives in the transform tree rather than inside the recorded commands, the compositor can later change that transform (say, during a scroll or a transform animation) without asking the main thread to re-record anything.

### Paint order: stacking contexts, not DOM order

If the browser painted elements in plain DOM order, a positioned element early in the document could never appear above content that comes later, and `z-index` couldn't exist. So CSS defines a **paint order** that is a systematic traversal, and the unit of organization is the **stacking context**.

A stacking context is an atomic group for painting: everything inside it paints together, as one sealed unit, and *then* that whole unit is slotted into its parent context at the appropriate level. This is why `z-index: 9999` on an element can still render *below* something with `z-index: 2` — if the first element's ancestor established a stacking context with a low z-index, the child can never escape it. z-index competition only happens between siblings *within the same stacking context*.

What creates a stacking context? The root element always does. Beyond that, the common triggers: a positioned element with a `z-index` other than `auto`; `opacity` less than 1; any `transform`, `filter`, `perspective`, `clip-path`, or `mask`; `will-change` naming such a property; `isolation: isolate`; a flex or grid *item* with non-auto `z-index`; `position: fixed` or `sticky`; `mix-blend-mode` other than normal; `contain: paint`. (Notice how many of these are "visual effect" properties — anything that has to composite its subtree as a group must first make that subtree atomic.)

Within one stacking context, the CSS 2.1 painting algorithm (Appendix E) prescribes the phases, and it's worth knowing the shape of it even if you never memorize every step:

1. Background and borders of the element forming the context
2. Child stacking contexts with **negative** z-index (most negative first)
3. In-flow, non-positioned block-level descendants (their backgrounds/borders)
4. Floats
5. Inline-level content — the text itself
6. Positioned descendants and stacking contexts with `z-index: auto` or `0`
7. Child stacking contexts with **positive** z-index (least positive first)

So backgrounds go down early, text goes on top of its own element's background, negative-z children sit between the parent's background and its content, and positive-z children go last. Paint walks the layout tree in exactly this order, recording ops as it goes.

```mermaid
graph TD
    RSC["Root stacking context"] --> P1["1. Root background & borders"]
    RSC --> P2["2. Negative z-index child contexts"]
    RSC --> P3["3. In-flow block descendants"]
    RSC --> P4["4. Floats"]
    RSC --> P5["5. Inline content (text)"]
    RSC --> P6["6. z-index: 0 / auto positioned"]
    RSC --> P7["7. Positive z-index child contexts"]
    P7 --> C1["Child context (z-index: 5)<br/>paints ALL its phases 1-7<br/>as one sealed unit"]
    C1 --> Note["A z-index: 9999 grandchild<br/>stays inside this unit —<br/>it cannot escape"]
```

**A stacking context paints as one atomic unit slotted into its parent's phase order — which is exactly why a huge z-index can't escape a low-z-index ancestor.**

> **Common misconception:** "Paint means drawing pixels, so paint cost is about how many pixels change." Not on the main thread. Paint is *recording* — its main-thread cost scales with how much content must be re-recorded (number and complexity of display items), not with pixel area. Pixels are produced later, during rasterization, on raster threads. A tiny 10×10 region inside a subtree with thousands of text runs can be expensive to re-record; a full-screen solid color rectangle is one cheap op. When DevTools shows a long "Paint" block on the main thread, it's recording cost; long "Rasterize Paint" work shows up on raster threads.

### Paint invalidation: repainting less than everything

Browsers don't re-record the whole page whenever anything changes. Paint is invalidation-driven: when a style change affects appearance but not geometry (`color`, `background`, `box-shadow`, `outline`, `border-radius`…), the affected objects are marked as needing repaint, and at the next frame only those parts of the display list are re-recorded. RenderingNG made this cheaper still: display items and paint chunks that didn't change are cached and reused across frames, so a small change re-records a small amount.

This is the mechanical basis for the classification you'll formalize in Lesson 8: a `background-color` change skips layout entirely (geometry didn't change) but must re-run paint (the recording is now wrong) and then raster and composite. A `transform` change, by contrast, doesn't even invalidate paint — the recording is still correct; only a node in the transform property tree changed.

### From recording to layers: why layers exist at all

If the whole page were one recording rasterized into one big bitmap, then *any* visual change — a caret blinking, a hover highlight — would require re-rasterizing and re-uploading affected pixels, and scrolling would mean re-rastering everything that came into view, all gated on the main thread. Layers exist to decouple pieces of content that change independently:

- Content that *moves or fades as a unit* (an animated toolbar, a video, the page's scrolling contents) gets its own layer, so moving it is a compositor-side matrix change, not a repaint.
- The compositor thread can scroll, animate transforms/opacity, and re-assemble the picture *without the main thread*, which is why scrolling stays smooth while your JavaScript grinds (Lesson 6's territory).

But layers are not free, and this is the tension the engine is constantly resolving:

- **Memory.** A layer's rasterized texture costs roughly width × height × 4 bytes (RGBA) — before accounting for tiling overhead or device pixel ratio, which multiplies it further. A full-screen layer on a modern phone is tens of megabytes. Promote a hundred list items "for performance" and you can exhaust GPU memory, force texture eviction and re-raster churn, and slow the very scrolling you meant to help.
- **Composite time.** Every extra layer is more quads for the compositor and GPU to assemble each frame.
- **Overlap correctness.** Layers must draw in the right order. If a promoted layer overlaps other content that paints above it, that content may *also* need promotion (or careful ordering) to render correctly — historically the source of "layer explosions," where one promotion cascaded into dozens.

### Layerization in RenderingNG: composite-after-paint

Here's the part that changed in modern Chromium and that most older articles describe backwards. In the old architecture, the decision "does this element get a layer?" was made *before* paint, per-element, during a tree walk. Modern Chromium (the project was called **CompositeAfterPaint**, shipped around 2021 as part of RenderingNG) flips it: **paint the whole document first into display lists + property trees, then run layerization as a separate pass over the painted output.**

The pipeline stage order is: paint → layerize → commit → raster → draw.

Layerization groups contiguous runs of painted content — *paint chunks*, sequences of display items sharing the same property-tree state — into composited layers (`cc::Layer`s). The algorithm asks, roughly: which chunks *need* to be separated because they'll change independently on the compositor (a compositor-driven scroll, an active transform/opacity animation, a video, `will-change`), and which chunks can be **squashed** together into a shared layer because nothing distinguishes how they move? Everything that doesn't need independence gets merged, subject to correctness constraints (paint order and overlap) and cost heuristics.

Why the flip matters:

- **Decisions are made with global information.** The engine sees all painted content and can weigh overlap and memory cost across the whole page, instead of committing to a layer during a local tree walk and discovering conflicts later.
- **Layers become an optimization detail, not a DOM property.** An element doesn't "have" a layer; painted content *ends up in* some layer this frame. The engine is free to squash, split, or re-group as conditions change.
- **It killed a whole class of layer-explosion bugs** that came from per-element promotion cascading through overlap rules.

For you as a developer the practical model survives: certain conditions make content *require* compositing. The well-established **direct compositing reasons** include:

| Trigger | Why it needs its own layer |
|---|---|
| Active `transform`/`opacity`/`filter` animation or transition | Compositor must update it every frame without main-thread paint |
| 3D transforms (`translate3d`, `translateZ`, `perspective`) | Participates in 3D rendering context; historically the "force a layer" hack |
| `<video>` with accelerated decode | Frames arrive from the decoder as textures; overlaying beats re-painting |
| Accelerated `<canvas>` (2D/WebGL/WebGPU) | Content is produced on the GPU already |
| `<iframe>` (out-of-process) | Composed from another renderer process entirely |
| Scrollable overflow regions (composited scrolling) | So the compositor can scroll them off-main-thread |
| `position: fixed` / `sticky` (in scrolling contexts) | Must stay put / re-pin while content scrolls under it |
| `will-change: transform` / `opacity` / etc. | Explicit developer hint: "this will change; prepare" |
| `backface-visibility: hidden` (in 3D contexts) | Needs per-layer treatment to hide the back face |

```mermaid
flowchart TD
    A["Painted content<br/>(paint chunks with property-tree state)"] --> B{"Direct compositing reason?<br/>(animation, video, canvas,<br/>composited scroll, will-change,<br/>3D transform, iframe...)"}
    B -- "Yes" --> C["Gets its own cc::Layer"]
    C --> D{"Does other content overlap it<br/>and paint above it?"}
    D -- "Yes" --> E["Overlapping chunks assigned to a<br/>layer above it (squashed together<br/>where possible) to keep paint order"]
    D -- "No" --> F["Done"]
    B -- "No" --> G{"Can it merge with an adjacent<br/>chunk sharing compatible<br/>property-tree state?"}
    G -- "Yes" --> H["Squashed into a shared layer<br/>(cheap: no extra memory)"]
    G -- "No" --> I["Small separate layer or<br/>grouped per cost heuristics"]
    C --> J["Cost check: every layer =<br/>GPU memory + composite work"]
```

**Layerization is a global cost-benefit pass over painted output: content that must change independently gets a layer, everything else gets squashed, and overlap can force extra layers you never asked for.**

### `will-change` and the transform hack, mechanically

`will-change: transform` tells the engine: expect this property to change, so pay the setup cost now — typically promoting the content to its own layer so the change, when it comes, is composite-only. Two mechanical consequences follow:

1. **It spends memory immediately and continuously.** The layer's texture exists whether or not the change ever happens. `will-change` on dozens of elements, or left on permanently "just in case," is paying rent on apartments nobody lives in. The web.dev / MDN guidance is consistent: apply it shortly before the change (e.g., on hover of a parent, or via JS before starting an animation), remove it after.
2. **It changes rendering subtly.** Promotion creates a stacking context, and layer content is rasterized independently — which can shift text antialiasing (composited text can lose subpixel antialiasing against its background) and rounding behavior. "Adding will-change made my text look different" is layerization, working as designed.

The older `transform: translateZ(0)` / `translate3d(0,0,0)` hack exploited the 3D-transform compositing reason to force promotion before `will-change` existed. It still works, but it's a side-effect-based spelling of the same request with the same costs and less clarity of intent.

### What happens after layerization

Each frame that has new painted output ends with **commit**: the layer list and property trees are handed to the compositor thread. Raster threads turn each layer's display list into tiles of actual pixels (usually on the GPU), and the compositor assembles draw quads for the GPU process to put on screen. That machinery — and why it keeps working when the main thread is busy — is Lesson 6. The boundary to hold onto now: *everything up to and including paint and layerization runs on the main thread; everything after can proceed without it.*

## The workflow (copy this)

A repeatable procedure for reading a page's paint and layer story in Chrome DevTools:

1. **See what's repainting.** Open DevTools → Cmd/Ctrl+Shift+P → "Show Rendering" → check **Paint flashing**. Interact with the page. Green flashes are regions being repainted. Ask of every flash: *did the pixels there actually need to change?* A whole-card flash when only a counter's text changed means invalidation is broader than the change.
2. **Inventory the layers.** DevTools → More tools → **Layers** panel. Rotate the 3D view. For each layer, check the panel's reported size, estimated memory, and — most importantly — its **compositing reasons**. You should be able to say *why* each layer exists. "Overlaps other composited content" appearing on layers you never asked for is the overlap cascade in action.
3. **Attribute the cost.** Record a Performance trace while interacting. Find *Paint* entries on the main thread (recording cost — check which they attribute to) and *Rasterize Paint* on the raster threads (pixel-production cost). Long paint during animation of a supposedly "cheap" property is your cue that the property wasn't composite-only after all.
4. **Fix in this order:**
   - Repainting too *much area*? Look for invalidation-broadening styles on containers, or add `contain: paint` to isolate a widget's paint effects to its own box.
   - Repainting *at all* during an animation? Move the animation to `transform`/`opacity` so it runs on the compositor with zero paint.
   - Paint itself *slow*? Cheapen the recording: large blurred `box-shadow`s, `filter: blur()`, and complex clips are the classic heavy items.
   - Animation janky despite correct properties? Add `will-change: transform` (or `opacity`) *just before* the animation starts, remove it when done, and re-check the Layers panel to confirm promotion happened — and that it didn't cascade.
5. **Re-measure.** Same trace, same interaction. Paint flashing should shrink or vanish for composited animations; layer count and memory in the Layers panel should be explainable line by line.

## Produce the artifact

Build a one-file "layerization lab" and produce an annotated before/after report. Concretely:

1. Create `layer-lab.html` containing: a page-filling background with a repeating CSS gradient, a grid of ~30 cards with text and `box-shadow`, and one floating action button (FAB) animated with a CSS `@keyframes` animation. Version A animates the FAB with `left`/`top`; Version B animates it with `transform: translate(...)` and adds `will-change: transform`.
2. For **Version A**: turn on Paint flashing (screenshot the green storm), record a Performance trace during the animation, and screenshot the recurring Paint entries on the main thread. Open the Layers panel and note the layer count.
3. For **Version B**: repeat all three captures. Paint flashing on the FAB should stop; the trace should show no per-frame Paint; the Layers panel should show a new layer whose compositing reason you screenshot and quote verbatim.
4. Now deliberately cause trouble: give *every card* `will-change: transform`. Screenshot the Layers panel's layer count and total estimated memory. Remove it and screenshot again.
5. Write `layer-lab-report.md`: for each capture, one paragraph explaining *in pipeline terms* what changed — which stage (paint / raster / composite) was eliminated or added, why the compositing reason string says what it says, and what the memory numbers imply about blanket promotion.

You've earned the Painter rung when a reader of your report can predict, for any property change on that page, whether green rectangles will flash — and where.

## Pitfalls

- **Treating `z-index` as a global ranking.** It only orders siblings within one stacking context. Debugging "why won't this go on top" starts with finding which ancestor creates the containing stacking context — DevTools' Layers panel and the computed-style pane help; so does searching ancestors for `transform`, `opacity`, `filter`, `will-change`.
- **Accidentally creating stacking contexts.** Adding `opacity: 0.99` or a no-op `transform` to a container silently seals its children into a new context, breaking z-index relationships that used to work. If a dropdown started clipping under a header after a "harmless" style change, this is the first suspect.
- **Blanket `will-change`.** `* { will-change: transform }` or promotion sprinkled across a whole list trades a paint problem for a memory-and-composite problem. Promote the few things that actually animate; let squashing handle the rest.
- **Leaving `will-change` on permanently.** It's a preparation hint with an ongoing cost. Set it before the change, clear it after.
- **Assuming promotion is durable or guaranteed.** Layerization is the engine's call, re-evaluated as content changes; heuristics differ across engines and versions. Verify in the Layers panel rather than trusting the CSS you wrote.
- **Optimizing paint on the wrong thread.** Long *Rasterize Paint* on raster threads is pixel cost (big areas, expensive filters, too-high device-pixel-ratio textures); long *Paint* on the main thread is recording cost (too many display items re-recorded). The fixes differ; read the trace before choosing one.
- **Forgetting overlap.** Promoting one element can force layers above it into existence to preserve paint order. If the Layers panel shows more layers than you created, read their compositing reasons — "overlap" cascades are usually solvable by rearranging paint order or shrinking the promoted region.

## Terms used

- **Display list** — the recorded sequence of drawing commands (paint ops) produced by paint; the "what to draw," replayed later by rasterization.
- **Paint op / display item** — one recorded drawing command (draw rect, draw text blob, clip, save/restore).
- **Property trees** — separate trees for transform, clip, effect, and scroll state, kept out of the display list so the compositor can change them without re-painting.
- **Stacking context** — an atomic painting group; its contents paint together and are slotted into the parent context as a unit.
- **Paint order** — the CSS-defined phase order (backgrounds → negative-z children → in-flow blocks → floats → inlines → z:0/auto → positive-z children) within a stacking context.
- **Paint invalidation** — marking only appearance-changed content for re-recording, so unchanged display items are reused across frames.
- **Layerization** — the pass (after paint, in RenderingNG) that groups painted chunks into composited layers.
- **Composited layer** — a slice of content rasterized into its own texture(s) so the compositor can move/fade/scroll it independently.
- **Compositing reason** — the specific trigger (animation, video, will-change, 3D transform, overlap…) that earns content a layer; visible in DevTools' Layers panel.
- **Squashing** — merging multiple chunks that move together into one shared layer to save memory.
- **Layer explosion** — pathological over-promotion (historically via overlap cascades) multiplying memory and composite cost.
- **CompositeAfterPaint** — the RenderingNG project that moved layerization to run after paint, over painted output, instead of before paint per-element.
- **`will-change`** — a CSS hint that a property will change, letting the engine prepare (typically by promoting a layer), at an ongoing memory cost.

## Going deeper

- **"RenderingNG architecture"** and **"RenderingNG deep-dive: LayoutNG"-adjacent posts** on developer.chrome.com — Chris Harrelson's RenderingNG series is the canonical description of the paint → layerize → commit → raster → draw stage order, property trees, and CompositeAfterPaint.
- **"Inside look at modern web browser" (part 3)**, Mariko Kosaka, developer.chrome.com — the accessible walkthrough of paint records, layers, raster, and compositing with the famous illustrations.
- **web.dev "Rendering performance"** and **"Stick to compositor-only properties and manage layer count"** — the applied guidance this lesson's workflow is built on, including the layer-count and `will-change` cautions.
- **CSS 2.1 specification, Appendix E ("Elaborate description of Stacking Contexts")** — the normative paint-order algorithm; dense but definitive.
- **MDN: "Stacking context"** and **MDN: `will-change`** — the practical trigger lists for stacking contexts and the official usage cautions for `will-change`.
- **Chromium design docs: "Composite After Paint"** (chromium.org / Chromium source docs) — the engine-level rationale for moving layerization after paint.

## Check yourself

1. Paint's output isn't pixels. What two things does it produce, and why is keeping them separate valuable to the compositor?
2. An element has `z-index: 9999` but renders below a sibling's child with `z-index: 2`. Explain mechanically how that happens.
3. In RenderingNG, does layerization run before or after paint, and what problem did moving it solve?
4. Name three direct compositing reasons, and explain why blanket `will-change: transform` on 100 list items is harmful even though each promotion is "an optimization."
5. During an animation, DevTools shows recurring long Paint entries on the main thread. What does that tell you about the animated property, and what's the standard fix?

<details><summary>Answers</summary>

1. A display list (recorded paint ops — the *what to draw*) and property trees (transform/clip/effect/scroll state — the *where and how*). Because transforms, opacity, clips, and scroll offsets live outside the recording, the compositor can change them (scrolls, composited animations) without the main thread re-recording anything.
2. z-index only competes within a single stacking context. The 9999 element's ancestor evidently establishes a stacking context that sits at a lower level in *its* parent context than the sibling (or the sibling's context). The whole ancestor context paints as one sealed unit, and nothing inside it — no matter its z-index — can escape above content that paints after that unit.
3. After paint (CompositeAfterPaint, part of RenderingNG). Layerization runs as a global pass over painted output (paint chunks + property trees) instead of a per-element decision during a pre-paint tree walk. That gives it whole-page information for cost/overlap decisions and eliminated the class of layer-explosion bugs caused by cascading per-element promotion.
4. Examples: active transform/opacity animation, video, accelerated canvas, composited scrolling regions, 3D transforms, `will-change`, out-of-process iframes, fixed/sticky positioning. Blanket promotion is harmful because each layer holds rasterized textures (roughly width × height × 4 bytes, scaled by device pixel ratio) and adds per-frame composite work; 100 promoted items can exhaust GPU memory and slow compositing — while squashing would have handled non-animating items for free.
5. The animated property invalidates paint — it's a paint-affecting (or worse, layout-affecting) property like `left`, `background`, or `box-shadow`, so every frame requires main-thread re-recording. Standard fix: express the animation with `transform`/`opacity` so only property-tree values change and the compositor drives every frame with zero paint; optionally hint with `will-change` just before the animation and remove it after.

</details>

## TL;DR

- Paint records drawing commands into a **display list**; pixels come later, on raster threads, from the recording. Main-thread paint cost is *recording* cost.
- Alongside the display list, paint emits **property trees** (transform/clip/effect/scroll) — so the compositor can move, fade, clip, and scroll content without re-painting.
- Paint order follows **stacking contexts**, not DOM order: each context paints as a sealed unit (backgrounds → negative-z → in-flow → floats → inlines → z:0 → positive-z), which is why z-index can't escape an ancestor's context.
- Many innocent properties (`transform`, `opacity` < 1, `filter`, `will-change`…) create stacking contexts and can silently rewire your z-order.
- **Paint invalidation** re-records only appearance-changed content; unchanged display items are cached across frames.
- **Layerization** (after paint, in RenderingNG's composite-after-paint design) groups painted chunks into composited layers: content with a **direct compositing reason** (animation, video, canvas, composited scroll, will-change, 3D transform, iframe) gets its own layer; the rest is **squashed**.
- Layers buy independent motion (composite-only animation, off-main-thread scrolling) at the price of GPU memory (~w×h×4 bytes per texture) and composite work — promotion is a trade, not a free win.
- Overlap can force extra layers you never asked for; read the compositing reasons in DevTools' Layers panel instead of guessing.
- `will-change` = "pay the setup cost now": apply just before the change, remove after; never blanket-apply.
- Debug loop: Paint flashing → Layers panel (count, memory, reasons) → Performance trace (Paint vs Rasterize Paint) → fix (composite-only properties, `contain: paint`, targeted promotion) → re-measure.
