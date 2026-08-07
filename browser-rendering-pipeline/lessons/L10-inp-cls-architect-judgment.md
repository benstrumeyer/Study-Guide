# INP, CLS, and Architect-Level Judgment
> The two field metrics that punish rendering mistakes — Interaction to Next Paint and Cumulative Layout Shift — decomposed into the exact pipeline stages you now know by name, plus the discipline of making animation, layer, and containment decisions from the model *before* the profiler confirms them.

**Tier:** 10/10 - Pipeline Architect | **Lesson handle:** `inp-cls-architect-judgment`

## Intuition

For nine rungs you've been learning how a factory works: the intake dock (parsing), the drafting office (style and layout), the paint shop, the assembly line that runs on its own power supply (the compositor), and the shift whistle that keeps everything on a 16.7 ms cadence.

INP and CLS are the two complaints customers actually file about that factory.

- **INP** is the customer saying: *"I pressed the button and nothing visibly happened for ages."* That's not one problem — it's delay that could have accumulated at three different stations, and each station has a different fix.
- **CLS** is the customer saying: *"I was about to tap something and the whole page lurched."* That's the drafting office (layout) re-issuing floor plans while people are already walking around the building.

An apprentice hears these complaints and starts poking at random stations. An architect hears the complaint, mentally replays the pipeline, and says *"that symptom can only come from stations 2 or 5 — and given the handler was long, check station 2 first."* That is this rung: the metrics stop being scores you chase and become **projections of pipeline behavior onto a number**. Once you see them that way, you can predict them from the model — and design so they never regress in the first place.

## What's actually happening

### INP: one interaction, three pipeline windows

**Interaction to Next Paint (INP)** measures, for each user interaction (clicks/taps, key presses — hovers and plain scrolls don't count), the time from the input event until the **next frame the browser actually presents** after your event handlers run. The page's reported INP is a near-worst-case interaction over the page's lifetime (for pages with very many interactions, one of the slowest rather than the single slowest, so one freak outlier doesn't define the page). web.dev's guidance: **good is 200 ms or less** at the 75th percentile of page loads; above 500 ms is poor.

The crucial architect's move: INP is not one duration. It is three, laid end to end, and each maps onto a different part of the machine you've studied.

1. **Input delay** — from the hardware event arriving to your first event handler starting. Rung 1 and 7 territory: the event sits in a queue because the **main thread is busy** — framework hydration, a third-party script, a previous interaction's handler still running. Nothing about *your* handler matters yet; the pipeline simply hasn't gotten to you.
2. **Processing duration** — your event handlers themselves, run to completion (all handlers registered for that interaction). Pure main-thread JS: synchronous state updates, VDOM diffs, data munging.
3. **Presentation delay** — from the end of your handlers to the next presented frame. This is the *entire rendering half of the pipeline* from rungs 3–7: style recalc, layout, paint, commit to the compositor thread, raster, and the frame reaching the screen. Your handler can be fast and INP still terrible — if it dirtied styles on thousands of elements, invalidated document-wide layout, or forced a huge repaint, the bill lands here.

```mermaid
sequenceDiagram
    participant U as User input
    participant MT as Main thread
    participant H as Your handlers
    participant R as Style / Layout / Paint
    participant CT as Compositor + GPU
    U->>MT: tap (event queued)
    Note over MT: INPUT DELAY - a long task<br/>is already running
    MT->>H: dispatch event
    Note over H: PROCESSING DURATION - handler JS<br/>runs to completion
    H->>R: state changed, styles dirtied
    Note over R: PRESENTATION DELAY - recalc,<br/>layout, paint, commit
    R->>CT: commit
    CT-->>U: next frame presented - INP clock stops
```

**One INP number hides three separate pipeline windows — input delay (queueing), processing (your JS), presentation (rendering) — and each has a completely different fix.**

Why this decomposition earns its keep — each window has its own remedy, and remedies for the wrong window do nothing:

- **Input delay** is fixed by *not having long tasks on the main thread when input might arrive*: break up long tasks, defer non-critical scripts, move computation to workers, avoid hydration monoliths. Optimizing your click handler cannot fix input delay, because the clock ran out before your handler existed.
- **Processing duration** is fixed by doing less synchronously in the handler, and by *yielding*: do the minimal state change, let a frame present, then finish the rest. `scheduler.yield()` (or the older `setTimeout(..., 0)` pattern) splits the work so the browser can paint in between. The classic architect's pattern: on click, immediately update the piece of UI the user is staring at (open the panel, toggle the spinner), yield, then do the expensive part.
- **Presentation delay** is fixed with everything from rungs 3–9: keep the invalidated subtree small, use CSS containment and `content-visibility` so off-screen work is skipped, avoid dirtying layout when a paint- or compositor-level change would do, don't rebuild giant DOM subtrees when a targeted mutation suffices. A handler that sets one class on a contained subtree presents fast; a handler that re-renders a 5,000-row table does not, no matter how quick the JS was.

One subtlety worth internalizing: the "next paint" that stops the clock does **not** have to show the final result. If you show an immediate visual acknowledgment (pressed state, spinner, optimistic UI) and defer the heavy work past that paint, INP measures the acknowledgment. This is not cheating — it's exactly what the metric was designed to reward, because *perceived* responsiveness is the acknowledgment. The interaction felt handled.

> **Common misconception:** "INP is a JavaScript metric — if my event handlers are fast, my INP is fine." No. Two of the three windows have nothing to do with your handler's speed. A page with instant handlers can have terrible INP from input delay (main thread hogged by other tasks when the tap lands) or from presentation delay (the handler triggered enormous style/layout/paint work). Always ask *which window* is long before touching any code.

### CLS: layout shifts are a layout-stage event, scored

**Cumulative Layout Shift (CLS)** measures visual instability: how much visible content moves around *unexpectedly*. The mechanics tie directly to rung 4 (Layout):

- A **layout shift** occurs when a visible element changes its start position between two rendered frames. This is, by definition, a *layout-stage* event: something changed the geometry inputs (an image got intrinsic dimensions, a font swapped in with different metrics, an ad iframe arrived, JS inserted a banner), layout ran, and boxes landed in new positions.
- Each shift gets a **layout shift score = impact fraction × distance fraction**. Impact fraction: how much of the viewport was occupied by shifting elements across the two frames. Distance fraction: the greatest distance any shifted element moved, as a fraction of the viewport's largest dimension. Both are viewport-relative, which is why the same DOM mistake scores worse on mobile — the shifted element eats more of a small screen.
- Shifts within **500 ms of a discrete user input** are excluded ("had recent input") — the user asked for the change, so it isn't *unexpected*. Note that this expected-shift window is a CLS concept; it doesn't excuse jank in INP terms.
- CLS is not the raw sum over the page's whole life. Shifts are grouped into **session windows** — a window caps at 5 seconds and closes after a 1-second gap with no shifts — and the page's CLS is the **largest window's** total. This stops a long-lived page from accruing infinite blame, and it means one burst of shifts (the classic late-ad pile-on) dominates the score. web.dev's guidance: **good is 0.1 or less** at the 75th percentile; above 0.25 is poor.

Now the pipeline payoff, and it's the single most useful CLS fact you own: **only layout-stage movement counts.** An element moved via `transform` does not register a layout shift, because its layout box never moved — the compositor drew it elsewhere (rung 8's classification doing metric work). The same visual slide implemented by animating `top` both janks the main thread *and* can score CLS; implemented with `transform: translateY()` it does neither. The metric is literally an instrument pointed at the layout stage, so anything you keep out of the layout stage is invisible to it.

From this one fact, the standard CLS defenses all derive instead of being memorized:

- **Reserve space before content arrives.** `width`/`height` attributes (or `aspect-ratio`) on images and video mean the box exists at first layout, so the loaded pixels fill a hole instead of pushing content down. Same for ad slots, embeds, and dynamically injected UI: style the container to its final size up front.
- **Insert below the fold or in reserved space, never above existing content** — unless in direct response to user input (inside the 500 ms window), where the shift is excluded anyway.
- **Fonts:** a swap from fallback to web font changes text metrics, which changes line boxes, which is layout-stage movement. `font-display: optional`, preloading the font, and metric-compatible fallbacks (`size-adjust`, `ascent-override` on `@font-face`) shrink or eliminate the reflow.
- **Animate with `transform`/`opacity`,** never with `top`/`left`/`width`/`height`/margins, for anything that moves while the user watches.

### The two metrics are one machine viewed twice

Lay the pipeline out once and both metrics fall onto it:

| Pipeline stage | Shows up in INP as... | Shows up in CLS as... |
|---|---|---|
| Main thread task queue | Input delay | — |
| Event handler JS | Processing duration | (shifts within 500 ms of input are excluded) |
| Style recalc | Presentation delay | — (until it changes geometry) |
| **Layout** | Presentation delay | **The only stage CLS can see** |
| Paint / raster | Presentation delay | — |
| Compositor (transform/opacity) | Cheapest possible presentation | **Invisible to CLS** |

**INP samples the whole pipeline end to end; CLS is an instrument aimed at exactly one stage — layout — which is why compositor-driven movement escapes it entirely.**

(For completeness: the third Core Web Vital, LCP, is mostly a *loading* metric — network, resource priority, rung 2's preload scanner — so it lives upstream of this lesson's territory, though its final act, painting the largest element, is the same paint stage you know.)

### RenderingNG as a predictive model, not a trivia set

Everything from rungs 1–9 compresses into a mental simulator. Given any proposed change, you can run it forward *before writing code*:

1. **What does this change dirty?** A style? Geometry? Content? DOM structure?
2. **Where does it enter the pipeline?** Rung 8's classification: layout property → style + layout + paint + composite; paint property (color, shadow) → style + paint + composite; `transform`/`opacity` on a composited layer → composite only, potentially entirely off the main thread.
3. **How big is the invalidated region?** One contained card, or the whole document because the change is above everything and geometry cascades through containing blocks (rung 4)?
4. **Which thread carries it?** Main-thread work competes with input (INP input delay!); compositor work survives a busy main thread (rung 6).
5. **What will the metrics see?** Layout movement outside an input window → CLS. Any of this happening between a tap and the next frame → INP presentation delay.

This is what "architect-level judgment" means concretely: the model answers first, the profiler confirms. You still profile — the model tells you *what to expect and where to look*, and a profiler trace that contradicts the model is how you find out the model (or your understanding of the code) is wrong. What you stop doing is treating the performance panel as a random-walk debugger.

Worked example — the model running forward. A designer asks for a notification toast that slides in from the bottom-right and pushes the page's floating chat button up so they don't overlap.

- *Slide-in:* animate `transform: translateY()` + `opacity` on the toast. Composite-only, compositor thread, invisible to CLS, near-zero presentation cost. Give it `will-change: transform` just before animating (or accept the browser's automatic promotion for the animation), remove it after — rung 9's discipline: promotion has memory cost, so it's a scoped tool, not a sprinkle.
- *Pushing the chat button:* the naive version animates the button's `bottom` value — layout-stage movement every frame, main-thread work per frame, and if it isn't tied to an input window it can register layout shifts. The model says no before you build it. Instead: the button also moves by `transform`, coordinated with the toast. Nothing enters layout at all.
- *The toast's arrival itself:* it's `position: fixed` and overlays content rather than inserting into flow, so no other element's layout box moves — CLS never sees it appear.

Every one of those calls was made from the pipeline model, at design time, with zero profiling. That's the rung.

```mermaid
flowchart TD
    A[Proposed change or animation] --> B{Does it move or resize<br/>elements in flow?}
    B -- yes --> C{In direct response to input,<br/>within the expected window?}
    C -- no --> D[CLS risk: reserve space,<br/>overlay instead of insert,<br/>or redesign]
    C -- yes --> E[No CLS penalty,<br/>but layout cost still hits INP<br/>presentation delay]
    B -- no --> F{Can it be expressed as<br/>transform / opacity?}
    F -- yes --> G[Composite-only: compositor thread,<br/>CLS-invisible, cheapest path]
    F -- no --> H{Paint-only property?}
    H -- yes --> I[Paint + composite: fine if the<br/>repaint region is small]
    H -- no --> J[Layout path: contain it,<br/>scope the subtree, measure]
```

**Every visual change routes to one of four cost tiers — composite-only, paint, layout-in-input-window, or CLS-risking layout — and the routing is decidable from the model before any code exists.**

### The architect's standing decisions

Three recurring calls at this level, and how the model settles each:

**Animation strategy.** Default: everything that moves or fades animates via `transform`/`opacity`. Escalate off that default only when the animation genuinely changes layout semantics (an accordion whose expansion must reflow siblings) — and then constrain the blast radius: contain the region, or use the FLIP pattern (First-Last-Invert-Play: measure the before/after geometry once, then play the whole visual transition as transforms) so layout runs twice total instead of every frame.

**Layer budget.** Promotion buys main-thread independence and costs memory plus commit/raster overhead per layer (rungs 5–6). The call: promote the few things that animate frequently or must survive main-thread jank (the toast, the sticky header during scroll effects, the drag ghost); don't blanket-`will-change` a component library. If you can't articulate which pipeline stage a promotion is saving, it isn't earning its memory.

**Containment strategy.** `contain: layout paint` (or `content: strict` variants) and `content-visibility: auto` are how you tell the engine its invalidation can stop at a boundary (rung 9). The call: long feeds, off-screen sections, and widget boundaries get containment *as part of the component's design*, not as a post-hoc patch — because their entire value is capping presentation delay and recalc scope for every future interaction, including ones you haven't written yet. Remember `content-visibility: auto` pairs with `contain-intrinsic-size` precisely to avoid creating CLS: without a placeholder size, elements snapping to real size as they scroll in is layout movement.

### Field data closes the loop

The model predicts; field data verifies at scale. INP and CLS are defined as *field* metrics — Chrome reports them from real users (CrUX), and lab tools approximate them (Lighthouse's TBT stands in for INP-ish responsiveness in the lab, since a lab run has no real interactions). The architect's loop is: design from the model → verify locally in the Performance panel (interaction timings, "Layout Shift" records, long tasks) → confirm in the field with the `PerformanceObserver` `event`/`layout-shift` entry types or the `web-vitals` library, with attribution builds telling you *which element shifted* and *which interaction was slow*. When field data disagrees with your model, the field is right — usually it's a device-class or third-party-script reality your dev machine hid.

## The workflow (copy this)

When a page has a responsiveness or stability complaint — or before it ships:

1. **Get the field number and its attribution.** From CrUX / your RUM: is it INP, CLS, or both? For INP, use `web-vitals` attribution to get the offending interaction and the split across input delay / processing / presentation. For CLS, get the shifted elements and the largest session window's timing.
2. **Name the window (INP) or the layout trigger (CLS) before opening DevTools.** Say it out loud from the model: "input delay → something else owns the main thread at tap time"; "presentation → the handler dirtied too much"; "CLS at 3 s → late-arriving media or font swap".
3. **Reproduce in the Performance panel and check the prediction.** For INP: find the interaction, read the three sub-windows off the trace, find the long task or the wide style/layout/paint blocks. For CLS: enable Layout Shift regions or read the Layout Shift records; identify what changed geometry.
4. **Apply the window-matched fix.**
   - Input delay → break up / defer / offload the competing long tasks.
   - Processing → do less in the handler; paint an acknowledgment, `scheduler.yield()`, finish after.
   - Presentation → shrink the invalidated subtree: containment, `content-visibility`, targeted DOM updates, composite-only visual changes.
   - CLS → reserve space (`aspect-ratio`, sized containers, `contain-intrinsic-size`), move insertions out of flow or below the fold, fix font loading, convert positional animation to `transform`.
5. **Re-verify in the lab, then watch the field percentile move.** A fix that helps your machine but not the 75th percentile wasn't the real bottleneck.
6. **Feed the lesson back into design defaults.** Every incident should end with a rule ("ad slots get fixed-size containers", "list rows ship with `content-visibility: auto`") so the class of regression dies, not the instance.

## Produce the artifact

Build a **pipeline verdict memo**: one page, written *before* profiling, then graded against a trace.

1. Pick a real interactive surface you own (or a public page you know well) with at least: one click-driven UI change, one piece of late-arriving content (image, ad, or web font), and one animation.
2. For each of the three, write a prediction from the model alone: which pipeline stages run, on which thread, what INP window would absorb the cost, whether CLS can see it, and what you'd change if the numbers were bad. Commit to specifics ("the accordion click will be presentation-heavy because it reflows everything below it; containment on the panel should cap it").
3. Now open DevTools Performance, record the interaction and the load, and grade every prediction: right, wrong, or right-for-the-wrong-reason. Capture the interaction's three sub-windows and any Layout Shift records as evidence.
4. Finish the memo with the deltas: where the model was wrong, *why* (usually a hidden layout dependency or a third-party task), and the corrected rule you'll carry forward.

A memo where every prediction was checked — including the wrong ones — is the proof of this rung. The wrong predictions are the valuable part; they're where your simulator gets patched.

## Pitfalls

- **Treating INP as a single number to "optimize".** Teams shave handler JS while 300 ms of input delay from a hydration long task sits untouched. Decompose first; fix the dominant window.
- **Optimistically painting nothing.** Yielding mid-handler without first presenting a visual acknowledgment means the user stares at a dead button while your nicely-chunked work runs. Paint the acknowledgment *before* the yield.
- **Assuming "no CLS in Lighthouse" means no CLS.** Lab loads don't scroll, don't wait for slow fonts on slow networks, and don't get the late ad. CLS is a field metric; judge it from field data and session windows.
- **Fixing CLS by making things invisible until "ready".** Hiding a region then popping it in fully-formed avoids shift scores but trades them for a worse LCP/perceived load and can still shift siblings when it appears. Reserve the space instead.
- **Spraying `will-change` as a talisman.** Unscoped promotion inflates memory and commit cost and can make presentation *slower*. Promotion is a per-element, per-reason decision with a removal plan.
- **Containment as an afterthought.** Adding `contain` to a component whose children intentionally overflow it (tooltips, dropdowns) clips them — containment is a design-time boundary decision, not a performance sticker.
- **Trusting the model over the trace.** The model tells you where to look; the trace tells you what happened. When they disagree, the trace wins and the model gets updated — that's the entire feedback loop that makes the model trustworthy.

## Terms used

- **INP (Interaction to Next Paint)** — Core Web Vital measuring, per interaction, the time from input to the next presented frame after handlers run; page value is a near-worst-case interaction.
- **Input delay** — INP window 1: time an input event waits for the main thread before handlers start.
- **Processing duration** — INP window 2: total run time of the interaction's event handlers.
- **Presentation delay** — INP window 3: time from handlers finishing to the next presented frame (style, layout, paint, commit, composite).
- **CLS (Cumulative Layout Shift)** — Core Web Vital scoring unexpected movement of visible elements; the largest session window's summed shift scores.
- **Layout shift score** — impact fraction × distance fraction for one shift, both viewport-relative.
- **Session window (CLS)** — grouping of shifts (max 5 s, closed by a 1 s shift-free gap); CLS reports the worst window.
- **`scheduler.yield()`** — API to split a long task, letting the browser render and handle input between chunks.
- **FLIP** — First-Last-Invert-Play: measure start and end geometry once, then run the visible motion as transforms so layout doesn't run per frame.
- **`contain-intrinsic-size`** — placeholder size for `content-visibility: auto` content so skipped elements don't cause shifts when rendered.
- **CrUX (Chrome UX Report)** — Chrome's public field-data corpus for real-user Core Web Vitals.
- **Attribution (web-vitals)** — the `web-vitals` library's build that reports *which* element/interaction caused a metric value.

## Going deeper

- **web.dev, "Interaction to Next Paint (INP)" and "Optimize INP"** — the metric's definition, the three-part decomposition, and the yield-after-acknowledgment patterns, from the Chrome team.
- **web.dev, "Cumulative Layout Shift (CLS)" and "Optimize CLS"** — impact/distance fractions, session windowing, and the reserve-space playbook.
- **web.dev, "Evolving CLS" (Chrome Speed Metrics team)** — why session windows replaced the raw lifetime sum; the best explanation of the windowing rationale.
- **Chrome Developers, "RenderingNG architecture"** — the canonical description of the pipeline stages and threads this whole guide's model is built on.
- **Mariko Kosaka, "Inside look at modern web browser" (parts 3–4)** — the renderer-process and compositor story behind input delay and presentation.
- **Paul Lewis, "Rendering performance" (web.dev)** — the original layout/paint/composite triage this lesson's decision flow descends from.
- **David Khourshid & others on FLIP; Paul Lewis's original "FLIP your animations"** — the technique for layout-changing animations without per-frame layout.
- **`web-vitals` library docs (GitHub, GoogleChrome/web-vitals)** — attribution builds for field diagnosis.

## Check yourself

1. A click's INP is 600 ms, but the event handler measures 40 ms. Name the two other places the time can hide, and one concrete cause plus one concrete fix for each.
2. Why does animating a panel with `transform: translateY()` produce zero CLS while animating `top` can produce nonzero CLS — in terms of pipeline stages?
3. A shift happens 300 ms after a user taps "load more". Does it count toward CLS? Does the layout work count toward anything else?
4. What are the two fractions in a layout shift score, what are they relative to, and why does the same bug often score worse on mobile?
5. You're designing (not debugging) an image carousel with lazy-loaded slides and a slide-in animation. List the three architect calls you'd make from the model alone and the pipeline reasoning for each.

<details><summary>Answers</summary>

1. **Input delay** (the main thread was mid-long-task when the click landed — e.g. hydration or a third-party script; fix by breaking up/deferring those tasks or moving work off-thread) and **presentation delay** (the handler dirtied a huge subtree so style/layout/paint took the time; fix by shrinking the invalidated region — containment, targeted DOM updates, composite-only changes).
2. `transform` on a composited layer is applied at the composite stage — the element's layout box never moves, and CLS only observes layout-stage position changes between rendered frames. Animating `top` changes geometry, so layout runs and the element's start position genuinely moves, which CLS can score (and it costs main-thread layout every frame besides).
3. It does **not** count toward CLS — shifts within 500 ms of a discrete input are excluded as expected. But the layout work itself still happens on the main thread and lands in that interaction's **presentation delay**, so it can still hurt INP.
4. **Impact fraction** (how much of the viewport the shifting elements occupied across the two frames) × **distance fraction** (the greatest move distance as a fraction of the viewport's largest dimension). Both are viewport-relative, so on a small screen the same element occupies and moves a larger fraction — higher score for the identical DOM mistake.
5. Example calls: (a) slides move via `transform: translateX()` on the track — composite-only, compositor-thread, CLS-invisible; (b) every slide's image container carries `aspect-ratio` (or width/height) so lazy loads fill pre-reserved boxes — nothing enters layout when pixels arrive; (c) off-screen slides get containment / `content-visibility: auto` **with** `contain-intrinsic-size` so their style/layout/paint cost is skipped without creating snap-in shifts. Bonus: promote the track (or rely on the transform animation's compositing) for the duration of the drag only.

</details>

## TL;DR

- INP = input delay + processing duration + presentation delay; each window maps to a different pipeline territory (task queue / your JS / style-layout-paint-composite) and has a different fix.
- Good INP ≤ 200 ms, good CLS ≤ 0.1, both judged at the 75th percentile of real-user loads; both are field metrics — the lab only approximates them.
- Fix input delay by killing competing long tasks; processing by paint-an-acknowledgment-then-yield; presentation by shrinking the invalidated subtree (containment, `content-visibility`, composite-only changes).
- CLS = impact fraction × distance fraction, summed within session windows (≤ 5 s, closed by a 1 s gap); the worst window is the score; shifts within 500 ms of input are excluded.
- CLS only sees the **layout stage** — transform-moved content is invisible to it, which is why reserve-space + transform-animation defeats it by construction.
- The standard CLS defenses (sized media, `aspect-ratio`, reserved slots, font metric overrides, insert-below-fold) all derive from "keep unexpected movement out of layout".
- Architect discipline: run the RenderingNG model forward at design time — what's dirtied, which stage, which thread, what the metrics will see — then use the profiler to confirm or correct the model, not to wander.
- Standing defaults: animate with transform/opacity (FLIP when layout must change), promote layers sparingly and with a removal plan, bake containment into component boundaries.
- When field data contradicts your model, the field is right — patch the model, then patch the design defaults so the regression class dies.
