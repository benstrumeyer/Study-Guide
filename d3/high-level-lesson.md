# D3.js — Data-Driven Documents: The Full Ladder

D3 is not a charting library. It is a low-level toolkit for binding data to the DOM (or a Canvas surface) and transforming it into any visual form you can express in SVG, HTML, or Canvas pixels. Every abstraction you've seen in Highcharts, Chart.js, or Recharts — bars, axes, tooltips, animated transitions — is something *you* assemble yourself in D3, from small composable primitives: selections, scales, shape generators, layouts. That makes D3 steep to learn but permanent to know: the mental models transfer to any rendering target and any data shape you'll ever meet.

By the end of Level 10 you will be able to: hand-build any SVG/Canvas chart from raw data, keep the DOM in sync with changing data via the enter/update/exit join, translate data values into pixels with the right scale for the job, label your chart with real axes and gridlines, draw curves/wedges/stacks with shape generators, animate state changes smoothly and accessibly, make a chart interactive with tooltips/brushing/zooming, scale up to thousands of elements with force/hierarchy layouts and Canvas, and finally package the whole thing as a responsive, accessible, reusable component that drops into React, Svelte, or a plain script.

The ten levels build strictly on each other. Selections (L2) are the vocabulary the data join (L3) uses. The data join is what scales (L4) feed pixel values into. Scales are what axes (L5) render as human-readable ticks. Axes sit around shapes (L6), which shapes then get animated by transitions (L7), which respond to interaction (L8), which must sometimes move to Canvas at scale via layouts (L9), all of which finally gets bundled into a reusable component (L10). Skipping a rung means the next one won't make sense.

## How to use this lesson

Read top to bottom once, in order — each level assumes fluency in everything before it. Treat the "Prove it" line at the end of each level as a real assignment: typing out a small working example cements the pattern far better than reading about it. Ask me (via voice) to re-explain any concept, drill you with a quiz, or walk through the code for any level in more depth — I have the full source material to draw on.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Understand D3 as a low-level DOM toolkit; place a static SVG element by hand and via D3, and reason about the SVG coordinate system |
| 2 | Beginner | Grab existing DOM nodes with `select`/`selectAll` and drive them entirely via chained `.attr()`/`.style()` calls |
| 3 | Novice | Bind data to elements with the enter/update/exit join and `.join()`, using key functions for object constancy |
| 4 | Novice | Map data to pixels with the scale family (`scaleLinear`, `scaleBand`, etc.) and the margin convention |
| 5 | Intermediate | Attach real axis generators, control ticks/format, and derive gridlines from the same scale |
| 6 | Intermediate | Build line/area/pie/donut charts with shape generators, accessors, and curve interpolators |
| 7 | Advanced | Animate enter/update/exit with `.transition()`, easing, staggering, and reduced-motion support |
| 8 | Advanced | Add hover tooltips, bisector-based crosshairs, brushing, and pan/zoom |
| 9 | Expert | Run force-directed and hierarchy layouts; know when and how to move rendering to Canvas with a quadtree |
| 10 | Master | Package a chart as a responsive, accessible, closure-based reusable component integrated with a framework |

---

## Level 1 · What D3 Actually Is (and the DOM It Touches)

**Capability:** You understand D3 as a modular, low-level DOM-manipulation toolkit — not a charting library that spits out a chart from a config object. You can draw a static SVG element by setting coordinates manually and explain why SVG's origin sits at the top-left with y growing downward.

**Cluster:** D3 as a low-level toolkit, not a charting library; the modular packages (`d3-selection`, `d3-scale`, `d3-shape`, etc.); SVG and HTML as rendering targets; loading D3 via ES module imports or a `<script>` tag; the SVG coordinate system.

### Teaching

Most charting libraries are like a graphic designer with total creative control: you hand over a config object, they hand back a finished chart, and you can't change a pixel without going back to them. D3 is the opposite — a master carpenter who builds exactly what you specify, with your data as the wood and the browser's live DOM tree as the workshop. It doesn't decide what a bar chart looks like; it gives you primitives (selections, scales, shapes) to make *any* visual encoding you can describe. The cost is that you own more decisions, which is why the underlying substrate — the DOM, SVG, and its coordinate system — is not optional background, it's the foundation everything else stands on.

The **DOM** is the browser's live in-memory tree of every element on the page. Every `<rect>`, `<svg>`, `<div>` is a real JavaScript object; changing an attribute repaints immediately — no reload, no diffing framework layer. **SVG** is an XML vocabulary the DOM understands natively, which is why D3 defaults to it: unlike `<canvas>` (a raster bitmap the browser draws and forgets), every SVG shape stays in the tree, individually inspectable, styleable, and addressable with event listeners. The core elements: `<svg>` (the canvas, with `width`/`height`), `<rect>` (`x`,`y`,`width`,`height`,`fill`), `<circle>` (`cx`,`cy`,`r`), `<line>` (`x1`,`y1`,`x2`,`y2`), `<text>`, `<path>` (a `d` attribute — a mini-language of move/line/curve commands), and `<g>` — a grouping element with no visual output of its own but a `transform` attribute that shifts every child at once (you'll use `<g>` constantly, especially for axes and the margin convention).

The single most important beginner trap is the **coordinate system**: in SVG, `(0,0)` is the *top-left* corner, x grows right, and **y grows downward** — the opposite of math-class coordinates. This is inherited from text layout, which starts top-left and flows down. Practical consequence: a bar representing value 200 in a 300px-tall chart does not start at `y=0`. It starts at `y = chartHeight - barHeight` (`y=100`) and extends down to the bottom (`height=200`). This arithmetic — flip the range, or compute `y` as a subtraction — recurs in every chart you'll ever draw in SVG. Scales (Level 4) automate it, but only once you understand *why* you're doing `rangeMax − value`.

D3 is **not a monolith** — it's a collection of focused packages you can mix and match: `d3-selection` (select/append/attr), `d3-scale` (scaleLinear, scaleBand, etc.), `d3-axis` (tick/label generators), `d3-shape` (line, area, arc, pie), `d3-transition`, `d3-zoom`, `d3-fetch` (CSV/JSON loaders), `d3-array` (min/max/extent/sum/group). You can `npm install d3` for everything, or import only the pieces you need for a smaller bundle — this modularity is a philosophy, not an accident: use what fits, ignore the rest.

**Loading D3** has two paths. Script tag / CDN with `<script type="module">` and `import * as d3 from ".../d3@7/+esm"` (fast to start; note that `import` requires `type="module"` — a classic `<script>` tag cannot use ESM `import` syntax). Or `npm install d3` + a bundler (Vite/Webpack/Rollup) for tree-shaking in real projects.

`d3.select(selector)` takes a CSS selector or DOM node and returns a **Selection** — a wrapper object, not the raw element — exposing chainable methods. `.attr(name, value)` calls `element.setAttribute` under the hood on every node in the selection and returns the *same* selection so you can chain. `.append(tagName)` is different: it creates a child and returns a *new* selection wrapping that child, so everything chained after targets the child, not the parent.

### Pitfalls
SVG elements require the namespace `http://www.w3.org/2000/svg` — plain `document.createElement("rect")` silently fails to render; D3's `.append()` on an SVG parent handles this for you automatically, one of its first real conveniences. `.attr()` sets structural/SVG-presentation attributes; `.style()` sets inline CSS which has higher specificity and will win over a stylesheet class — for geometry (`x`,`y`,`cx`,`r`,`transform`) always use `.attr()`. Confusing `y` with "value" produces upside-down growth — remember `y = chartHeight − barHeight`. After `.append()`, the chain targets the *new child*; keep parent and child in separate variables if you need both. Always give your root `<svg>` explicit `width`/`height` — an SVG with none can render at a browser-default size or collapse.

**Prove it:** Hand-build a single SVG bar as a `<rect>` with hardcoded `x/y/width/height/fill` — no D3 — and explain in your own words why `y` is measured from the top. Then append that exact rect via `d3.select('svg').append('rect').attr(...)` so you see concretely which part of the DOM API D3 is wrapping.

---

## Level 2 · Selections: Grabbing Nodes and Setting Attributes

**Capability:** You use `select`/`selectAll` to grab nodes by tag/class/id, chain `.attr()`, `.style()`, `.text()`, `.classed()`, `.property()` fluently, and know when each applies. You append and remove elements and understand why chaining returns the selection, not a scalar.

**Cluster:** `select` vs `selectAll`; method chaining as D3's primary idiom; `.attr()`, `.style()`, `.text()`, `.classed()`, `.property()`; attribute vs. CSS style vs. DOM property; selecting by tag/class/id; appending and removing.

### Teaching

Think of a selection as a lighting-board control: point it at a group of fixtures and turn one knob to affect all of them simultaneously — no loop, no re-query. `d3.select(selector)` returns a selection of **at most one** node (the first match); `d3.selectAll(selector)` returns **all** matches. Both accept CSS selector strings or actual DOM nodes. Selections can be **scoped** — call `.selectAll()` on an existing selection to search only its descendants (`svg.selectAll('circle')`), which is the pattern you'll use almost exclusively in real code.

Almost every method returns the *same* selection object, which is why chains read like a sentence: `circle.attr('cx', 150).attr('cy', 100).attr('r', 30)`. `.attr(name, value)` sets a structural attribute (as a *setter*, returns the selection for chaining; as a *getter* with one argument, returns a string and **breaks the chain**). `.style(property, value)` sets an inline CSS property (visual presentation: color, opacity, stroke-width). `.text(value)` / `.html(value)` set `textContent`/`innerHTML` — prefer `.text()` unless you genuinely need markup, for XSS safety. `.classed(name, boolean)` toggles a CSS class without disturbing other classes. `.property(name, value)` is for live DOM *properties* that don't map 1:1 to attributes — the canonical case is form inputs, where `value` as a property reflects current state but as an attribute reflects only the initial value.

`.append(tagName)` creates a new child of each node in the selection and returns a **new selection** targeting the created children — this is the first point where the chain's target changes. `.remove()` detaches nodes from the DOM. `.insert(tagName, beforeSelector)` is like append but lets you control paint order (SVG paints in document order, so z-index is really just DOM order).

Two escape hatches worth knowing early: `.each(function)` runs a callback once per node (receiving datum, index, group) when a chained expression isn't expressive enough; `.call(function)` runs a function once against the whole selection — this is exactly the mechanism axis/brush/zoom generators use (`selection.call(axis)`), covered fully in Level 5.

### Pitfalls
`fill`/`stroke`/`opacity` are SVG *presentational attributes* — settable via either `.attr()` or `.style()` — but CSS specificity always beats presentational attributes, so if a stylesheet sets `.bar { fill: orange }`, `.attr('fill', 'steelblue')` loses while `.style('fill', 'steelblue')` (inline) wins. Convention: `.attr()` for geometry/structure, `.style()` (or CSS classes) for presentation you might theme. `d3.select` vs `d3.selectAll` is a silent, partial bug — selecting `.bar` with `select` only touches the *first* matching element even if a hundred exist. `.append()` re-targets the chain to the child — assign parent and child to separate variables if you need both later. CSS geometry values (`cx`,`r`) are unitless SVG user units, but CSS layout properties passed via `.style()` (`width`,`font-size`) need explicit units like `'3px'`. Scripts running before the DOM is parsed silently produce empty selections with no error — place `<script>` at the end of `<body>` or use `DOMContentLoaded`. `.text()` on a non-text element (like `<circle>`) has no visible effect — use a sibling `<text>` for labels.

**Prove it:** Select an existing empty SVG, append a `<g>` group, then append three hardcoded circles inside it and set each circle's `r`, `fill`, `cx`, `cy` through a chain of `.attr()`/`.style()` calls — proving you can drive the DOM entirely from selections before any real data enters the picture.

---

## Level 3 · The Data Join: enter / update / exit

**Capability:** You bind an array to a selection with `.data()` and work confidently with enter (new data, no element), update (matched), and exit (old element, no data). You use key functions for object constancy, and you use `.join()` as well as the classic `enter/append` pattern.

**Cluster:** Binding data with `.data()`; the three virtual selections — enter, update, exit; key functions for object constancy; `.join()` vs classic `.enter().append()`; D3's declarative model.

### Teaching

Picture a café chalkboard menu: each morning some items are gone (erase), some carried over (update the price), some are new (write them). You never erase the whole board and start over — that loses continuity for anyone watching. D3's data join is exactly this chalkboard algorithm: hand it your new data array, and it diffs against the DOM elements already there, returning three sub-selections you handle once each — **enter** (data with no element yet), **update** (data matched to an existing element), **exit** (an element whose data disappeared).

Calling `.data(array)` on a selection does two things: assigns each datum to a node (stored as `node.__data__`, readable in DevTools via `$0.__data__`), and computes the join. The direct return value of `.data()` **is** the update selection; call `.enter()` and `.exit()` on it to get the other two. Nothing visible happens yet — you've only computed a diff.

By default, D3 matches **by array index** — datum 0 to node 0, and so on. This is fast but fragile: if `["A","B","C"]` becomes `["B","C","D"]` (A removed, D added), index-matching hands "B" to whichever node used to hold "A" — the bar snaps to a new label instead of the correct bar sliding. The fix is a **key function**, the second argument to `.data(array, d => d.name)`: it returns a string identity D3 uses as a dictionary to match old nodes to new data by *identity*, not position. This buys **object constancy** — the perceptual principle that a mark representing "Sales in March" stays the same DOM element across redraws, so it can smoothly move rather than vanish-and-reappear, letting the viewer's eye track what changed.

The **enter** selection holds virtual placeholder nodes; `.append("rect")` on it creates the real elements, and attributes set here are the initial state. The **update** selection's elements already exist — you just adjust attributes reflecting new data, no re-append needed. The **exit** selection's elements should be `.remove()`d (or animated out first, covered in L7) — D3 never auto-removes; you must act.

The modern **`.join()`** method wraps the whole pattern. In its simple one-arg form (`.join("rect")`) it appends on enter, removes on exit, and returns the *merged* enter+update selection so you write shared attribute logic once. When enter and exit need distinctly different behavior, use the three-callback form: `.join(enter => ..., update => ..., exit => ...)`. The classic pre-`.join()` pattern — `bars.exit().remove(); const enter = bars.enter().append(...); bars.merge(enter).attr(...)` — still appears throughout older code and is worth reading fluently; `.merge()` combines two selections into one so shared attribute logic runs once.

### Pitfalls
Forgetting the key function causes wrong labels/positions whenever data reorders or changes length — always key by a stable identity (`d.id`, `d.name`), reserving index-matching for genuinely anonymous data. Using a bare tag selector (`g.selectAll("rect")`) in a complex SVG can accidentally match axis tick rects too, causing runaway duplicate appends on every redraw — scope with a class (`rect.bar`). Setting attributes on only `enter()` (survivors never update) or only on update (new elements never initialize) is a common asymmetry bug — `.join("rect")` fixes it by applying shared logic to the merge. Mutating a data array in place (`.splice()`, in-place `.sort()`) can make D3 compare a mutated array against already-mutated bound data and see no diff — treat arrays as immutable, always pass a fresh array (`[...array].sort(...)`). Re-creating the container `<svg>`/`<g>` every render breaks continuity — create it once, outside the render function, and call render repeatedly on it. Not handling exit at all leaves stale elements on screen forever. Two joins representing the same conceptual item (e.g. bar rects and their text labels) must use the *same* key function or they'll track different identities and drift apart.

**Prove it:** Render a bar chart from a small array, then call the same render function twice more with items added and removed. Use a key function so each bar is tracked by identity, not index, and confirm a middle-of-the-array bar survives correctly across both redraws.

---

## Level 4 · Scales: Mapping Data to Pixels

**Capability:** You map data values to visual values with `scaleLinear`, `scaleTime`, `scaleLog`, `scaleSqrt` (quantitative) and `scaleBand`, `scalePoint`, `scaleOrdinal` (categorical). You set domain/range, apply `.nice()`, `.clamp()`, `.invert()`, handle band padding, and use the margin convention.

**Cluster:** Domain vs range; `scaleLinear`, `scaleTime`, `scaleLog`, `scaleSqrt`; `scaleBand`/`scalePoint` for categories; sequential/ordinal color scales; `.nice()`; `.clamp()`; `.invert()`; `paddingInner`/`paddingOuter`; the margin convention.

### Teaching

A scale is a cartographer's conversion rule promoted to a first-class object: it takes a **domain** (the data-space extent, e.g. "0 to 1000 units sold") and a **range** (the pixel-space extent, e.g. "0 to 480px") and becomes a pure function — call it with a data value, get a pixel back. Once built, no arithmetic anywhere else in your code; when data changes, update the domain in one place and every bar/axis/gridline using that scale corrects itself.

**`scaleLinear()`** is the workhorse: continuous numeric domain, straight-line mapping — `domain([0,100]).range([0,500])` means `scale(50) === 250`. **`scaleTime()`** is a linear scale whose domain holds JS `Date` objects, handling DST and leap years for you — use it for any timeline x-axis. **`scaleLog()`** log-transforms before mapping, for data spanning orders of magnitude (city populations, earthquake magnitudes); the domain must never cross zero. **`scaleSqrt()`** (power scale, exponent 0.5) is specifically for mapping a quantity to a circle's *radius* — because area grows as radius², naively mapping value→radius makes a 2x-larger value look 4x bigger; sqrt-scaling corrects that so *area* is proportional to data.

**`scaleBand()`** maps discrete category strings to evenly spaced pixel bands — essential for bar-chart x-axes. It returns a band's *left edge*; `.bandwidth()` gives the actual bar width after padding. **`scalePoint()`** is like band but places a single point at each category's center with zero width — for dot plots and categorical line charts. **`scaleOrdinal()`** maps discrete inputs to discrete outputs with no spatial concept — its most common job is category→color; if inputs outnumber outputs it cycles the range. **`scaleSequential()`**/**`scaleDiverging()`** map a continuous numeric domain to a color interpolator (e.g. `d3.interpolateViridis`), used for heatmaps and choropleths.

`.nice()` expands a continuous domain outward to round numbers (max 973 becomes 1000) — call it *after* setting the domain, since it operates on whatever domain is currently set. `.clamp(true)` prevents extrapolation beyond the range for out-of-domain inputs — useful when interaction (drag/zoom) might produce values outside your data's extent. `.invert(pixelValue)` reverse-maps range back to domain — this is how interaction works (Level 8): given a mouse pixel, `xScale.invert(px)` tells you the corresponding date/value. Only continuous scales have `.invert()` — band and ordinal scales don't, because their mapping isn't one-to-one in the same sense.

Band scales take **inner padding** (`.paddingInner(ratio)`, gap between bands as a fraction of the step) and **outer padding** (`.paddingOuter(ratio)`, margin before the first/after the last band); `.padding(ratio)` sets both at once. **The margin convention** is the universal D3 boilerplate for leaving room for axes/labels: define `margin = {top,right,bottom,left}`, compute `width = svgWidth - margin.left - margin.right` and `height` similarly, then translate an inner `<g>` by `(margin.left, margin.top)` so all your scales' ranges run `0` to `width`/`height` in *inner* coordinates while the margin space stays free for axes.

### Pitfalls
Forgetting to flip the y range is the #1 mistake — SVG y grows downward, so a y-scale range must be `[height, 0]` (not `[0, height]`), making the bar-height formula `yScale(0) - yScale(value)` always positive. Starting a bar chart's y-domain at anything other than zero visually lies about the data, since bar length encodes quantity — always `[0, max]` for bars (line/scatter charts, which encode *position* not length, are fine starting at the data min). Passing string categories into `scaleLinear` coerces them to `NaN`/0/1 — use `scaleBand` for categorical x. Skipping `.bandwidth()` and hand-computing bar width ignores padding and produces overlaps. Forgetting the margin `<g>` translate makes axis ticks and the plot area misalign or clip off-screen. Calling `.nice()` before `.domain()` operates on the default `[0,1]` domain and does nothing — always domain first. `scaleBand` has no `.invert()` — reverse-mapping a pixel to a category needs a manual lookup against band edges (properly covered in L8). Setting the SVG's outer dimensions to the *inner* plot dimensions clips anything drawn in the margin (axes). Using `d3.extent()` (which returns `[min,max]` of the data) for a bar-chart y-domain is usually wrong — you want `[0, max]` explicitly.

**Prove it:** Take Level 3's bar chart and replace every hardcoded coordinate with a `scaleBand` (categories on x) and `scaleLinear` (values on y), applying the margin convention. Confirm that adding or removing data items rescales automatically.

---

## Level 5 · Axes, Gridlines, and Ticks

**Capability:** You generate axes with `axisBottom`/`axisLeft`/`axisTop`/`axisRight`, call them on a `<g>` via `.call()`, control tick count/values/format, style ticks and the domain path with CSS, and produce gridlines from the same scale.

**Cluster:** The four axis generators; `selection.call(axis)`; tick count, explicit tick values, tick formatting via `d3-format`/`d3-time-format`; styling domain path and ticks; gridlines via negative tick size; rotating/truncating long labels.

### Teaching

An axis is the legend of space — it translates screen coordinates back into human-readable data units, the way a ruler held alongside an object gives its measurement. `d3.axisBottom(scale)`, `axisLeft`, `axisTop`, `axisRight` each return a *function object* (not a DOM node or string!) that differs only in orientation: bottom/top are horizontal with ticks pointing down/up; left/right are vertical with ticks pointing left/right. Critically, **axes are called, not returned** — `selection.call(axis)` executes the generator with the selection as `this`, and the generator mutates that group by appending/updating `<path class="domain">` (the baseline), and one `<g class="tick">` per tick containing a `<line>` and `<text>`. This structure is stable across D3 versions, so your CSS targeting `.axis .tick line` survives upgrades. Re-calling `.call(axis)` on the *same stored selection* (e.g. after data changes) updates ticks in place rather than duplicating — this is essential groundwork for transitions in L7.

Since scales map into pixel space starting at `(0,0)`, you position axis groups with `transform`: a bottom axis needs `translate(0, height)` to sit at the chart's bottom edge; a left axis, if already inside a margin-translated `<g>`, needs no extra offset.

Three configuration methods control the labels. `.ticks(count)` is a **suggestion**, not a command — D3 asks the scale for "nice" round values near that count; if you need an exact count and exact values, use `.tickValues([...])` instead, which bypasses the scale's own tick algorithm entirely. `.tickFormat(formatter)` sets the label string via any `value => string` function — typically `d3.format(specifier)` for numbers (e.g. `d3.format(",.0f")` → `"1,234"`, `d3.format("$,.0f")` → `"$42,000"`) or `d3.timeFormat(specifier)` for dates (e.g. `"%b %Y"` → `"Jun 2025"`); consult current `d3-format`/`d3-time-format` docs for the full mini-language since it's extensive. `.tickSize(inner, outer)` sets tick-line length in pixels; negative inner values point *inward* into the chart — this is the entire mechanism behind **gridlines**: a second axis generator on a second group, same scale, with `.tickSize(-chartWidth)` and `.tickFormat("")` (no labels, since you already have the real axis). Because it reuses the same scale, gridlines regenerate correctly on every data/resize update automatically. `.tickSizeOuter(0)` suppresses the two end-cap ticks, a common cosmetic choice.

The domain path (`<path class="domain">`) and tick styling are pure CSS: `.axis .domain { display:none }` to hide the baseline, `.axis .tick line { stroke:#ccc }` / `.axis .tick text { fill:#555 }` to restyle. Because tick groups carry class `"tick"`, you can post-process specific ticks after the call — e.g. bolding a zero-line — without forking the generator.

### Pitfalls
Calling the axis generator directly as a function (`axis(g)`) technically works but breaks the chain and confuses collaborators — always go through `.call()`. Forgetting the bottom axis's `translate(0, height)` renders it at the top, overlapping data. Clipped labels mean insufficient margin — increase the margin, don't shrink the font (rule of thumb: 60–70px left margin for dollar amounts, 50–60px bottom for rotated dates). `scaleBand` doesn't implement `.ticks(n)` — D3 silently ignores it and shows every category; for dense categorical axes use `.tickValues(subset)` explicitly (e.g. every other label). The gridlines group leaves a visible stub domain-path at x=0 — suppress with `.gridlines .domain { display:none }`. Overlapping long x-labels need either rotation (`.attr("transform","rotate(-40)")` on the tick text plus `text-anchor:end`) or truncation via a custom `.tickFormat`. Re-appending a brand-new axis `<g>` on every data update (instead of storing and re-calling on the same group) produces duplicate axes — append once at setup, call again on the same stored selection for updates. `.ticks(n)` is a hint, not an exact count — if you need the exact count with auto-chosen values, ask the scale directly (`yScale.ticks(n)`) and pass the result to `.tickValues()`.

**Prove it:** Attach a formatted left axis (values with a unit suffix) and bottom axis (category labels) to the Level 4 chart. Derive gridlines from the same linear scale via negative tick size, styled to be visually subordinate to the data. Verify current tick-formatting tokens against the d3-format docs before finalizing the format string.

---

## Level 6 · Shape Generators: Line, Area, Arc, and Pie

**Capability:** You build line charts with `d3.line` and area charts with `d3.area` using `.x()`/`.y()` accessors, understanding the generator produces a `d` path string. You choose curve interpolators knowingly, handle gaps with `.defined()`, and build pie/donut charts with `d3.pie`+`d3.arc`.

**Cluster:** `d3.line`/`d3.area` with accessor functions producing a `d` string; curve interpolators and their tradeoffs; `.defined()` for gaps; `d3.arc` for wedges, `d3.pie` for angle computation; `d3.stack` for stacked series; `d3.symbol` for scatter marks.

### Teaching

An SVG `<path>`'s `d` attribute is a compact pen-command language: `M x,y` (move/lift pen), `L x,y` (line to), `C ...` (Bézier curve), `Z` (close). A shape **generator** is a factory-built function that already knows how to turn rows of data into this string, so you never hand-compute path commands. The mental model, like a pasta machine: configure once (accessors, curve), then feed data through repeatedly for consistent output. `d3.line().x(d => xScale(d.date)).y(d => yScale(d.value))` returns a *configured function*; calling `line(data)` iterates the array, invokes your accessors per datum, and returns the finished `d` string, ready for `path.attr("d", line)`.

The **curve interpolator**, set via `.curve()`, controls *how* segments connect — this is an editorial decision, not just an aesthetic one. `curveLinear` draws straight segments — the most honest, no visual interpretation implied. `curveBasis` is a B-spline that does **not** pass through the actual data points, treating them as control points — makes noisy data look clean but implies smoothness that may not exist; reserve for approximate/decorative contexts. `curveCatmullRom` passes exactly through every data point while looking smooth — best of both worlds for time series. `curveMonotoneX` preserves monotonicity, avoiding artificial overshoot between points — good for financial/physiological data. `curveStep`/`curveStepAfter`/`curveStepBefore` draw staircases — right for genuinely discrete state changes (stock open/close, thermostat readings).

`d3.area()` is `d3.line()` with a floor: configure `.x()`, `.y0()` (baseline, often a constant like `height`) and `.y1()` (the data ceiling) to get a filled polygon between them.

Real data has holes — a sensor drops offline, a reading is missing. `.defined(predicate)` on both `d3.line` and `d3.area` tells the generator to lift its pen (emit a fresh `M` instead of an `L`) wherever the predicate returns false, producing a visible gap rather than a misleading line through a null value. **Critically, set `.defined()` on both the line and area generators with the same predicate** — otherwise the area fills right through the gap even while the line correctly breaks.

`d3.arc()` is the radial generator: configure `innerRadius` (0 for a solid pie wedge, >0 for a donut), `outerRadius`, `startAngle`, `endAngle` (radians, measured **clockwise from 12 o'clock** — D3's radial convention, different from standard math angles). You almost never compute angles by hand — that's `d3.pie()`'s job: it's a **layout**, not a renderer — it converts a flat array of numeric values into an array of arc-descriptor objects (`{startAngle, endAngle, value, index, data}`), where `.data` gives you back your original datum. Feed each descriptor straight into a configured `d3.arc()` to get the wedge's `d` string. `arc.centroid(d)` returns the `[x,y]` midpoint of a wedge, perfect for label placement.

`d3.stack()` follows the identical configure-then-call pattern for stacked bar/area charts: given rows of data and a list of series keys, it returns per-series `[y0, y1]` baseline/top pairs you feed into `d3.area()` per series — the exact accessor pattern repeated one layer up. `d3.symbol()` generates markers (circle, cross, diamond, square, star, triangle) for scatter-plot points, same configure/call idiom again.

### Pitfalls
Shape generators need the **entire array in one call**, not one element per node — so bind with `.datum(data)` (singular, binds one value to one element), never `.data(data)` (which is for joining an array across *multiple* elements and does nothing useful here). Forgetting `.defined()` on the area while setting it on the line leaves a filled polygon dipping through missing values even though the line correctly gaps. Choosing `curveBasis` for data where exact values matter (financial data) visually misrepresents the underlying numbers, since B-splines don't hit the actual points — prefer `curveMonotoneX`/`curveCatmullRom` when you need smooth *and* accurate. Inside a pie/arc context, `d.label` is undefined — you must reach through `d.data.label` since `d3.pie` wraps your original datum. `innerRadius`/`outerRadius` accept accessor functions just like `.x()`/`.y()`, useful for hover-expand effects (`.outerRadius(d => d._hovered ? R+10 : R)`). Forgetting `.nice()` on the y-scale leaves the top data point flush against the chart's edge with no breathing room. SVG paints in document order — draw the area path *before* the line path, or the area (painted second) will cover the line.

**Prove it:** Build a line-plus-area chart over a time scale using accessors and `curveCatmullRom`, with `.defined()` rendering nulls as visible gaps. Then build a donut chart by piping data through `d3.pie` into `d3.arc`, proving the same generator pattern works radially.

---

## Level 7 · Transitions: Animating Between States

**Capability:** You animate with `.transition()`, setting duration/delay/ease, interpolate numeric attributes/styles/path strings, stagger by index, chain via `"end"`, custom-tween non-interpolatable values, animate enter/update/exit distinctly, and respect `prefers-reduced-motion`.

**Cluster:** `.transition()` with duration/delay/ease; built-in easing functions; interpolating attrs/styles/`d` strings; sequential and staggered transitions; `"end"` event; interrupting in-flight transitions; custom `.tween()`; independent enter/update/exit animation; reduced-motion accessibility.

### Teaching

If bars just snap to new heights on a data refresh, the viewer has to do the cognitive work of comparing remembered-state to current-state, bar by bar. If bars *slide* smoothly, growth/shrink/movement transfers information directly through the animation itself — this is **object permanence** applied to graphics, and it's not decoration, it's information design. D3 transitions are first-class citizens of the data join you already know: entering elements announce arrival, updating elements communicate change, exiting elements signal departure, all synchronized.

Calling `.transition()` on a selection creates a **transition object** — same nodes, different pipeline: instead of setting attributes immediately, `.attr()`/`.style()` calls register **tweens**, functions called once per animation frame with a progress value `t ∈ [0,1]`. D3's scheduler (built on `requestAnimationFrame`) drives all active transitions from one shared loop, which is why this is efficient at scale — one rAF loop, not one timer per element.

**Easing** turns linear elapsed-time into a possibly non-linear progress curve — the default `d3.easeCubicInOut` is a gentle S-curve mimicking real-object physics (slow start, fast middle, slow finish). D3's **interpolators** (from `d3-interpolate`) automatically handle numbers, colors (RGB by default — beware muddy mid-transition grays when going blue→red; use `d3.interpolateHcl` explicitly for perceptually uniform color transitions), and SVG transforms. Path `d` strings interpolate via basic string interpolation, which only works correctly if both paths have the same number of commands — otherwise you need a custom tween or a library like `flubber`.

Every transition has a **name** (default: unnamed). A second transition with the *same* name on the same element **interrupts** the first — the element jumps to its current interpolated state and the new transition starts fresh from there. This is *correct, intentional* behavior, not a bug: it handles rapid interaction (a fast-dragged slider) gracefully instead of queueing a backlog. Named transitions (`.transition("update-bars")`) only interrupt same-named transitions, letting you run genuinely concurrent animations on different attributes of the same element.

`duration` and `delay` (both settable as constants or `(datum, index) => ms` functions) are independent — a 100ms delay + 600ms duration finishes at 700ms. **Staggering** — `delay: (d,i) => i * 40` — makes elements animate in sequence left-to-right rather than all at once, directing the eye. The execution order to memorize: (1) `.data()` binds and computes enter/update/exit synchronously; (2) `.join()`/manual handling adds/removes DOM nodes synchronously; (3) `.transition()` registers tweens; (4) the rAF loop runs them asynchronously; (5) the `"end"` event fires per-element on completion.

The critical workflow discipline: **set the enter selection's initial (pre-animation) state synchronously, before calling `.transition()`** — D3 interpolates from whatever the current attribute value is, and if never set it defaults ambiguously. Then merge enter+update and transition to final values together, sharing one `const t = selection.transition().duration(...).ease(...)` object across all three join phases so exits/updates/enters stay synchronized (independently-created transition objects can desync by milliseconds). Exit elements get their own `.transition(t)...remove()` — `.remove()` chained after a transition fires *after* it completes, not instantly.

`.on("end", handler)` fires once **per element**, not once for the whole selection — for "when everything's done," use the Promise-based `transition.end()` instead, which resolves once all elements finish, enabling clean `await` chains. Text content is not smoothly interpolatable — `.text()` inside a transition snaps rather than animates; a counting effect needs a custom `.tween("text", ...)` that writes formatted intermediate numbers each frame.

Accessibility is not optional: check `window.matchMedia('(prefers-reduced-motion: reduce)').matches` and set duration to `0` for those users — this still completes the transition (firing `"end"`, honoring `.remove()`) instantly rather than skipping the whole mechanism, which matters if downstream code depends on transition events.

### Pitfalls
Forgetting to set enter elements' initial state before transitioning causes bars to fly in from `(0,0)` or grow from the wrong place — always set synchronously first, transition second. Calling `.remove()` on exit elements without a transition makes them vanish instantly while everything else animates smoothly — jarring; always `.transition(t)...remove()`. Skipping a key function on `.data()` causes updates to jump to wrong positions whenever data reorders. Creating independent `.transition().duration(600)` calls per sub-selection (rather than one shared transition object) causes visible desync from floating-point timing differences. Animating `.text()` inside a transition just snaps at the start (or end) rather than counting — needs a custom tween. Ignoring interruption isn't itself a bug (D3 handles rapid re-triggering correctly by default) but using *different* transition names for what should be the same sequential update accidentally prevents that correct interruption. Skipping the `prefers-reduced-motion` check is a real accessibility failure, not a nice-to-have — vestibular-disorder users can experience genuine discomfort. Animating `d` path attributes across data changes with different point counts produces visually broken intermediate morphs — either keep point counts stable or use a shape-aware library like `flubber`.

**Prove it:** Animate Level 3's data join so entering bars grow up from the baseline, updating bars ease to new height/position, and exiting bars shrink and fade — all staggered by index so bars animate left to right — gated behind a `prefers-reduced-motion` check that snaps to final state instantly when set.

---

## Level 8 · Interaction: Events, Tooltips, Zoom, and Brushing

**Capability:** You attach `.on()` handlers reading both event and datum, get pointer position with `d3.pointer`, build hover tooltips and a bisector-based crosshair, use `d3-brush` for range selection and `d3-zoom` for pan/semantic zoom, and expand hit targets on thin marks.

**Cluster:** `.on('event', handler)` reading event + datum; `d3.pointer(event, container)`; hover tooltip + bisector crosshair snapping to nearest datum; `d3-brush` for rectangular/1D selection feeding a linked view; `d3-zoom` for pan and semantic zoom; coordinating multiple charts; pointer-events hit targets.

### Teaching

Think of a flight-tracker map: hover a route, a callout appears; drag-select a region, a sidebar filters. D3 achieves this via three collaborating pieces: **event listeners** (`.on('mousemove', (event, d) => ...)` — the handler signature is `(event, d)`, where `d` is the datum bound to that node by the data join, retrieved automatically from `node.__data__`); **pointer position math** (`d3.pointer(event, container)` converts raw viewport coordinates into your SVG's local coordinate space, correctly accounting for any transform — always prefer this over `event.offsetX`, which misbehaves across nested elements and browsers); and **gesture recognizers** (`d3-brush`, `d3-zoom` — reusable behaviors you attach to a group and receive back a selection/transform to apply elsewhere).

For elements *not* part of a data join (an invisible overlay rect drawn purely to catch mouse events), `d` is undefined and you locate position via scale inversion instead. A **bisector** (`d3.bisector(accessor).left`) wraps binary search for finding the nearest datum in a sorted array in O(log n): invert the pointer's pixel x back to a domain value via `xScale.invert(xPixel)`, bisect to find the insertion index, then compare the neighbors at `i-1` and `i` to pick whichever is actually closer. This is how a line-chart crosshair snaps to the nearest real data point rather than interpolating between them.

A crucial, non-obvious detail: you rarely attach `mousemove` directly to a line's `<path>` — its hit region is only the visible stroke itself, so the tooltip flickers the instant the cursor drifts a pixel off the line. The fix is an **invisible overlay `<rect>`** covering the full plot area, `fill:none` with `pointer-events:all` (needed because `fill:none` would otherwise make it transparent to events in some browsers), placed last so it sits on top and catches everything; your handler does the bisector math from there.

**`d3-brush`** (`d3.brushX()`/`brushY()`/`brush()`) installs drag-select listeners on a `<g>`, painting the familiar translucent selection rectangle and adding its own `<rect class="selection">` and handle rects automatically (styleable via CSS). It fires `start`/`brush`/`end` events whose `event.selection` gives `[x0,x1]` in *pixel* coordinates — map these through `xScale.invert` to get real domain values (dates, numbers) ready to filter or re-scale a second, linked chart. Always guard against `event.selection === null` (a plain click without drag).

**`d3-zoom`** (`d3.zoom()`) works the same way, firing `zoom` events with `event.transform` — a `{x, y, k}` object where `k` is the scale factor. The canonical **semantic zoom** pattern (data repositions/rescales rather than the whole SVG stretching) uses `transform.rescaleX(scale)`, which returns a **new**, non-mutating copy of a scale reflecting the current zoom — redraw your axis and paths against this rescaled copy while the original scale (used elsewhere, e.g. by a brush) stays untouched.

A **coordinated view** is nothing more than two charts sharing a piece of state — a domain array, a selected-ID set — updated by one chart's interaction and read by another's redraw function; no framework required for a simple case, just a shared variable and a `redraw()` call. Getting the CSS right matters: `pointer-events:none` on purely decorative elements (crosshair lines) so they don't intercept events meant for the overlay beneath; `pointer-events:all` on the invisible overlay rect so `fill:none` doesn't make it inert.

### Pitfalls
Attaching `mousemove` directly to a `<path>` makes the tooltip flicker off the moment the cursor leaves the narrow stroke — always use an invisible full-area overlay rect instead. Using `event.offsetX` instead of `d3.pointer` breaks under scrolling, nested transforms, or embedded SVG. Once a brush exists on the same element, its own internal overlay rect can block your tooltip's `mousemove` — either place your catcher inside the brush group, or `.raise()` it after `.call(brush)`. A bisector query near the array's edges can index out of bounds — always guard both neighbors (`if (!a) return b; if (!b) return a;`). Attaching both `d3.brushX()` and `d3.zoom()` to the *same* element makes one drag trigger both — use separate elements (a classic "focus + context" layout: brush on a small context chart, zoom on the larger focus chart) or explicit mode-switching. Forgetting `pointer-events:none` on crosshair/decorative elements makes them catch events meant for the overlay, causing flicker or premature `mouseleave`. Always guard `if (!event.selection) return` at the top of a brush handler — a plain click without drag sets `event.selection` to `null`. `scale.invert()` only exists on continuous scales — band/ordinal scales need a manual lookup by comparing pixel position against band edges.

**Prove it:** Add a moving vertical crosshair and floating tooltip to Level 6's line chart, using `d3.bisector` to find the nearest datum to the pointer's x position. Overlay a `d3.brushX` so dragging a region logs the brushed domain to the console — the handoff point where a real dashboard would filter a second linked chart.

---

## Level 9 · Layouts and the SVG / Canvas Decision

**Capability:** You configure a `d3-force` simulation with node/link forces, tick it to convergence, and render interactively. You traverse hierarchical data with `d3.hierarchy` into tree/cluster/partition/treemap/pack layouts. You recognize when SVG's per-node DOM cost becomes a bottleneck and migrate marks to Canvas with quadtree-based hit-testing.

**Cluster:** `d3-force` (nodes, links, `forceManyBody`, `forceCenter`, `forceCollide`, `forceLink`, the tick loop); `d3-hierarchy` layouts (`tree`, `cluster`, `partition`, `treemap`, `pack`) and the descendants/links walk; stack offsets/orders for streamgraphs; the SVG-vs-Canvas performance decision; hit-testing with a quadtree; hybrid SVG+Canvas architecture; `d3-quadtree`.

### Teaching

A **layout** is a city planner, not a construction crew: it computes *where* things should go (`node.x`, `node.y`, or for hierarchies `node.x0/y0/x1/y1`), then hands the numbers back to you to draw with the primitives you already know (select, attr, path generators). This separation means the same underlying data structure can feed a tree, a treemap, or a circle-pack layout with a nearly one-line swap, since your drawing code is already written.

**Force simulation** (`d3.forceSimulation(nodes)`) is a physics engine running on your JS thread: it maintains node objects (and optionally links) and applies registered **forces** — functions that nudge velocities each tick. `d3.forceManyBody()` approximates n-body repulsion/attraction (negative strength repels, positive attracts) using a **Barnes-Hut** approximation via an internal quadtree, for O(n log n) instead of O(n²). `d3.forceCenter(cx,cy)` pulls the whole graph's center of mass toward a point so it doesn't drift off-screen. `d3.forceLink(links)` is a spring holding connected nodes near a target distance. `d3.forceCollide(radius)` prevents overlap. Each timestep is a **tick**; after each, the simulation fires a `"tick"` event you listen to and redraw positions from. **Alpha** is the simulation's "temperature" (0–1) — forces scale with it, and it decays toward `alphaMin` over roughly 300 ticks by default, cooling the layout to rest; you reheat it (e.g. during a user drag) with `simulation.alphaTarget(0.3).restart()`, and must reset `alphaTarget(0)` on drag-end or the simulation never cools. Pinning a node with `d.fx`/`d.fy` overrides the simulation's computed position — always null out *both* together when releasing, or the node stays pinned on one axis forever.

**Hierarchy layouts** (`d3-hierarchy`) all start from `d3.hierarchy(data)`, converting a nested parent-children object into a node structure with `.depth`, `.height`, `.parent`, `.children`, walked via `.descendants()`/`.links()`. Five layouts share this root: `d3.tree()` fills `node.x`/`node.y` for a tidy node-link tree; `d3.cluster()` is the same but aligns leaves at equal depth; `d3.partition()` fills `x0/y0/x1/y1` (a sunburst if rendered in polar coordinates); `d3.treemap()` similarly fills rects, tiled to be proportional to value; `d3.pack()` fills `x/y/r` for nested circle-packing. Crucially, you must call `.sum(accessor)` on the root **before** passing it to a size-based layout (treemap, pack) or every node gets zero area.

`d3.stack()` (technically part of `d3-shape`, conceptually an "algorithm" like the others) takes tabular rows and series keys and returns `[y0,y1]` baseline/top pairs per series per row, fed into `d3.area()` for stacked charts. Choosing `stackOffsetWiggle` + `stackOrderInsideOut` produces the classic **streamgraph**, minimizing visual wiggle — but this requires the input rows to already be sorted by the x key (e.g. time), or bands cross confusingly.

**When to leave SVG.** SVG is retained-mode: every element participates in CSS cascade resolution, layout, hit-testing (the browser walks the DOM tree on every mousemove), and paint/compositor tracking — overhead that's roughly constant per node. The community rule of thumb (subject to change as browsers evolve — verify current guidance): under ~500 nodes, use SVG freely; 500–2,000, profile before deciding; over ~2,000 simultaneously-animated nodes, move the marks layer to Canvas while keeping SVG for axes/labels/legends (low node count, high interactivity value). **Canvas** is immediate-mode: you issue draw calls (`ctx.beginPath()`, `ctx.arc()`, `ctx.fill()`), the browser retains only pixels, and no DOM overhead accumulates — but you lose free hit-testing, CSS styling, and accessibility.

Canvas has no `.closest()` or `pointer-events` — you need a spatial index for hit-testing. `d3.quadtree()` indexes 2D points recursively into quadrants for O(log n) nearest-point queries: build it with `.x()`/`.y()` accessors and `.addAll(nodes)`, then `qt.find(mx, my, radius)` returns the nearest node or `undefined`. Rebuild after each simulation tick if you need live hover during animation (costly at scale — consider rebuilding only every few ticks, or only once the simulation cools/ends). The cleanest large-scale architecture is **hybrid**: Canvas for the heavy marks layer, an absolutely-positioned SVG overlay (`pointer-events:none`) for axes/gridlines/annotations, combining Canvas's performance with SVG's crisp text and CSS theming.

### Pitfalls
Replacing a `links` array without also calling `simulation.force("link").links(newLinks)` and `simulation.nodes(newNodes)` leaves the simulation holding dangling object references. Forgetting to reset `alphaTarget(0)` on drag-end leaves the graph perpetually jiggling. Setting `canvas.width = W` instead of `W * devicePixelRatio` (plus `ctx.scale(dpr,dpr)`) produces blurry rendering on HiDPI screens. Rebuilding the quadtree on every single tick can be too slow for very large n at ~60 ticks/sec — rebuild less frequently, or only after cooling. `d3.pointer(event)` with no second argument defaults to `event.currentTarget`, which misbehaves if the canvas is CSS-scaled but not DPR-scaled — pass the canvas element explicitly. Calling a size-based hierarchy layout before `.sum()` produces zero-area rectangles. `d3.stack().keys([...])` with rows missing some keys produces `NaN` baselines — normalize every row to have every key (`d.a ?? 0`). Forgetting to null out both `fx` and `fy` together leaves a node pinned on one axis. Reaching for SVG `<g>` containers with thousands of children out of habit when you've already moved to Canvas adds nothing but DOM cost — at Canvas scale, all drawing goes through `ctx`, full stop. Streamgraph `stackOrderInsideOut` needs pre-sorted input by the x key or bands visibly cross.

**Prove it:** Build a draggable force-directed graph updating node positions on each `tick`, then re-render the same node set on a `<canvas>` using a `d3-quadtree` to find the hovered node on `mousemove`. Write a brief note on the rough element count where you'd switch from SVG to Canvas — and verify current community guidance against the D3 docs or Observable notebooks rather than relying solely on memory.

---

## Level 10 · Responsive, Reusable Chart Components

**Capability:** You write charts as reusable closures with chainable getter/setter accessors, choose between viewBox-based and ResizeObserver-driven responsiveness, keep render logic separate from configuration, build in accessibility, and integrate cleanly with React/Svelte by consciously choosing DOM ownership.

**Cluster:** The reusable-chart closure pattern; responsive sizing (`viewBox` + CSS vs. ResizeObserver-driven re-render); separating render from configuration for idempotency; accessibility (ARIA roles, `<title>`/`<desc>`, focusable marks, contrast); D3-in-React/Svelte DOM ownership; testing/snapshotting; packaging for reuse.

### Teaching

A one-off chart script is instructions for a specific moment; a **component** is a self-contained object with a public API that can be configured, mounted, updated, and unmounted by code it's never met. The analogy: a guitar amplifier exposes knobs (gain, treble, volume) and one input jack — you never rewire it to get a different sound, and unplugging leaves no hum behind. D3's closure-based reusable chart pattern (Mike Bostock's 2012 "Towards Reusable Charts") is exactly that amplifier.

The pattern: a **factory function** (`function lineChart() { let width = 640; ...; function chart(selection) {...}; chart.width = fn; ...; return chart; }`) closes over private configuration variables ("the knobs") and returns a callable `chart` function exposing chainable getter/setter **accessors**. Every accessor follows one contract: called with no argument, return the current value (getter); called with an argument, set it and return `chart` (setter) — this is what makes `.width(800).height(300).color('#e76f51')` chain. You invoke the chart via `selection.call(myChart)`, which calls `chart(selection)`, which iterates with `selection.each(function(data) { render(d3.select(this), data) })` — giving `render` both the DOM node and its bound datum.

The key to **idempotent** rendering — calling the chart repeatedly on the same container without duplicating DOM — is applying the data-join mental model (L3) to the *structural scaffolding itself*, not just the data marks: `container.selectAll('svg').data([null])`. On first call there's no SVG, so enter creates exactly one; on every subsequent call, the same SVG is found by the update selection and its attributes refresh — nothing is ever created twice. Every structural piece (`g.inner`, `g.x-axis`, the line `<path>`) follows this same `selectAll + data([null]) + enter().append() + merge()` triple.

**Responsiveness** has two strategies. **viewBox scaling**: set a fixed `viewBox="0 0 W H"` plus `preserveAspectRatio` and CSS `width:100%; height:auto` — the browser scales the whole SVG like an `<img>`, zero JS cost, but text and stroke widths scale too (can look too thin/thick at extreme sizes), and a D3 axis computes tick density based on the *coordinate-system* width you declared, not the *rendered CSS* width — at small rendered sizes ticks can overlap unless you measure the actual rendered width and pass it to `.ticks()`. **ResizeObserver-driven re-render**: observe the container, read `contentRect.width` on resize, call `myChart.width(w)` (mutates the closure, returns `chart`), and `.call(chart)` again — because render is idempotent, "calling again" is cheap, and you get full control (fixed text size, fixed stroke width, axes reformat to fit). Debounce to roughly one animation frame (~16ms) to avoid redrawing 60 times/second during a smooth container resize.

**Framework integration** comes down to choosing who owns the DOM. **Option A** — the framework (React/Svelte) owns the DOM; D3 is used only as a pure math library (scales, tick arrays, path-string generators) inside JSX/template markup. This is the approach libraries like Recharts and Nivo take; axes are the awkward part since `d3.axisBottom` mutates a node directly, so you either wrap axis-rendering in a small component using a `ref` + effect, or hand-compute tick positions as JSX. **Option B** — D3 owns the DOM fully inside a `ref`-held container `<div>`; the framework wraps lifecycle only (`useEffect(() => { d3.select(ref.current).datum(data).call(chart) }, [data, ...])` in React; `onMount` + reactive `$:` statements in Svelte, which fits Option B especially naturally). Option B is best for dropping a mature, already-working D3 chart into a framework without rewriting it; the framework's dependency array/reactive statement should mirror exactly what the closure's accessors expose.

**Accessibility is a non-negotiable layer**, not a nice-to-have. Structural ARIA: `svg.attr('role','img').attr('aria-label', text)` plus appended `<title>` (short accessible name) and `<desc>` (longer description) elements, both read by screen readers before SVG content — `role="img"` tells assistive tech to treat the whole SVG as one image rather than traversing children. Focusable marks: `.attr('tabindex', 0).attr('aria-label', d => \`${d.name}: ${d.value}\`)` on individual bars/points lets keyboard users Tab through data, and wiring the same handler to `focus` as to `mouseover` gets keyboard-accessible tooltips nearly free. Never encode meaning with color alone (WCAG 2.1 SC 1.4.1) — pair with shape, texture, or direct labels, and verify contrast ratios (at least 3:1 for large graphical objects) with a tool like WebAIM's checker. Always gate transitions (including *enter*-time animations, easy to forget since they fire on first render too) behind the `prefers-reduced-motion` media query.

**Packaging**: document every accessor with a type, default, and one-line description (a JSDoc block at minimum, an API table for a README); list D3 submodules as `peerDependencies` so consumers' tree-shaking covers chart code too; a headless-DOM test (jsdom/happy-dom) asserting the right count of `<path>`/`<circle>` elements with expected attributes turns the idempotent render into something genuinely unit-testable.

### Pitfalls
Bare `.append()` calls inside the render function (instead of the idempotent selectAll+data([null])+enter+merge triple) duplicate SVGs/groups/paths on every call — test by calling the chart twice on one container and checking for duplicates. Caching a DOM reference (`const svg = container.append('svg')`) in the *outer* factory scope (rather than inside `render()`) breaks the moment the same factory is used on two containers — they'd share one variable and only the last container wins; all DOM references must be derived fresh inside `render()` via the idempotent pattern. Forgetting to `ro.disconnect()` a mounted ResizeObserver on unmount leaks both the observer and the closed-over dataset — always return a cleanup function. In React, an object/array dependency (the raw `data` array, a `margin` object) compared by reference triggers the effect on every parent re-render if not memoized with `useMemo` — a very common accidental infinite-repaint bug. viewBox scaling alone doesn't fix tick-crowding at small rendered widths — still compute `.ticks(Math.floor(renderedCSSWidth / 80))` using the *actual* measured CSS width. Sharing one chart-factory *instance* across two containers (instead of calling the factory twice, `lineChart()` and `lineChart()` again) means a later `.title('New title')` call retroactively changes both containers' next render. Forgetting `prefers-reduced-motion` specifically for *enter*-time animations (paths growing from zero length, circles scaling in) is easy to miss even after handling it for updates.

**Prove it:** Refactor the running chart into a configurable closure exposing chainable accessors — `chart.width(n)`, `chart.height(n)`, `chart.xValue(fn)`, `chart.color(str)` — that re-renders idempotently when called repeatedly on the same container. Hook it to a `ResizeObserver` so it reflows on resize. Add an ARIA `<title>` and make individual marks focusable with visible focus styles. Then drop the same component into a minimal React component via `useEffect` and a `ref`, documenting the DOM-ownership contract as if publishing the chart for a team.

---

## Glossary

**accessor function** — A plain function extracting a value from a datum (`d => d.value`), passed to scales, shape generators, and other helpers so D3 knows what field to read. Separates data shape from rendering logic.

**ambient transform** — A CSS/SVG `transform` on a container `<g>` shifting the coordinate origin for all children. The margin convention uses this to push the plot area inward.

**arc generator** (`d3.arc()`) — Produces `d` string for wedges/rings from `innerRadius`, `outerRadius`, `startAngle`, `endAngle`.

**area generator** (`d3.area()`) — Draws a filled region between a baseline (`y0`) and top-line (`y1`) accessor, plus optional curve.

**ARIA** — W3C standard for annotating elements with roles/labels/states for screen readers (`role="img"`, `aria-label`, `aria-describedby`).

**attrTween** — `transition.attrTween(name, factory)`: animates an attribute via a custom per-frame factory instead of automatic interpolation.

**axis generator** — Function from `d3.axisTop/Bottom/Left/Right(scale)`; when `.call()`ed on a selection, appends/updates the axis DOM.

**band scale** (`d3.scaleBand()`) — Maps discrete categories to evenly spaced pixel bands; `.bandwidth()`, `.paddingInner`, `.paddingOuter`.

**bisector** (`d3.bisector(accessor)`) — Binary search wrapper with `.left`/`.right`, finding insertion index for nearest-datum lookups.

**brush** (`d3.brush()`/`brushX()`/`brushY()`) — Drag-select behavior emitting `start`/`brush`/`end` events with pixel-space `event.selection`.

**Canvas** — Imperative pixel-based `<canvas>` drawing surface; faster than SVG at scale, no retained DOM nodes, no built-in hit-testing.

**charge force** (`d3.forceManyBody()`) — n-body repulsion (negative strength) or attraction (positive), Barnes-Hut approximated via quadtree.

**clip path** — SVG `<clipPath>` masking children to a shape; used to prevent marks overflowing axes during pan/zoom.

**collision force** (`d3.forceCollide(radius)`) — Prevents simulation nodes from overlapping.

**continuous scale** — Any scale mapping a continuous domain to a continuous range (linear, log, power, time, sequential). Contrast ordinal/band.

**coordinate system** — SVG's origin is top-left; y increases downward. Y-scales are typically range-flipped: `.range([height, 0])`.

**curve interpolator** — Object (`curveLinear`, `curveCatmullRom`, `curveStep`, etc.) controlling how a line/area connects points.

**d3-array** — Statistical/array utilities: `min`, `max`, `extent`, `sum`, `mean`, `median`, `group`, `rollup`, `bin`.

**d3-format** — `d3.format(specifier)` returns a number-formatting function (printf-inspired mini-language: padding, precision, prefix, notation).

**d3-interpolate** — `d3.interpolate(a,b)` and typed variants; transitions use these under the hood.

**d3-scale-chromatic** — Sequential/diverging/categorical color schemes (`schemeTableau10`, `interpolateViridis`).

**d3-shape** — Module housing line, area, arc, pie, stack, symbol, link generators, curves.

**d3.pointer(event, container)** — Extracts `[x,y]` pointer position relative to a container, replacing older `d3.mouse`/`d3.touch`.

**data binding / data join** — Associating a datum with a DOM node via `.data()`; computes enter/update/exit sub-selections.

**defined accessor** — `.defined(fn)` on line/area generators; `false` inserts a gap instead of drawing through missing data.

**delay** — `transition.delay(ms)`; time before a transition starts; staggering via `(d,i) => i*20`.

**diverging scale** (`d3.scaleDiverging(interpolator)`) — Continuous domain with a meaningful midpoint mapped to diverging output.

**domain / range** — A scale's input space / output space.

**easing** — Function remapping linear animation progress to a non-linear curve (`easeCubicInOut`, `easeElasticOut`, `easeLinear`).

**enter / update / exit selection** — The three sub-selections of a data join: new data w/o element, matched data+element, element w/o data.

**general update pattern** — The bind→enter→exit→update workflow; `.join()` encapsulates it in one call.

**gridline** — Reference line at each tick position, produced via an axis generator with large negative `tickSize` and empty `tickFormat`.

**hierarchy** (`d3.hierarchy(data)`) — Converts nested data into a node structure with `depth`/`height`/`parent`/`children`/`value`.

**inner/outer radius** — Arc generator's distance from center to inner/outer edge.

**interpolation** — Computing intermediate values as `t` sweeps 0→1; underlies all transitions.

**join** (`selection.join(...)`) — High-level method executing the full enter/update/exit cycle in one call.

**key function** — Second arg to `.data(array, keyFn)`; returns a string identity so D3 matches by identity, enabling object constancy.

**linear scale** (`d3.scaleLinear()`) — Continuous, proportional domain→range mapping.

**line generator** (`d3.line()`) — Produces a `d` path string from `.x()`/`.y()` accessors and a curve.

**link (shape)** — `linkHorizontal()`/`linkVertical()`: smooth Bézier curves connecting nodes in tree/network diagrams.

**log scale** (`d3.scaleLog()`) — Logarithmic transform before mapping; domain must not cross zero.

**margin convention** — Standard pattern of reserving pixel margins, computing an inner plot area, and translating a `<g>` by `(margin.left, margin.top)`.

**merge** — `enterSelection.merge(updateSelection)`; combines two selections for shared subsequent operations.

**node (force simulation)** — Object in the nodes array; simulation mutates `x`,`y`,`vx`,`vy`,`fx`,`fy` in place over ticks.

**object constancy** — The principle that a datum's visual mark stays the same DOM element across updates, enabling smooth tracked animation; requires a key function.

**ordinal scale** (`d3.scaleOrdinal()`) — Discrete input to discrete output lookup, most commonly for color.

**pack layout** (`d3.pack()`) — Hierarchy layout positioning circles proportional to value, nested inside parent circles.

**path `d` attribute** — The move/line/curve/arc command string defining an SVG `<path>`'s shape.

**pie generator** (`d3.pie()`) — Converts values into arc-descriptor objects (`startAngle`/`endAngle`/`data`) for feeding to `d3.arc()`.

**point scale** (`d3.scalePoint()`) — Like band scale but positions a single point per category with zero bandwidth.

**power scale** (`d3.scalePow()`/`scaleSqrt()`) — Maps via `x^k`; sqrt (k=0.5) keeps circle *areas* proportional to data.

**prefers-reduced-motion** — Media query signaling reduced-animation preference; charts should zero transition durations accordingly.

**quadtree** (`d3.quadtree()`) — 2D spatial index for fast nearest-neighbor/region queries; used internally by charge force and for Canvas hit-testing.

**range** — A scale's output space (pixels, or a color/interpolator).

**reusable chart pattern** — Closure-based chart with chainable getter/setter accessors (Bostock's convention).

**ResizeObserver** — Browser API firing on element size change; drives responsive re-renders.

**scale** — Function mapping domain values to range values; the central data→pixel abstraction.

**selection / selectAll** — D3's core wrapper object around one/all matching DOM nodes, exposing chainable read/write methods.

**sequential scale** (`d3.scaleSequential(interpolator)`) — Continuous numeric domain to continuous color output.

**shape generator** — Any function producing path data from arrays: line, area, arc, link, symbol, stack.

**stack** (`d3.stack()`) — Computes stacked baseline/top-line `[y0,y1]` pairs per series for stacked charts; configurable offset/order.

**symbol** (`d3.symbol()`) — Generates markers (circle, cross, diamond, square, star, triangle, wye) for scatter plots.

**threshold scale** (`d3.scaleThreshold()`) — Maps a continuous domain to discrete outputs via explicit breakpoints.

**tick / tick format / tick loop** — An axis's per-value mark+label; the formatting function for its label; the internal step-loop of a force simulation.

**time scale** (`d3.scaleTime()`) — Linear scale over JS `Date` objects, handling calendar irregularities; `scaleUtc()` is the UTC variant.

**tooltip** — Overlay (div or SVG group) near the cursor showing hovered-datum detail.

**transition** (`selection.transition()`) — Creates an animated change to new attribute/style values over a duration and easing curve.

**tree / treemap layout** — `d3.tree()` assigns x/y for a node-link diagram (`cluster()` aligns leaves); `d3.treemap()` recursively subdivides a rectangle by value.

**tween** — Custom per-frame interpolation factory: `(d,i,nodes) => t => value`.

**update selection** — DOM elements matched to new data in a join; retain data binding, target for attribute/transition updates.

**viewBox** — SVG attribute defining coordinate system + aspect ratio independent of rendered pixel size; enables responsive scaling.

**zoom / zoom transform** (`d3.zoom()`) — Pan/zoom behavior; the transform object `{x,y,k}` (translation + scale factor), applied via `rescaleX`/`rescaleY` to keep axes readable.
