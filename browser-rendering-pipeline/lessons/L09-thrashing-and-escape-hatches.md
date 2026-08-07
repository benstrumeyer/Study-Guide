# Thrashing, Forced Sync Layout, and the Escape Hatches
> Learn to spot read-write thrashing that forces layout mid-JavaScript, fix it by batching, and deliberately skip pipeline work with will-change, transform animation, containment, and content-visibility.

**Tier:** 9/10 - Jank Surgeon | **Lesson handle:** `thrashing-and-escape-hatches`

## Intuition

Imagine a construction site with one foreman (the main thread) and a blueprint that gets redrawn every time anyone moves a wall. The normal rhythm is sane: all the wall-moving happens during the day, and the blueprint is redrawn once, at closing time, before the nightly photo of the building (the frame).

Now a contractor shows up with a clipboard and a bad habit. He moves a wall, then immediately asks the foreman, "How wide is the hallway *now*?" The foreman can't answer from the stale blueprint — a wall just moved — so he stops everything and redraws the entire blueprint on the spot. The contractor nods, moves another wall, and asks again. Another full redraw. He does this forty times in a row. The blueprint that should have been drawn once at closing time gets drawn forty times during the day, and the nightly photo is late. That's **layout thrashing**: interleaved writes (move a wall) and reads (how wide is it now?) that each force a full **synchronous layout** the browser was planning to do once, later, for free.

The escape hatches are three ways to stop asking the foreman dumb questions or to shrink his blueprint:

1. **Batch your questions** — do all the reads first, then all the writes, so the blueprint is redrawn at most once (fix the thrashing).
2. **Move the work off the foreman's desk** — animate with `transform` and `opacity` so the compositor thread does it, and use `will-change` to arrange that ahead of time (skip layout and paint entirely).
3. **Shrink the blueprint** — `contain` and `content-visibility` tell the browser "changes inside this box can't affect anything outside it," so redraws stay local instead of site-wide (make the work that remains cheaper).

## What's actually happening

### The deferred-layout contract

By default, the rendering pipeline is lazy in a specific, beneficial way. When your JavaScript mutates the DOM or styles — `el.classList.add('open')`, `el.style.width = '300px'`, `appendChild` — the browser does **not** recalculate styles or run layout right then. It marks the affected nodes dirty and keeps running your script. The plan is: let the script finish, and when the next frame's rendering phase arrives (after `requestAnimationFrame` callbacks, in the style → layout → paint sequence you learned in Lesson 7), do style recalc and layout **once**, covering all the mutations in one pass.

This is a great deal. A loop that mutates 500 elements costs one layout, not 500. The dirty bits accumulate; the pipeline settles the bill once per frame.

### Forced synchronous layout: cashing the check early

The deal breaks when your script asks a question whose answer depends on up-to-date geometry while dirty bits are outstanding. Properties and methods like:

- `offsetTop`, `offsetLeft`, `offsetWidth`, `offsetHeight`
- `clientWidth`, `clientHeight`, `scrollTop`, `scrollHeight` (reading them; and *writing* `scrollTop` both scrolls and needs layout)
- `getBoundingClientRect()`
- `getComputedStyle(el)` — when the styles you read depend on layout (and computed style reads generally force at least a style recalc when styles are dirty)
- `el.focus()`, `window.getSelection()`, reading `innerText` (which is layout-aware, unlike `textContent`)

These are **layout-forcing reads**. The browser cannot legally return a stale answer — the spec says these reflect current geometry — so if layout is dirty, it must run style recalc and layout *right now, synchronously, in the middle of your JavaScript*. That's **forced synchronous layout** (FSL). In the Chrome DevTools Performance panel it shows up as a purple Layout block *inside* a scripting block, often flagged with a warning that reads roughly "Forced reflow is a likely performance bottleneck."

One FSL per frame is usually survivable — it's the same layout you'd have paid at frame's end, just moved earlier. (Not always identical in cost: if you force layout, then mutate again, the end-of-frame layout still happens too — you paid twice.)

### Layout thrashing: FSL in a loop

The catastrophe is the loop:

```js
// THRASH: read-write interleaved, N forced layouts
for (const item of items) {
  const h = item.offsetHeight;        // READ  — forces layout if dirty
  item.style.height = (h * 1.2) + 'px'; // WRITE — dirties layout again
}
```

Walk the machine through iteration by iteration. Iteration 1 reads `offsetHeight`; layout is clean (or gets forced once); fine. Then it writes `style.height` — layout is now dirty. Iteration 2 reads `offsetHeight` on the *next* item — but layout is dirty from the previous write, and the browser can't know the previous write didn't affect this element (in general it can affect it — heights cascade). Forced layout. Write again. Dirty again. Iteration 3: forced layout. With N items you pay up to N synchronous layouts inside one task, each of which can be a substantial walk of the layout tree. This is **layout thrashing** (Chrome's docs also call the individual event a forced reflow).

```mermaid
sequenceDiagram
    participant JS as Your JS (main thread)
    participant Eng as Style/Layout engine
    Note over JS,Eng: Thrashing loop — inside ONE task
    JS->>JS: item1.style.height = ... (layout dirty)
    JS->>Eng: item2.offsetHeight ?
    Eng-->>JS: FORCED layout #1, then answer
    JS->>JS: item2.style.height = ... (dirty again)
    JS->>Eng: item3.offsetHeight ?
    Eng-->>JS: FORCED layout #2, then answer
    Note over JS,Eng: ...repeat N times...
    Note over JS,Eng: Batched version — same task
    JS->>Eng: read ALL offsetHeights (layout clean)
    Eng-->>JS: at most 1 layout, N answers
    JS->>JS: write ALL heights (dirty once)
    Note over Eng: single layout at frame's end
```

**Every write-then-read pair inside one task forces a fresh synchronous layout; reads-then-writes collapses the whole loop to at most one.**

### The fix: separate read and write phases

Because layout-forcing reads are only expensive when layout is *dirty*, the fix is ordering, not avoidance:

```js
// BATCHED: at most 1 layout for the whole loop
const heights = items.map(item => item.offsetHeight); // all READS — layout stays clean
items.forEach((item, i) => {
  item.style.height = (heights[i] * 1.2) + 'px';      // all WRITES — dirty once
});
```

The first read may force one layout (if something earlier dirtied it); every subsequent read is free because nothing dirtied layout in between. All writes then accumulate into a single end-of-frame layout. Same work requested, ~N× less layout performed.

Two structural upgrades of the same idea:

- **Phase discipline inside a frame**: do reads at the top of your `requestAnimationFrame` callback (layout is typically clean from the previous frame), then writes after. Libraries like Wilson Page's **fastdom** institutionalize this — `fastdom.measure(fn)` and `fastdom.mutate(fn)` queue callbacks into separate read and write phases per frame — but the pattern is trivial to hand-roll and the discipline matters more than the library.
- **Cross-component discipline**: thrashing is often *emergent* — component A writes in its update, component B reads in its update, and the framework interleaves them. This is why frameworks batch DOM writes (React commits mutations together) and why `ResizeObserver` and `IntersectionObserver` exist: they deliver geometry to you at a defined point in the frame lifecycle instead of you polling `getBoundingClientRect()` at random times. Prefer observers over polling reads wherever the question is "did size/visibility change?"

One more subtlety worth owning at this rung: **not every read forces layout, and not every forced layout is a bug.** Reading `offsetWidth` once, at the start of an interaction, to decide an animation's target — that's one cheap, clean-state read. The pathology requires *dirty* layout at read time, which requires an earlier write in the same task. When DevTools flags a forced reflow, the question is always "what wrote before this read?"

### Escape hatch 1: compositor-driven animation and `will-change`

Batching fixes the *pattern* of work. The next hatch removes categories of work entirely, using what you built in Lessons 5-6 and 8: composited layers and the compositor thread.

Recall the classification from Lesson 8: `transform` and `opacity` changes on content that has its own composited layer can be applied by the **compositor thread** — no style recalc on your subtree's geometry, no layout, no paint, no main-thread involvement per frame. A CSS transition/animation of `transform` on a promoted layer keeps running at full frame rate even while the main thread is blocked by a long task. That's not an optimization of pipeline work; it's an *exemption* from it.

`will-change` is how you arrange the exemption deliberately:

- `will-change: transform` (or `opacity`) is a hint that this element is about to be animated. Browsers typically respond by **promoting the element to its own composited layer ahead of time**, so the first animation frame doesn't stall on layer creation, rasterization of the new layer's content, and texture upload.
- It also has a side effect you must know: like `transform` itself, `will-change: transform` makes the element a **containing block for fixed/absolute descendants** and creates a stacking context. Adding it can *change layout and stacking behavior*, not just performance. (This bites people whose descendant `position: fixed` elements suddenly stop being viewport-fixed.)

The costs, which are real:

- **Memory.** Every composited layer is backed by GPU textures. Promote a full-screen element on a phone and you've allocated a screen-sized buffer (times device pixel ratio squared). Promote hundreds — the classic "`* { will-change: transform }`" crime — and you get layer explosion: memory pressure, slower compositing, and sometimes *worse* performance than no promotion at all.
- **Staleness.** `will-change` left permanently on elements that rarely animate wastes memory permanently. The web.dev / MDN guidance is consistent: apply it shortly before the animation (e.g., on hover of the parent, on `mousedown`, on the state change that precedes motion), remove it when the animation ends (`transitionend` / `animationend`), and treat it as a last-resort tuning knob, not a default sprinkle.
- **No rescue for the wrong properties.** `will-change: width` doesn't make `width` animation cheap. Width is a layout property; it will run layout every frame on the main thread no matter what you hint. The escape hatch is *changing which property you animate* — animate `transform: scaleX()` instead of `width`, `transform: translateY()` instead of `top` — and accepting the visual tradeoffs (scale stretches content; the FLIP technique — First, Last, Invert, Play — exists precisely to fake layout-quality motion using only transforms).

A final trick in this family: `transform: translateZ(0)` as a promotion hack predates `will-change`. Prefer `will-change` — it states intent, and the old hack has the same containing-block/stacking side effects with less clarity.

### Escape hatch 2: CSS containment — shrinking the blast radius

Batching and compositing address *when* and *where* work runs. **Containment** addresses *how much* work there is, by giving the browser guarantees it cannot infer on its own.

Normally, the engine must assume the worst: a change inside any element might affect layout anywhere (heights cascade upward, floats escape, margins collapse through boundaries) and painting might overflow the box. The `contain` property lets you promise otherwise, per element:

| Value | Your promise | What the engine can skip |
|---|---|---|
| `contain: layout` | Nothing inside affects layout outside, and vice versa | Layout changes inside stay inside; the element is its own layout root (it also becomes a containing block/stacking context) |
| `contain: paint` | Nothing inside paints outside the box | Clip descendants to the box; if the box is offscreen, skip painting its contents entirely |
| `contain: size` | The element's size doesn't depend on its children | Lay out the box without laying out its contents to find its size (you must size it yourself, or it collapses) |
| `contain: style` | Counters/quotes inside don't leak out | Scope those style effects to the subtree |
| `contain: content` | Shorthand for `layout paint style` | The safe everyday bundle — no size promise, so normal content still sizes itself |
| `contain: strict` | Shorthand for `layout paint size style` | Maximum isolation — but you own the sizing |

The payoff shows up exactly where Lessons 3-4 said the cost lives: **invalidation scope**. With `contain: content` on each card in a 1,000-card feed, mutating one card's contents dirties *that card's* subtree; style recalc and layout stop at the containment boundary instead of the engine having to prove the change didn't leak. You've turned a page-sized problem into a card-sized one.

Be honest about the caveat: on a well-structured page, engines already scope invalidation aggressively (Lesson 3), so containment's win is largest when (a) subtrees are big, (b) mutations are frequent, and (c) the layout mode would otherwise let changes propagate (e.g., normal flow where heights chain upward). Measure before and after; containment is a guarantee you're giving, and `contain: size` in particular *changes rendering* if your assumption is wrong.

### Escape hatch 3: `content-visibility: auto` — don't render what's offscreen

`content-visibility: auto` is containment's power application. Applied to a section, it tells the browser: **if this element is offscreen, skip rendering its contents entirely** — no style recalc for descendants, no layout of the subtree, no paint. The element still exists (find-in-page and accessibility still work; the browser keeps enough information for that), but the rendering pipeline treats its interior as "not now."

Under the hood it applies containment for you (layout, style, and paint containment; plus size containment while the content is skipped), and as the element approaches the viewport, the browser renders its contents in time for arrival. For long pages — docs, feeds, settings screens with dozens of sections — the initial-render win is exactly proportional to how much of the page is offscreen, which is usually most of it. Chrome's original writeup on web.dev ("content-visibility: the new CSS property that boosts your rendering performance") demonstrated multi-fold initial-rendering improvements on a long HTML page; the precise number depends entirely on the page, so measure yours.

The one thing you must pair with it: **`contain-intrinsic-size`**. While contents are skipped, the element has no natural height (size containment means children can't size it), so it would collapse to zero — making your scrollbar lie and causing layout jumps as sections render in. `contain-intrinsic-size: auto 800px` gives a placeholder size (the `auto` keyword tells the browser to remember the last *actual* rendered size and use that once known, falling back to your estimate initially). A decent estimate keeps scrolling honest; the `auto` keyword makes it self-correcting.

Where each hatch applies is a decision, so make it a decision procedure:

```mermaid
flowchart TD
    A[Jank diagnosed - long purple Layout inside script,\nor per-frame layout/paint in DevTools] --> B{Layout forced inside\nyour JS? warning icon\non Layout block}
    B -- yes --> C[Batch: all reads before all writes\nper task or use rAF read phase /\nfastdom-style queues]
    B -- no --> D{Is it an animation\nrunning per frame?}
    D -- yes --> E{Animating layout or paint\nproperties? width, top, left,\nbox-shadow, color...}
    E -- yes --> F[Re-express with transform/opacity\nFLIP for layout-like motion\n+ will-change just before, removed after]
    E -- no --> G[Already compositor-friendly:\ncheck layer count and memory,\nremove stale will-change]
    D -- no --> H{Large DOM where small changes\ntrigger wide recalc/layout?}
    H -- yes --> I[contain: content on independent\nwidgets/cards to fence invalidation]
    H -- no --> J{Long page, mostly\noffscreen content?}
    J -- yes --> K[content-visibility: auto\n+ contain-intrinsic-size: auto estimate]
    J -- no --> L[Back to profiling - the cost\nis elsewhere: script, raster, GPU]
```

**Diagnose first, then pick the hatch that matches the shape of the cost: batching for thrashing, transform/will-change for animations, containment for wide invalidation, content-visibility for offscreen bulk.**

> **Common misconception:** "Reading `offsetHeight` is expensive, so cache it and never read layout properties." Reads are *free* when layout is clean — the browser just returns the stored value from the last layout. The expense is entirely in reading while layout is **dirty**, i.e., after a write in the same task. Chasing "never read geometry" leads people to cache values that go stale and to contort code for no gain, while the actual bug — a write *upstream* of the read — survives. Fix the ordering, not the read.

## The workflow (copy this)

A repeatable procedure for a jank complaint on a real page:

1. **Record the jank.** DevTools → Performance → record while reproducing (the scroll, the toggle, the animation). Stop. Find the long frames (red-flagged frame blocks / long tasks).
2. **Classify the frame's cost.** Zoom into one bad frame. Is the time in yellow (script), purple (style/layout), or green (paint/raster)? Your hatch depends on this.
3. **Hunt for forced reflow.** Purple Layout blocks *inside* a script call stack, with a warning on hover, are FSL. Click the block — DevTools shows the JS stack that forced it. That stack names the guilty read; the guilty *write* is earlier in the same task.
4. **Fix by phase separation.** Restructure the guilty code: hoist all reads above all writes within the task; for per-frame code, read at the top of the rAF callback and write after. Re-record and confirm the Layout blocks inside scripting are gone and total layout count per frame is ≤ 1.
5. **If the cost is per-frame animation work**: check what's animating. In the Performance panel, per-frame purple means a layout property is animating; per-frame green with no purple means a paint property. Re-express the animation in `transform`/`opacity` (FLIP if it's genuinely a layout change). Add `will-change` on the state change that *precedes* the animation; remove it on `transitionend`.
6. **Verify compositor independence.** Re-record with "CPU 6x slowdown" or while a deliberate long task runs. A properly composited animation stays smooth. Then open DevTools → Layers (or the rendering panel's layer borders) and confirm you promoted a handful of elements, not hundreds.
7. **If the cost is wide recalc/layout from small changes**: add `contain: content` to the repeating independent units (cards, list rows, widgets). Re-record the same interaction; compare style-recalc and layout durations and the count of nodes affected.
8. **If initial render or scroll of a long page is the problem**: add `content-visibility: auto; contain-intrinsic-size: auto <estimate>` to major offscreen sections. Verify scrollbar stability while scrolling fast, and re-measure initial render.
9. **Regression-proof it.** Keep the Performance recording (export the profile) as the before/after evidence, and encode the discipline in code review: no geometry reads after DOM writes in the same task; no permanent `will-change`; containment on repeated independent units by default.

## Produce the artifact

Build **`thrash-lab.html`** — a single self-contained page that demonstrates the disease and all three cures, with numbers you measured yourself.

1. **The patient.** Render 1,500 `<div class="card">` rows, each with a paragraph of text and a colored bar whose width should become 1.2× its current rendered width on button click.
2. **Mode A — thrash.** Button "Resize (thrash)": loop over cards, `read offsetWidth` → `write style.width`, interleaved. Wrap the loop in `performance.now()` timing and display the duration on the page.
3. **Mode B — batched.** Button "Resize (batched)": identical outcome, reads collected first into an array, writes applied second. Same timing display.
4. **Mode C — compositor animation.** A panel that slides in. Implement it twice, toggleable: animating `left` (layout property) vs animating `transform: translateX()` with `will-change: transform` applied on click and removed on `transitionend`. Add a "Block main thread" button that runs a 500 ms busy-loop — click it mid-slide in both modes and record what you see.
5. **Mode D — containment.** A checkbox that toggles `contain: content` on every card via a class. A "Mutate one card" button changes one random card's text 60 times over a second. Record a Performance profile with containment off and on; note style recalc + layout totals.
6. **Mode E — content-visibility.** A checkbox that toggles `content-visibility: auto; contain-intrinsic-size: auto 80px` on all cards. Hard-reload with it on and off; compare the initial-render frame in the profiler.
7. **The evidence block.** At the bottom of the page, a hand-written table: your machine, your measured ms for A vs B, what happened to each slide-in during the busy-loop, and the recalc/layout totals for D on/off. Screenshots of the forced-reflow warning (mode A) and the Layers panel (mode C) complete the artifact.

You have proven the rung when your table shows: batched beats thrashed by a large factor that *grows with N*; the transform slide survives the busy-loop while the `left` slide freezes; and containment/content-visibility visibly shrink the purple in your own profiles.

## Pitfalls

- **Fixing the read instead of the write.** DevTools points at the line that *reads* geometry, so people cache or delete that read. The read is innocent when layout is clean; the fix is moving the *writes* after it. Treat the FSL warning as "find the upstream write."
- **Batching within a function but thrashing across the frame.** Your component batches beautifully; then the framework runs another component's effect that reads `getBoundingClientRect()` after your writes. Thrashing is a *per-task* property, not a per-function one. Frame-level read/write phases (rAF-top reads, or fastdom-style queues) are the durable fix.
- **`will-change` as a permanent stylesheet decoration.** Left on everything "for performance," it allocates GPU memory forever, and on low-RAM devices can make things worse than the disease. Apply before the animation, remove after. If you can't say *when* it's removed, you've misused it.
- **Forgetting `will-change`/`transform` side effects.** Both create a stacking context and act as the containing block for `position: fixed`/`absolute` descendants. If a fixed-position tooltip inside starts scrolling with the page after your "pure performance" change, this is why.
- **Animating a layout property and hinting it.** `will-change: height` doesn't move height animation off the main thread. Layout properties are structurally main-thread work; the only escape is animating a different property (transform) or accepting the per-frame layout.
- **`contain: size` (or `strict`) on content that sizes itself.** The element collapses or clips because you promised its children don't determine its size. Reach for `contain: content` by default; only add `size` when you're supplying dimensions.
- **`content-visibility: auto` without `contain-intrinsic-size`.** Skipped sections have no intrinsic height, so the scrollbar jitters and CLS suffers as sections materialize. Always pair with `contain-intrinsic-size: auto <estimate>`.
- **Optimizing without a recording.** Every hatch has a cost (memory, changed stacking, sizing promises). Adding them speculatively to a page whose jank is actually a 200 ms JSON parse fixes nothing and adds risk. Profile → classify → then choose.

## Terms used

- **Forced synchronous layout (FSL) / forced reflow** — layout executed synchronously mid-script because a geometry read found layout dirty.
- **Layout thrashing** — repeated FSL caused by interleaved writes and layout-forcing reads inside one task.
- **Layout-forcing read** — an API (`offsetHeight`, `getBoundingClientRect()`, etc.) whose return value must reflect current geometry, so it flushes pending layout.
- **Read/write batching** — ordering all geometry reads before all DOM/style writes within a task so layout is flushed at most once.
- **fastdom** — a small library formalizing per-frame `measure`/`mutate` queues; the pattern matters more than the dependency.
- **`will-change`** — a CSS hint that a property is about to animate, typically triggering ahead-of-time compositor-layer promotion; creates a stacking context and (for transform-related values) a containing block.
- **Layer explosion** — pathological over-promotion of composited layers, costing GPU memory and compositing time.
- **FLIP** — First, Last, Invert, Play: measure start and end states, then fake the transition using only transforms so it runs compositor-side.
- **CSS containment (`contain`)** — per-element promises (`layout`, `paint`, `size`, `style`, bundled as `content`/`strict`) that fence rendering effects inside the element, letting the engine scope invalidation.
- **`content-visibility: auto`** — skips rendering (style/layout/paint of contents) for offscreen elements while keeping them findable/accessible.
- **`contain-intrinsic-size`** — placeholder size used while an element's contents are skipped; the `auto` keyword remembers the last rendered size.

## Going deeper

- **web.dev, "Avoid large, complex layouts and layout thrashing"** (Paul Lewis) — the canonical treatment of FSL and read/write batching, part of the Rendering Performance series.
- **web.dev, "Stick to compositor-only properties and manage layer count"** (Paul Lewis) — transform/opacity animation and the layer-explosion warning.
- **Paul Irish, "What forces layout / reflow"** (GitHub gist) — the maintained community list of layout-forcing APIs; keep it bookmarked.
- **MDN, `will-change`** — the authoritative statement of "last resort, apply before, remove after," plus the stacking-context/containing-block side effects.
- **MDN, "CSS containment"** and the CSS Containment spec — precise semantics of each `contain` value.
- **web.dev, "content-visibility: the new CSS property that boosts your rendering performance"** (Una Kravets & Vladimir Levin) — the original explainer with the long-page case study, and the `contain-intrinsic-size` pairing.
- **Chrome Developers, "Inside look at modern web browser" (part 3-4)** and **RenderingNG architecture docs** — why compositor-thread animation survives a blocked main thread, from the source.
- **David Khourshid & others on FLIP** (originating with Paul Lewis's "FLIP your animations") — the technique for layout-like motion on the compositor.

## Check yourself

1. Explain why `el.offsetHeight` is sometimes free and sometimes triggers a full layout pass. What exactly determines which one you get?
2. A loop reads `getBoundingClientRect()` then sets `style.transform` on each of 200 items and profiles fine. A colleague changes `transform` to `style.top` and it now janks badly with 200 Layout blocks. Explain both halves: why was the original loop safe, and what did the change break?
3. You add `will-change: transform` to a modal to smooth its entrance, and a `position: fixed` close-button inside it stops sticking to the viewport. Why? And what is the correct lifecycle for that `will-change` declaration?
4. What promise are you making with `contain: content`, which two shorthand members does it *not* include compared to `contain: strict`, and why is that omission usually what you want?
5. Why does `content-visibility: auto` require `contain-intrinsic-size` to avoid harming CLS, and what does the `auto` keyword in `contain-intrinsic-size: auto 500px` add over a bare `500px`?

<details><summary>Answers</summary>

1. `offsetHeight` returns a stored value from the last layout when layout is clean — essentially free. If any prior write in the task dirtied style/layout, the browser must flush: run style recalc and layout synchronously before answering, because the API contract requires current geometry. The determining factor is whether layout is dirty at the moment of the read — i.e., whether a mutation happened earlier in the same task without an intervening flush.

2. The original loop interleaves reads and writes, but its writes are `transform`, which (on typical content) doesn't dirty *layout* — transform is applied after layout, so subsequent `getBoundingClientRect()` calls don't find dirty layout needing a flush for geometry purposes (note `getBoundingClientRect` reflects transforms, but the engine doesn't need a new layout pass for a transform-only change). Switching to `top` makes each write dirty layout, so every subsequent read forces a synchronous layout: classic thrashing, 200 forced layouts. Fix by batching reads first, or better, go back to `transform`.

3. `will-change: transform` (like `transform` itself) makes the modal a containing block for fixed-position descendants, so the button's `fixed` now resolves against the modal, not the viewport; it also creates a stacking context. Correct lifecycle: add it on the event that *precedes* the animation (e.g., when the open-state change is initiated), let the entrance run, and remove it on `transitionend`/`animationend` so the layer and its memory are reclaimed.

4. `contain: content` = `layout paint style`: you promise the element's internal layout can't affect outside layout (and vice versa), its painting is clipped to its box, and counters/quotes don't leak. Compared to `strict` it omits `size` — the promise that the element's size is independent of its children. Omitting `size` means normal content can still size the box, so `content` is safe to sprinkle on cards/widgets without supplying explicit dimensions.

5. While offscreen, the element's contents are skipped and size containment applies, so children can't give it height — without a placeholder it collapses toward zero, the document gets shorter, and sections snapping to real size as they approach the viewport shift everything below them (CLS damage, jumpy scrollbar). `contain-intrinsic-size` supplies the placeholder; the `auto` keyword additionally tells the browser to remember the *actual* size from the last time the content was rendered and reuse it when skipping again, so the estimate self-corrects after first render instead of staying wrong forever.

</details>

## TL;DR

- The browser defers style/layout until frame's end; geometry reads (`offsetHeight`, `getBoundingClientRect`, ...) with dirty layout force it **now** — that's forced synchronous layout.
- Write-then-read in a loop = layout thrashing: up to N synchronous layouts in one task. Fix by ordering: **all reads, then all writes** (per task, or per frame via rAF-top reads / fastdom-style queues).
- Reads are free when layout is clean; hunt the upstream **write**, not the read DevTools points at.
- `transform`/`opacity` on a composited layer animate on the **compositor thread** — immune to a blocked main thread. Layout properties never get this; re-express motion as transforms (FLIP) instead of hinting harder.
- `will-change`: apply just before animating, remove after; it costs GPU memory per layer and changes stacking/containing-block behavior. Never leave it on everything.
- `contain: content` fences invalidation inside independent widgets so small changes stop triggering wide recalc/layout; avoid `size`/`strict` unless you supply dimensions.
- `content-visibility: auto` skips rendering offscreen sections entirely — always paired with `contain-intrinsic-size: auto <estimate>` to keep the scrollbar and CLS honest.
- Order of operations for any jank: profile → classify (script/layout/paint) → pick the matching hatch → re-profile. Every hatch has a cost; none is a default.
