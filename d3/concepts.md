---
title: "D3.js — Data-Driven Documents: CONCEPTS Ladder"
tags: [d3, javascript, dataviz, study-guide, concepts]
---

# D3.js — Data-Driven Documents: CONCEPTS Ladder

D3 is not a charting library — it is a low-level toolkit for binding data to the DOM and transforming it into any visual form you can express in SVG, HTML, or Canvas. Every abstraction you have seen in Highcharts or Chart.js is something you assemble yourself in D3, which makes it steep but permanent: the mental models transfer to any rendering target and any data shape. This ladder walks you from raw DOM mechanics up to production-grade, accessible, reusable chart components.

---

## Rung 1 · [Beginner] What D3 Actually Is (and the DOM It Touches)

**Cluster:** D3 as a low-level toolkit, not a charting library; the modular packages (`d3-selection`, `d3-scale`, `d3-shape`, etc.); SVG and HTML as the rendering targets; loading D3 via ES module imports or a `<script>` tag; the SVG coordinate system where `(0, 0)` is the top-left corner and the y-axis grows downward.

**Handle:** Hand-build a single SVG bar as a `<rect>` with hardcoded `x`, `y`, `width`, `height`, and `fill` attributes — no D3 helpers — and explain in your own words why `y` is measured from the top rather than the bottom. Then append that exact same rect using `d3.select('svg').append('rect').attr(...)` so you see concretely which part of the browser's DOM API D3 is wrapping and which part it is leaving to you.

---

## Rung 2 · [Beginner] Selections: Grabbing Nodes and Setting Attributes

**Cluster:** `select` versus `selectAll`; method chaining as D3's primary idiom; `.attr()`, `.style()`, `.text()`, `.classed()`, and `.property()`; the practical difference between HTML attributes and CSS styles (and when each wins); selecting elements by tag name, class, and id; appending and removing elements from the DOM.

**Handle:** Select an existing empty SVG, append a `<g>` group, then append three hardcoded circles inside it and set each circle's `r`, `fill`, `cx`, and `cy` through a chain of `.attr()` and `.style()` calls — proving you can drive the DOM entirely from selections before any real data is involved.

---

## Rung 3 · [Novice] The Data Join: enter / update / exit

**Cluster:** Binding data with `.data()`; the three virtual selections — enter (new data, no element), update (data and element matched), and exit (element with no data); key functions for object constancy across updates; the modern `.join()` convenience method versus the classic `.enter().append()` pattern; D3's declarative mental model of "describe what should exist" rather than "imperatively add elements."

**Handle:** Render a bar chart from a small array, then call the same render function twice more with a changed array — items added and items removed — and watch `.join()` create new bars on enter, reposition survivors on update, and remove departed bars on exit. Use a key function so each bar is tracked by its datum's identifier, not its index, and confirm that a bar in the middle of the array survives correctly.

---

## Rung 4 · [Novice] Scales: Mapping Data to Pixels

**Cluster:** Domain (data space) versus range (pixel space); `scaleLinear`, `scaleTime`, `scaleLog`, and `scaleSqrt`; `scaleBand` and `scalePoint` for categorical axes; sequential and ordinal color scales; `.nice()` to round domain edges; `.clamp()` to prevent out-of-range output; `.invert()` to map pixels back to data values; `paddingInner` and `paddingOuter` on band scales; the margin convention (`{ top, right, bottom, left }`) for carving out a plotting area inside the SVG.

**Handle:** Take the hardcoded coordinates from rung 3's bar chart and replace every number with a call to a `scaleBand` (categories on x) and a `scaleLinear` (values on y), applying the margin convention so there is room around the chart for future labels and axes. Confirm that adding or removing data items rescales automatically.

---

## Rung 5 · [Intermediate] Axes, Gridlines, and Ticks

**Cluster:** The four axis generators — `axisBottom`, `axisLeft`, `axisTop`, `axisRight`; calling a generator on a `<g>` selection via `selection.call(axis)`; controlling tick count, explicit tick values, and tick formatting via `d3-format` and `d3-time-format`; styling the domain path and tick lines with CSS; building subtle gridlines by passing a negative tick size equal to the chart height or width; rotating and truncating labels when categories are long.

**Handle:** Attach a formatted left axis (values with a unit suffix) and a bottom axis (category labels) to the rung-4 bar chart by appending a positioned `<g>` for each and calling the generator on it. Then derive gridlines from the same linear scale by extending tick size inward across the plot, and style them to be visually subordinate to the data. Verify current tick-formatting tokens in the d3-format docs before writing the format string.

---

## Rung 6 · [Intermediate] Shape Generators: Line, Area, Arc, and Pie

**Cluster:** `d3.line` and `d3.area` with `x()` and `y()` accessor functions that produce an SVG `d` path string; curve interpolators (`curveLinear`, `curveBasis`, `curveCatmullRom`, `curveStep`) and their visual tradeoffs; `.defined()` for handling missing data points as gaps; `d3.arc` for drawing wedge shapes and `d3.pie` for computing start/end angles from raw values; `d3.stack` for stacked bar and area series; `d3.symbol` for scatter-plot marks.

**Handle:** Build a line-plus-area chart over a time scale using accessor functions and `curveCatmullRom`, adding a `.defined()` check so null values render as visible gaps. Then build a donut chart by piping an array through `d3.pie` and feeding each datum to `d3.arc`, demonstrating that the same accessor-generator pattern works radially as well as Cartesian.

---

## Rung 7 · [Advanced] Transitions: Animating Between States

**Cluster:** `.transition()` with `duration`, `delay`, and `ease`; built-in easing functions and how to choose them for data vs. decorative motion; interpolating numeric attributes, style strings, and SVG `d` path strings; chaining transitions sequentially and staggering them with `delay` as a function of index; the `end` event for post-transition actions; interrupting in-flight transitions; custom tweening with `.tween()` for non-interpolatable values; animating the enter, update, and exit selections independently; checking `prefers-reduced-motion` and providing a fallback for users who have disabled animation.

**Handle:** Animate the rung-3 data join so entering bars grow up from the baseline, updating bars ease to their new height and position, and exiting bars shrink down and fade to zero opacity — all with a staggered index-based delay so bars animate left to right. Gate the entire animation behind a `window.matchMedia('(prefers-reduced-motion: reduce)')` check and snap to final state when the preference is set.

---

## Rung 8 · [Advanced] Interaction: Events, Tooltips, Zoom, and Brushing

**Cluster:** Attaching `.on('event', handler)` and reading both the native DOM event and the bound datum from the handler arguments; pointer position with `d3.pointer(event, container)`; building a hover tooltip div and a bisector-based crosshair that snaps to the nearest datum on a continuous scale; `d3-brush` for rectangular or one-dimensional range selection and how to emit the selected domain to a linked view; `d3-zoom` for pan and semantic zoom (scaling the data domain rather than just the pixels); coordinating multiple charts through shared state; pointer-events hit targets (transparent overlapping rects) to improve hover accuracy on thin marks.

**Handle:** Add a moving vertical crosshair and a floating tooltip to the rung-6 line chart, using `d3.bisector` to find the nearest datum to the pointer's x position. Then overlay a `d3.brushX` on the chart so dragging a region logs the brushed domain to the console — setting up the handoff point where you would filter a second linked chart in a real dashboard.

---

## Rung 9 · [Expert] Layouts and the SVG / Canvas Decision

**Cluster:** `d3-force` simulation: nodes, links, `forceManyBody` (charge), `forceCenter`, `forceCollide`, `forceLink`, and the `tick` event loop; `d3-hierarchy` layouts — `tree`, `cluster`, `partition`, `treemap`, and `pack` — and the `root.descendants()` / `root.links()` walk; stack offsets and orders for streamgraphs; when the per-node DOM cost of SVG becomes a bottleneck and a Canvas redraw loop is the right answer; hit-testing on Canvas using a quadtree or an off-screen color-keyed canvas; hybrid architecture (SVG axes, Canvas marks) for the best of both worlds; `d3-quadtree` for spatial lookups at scale.

**Handle:** Build a draggable force-directed graph that updates node positions on each simulation `tick`, then re-render the same node set on a `<canvas>` element using a `d3-quadtree` to find the hovered node on `mousemove`. Write a brief note on the rough element count at which you would switch from SVG to Canvas — and verify current community guidance against the D3 docs or Observable notebooks rather than relying solely on memory.

---

## Rung 10 · [Master] Responsive, Reusable Chart Components

**Cluster:** The reusable-chart closure pattern (a function that exposes chainable getter/setter accessors mirroring D3's own API style); responsive sizing strategies — `viewBox` plus CSS versus a `ResizeObserver`-driven re-render that recomputes scales on every resize; separating the data-join render function from component configuration so the chart is idempotent; accessibility: ARIA `role="img"` on the SVG, `<title>` and `<desc>` elements, focusable data marks with keyboard navigation, sufficient color contrast and a colorblind-safe palette; integrating a D3 chart inside React or Svelte by choosing who owns the DOM (D3 owns the subtree via a `ref`, or React renders static SVG with D3 used only for math); testing scale behavior and snapshot-testing output SVG; packaging the component for reuse across a codebase.

**Handle:** Refactor the running chart into a configurable closure component that exposes chainable accessors — `chart.width(n)`, `chart.height(n)`, `chart.xValue(fn)`, `chart.color(str)` — and re-renders idempotently when called repeatedly on the same container. Hook it to a `ResizeObserver` so it reflows on window resize. Add an ARIA `<title>` and make individual marks focusable with visible focus styles. Then drop the same component function into a minimal React component via `useEffect` and a `ref`, documenting the DOM-ownership contract as if publishing the chart for a team.
