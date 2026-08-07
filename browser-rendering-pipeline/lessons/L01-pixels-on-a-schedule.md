# Pixels on a Schedule
> Every frame the browser shows you is the output of a fixed pipeline racing a hard deadline — and jank is nothing more mysterious than that pipeline missing its train.

**Tier:** 1/10 - Frame Watcher | **Lesson handle:** `pixels-on-a-schedule`

## Intuition

Picture a small animation studio that ships one finished movie frame at a time, on a conveyor belt that never stops.

The belt moves at a fixed speed — a new slot passes the delivery window at a steady rhythm, whether the studio is ready or not. Inside the studio, the work is an assembly line: a writer decides what changed in the scene, a stylist decides how everything should look, a surveyor measures where every prop and actor goes, a painter records the brushstrokes, and finally a print shop turns the instructions into an actual picture and slides it into the next open slot on the belt.

Two things about this studio explain almost everything you'll learn in this guide:

1. **The belt does not wait.** If the studio misses a slot, the belt shows the *previous* frame again. The audience sees a stutter — the same image held for two beats instead of one.
2. **Most of the studio is one person.** The writer, stylist, surveyor, and painter are all the same overworked employee — the browser's **main thread**. If that employee is busy doing something else (running your JavaScript, say), nobody is preparing the next frame, no matter how idle everyone else is.

There is one saving grace: the print shop is a *different* employee. Once the painter's instructions are handed over, the print shop can keep re-printing shifted or scaled versions of what it already has — which is why, as you'll see, scrolling can stay smooth even while the main employee is buried.

That is the whole mental model of this lesson: a fixed-rhythm belt, an assembly line, one overloaded worker, and a semi-independent print shop. The next nine lessons zoom into each station. This one makes sure you can see the whole factory floor.

## What's actually happening

### The pipeline, end to end

When the browser turns your HTML, CSS, and JavaScript into pixels, the work flows through a sequence of stages. Chrome's rendering team (in the RenderingNG documentation) describes the full pipeline in these terms, and the shape is essentially the same in every modern engine:

```mermaid
flowchart TD
    A[Bytes over the network<br/>HTML, CSS, JS] --> B[Parse<br/>build DOM + CSSOM]
    B --> C[Style<br/>compute each element's final styles]
    C --> D[Layout<br/>compute size and position of every box]
    D --> E[Paint<br/>record drawing commands into display lists]
    E --> F[Layerize + Commit<br/>decide compositing layers, hand off a snapshot]
    F --> G[Raster<br/>turn drawing commands into pixel tiles]
    G --> H[Composite + Display<br/>GPU assembles tiles into the frame on screen]

    style B fill:#4a6fa5,color:#fff
    style C fill:#4a6fa5,color:#fff
    style D fill:#4a6fa5,color:#fff
    style E fill:#4a6fa5,color:#fff
    style F fill:#7a5aa5,color:#fff
    style G fill:#5a8a5a,color:#fff
    style H fill:#5a8a5a,color:#fff
```

**The blue stages run on the main thread; commit hands off to the compositor side (purple/green), which can keep working even when the main thread is busy.**

Read the stages once, slowly, because every later lesson hangs off this list:

- **Parse.** Incoming HTML bytes are tokenized and built into the **DOM** — the tree of elements. CSS is parsed into the **CSSOM** — the tree of style rules. (Lesson 2 covers this, including the preload scanner and why scripts block.)
- **Style.** For every element, the engine matches selectors and resolves the cascade to produce a **computed style** — the final, concrete value of every CSS property for that element. (Lesson 3.)
- **Layout.** Given the computed styles, the engine calculates geometry: how big each box is and where it sits. Change one element's width and the consequences can ripple through everything below it. (Lesson 4.)
- **Paint.** The engine does *not* directly color pixels here. It records a list of drawing commands — "fill this rectangle with this color, draw this text run at this position" — into a **display list**, in correct visual stacking order. (Lesson 5.)
- **Layerize and commit.** The engine decides which pieces of content get their own **compositing layer** (content that can move independently, like a `transform`-animated element or the scrolling document), then **commits** — hands a snapshot of all this data across to the compositor. (Lessons 5 and 6.)
- **Raster.** The recorded drawing commands are executed to produce actual pixels, in tiles, typically with GPU help. (Lesson 6.)
- **Composite and display.** The GPU process assembles the rastered tiles — positioned, scaled, blended — into the final frame and hands it to the operating system for display. (Lesson 6.)

Two structural facts matter even at this altitude.

**First: the pipeline runs in order, and each stage consumes the previous stage's output.** Style needs the DOM and CSSOM. Layout needs computed styles. Paint needs geometry. You cannot paint a box you haven't measured; you cannot measure a box whose styles you haven't resolved. This ordering is why, in later lessons, "which stage does my change dirty?" becomes the single most useful performance question you can ask: a change that invalidates layout necessarily re-runs everything *after* layout too, while a change that only affects compositing skips nearly the whole line.

**Second: the pipeline is incremental, not from-scratch.** After the first render, the browser doesn't rebuild the world every frame. It tracks what changed — which elements have dirty style, dirty layout, dirty paint — and re-runs only the necessary stages over only the affected parts. A frame where nothing changed does close to zero work. A frame where one element's `opacity` changed can skip straight to compositing. A frame where you inserted 500 DOM nodes re-runs a lot of everything. The pipeline is a machine for *reacting to change*, and the cost of a frame is roughly the cost of the changes you fed it.

### The metronome: VSync and the frame budget

Your display refreshes at a fixed rate. The most common rate is **60 Hz** — sixty refreshes per second — though 90 Hz, 120 Hz, and higher displays are increasingly common, especially on phones. At 60 Hz, a new frame is displayed every **1/60th of a second ≈ 16.7 milliseconds**. At 120 Hz, every ~8.3 ms.

The display's refresh signal — historically called **VSync** (vertical synchronization) — is the conveyor belt from the intuition section. It fires on schedule regardless of what the browser is doing. The browser aligns its rendering work to this signal: when a VSync tick arrives and something on the page needs updating, the browser begins producing a frame, aiming to finish before the next tick.

That gap between ticks is the **frame budget**. At 60 Hz you have roughly 16.7 ms to run any pending JavaScript, recalc styles, do layout, paint, commit, raster, and composite. In practice the browser itself needs a slice of that time for its own coordination work, so the usable budget for *your* code plus rendering is meaningfully less than the full interval — a common working assumption is that you should aim to keep your per-frame work near 10 ms or under at 60 Hz, leaving headroom. Treat the exact number as a target zone, not a law; the law is only this: **all the work for a frame must fit between two ticks.**

Here is the crucial asymmetry, and it's the reason "slightly too slow" feels much worse than it sounds:

**Frames are not delivered late — they are delivered at the next tick.** The display doesn't slow down to accommodate a frame that took 20 ms. If your frame isn't ready at tick N, the display shows the old frame again at tick N, and your new frame appears at tick N+1. A frame that took 17 ms costs exactly as much perceived stutter as a frame that took 33 ms: one full missed interval. Rendering deadlines are cliff-edged, not gradual.

```mermaid
sequenceDiagram
    participant V as VSync (every ~16.7 ms)
    participant M as Main thread
    participant D as Display

    V->>M: tick 1 — begin frame A
    M->>M: JS + style + layout + paint (12 ms) ✓
    M->>D: frame A ready
    V->>D: tick 2 — show frame A
    V->>M: tick 2 — begin frame B
    M->>M: JS + style + layout + paint (24 ms) ✗ overruns
    V->>D: tick 3 — nothing new: show frame A AGAIN
    M->>D: frame B finally ready
    V->>D: tick 4 — show frame B
    Note over D: Frame A displayed twice = visible stutter
```

**A frame that overruns the budget isn't shown late — the old frame repeats, and that repeat is what the user perceives as jank.**

This is the precise definition worth internalizing: **jank is a missed frame deadline.** Not "the page is slow" in some vague sense — a specific, countable event where the pipeline failed to deliver a new frame in time and the display repeated the previous one. During an animation or a scroll, even a handful of repeated frames is visible as a hitch, because human vision is extremely good at detecting rhythm breaks in motion. A page can be "fast" by every loading metric and still jank horribly during scroll; a page can load slowly and then animate like silk. Loading performance and rendering performance are different disciplines. This guide is about the second one.

### The main thread: one worker, many jobs

Now the uncomfortable part. In each renderer process, the stages Parse, Style, Layout, and Paint all run on a single thread — the **main thread** — and that same thread is also where your JavaScript runs, where DOM events are dispatched, where `setTimeout` callbacks fire, and where garbage collection pauses land.

The main thread processes work as a queue of tasks, one at a time, to completion. There is no preemption: once a task starts, it runs until it finishes. If a click handler takes 300 ms, then for those 300 ms *nothing else happens on that thread* — no style recalc, no layout, no paint, no other event handlers. The rendering pipeline's front half is simply parked behind your task in the queue.

This has two headline consequences:

**1. Long JavaScript tasks starve rendering.** The browser typically gets the chance to produce a frame *between* tasks, not during them. A 300 ms task at 60 Hz means roughly 18 consecutive frame opportunities where the pipeline couldn't even start. The screen freezes — not because rendering is slow, but because rendering never got a turn.

**2. Rendering work starves input.** It cuts the other way too: if style + layout + paint for your enormous DOM takes 80 ms per frame, then user input events queue up behind that rendering work. The user taps; nothing happens for a beat; the tap handler finally runs. This delay — input waiting for the main thread to free up — is exactly what the **INP** metric (Interaction to Next Paint) measures, and Lesson 10 will decompose it stage by stage. For now, just register that responsiveness and rendering share one thread, so they compete.

A useful discipline follows directly: think of every piece of main-thread work — your code *and* the browser's — as spending from one shared per-frame budget. The question is never "is my function fast?" in isolation; it's "does the sum of everything the main thread must do this frame fit under the deadline?"

> **Common misconception:** "The browser renders the page continuously, like a game engine redrawing every frame." It does not. The browser is lazy and event-driven: if nothing changed, no pipeline stages run and no new frame is produced — the display just keeps showing the last composited result. The pipeline wakes up only when something is dirty (a style changed, the DOM mutated, the user scrolled, an animation ticked). This is why an idle page costs ~0% CPU, and it's also why the *shape of your changes* — not the size of your page — determines your frame cost. A huge static page is cheap; a tiny page mutating layout every frame is expensive.

### The escape hatch: the compositor thread

If everything lived on the main thread, a busy main thread would freeze the entire page — scrolling included. It doesn't, because of the pipeline's most important architectural split.

At the **commit** step, the main thread hands a snapshot of its output — the layer structure, the display lists, the geometry — to the **compositor thread**, a separate thread in the renderer process. From that point on, raster and compositing proceed off the main thread. Chrome's "Inside look at modern web browser" series and the RenderingNG docs describe this division in detail; the practical upshot is:

**The compositor thread can produce new frames from the data it already has, without asking the main thread for anything.**

What can it do alone? Anything that amounts to rearranging already-rastered content: scrolling (shift the page layer up), and animations of properties like `transform` and `opacity` that have been promoted to run on the compositor. When you scroll, the compositor handles the scroll input, offsets the layers, has tiles rastered as needed, and submits a new frame — even if the main thread is mid-way through a 500 ms JavaScript task. This is why scrolling on a busy page often stays smooth while clicking on the same page feels dead: scroll is served by the compositor; the click needs the main thread.

What can't it do alone? Anything requiring new style, layout, or paint. If your scroll handler runs JavaScript that changes the DOM, or if the animation touches a property like `width` that changes geometry, the main thread must get involved — and now the animation is hostage to the main thread's availability again. The full rules for what lands where are Lessons 6 and 8; the two-worker picture is what matters now.

One more piece of the puzzle at this altitude: the browser is **multi-process**. In Chrome's architecture there is a browser process (UI, navigation, coordination), typically one renderer process per site (where everything in this lesson happens — main thread and compositor thread both live inside the renderer), and a GPU process that does the final assembly of frames and talks to the actual graphics hardware. You don't need the process diagram memorized yet; you need to know that "the main thread" means *the renderer's* main thread, and that after commit, work flows through threads and processes that your JavaScript cannot block.

### Putting it together: what a frame is

So a "frame," properly understood, is not a picture — it's a *deadline met*. On each VSync tick where something needs to change, the browser runs whatever pipeline stages the pending changes require, on whichever threads own those stages, and tries to have a composited result ready for the display before the next tick. When that succeeds sixty times a second, motion looks continuous. When it fails, the previous frame repeats, and the user's eye catches the skip.

Every performance technique you will learn in this guide is a way of tilting that race:

- Do less work per frame (invalidate less — Lessons 3, 4, 8).
- Do the work on a cheaper stage (composite instead of layout — Lessons 8, 9).
- Do the work on a different thread (compositor-driven animation — Lessons 6, 9).
- Don't let unrelated work eat the budget (break up long tasks — Lessons 7, 10).

That's the whole game. The rest is mechanism.

## The workflow (copy this)

Your job at this rung is to *see frames* — to stop experiencing a page as "smooth" or "laggy" and start experiencing it as a stream of met and missed deadlines. Chrome DevTools is the instrument. The workflow:

1. **Open DevTools → Performance panel** on any page with motion (an animation, an infinite scroll feed, a canvas game).
2. **Record ~5 seconds of interaction.** Start recording, scroll and interact naturally, stop.
3. **Find the frames track** near the top of the recording. Each block is one frame. Healthy frames are short and uniform; dropped or long frames are flagged (Chrome shades/marks them distinctly — hover to see each frame's duration).
4. **Pick one long frame and read it top-down.** Click it, then look at the main-thread flame chart underneath for the same time range. Ask, in order:
   - What task was running? (Yellow blocks = scripting; purple = style/layout; green = paint/raster in the summary coloring.)
   - Did a single JS task overrun the budget by itself?
   - Or did rendering work (style/layout/paint) blow the budget after the JS finished?
5. **Classify the miss.** Every janky frame is one of three stories:
   - **Starved:** a long task (usually JS) held the main thread so the pipeline never started.
   - **Overweight:** the pipeline started but the rendering stages themselves were too expensive.
   - **Both:** moderate JS plus moderate rendering that only jointly exceed the budget.
6. **Cross-check with the frame rate.** Open the Rendering panel (DevTools ⋮ menu → More tools → Rendering) and enable the **Frame Rendering Stats** overlay to watch frame throughput live while you interact — a real-time view of deadlines being met or missed.
7. **Say the sentence.** For each bad frame, you should be able to say: "This frame missed its deadline because ___ took ___ ms on the main thread, which left no room for ___." If you can't fill in the blanks, keep reading the flame chart until you can.

You are not fixing anything yet. Rung 1 is diagnosis vocabulary: frame, budget, deadline, starved vs. overweight. The fixes come when you know the stages well enough to know which one to blame — that's the rest of the ladder.

## Produce the artifact

Build a one-file jank demonstrator and produce an annotated trace from it. This proves you can both *cause* and *read* a missed deadline.

**Step 1 — Build `jank-lab.html`.** One HTML file, three parts:

- A box animated with CSS `transform` (e.g., `@keyframes` sliding it left-right on `transform: translateX(...)`). This is your control: an animation the compositor can run.
- A second box animated by JavaScript that changes a layout property every frame (e.g., a `requestAnimationFrame` loop that sets `el.style.width` to an oscillating value). This exercises the full main-thread pipeline every frame.
- A "Block main thread" button whose click handler runs a busy-wait loop for about 500 ms (e.g., spin on `performance.now()` until 500 ms elapse).

**Step 2 — Predict, in writing, before recording.** In a comment block at the top of the file, write your predictions: What happens to each box while the button's busy-wait runs? Which box survives? Why? (Commit to answers — this is the part that makes the lesson stick.)

**Step 3 — Record and verify.** Open the Performance panel, record ~6 seconds, click the button mid-recording. Then check:

- The frames track shows a cluster of long/dropped frames during the busy-wait.
- The flame chart shows your click handler as one long solid task.
- The `transform` box likely kept moving during the block (compositor-driven), while the JS-driven `width` box froze (its rAF loop and the layout it triggers both need the main thread). If your environment behaves differently — e.g., the transform animation *didn't* survive — investigate rather than shrug: did the animation actually get promoted to the compositor? That investigation is a preview of Lessons 5 and 8.

**Step 4 — Annotate.** Save a screenshot of the trace and mark on it: (a) one healthy frame and its duration, (b) the long task from your button, (c) the run of repeated/dropped frames it caused, (d) one frame's worth of the `width` animation showing style/layout/paint blocks. Under the screenshot, write the one-sentence diagnosis from the workflow for the blocked period.

Keep `jank-lab.html` — later lessons will extend it (you'll fix the `width` animation in Lesson 9, and measure the interaction's responsiveness in Lesson 10).

## Pitfalls

- **Treating "performance" as one thing.** Load-time metrics (how fast content appears initially) and rendering metrics (whether frames hit deadlines during use) have different causes and different fixes. Optimizing bundle size does nothing for layout-thrash jank, and vice versa. Keep the two ledgers separate in your head.
- **Averaging away the problem.** "We average 55 FPS" can describe a perfectly smooth page or an unbearable one. Ten evenly-missed frames per second feels very different from a smooth stream punctuated by one 200 ms freeze on every interaction. Jank lives in the distribution's tail — look at the worst frames, not the mean.
- **Assuming a fast machine means you're fine.** Your dev machine has more headroom than most of your users' devices, and it may also refresh at 120 Hz+ while theirs runs 60 Hz. Budgets differ per display, and the same workload that fits in your budget can miss on a mid-range phone. Use DevTools CPU throttling to simulate slower hardware before declaring victory.
- **Blaming the animation when the culprit is elsewhere on the thread.** A perfectly cheap animation janks if some unrelated `setInterval` task or analytics script periodically eats 100 ms of main thread. The budget is shared; profile the whole thread, not just "your" code.
- **Believing more FPS is always the fix.** The user-perceived problem is *missed* frames, not a low ceiling. A rock-steady cadence with zero drops feels better than a higher average with visible stutters. Chase consistency first.
- **Reading the flame chart without the frames track.** The flame chart tells you what ran; the frames track tells you what it *cost the user*. Long tasks that land during idle moments may be harmless; a much shorter task that lands mid-animation may be the whole problem. Always join the two views.

## Terms used

- **DOM (Document Object Model):** the tree of elements the browser builds from parsed HTML.
- **CSSOM (CSS Object Model):** the parsed representation of all CSS rules, consulted during style resolution.
- **Computed style:** the final resolved value of every CSS property for a given element, after cascade and inheritance.
- **Layout (reflow):** the pipeline stage that computes the size and position of every box.
- **Paint:** the stage that records drawing commands (a display list) — not the act of coloring pixels itself.
- **Display list:** the ordered list of drawing commands produced by paint, later executed during raster.
- **Compositing layer:** a piece of page content given its own independently movable surface, so it can shift/fade without repainting neighbors.
- **Commit:** the handoff of the main thread's rendering output (layers, display lists, geometry) to the compositor thread.
- **Raster:** executing recorded drawing commands to produce actual pixels, typically in tiles.
- **Composite:** assembling rastered layers/tiles into the final on-screen frame.
- **Main thread:** the renderer thread that runs JavaScript, DOM events, parse, style, layout, and paint — one task at a time.
- **Compositor thread:** the renderer thread that produces frames from committed data, independently of the main thread.
- **VSync:** the display's fixed-rate refresh signal that frames must align to.
- **Frame budget:** the time between two refresh ticks (~16.7 ms at 60 Hz) into which all frame work must fit.
- **Jank:** a missed frame deadline — the display repeats the previous frame because the new one wasn't ready.
- **INP (Interaction to Next Paint):** a responsiveness metric measuring how long after an interaction the next frame showing its effect appears (detailed in Lesson 10).

## Going deeper

- **"Inside look at modern web browser" (Mariko Kosaka, Chrome developer documentation, 4-part series)** — the canonical illustrated tour of Chrome's process/thread architecture and the rendering pipeline; parts 3 and 4 cover exactly this lesson's territory (renderer internals, compositing, and input).
- **RenderingNG architecture documentation (Chrome team, developer.chrome.com)** — the Chrome rendering team's own description of the pipeline stages, threads, and processes in the current architecture; the source for the stage names used in this guide.
- **"Rendering performance" (Paul Lewis, web.dev)** — the classic practitioner framing of the pixel pipeline (JS → Style → Layout → Paint → Composite) and the frame-budget mindset.
- **Chrome DevTools Performance panel documentation (developer.chrome.com)** — reference for the frames track, flame chart, and Rendering panel overlays used in this lesson's workflow.

## Check yourself

1. Name the pipeline stages in order from bytes to pixels, and state which of them run on the main thread.
2. A frame's work takes 18 ms on a 60 Hz display. Exactly what does the user see, and why is this nearly as bad as a frame that takes 30 ms?
3. Why can scrolling remain smooth while a 500 ms JavaScript task runs, but a button click during the same task feels dead?
4. Define jank in one sentence using the words "deadline" and "repeat."
5. Your page is completely static and the user isn't interacting. How much of the rendering pipeline runs per refresh tick, and why?

<details><summary>Answers</summary>

1. Parse (DOM + CSSOM) → Style → Layout → Paint → Layerize/Commit → Raster → Composite/Display. Parse, style, layout, and paint run on the main thread; at commit the output is handed to the compositor thread, and raster/composite proceed off the main thread (with the GPU process handling final assembly).
2. The frame misses its VSync tick, so the display shows the *previous* frame again at that tick; the new frame appears at the next one. Because frames ship at ticks — never in between — an 18 ms frame and a 30 ms frame both cost one full repeated interval. Deadlines are cliff-edged.
3. Scrolling can be handled by the compositor thread, which already holds committed layers and can shift and re-composite them without the main thread. A click handler is JavaScript, which must run on the main thread, so it queues behind the 500 ms task.
4. Jank is a missed frame deadline: the pipeline fails to deliver a new frame before the refresh tick, so the display repeats the previous frame and the user perceives a stutter.
5. Essentially none. The pipeline is event-driven and incremental: with nothing dirty (no style/DOM/scroll/animation changes), no stages run and the display keeps showing the last composited frame.

</details>

## TL;DR

- Rendering is a fixed pipeline: **Parse → Style → Layout → Paint → Commit → Raster → Composite**; each stage consumes the previous one's output.
- The display refreshes on a fixed rhythm (**~16.7 ms per frame at 60 Hz**); all frame work must fit between two ticks — that gap is the **frame budget**.
- Frames ship at ticks, never in between: a slightly-late frame and a very-late frame both cost one repeated frame. **Jank = a missed deadline, and the old frame repeating.**
- **Parse, style, layout, paint, and all your JavaScript share one main thread**, one task at a time — long JS starves rendering, heavy rendering starves input, and both spend from the same budget.
- At **commit**, the main thread hands a snapshot to the **compositor thread**, which can scroll and run promoted `transform`/`opacity` animations without the main thread — the reason scroll survives busy pages.
- The pipeline is lazy and incremental: nothing changed → nothing runs. **Frame cost is the cost of your changes**, not the size of your page.
- Diagnose with the DevTools Performance panel: frames track for missed deadlines, flame chart for the culprit; classify every bad frame as **starved** (long task blocked the pipeline), **overweight** (rendering stages too expensive), or both.
- Every optimization in this guide is one of four moves: do less work, do it at a cheaper stage, do it on another thread, or stop unrelated work from eating the budget.
