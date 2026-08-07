# What Triggers Layout, Paint, or Composite

> Every CSS property change enters the pipeline at a specific stage — learn to classify changes as layout, paint, or composite-only, and to spot the JS reads that force the pipeline to run early.

**Tier:** 8/10 - Trigger Tracker | **Lesson handle:** `layout-paint-composite-triggers`

## Intuition

Picture the pipeline as an assembly line in a car factory: chassis welding (layout), paint booth (paint), final assembly (composite). A defect report doesn't always send the car back to the start of the line. If the paint is scratched, you re-run the paint booth and final assembly — the chassis is fine. If a wheel is the wrong size, you're back at the welding station, and *everything downstream* re-runs, because paint and assembly depended on the geometry you just changed.

CSS property changes work exactly like defect reports. Each property has an **entry point** into the pipeline, and the browser must re-run that stage *and every stage after it*. Change `width` and you've filed a chassis defect: layout, then paint, then composite. Change `background-color` and you've filed a paint defect: paint, then composite — layout is untouched. Change `transform` on a composited element and you've filed a final-assembly note: the compositor repositions an existing texture. No welding, no paint booth, often no main thread at all.

That's the whole lesson in one image. The rest is learning which properties map to which entry point, *why* the two famous cheap ones (`transform`, `opacity`) are cheap, and the trap on the other side of the ledger: JavaScript *reads* that don't change anything but still force the browser to run layout early, right in the middle of your script.

## What's actually happening

### The three entry points

By rung 7 you know the frame lifecycle: input → rAF → style → layout → paint → commit → raster → composite. When you mutate a style, the browser doesn't blindly re-run the whole thing. During style recalc it diffs old and new computed style and classifies the change: does it affect geometry, only appearance, or only compositor-updatable properties? That classification decides which dirty bits get set, and the dirty bits decide which stages run on the next frame.

**1. Layout-triggering properties (the expensive lane).** Anything that can change the size or position of a box: `width`, `height`, `padding`, `margin`, `border-width`, `top`/`left`/`right`/`bottom` on positioned elements, `display`, `position`, `float`, `font-size`, `font-family`, `line-height`, `text-align`, flex and grid properties, `overflow` — plus structural changes that add or remove boxes: DOM insertion/removal, text content changes, class toggles that swap `display` values. These mark the layout tree dirty. On the next frame the browser re-runs layout for the affected subtree — and remember from rung 4 that geometry cascades: a width change on a parent can resize every descendant, and a height change pushes every following sibling down through the containing-block chain. After layout, paint must re-record for anything whose geometry moved, raster must redo the invalidated tiles, and the compositor reassembles. You pay for the whole line.

**2. Paint-triggering properties (the middle lane).** Anything that changes how a box looks without changing where it is or how big it is: `color`, `background-color`, `background-image`, `background-position`, `border-color`, `border-style`, `border-radius`, `box-shadow`, `outline`, `visibility`, `text-decoration`, `text-shadow`. These skip layout entirely — the fragment tree from rung 4 is still valid — but paint must re-record display items for the invalidated region, and raster must redo the tiles that region touches. Cheaper than layout, but rasterization is real work: a full-viewport background change re-rasters a lot of pixels, and on low-end devices paint-plus-raster is frequently the dominant frame cost. Note the classic gotcha pair: `visibility: hidden` is a paint-lane change (the box still occupies space; it's just not drawn), while `display: none` is a layout-lane change (the box leaves the tree and everything reflows around the hole).

**3. Composite-only properties (the fast lane).** A small set of properties can, under the right conditions, be handled *entirely by the compositor thread*: primarily `transform` and `opacity`, and in modern Chromium also `filter` and `backdrop-filter` — the compositable set has slowly grown over the years, so treat the exact roster as engine- and version-dependent; `transform` and `opacity` are the two you can rely on across all major engines. When one of these changes on content that already lives on its own composited layer, nothing about the layer's *contents* changed — the rastered texture is still perfectly valid. The compositor draws the same texture at a new position, scale, rotation, or opacity by updating the property tree values from rung 5. No layout, no paint, no re-raster. And for declarative animations (CSS animations/transitions and compositable Web Animations), the animation itself is *ticked on the compositor thread*, which is why a `transform` animation keeps running smoothly while the main thread is blocked by a long task — the same mechanism that kept scrolling alive in rung 6.

```mermaid
flowchart TD
    A[Property changed] --> B{Does it affect\nsize or position?}
    B -- yes --> L[LAYOUT lane\nwidth, height, margin, padding,\ntop/left, font-size, display]
    L --> L2[Style, Layout, Paint,\nRaster, Composite all run]
    B -- no --> C{Does it change how\npixels are drawn?}
    C -- yes --> P[PAINT lane\ncolor, background, border-radius,\nbox-shadow, visibility]
    P --> P2[Style, Paint, Raster,\nComposite run - layout skipped]
    C -- no --> D{transform or opacity\non a composited layer?}
    D -- yes --> K[COMPOSITE lane\ncompositor updates property\ntrees, redraws existing texture]
    K --> K2[Main thread can stay idle;\nanimation ticks on\ncompositor thread]
    D -- no --> F[Not yet composited:\nfirst frame may pay paint\nto promote the layer, then\nfast lane afterward]
```

**Caption: classify a property change by the first pipeline stage it dirties — that stage and everything after it re-run; everything before it is skipped.**

### Why transform and opacity are special

It's worth being precise about *why* these two get the fast lane, because the reason predicts edge cases.

**They don't affect layout by design.** A CSS transform is applied *after* layout, as a purely visual mapping. A `scale(2)` element still occupies its original layout box; siblings don't move. That's a spec-level guarantee, and it's exactly what makes the fast lane possible: the browser knows, without checking anything, that no other element's geometry can change.

**They don't affect the layer's pixels.** Moving or fading a texture doesn't change what's *in* the texture. Rotating a bitmap, scaling it, blending it at 40% alpha — these are texture-sampling operations a GPU does natively, per frame, almost for free. Contrast `background-color`: the pixels themselves are different, so the texture must be re-rasterized.

**They live in the property trees.** From rung 5: RenderingNG factors transforms and effects out of the layer contents into transform and effect property trees. A compositor-driven `transform` change is a *node value update* in the transform tree — the display lists, the rastered tiles, and the layer assignments all stay valid.

The fine print, which separates a Trigger Tracker from someone who memorized "transform is free":

- **The fast lane requires a composited layer.** If the element isn't already promoted, the first change may trigger paint work to create the layer (and memory to back its texture). This is why `will-change: transform` exists — it asks for promotion *before* the animation starts, so frame one is already cheap. Rung 9 covers when that's worth the memory.
- **Scale doesn't re-raster by default.** A texture rastered at 1x and displayed at `scale(3)` is the same texture stretched — which is why scaled-up composited text looks blurry mid-animation. Engines may re-raster at the new scale when the animation settles. If you've seen text sharpen a beat after a zoom finishes, that's what you watched.
- **Compositor ticking is for declarative animations.** If you drive `transform` from JavaScript each frame (`element.style.transform = ...` inside rAF), you still avoid layout and paint, but every update takes the main-thread path through style recalc and commit — so a blocked main thread freezes your JS-driven animation while a CSS transition would have kept going.
- **A property being compositable doesn't mean a given animation composites.** Engines fall back to the main thread in specific situations (for example, certain size-dependent transform animations on elements whose layout size the compositor can't reason about). Chrome DevTools flags non-composited animations in the Performance and Animations panels — trust the tooling over the rule of thumb.

> **Common misconception:** "Animating `top`/`left` and animating `translate` look identical, so they cost the same." They produce the same visual motion but enter the pipeline at opposite ends. `top`/`left` are layout properties: every frame re-runs layout (position changes can cascade — and even when they don't, layout must run to prove it), then paint, then raster. `translate` is a composite-lane property: the compositor slides an existing texture, and with a CSS transition it doesn't even need the main thread per frame. Same pixels on screen, wildly different work to get there. The same trap applies to animating `width`/`height` instead of `transform: scale()`, and `box-shadow` instead of an opacity crossfade between two pre-rendered shadows.

### The reference table

| Change | Lane | Stages that run | Typical cost |
|---|---|---|---|
| `width`, `height`, `margin`, `padding` | Layout | style → layout → paint → raster → composite | High — geometry cascades via containing blocks |
| `top`/`left` on positioned element | Layout | style → layout → paint → raster → composite | High per-frame if animated |
| `font-size`, text content, DOM insert/remove | Layout | full line | High — line boxes reflow, siblings shift |
| `display: none` ↔ anything | Layout | full line | High — boxes enter/leave the tree |
| `background-color`, `color`, `border-radius` | Paint | style → paint → raster → composite | Medium — proportional to invalidated area |
| `box-shadow`, `outline`, `visibility` | Paint | style → paint → raster → composite | Medium; large blurred shadows raster slowly |
| `transform`, `opacity` (composited, declarative) | Composite | compositor property-tree update only | Low — survives a busy main thread |
| `transform` set from JS per frame | Composite via main thread | style → commit → composite (no layout/paint) | Low-medium — needs the main thread each frame |
| `filter` / `backdrop-filter` (modern Chromium, composited) | Composite | compositor effect-tree update | Low-medium — GPU shader cost scales with area |

**Caption: the lane determines the bill — layout pays for five stages, paint for four, composite for one, and only the composite lane works while the main thread is blocked.**

One honest caveat on tables like this: the old csstriggers.com reference codified per-property, per-engine behavior, but it's no longer maintained and engines have changed since (Blink in particular overhauled paint and compositing under RenderingNG). Use the *reasoning* — "does this property affect geometry? pixels? neither?" — rather than memorizing a frozen list, and verify surprising cases in DevTools.

### Forced synchronous layout: when a *read* becomes a trigger

Everything above is about writes. The nastier half of this rung is that certain **reads** trigger pipeline work too.

Normally the browser is lazy: you set `el.style.width = '300px'` and it just records "layout is dirty" — the actual layout runs later, once, at the next frame's layout phase, batched with every other pending change. This batching is a huge win: a hundred style writes cost one layout.

But layout-dependent getters break the laziness. When your script asks a question whose answer depends on geometry — `offsetWidth`, `offsetHeight`, `offsetTop`, `clientWidth`, `clientHeight`, `scrollTop`, `scrollHeight`, `getBoundingClientRect()`, `getComputedStyle()` for layout-dependent properties, `innerText` (which needs layout to know what's rendered), `focus()`-adjacent scrolling APIs — the browser faces a choice: return a possibly-stale answer, or compute the truth *right now*. The spec effectively requires the truth. So if layout is dirty at that moment, the browser runs style recalc and layout **synchronously, inside your JavaScript**, before the getter returns. This is **forced synchronous layout** (DevTools may also call it forced reflow).

The crucial subtlety: **the read is only expensive if layout is dirty.** Reading `offsetWidth` on a clean tree is a cheap lookup of already-computed geometry. The cost appears when a *write happens before the read* in the same task:

```js
// Cheap: tree is clean, read is a lookup
const w = box.offsetWidth;

// Expensive: write dirties layout, read forces it synchronously
box.style.width = '300px';   // layout marked dirty
const w2 = box.offsetWidth;  // browser MUST layout NOW to answer
```

And the catastrophic version is the loop — **layout thrashing** — where alternating writes and reads force a fresh synchronous layout on every iteration:

```js
// One forced layout PER ITERATION: write dirties, read forces, repeat
for (const item of items) {
  item.style.width = container.offsetWidth / 2 + 'px'; // read forces layout
}                                                       // then write re-dirties it
```

```mermaid
sequenceDiagram
    participant JS as Your script (main thread)
    participant Style as Style recalc
    participant Layout as Layout engine

    Note over JS: Batched (good) path
    JS->>JS: el.style.width = '300px' (mark dirty, return instantly)
    JS->>JS: ...rest of task runs free...
    Note over Style,Layout: Next frame: one recalc + one layout for all pending writes

    Note over JS: Forced (bad) path
    JS->>JS: el.style.width = '300px' (mark dirty)
    JS->>Layout: read el.offsetWidth
    Layout-->>JS: layout is dirty - cannot answer from cache
    Layout->>Style: run style recalc NOW
    Style->>Layout: run layout NOW (synchronously, mid-script)
    Layout-->>JS: fresh offsetWidth returned
    Note over JS: In a loop, this entire detour repeats every iteration
```

**Caption: a geometry read after a style write yanks style-and-layout forward into the middle of your script — and in a write-read loop, you pay that toll every single iteration.**

The fix is a scheduling discipline, not an API: **batch reads, then batch writes.** Read all the geometry you need first (tree is clean, reads are cheap), then do all your writes (each just marks dirty; the one real layout happens at the frame boundary). Rung 9 turns this into a full surgical practice — this rung's job is that you can *see* the trigger.

Two more read-side notes worth having in your head:

- `getComputedStyle()` doesn't always force layout — asking for `color` on a clean tree is cheap — but asking for layout-dependent values (used values of `width`, `top`, etc.) when style or layout is dirty forces the work. When in doubt, treat it as a geometry read.
- Forced layout inside a rAF callback is particularly wasteful: the layout phase was about to run *anyway*, milliseconds later. You paid for an extra layout to learn something you could have read at the top of the callback (before any writes) or in the previous frame.

### Seeing the classification in DevTools

You never have to guess which lane a change took — Chrome DevTools shows you.

- **Performance panel:** record while the change happens. Purple blocks are `Recalculate Style` and `Layout`; green are `Paint` and compositing-related raster work. A composite-only animation shows a nearly empty main-thread track while frames keep shipping. A forced synchronous layout appears as a `Layout` block *inside* a JavaScript task, flagged with a warning triangle and a link to the line of code that forced it.
- **Rendering tab → Paint flashing:** repaints flash green. Animate `transform` on a composited layer and nothing flashes; animate `background-color` and the element strobes on every frame.
- **Layers panel / Animations panel:** confirm whether an element actually got its own composited layer and whether an animation is running on the compositor or fell back to the main thread.

This closes the loop with the rung-1 skill of reading a frame: now you can look at a trace and say not just "layout ran" but "layout ran because *this* property changed / *this* read forced it."

## The workflow (copy this)

When you're about to change a style — or when a trace shows unexpected pipeline work — run this classification:

1. **Name the property (or the read).** Be exact: `top` and `translateY` are different answers. If it's a JS API, decide whether it's a write or a geometry read.
2. **Ask the geometry question.** Could this change any box's size or position — including line boxes (font/text properties) and other elements (display, floats, DOM structure)? If yes: **layout lane.** Budget for style → layout → paint → raster, and expect cascade cost proportional to the affected subtree.
3. **Ask the pixels question.** If geometry is safe, does it change what pixels look like inside the box? If yes: **paint lane.** Cost scales with invalidated area — a button hover is nothing, a full-screen gradient is not.
4. **Check for the fast lane.** Is it `transform`/`opacity` (or another engine-compositable property)? Is the element on a composited layer, or promotable with `will-change` ahead of time? Is the animation declarative (CSS/WAAPI) so the compositor can tick it? All yes: **composite lane** — this change survives a busy main thread.
5. **If it's animated, prefer re-expressing it in the fast lane.** Motion → `transform: translate/scale/rotate` instead of `top`/`left`/`width`/`height`. Fades and reveals → `opacity`. Shadow "growth" on hover → crossfade a pseudo-element's opacity instead of animating `box-shadow`.
6. **If it's a read, check what precedes it.** Any style/DOM write earlier in the same task means this read forces synchronous layout. Restructure to read-first-write-second, or hoist the read to the top of the rAF callback.
7. **Verify, don't trust.** Record a Performance trace: confirm the lanes you predicted are the lanes you see, and check for forced-reflow warnings. Prediction → trace → confirmation is the whole rung.

## Produce the artifact

Build a **three-lane trigger demo** and a filled-in classification table — the artifact proves you can both predict and verify lanes.

1. Create `trigger-lanes.html` with three identical 200×200 boxes side by side, each animated by a different mechanism on a 1s loop (CSS animations, `infinite alternate`):
   - Box A animates `left: 0 → 200px` (position it `relative`).
   - Box B animates `background-color` between two colors.
   - Box C animates `transform: translateX(0 → 200px)`.
2. Add a button that runs a deliberately blocking `while` loop for ~2 seconds on the main thread. Predict in writing, before you run it: which boxes freeze during the block?
3. Open DevTools → Performance, record ~3 seconds covering the block. For each box, note in a table: stages visible on the main-thread flame chart (Layout? Paint? neither?), whether paint flashing (Rendering tab) flashes it, and whether it kept animating during the block. Expected shape: A shows per-frame Layout+Paint and freezes; B shows per-frame Paint and freezes; C shows an idle main thread and keeps moving.
4. Now add the forced-layout exhibit: a fourth button running a loop that, for 50 child divs, sets `style.width` from `container.offsetWidth` (the thrashing pattern from this lesson). Record it, screenshot the repeated purple Layout blocks with forced-reflow warnings inside the task, then fix it (read once before the loop) and record again — one Layout block instead of 50.
5. Commit the HTML file plus a short `LANES.md` containing your prediction table, the observed results, and both trace screenshots. If any observation contradicted a prediction, write one sentence on why — that sentence is usually the most valuable line in the artifact.

You've earned the rung when your predictions match the traces *before* you run them.

## Pitfalls

- **Animating layout properties because they're familiar.** `top`/`left`/`width`/`height`/`margin` animations run the full line every frame. Nearly all motion can be re-expressed as `transform`; nearly all fading as `opacity`. The exceptions (true reflow animations, like an accordion that must push content) deserve deliberate treatment — rung 9's territory — not a shrug.
- **Assuming a read is free because it "doesn't change anything."** `offsetWidth` after a write is a synchronous style-recalc-plus-layout. The write set the trap; the read springs it.
- **Interleaving reads and writes in a loop.** The single most common real-world jank bug. One forced layout per iteration turns a 2ms task into a long task. Reads first, writes second.
- **Treating `visibility: hidden` and `display: none` as interchangeable.** One is a paint-lane toggle that preserves geometry; the other reflows the whole neighborhood. Choose by which lane you can afford.
- **Trusting "transform is free" without checking compositing.** An unpromoted element pays promotion cost on the first frame; some animations fall back to the main thread; JS-driven transforms still need the main thread every frame. The Performance and Animations panels tell you what actually happened.
- **Memorizing a property list instead of the reasoning.** Engines evolve — the compositable set has grown, paint invalidation has gotten smarter. "Geometry? Pixels? Neither?" transfers across engines and versions; a memorized table from an unmaintained site does not.
- **Forgetting that paint-lane changes still cost raster.** "It skips layout" is not "it's free." A large blurred `box-shadow` animating every frame can be slower than a small layout.

## Terms used

- **Layout-triggering property** — a property whose change can alter box size or position, dirtying layout and forcing every later stage to re-run.
- **Paint-triggering property** — a property that changes drawn pixels but not geometry; skips layout, re-runs paint and raster for the invalidated region.
- **Composite-only property** — a property (canonically `transform`, `opacity`) the compositor can apply to existing rastered textures without main-thread layout or paint.
- **Forced synchronous layout (forced reflow)** — style recalc + layout executed immediately inside a script, because a geometry read was issued while layout was dirty.
- **Layout thrashing** — alternating writes and geometry reads in a loop, forcing a fresh synchronous layout per iteration.
- **Layer promotion** — giving an element its own composited layer (its own texture) so composite-lane changes can bypass paint; requestable ahead of time via `will-change`.
- **Compositor-driven animation** — a declarative animation of compositable properties ticked on the compositor thread, immune to main-thread blocking.
- **Paint invalidation** — marking the region of a layer whose display items must be re-recorded and re-rasterized after a paint-lane change.

## Going deeper

- **web.dev, "Rendering performance"** and its companion pages **"Stick to compositor-only properties and manage layer count"** and **"Avoid large, complex layouts and layout thrashing"** (Paul Lewis) — the canonical articulation of the three-lane model and the read/write discipline.
- **Paul Irish, "What forces layout / reflow"** (GitHub gist) — the community-maintained catalog of every DOM API known to force synchronous layout; the practical companion to this lesson's read-trigger section.
- **Chrome team, "Inside look at modern web browser" part 3–4** (Mariko Kosaka) — where the pipeline-stage-skipping model and the compositor's independence are laid out with the original illustrations.
- **Chromium RenderingNG architecture docs** (developer.chrome.com, Chris Harrelson et al.) — property trees, paint invalidation, and why composite-lane updates are value changes in the transform/effect trees.
- **web.dev, "Animations and performance" / MDN "CSS and JavaScript animation performance"** — the declarative-vs-JS-driven animation distinction and compositor fallback cases.
- **csstriggers.com (archived)** — historically the per-property lookup table; useful to know it existed and why per-engine tables go stale.

## Check yourself

1. A teammate animates a card's entrance with `margin-left: -300px → 0`. Which pipeline stages run every frame, and what one-line change moves the animation to the fast lane? What condition must the element meet for the fast lane to fully apply?
2. Why can the compositor apply a `transform` change without re-rasterizing, but not a `background-color` change? Answer in terms of what a layer's texture contains.
3. This code runs in a click handler: `el.classList.add('wide'); const h = el.offsetHeight; other.style.height = h + 'px';` — where exactly does forced synchronous layout occur, why, and how would you restructure it?
4. `visibility: hidden` vs `display: none`: which lane does each enter, and why does the difference follow directly from the geometry question?
5. During a 2-second main-thread block, a CSS `transform` transition keeps animating but your rAF-driven transform loop freezes — despite both animating the same composite-lane property. Explain the mechanism.

<details><summary>Answers</summary>

1. `margin-left` is a layout property: style → layout → paint → raster → composite run every frame, with layout potentially cascading to siblings. Change it to `transform: translateX(-300px) → none`. For the full fast lane the element must be on a composited layer (already promoted, or promoted ahead of time with `will-change: transform`) and the animation should be declarative (CSS transition/animation) so the compositor can tick it.
2. A composited layer's texture is a rastered bitmap of the layer's *contents*. `transform` changes where/how that bitmap is drawn — position, scale, rotation are texture-sampling operations on unchanged pixels, expressed as transform-tree value updates. `background-color` changes the pixels *inside* the bitmap, so the display list must be re-recorded and the tiles re-rasterized before the compositor has anything valid to draw.
3. The `classList.add` write dirties style/layout. `offsetHeight` is a geometry read; since layout is dirty, the browser must run style recalc + layout synchronously inside the handler before returning the value — that's the forced layout. Restructure read-first-write-second: read `offsetHeight` before adding the class if the pre-change height is what you need, or defer the reads/writes so all reads happen against a clean tree (e.g., read at the top of a rAF callback, then write).
4. `visibility: hidden` keeps the box in the layout tree at full size — geometry is unchanged, so it's a paint-lane change (the box simply isn't drawn). `display: none` removes the box from the layout tree, so surrounding content reflows — the geometry question ("could any box's size or position change?") answers yes, putting it in the layout lane.
5. The CSS transition is a declarative animation of a compositable property, so it's ticked on the compositor thread, which is not blocked. The rAF loop needs the main thread to execute JavaScript each frame to compute and set the new transform; with the main thread blocked, no callbacks run, so no new values are produced — even though each individual update, when it does run, avoids layout and paint.

</details>

## TL;DR

- Every property change enters the pipeline at one stage and re-runs that stage plus everything after it: layout lane (geometry) > paint lane (pixels) > composite lane (neither).
- Layout lane: `width`, `height`, `margin`, `top/left`, font/text properties, DOM structure — full line, cascade risk through containing blocks.
- Paint lane: `color`, `background`, `border-radius`, `box-shadow`, `visibility` — skips layout, still pays paint + raster proportional to invalidated area.
- Composite lane: `transform` and `opacity` (plus engine-dependent extras like `filter`) on a composited layer — a property-tree value update; no layout, no paint, no raster.
- Declarative composite-lane animations tick on the compositor thread and survive a blocked main thread; JS-driven ones don't, even for the same property.
- The fast lane needs a composited layer — promotion may cost paint and memory up front (`will-change` moves that cost before the animation).
- Geometry *reads* (`offsetWidth`, `getBoundingClientRect`, ...) force synchronous style + layout if anything dirtied layout earlier in the task.
- Write-then-read in a loop = layout thrashing: one forced layout per iteration. Fix: batch all reads before all writes.
- `visibility: hidden` is paint-lane; `display: none` is layout-lane — not interchangeable.
- Don't memorize property tables; reason "geometry? pixels? neither?" and verify with a Performance trace (forced-reflow warnings, paint flashing, Layers/Animations panels).
