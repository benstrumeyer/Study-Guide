# Responsive, Reusable Chart Components
> **From script to component**: Turn a one-off D3 chart into a configurable, responsive, accessible module your whole team can drop in anywhere.

**Tier:** Master  ·  **Lesson handle:** Refactor the running chart into a configurable component exposing chainable accessors (`width`, `height`, `xValue`, `color`) that re-renders idempotently on resize, exposes ARIA labels, and drops cleanly into a framework component — then document its API as if publishing it for a team.

---

## Intuition

Imagine you have built a beautiful line chart. It works perfectly — for that one dashboard, on that one screen size, with that one dataset, wired up by you. Now your teammate wants to put it on a different page. Your manager wants a version with a different color. Someone else needs it to resize when the sidebar collapses. Suddenly you are copying and pasting, tweaking hardcoded numbers, and managing three diverging versions of what should be one thing.

The problem is not the chart logic. The problem is that you wrote a *script*, not a *component*. A script is instructions written for a specific moment. A component is a self-contained object with a public API, clear boundaries, and the ability to be configured, mounted, updated, and unmounted by code it has never met.

The analogy that makes this click: think of a component the way you think of a physical instrument — say, a guitar amplifier. The amplifier does not know what song you are playing. It exposes knobs (gain, treble, bass, volume) and a single input jack. You configure it, plug in, and play. If you want a different sound, you turn a knob — you do not rewire the amplifier. And when you unplug it, it leaves no hum behind.

D3's closure-based reusable chart pattern is that amplifier. The internal rendering logic is the circuitry you never touch. The chainable accessors are the knobs. The container element is the input jack. And idempotent re-render means you can "replug" the same amplifier as many times as you want without noise.

This capstone lesson builds on every rung before it: selections (L2), the data join (L3), scales (L4), axes (L5), shape generators (L6), transitions (L7), interaction (L8), and the rendering-substrate decision (L9). You are not learning a new D3 API here. You are learning how to *organize* everything you already know into something that survives contact with a real codebase.

---

## What's Actually Happening

### The closure-based configuration pattern

The canonical pattern, articulated by Mike Bostock in his 2012 "Towards Reusable Charts" essay, uses a JavaScript closure to hold private state (configuration) while exposing a public render function and chainable setter/getters.

```js
function lineChart() {
  // --- private state (the "knobs") ---
  let width = 640;
  let height = 400;
  let xValue = d => d.date;
  let yValue = d => d.value;
  let color = 'steelblue';
  let margin = { top: 20, right: 20, bottom: 40, left: 50 };

  // --- the render function (what you call on a selection) ---
  function chart(selection) {
    selection.each(function(data) {
      // `this` is the container DOM node
      // `data` is whatever data is bound to the container
      render(d3.select(this), data);
    });
  }

  function render(container, data) {
    const innerWidth  = width  - margin.left - margin.right;
    const innerHeight = height - margin.top  - margin.bottom;

    // --- scales ---
    const xScale = d3.scaleTime()
      .domain(d3.extent(data, xValue))
      .range([0, innerWidth]);

    const yScale = d3.scaleLinear()
      .domain([0, d3.max(data, yValue)]).nice()
      .range([innerHeight, 0]);

    // --- idempotent SVG scaffolding ---
    let svg = container.selectAll('svg').data([null]);
    const svgEnter = svg.enter().append('svg');
    svg = svgEnter.merge(svg)
      .attr('width', width)
      .attr('height', height)
      .attr('role', 'img')
      .attr('aria-label', 'Line chart');

    svgEnter.append('title').text('Line chart');

    let g = svg.selectAll('g.inner').data([null]);
    g = g.enter().append('g').attr('class', 'inner').merge(g)
      .attr('transform', `translate(${margin.left},${margin.top})`);

    // --- axes ---
    let xAxisG = g.selectAll('g.x-axis').data([null]);
    xAxisG = xAxisG.enter().append('g').attr('class', 'x-axis').merge(xAxisG)
      .attr('transform', `translate(0,${innerHeight})`);
    xAxisG.call(d3.axisBottom(xScale));

    let yAxisG = g.selectAll('g.y-axis').data([null]);
    yAxisG = yAxisG.enter().append('g').attr('class', 'y-axis').merge(yAxisG);
    yAxisG.call(d3.axisLeft(yScale));

    // --- line ---
    const lineGen = d3.line()
      .x(d => xScale(xValue(d)))
      .y(d => yScale(yValue(d)))
      .curve(d3.curveMonotoneX);

    let path = g.selectAll('path.line').data([data]);
    path = path.enter().append('path').attr('class', 'line').merge(path)
      .attr('fill', 'none')
      .attr('stroke', color)
      .attr('stroke-width', 2)
      .attr('d', lineGen);
  }

  // --- chainable accessors (the "knobs") ---
  chart.width = function(_) {
    return arguments.length ? (width = +_, chart) : width;
  };
  chart.height = function(_) {
    return arguments.length ? (height = +_, chart) : height;
  };
  chart.xValue = function(_) {
    return arguments.length ? (xValue = _, chart) : xValue;
  };
  chart.yValue = function(_) {
    return arguments.length ? (yValue = _, chart) : yValue;
  };
  chart.color = function(_) {
    return arguments.length ? (color = _, chart) : color;
  };
  chart.margin = function(_) {
    return arguments.length ? (margin = Object.assign({}, margin, _), chart) : margin;
  };

  return chart;
}
```

Every accessor follows the same contract: called with no argument, it returns the current value (getter); called with an argument, it sets the value and returns `chart` (setter). Returning `chart` is what makes chaining work:

```js
const myChart = lineChart()
  .width(800)
  .height(300)
  .color('#e76f51')
  .xValue(d => new Date(d.timestamp));
```

You call the chart on a D3 selection — typically a `div` with bound data:

```js
d3.select('#chart-container')
  .datum(dataset)
  .call(myChart);
```

`selection.call(fn)` calls `fn(selection)`, which triggers `chart(selection)`, which iterates with `selection.each`, giving the render function both the DOM node and its bound data.

### Idempotency: why `.data([null])` is the key

The `selectAll('svg').data([null])` pattern is the engine of idempotent rendering. On the first call there is no SVG, so the enter selection creates one. On every subsequent call the existing SVG is selected by the update selection and attributes are refreshed. Nothing is created twice. This is the same data-join mental model from L3 — applied to the structural scaffolding itself, not just the marks.

Every structural group (`g.inner`, `g.x-axis`, `g.y-axis`) is created the same way: join to `[null]`, enter creates it once, merge keeps it. Attributes flow through the merge, so a call to `myChart.color('red')` followed by another `.call(myChart)` will update the stroke color without touching the DOM structure.

### Responsiveness: two strategies

**Strategy 1 — viewBox scaling (pure CSS, zero JS resize)**

Instead of setting `width` and `height` attributes, you set a fixed `viewBox` and let CSS scale the SVG:

```js
svg.attr('viewBox', `0 0 ${width} ${height}`)
   .attr('preserveAspectRatio', 'xMidYMid meet')
   .style('width', '100%')
   .style('height', 'auto');
```

The coordinate system is always `width x height`. The browser scales the entire SVG proportionally, exactly as it scales an `<img>`. This costs you nothing in JavaScript. The tradeoff: text and stroke widths scale too, which means a chart that looks crisp at 800px looks either too thin or too thick at 300px. It is the right choice for embeds, thumbnails, and situations where the chart's aspect ratio is fixed.

**Strategy 2 — ResizeObserver-driven re-render**

You measure the container, update `width` (and optionally `height`), and call `.call(chart)` again. Because the render is idempotent, "calling again" is cheap — the data join diffs only what changed.

```js
const container = document.getElementById('chart-container');
const ro = new ResizeObserver(entries => {
  const { width: w } = entries[0].contentRect;
  d3.select(container)
    .datum(dataset)
    .call(myChart.width(w).height(w * 0.5));
});
ro.observe(container);
```

On every resize event, `myChart.width(w)` mutates the closure variable and returns `chart`, which immediately receives `.call(...)` from D3. The render runs, the scales recompute, the axes redraw, the path redraws — all in one synchronous pass.

Throttle or debounce if your chart is expensive to render. A 16ms debounce (one animation frame) eliminates the jank of repainting sixty times per second during a smooth drag.

The tradeoff over viewBox: more code, more JS work on resize, but full control — text size stays fixed, stroke widths stay fixed, axes reformat ticks to fit the new width.

### Integrating with React

React and D3 both want to control the DOM, and letting them fight produces bugs. You have two clean options.

**Option A — React owns the DOM, D3 is pure math**

React renders the SVG. D3 is used only for its non-DOM utilities: scales, axis tick arrays, path generators, format functions. This is the approach libraries like Recharts and Nivo take.

```jsx
function LineChart({ data, width, height }) {
  const margin = { top: 20, right: 20, bottom: 40, left: 50 };
  const innerWidth  = width  - margin.left - margin.right;
  const innerHeight = height - margin.top  - margin.bottom;

  const xScale = d3.scaleTime()
    .domain(d3.extent(data, d => d.date))
    .range([0, innerWidth]);

  const yScale = d3.scaleLinear()
    .domain([0, d3.max(data, d => d.value)]).nice()
    .range([innerHeight, 0]);

  const lineGen = d3.line()
    .x(d => xScale(d.date))
    .y(d => yScale(d.value))
    .curve(d3.curveMonotoneX);

  return (
    <svg width={width} height={height} role="img" aria-label="Line chart">
      <title>Line chart</title>
      <g transform={`translate(${margin.left},${margin.top})`}>
        <path
          d={lineGen(data)}
          fill="none"
          stroke="steelblue"
          strokeWidth={2}
        />
        {/* axes rendered as React components or via ref */}
      </g>
    </svg>
  );
}
```

Axes are the awkward part: `d3.axisBottom` mutates a DOM node. Either write a small `<Axis>` component that uses a `ref` and `useEffect` to call the D3 axis generator on mount/update, or compute tick positions manually and render them as JSX. Both are valid; the `useEffect` + `ref` approach preserves all D3 axis formatting.

**Option B — D3 owns the DOM inside a ref, React wraps the container**

React renders a single `<div ref={containerRef}>` and steps aside. D3 owns everything inside it. On mount and on prop changes, a `useEffect` calls the chart function.

```jsx
function LineChartWrapper({ data, color }) {
  const containerRef = useRef(null);

  useEffect(() => {
    const chart = lineChart().color(color);
    d3.select(containerRef.current)
      .datum(data)
      .call(chart);
    // cleanup: D3 chart's own internal cleanup if needed
  }, [data, color]);

  return <div ref={containerRef} style={{ width: '100%' }} />;
}
```

The `useEffect` dependency array `[data, color]` mirrors what the closure accessors expose: when either changes, React re-runs the effect, D3 re-renders idempotently. The component boundary is clean — React handles lifecycle, D3 handles pixels.

This option is best when you already have a mature D3 chart and want to drop it into React without rewriting it.

### Integrating with Svelte

Svelte's model is a better fit for Option B. You get an `onMount` lifecycle hook and reactive `$:` statements that run when dependencies change:

```svelte
<script>
  import * as d3 from 'd3';
  import { lineChart } from './lineChart.js';
  import { onMount } from 'svelte';

  export let data;
  export let color = 'steelblue';

  let container;
  let chart;

  onMount(() => {
    chart = lineChart();
    draw();
  });

  $: if (chart && data) draw();

  function draw() {
    d3.select(container).datum(data).call(chart.color(color));
  }
</script>

<div bind:this={container} style="width:100%"></div>
```

The reactive statement `$: if (chart && data) draw()` fires whenever `data` or `color` change, which calls `draw()`, which calls the D3 chart. Svelte's compile-time reactivity and D3's idempotent render work together naturally.

### Accessibility: the non-negotiable layer

A chart with no accessibility features is invisible to screen readers, keyboard navigators, and users in high-contrast mode. Production work requires at minimum:

**Structural ARIA**

```js
svg
  .attr('role', 'img')
  .attr('aria-label', descriptionText);

svg.append('title').text(titleText);
svg.append('desc').text(descriptionText);
```

The `<title>` element is the short accessible name; `<desc>` is the longer description. Both are read by screen readers before the SVG content. The `role="img"` tells assistive technology to treat the whole SVG as a single image and not traverse its children.

**Focusable marks for keyboard navigation**

For charts with individual marks (bars, points, arcs), make each mark focusable:

```js
circles.attr('tabindex', 0)
  .attr('role', 'img')
  .attr('aria-label', d => `${d.name}: ${d.value}`);
```

A user pressing Tab can now navigate point by point. Add a `focus` event handler that shows a tooltip (the same function your `mouseover` calls) and you get keyboard-accessible interaction nearly for free.

**Color contrast**

Never use color alone to encode meaning. Pair color with texture (stroke pattern, fill pattern), shape (circle vs. triangle vs. square), or a direct label. For the colors you do use, verify contrast ratios against the background meet WCAG AA minimums (at least 3:1 for large graphical objects). Tools like the WebAIM Contrast Checker take two hex codes and tell you the ratio immediately.

**Prefers-reduced-motion**

Users who have enabled reduced motion in their OS expect no gratuitous animation. Check the media query before starting a transition:

```js
const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

marks.transition()
  .duration(prefersReduced ? 0 : 600)
  .attr('cx', d => xScale(xValue(d)));
```

Duration zero means the attribute changes instantly — the data join still runs, the DOM is still correct, but no animation plays.

### Packaging and API documentation

A component you cannot explain is a component no one will use correctly. Document every accessor in a JSDoc block at a minimum:

```js
/**
 * Sets or gets the chart width in pixels.
 * @param {number} [_] — new width value
 * @returns {number|chart} current value (getter) or chart (setter)
 * @example chart.width(800)
 */
chart.width = function(_) { ... };
```

For a team-facing package, write a short README section with:
- a minimal working example (copy-paste runnable)
- a table of every accessor, its type, its default, and a one-line description
- a note on which version of D3 the module expects (peer dependency)

If you publish to npm, export the factory function as the default export and list `d3-scale`, `d3-selection`, `d3-shape`, `d3-axis`, and `d3-array` as peer dependencies so consumers can tree-shake the parts they need.

---

## The Workflow (copy this)

1. **Audit the existing chart script.** List every magic number (widths, heights, margins, colors), every hardcoded accessor (`d => d.date`), and every assumption about the container. These become your accessor API.

2. **Wrap in a factory function.** Move all the code inside `function lineChart() { ... return chart; }`. Nothing changes in behavior yet.

3. **Lift magic numbers to closure variables.** Convert each hardcoded value to a `let` at the top of the factory. Give each a sensible default.

4. **Write the render function.** Move all DOM manipulation into `function render(container, data)`. The `chart` function calls `selection.each(function(data) { render(d3.select(this), data); })`.

5. **Make the scaffold idempotent.** Replace every bare `.append()` with a `selectAll + data([null]) + enter().append() + merge()` triple. Test by calling `.call(chart)` twice on the same container — the DOM should not duplicate.

6. **Add chainable accessors.** For each closure variable, add the getter/setter function to `chart`. Return `chart` from setters.

7. **Add ResizeObserver.** Create a `chart.resize(container)` helper or a standalone function that observes the container, reads `contentRect.width`, sets `chart.width(...)`, and calls `.call(chart)`. Debounce to one animation frame.

8. **Add ARIA.** Set `role="img"` and `aria-label` on the SVG. Append `<title>` and `<desc>`. Add `tabindex` and `aria-label` to individual marks. Check `prefers-reduced-motion` before any transition.

9. **Wire into your framework.** Wrap in a React `useEffect` or a Svelte `onMount` + reactive statement. Confirm that prop changes trigger a re-render and that unmounting does not leak the ResizeObserver.

10. **Write the API table.** Document every accessor: name, type, default, description. Write one minimal runnable example. Add a changelog stub.

---

## Produce the Artifact

Below is a complete, self-contained `lineChart.js` module. Copy it, run it against any array of `{ date: Date, value: number }` objects, and it works out of the box. Every section is labeled.

```js
// lineChart.js — a reusable, responsive, accessible D3 line chart
// Depends on: d3-selection, d3-scale, d3-shape, d3-axis, d3-array (peer deps)

export function lineChart() {

  // ── Configuration (the "knobs") ────────────────────────────────────────────
  let width     = 640;
  let height    = 400;
  let margin    = { top: 20, right: 20, bottom: 40, left: 50 };
  let xValue    = d => d.date;
  let yValue    = d => d.value;
  let color     = 'steelblue';
  let title     = 'Line chart';
  let ariaLabel = 'A line chart showing values over time';
  let curve     = d3.curveMonotoneX;
  let transitionDuration = 400;

  // ── Render ─────────────────────────────────────────────────────────────────
  function chart(selection) {
    selection.each(function(data) {
      render(d3.select(this), data);
    });
  }

  function render(container, data) {
    const innerW = width  - margin.left - margin.right;
    const innerH = height - margin.top  - margin.bottom;

    // Scales
    const xScale = d3.scaleTime()
      .domain(d3.extent(data, xValue))
      .range([0, innerW]);

    const yScale = d3.scaleLinear()
      .domain([0, d3.max(data, yValue)]).nice()
      .range([innerH, 0]);

    // Reduced-motion check
    const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    const dur = reduced ? 0 : transitionDuration;

    // ── SVG scaffold (idempotent) ───────────────────────────────────────────
    let svg = container.selectAll('svg.line-chart').data([null]);
    const svgEnter = svg.enter()
      .append('svg')
        .attr('class', 'line-chart')
        .attr('role', 'img')
        .attr('aria-label', ariaLabel);
    svgEnter.append('title');
    svgEnter.append('desc');

    svg = svgEnter.merge(svg)
      .attr('width', width)
      .attr('height', height);

    svg.select('title').text(title);
    svg.select('desc').text(ariaLabel);

    // Inner group
    let g = svg.selectAll('g.inner').data([null]);
    g = g.enter().append('g').attr('class', 'inner').merge(g)
      .attr('transform', `translate(${margin.left},${margin.top})`);

    // ── Axes ───────────────────────────────────────────────────────────────
    let xAxisG = g.selectAll('g.x-axis').data([null]);
    xAxisG = xAxisG.enter().append('g').attr('class', 'x-axis').merge(xAxisG)
      .attr('transform', `translate(0,${innerH})`);
    xAxisG.call(d3.axisBottom(xScale).ticks(Math.floor(innerW / 80)));

    let yAxisG = g.selectAll('g.y-axis').data([null]);
    yAxisG = yAxisG.enter().append('g').attr('class', 'y-axis').merge(yAxisG);
    yAxisG.call(d3.axisLeft(yScale).ticks(Math.floor(innerH / 40)));

    // ── Line path ──────────────────────────────────────────────────────────
    const lineGen = d3.line()
      .x(d => xScale(xValue(d)))
      .y(d => yScale(yValue(d)))
      .curve(curve);

    let path = g.selectAll('path.line').data([data]);
    path = path.enter()
      .append('path')
        .attr('class', 'line')
        .attr('fill', 'none')
        .attr('d', lineGen)  // start at current position for transition
      .merge(path)
        .attr('stroke', color)
        .attr('stroke-width', 2);

    path.transition().duration(dur)
      .attr('d', lineGen);

    // ── Focusable data points (a11y) ────────────────────────────────────────
    const fmt = d3.timeFormat('%b %d, %Y');
    const circles = g.selectAll('circle.mark').data(data, xValue);

    circles.enter()
      .append('circle')
        .attr('class', 'mark')
        .attr('r', 4)
        .attr('tabindex', 0)
        .attr('fill', color)
        .attr('stroke', 'white')
        .attr('stroke-width', 1)
        .attr('cx', d => xScale(xValue(d)))
        .attr('cy', d => yScale(yValue(d)))
        .attr('aria-label', d => `${fmt(xValue(d))}: ${yValue(d)}`)
      .merge(circles)
        .attr('fill', color)
        .attr('aria-label', d => `${fmt(xValue(d))}: ${yValue(d)}`)
      .transition().duration(dur)
        .attr('cx', d => xScale(xValue(d)))
        .attr('cy', d => yScale(yValue(d)));

    circles.exit().remove();
  }

  // ── Chainable accessors ────────────────────────────────────────────────────

  /** @param {number} [_] */ 
  chart.width = function(_) {
    return arguments.length ? (width = +_, chart) : width;
  };

  /** @param {number} [_] */
  chart.height = function(_) {
    return arguments.length ? (height = +_, chart) : height;
  };

  /** @param {{ top, right, bottom, left }} [_] */
  chart.margin = function(_) {
    return arguments.length
      ? (margin = Object.assign({}, margin, _), chart)
      : margin;
  };

  /** @param {function} [_] — accessor: data point → x domain value */
  chart.xValue = function(_) {
    return arguments.length ? (xValue = _, chart) : xValue;
  };

  /** @param {function} [_] — accessor: data point → y domain value */
  chart.yValue = function(_) {
    return arguments.length ? (yValue = _, chart) : yValue;
  };

  /** @param {string} [_] — CSS color string */
  chart.color = function(_) {
    return arguments.length ? (color = _, chart) : color;
  };

  /** @param {string} [_] — chart title for <title> and aria-label */
  chart.title = function(_) {
    return arguments.length ? (title = _, ariaLabel = _, chart) : title;
  };

  /** @param {function} [_] — d3 curve factory, e.g. d3.curveLinear */
  chart.curve = function(_) {
    return arguments.length ? (curve = _, chart) : curve;
  };

  /** @param {number} [_] — transition duration in ms (0 = instant) */
  chart.transitionDuration = function(_) {
    return arguments.length ? (transitionDuration = +_, chart) : transitionDuration;
  };

  // ── Responsive helper ──────────────────────────────────────────────────────

  /**
   * Observe a container element and re-render on width change.
   * Returns the ResizeObserver so the caller can disconnect it.
   * @param {HTMLElement} containerEl
   * @param {any[]} data
   * @param {{ debounceMs?: number, aspectRatio?: number }} [opts]
   * @returns {ResizeObserver}
   */
  chart.observe = function(containerEl, data, opts = {}) {
    const { debounceMs = 16, aspectRatio = 0.5 } = opts;
    let timer;
    const sel = d3.select(containerEl);

    const ro = new ResizeObserver(entries => {
      clearTimeout(timer);
      timer = setTimeout(() => {
        const w = entries[0].contentRect.width;
        sel.datum(data).call(chart.width(w).height(w * aspectRatio));
      }, debounceMs);
    });

    ro.observe(containerEl);
    return ro;
  };

  return chart;
}
```

**Usage — vanilla JS:**

```js
import { lineChart } from './lineChart.js';
import * as d3 from 'd3';

const data = await d3.csv('temps.csv', d => ({
  date: d3.timeParse('%Y-%m-%d')(d.date),
  value: +d.temperature
}));

const chart = lineChart()
  .color('#e76f51')
  .title('Daily High Temperature — Portland, OR')
  .transitionDuration(600);

const container = document.getElementById('chart');
const ro = chart.observe(container, data, { aspectRatio: 0.4 });

// When the component unmounts:
// ro.disconnect();
```

**Usage — React:**

```jsx
import { useEffect, useRef } from 'react';
import * as d3 from 'd3';
import { lineChart } from './lineChart.js';

export function LineChartWrapper({ data, color = 'steelblue', title = 'Chart' }) {
  const containerRef = useRef(null);
  const roRef = useRef(null);

  useEffect(() => {
    const chart = lineChart().color(color).title(title);
    roRef.current = chart.observe(containerRef.current, data, { aspectRatio: 0.5 });
    return () => roRef.current?.disconnect();
  }, []); // mount once

  useEffect(() => {
    if (!containerRef.current) return;
    // Re-render when data/color/title change — chart already observed for resize
    d3.select(containerRef.current)
      .datum(data)
      .call(lineChart().color(color).title(title));
  }, [data, color, title]);

  return <div ref={containerRef} style={{ width: '100%' }} />;
}
```

**API reference table:**

| Accessor | Type | Default | Description |
|---|---|---|---|
| `.width(n)` | number | 640 | Total SVG width in pixels |
| `.height(n)` | number | 400 | Total SVG height in pixels |
| `.margin(obj)` | object | `{top:20,right:20,bottom:40,left:50}` | Inner margin; merged with defaults |
| `.xValue(fn)` | function | `d => d.date` | Maps a datum to its x domain value |
| `.yValue(fn)` | function | `d => d.value` | Maps a datum to its y domain value |
| `.color(str)` | string | `'steelblue'` | CSS color for the line and marks |
| `.title(str)` | string | `'Line chart'` | Sets both `<title>` and `aria-label` |
| `.curve(fn)` | d3 curve | `d3.curveMonotoneX` | D3 curve factory |
| `.transitionDuration(n)` | number | 400 | Animation duration in ms; 0 = instant |
| `.observe(el, data, opts)` | — | — | Mounts a ResizeObserver; returns it for cleanup |

---

## Pitfalls

**Pitfall 1 — Calling `.append()` directly inside the render function**

Every time you call the chart, bare `.append()` calls add duplicate SVGs, groups, and paths. The fix is always the idempotent triple: `selectAll + data([null]) + enter().append() + merge()`. Run the chart twice on the same container and inspect the DOM — if you see duplicates, you have a bare append somewhere.

**Pitfall 2 — Storing DOM references in the closure**

It is tempting to cache `const svg = container.append('svg')` in the outer scope. This breaks when the same chart factory is called on multiple containers — they all share the same `svg` variable and only the last one wins. All DOM references must be scoped inside `render()`, derived fresh each call via the idempotent select pattern.

**Pitfall 3 — Forgetting to disconnect the ResizeObserver**

A `ResizeObserver` holds a reference to the callback closure, which holds the data. If you mount a chart in a framework component without disconnecting on unmount, you leak both the observer and the dataset. Always return a cleanup function (`useEffect` return value in React, `onDestroy` in Svelte) that calls `ro.disconnect()`.

**Pitfall 4 — The React double-`useEffect` re-render loop**

If your `useEffect` dependency array contains an object (the `data` array, the `margin` object), React compares by reference. A parent that reconstructs `data` on every render will trigger the effect on every render, causing continuous re-paints. Fix: memoize the data with `useMemo`, or move data construction outside the component. Arrays and objects as deps are almost always wrong without memoization.

**Pitfall 5 — Using `viewBox` when you need adaptive ticks**

viewBox scaling is great for aspect-ratio preservation but the D3 axis still computes tick density based on the coordinate-system width you gave it, not the rendered CSS width. At small CSS widths, ticks will overlap because the axis thinks it has 800px of space. Fix: if you use viewBox, still call `xAxisG.call(d3.axisBottom(xScale).ticks(Math.floor(renderedCSSWidth / 80)))`. You can measure `renderedCSSWidth` once after mount via `containerEl.getBoundingClientRect().width`.

**Pitfall 6 — Color-only encoding**

If the only difference between two series is their fill color, a person with red-green color blindness (roughly 8% of men) cannot distinguish them. Add a stroke-dasharray pattern, a different shape marker, or a direct label to each series. This is not a nice-to-have — it is a legal requirement in many government and enterprise contexts (WCAG 2.1 success criterion 1.4.1 "Use of Color").

**Pitfall 7 — Hardcoding the title inside the chart factory**

If you pass the same chart instance to two containers (two different chart instances from the same factory, with different `.title()` values), their `<title>` elements will be correct. But if you accidentally share one instance across containers and then call `.title('New title')`, both containers re-render with the new title on the next `.call()`. Each chart should be its own factory call: `const chart1 = lineChart(); const chart2 = lineChart();`.

**Pitfall 8 — Ignoring `prefers-reduced-motion` for enter transitions**

It is easy to check the media query for update transitions (you already have the `transition().duration(dur)` call) and forget that enter animations — paths starting from length 0, circles scaling in — also fire on first render. Wrap all enter-time animations in the same `reduced` check.

---

## Terms Used

**Closure-based configuration pattern** — A JavaScript pattern where a factory function returns a render function with access to private configuration variables via closure scope. The configuration variables are exposed through public getter/setter methods attached to the render function.

**Chainable accessor** — A method that acts as both getter and setter: called with no argument it returns the current value; called with an argument it sets the value and returns the object to allow method chaining.

**Idempotent render** — A render function that produces the same DOM state regardless of how many times it is called with the same inputs. Achieved in D3 via the `selectAll + data([null]) + enter().append() + merge()` pattern for structural elements.

**ResizeObserver** — A browser API that fires a callback whenever the observed element's content rectangle changes size. The right tool for responsive charts that need to re-render (not just scale) when the container resizes.

**viewBox scaling** — An SVG technique where the coordinate system is declared at a fixed size via the `viewBox` attribute, but the SVG element itself stretches to fill its container via CSS. Everything inside scales proportionally, including text and stroke widths.

**Peer dependency** — A package declared as `peerDependencies` in `package.json`, meaning the consuming project must supply it. D3 modules should be peer dependencies of a reusable chart package so the consumer's tree-shaking covers both the app code and the chart code.

**WCAG (Web Content Accessibility Guidelines)** — The international standard for web accessibility, published by the W3C. Criteria relevant to data visualization include 1.4.1 (Use of Color), 1.4.11 (Non-text Contrast), and 2.1.1 (Keyboard).

**`aria-label`** — An ARIA attribute that provides an accessible name for an element, used when the visible label is absent or insufficient. On an SVG, it pairs with `role="img"` to expose a text description to screen readers.

**`prefers-reduced-motion`** — A CSS media query (and equivalent JS `matchMedia` check) that reflects the user's OS-level preference to minimize animation. Charts should respect it by setting transition durations to zero.

**Factory function** — A function that creates and returns new objects (or functions) without using the `new` keyword. `lineChart()` is a factory: each call produces an independent chart closure with its own configuration state.

**Data join (structural)** — The application of D3's enter/update/exit pattern to structural SVG elements like `<svg>` and `<g>`, not just data marks. Binding `[null]` ensures exactly one instance of each structural element exists.

**Option A / Option B (React integration)** — The two clean strategies for combining React and D3: Option A has React own the DOM and uses D3 as a pure math library; Option B gives D3 full DOM ownership inside a `ref` container, with React managing the lifecycle wrapper.

---

## Going Deeper

The pattern this lesson teaches — close a configuration, expose an API, render idempotently — is not unique to D3. It is the foundation of every charting library ever written. Once you can write it from scratch, reading a library's source code (Observable Plot, Vega-Lite, Recharts) stops being intimidating and starts being informative.

**What to study next:**

- **Observable Plot** — Mike Bostock's successor to hand-rolled D3 charts. It takes the same composable philosophy and builds a higher-level grammar on top of it. Read its source and you will recognize every pattern from this curriculum.
- **Testing D3 components with jsdom or happy-dom** — Render your chart in a headless DOM and assert that the correct number of `<path>` or `<circle>` elements exist with the expected attributes. This turns your idempotent render into a unit-testable function.
- **The Vega-Lite specification** — A JSON grammar for interactive visualizations that compiles to Vega (which compiles to D3). Understanding the spec shows you what a "full declarative layer" above D3 looks like and where that abstraction is worth the opacity.
- **Canvas rendering with OffscreenCanvas and workers** — For charts with tens of thousands of marks (covered conceptually in L9), move the Canvas rendering to a Web Worker via `OffscreenCanvas`. The D3 math (scales, layouts, generators) runs on the main thread; the pixel-pushing runs off it.
- **ARIA live regions for updating charts** — When a chart updates in response to a user action, screen reader users may not notice. Announce the update with an ARIA live region (`aria-live="polite"`) containing a summary of what changed.

This curriculum ends here at the component boundary, but real D3 mastery is iterative: you ship a chart, a user finds a broken edge, you fix the accessor, the next developer understands the API immediately and extends it without touching the internals. That feedback loop — ship, observe, refine, document — is what separates a tool from a toy.

---

*Rung 10 of 10 — D3.js: Data-Driven Documents*  
*Previous: [L9 — Layouts and the SVG/Canvas Decision](../../d3/lessons/L09-layouts-force-hierarchy-stack-and-canvas.md)*
