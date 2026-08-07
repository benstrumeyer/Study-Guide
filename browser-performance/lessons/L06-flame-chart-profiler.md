# Flame-chart profiler

> The DevTools Performance panel is a time-machine for your code: it shows exactly which functions ran, for how long, and why — so you fix the real problem instead of guessing.

## Intuition

Imagine watching a race from a helicopter. You can see every car, every lane change, and which stretch of road causes traffic to back up. That helicopter view is what a flame chart gives you.

The **x-axis is time**. The **y-axis is the call stack** — the function at the bottom called the one above it, which called the one above that. A wide bar means "this function took a long time." A **tall stack** means "many nested calls before anything returned."

When a bar is wide *and* near the bottom of the stack, it's your bottleneck — everything above it is blocked waiting. That bar is the **hot frame**, and it's the only one worth optimizing.

## What's actually happening

Every time you interact with a page, the browser runs a **task** on the main thread. During that task, the JS engine pushes and pops frames on the call stack. The DevTools Performance panel records a sample of the call stack thousands of times per second and stitches those samples into a flame chart.

Three things make a flame chart readable:

1. **Width = self time + children time.** A function that calls five slow helpers will be as wide as all of them combined. Narrow bars are fast; wide bars are expensive.
2. **Hot frames appear as a wide plateau.** If a function calls one thing and that thing is the bottleneck, the chart shows a wide bar with one tall child eating most of the width.
3. **Forced layout (reflow) is the silent killer.** When JS reads a geometry property (`offsetWidth`, `getBoundingClientRect`) *after* writing a style, the browser must synchronously recalculate layout before it can return the value. This shows as a "Recalculate Style" or "Layout" bar inserted by the browser — not your code — deep inside your call. It's invisible in source but screams in the flame chart.

The fix is always the same: **batch reads before writes**. One geometry read → infinite writes → no forced layouts.

## Walkthrough

The PoC runs two versions of the same 800-iteration loop and renders a synthetic flame chart for each, mirroring what DevTools would show.

**Run slow version** calls `slowWork()`:

```js
for (let i = 0; i < 800; i++) {
  el.style.width = `${i}px`;  // write → invalidates layout
  acc += el.offsetWidth;       // read  → forces recalc
}
```

Each iteration: one style write (layout invalidated), then one geometry read (browser must synchronously recalculate before returning). 800 forced layouts. The flame chart shows:

- A wide `slowWork()` bar at depth 1 — outlined in red (hot frame).
- A wide `Recalculate Style` child bar — another hot frame.
- A wide `Layout (forced)` child bar — the silent killer.

Hover those frames; the tooltip labels them "hot frame" and shows their duration.

**Run fast version** calls `fastWork()`:

```js
const base = el.offsetWidth;   // ONE read — one layout
for (let i = 0; i < 800; i++) {
  acc += base + i;             // pure math, no layout
  el.style.width = `${base + i}px`;
}
```

One geometry read up front, then 800 pure math iterations. The flame chart shows `fastWork()` as a narrow bar, `Layout (once)` as a tiny sliver, and no red outlines. The speedup counter (top right) shows the real-time ratio — typically 10–40×.

The **speedup counter** and the before/after frame widths tell the story a flame chart would tell: the slow version's main-thread task was dominated by forced layouts; the fast version barely touches the renderer.

**Hover any bar** in either chart to see the frame name, duration, and whether it was flagged as hot. Frames at depth 2 (browser-inserted work) are the ones you'd look for in a real DevTools recording.

## Tools

- **Chrome DevTools → Performance panel** — record any interaction; the flame chart appears in the "Main" track. Use it whenever a click or keystroke feels slow; it pinpoints the hot frame in seconds.
- **"Bottom-Up" and "Call Tree" tabs** — in DevTools, flip to these after recording to rank functions by self time (Bottom-Up) or total time (Call Tree). Use when the flame chart is too dense to scan visually.
- **"Long Tasks" marker** — any task over 50 ms gets a red corner flag in the Performance panel. Use it as a fast scan before diving into the flame chart.
- **`performance.now()`** — high-resolution timer in JS; use to instrument a suspect function and log its wall-clock duration without opening DevTools.
- **`performance.mark()` / `performance.measure()`** — add named markers that appear as annotations in the flame chart; use when you want to highlight the exact span your code owns vs browser-inserted work.
- **`requestAnimationFrame` (rAF)** — schedule work to run at the top of the next frame, before style/layout; use it to defer writes safely when you can't batch all reads up front.
- **`FastDOM` / manual read-write batching** — library and pattern for queuing reads and writes separately; use in large codebases where call sites are scattered and manual batching is error-prone.
- **Lighthouse → "Avoid large layout shifts" / "Minimize main-thread work"** — lab-mode audit that flags forced-layout patterns before you open the Performance panel; use in CI as a regression gate.
- **`PerformanceObserver` with `longtask` type** — runtime API that fires a callback whenever a long task (>50 ms) runs; use in production RUM to catch layout thrash that only appears under real user data.
