# Scales: Mapping Data to Pixels
> **The unit translator**: Scales are pure functions that convert data values into screen coordinates — and back — so you never hard-code a pixel again.

**Tier:** Novice  ·  **Lesson handle:** Replace every hardcoded coordinate from rung 3's bar chart with a band scale for the categories and a linear scale for the values, and add the margin convention so the drawing area has room for labels.

---

## Intuition

Imagine you are a cartographer given a satellite photograph of a country 3,000 kilometres wide. Your paper is 30 centimetres wide. Every feature on that photograph needs to land somewhere on your paper, and the rule that converts "3,000 km real world" into "30 cm paper" is your **scale**. The rule is simple — divide by 100,000 — but without it, every single measurement you make would require you to do that division by hand, every time, scattered across your code.

D3 scales are that cartographic rule, promoted to a first-class object.

They take two descriptions: the **domain** (the world the data lives in — "0 to 1,000 units sold") and the **range** (the world you are drawing in — "0 to 480 pixels"). Once you hand those in, the scale is a function you call with any data value and receive the pixel coordinate back. That is it. No arithmetic anywhere else in your chart code.

The power becomes obvious the moment your data changes. If next week sales peak at 1,200, you update the domain in one place and every bar, axis, gridline, and annotation that uses that scale corrects itself automatically. The magic is not special — it is just the ordinary magic of removing repeated calculations into a single named function.

D3 provides a family of scales because "map X to Y" has many flavours: continuous numeric data, calendar time, logarithmic data, categorical labels, and colour. Each scale family handles the math appropriate to its type while exposing the same basic interface: call it with a domain value, get back a range value.

---

## What's actually happening

### Domain and range

Every scale is created with two descriptions:

- **Domain**: the extent of your input data. For a dataset of monthly temperatures ranging from −5 to 38 degrees, the domain is `[−5, 38]`.
- **Range**: the extent of your output. If your chart's plot area is 400 pixels tall and you want zero at the bottom (SVG y increases downward), the range is `[400, 0]`.

The scale interpolates between those endpoints. For continuous scales, points between the domain bounds map to proportionally interpolated range values. For ordinal scales (categories), there is no interpolation — each discrete input maps to one discrete output.

### The scale families

**`d3.scaleLinear()`** is the workhorse. It maps numbers to numbers along a straight line. If the domain is `[0, 100]` and the range is `[0, 500]`, then `scale(50)` returns `250`. Use it for quantities that grow arithmetically: counts, temperatures, percentages.

**`d3.scaleTime()`** is a linear scale that understands JavaScript `Date` objects in its domain. It handles daylight-saving time, leap years, and formatting for you. Use it whenever your x-axis is a timeline.

**`d3.scaleLog()`** applies a logarithmic transformation before the linear mapping. Values near zero are spread out; large values are compressed. Use it when your data spans multiple orders of magnitude — populations of cities, earthquake magnitudes, financial data where a 1 % change at $1 and a 1 % change at $1,000 are equally meaningful.

**`d3.scaleSqrt()`** is a power scale with exponent 0.5. Its canonical use is encoding quantitative data as the **area** of a circle rather than its radius. Because area grows as the square of radius, naively mapping a value to radius produces visually misleading circles — a value twice as large appears four times as big. A square-root scale corrects that. Set `.exponent(0.5)` explicitly (or just use `scaleSqrt`) and map data to radius; the areas will be proportional to the data.

**`d3.scaleBand()`** is for categorical data along a spatial axis — the x-axis of a bar chart where each bar belongs to a labelled category. You give it an array of category names as the domain and a pixel range. It divides the range into equal bands, one per category, with optional padding between and around them. It returns not a single pixel but the left edge of the band; use `.bandwidth()` to learn the band's width.

**`d3.scalePoint()`** is like `scaleBand` but places a single point at the centre of each band rather than allocating a full band width. Use it for dot plots and line charts with categorical x-axes where each category is a tick, not a bar.

**`d3.scaleOrdinal()`** maps discrete domain values to discrete range values, with no concept of spatial ordering. Its most common use is colour: map category names to a palette of hex strings. If the domain has more values than the range, it cycles through the range.

**`d3.scaleSequential()`** and **`d3.scaleDiverging()`** map a continuous numeric domain to a colour interpolator. They are used for heatmaps and choropleth maps where a number should become a colour smoothly.

```js
const color = d3.scaleSequential()
  .domain([0, 100])
  .interpolator(d3.interpolateViridis);

color(72); // → "rgb(94, 201, 98)" — a color string ready for .attr("fill", ...)
```

### `.nice()`

Calling `.nice()` on a continuous scale expands the domain outward to round numbers. If your data's max is 973, `nice()` will push the domain to 1,000. This makes axes look human rather than clipped at an awkward value. Call it after you set the domain, before you use the scale.

### `.clamp()`

By default, a scale is not bounded: pass a value outside the domain and it will extrapolate beyond the range. `.clamp(true)` prevents this — any out-of-domain input is clamped to the nearest domain boundary before mapping. This is useful when user interaction (dragging, zooming) might produce coordinates outside your data's extent.

### `.invert()`

Continuous scales support `.invert(pixelValue)` which runs the mapping in reverse: give it a pixel coordinate, get back the data value. This is how you implement interaction — when the mouse moves to pixel 230, `xScale.invert(230)` tells you which date or quantity that corresponds to. Band scales and ordinal scales do not have an invert because their mapping is not one-to-one in the same way.

### Band scale padding

`scaleBand` accepts two kinds of padding:

- **Inner padding** (`.paddingInner(ratio)`, 0 to 1): the gap between bands as a proportion of the step (band width + gap). At `0.1`, 10 % of each step is gap.
- **Outer padding** (`.paddingOuter(ratio)`): the margin before the first and after the last band, as a proportion of the step.
- **`.padding(ratio)`**: shorthand that sets both inner and outer to the same value.

The bandwidth — the actual width each bar occupies — shrinks as padding grows. Access it with `xScale.bandwidth()`.

### The margin convention

SVG's coordinate origin is the top-left corner. A naive chart that maps data to the full SVG width and height will draw bars edge-to-edge with no room for axis labels, tick marks, or titles. The margin convention fixes this by reserving explicit pixel margins on each side and computing a smaller inner rectangle — the **plot area** — for your data.

```
const margin = { top: 20, right: 20, bottom: 40, left: 50 };
const width  = svgWidth  - margin.left - margin.right;   // plot area width
const height = svgHeight - margin.top  - margin.bottom;  // plot area height
```

You then translate a `<g>` element by `(margin.left, margin.top)`. Everything inside that group uses coordinates relative to the plot area's top-left corner. The scales' ranges run from `0` to `width` and from `0` to `height`. The axes, drawn later, hang outside the plot area into the margin space. This convention is universal in D3 code; learn to read it on sight.

---

## The workflow (copy this)

1. **Measure your data.** Find the min and max (or the unique categories) you need to encode. Use `d3.extent(data, d => d.value)` for a `[min, max]` pair, or `data.map(d => d.category)` for an ordered list of categories.

2. **Choose the right scale type.** Continuous numeric → `scaleLinear`. Dates → `scaleTime`. Log-distributed → `scaleLog`. Circle areas → `scaleSqrt`. Bar chart categories → `scaleBand`. Colour by category → `scaleOrdinal`. Colour by quantity → `scaleSequential`.

3. **Establish the margin convention.** Define `margin`, compute `width` and `height`, create the SVG element at full dimensions, and append a `<g>` translated by the margin.

4. **Set domain and range.** Domain comes from your data. Range comes from the plot area dimensions. For a vertical bar chart, the y scale's range is `[height, 0]` (flipped) so larger values map to smaller y coordinates (higher up the screen).

5. **Call `.nice()`** on continuous scales you will display as axes. Skip it for scales used only internally (e.g. a radius scale not shown to users).

6. **Replace every hardcoded coordinate.** Every `x`, `y`, `width`, `height` attribute that encodes data should go through a scale call. No magic numbers.

7. **Use `.bandwidth()`** for the width of bars from a band scale.

8. **Verify with `.invert()`** (optional at this stage, essential in rung 8) that the scale round-trips: `yScale(yScale.invert(100))` should return approximately `100`.

---

## Produce the artifact

Below is a complete, runnable bar chart that replaces the hard-coded coordinates from rung 3 with scales and the margin convention. Read every comment; each one explains a decision.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>L04 — Scales</title>
</head>
<body>
<svg id="chart"></svg>

<script type="module">
import * as d3 from "https://cdn.jsdelivr.net/npm/d3@7/+esm";

// ── 1. Data ──────────────────────────────────────────────────────────────────
const data = [
  { category: "Apples",  value: 420 },
  { category: "Bananas", value: 650 },
  { category: "Cherries",value: 190 },
  { category: "Dates",   value: 830 },
  { category: "Elderberries", value: 310 },
];

// ── 2. Margin convention ─────────────────────────────────────────────────────
// These numbers are "budget" — pixels reserved for labels and axes.
// top/right are small because SVG clips there; bottom needs tick labels;
// left needs the value-axis tick labels (could be 3-digit numbers).
const margin = { top: 20, right: 20, bottom: 40, left: 50 };
const svgWidth  = 600;
const svgHeight = 400;
const width  = svgWidth  - margin.left - margin.right;   // 530
const height = svgHeight - margin.top  - margin.bottom;  // 340

// Size the SVG element itself to the full outer dimensions.
const svg = d3.select("#chart")
  .attr("width",  svgWidth)
  .attr("height", svgHeight);

// The plot group: everything inside uses plot-area coordinates.
const plot = svg.append("g")
  .attr("transform", `translate(${margin.left},${margin.top})`);

// ── 3. Scales ────────────────────────────────────────────────────────────────

// x: band scale — one band per category.
// Domain: the ordered list of category names.
// Range: 0 → width (left-to-right across the plot area).
// paddingInner: 20 % of each step is gap between bars.
// paddingOuter: 10 % gap before the first and after the last bar.
const xScale = d3.scaleBand()
  .domain(data.map(d => d.category))
  .range([0, width])
  .paddingInner(0.2)
  .paddingOuter(0.1);

// y: linear scale — value → vertical position.
// Domain: 0 to the maximum value in the dataset.
//   Starting at 0 is important for bar charts — a bar's length encodes the
//   full quantity. Never start a bar-chart y-axis at a non-zero value.
// Range: [height, 0] — NOTE the flip. In SVG, y=0 is the top.
//   A value of 0 should be at the BOTTOM (y = height).
//   A value of 830 should be near the TOP (y ≈ 0).
//   Flipping the range achieves this without any arithmetic in your code.
// .nice() rounds the domain up to 1000, giving the axis a clean top tick.
const yScale = d3.scaleLinear()
  .domain([0, d3.max(data, d => d.value)])
  .range([height, 0])
  .nice();

// ── 4. Draw bars ─────────────────────────────────────────────────────────────
plot.selectAll("rect")
  .data(data)
  .join("rect")
    // x: left edge of this category's band
    .attr("x",      d => xScale(d.category))
    // y: top edge of the bar — where the value maps to on the y axis
    .attr("y",      d => yScale(d.value))
    // width: the band width (same for every bar when data is uniform)
    .attr("width",  xScale.bandwidth())
    // height: distance from the bar's top to the bottom of the plot area
    // yScale(0) == height (because the range is flipped), so:
    //   bar height = yScale(0) − yScale(d.value)
    //              = height    − yScale(d.value)
    .attr("height", d => yScale(0) - yScale(d.value))
    .attr("fill", "steelblue");

// ── 5. Category labels (manual, before we add real axes in L05) ───────────────
plot.selectAll("text.label")
  .data(data)
  .join("text")
    .attr("class", "label")
    // Centre the label in the band: left edge + half the bandwidth
    .attr("x", d => xScale(d.category) + xScale.bandwidth() / 2)
    // Place it just below the bottom of the plot area (in the bottom margin)
    .attr("y", height + 24)
    .attr("text-anchor", "middle")
    .attr("font-size", "12px")
    .text(d => d.category);

// ── 6. A value annotation on each bar (demonstrates inversion is working) ────
plot.selectAll("text.value")
  .data(data)
  .join("text")
    .attr("class", "value")
    .attr("x", d => xScale(d.category) + xScale.bandwidth() / 2)
    // 4 px above the top of the bar
    .attr("y", d => yScale(d.value) - 4)
    .attr("text-anchor", "middle")
    .attr("font-size", "11px")
    .attr("fill", "#444")
    .text(d => d.value);

// ── 7. Console verification ──────────────────────────────────────────────────
// xScale("Dates")           → left edge pixel of the Dates band
// xScale.bandwidth()        → width of each bar in pixels
// yScale(0)                 → should equal `height` (340)
// yScale(d3.max(...))       → should be near 0 (after .nice(), exact 0)
// yScale.invert(height / 2) → the data value at the vertical midpoint
console.log("xScale('Dates')         →", xScale("Dates"));
console.log("xScale.bandwidth()      →", xScale.bandwidth());
console.log("yScale(0)               →", yScale(0));
console.log("yScale.invert(height/2) →", yScale.invert(height / 2));
</script>
</body>
</html>
```

Save this as `index.html` and open it in a browser. You should see five bars of varying heights, each labelled below with its category name and above with its value. No coordinate in the bar-drawing code is a literal number; every position is computed by a scale or derived from one.

### What to experiment with

- Change `paddingInner` from `0.2` to `0.5` and watch the bars shrink.
- Change one data value to `2000` and notice that `.nice()` re-rounds the domain — the tallest bar still fits, and the other bars resize proportionally.
- Remove `.nice()` and observe that the top of the tallest bar now exactly touches `y = 0` — visually cramped.
- Add `.clamp(true)` to `yScale` and pass `yScale(-100)` in the console — it returns `height` (the floor) instead of a value above `height`.
- Try `d3.scaleLog()` instead of `d3.scaleLinear()` — notice that a domain starting at `0` will break (log of zero is undefined); change the domain to `[1, d3.max(...)]` and see how the bar heights redistribute.

---

## Pitfalls

**Forgetting to flip the y range.**
SVG's y=0 is the top of the screen. If you write `.range([0, height])` for your y scale, higher data values produce larger y coordinates, which means taller bars point *downward* from the top of the chart — visually correct only for an inverted chart. The standard fix is `.range([height, 0])`. Your bar height formula then becomes `yScale(0) - yScale(d.value)`, which is always positive because `yScale(0)` equals `height` and `yScale(nonzero)` is less than `height`.

**Starting the y domain at something other than zero for bar charts.**
A bar chart encodes quantity as *length*. If the domain starts at, say, 300 and your smallest value is 310, the bar appears nearly full height even though the actual value is only 10 units above the minimum. This is one of the most common ways charts mislead readers. Always start bar-chart domains at zero. (For line charts and scatter plots, starting at the data minimum is fine — those encodings are position, not length.)

**Using `scaleLinear` for categorical data.**
If you pass an array of strings as the domain of `scaleLinear`, it will coerce them to numbers, which in JavaScript means `NaN` for non-numeric strings and `0` or `1` for `"0"` and `"1"`. You will get bars all piled at x=0. Use `scaleBand` for categorical x-axes.

**Forgetting `.bandwidth()` for bar width.**
After computing `x` from `scaleBand`, new learners often hard-code the bar width or compute it manually as `width / data.length`. This ignores padding and will produce bars that overlap or have incorrect gaps. Always use `xScale.bandwidth()`.

**Not applying the margin translate.**
If you forget `plot.attr("transform", ...)`, your chart draws relative to the SVG's top-left corner. The left axis ticks disappear off-screen, the bottom labels are clipped, and bars appear to start at the wrong edge. The translate moves the coordinate origin into the plot area so all subsequent drawing is margin-aware.

**Calling `.nice()` before `.domain()`.**
`.nice()` reads the current domain and adjusts it. If you call it before `.domain()`, it operates on the default domain `[0, 1]` and has no effect. Always set the domain first, then call `.nice()`.

**Forgetting that `scaleBand` does not have `.invert()`.**
If you try to reverse-map a pixel to a category from a band scale, there is no built-in `.invert()`. You need to implement it yourself, typically by comparing the mouse x coordinate against the band's left edge and step width. A common pattern: `const category = xScale.domain()[Math.floor((mouseX / xScale.step()))]`, adjusted for outer padding. (Rung 8 covers this properly.)

**Setting the SVG dimensions to the plot area dimensions.**
The SVG element must be the *outer* size (including margins), not the plot area size. If you set `svg.attr("width", width)` instead of `svgWidth`, the axis ticks drawn outside the plot group will be cropped.

**Relying on `.extent()` for a bar chart domain.**
`d3.extent()` returns `[min, max]`. For a bar chart, you want the domain to start at 0, not at the data minimum. Use `[0, d3.max(data, accessor)]` explicitly for bar charts.

---

## Terms used

**Domain**
The input space of a scale, described as an array. For continuous scales it is typically `[min, max]`. For ordinal and band scales it is an array of the discrete input values.

**Range**
The output space of a scale, described as an array. For spatial scales it is typically `[0, widthOrHeight]`. For colour scales it can be an array of colour strings or a colour interpolator function.

**`scaleLinear`**
A continuous scale that maps domain values to range values along a straight line. The most general-purpose scale for quantitative data.

**`scaleTime`**
A linear scale whose domain contains JavaScript `Date` objects. It handles calendar irregularities automatically.

**`scaleLog`**
A continuous scale that applies a logarithmic transformation before the linear mapping. The domain must not cross zero.

**`scaleSqrt`**
A power scale with exponent 0.5. Used to map quantities to circle radii so that areas are proportional to the data.

**`scaleBand`**
An ordinal spatial scale that divides a range into equal-width bands, one per domain value. Returns the left edge of each band. Essential for bar charts.

**`scalePoint`**
Like `scaleBand` but places a single point at the centre of each notional band. Used for dot plots and categorical line charts.

**`scaleOrdinal`**
Maps discrete domain values to discrete range values. Most commonly used to assign colours to categories.

**`scaleSequential`**
Maps a continuous numeric domain to a colour interpolator. Used for heatmaps and choropleth maps.

**`.nice()`**
A method on continuous scales that extends the domain outward to round numbers, producing cleaner axis tick values.

**`.clamp(true)`**
A method on continuous scales that prevents extrapolation: input values outside the domain are clamped to the nearest domain boundary before mapping.

**`.invert(rangeValue)`**
A method on continuous scales that reverses the mapping: takes a range (output) value and returns the corresponding domain (input) value.

**`.bandwidth()`**
A method on `scaleBand` that returns the computed width of each band (after accounting for padding).

**Inner padding**
On `scaleBand`, the proportional gap between adjacent bands, expressed as a fraction of the step (band + gap). Set with `.paddingInner()`.

**Outer padding**
On `scaleBand`, the proportional margin before the first and after the last band. Set with `.paddingOuter()`.

**Margin convention**
The standard D3 pattern of defining explicit pixel margins (top, right, bottom, left), computing a smaller plot area from the SVG's total dimensions, and translating a group element so all chart drawing uses plot-area coordinates.

**Plot area**
The inner rectangle defined by the margin convention, where data coordinates are drawn. Axes and labels are drawn outside the plot area in the margin space.

**Step**
On `scaleBand`, the distance from the start of one band to the start of the next. `step = bandwidth + innerGap`. Accessible via `.step()`.

---

## Going deeper

The natural next step after scales is **axes**: generators that consume a scale and draw the human-readable tick marks, tick labels, and axis line that allow readers to decode your chart. Everything you have just learned about domain and range flows directly into axis work — an axis is literally just a wrapped call to the scale's ticks and formatting logic.

**What to study now:**

- **`d3.axisBottom()` and `d3.axisLeft()`**: how to pass your scales into these generators and call them on a `<g>` element.
- **`.ticks(n)` and `.tickFormat(formatter)`**: how to control the number and appearance of tick marks.
- **Gridlines**: a second axis generator with no tick labels and a tick size equal to the plot area height — generated from the *same scale* you already have.
- **The relationship between `.nice()` and axis ticks**: `nice()` is most important when an axis is present because it ensures the outermost tick coincides with the domain boundary.

The core principle of rung 5 is that axes are just another consumer of scales, not a separate system — which is why building the scales correctly in this rung makes rung 5 feel almost trivial.

> **Bridge to rung 5:** Once you call `svg.append("g").call(d3.axisLeft(yScale))`, the plot area you carefully budgeted with the margin convention will have a real, labelled, human-readable axis — and the only code you need to change from this rung is appending two group elements and calling two generators.
