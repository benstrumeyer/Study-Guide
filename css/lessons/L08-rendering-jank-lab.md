# Rendering & jank prediction

> CSS is not "just presentation" — the properties you choose determine whether work happens on the CPU's main thread or on a GPU compositor thread, and reading layout after writing style is the single fastest way to freeze a page.

## Intuition

Think of a browser rendering a frame like a restaurant kitchen with two stations: a **prep station** (the main thread — handles JS, style, layout, and paint) and a **plating station** (the GPU compositor — handles transform and opacity changes).

If you order dishes only from the plating station, the kitchen hums; the prep cook is idle and guests never wait. But if every order forces the prep cook to measure the plate, then chop ingredients, then measure again — all while guests are waiting — you get a backed-up kitchen. That alternating read/write rhythm is **layout thrash**: every read of a layout property like `offsetWidth` forces the browser to finish all pending style and layout work synchronously before it can answer you, so you pay the full layout cost N times instead of once.

The same kitchen logic applies to CSS property choice: `filter: blur()` always routes through the prep station (expensive, main thread); `transform: translateZ(0)` routes through the plating station (cheap, compositor). Use the wrong one on an animation and you've reassigned work from the fast station to the slow one.

## What's actually happening

### Layout thrash

The browser keeps a **dirty bit** on layout. Any style write that affects geometry (width, height, padding, font-size, etc.) marks layout as dirty. Any JS read of a layout property (`offsetWidth`, `offsetHeight`, `getBoundingClientRect`, `scrollTop`, etc.) forces the browser to **synchronously flush** all pending style and layout work before returning a number.

In a loop that alternates writes and reads:

```js
// BAD — forces N layout recalcs
for (const el of items) {
  const w = el.offsetWidth;   // read → forced recalc (prev write dirtied layout)
  el.style.width = w + 'px'; // write → dirties layout for next read
}
```

The fix is to **batch reads before writes** so layout is only dirtied once and recalculated once:

```js
// GOOD — one layout recalc total
const widths = items.map(el => el.offsetWidth);      // all reads
items.forEach((el, i) => el.style.width = widths[i] + 'px'); // all writes
```

Use `requestAnimationFrame` to ensure writes happen at the start of the next frame, keeping reads and writes in separate animation-frame halves.

### Stacking contexts and containing blocks

A **stacking context** is a self-contained layer on the z-axis. Elements within it are stacked relative to each other, not to the rest of the page. A `z-index: 9999` child inside a context with `z-index: 1` can never appear above a sibling context with `z-index: 2`. Common triggers: `opacity < 1`, `transform` (any value), `filter`, `position: fixed/sticky`, `will-change`, `isolation: isolate`.

A **Block Formatting Context (BFC)** is a self-contained layout region. Floats are contained, margin collapse is prevented, and the box does not overlap adjacent floats. Triggers: `overflow` ≠ `visible`, `display: flow-root`, `display: flex/grid`, `position: absolute/fixed`.

The **containing block** of an absolutely-positioned element is its nearest ancestor with `position` ≠ `static` (or the viewport). An unexpected `position: relative` anywhere in the ancestor chain changes where `top/left/right/bottom` resolve — a common source of "why is my tooltip in the wrong place?"

### CSS-in-JS cost models

| Model | How styles get on screen | JS cost at render | Examples |
|---|---|---|---|
| **Zero-runtime** | Static CSS classes, resolved at build time | None — class string lookup only | Tailwind, Linaria, vanilla-extract |
| **Runtime** | JS computes style strings, injects `<style>` tags or inline styles | O(component count) CPU + GC | styled-components (v5), Emotion (classic) |

Runtime CSS-in-JS is not inherently bad — it enables dynamic theming impossible with static CSS — but it adds measurable cost that scales with the number of styled components rendered. For large lists or high-frequency updates, zero-runtime wins on raw throughput. Measure with the DevTools Performance panel: look for purple "Scripting" in the frame rail next to style recalculation.

### Paint-heavy properties

These properties trigger **paint** (rasterization on the CPU) on every change:
- `box-shadow`, `border-radius` (sometimes), `background`, `color`, `outline`
- `filter: blur()` / `filter: drop-shadow()` — also creates a stacking context

These properties are **compositor-only** and never trigger layout or paint:
- `transform` (translate, rotate, scale, skew)
- `opacity`

Animate with `transform` and `opacity` exclusively for 60fps animation. Use `will-change: transform` sparingly (it costs GPU memory) only for elements you *know* will animate.

## Walkthrough

The demo has three tabs.

### Layout thrash tab

Forty DOM nodes are rendered in a grid. "Run thrashing" triggers the bad loop: it reads `offsetWidth` then immediately writes `style.width` for each element in sequence — forcing 40 synchronous layout recalculations. "Run fixed" batches all reads first, then all writes — one recalculation total.

Click each button multiple times and compare the timing in the run history. The difference grows with DOM size: at 40 nodes the gap is visible; at 4000 nodes it would freeze the UI.

The timer wraps `performance.now()` around the loop so the measurement is raw JS time, not round-tripped through React state. Two `requestAnimationFrame` calls are awaited before each run to ensure a clean frame boundary.

### CSS-in-JS cost tab

Toggle between "Zero-runtime (Tailwind)" and "Runtime (inline styles)". In zero-runtime mode, each card renders with static Tailwind class strings — React's only work per render is reconciling the class attribute. In runtime mode, each card creates a fresh `style` object per render, which the browser must parse and apply.

Click "Force re-render" and watch the timing. Open DevTools Performance, record, and click the button — the zero-runtime flame chart shows only React reconciliation; the runtime flame chart shows additional scripting and style-recalculation segments.

### Stacking contexts tab

Three sub-sections:

- **What creates a context** — a list of the most-surprising triggers with labels showing which ones actually create a new stacking context (all but `z-index: auto` on a non-positioned element do).
- **BFC** — a side-by-side showing a float escaping its parent vs the same float contained by `overflow: hidden`, which creates a BFC.
- **Stacking order** — the seven layers painted inside every stacking context from back to front, explaining why negative z-index ends up below the background of the parent context and why z-index is always relative to its own context.

## Tools

- **React `useState` / `useRef` / `useCallback`** — state for tab/section switching, a `ref` to the live DOM node the benchmark measures, and stable callback references so the benchmark closure doesn't re-create on each render.
- **`performance.now()`** — high-resolution timestamp (microsecond precision) for measuring layout and render durations; use it any time you need to measure JS execution time rather than user-perceived latency.
- **`requestAnimationFrame`** — yields to the browser, ensuring measurements start at a clean frame boundary; use it before any benchmark that reads layout properties.
- **Chrome DevTools → Performance panel** — record a trace, then look at the flame chart; "Layout" (purple) tasks reveal thrash, "Paint" reveals expensive CSS properties, "Scripting" reveals CSS-in-JS overhead; the essential tool for diagnosing rendering jank.
- **Chrome DevTools → Rendering tab** (more tools → Rendering) — enable "Layout shift regions", "Paint flashing", and "Layer borders" overlays to visualize which elements repaint and which are promoted to compositor layers without writing a single line of code.
- **Chrome DevTools → Layers panel** — inspect the compositor layer tree; find unexpected layer promotions eating GPU memory; use it when `will-change` or `transform` is suspected of over-promoting elements.
- **`document.querySelector('[data-thrash]').getBoundingClientRect()`** — the canonical "read layout" call; any property in the [forced-layout list](https://gist.github.com/paulirish/5d52fb081b3570c81e3a) forces a synchronous layout flush when the dirty bit is set.
- **Tailwind CSS** — zero-runtime utility classes; styling is resolved at build time by PostCSS with no JS involvement at render; the go-to for performance-sensitive component lists.
- **`will-change: transform`** — hints to the browser to promote an element to its own compositor layer in advance; use sparingly and only on elements you *know* will animate, because each promoted layer consumes GPU memory.
- **`isolation: isolate`** — creates a stacking context without any other visual side-effect (no opacity change, no transform); the cleanest way to confine z-index stacking when you don't need a transform or opacity.
