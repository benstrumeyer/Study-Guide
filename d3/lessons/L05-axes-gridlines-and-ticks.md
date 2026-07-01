# Axes, Gridlines, and Ticks
> **Reference frames are not decorations**: An axis is a generator that draws the human-readable scaffold your scale already knows about — you just have to call it on a group.

**Tier:** Intermediate  ·  **Lesson handle:** Attach a formatted left axis and bottom axis to the rung-4 chart by appending a `<g>`, positioning it with a `transform`, and calling the axis generator on it — then derive subtle gridlines from the same scale.

---

## Intuition

Imagine you hand someone a scatter plot with no numbers on either edge. The dots are perfectly positioned — your scale math is correct — but the viewer has no idea what values they represent. The chart is mute.

An axis is the legend of space. It translates screen coordinates back into data units so the viewer's eye can move between the visual mark and a quantity. D3's axis module is a *generator*: a function that, when called against a group element, stamps the full visual apparatus of an axis — the domain line, tick marks, and tick labels — directly into the DOM, using the scale you already built in rung 4.

The analogy that makes this click: think of a ruler. The ruler does not contain the measurement; the measurement lives in the object being measured. The ruler is the reference device you hold alongside. In D3, your scale is the measurement system. The axis generator is the ruler you attach to the edge of your chart. You built the scale; the axis generator just prints the markings.

This lesson has two payoffs. First, you will see that axes are *called*, not returned — the function mutates a group element rather than returning a string or node. That calling convention surprises almost every beginner. Second, you will discover that gridlines are not a separate concept; they are an axis with very long ticks, pointed inward. Once you understand that, you will never reach for a gridline plugin again.

---

## What's Actually Happening

### The axis generator object

`d3.axisBottom(scale)`, `d3.axisLeft(scale)`, `d3.axisTop(scale)`, and `d3.axisRight(scale)` each return a *function object* — not a DOM node, not a string, not a promise. The four variants differ only in where they place tick labels and which direction the ticks point:

| Generator       | Domain line orientation | Ticks point | Labels sit |
|-----------------|------------------------|-------------|------------|
| `axisBottom`    | horizontal             | downward    | below line |
| `axisTop`       | horizontal             | upward      | above line |
| `axisLeft`      | vertical               | leftward    | left of line |
| `axisRight`     | vertical               | rightward   | right of line |

When you *call* that generator against a selection — `selection.call(axis)` — D3 executes the generator with the selected element as `this`. The generator then appends or updates `<line>`, `<text>`, and `<path>` elements inside that group. Every subsequent call to `selection.call(axis)` re-renders the axis in place, which is why axes redraw cleanly when you update the scale and call again (essential for transitions in rung 7).

### What lives inside an axis group

After a call, the `<g>` you passed in contains exactly:

```
<g class="axis">            ← the group you provided
  <path class="domain" />   ← the long baseline
  <g class="tick">          ← one per tick
    <line />                ← the tick mark itself
    <text />                ← the tick label
  </g>
  ...more tick groups...
</g>
```

D3 gives the outer group a class of `"axis"` and each inner group a class of `"tick"`. You can target any of these with CSS. The `.domain` path is styled separately from `.tick line`. This structure is stable across D3 versions — your CSS will survive upgrades.

### Positioning with transform

Scales map data to pixel space, but pixel space starts at `(0, 0)` in the top-left corner of your SVG. The bottom axis belongs at the *bottom* of the chart area, not at `y = 0`. You position the axis group by setting a `transform` attribute:

```js
svg.append("g")
  .attr("transform", `translate(0, ${height})`)
  .call(d3.axisBottom(xScale));
```

For the left axis you still need a horizontal offset of `marginLeft` if your SVG coordinate origin is at the SVG edge rather than the chart area. Using the margin convention from rung 4:

```js
// Inner chart area group already offset by (marginLeft, marginTop)
chartArea.append("g")
  .call(d3.axisLeft(yScale));  // No extra transform needed — already at left edge of chart area
```

If you did *not* use a chart-area group, you write `translate(${marginLeft}, 0)` explicitly for the left axis. Either convention is fine; the margin convention from rung 4 just makes the inner-group approach cleaner.

### Tick control

Three methods configure how many ticks appear and what they say.

**`.ticks(count)`** — a *suggestion*, not a command. D3 passes the count to the scale's `.ticks()` method, which returns "nice" values (round numbers, clean date intervals). The scale decides the final count. If you want exactly five ticks labeled 0, 25, 50, 75, 100 you use `.tickValues([0, 25, 50, 75, 100])` instead.

**`.tickValues(array)`** — overrides the scale's tick selection entirely. Useful when you have known breakpoints (a threshold, a target value, a specific date).

**`.tickFormat(formatter)`** — controls the label string. You can pass any function `value => string`. The two formatters you will reach for most are:

- `d3.format(specifier)` for numbers (from the `d3-format` module)
- `d3.timeFormat(specifier)` for dates (from the `d3-time-format` module)

Both return a function, so you pass them directly:

```js
axis.tickFormat(d3.format(",.0f"));       // 1,234,567
axis.tickFormat(d3.format(".1%"));         // 73.4%
axis.tickFormat(d3.timeFormat("%b %Y"));   // Jun 2025
```

The format mini-language used by `d3.format` follows a standard specification — check the current d3-format docs for the full syntax, since specifiers are extensive.

**`.tickSize(inner, outer)`** — controls tick length in pixels. The *inner* size is how long each tick mark is; the *outer* size controls the two end ticks on the domain line (usually set to `0` to suppress the extra marks at the edges). Default inner size is `6`. Negative values point ticks inward — which is the trick behind gridlines.

**`.tickSizeOuter(0)`** — a convenience for the common need to suppress the end-cap ticks without touching the inner size.

### Gridlines: an axis with very long inner ticks

A horizontal gridline spanning the full chart width is exactly a left-axis tick with `tickSize` set to `-width` (negative so it points rightward into the chart). You create them by making a *second* axis generator from the same scale and calling it on a *second* group:

```js
// Gridlines group — drawn before data so they sit behind marks
chartArea.append("g")
  .attr("class", "gridlines")
  .call(
    d3.axisLeft(yScale)
      .tickSize(-chartWidth)      // extend lines all the way across
      .tickFormat("")             // no labels — we already have an axis
  );
```

The resulting `<line>` elements span the chart horizontally. You then style them in CSS to be subtle — light gray, dashed, low opacity — so they guide the eye without competing with the data.

This reuse pattern is important: you never maintain separate gridline data. If the scale changes (data update, resize), calling the gridlines generator again automatically regenerates the lines at the correct positions.

### The domain path and tick styling

D3 generates the domain line as a `<path class="domain">` element. Many design systems want to hide it (when the chart background provides visual separation) or restyle it (thinner, different color). You can suppress it entirely:

```css
.axis .domain { display: none; }
```

Or target ticks specifically:

```css
.axis .tick line {
  stroke: #ccc;
  stroke-dasharray: 2,2;
}
.axis .tick text {
  fill: #555;
  font-size: 11px;
}
```

Because the tick groups have class `"tick"`, you can also use D3 selections after the axis call to post-process specific ticks (for example, to bold a zero line or color a threshold tick differently).

---

## The Workflow (copy this)

This procedure attaches axes and gridlines to the chart you built in rung 4. Steps reference the margin convention group setup from that lesson.

**1. Confirm your scale variables are in scope.**

You need `xScale`, `yScale`, `chartWidth`, and `chartHeight` (the inner dimensions after margins). These came from rung 4.

```js
const margin = { top: 20, right: 20, bottom: 40, left: 60 };
const width  = 800;
const height = 500;
const chartWidth  = width  - margin.left - margin.right;
const chartHeight = height - margin.top  - margin.bottom;
```

**2. Create the SVG and inner chart-area group (rung-4 pattern).**

```js
const svg = d3.select("#chart")
  .append("svg")
  .attr("width",  width)
  .attr("height", height);

const g = svg.append("g")
  .attr("transform", `translate(${margin.left}, ${margin.top})`);
```

All axis and data elements go inside `g`.

**3. Draw gridlines first (so they sit behind data).**

```js
// Horizontal gridlines from the y scale
g.append("g")
  .attr("class", "gridlines")
  .call(
    d3.axisLeft(yScale)
      .tickSize(-chartWidth)
      .tickFormat("")
      .ticks(5)
  );
```

**4. Attach the left (y) axis.**

```js
g.append("g")
  .attr("class", "axis axis--y")
  .call(
    d3.axisLeft(yScale)
      .ticks(5)
      .tickFormat(d3.format(",.0f"))   // e.g. 1,200 not 1200
      .tickSizeOuter(0)
  );
```

No `transform` is needed here because `g` is already at `(marginLeft, marginTop)` and the left axis renders at `x = 0` of the group.

**5. Attach the bottom (x) axis.**

```js
g.append("g")
  .attr("class", "axis axis--x")
  .attr("transform", `translate(0, ${chartHeight})`)
  .call(
    d3.axisBottom(xScale)
      .ticks(6)
      .tickFormat(d3.timeFormat("%b '%y"))  // if x is a date scale
      .tickSizeOuter(0)
  );
```

The `transform` pushes it to the bottom of the chart area.

**6. Add axis labels (optional but important for standalone charts).**

Axis labels ("Revenue (USD)", "Date") are plain `<text>` elements, not part of the axis generator. Append them manually:

```js
// Y axis label
g.append("text")
  .attr("class", "axis-label")
  .attr("transform", "rotate(-90)")
  .attr("x", -chartHeight / 2)
  .attr("y", -margin.left + 14)
  .attr("text-anchor", "middle")
  .text("Revenue (USD)");

// X axis label
g.append("text")
  .attr("class", "axis-label")
  .attr("x", chartWidth / 2)
  .attr("y", chartHeight + margin.bottom - 4)
  .attr("text-anchor", "middle")
  .text("Date");
```

**7. Style with CSS.**

```css
.gridlines .tick line {
  stroke: #e0e0e0;
  stroke-dasharray: 3,3;
}
.gridlines .domain { display: none; }

.axis .domain { stroke: #999; }
.axis .tick line { stroke: #999; }
.axis .tick text { fill: #444; font-family: sans-serif; font-size: 12px; }
```

**8. Verify the output.**

Open in a browser. Check:
- Left axis labels are not clipped (increase `margin.left` if they are).
- Bottom labels are not clipped (increase `margin.bottom` if they are).
- Gridlines reach the right edge.
- No tick label overlaps another.

---

## Produce the Artifact

Below is a complete, self-contained example. It builds on a fictional monthly revenue dataset and applies every concept from this lesson. Paste it into an HTML file and open it in a browser.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>L05 — Axes, Gridlines, and Ticks</title>
  <style>
    body { font-family: sans-serif; background: #fafafa; }

    /* Gridlines: subtle, dashed */
    .gridlines .tick line {
      stroke: #ddd;
      stroke-dasharray: 4 3;
    }
    .gridlines .domain { display: none; }

    /* Axes */
    .axis .domain { stroke: #aaa; }
    .axis .tick line { stroke: #aaa; }
    .axis .tick text { fill: #444; font-size: 12px; }

    /* Axis labels */
    .axis-label {
      fill: #333;
      font-size: 13px;
      font-weight: 600;
    }

    /* Data bars */
    .bar { fill: steelblue; }
    .bar:hover { fill: #2a6496; }
  </style>
</head>
<body>
  <svg id="chart"></svg>

  <!-- Load D3 from CDN — verify the current version tag at d3js.org -->
  <script src="https://cdn.jsdelivr.net/npm/d3/dist/d3.min.js"></script>
  <script>
  // -----------------------------------------------------------
  // 1. Data
  // -----------------------------------------------------------
  const data = [
    { month: new Date(2024,  0, 1), revenue: 42000 },
    { month: new Date(2024,  1, 1), revenue: 53500 },
    { month: new Date(2024,  2, 1), revenue: 61200 },
    { month: new Date(2024,  3, 1), revenue: 58900 },
    { month: new Date(2024,  4, 1), revenue: 74300 },
    { month: new Date(2024,  5, 1), revenue: 89100 },
    { month: new Date(2024,  6, 1), revenue: 95400 },
    { month: new Date(2024,  7, 1), revenue: 102700 },
    { month: new Date(2024,  8, 1), revenue: 88600 },
    { month: new Date(2024,  9, 1), revenue: 76200 },
    { month: new Date(2024, 10, 1), revenue: 91500 },
    { month: new Date(2024, 11, 1), revenue: 113000 },
  ];

  // -----------------------------------------------------------
  // 2. Dimensions (margin convention from rung 4)
  // -----------------------------------------------------------
  const margin = { top: 30, right: 30, bottom: 55, left: 80 };
  const totalW = 780;
  const totalH = 440;
  const cW = totalW - margin.left - margin.right;  // chart width
  const cH = totalH - margin.top  - margin.bottom; // chart height

  const svg = d3.select("#chart")
    .attr("width",  totalW)
    .attr("height", totalH);

  // Inner group — all chart content lives here
  const g = svg.append("g")
    .attr("transform", `translate(${margin.left},${margin.top})`);

  // -----------------------------------------------------------
  // 3. Scales (rung 4)
  // -----------------------------------------------------------
  const xScale = d3.scaleBand()
    .domain(data.map(d => d.month))
    .range([0, cW])
    .padding(0.25);

  const yScale = d3.scaleLinear()
    .domain([0, d3.max(data, d => d.revenue) * 1.1])
    .range([cH, 0])
    .nice();                   // .nice() rounds the domain to clean values

  // -----------------------------------------------------------
  // 4. Gridlines — drawn BEFORE bars so they sit behind
  // -----------------------------------------------------------
  g.append("g")
    .attr("class", "gridlines")
    .call(
      d3.axisLeft(yScale)
        .tickSize(-cW)         // lines extend full width, pointing right
        .tickFormat("")        // no labels on gridlines
        .ticks(6)
    );

  // -----------------------------------------------------------
  // 5. Bars (data join from rung 3)
  // -----------------------------------------------------------
  g.selectAll(".bar")
    .data(data)
    .join("rect")
      .attr("class", "bar")
      .attr("x",      d => xScale(d.month))
      .attr("y",      d => yScale(d.revenue))
      .attr("width",  xScale.bandwidth())
      .attr("height", d => cH - yScale(d.revenue));

  // -----------------------------------------------------------
  // 6. Left axis
  // -----------------------------------------------------------
  g.append("g")
    .attr("class", "axis axis--y")
    .call(
      d3.axisLeft(yScale)
        .ticks(6)
        .tickFormat(d3.format("$,.0f"))  // $42,000
        .tickSizeOuter(0)
    );

  // Left axis label
  g.append("text")
    .attr("class", "axis-label")
    .attr("transform", "rotate(-90)")
    .attr("x", -cH / 2)
    .attr("y", -margin.left + 16)
    .attr("text-anchor", "middle")
    .text("Monthly Revenue");

  // -----------------------------------------------------------
  // 7. Bottom axis
  // -----------------------------------------------------------
  g.append("g")
    .attr("class", "axis axis--x")
    .attr("transform", `translate(0,${cH})`)
    .call(
      d3.axisBottom(xScale)
        // xScale is a band scale; supply tick values explicitly
        // because band scales don't have a native .ticks() method
        .tickValues(xScale.domain())
        .tickFormat(d3.timeFormat("%b"))  // "Jan", "Feb", …
        .tickSizeOuter(0)
    );

  // Bottom axis label
  g.append("text")
    .attr("class", "axis-label")
    .attr("x", cW / 2)
    .attr("y", cH + margin.bottom - 10)
    .attr("text-anchor", "middle")
    .text("Month (2024)");
  </script>
</body>
</html>
```

When you open this file you should see:

- A bar chart with twelve monthly bars in steelblue.
- A left axis with dollar-formatted labels (`$42,000`) and no outer tick caps.
- Horizontal dashed gridlines aligned with the y-axis ticks, sitting behind the bars.
- A bottom axis showing abbreviated month names.
- Axis labels identifying both dimensions.

---

## Pitfalls

### Pitfall 1: Calling the axis directly instead of through `.call()`

**Wrong:**
```js
d3.axisLeft(yScale)(g);          // works, but unconventional and fragile
```

**Right:**
```js
g.call(d3.axisLeft(yScale));
```

`.call(fn)` passes the selection as the first argument to `fn` and returns the selection for further chaining. The direct invocation technically works but breaks chaining and surprises collaborators.

---

### Pitfall 2: Forgetting the transform on the bottom axis

Without `translate(0, ${chartHeight})`, the bottom axis renders at `y = 0` — the top of the chart area — overlapping your data. Every `axisBottom` needs a transform to push it down. `axisLeft` does *not* need an x-offset if you are already inside a margin-offset group.

---

### Pitfall 3: Axis labels clipped by the SVG

If tick labels are cut off at the edges, the SVG `viewBox` or dimensions are too tight. The fix is to increase the relevant margin and recompute `chartWidth` / `chartHeight`. Never reduce font size as the first response — first check whether the margin is adequate for the expected label widths.

**Rule of thumb margins:**
- Left axis with dollar amounts: at least 60–70 px.
- Bottom axis with rotated dates: at least 50–60 px.
- Top/right with no labels: 20–30 px for breathing room.

---

### Pitfall 4: Band scales and `.ticks(n)` on the bottom axis

`scaleBand` does not implement the `.ticks()` protocol that continuous scales use. If you call `.ticks(6)` on an axis backed by a band scale, D3 ignores it silently and shows all domain values. For a dense band scale (many categories), you must explicitly pass `.tickValues(subset)` to reduce crowding:

```js
// Show every other month
.tickValues(xScale.domain().filter((d, i) => i % 2 === 0))
```

---

### Pitfall 5: Gridlines have a visible domain line

After calling the gridlines axis, you will notice a short vertical line at `x = 0` — the domain path. Suppress it:

```css
.gridlines .domain { display: none; }
```

Or in D3:
```js
g.select(".gridlines .domain").remove();
```

Either works; the CSS approach is more maintainable.

---

### Pitfall 6: Overlapping x-axis labels

When the x domain has many values and labels are long, they collide. Two solutions:

**Rotate labels** — apply a transform after the axis call:
```js
const xAxis = g.append("g")
  .attr("class", "axis axis--x")
  .attr("transform", `translate(0,${cH})`)
  .call(d3.axisBottom(xScale).tickSizeOuter(0));

xAxis.selectAll("text")
  .attr("transform", "rotate(-40)")
  .attr("text-anchor", "end")
  .attr("dx", "-0.5em")
  .attr("dy", "0.15em");
```

**Truncate labels** — pass a formatting function that shortens strings:
```js
.tickFormat(d => d.length > 10 ? d.slice(0, 9) + "…" : d)
```

---

### Pitfall 7: Re-calling an axis appends duplicate elements

When you update data and call the axis generator again on the same group, D3 performs a data join internally and *updates* existing tick elements rather than appending new ones. This is safe and correct. What is *not* safe is appending a brand-new `<g>` for every update. Append axis groups once at setup; call `.call(axis)` again on the *same* stored selection for updates.

```js
// Setup — store the selection
const yAxisG = g.append("g").attr("class", "axis--y");

// Initial draw
yAxisG.call(d3.axisLeft(yScale).ticks(6));

// Later — data changes, scale domain updated, redraw axis
yAxisG.call(d3.axisLeft(yScale).ticks(6));  // mutates in place, no duplicates
```

---

### Pitfall 8: Using `.ticks()` as if it returns exact count

`axis.ticks(n)` is a *hint*. D3 will choose the nearest "clean" tick count that produces round numbers. If you need the exact tick count and exact values, use `.tickValues([...])`. If you need the exact count but want the values auto-generated, you can ask the scale: `yScale.ticks(n)` returns an array you can inspect and then pass to `.tickValues()`.

---

## Terms Used

**Axis generator**
A function returned by `d3.axisBottom()`, `d3.axisLeft()`, etc. When called on a selection via `.call()`, it stamps `<line>`, `<text>`, and `<path>` elements representing the axis into the selected group.

**`.call(fn)`**
A D3 selection method that invokes `fn` with the selection as its first argument, then returns the selection unchanged. Used to trigger side-effectful generators (axes, brushes, zooms) while preserving the method chain.

**Domain path**
The `<path class="domain">` element an axis generator appends. It draws the long baseline of the axis (the horizontal line for a bottom axis, vertical for a left axis). Often suppressed via CSS for minimalist charts.

**Tick**
A small perpendicular mark on an axis, accompanied by a label, that indicates a specific data value. Each tick is wrapped in a `<g class="tick">` group containing a `<line>` and a `<text>`.

**`.ticks(count)`**
An axis configuration method that passes a suggested tick count to the underlying scale. The scale chooses the nearest clean interval; the count is not guaranteed.

**`.tickValues(array)`**
An axis configuration method that explicitly sets the positions and labels of ticks, bypassing the scale's tick-generation algorithm entirely.

**`.tickFormat(formatter)`**
An axis configuration method that controls how tick values are converted to label strings. Accepts any `value => string` function.

**d3.format(specifier)**
A function factory from the `d3-format` module that returns a number-formatting function. The specifier is a compact string like `"$,.2f"` (dollar, comma-separated, two decimal places).

**d3.timeFormat(specifier)**
A function factory from the `d3-time-format` module that returns a date-formatting function. The specifier uses strftime-style tokens like `"%b %Y"` for "Jun 2025".

**`.tickSize(size)`**
Sets the length of tick marks in pixels. Negative values extend in the opposite direction of the labels — the mechanism behind gridlines.

**`.tickSizeOuter(size)`**
Sets the length of the two outer tick marks (at the start and end of the domain). Commonly set to `0` to suppress them.

**Gridlines**
Horizontal or vertical reference lines drawn across the chart area. In D3 they are produced by an axis generator with a large negative `tickSize` and an empty `tickFormat`, so the tick lines extend across the chart while labels are suppressed.

**Margin convention**
The pattern (established in rung 4) of computing inner chart dimensions by subtracting margins from total SVG dimensions, then placing all chart content in a `<g>` offset by `(marginLeft, marginTop)`. Axes slot naturally into this coordinate system.

**`.nice()`**
A scale method (not an axis method) that expands the scale domain to round values. Call it on the scale before passing the scale to an axis to ensure the axis range starts and ends at clean numbers.

---

## Going Deeper

**Formatting specifics.** The `d3-format` mini-language is rich: SI prefixes (`"~s"` turns `1200000` into `"1.2M"`), percentages, padding, alignment. Read the format specification in the current d3-format README; the full syntax is too large for this lesson.

**Time formatting and parsing.** `d3-time-format` has a companion `d3.timeParse` for parsing strings into `Date` objects. When your data arrives as ISO strings you will use `timeParse` on the way in and `timeFormat` on the way out to axes.

**Conditional tick styling.** After calling an axis, the tick groups are selectable. You can highlight a threshold:

```js
axisG.selectAll(".tick")
  .filter(d => d === 0)
  .select("line")
  .attr("stroke", "black")
  .attr("stroke-width", 2);
```

This pattern — call the axis, then post-process selected ticks — is the idiomatic way to emphasize specific values without forking the generator.

**Responsive axes.** When the chart resizes, you update the scale ranges and call the axis generators again on their stored `<g>` selections. Rung 10 covers the full responsive component pattern, but the axis redraw mechanism is already in place from what you learned here.

**Next rung — Shape generators.** You now have a chart with a proper reference frame. Rung 6 fills that frame with path-based geometries: line charts, area charts, and pies. The key concept is the *accessor* pattern — generators that are configured with functions describing how to pull x, y, and value fields from your data objects — which mirrors the scale accessor pattern you just practiced with `tickFormat`.

---

*Lesson L05 of 10 — D3.js: Data-Driven Documents*
