# D3.js — Data-Driven Documents: Dictionary

> Exhaustive alphabetical glossary of D3 terms of art. Entries are self-contained; cross-references appear in *italics*. Version-specific API details change release to release — always verify against the current D3 docs.

---

## A

**accessor function**
A plain JavaScript function that extracts a value from a datum, typically written as `d => d.value`. Accessors are passed to shape generators, scales, and other D3 helpers so the library knows which property to read; separating data shape from rendering logic is a core D3 idiom.

**ambient transform**
A CSS or SVG `transform` applied to a container group (`<g>`) that shifts the coordinate origin for all child elements. The *margin convention* uses ambient transforms to push the inner plot area away from the SVG edge.

**arc generator**
`d3.arc()` — produces SVG path data for circular or annular wedges. You set `innerRadius`, `outerRadius`, `startAngle`, and `endAngle` either as constants or *accessor functions*; the generator then returns a `d` string suitable for a `<path>` element. Typically used together with the *pie generator*.

**area generator**
`d3.area()` — draws a filled region between two lines (an upper boundary and a lower baseline). You configure it with `x`, `y0` (baseline), and `y1` (top-line) accessors, plus an optional *curve interpolator*, then call it on an array of data to get an SVG path `d` string.

**ARIA (Accessible Rich Internet Applications)**
A W3C standard for annotating interactive elements with roles, labels, and states that screen readers can interpret. In D3 charts you add ARIA attributes (`role="img"`, `aria-label`, `aria-describedby`) directly to SVG elements or a wrapper `<figure>` to give non-visual users equivalent information.

**attrTween**
A *transition* method (`transition.attrTween(name, factory)`) that animates an SVG or HTML attribute by supplying a custom *tween* factory function. Unlike `attr()`, which interpolates between two end states, `attrTween` gives you full control over the per-frame value.

**axis generator**
A function produced by `d3.axisTop/Bottom/Left/Right(scale)` that, when called on a *selection*, appends an SVG axis (line, ticks, tick labels) derived from the attached *scale*. You configure it with `.ticks()`, `.tickFormat()`, `.tickSize()`, etc., then call it inside a `.call()` chain.

---

## B

**band scale**
`d3.scaleBand()` — maps a discrete set of string values (e.g., category names) to evenly spaced numeric bands within a continuous output *range*. Key properties: `bandwidth()` (width of each band), `paddingInner`, and `paddingOuter`. Essential for bar charts.

**bisector**
`d3.bisector(accessor)` — wraps JavaScript's binary-search algorithm for use with D3 data arrays. Returns an object with `.left` and `.right` methods that find the insertion index for a value in a sorted array, enabling nearest-datum lookups for mouseover interactions.

**brush**
`d3.brush()` / `d3.brushX()` / `d3.brushY()` — an interactive component that lets users drag-select a rectangular (or 1-D) region on the chart. The brush emits `start`, `brush`, and `end` events whose selection property gives the pixel coordinates of the chosen region, which you then invert with a *scale* to get data coordinates.

---

## C

**Canvas**
The HTML `<canvas>` element, an imperative, pixel-based drawing surface. D3 works with Canvas by using its scales, generators, and data-join logic to compute values, then calling Canvas 2D context methods (`ctx.beginPath()`, `ctx.fill()`, etc.) directly. Canvas is faster than SVG for tens of thousands of marks but loses SVG's DOM-based interactivity and accessibility.

**charge force**
`d3.forceManyBody()` — simulates an n-body attraction (positive strength) or repulsion (negative strength, the default) between all nodes in a *force simulation*. Negative charge pushes nodes apart; positive charge causes them to cluster. Computationally approximated with a *quadtree* for performance.

**clip path**
An SVG `<clipPath>` element that masks its children to a defined shape. In D3 you typically define a clip-path rect matching the inner plot area and apply it to the marks layer so data elements don't overflow the axes when panning or zooming.

**collision force**
`d3.forceCollide(radius)` — prevents nodes in a *force simulation* from overlapping by treating each node as a circle of the given radius. The radius can be a constant or an accessor function per node.

**continuous scale**
Any D3 scale that maps a continuous numeric or temporal input *domain* to a continuous output *range*: *linear scale*, *log scale*, *power scale*, *time scale*, *sequential scale*. Contrast with *ordinal scale* and *band scale*.

**coordinate system**
In D3/SVG, the default origin (0, 0) is the top-left corner; x increases rightward and y increases downward. Because data values usually increase upward, y-scales are typically inverted: `d3.scaleLinear().domain([dataMin, dataMax]).range([height, 0])`.

**curve interpolator**
An object (e.g., `d3.curveLinear`, `d3.curveCatmullRom`, `d3.curveStep`) passed to a *line generator* or *area generator* via `.curve()` to control how path segments are drawn between data points. Different curves trade smoothness for accuracy to the underlying data.

---

## D

**d3-array**
The D3 module providing statistical and array-manipulation utilities: `d3.min`, `d3.max`, `d3.extent`, `d3.sum`, `d3.mean`, `d3.median`, `d3.group`, `d3.rollup`, `d3.bin`, etc. These are the building blocks for summarizing data before binding it to the DOM.

**d3-format**
A sub-library (`d3.format(specifier)`) that returns a number-formatting function using a printf-inspired mini-language. Specifiers control padding, precision, prefix (`k`, `M`), and notation (`e`, `%`, `$`). Example: `d3.format(",.2f")(1234.5)` → `"1,234.50"`. Also used as a *tick format* for axes.

**d3-interpolate**
The module exposing `d3.interpolate(a, b)` and type-specific variants (`d3.interpolateNumber`, `d3.interpolateRgb`, etc.). Given a parameter `t` in [0, 1], they return a blended value; *transitions* use these under the hood for every animated attribute.

**d3-scale-chromatic**
A companion module providing sequential, diverging, and categorical color schemes (e.g., `d3.schemeTableau10`, `d3.interpolateViridis`). Pass an interpolator to *sequential scale* or slice a scheme array for an *ordinal scale*.

**d3-shape**
The module housing shape generators: *line generator*, *area generator*, *arc generator*, *pie generator*, *stack*, *symbol*, link generators, and *curve interpolators*.

**d3-zoom**
Module exposing `d3.zoom()`, the *zoom* behavior.

**d3.pointer**
`d3.pointer(event[, container])` — extracts the `[x, y]` mouse or touch position relative to the specified container element from a DOM event. Replaced the older `d3.mouse` and `d3.touch` helpers. Used inside event handlers to translate pointer coordinates into data space via scale `.invert()`.

**d3.select**
See *selection*.

**d3.selectAll**
See *selectAll*.

**data binding**
The act of associating a JavaScript datum with a DOM element via D3's *data join* mechanism. After binding, each element carries its datum in the `__data__` property, accessible in callbacks as the first argument (`d`). Binding is performed by calling `.data(array)` on a *selection*.

**data join**
The core D3 pattern in which an array of data values is reconciled with a set of DOM elements. `selection.data(array)` computes three sub-selections — *enter selection*, *update selection*, and *exit selection* — representing new data without elements, matched pairs, and old elements without data, respectively.

**defined accessor**
`.defined(fn)` on a *line generator* or *area generator* — a boolean-returning function called for each datum. When it returns `false`, the generator inserts a gap in the path (lifting the pen) rather than drawing through missing or null values.

**delay**
`transition.delay(ms)` — sets how many milliseconds to wait before a *transition* begins, either as a constant or a function of `(d, i)`. Staggering delays by index (`i * 20`) creates a cascade animation effect.

**diverging scale**
`d3.scaleDiverging(interpolator)` — maps a continuous domain with a meaningful midpoint (e.g., −100 to +100 centered on 0) to a color or value that diverges from the center outward. Pairs with diverging color schemes like `d3.interpolateRdBu`.

**domain**
The input space of a *scale* — the set of values it accepts. For continuous scales, expressed as `[min, max]`. For ordinal/band scales, an array of discrete values. Setting an accurate domain ensures the scale maps data faithfully to visual output.

---

## E

**easing**
A function of the form `t → t'` that remaps linear animation progress (0 to 1) to a non-linear curve, producing acceleration or deceleration effects. D3 ships easing functions such as `d3.easeCubicInOut`, `d3.easeElasticOut`, and `d3.easeLinear`. Applied via `transition.ease(fn)`.

**enter selection**
The subset of a *data join* containing placeholder nodes for data points that have no corresponding DOM element yet. Call `.append("element")` on the enter selection to create new DOM nodes for new data. After `selection.join()` or manual `.enter().append()`, these nodes are merged into the *update selection*.

**event handler**
A callback attached with `selection.on(eventType, handler)`. The handler receives `(event, d)` — the raw DOM event and the bound datum. Use `event` for pointer coordinates, modifier keys, and `event.stopPropagation()`; use `d` to read the datum.

**exit selection**
The subset of a *data join* containing DOM elements whose previously bound data no longer exists in the new array. Typically removed with `.exit().remove()`, or first transitioned to opacity 0 before removal for a smooth exit animation.

---

## F

**force link**
`d3.forceLink(links)` — attracts or repels pairs of nodes in a *force simulation* based on a links array. You set the target distance and strength; typical use in network/graph layouts.

**force simulation**
`d3.forceSimulation(nodes)` — runs an iterative physics engine that repositions nodes by applying registered forces on each *tick loop* step until the system reaches a low-energy equilibrium. Forces include *charge force*, *collision force*, *force link*, and centering forces.

**force-directed graph**
A network visualization driven by a *force simulation* where nodes repel one another (charge) and edges pull connected nodes together (link force), producing a layout that reveals cluster structure organically.

**format specifier**
The mini-language string passed to `d3.format()` or `d3.timeFormat()` that describes how a number or date should be rendered as text. Consult the current d3-format and d3-time-format documentation for the full specifier syntax.

---

## G

**general update pattern**
The idiomatic D3 workflow for keeping the DOM in sync with changing data: (1) bind new data with `.data()`, (2) handle entering elements, (3) handle exiting elements, (4) update surviving elements. `selection.join()` encapsulates all three phases in a single call.

**gridline**
A visual reference line drawn across the plot area at each tick position. In D3, gridlines are usually produced by calling an *axis generator* with `.tickSize(-innerWidth)` and then styling the resulting `<line>` elements to be light and behind the data marks.

---

## H

**hierarchy**
`d3.hierarchy(rootData)` — converts a nested JavaScript object (parent-children tree) into a D3 node hierarchy with computed `depth`, `height`, `parent`, `children`, and `value` properties. Required input to *treemap*, *pack layout*, *tree layout*, and other hierarchical layouts.

---

## I

**inner radius**
The distance from the arc center to its inner edge; set to `0` for a full pie wedge, greater than `0` for a donut chart. Configured on an *arc generator* via `.innerRadius(r)`.

**interpolation**
The process of computing intermediate values between two endpoints as a parameter `t` sweeps from 0 to 1. D3 provides interpolators for numbers, colors, strings, objects, and arrays. *Transitions* apply interpolation frame-by-frame to animate attributes smoothly.

---

## J

**join**
`selection.join(enter[, update[, exit]])` — a high-level method (added in D3 v5) that executes the full *data join* in one call. You pass a tag name or callback for the enter phase and optionally callbacks for update and exit, replacing the explicit `.enter().append()` / `.exit().remove()` pattern.

---

## K

**key function**
An optional second argument to `selection.data(array, keyFn)` — a function that returns a string identifier for each datum and each existing DOM element. When provided, D3 uses these keys (rather than array index) to match data to elements, enabling *object constancy*.

---

## L

**linear scale**
`d3.scaleLinear()` — maps a continuous numeric *domain* to a continuous numeric (or color) *range* with a proportional (linear) relationship. The most common scale; the foundation of most quantitative axes. Example: `.domain([0, 100]).range([0, 500])`.

**line generator**
`d3.line()` — produces an SVG path `d` string representing a polyline or curve connecting a series of data points. Configured with `x` and `y` accessors and an optional *curve interpolator*. Call it on an array of data to get the path string; assign to a `<path>` element's `d` attribute.

**link (shape)**
`d3.linkHorizontal()` / `d3.linkVertical()` — shape generators that draw a smooth cubic Bezier curve between a source point and a target point, used to connect nodes in tree and network diagrams.

**log scale**
`d3.scaleLog()` — maps a continuous positive (or negative) numeric domain to a range using a logarithmic transform. Useful when data spans several orders of magnitude. The domain must not cross zero; base defaults to 10 but is configurable.

---

## M

**margin convention**
The standard D3 boilerplate that defines a `margin` object (`{top, right, bottom, left}`) and computes `innerWidth = outerWidth - margin.left - margin.right` and `innerHeight`. A `<g>` element is then translated by `margin.left, margin.top` so that scales and axes can be expressed in inner coordinates while padding remains outside.

**merge**
`enterSelection.merge(updateSelection)` — combines the enter and update selections into a single selection so that subsequent operations (e.g., setting attributes) apply to both new and surviving elements. Implicit in `selection.join()`.

---

## N

**node (force simulation)**
A plain JavaScript object in the nodes array passed to `d3.forceSimulation()`. The simulation mutates each node in place, adding `x`, `y`, `vx`, `vy` (velocity), `fx`, `fy` (fixed position) properties over successive *tick* steps.

**null datum**
A datum value of `null` or `undefined` in a data array. Shape generators with a *defined accessor* can detect and skip null data to draw gaps; scales handle nulls differently per type, so always test your data for gaps.

---

## O

**object constancy**
The visual principle that a specific data item should be represented by the same DOM element across data updates, enabling smooth animated transitions as values change. Achieved in D3 by providing a *key function* to the *data join* so elements are matched by identity rather than array index.

**ordinal scale**
`d3.scaleOrdinal()` — maps a discrete set of input values (strings or any type) to a discrete set of output values (often colors or symbols). Unlike *band scale*, it does not compute width or position; it simply looks up the corresponding output for each input.

**outer radius**
The distance from the arc center to its outer edge. Configured on an *arc generator* via `.outerRadius(r)`.

---

## P

**pack layout**
`d3.pack()` — a *hierarchy* layout that positions circles to represent leaf node values, packing them tightly inside enclosing parent circles. The resulting `x`, `y`, and `r` properties on each node are used to draw the circles.

**path d attribute**
The `d` attribute on an SVG `<path>` element — a string of move/line/curve/arc commands (e.g., `M 10 20 L 30 40 Z`) that define the shape. D3 shape generators produce these strings so you never write raw path data by hand.

**pie generator**
`d3.pie()` — converts a flat array of numeric values into an array of arc descriptor objects, each carrying `startAngle` and `endAngle` (in radians) plus the original datum. Pass these descriptors to an *arc generator* to draw a pie or donut chart.

**point scale**
`d3.scalePoint()` — similar to *band scale* but positions discrete values at evenly spaced points (with zero bandwidth) rather than bands. Useful for dot plots and axes that should align marks to specific positions.

**power scale**
`d3.scalePow().exponent(k)` — maps a continuous domain to a range via a power-law transform (`x^k`). `d3.scaleSqrt()` is a convenience alias with exponent 0.5, useful for scaling circle areas (area ∝ radius²).

**prefers-reduced-motion**
A CSS media query (`@media (prefers-reduced-motion: reduce)`) that signals the user has requested minimal animation. D3 charts should respect it by setting transition durations to near zero or skipping transitions entirely when the media query matches, improving accessibility.

---

## Q

**quadtree**
`d3.quadtree()` — a 2-D spatial index that recursively partitions a plane into four quadrants. Used internally by *charge force* for efficient n-body approximation (Barnes-Hut), and available directly for fast nearest-neighbor and region queries on point sets.

---

## R

**range**
The output space of a *scale* — the set of values it produces. For continuous scales, expressed as `[min, max]` in pixel space. For color scales, expressed as color strings or a color interpolator. The domain-to-range mapping is the core job of every scale.

**reusable chart pattern**
A convention (popularized by Mike Bostock) in which a chart is encapsulated as a closure-based function with getter/setter methods, allowing configuration like `myChart.width(600).color("steelblue")` before calling it on a selection. Promotes code reuse without a heavy framework.

**ResizeObserver**
A browser API that fires a callback whenever a DOM element's size changes. In D3, you attach a `ResizeObserver` to the chart container and re-render or rescale the visualization responsively, replacing the older `window.resize` event pattern which doesn't catch container-only resizes.

---

## S

**scale**
A function that maps values from an input *domain* to an output *range*. Scales are the central abstraction that converts raw data values into visual properties (pixel positions, colors, sizes). D3 provides continuous, sequential, diverging, quantize, quantile, threshold, ordinal, band, and point scales.

**selection**
The object returned by `d3.select(selector)` — a wrapper around one or more DOM elements that exposes chainable methods for reading and writing attributes, styles, text, event handlers, and data. The foundational building block of every D3 interaction.

**selectAll**
`d3.selectAll(selector)` — like *selection* but matches all elements in the document that satisfy the selector, returning a multi-element selection. Most data-join patterns start with `container.selectAll("element")` to establish the set of elements to reconcile with data.

**sequential scale**
`d3.scaleSequential(interpolator)` — maps a continuous numeric domain to a continuous color (or other) output via a color interpolator such as `d3.interpolateViridis`. Simpler than building a linear scale with a color range when a smooth color gradient is needed.

**shape generator**
Any D3 function that produces SVG path data from data arrays: *line generator*, *area generator*, *arc generator*, link generators, *symbol*, and *stack*. They separate path computation from DOM manipulation.

**stack**
`d3.stack()` — takes a tabular dataset and computes stacked baseline/top-line values for each series so that stacked bar charts and stacked area charts can be drawn. Returns an array of series, each an array of `[y0, y1]` pairs. Configure with `.keys()` and an optional `offset` and `order`.

**symbol**
`d3.symbol()` — generates SVG path data for small categorical markers (circle, cross, diamond, square, star, triangle, wye). Use it to differentiate data series in scatter plots. Configure size (in square pixels) and type via accessor functions.

---

## T

**threshold scale**
`d3.scaleThreshold()` — maps a continuous input domain to a discrete set of output values based on explicit breakpoints. Values below the first threshold map to the first output; values between thresholds map to successive outputs. Useful for choropleth maps with manual class breaks.

**tick**
A mark on an axis at a specific data value, comprising a short line and a label. The *axis generator* computes tick positions from the scale; you control count or explicit values with `.ticks(n)` or `.tickValues([...])`.

**tick format**
A formatting function applied to each tick label by the *axis generator*, set via `.tickFormat(fn)`. Typically built with `d3.format()` for numbers or `d3.timeFormat()` for dates.

**tick loop**
The internal event loop of a *force simulation*. On each tick, the simulation applies all registered forces, updates node positions, and emits a `tick` event. You listen with `simulation.on("tick", fn)` and redraw elements inside the callback. The simulation cools over time (controlled by `alpha`) until it stops.

**time scale**
`d3.scaleTime()` — maps a continuous domain of JavaScript `Date` objects to a continuous numeric (or color) range. Handles calendar time including daylight-saving transitions. `d3.scaleUtc()` is the UTC-based variant.

**tooltip**
A small overlay (HTML `<div>` or SVG `<g>`) that appears near the cursor to show details about the hovered datum. Common D3 pattern: position an absolutely-placed `div` using `d3.pointer` coordinates on `mousemove`, show datum fields inside it, hide it on `mouseleave`.

**transition**
`selection.transition()` — creates an animated change from the current state of selected elements to new attribute/style values. Transitions interpolate values over a set duration and *easing* curve; concurrent transitions on the same element are automatically cancelled and replaced.

**tree layout**
`d3.tree()` — assigns `x` and `y` coordinates to nodes in a *hierarchy* to produce a tidy node-link tree diagram. `d3.cluster()` is a variant that aligns all leaf nodes at the same depth.

**treemap**
`d3.treemap()` — a *hierarchy* layout that recursively subdivides a rectangle proportionally to node values, producing nested rectangular tiles. Tiling strategies (e.g., `d3.treemapSquarify`) control the shape of individual cells.

**tween**
A function factory `(d, i, nodes) => t => value` used in `transition.tween(name, factory)` or `transition.attrTween()` to define custom per-frame interpolation. The factory runs once at transition start (capturing initial state); the returned function is called each frame with `t` in [0, 1].

---

## U

**update selection**
The set of DOM elements that already exist and have been matched to new data during a *data join*. These elements retain their data binding with updated values and are the primary target for setting new attributes or initiating *transitions* on existing marks.

---

## V

**viewBox**
An SVG attribute (`viewBox="minX minY width height"`) that defines the coordinate system and aspect ratio of the SVG canvas independent of its rendered pixel dimensions. Setting viewBox enables responsive SVG scaling: the browser stretches or shrinks the graphic while preserving proportions.

---

## Z

**zoom**
`d3.zoom()` — an interactive behavior that responds to wheel events, pinch gestures, and drag to apply a pan-and-zoom *transform* to a selection. The zoom state is a `d3.zoomTransform` with `x`, `y`, and `k` (scale) properties; use `transform.rescaleX(scale)` to adjust a scale to the zoomed view and redraw.

**zoom transform**
The object `{x, y, k}` maintained by the *zoom* behavior representing the current translation and scale factor. Apply it to an SVG group with `g.attr("transform", transform)`, or use it to recompute axis scales so that axis ticks remain readable at any zoom level.

---

*Dictionary compiled from established D3 documentation and community practice. API details, module boundaries, and version specifics evolve — always verify against the official D3 GitHub repository and changelog for the version you are targeting.*
