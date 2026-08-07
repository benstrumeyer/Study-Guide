# Rendering and requestAnimationFrame

> Rendering is not something the browser does after every task — it's an *opportunity* the loop may take between tasks, and `requestAnimationFrame` is your only callback guaranteed to run inside that rendering turn, right before the pixels change.

**Tier:** 5/10 - Rendering & requestAnimationFrame | **Lesson handle:** `rendering-and-raf`

## Intuition

Through rung 4, the loop had two kinds of work: tasks (the ticket rail) and microtasks (the sticky notes). That model explains every `console.log` ordering puzzle — but it says nothing about *when the user actually sees anything*. Pixels have to get onto the screen somehow, and the loop is the only thread available to do it (for the style/layout part, at least). So where does painting fit?

Here's the handle from the ladder: **the browser is a flipbook artist**. You hand it instructions — "make this div red, move that box left" — and it does *not* redraw the page after every instruction. It finishes your whole page of instructions (the current task, plus every microtask that follows), and only then steps back and asks: *does this turn of the loop deserve a new page in the flipbook?* Most turns of the loop, the answer is no — nothing visible changed, or the screen isn't ready for a new frame yet. When the answer is yes, the browser runs a fixed pipeline: it reads your sticky note marked "before you draw" (`requestAnimationFrame` callbacks), recalculates styles, figures out where every box goes (layout), paints, and composites the result to the screen.

Two enormous practical consequences fall out of this picture:

1. **You can mutate the DOM a thousand times in one task and pay for one render.** The flipbook artist doesn't draw intermediate pages. Set `el.style.width` fifty times synchronously; the user sees only the final value. DOM writes are cheap notes-to-self; rendering is the expensive part, and it's batched.
2. **If you want to run code once per frame, right before the frame is drawn, there is exactly one correct tool: `requestAnimationFrame`.** Timers (`setTimeout`) are tasks — they have no relationship with the frame cadence, so they drift, double-fire between frames, or miss frames entirely. rAF callbacks are stapled to the rendering steps themselves.

And one trap: the artist normally *defers* the expensive measuring work (layout) until the rendering steps. But if you *ask a measurement question* mid-task — "how tall is this element right now?" via `offsetHeight` after you just dirtied styles — the browser is forced to stop and do layout *immediately, synchronously, inside your task* so it can answer honestly. Do that in a loop, alternating writes and reads, and you force a fresh layout on every iteration. That's **layout thrashing**, and it's one of the most common self-inflicted performance wounds in front-end code.

This rung is about making the rendering half of the loop as mechanical as the microtask half became in rungs 3-4.

## What's actually happening

### Rendering is a step in the loop, not a separate system

The WHATWG HTML spec defines the event loop's *processing model* as, roughly, a forever-loop:

1. Pick one task from one of the task queues (the browser chooses which queue — task sources let it prioritize input over, say, timers).
2. Run that task to completion.
3. Perform a **microtask checkpoint** — drain the microtask queue to empty (rung 3's drain-to-empty rule).
4. **Update the rendering** — *if this is a rendering opportunity*.
5. Go to 1.

Step 4 is the new material, and the load-bearing phrase is **rendering opportunity**. The spec deliberately does *not* say "render after every task." It says the browser decides, per loop turn, whether now is a good moment to produce a frame. The decision is driven mostly by:

- **Display refresh / vsync.** A 60Hz display can only show a new frame roughly every 16.7ms (1000ms / 60). Producing frames faster than the display can show them is wasted work, so the browser aligns rendering opportunities with the display's refresh signal. On a 120Hz display, opportunities come roughly every 8.3ms. (Numbers here are the arithmetic of refresh rates, not measured claims — real timing wobbles with load.)
- **Whether there's anything to show.** Hidden tabs, offscreen iframes, and documents with no visual changes typically get no rendering opportunities at all — which is exactly why `requestAnimationFrame` callbacks generally don't fire in background tabs.
- **Throttling policy.** The browser may reduce frame rate for low-battery, occluded windows, etc.

So between two consecutive frames at 60Hz, the loop might run *dozens* of tasks (a few timer callbacks, some network `fetch` completions, an input event) and take the rendering opportunity only once. Conversely, if one task takes 200ms, the loop can't reach step 4 at all during that time — about twelve 60Hz frame slots go by with nothing drawn. That's jank, and it's a direct corollary of run-to-completion (rung 1): rendering shares the thread with your code and can't preempt it.

```mermaid
flowchart TD
    A[Pick one task from a task queue] --> B[Run task to completion]
    B --> C[Microtask checkpoint:\ndrain microtask queue to empty]
    C --> D{Rendering opportunity?\nvsync due + something to show\n+ document visible}
    D -- "no (most turns)" --> A
    D -- yes --> E[Update the rendering]
    E --> E1[Run rAF callbacks\nplus other pre-paint steps:\nresize/scroll steps, IntersectionObserver...]
    E1 --> E2[Recalculate style]
    E2 --> E3[Layout - compute box geometry]
    E3 --> E4[Paint - rasterize into layers]
    E4 --> E5[Composite layers to screen]
    E5 --> A
```

**The loop only *sometimes* branches into rendering — one frame can span many tasks, and one slow task can starve many frames.**

### The rendering steps, in order

When the browser takes a rendering opportunity, "update the rendering" is itself a fixed sequence. Simplified to the parts you can observe from JavaScript:

1. **Flush autonomous callbacks that belong to the frame.** This includes running `resize` and `scroll` event steps, evaluating media queries, and — critically — running the **animation frame callbacks**: everything registered with `requestAnimationFrame` since the last frame runs now, in registration order, all in one go. Each rAF callback is followed by a microtask checkpoint like any other callback (rung 3: checkpoints happen whenever the stack empties after a callback), so promises resolved inside a rAF callback run before the next rAF callback.
2. **Run `IntersectionObserver` and (per spec ordering) `ResizeObserver`-style observation steps.** These are "rendering-adjacent": they're not tasks you queue, they're delivered as part of the frame production process, after layout information is fresh. More on them below.
3. **Style recalculation.** Figure out the computed style of every element whose style inputs changed.
4. **Layout (reflow).** Compute the geometry — position and size of every box affected by the changes.
5. **Paint.** Record/rasterize the visual output of the boxes into layers.
6. **Composite.** Combine the layers, apply transforms/opacity, and hand the final frame to the display pipeline.

Two properties of this pipeline matter enormously:

**rAF runs *before* style/layout/paint, not after.** A common mental slip is "rAF fires when the frame is painted." No — it fires at the *start* of the frame's production, precisely so that whatever you mutate inside it gets included in *this* frame. The browser is saying: "I'm about to draw. Last chance to change anything." That's what makes rAF the right place for animation: mutate in rAF, and your change is picked up by the immediately following style → layout → paint, with zero chance of landing mid-frame or being drawn twice.

**Later stages are skipped when possible.** Change `transform` or `opacity` on a composited layer and the browser can often skip layout and paint entirely, redoing only composite — which is why those two properties are the cheap ones for animation. Change `width` and you dirty layout, which dirties paint, which dirties composite: the whole pipeline reruns for the affected subtree. This is the mechanical basis for the standard advice "animate transform/opacity, not top/left/width/height."

### Why rAF beats timers for animation

Suppose you animate with `setTimeout(step, 16)`. Three problems, all structural:

1. **Timers are tasks with a *minimum* delay (rung 2), not an exact one.** Your 16ms timer fires at 16ms + (whatever else was on the rail) + clamping. The callback cadence drifts against the display's fixed cadence, so you alternate between missing frames (visible stutter) and firing twice between frames (wasted work — the first mutation is never seen, because rendering batches).
2. **Timers keep firing when nothing can be shown.** Background tab? Your `setTimeout` chain keeps burning CPU (browsers clamp background timers heavily, but the model is still "runs regardless of display"). rAF simply stops when there are no rendering opportunities and resumes when the tab is visible — pause-for-free.
3. **Timers don't know the refresh rate.** Hard-coding 16 assumes 60Hz. On a 120Hz display you animate at half the possible smoothness; on a throttled 30Hz situation you fire callbacks that go nowhere.

`requestAnimationFrame(cb)` fixes all three by contract: *cb runs once, at the next rendering opportunity, before that frame is produced*. To animate, you re-register inside the callback:

```js
function frame(now) {          // 'now' is a high-res timestamp for this frame
  const t = Math.min((now - start) / duration, 1);
  el.style.transform = `translateX(${t * 300}px)`;
  if (t < 1) requestAnimationFrame(frame);
}
const start = performance.now();
requestAnimationFrame(frame);
```

The timestamp argument is the frame's reference time and is the *same value for every rAF callback in the same frame* — so multiple independent animations that read the argument (instead of calling `performance.now()` themselves) stay perfectly in sync. Always compute animation state from elapsed time (`now - start`), never from "pixels per callback": rAF's *rate varies with the display*, and time-based math is what keeps one second of animation equal to one second on every machine.

One ordering fact worth pinning: **rAF callbacks registered during a task run *after* that task and its microtasks, but they are not ordinary tasks** — they're stapled to the rendering steps. So in a single turn: task code → microtask drain → (if rendering opportunity) rAF callbacks → style/layout/paint. A `setTimeout(fn, 0)` and a `requestAnimationFrame(fn)` registered in the same task can run in either order relative to each other depending on when the next rendering opportunity falls — which is a nice puzzle-check that you've absorbed "rendering is an opportunity, not a queue position."

> **Common misconception:** "The browser repaints after every DOM change" — and its cousin, "reading `offsetHeight` is just reading a property." Both are wrong in the same direction. DOM writes never paint synchronously; they mark things dirty and rendering happens later, batched, at the next rendering opportunity. But *reads of layout-dependent properties* (`offsetWidth/Height/Top`, `getBoundingClientRect()`, `getComputedStyle()` for layout-affected values, `scrollTop`, ...) can force the browser to run style + layout **synchronously, right now, inside your task** if styles are dirty — that's *forced synchronous layout*. Writes are lazy; reads are eager. The bug pattern is interleaving them.

### Layout thrash: the write/read ping-pong

Forced synchronous layout once per task is usually invisible. The disaster is the loop:

```js
// THRASH: forces a fresh layout every iteration
for (const item of items) {
  item.style.height = item.children[0].offsetHeight + 10 + 'px';
  //                                    ^ READ (needs layout)
  //         ^ WRITE (dirties layout)
}
```

Iteration 1 reads `offsetHeight` — layout runs. Then it writes `height` — layout is dirty again. Iteration 2 reads — layout must rerun *for the whole dirtied scope*, because the browser can't answer the measurement question from stale geometry. With n items you pay for n synchronous layouts inside one task, when one would have sufficed. The fix is always the same shape — **separate the phases: read everything, then write everything**:

```js
// BATCHED: one layout at most
const heights = items.map(item => item.children[0].offsetHeight); // all READS
items.forEach((item, i) => {                                      // all WRITES
  item.style.height = heights[i] + 10 + 'px';
});
```

All reads happen against one consistent layout; all writes dirty it once; the rendering steps clean it up once. Libraries and patterns like "measure in rAF, mutate after" are just this discipline institutionalized. (If you need a read *and* a write phase per frame, a common arrangement is: reads at the top of your rAF callback — layout is typically clean at frame start — writes at the bottom.)

```mermaid
sequenceDiagram
    participant JS as Your task (JS)
    participant Eng as Style/Layout engine
    Note over JS,Eng: THRASHING - interleaved write/read
    JS->>Eng: write style (dirty!)
    JS->>Eng: read offsetHeight
    Eng-->>JS: forced sync layout #35;1, then answer
    JS->>Eng: write style (dirty again!)
    JS->>Eng: read offsetHeight
    Eng-->>JS: forced sync layout #35;2, then answer
    Note over JS,Eng: ...n layouts inside one task
    Note over JS,Eng: BATCHED - reads first, writes second
    JS->>Eng: read, read, read (layout clean - free-ish)
    Eng-->>JS: answers from one consistent layout
    JS->>Eng: write, write, write (dirty once)
    Note over Eng: one layout, at the next rendering opportunity
```

**Interleaved write→read forces one synchronous layout per pair; read-all-then-write-all pays for at most one.**

### IntersectionObserver and ResizeObserver: rendering-adjacent callbacks

Before these APIs, answering "is this element on screen?" or "did this element change size?" meant polling with layout-forcing reads inside scroll handlers — thrash by design. The observers invert the model: the *browser* already computes geometry during the rendering steps, so it delivers the answers as part of frame production, when the information is fresh and free.

- **`IntersectionObserver`** tells you when a target's intersection with a root (viewport by default) crosses thresholds. Deliveries are asynchronous and batched around the rendering steps — you get entries computed from real, post-layout geometry, without ever forcing layout yourself. This is the correct primitive for lazy-loading images, infinite scroll sentinels, and visibility analytics.
- **`ResizeObserver`** tells you when an element's box changes size, delivered during the rendering steps *after layout and before paint* — so you can react to the new size in the same frame. Because your reaction might change layout again, the spec reruns observation delivery in a loop within the frame, with a depth-limit rule (each iteration may only deliver for elements deeper in the tree) and reports an error ("ResizeObserver loop..." — you may have seen it in consoles) rather than allowing an infinite same-frame cycle.

The classification worth remembering: **event listeners are task-driven; rAF, IntersectionObserver, and ResizeObserver are frame-driven.** A `scroll` event can fire more often than frames are produced (and its handler runs as ordinary task work); an IntersectionObserver fires *with* the frames, exactly as often as makes visual sense.

## The workflow (copy this)

When the question is "how do I run code relative to rendering?" or "why is this animation/measurement slow?", walk this decision path:

1. **Classify the work.**
   - Visual change every frame (animation, drag feedback, canvas draw) → `requestAnimationFrame`, re-registered each frame, state computed from the timestamp argument.
   - "Tell me when it's visible" → `IntersectionObserver`.
   - "Tell me when it changes size" → `ResizeObserver`.
   - Work with no visual deadline → an ordinary task (or, ahead: `scheduler.postTask`, rung 9); *don't* put it in rAF, where it competes with frame production.
2. **Pick cheap properties when animating.** Prefer `transform` and `opacity` (composite-only on the happy path). Treat animating `width/height/top/left` as a deliberate choice that reruns layout every frame.
3. **Audit read/write interleaving.** In any code that touches many elements: list the layout reads (`offset*`, `getBoundingClientRect`, `scrollTop`, computed layout styles) and the style/DOM writes. If they alternate, refactor to read-phase-then-write-phase.
4. **Predict the frame.** For ordering questions, extend rung 4's three-beat drum with the rendering branch: *sync to the bottom → drain microtasks → [rendering opportunity? → rAF callbacks (each followed by a microtask checkpoint) → style → layout → paint] → next task.* Remember: the rendering branch is conditional; the microtask drain is not.
5. **Verify with the profiler, not vibes.** DevTools Performance panel: record, look for purple "Layout" blocks *inside* your scripting blocks (forced sync layout — the panel flags these with a warning) versus one layout in the frame's rendering section. Count frames; look for long tasks pushing frames past their slots.

## Produce the artifact

Build a single self-contained HTML file — `raf-lab.html` — that makes this rung's claims observable on your own machine. It should contain:

1. **An ordering probe.** One button whose click handler runs: a `console.log('task')`, a `Promise.resolve().then(() => log('microtask'))`, a `setTimeout(() => log('timeout'), 0)`, and a `requestAnimationFrame(() => log('raf'))`. Click it repeatedly. Confirm: `task` → `microtask` always, in that order; `raf` vs `timeout` order can vary between clicks (rendering is an opportunity, not a queue position). Write down the orderings you actually observe.
2. **A batching demo.** A button that sets a box's background color 1,000 times in a synchronous loop, ending on a different color than it started. Confirm you never see intermediate colors — one paint per task, no matter how many writes.
3. **Two racing animations.** The same 300px translate, one driven by `setTimeout(step, 16)` and one by rAF with time-based math. Watch them under load (add a button that busy-loops for 100ms on an interval) and in a background tab (switch away, come back — which one kept "running"?).
4. **A thrash meter.** Two buttons over 500 generated rows: one does interleaved write/read per row, the other reads-all-then-writes-all. Wrap each in `performance.now()` timing and print the delta. Then record both in the DevTools Performance panel and find the forced-reflow warnings on the interleaved version.
5. **One IntersectionObserver.** A sentinel div at the bottom of a long scrollable list that logs when it enters the viewport — confirm you wrote zero scroll handlers and forced zero layouts to get it.

Done = you have the file, plus a short note (5-10 lines, in the file as an HTML comment) recording what you observed for probes 1, 3, and 4 on your machine. The numbers themselves don't matter; the *shape* (interleaved ≫ batched; rAF smooth and pausing in background, timeout drifting) is the artifact.

## Pitfalls

- **Doing per-frame work with timers.** `setTimeout(fn, 16)` is not "once per frame"; it's "a task, not before 16ms, unrelated to vsync." It drifts, double-fires, misses frames, and keeps running when nothing is shown. If the work is visual and per-frame, it goes in rAF. Period.
- **Believing rAF runs after paint.** It runs *before* style/layout/paint, at the top of the rendering steps. Mutations you make in rAF land in the frame being produced. (Historically people chained `requestAnimationFrame(() => setTimeout(fn))`-style hacks to get "after paint"; treat "after paint" as a special need to look up, not the default mental model.)
- **Forgetting to re-register.** rAF is one-shot. An "animation" that runs one frame and stops usually forgot `requestAnimationFrame(frame)` inside the callback.
- **Animating with per-callback increments instead of elapsed time.** `x += 5` per callback ties animation speed to refresh rate — twice as fast on a 120Hz display. Always derive state from the timestamp.
- **Interleaved layout reads and writes** — the thrash pattern. It hides in innocent places: a loop calling a helper that both measures and styles; a framework component reading `getBoundingClientRect()` in the same pass that sets inline styles.
- **Heavy non-visual work inside rAF callbacks.** rAF runs on the frame's critical path; every millisecond you spend there is a millisecond stolen from style/layout/paint in the same frame slot. Fetch parsing, state reduction, analytics — none of it belongs in rAF.
- **Expecting rAF to fire in hidden tabs** and building game/physics logic on it. rAF stops with rendering opportunities. If simulation must continue while hidden, drive it from timers/worker messages and use rAF only to *draw*.
- **Assuming every task ends with a paint.** Multiple tasks typically run per frame; and observers/rAF deliveries are per-*frame*, not per-task. Ordering puzzles that put "render" after each task are wrong before they start.

## Terms used

- **Rendering opportunity** — a moment, chosen by the browser (typically vsync-aligned, only for visible documents), at which a loop turn branches into the rendering steps. Not guaranteed per task.
- **Rendering steps / update the rendering** — the spec-defined per-frame sequence: frame callbacks (rAF) and observer deliveries, then style recalc, layout, paint, composite.
- **Vsync / refresh rate** — the display's fixed cadence for accepting new frames; 60Hz ⇒ a frame slot roughly every 16.7ms, 120Hz ⇒ ~8.3ms.
- **`requestAnimationFrame` (rAF)** — registers a one-shot callback to run at the start of the next rendering steps, receiving the frame's shared high-resolution timestamp.
- **Style recalculation** — computing elements' final computed styles after changes.
- **Layout (reflow)** — computing box geometry (positions, sizes) from computed styles and content.
- **Paint** — rasterizing boxes' visuals into layers.
- **Composite** — combining painted layers (applying transform/opacity) into the final frame.
- **Forced synchronous layout** — a layout run *inside your task* because script read a layout-dependent value while layout was dirty.
- **Layout thrashing** — repeated forced synchronous layouts caused by interleaving DOM writes and layout reads in a loop.
- **`IntersectionObserver`** — frame-driven, batched notifications when a target's visibility relative to a root crosses thresholds.
- **`ResizeObserver`** — frame-driven notifications of element box-size changes, delivered after layout (with a same-frame loop-limit rule).
- **Jank** — user-visible stutter from frames missing their slots, usually because a long task held the thread past a rendering opportunity.

## Going deeper

- **WHATWG HTML spec, "Event loops" → the processing model and "update the rendering"** — the canonical ordered list this lesson simplifies; worth reading once slowly to see exactly which steps surround rAF.
- **Jake Archibald, "Tasks, microtasks, queues & schedules"** — the canon for rungs 3-5; its animated visualizations include where rendering slots between tasks.
- **Jake Archibald's talk "In the Loop" (JSConf.Asia)** — the best visual walkthrough of tasks vs rAF vs rendering steps ever recorded; covers the `setTimeout` vs rAF race directly.
- **Paul Irish's gist "What forces layout / reflow"** — a maintained list of every property and method that can trigger forced synchronous layout.
- **web.dev rendering-performance guides** (pixel pipeline, "stick to compositor-only properties") — the applied version of the style→layout→paint→composite cost model.
- Rung 8 builds directly on this lesson: long tasks are jank *because* they starve rendering opportunities; rung 9's `scheduler.yield()` exists to give frames back their slots.

## Check yourself

1. The spec says rendering happens at a "rendering opportunity." What determines whether a given loop turn gets one, and why can many tasks run between two frames?
2. In one loop turn where a rendering opportunity occurs, put these in order: microtask drain, task code, rAF callbacks, layout, style recalc, paint. Where would a microtask queued *inside* a rAF callback run?
3. Why does `setTimeout(step, 16)` produce worse animation than `requestAnimationFrame(step)`? Name at least two structural reasons.
4. This code is slow for large lists — name the pattern and the fix: `rows.forEach(r => { r.style.width = r.parentNode.offsetWidth / 2 + 'px'; })` where each write invalidates the parent's layout.
5. Why is `IntersectionObserver` fundamentally cheaper than a `scroll` listener that calls `getBoundingClientRect()`?

<details><summary>Answers</summary>

1. The browser grants one roughly when the display can accept a new frame (vsync-aligned; ~16.7ms apart at 60Hz), the document is visible, and there's a reason to render; it may throttle further. Since tasks are usually far shorter than a frame slot, the loop completes many task+microtask turns between consecutive opportunities — rendering is per-frame, not per-task.
2. Task code → microtask drain → rAF callbacks (all registered ones, in registration order) → style recalc → layout → paint (then composite). A microtask queued inside a rAF callback runs at the checkpoint right after that callback returns — before the next rAF callback and before style/layout.
3. (a) Timers are tasks with a minimum delay, unsynchronized with vsync — the cadence drifts, so callbacks miss frames or double-fire between them (the extra mutation is never painted). (b) Timers keep firing without rendering opportunities (hidden tabs), wasting work, while rAF pauses free. (c) A hard-coded 16ms assumes 60Hz; rAF automatically matches the actual refresh rate, and time-based math keeps speed constant.
4. Layout thrashing via forced synchronous layout: each iteration reads `offsetWidth` (forcing layout, since the previous write dirtied it) then writes, re-dirtying it — n layouts in one task. Fix: split phases — read all widths first into an array, then do all writes; at most one layout results.
5. The scroll listener runs as task work potentially more often than frames and its `getBoundingClientRect()` can force synchronous layout each time. IntersectionObserver is delivered as part of the rendering steps using geometry the browser already computed for the frame — batched, at most frame-rate, forcing nothing.

</details>

## TL;DR

- The loop's real shape: task → drain microtasks → *maybe* update rendering → repeat. Rendering is an **opportunity** (roughly vsync-aligned, visible documents only), not a per-task step.
- The rendering steps run in fixed order: **rAF callbacks → style recalc → layout → paint → composite**. rAF runs *before* pixels change, so its mutations land in the current frame.
- DOM **writes are lazy** (batched to the next frame — 1,000 writes, one paint); layout **reads are eager** (can force synchronous layout if styles are dirty).
- Interleaving writes and layout reads in a loop = **layout thrashing**. Fix: read everything, then write everything.
- Animate with rAF, re-registered each frame, state derived from the frame timestamp — never `setTimeout(fn, 16)`.
- Prefer `transform`/`opacity` (often composite-only) over layout-dirtying properties for animation.
- rAF stops in hidden tabs (no rendering opportunities) — draw with rAF, but don't run must-continue logic on it.
- `IntersectionObserver`/`ResizeObserver` are frame-driven observers delivered with the rendering steps — the no-thrash replacements for polling geometry in event handlers.
- A long task blocks step "update the rendering" entirely — jank is starvation of rendering opportunities (rung 8's subject).
