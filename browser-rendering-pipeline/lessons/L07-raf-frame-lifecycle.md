# The rAF-Aligned Frame Lifecycle
> Every frame runs the same fixed program — input, rAF callbacks, style, layout, paint, commit, composite — kicked off by a VSync-driven BeginFrame signal, and knowing that order is the difference between guessing and predicting.

**Tier:** 7/10 - Frame Conductor | **Lesson handle:** `raf-frame-lifecycle`

## Intuition

Think of an orchestra with a conductor who raises the baton exactly 60 times per second, no matter what. When the baton drops, the orchestra plays one bar — a *frame* — and the bar has movements in a fixed order: first the percussion (input handlers), then the strings (your `requestAnimationFrame` callbacks), then the woodwinds (style recalc), the brass (layout), and finally the finale (paint and commit). The order never changes. The conductor never waits for a straggler.

If a musician is still fumbling with sheet music when the baton drops — say your JavaScript is still running from the previous bar — the conductor simply doesn't cue that orchestra section this time. The bar is skipped. The audience hears a stutter. Crucially, the conductor does not speed up afterward to "catch up"; the skipped bar is just gone.

And here is the twist most people miss: there are actually *two* conductors. The main-thread conductor runs the full program above. A second conductor — the compositor thread — has a much smaller ensemble that can keep playing (scrolling, running a `transform` animation) even while the main orchestra has collapsed into chaos. That's why a page can scroll smoothly while its main thread is frozen solid.

This lesson is about the sheet music: the exact per-frame order, who cues it, and what really happens when a bar gets dropped.

## What's actually happening

### VSync and BeginFrame: who starts a frame

Your display refreshes at a fixed cadence — commonly 60 Hz, increasingly 90/120 Hz on modern devices. Each refresh, the display hardware emits a *vertical synchronization* (VSync) signal: "I'm about to draw a new image; if you have one ready, hand it over."

Chromium doesn't let every thread react to VSync directly. Instead, a frame scheduler turns the VSync cadence into **BeginFrame** messages. The GPU/display side of the browser observes VSync, and the compositor thread's scheduler decides, each interval, whether to issue a BeginFrame — and to whom. If nothing on the page changed (no dirty state, no running animation, no pending input), no BeginFrame is sent and the pipeline stays idle. This is why a static page costs essentially zero rendering work: frames are produced *on demand*, not on a free-running loop.

When something *has* changed — JavaScript touched the DOM, an input arrived, an animation is active — the compositor's scheduler sends a BeginMainFrame to the main thread. That message is what starts the main-thread rendering steps. Two consequences fall out of this design:

1. **The main thread does not own the clock.** It renders when the compositor scheduler asks it to. If the main thread is busy running a long task, the BeginMainFrame just sits in the queue, and the compositor may produce frames without it (more on that below).
2. **Rendering is batched.** You can mutate the DOM a thousand times inside one task; none of it renders until the next BeginMainFrame runs the pipeline once over the final state. The browser never renders "mid-task" — JavaScript's run-to-completion semantics guarantee the pipeline only ever sees the DOM between tasks.

### The main-thread frame: the fixed order

When BeginMainFrame arrives and the main thread is free, it runs what the HTML spec calls "update the rendering" — a fixed sequence. The order below is the one that matters for prediction (simplified to the steps you can observe and reason about):

1. **Input event handlers.** Queued input that must run on the main thread is dispatched first — `mousemove`, `touchmove`, `pointermove` and friends are *aligned to the frame*: instead of firing at the device's raw rate (which can be 240 Hz on a gaming mouse), Chromium coalesces them and delivers them once per frame, right before rAF. This is deliberate: handling input more often than you can render it is wasted work.
2. **`requestAnimationFrame` callbacks.** Every callback registered *before* this frame started runs now, all in one batch, each receiving the same timestamp (the frame's start time, a `DOMHighResTimeStamp` on the document's timeline). This is *the* JavaScript hook that is guaranteed to run once per rendered frame, after input and before style/layout. Note the registration rule: a rAF callback registered *during* this batch (e.g., a callback re-registering itself — the standard animation loop) runs on the *next* frame, not this one. That's what makes `function loop(t) { ...; requestAnimationFrame(loop); }` tick exactly once per frame instead of spinning.
3. **Per-frame housekeeping the spec interleaves here** — running CSS animation/transition events, evaluating media queries, `ResizeObserver` and `IntersectionObserver` delivery (ResizeObserver actually runs after layout, in a loop, since resizing observed elements can require re-layout).
4. **Style recalculation** — computed styles for everything invalidated since the last frame (Lesson 3's machinery).
5. **Layout** — geometry for dirty subtrees, producing the fragment tree (Lesson 4).
6. **Paint** — display lists for anything repainted (Lesson 5).
7. **Commit** — the main thread hands the compositor thread a snapshot of the paint output and property trees, and *at this point the main thread is done with the frame*. It can go run other tasks while the compositor carries on.

After commit, off the main thread: layerization/rasterization work proceeds (Lesson 6), the compositor **activates** the new tree, draws quads, and **submits** the frame toward the GPU process, which displays it at a subsequent VSync.

One more spec-accurate detail worth knowing: `requestIdleCallback` runs *after* the rendering steps, only if time remains in the frame budget — it's the "if the orchestra finished the bar early, the triangle player may improvise" hook.

```mermaid
sequenceDiagram
    participant D as Display (VSync)
    participant C as Compositor thread
    participant M as Main thread
    participant G as GPU process
    D->>C: VSync tick
    C->>M: BeginMainFrame (only if something is dirty)
    Note over M: Input handlers (frame-aligned)
    Note over M: rAF callbacks (one batch, shared timestamp)
    Note over M: Style recalc
    Note over M: Layout (+ ResizeObserver loop)
    Note over M: Paint (display lists)
    M->>C: Commit (paint output + property trees)
    Note over M: Main thread free — runs other tasks
    Note over C: Raster tiles, activate tree, draw quads
    C->>G: Submit CompositorFrame
    D->>G: next VSync
    G->>D: Frame on screen
```

**One frame is a relay race with a fixed baton order — VSync starts it, the main thread runs its fixed program only up to commit, and the compositor and GPU finish the frame without it.**

### The rAF timestamp and why you should use it

Every rAF callback in a batch receives the same timestamp — the current frame's start time — *not* the moment your particular callback happened to run. If three callbacks run in one frame, all three see an identical value. Animations should advance based on this timestamp (or the delta between successive timestamps), never on `Date.now()` sampled inside the callback and never by assuming a fixed per-frame step. Two reasons:

- **Refresh rates vary.** An animation that moves "2px per rAF call" runs twice as fast on a 120 Hz display as on a 60 Hz one. Timestamp-delta math (`px per millisecond × elapsed ms`) is rate-independent.
- **Frames drop.** When a frame is skipped, the next timestamp delta is simply larger, and timestamp-based math jumps the animation forward the correct amount. Per-call stepping would instead make the animation run *slower* under jank, compounding the visual damage.

### What actually happens when a frame drops

"Dropping a frame" is not one thing. Untangle it into the cases:

**Case 1: The main thread is busy with a long task.** The BeginMainFrame can't be serviced — the rendering steps never run this interval. But the compositor thread is a separate thread with its own copy of the committed layer tree and property trees. It can still:
- scroll the page (compositor-driven scrolling hit-tests and moves layers without the main thread),
- advance compositor-driven animations (`transform`/`opacity` animations that were promoted off-main-thread),
- raster and submit a new frame from the *last committed state*.

So the user sees smooth scrolling over *stale content*. This is the checkerboarding scenario from Lesson 6: scroll far enough into unrastered territory and the compositor shows blank tiles rather than stalling. The key mental model: **a "dropped main-thread frame" and a "dropped screen frame" are different events.** The screen can keep updating at full rate courtesy of the compositor while the main thread misses many consecutive BeginMainFrames.

**Case 2: The rendering steps themselves blow the budget.** rAF callbacks + style + layout + paint took longer than the frame interval. The commit lands late; the compositor can't submit in time for the next VSync; the display re-shows the previous frame. Your rAF-driven animation visibly stutters, because *this* frame's new positions arrived a tick late. On the next frame, the timestamp delta is ~2× the normal interval, and correctly written timestamp math skips the animation ahead.

**Case 3: Raster or GPU is the bottleneck.** Main thread committed on time, but rasterizing huge or numerous tiles (or GPU contention) delays the submitted frame. Same visible result — a repeated frame — but DevTools attributes it to raster/GPU, not scripting. The fix lives in Lessons 5-6 territory (layer count, layer size, paint complexity), not in your JavaScript.

**What never happens:** the browser does not queue up missed frames and play them back faster, and it does not run your rAF callback twice to compensate. A missed frame is simply absent. One rAF callback per rendered frame, period. If rendering runs at 30 fps because every frame takes ~2 intervals, rAF fires 30 times per second — which is exactly why rAF is also the honest way to *measure* your achieved frame rate.

There's also a scheduling subtlety Chromium applies under sustained overload: if the main thread consistently can't finish within one interval, the scheduler may deliberately settle into a stable lower cadence (e.g., a consistent half rate) rather than oscillating between fast and slow frames — a steady 30 fps reads as smoother to humans than an erratic 45. Don't rely on the specific policy; do internalize the principle that *consistency is a scheduling goal*, not just throughput.

```mermaid
stateDiagram-v2
    [*] --> Idle: nothing dirty — no BeginFrame issued
    Idle --> MainFrame: state dirtied → BeginMainFrame
    MainFrame --> Committed: rendering steps fit the budget
    MainFrame --> MainBlocked: long task holds the main thread
    MainBlocked --> CompositorOnly: compositor scrolls / animates last committed state
    CompositorOnly --> MainFrame: main thread frees up, services BeginMainFrame
    Committed --> Submitted: raster + draw fit the budget
    Committed --> RepeatedFrame: raster/GPU late → previous frame shown again
    Submitted --> Idle: nothing further dirty
    Submitted --> MainFrame: animation/input keeps state dirty
    RepeatedFrame --> Submitted: catches up next VSync
```

**A frame "drops" in three distinct places — main thread blocked, rendering steps over budget, or raster/GPU late — and only the first still lets the compositor keep the screen moving.**

### rAF vs. the other timing hooks

Getting the frame lifecycle right means knowing what is and isn't frame-aligned:

| Hook | When it runs | Frame-aligned? | Use for |
|---|---|---|---|
| `requestAnimationFrame` | Before style/layout, once per rendered frame | Yes — *before* rendering | Visual updates, DOM writes for animation |
| `setTimeout(fn, 0)` / `setInterval(fn, 16)` | Task queue, whenever the loop gets to it | No — drifts against VSync | Non-visual scheduling only |
| Microtasks (`Promise.then`, `queueMicrotask`) | End of the current task/callback, before rendering | No — can run many times per frame | Ordering logic, never animation pacing |
| `requestIdleCallback` | After rendering, only in leftover frame time | Yes — *after* rendering | Deferrable, non-urgent work |
| `MessageChannel` post | Task queue, typically before the next frame | No | "Run ASAP after this task" without the 4ms timer clamp |
| `requestPostAnimationFrame` | — | — | Doesn't exist as a standard; the common polyfill is rAF + `MessageChannel` task, landing right after rendering |

The classic pre-rAF mistake — `setInterval(step, 16)` for animation — fails because a 16 ms timer and a 16.7 ms VSync interval beat against each other: some intervals fire twice between frames (wasted work, second write clobbers the first), some fire zero times (visible stutter). rAF exists precisely to eliminate that phase drift: the browser calls you exactly once, at exactly the right point in exactly the frames it will actually render. A bonus: rAF callbacks don't run at all for backgrounded tabs or offscreen iframes in most browsers, so animation work stops when nobody can see it — timers keep burning CPU (albeit throttled).

### Where your code sits in the frame changes what it can do

The same DOM read costs wildly different amounts depending on *when* in the frame it executes:

- **Inside a rAF callback, before you've written anything:** style and layout from the previous frame are still clean. Reading `offsetHeight` here is cheap — the value is cached.
- **Inside the same rAF callback, after you've mutated styles:** the same read now forces a synchronous style + layout pass mid-frame (Lesson 9's forced synchronous layout). Same API call, ~1000× cost difference in bad cases — qualitative claim, but the mechanism is exactly this.
- **In a `scroll` or `resize` event handler:** you're in the input phase, before rAF. Writes here are fine (they'll be picked up by this frame's style/layout), but note that scroll handlers run per-frame anyway in modern Chromium — wrapping their body in an extra rAF mostly adds a frame of latency rather than saving work.
- **In a microtask or `setTimeout` between frames:** any layout-triggering read pays for a synchronous pipeline flush if state is dirty, and none of your writes render until the next BeginMainFrame regardless. There is no rendering advantage to doing DOM writes "early" — the pipeline runs once per frame over the final state either way.

This is the practical payoff of the lifecycle model: **reads belong at the top of the frame (start of rAF, before writes); writes belong after all reads.** Lesson 9 weaponizes this into the full read/write-batching discipline; here you just need to see *why* the frame's internal order makes it true.

> **Common misconception:** "requestAnimationFrame runs *after* the browser paints a frame." It's the opposite — rAF callbacks run at the *start* of the rendering steps, before style, layout, and paint. That's the entire point: they're your last chance to set up the visual state that *this* frame will render. Code that needs to run *after* rendering (e.g., measuring what the user actually saw, marking presentation time) needs rAF followed by a posted task — or, where available, `element.requestPaintTime`-style APIs and the event timing / long animation frame APIs, not a bare rAF.

### The double-buffered pipeline: latency vs. throughput

Notice that the full journey — input arrives → BeginMainFrame → rendering steps → commit → raster → activate → submit → display at next VSync — spans *more than one* VSync interval even when nothing is slow. Chromium pipelines the stages: while the compositor rasters and draws frame N, the main thread can already be running frame N+1's rendering steps. Throughput stays at the full refresh rate, but the latency from "you touched the DOM" to "photons" is typically one to two frame intervals at best. Two things follow:

- Input-to-photon latency has a floor you cannot script your way under. Frameworks that promise "instant" feedback are still bound by this pipeline depth.
- When you measure with `performance.now()` inside a rAF callback, you're timestamping the *start of rendering*, not display time. The frame you're computing won't be visible until at least the next VSync. For real presentation timing, the Long Animation Frames API (`PerformanceLongAnimationFrameTiming`) and the event timing API expose the browser's own accounting — use those rather than hand-rolled rAF math when precision matters (Lesson 10 leans on this for INP).

## The workflow (copy this)

The Frame Conductor's routine: for any per-frame work you write or debug, place it deliberately in the lifecycle and verify with the profiler.

1. **Classify the work.** Is it (a) a visual update that must land this frame, (b) a measurement of current layout, or (c) deferrable non-visual work? → (a) goes in rAF, (b) goes at the *top* of rAF before any writes, (c) goes in `requestIdleCallback` or a posted task.
2. **Write the canonical loop.** Self-re-registering rAF, timestamp-delta driven:
   ```js
   let prev;
   function frame(t) {
     const dt = prev === undefined ? 0 : t - prev; // ms since last rendered frame
     prev = t;
     advanceAnimation(dt);   // reads first, then writes
     if (!done) requestAnimationFrame(frame);
   }
   requestAnimationFrame(frame);
   ```
   Stop re-registering when the animation ends — an idle rAF loop keeps BeginFrames flowing and burns battery even when it changes nothing.
3. **Order within the callback: read, then write.** All layout reads before the first style write. If a library forces interleaving, split reads into this frame and writes into a second rAF (accepting one frame of latency) — Lesson 9 refines this.
4. **Record a Performance trace of the interaction.** In Chrome DevTools Performance panel, find your frames. Check: does `Animation Frame Fired` (your rAF) sit at the start of each frame's rendering work, followed by Recalculate Style → Layout → Paint → Commit in that order?
5. **Read the frame track.** Solid frames at the refresh cadence = healthy. Dropped/partial frames: click one and attribute it — long yellow (scripting) before the rendering steps is Case 1/2; long purple/green (rendering/painting) is Case 2; raster tasks dominating the compositor track is Case 3.
6. **Confirm frame-drop behavior is graceful.** Artificially inject a long task (e.g., a `while` loop of ~100 ms triggered by a button) mid-animation. Timestamp-based animation should visibly *jump ahead* after the stall, not slow down. If it slows down, you have per-call stepping hidden somewhere.
7. **Check the idle state.** With the animation finished and the page untouched, the Performance trace should show *no* recurring rAF or rendering work. If frames keep being produced, something is still dirtying state or an rAF loop never stopped.

## Produce the artifact

Build a **frame-lifecycle observatory**: a single HTML file that makes the invisible frame order visible, plus an annotated trace proving you can read it.

1. Create `frame-observatory.html` containing:
   - A 300×300 box animated with a rAF loop that advances `transform: translateX(...)` by timestamp delta.
   - Instrumentation that, for one frame per second, logs the intra-frame order by timestamping each hook: a `pointermove` listener, the rAF callback, a `queueMicrotask` inside rAF, a `ResizeObserver` on the box, and a `requestIdleCallback`. Log `performance.now()` at each and print the sorted sequence to the page.
   - A "Jank" button that runs a busy-wait of roughly 200 ms.
   - A readout of achieved fps computed from rAF timestamp deltas over a rolling second.
2. Predict, in a comment block at the top of the file, the exact order the five hooks will fire within a frame — *before* running it. Then run it and correct the comment against reality, keeping both prediction and observation.
3. Record a DevTools Performance trace covering: 2 s of smooth animation → one Jank press → 2 s of recovery → animation stopped → 2 s idle.
4. Produce `frame-observatory-notes.md` with three annotated screenshots from the trace:
   - one healthy frame expanded, with Input → Animation Frame Fired → Recalculate Style → Layout → Paint → Commit labeled in order;
   - the janked region, labeled with which case (1/2/3) it is and what the compositor was doing meanwhile (scroll the page during the jank to prove compositor liveness);
   - the idle region, demonstrating zero rendering work after the loop stopped.

The artifact proves the rung when a reader of your notes can reconstruct the per-frame order and the three drop cases without opening this lesson.

## Pitfalls

- **Animating from timers.** `setTimeout`/`setInterval` drift against VSync, double-fire or zero-fire between frames, and keep running in background tabs. Anything visual belongs in rAF.
- **Stepping per call instead of per elapsed time.** `x += 2` each rAF is refresh-rate-dependent and slows down under jank. Always advance by timestamp delta.
- **Assuming rAF runs after paint.** It runs *before* the rendering steps. Post-render work needs rAF + a posted task, or the long-animation-frame/event-timing APIs.
- **The immortal rAF loop.** A loop that re-registers unconditionally keeps the frame pipeline warm forever — measurable battery and CPU cost for zero visual change. Gate re-registration on "still animating."
- **Wrapping scroll handlers in rAF by reflex.** Modern scroll/`pointermove` delivery is already frame-aligned; the extra rAF usually just adds a frame of latency. Profile before "optimizing."
- **Multiple independent rAF loops.** Five components each running their own loop still share one frame — fine functionally, but each callback batch runs sequentially and their combined time is what has to fit the budget. Under pressure, consolidate into one scheduler.
- **Reading layout after writing styles inside the same callback.** Forces a synchronous mid-frame pipeline flush. Reads first, writes second — always.
- **Treating a smooth-scrolling page as a healthy page.** Compositor liveness (Case 1) masks a blocked main thread; clicks and keystrokes are still dead. Verify main-thread responsiveness separately.
- **Measuring "display time" with `performance.now()` in rAF.** You're measuring render-start; presentation is at least a VSync later. Use the purpose-built timing APIs for anything user-facing.

## Terms used

- **VSync** — the display's fixed-cadence refresh signal; the heartbeat frames are timed against.
- **BeginFrame / BeginMainFrame** — Chromium scheduler messages that authorize the compositor (and, when needed, the main thread) to produce a frame; issued only when something is dirty.
- **Rendering steps ("update the rendering")** — the HTML-spec-defined fixed sequence the main thread runs per frame: input, rAF, style, layout, paint, then commit.
- **Frame-aligned input** — coalescing continuous events (`mousemove`, `scroll`, etc.) so they're delivered once per frame, just before rAF.
- **rAF timestamp** — the shared `DOMHighResTimeStamp` passed to every callback in a frame's rAF batch; the frame's start time, the correct basis for animation math.
- **Commit** — the main thread handing its paint output and property trees to the compositor thread; the end of the main thread's involvement in a frame.
- **Activation / submission** — compositor-side steps where the newly committed tree becomes the drawn tree and the resulting frame is sent to the GPU process.
- **Dropped frame** — a VSync interval for which no new frame reaches the display; the previous image is shown again. Distinct from a missed *main-thread* frame, which the compositor can paper over.
- **`requestIdleCallback`** — a hook that runs after rendering, only in leftover frame time, for deferrable work.
- **Pipelining** — overlapping stages of consecutive frames across threads; buys throughput at the cost of one-plus frames of input latency.

## Going deeper

- **"Inside look at modern web browser, part 4"** (Mariko Kosaka, Chrome developers blog) — the canonical illustrated walkthrough of input, compositing, and why the compositor thread keeps scrolling alive.
- **HTML Living Standard, "Update the rendering"** (WHATWG, Event loops section) — the normative ordering of the per-frame steps, including exactly where rAF, ResizeObserver, and IntersectionObserver sit.
- **Chromium RenderingNG architecture docs** (chromium.org, "RenderingNG" and "Life of a frame"-style deep dives by Chris Harrelson et al.) — the real names and thread boundaries: BeginFrame, commit, activation, submission.
- **web.dev, "Rendering performance"** (Paul Lewis's pixel-pipeline material) — the applied frame-budget framing this whole guide builds on.
- **Jake Archibald, "In the loop"** (JSConf.Asia 2018 talk) — the best visual explanation ever given of tasks, microtasks, and where rAF fits in the event loop; directly covers the rAF-before-render ordering.
- **Chrome DevTools Performance panel docs** (developer.chrome.com) — how to read the frames track and attribute dropped frames, plus the Long Animation Frames API for production-grade frame accounting.

## Check yourself

1. In what order do these run within a single frame: style recalc, rAF callbacks, layout, input handlers, paint, commit?
2. Why does every rAF callback in a frame receive the same timestamp, and why must animations advance by timestamp delta rather than by a fixed step per call?
3. The main thread is stuck in a 500 ms task. What can the user still do smoothly, why, and what will they see if they do a lot of it?
4. Your animation stutters, then visibly *slows down* rather than jumping ahead after each stutter. What coding mistake does that symptom pinpoint?
5. Why does a completely static page consume almost no rendering resources, mechanically — what message is never sent?

<details><summary>Answers</summary>

1. Input handlers → rAF callbacks → style recalc → layout (with ResizeObserver delivery looped after it) → paint → commit. rAF is *before* rendering, not after; commit ends the main thread's part.
2. The timestamp is the frame's start time on the document timeline, shared by the whole batch so all animations in a frame compute against one coherent moment. Delta-based math makes motion independent of refresh rate (60 vs 120 Hz) and self-correcting across dropped frames — a missed frame just produces a larger delta and the animation jumps to where it should be.
3. Scrolling (and any compositor-driven `transform`/`opacity` animations) stays smooth, because the compositor thread owns a committed copy of the layer/property trees and can draw without the main thread. Scroll far enough and they'll hit checkerboarding/blank tiles where nothing was rastered; clicks and typing stay dead until the task finishes.
4. Per-call stepping — advancing a fixed amount per rAF invocation instead of by elapsed time. Under jank, fewer callbacks run per second, so fixed-step animation covers less distance per second and decelerates.
5. BeginFrame (and hence BeginMainFrame) is only issued when something is dirty — pending input, a running animation, or invalidated state. With nothing dirty, the scheduler sends nothing, and no pipeline stage runs. Frames are produced on demand, not on a free-running loop.

</details>

## TL;DR

- The display's VSync drives a scheduler that issues **BeginFrame** messages — frames are produced on demand, only when state is dirty; a static page renders nothing.
- The main-thread frame runs a fixed program: **input → rAF → style → layout → paint → commit** — and after commit the main thread is done; compositor and GPU finish the frame.
- Continuous input (`mousemove`, `scroll`) is **coalesced to once per frame**, delivered just before rAF.
- All rAF callbacks in a frame share **one timestamp** (frame start); animate by timestamp *delta* so motion survives refresh-rate differences and dropped frames.
- rAF runs **before** rendering, not after — it's your last write window for the frame being produced.
- A frame can drop in three places: main thread blocked (compositor still scrolls/animates over stale content), rendering steps over budget, or raster/GPU late — DevTools attributes each differently.
- Missed frames are **gone**, never replayed; rAF fires once per *rendered* frame, making it an honest fps probe.
- Reads at the top of the rAF callback are cheap; reads after writes force a mid-frame layout flush.
- The pipeline is multi-frame deep: input-to-photon latency is 1-2+ VSync intervals even when everything is fast; `performance.now()` in rAF measures render-start, not display.
- Stop rAF loops when animation ends — an idle loop keeps the whole frame pipeline running for nothing.
