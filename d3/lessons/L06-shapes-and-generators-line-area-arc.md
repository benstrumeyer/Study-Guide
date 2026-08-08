# Shape Generators: Line, Area, Arc, and Pie
> **Generators, not geometry**: D3 hands you a function that turns your data into an SVG path string — you never write the `d` attribute yourself.

**Tier:** Intermediate  ·  **Lesson handle:** Build a line+area chart over a time scale using accessor functions and a chosen curve, handling missing data with `.defined()`, then build a donut chart with `d3.pie` feeding `d3.arc` to prove the same generator pattern works radially.

---

## Intuition

Imagine you work at a design agency and a client hands you a spreadsheet of monthly revenue numbers. You need to draw a line chart. The naive approach: calculate the x-pixel for month 1, then month 2, compose `M 40,310 L 120,240 L 200,180 ...` by hand for every row, and paste it into a `<path>` element. That is tedious, fragile, and completely divorced from your data.

D3's shape generators are the opposite of that. A generator is a **factory-built function** that already knows how to transform rows of data into that `M ... L ...` string. You tell it two things — "which field in each row is the x value?" and "which field is the y value?" — and then you hand it your array. It hands you back the finished path string. You set it and forget it.

The analogy that clicks for most people: a generator is like a pasta machine. You configure the machine once (dial in the thickness, choose the shape attachment). Then you feed raw dough through one end and get consistent, perfectly formed pasta out the other. You never touch the internal gears. The "dough" is your data array; the "pasta" is an SVG path string.

This pattern — configure a generator with accessors, call it with data — is shared across every shape in D3: `d3.line`, `d3.area`, `d3.arc`, `d3.pie`, `d3.stack`, and even the symbol generators used in scatter plots. Learn it once and you know them all.

---

## What's Actually Happening

### SVG Paths in One Paragraph

An SVG `<path>` element has a single `d` attribute that encodes a sequence of pen commands. `M x,y` lifts the pen and moves to a point. `L x,y` draws a straight line. `C cx1,cy1 cx2,cy2 x,y` draws a cubic Bézier. `Z` closes the shape back to the start. A full path string for a simple triangle looks like `M 10,90 L 50,10 L 90,90 Z`. Browsers parse that string and render the shape. SVG path math is not mysterious — it is just a compact notation for sequences of pen strokes.

D3 generators produce exactly these strings. They abstract the coordinate arithmetic so you describe your data, not your pixels.

### The Generator as a Configured Function

When you write:

```js
const line = d3.line()
  .x(d => xScale(d.date))
  .y(d => yScale(d.value));
```

you are calling `d3.line()` which returns a **function**. You then chain accessor methods onto it. `.x()` and `.y()` each accept a function that receives one datum and returns a pixel coordinate. The generator stores those accessors internally.

Later, when you write:

```js
path.attr("d", line(data));
```

you are **invoking** that configured function with your data array. Internally, D3 iterates over every item in `data`, calls your `.x()` accessor for each one, calls your `.y()` accessor for each one, and accumulates the path command string. The string it returns goes straight into the `d` attribute.

This is the pattern you must internalize: **configure once, call with data**.

### Curve Interpolators

A line generator connects points. But *how* it connects them — sharp corners, smooth Béziers, staircase steps — is controlled by a **curve interpolator**. You set it with `.curve()`:

```js
const line = d3.line()
  .x(d => xScale(d.date))
  .y(d => yScale(d.value))
  .curve(d3.curveMonotoneX);
```

The most common choices and what they communicate:

| Interpolator | What it draws | When to use it |
|---|---|---|
| `d3.curveLinear` | Straight segments between points | Default; honest; use when data density is high or you want no visual interpretation |
| `d3.curveBasis` | B-spline through control points (does not hit the data points exactly) | Smooth aesthetic; use for approximate trends, not precise readouts |
| `d3.curveCatmullRom` | Smooth curve that passes through every data point | The best of both worlds for time series; hits exact values while looking smooth |
| `d3.curveMonotoneX` | Smooth curve that preserves monotonicity in x | Avoids artificial overshoots between data points; great for financial or physiological data |
| `d3.curveStep` / `d3.curveStepAfter` / `d3.curveStepBefore` | Staircase segments | Discrete or categorical time: stock prices at open/close, thermostat readings |

**The curve choice is an editorial decision.** `curveBasis` makes a noisy dataset look cleaner but implies smoothness that may not exist. `curveLinear` is the most honest. Choose based on what story the data tells and how much you want to interpret it visually.

### `d3.area` — Filling Below the Line

`d3.area` is `d3.line` with a floor. You give it a baseline (usually `y = height`, the bottom of the chart area) and a ceiling (the data value), and it draws a filled polygon. The shape looks like a line chart with the region between the line and the x-axis shaded.

```js
const area = d3.area()
  .x(d => xScale(d.date))
  .y0(d => yScale(0))   // baseline — often a constant like height or the zero value
  .y1(d => yScale(d.value)); // ceiling
```

`.y0()` is the bottom edge accessor; `.y1()` is the top edge. Both accept functions (or constants). For a chart where the floor is always the bottom of the plotting area, `.y0(height)` is a constant — no function needed.

### Handling Missing Data with `.defined()`

Real datasets have holes. A sensor goes offline. A data point was not collected. You want the line to lift its pen and resume rather than drawing a diagonal line through zero.

Both `d3.line` and `d3.area` have a `.defined()` method that accepts a predicate function:

```js
line.defined(d => d.value !== null && !isNaN(d.value));
```

For each datum, if `.defined()` returns `false`, the generator emits a `M` (move) command at the next valid point rather than an `L` (line) command — creating a visible gap. The path is still one `<path>` element; the gaps are encoded in the `d` string itself.

### `d3.arc` — The Radial Generator

An arc generator produces the `d` string for a wedge or ring segment. Its mental model is a slice of a pie or donut:

```js
const arc = d3.arc()
  .innerRadius(0)         // 0 = solid pie; positive = donut hole
  .outerRadius(radius)
  .startAngle(d => d.startAngle)
  .endAngle(d => d.endAngle);
```

The arc generator expects angles in **radians**, measured clockwise from 12 o'clock (angle 0 points up, like a compass). This is D3's radial convention and differs from standard math angles (counterclockwise from 3 o'clock).

You almost never compute `startAngle` and `endAngle` by hand. That is what `d3.pie` is for.

### `d3.pie` — The Layout, Not the Renderer

`d3.pie` is a layout function, not a shape generator. It does not emit SVG. It takes an array of raw values and returns an array of **arc descriptor objects**, each containing `startAngle`, `endAngle`, `value`, `index`, and a reference to the original datum.

```js
const pie = d3.pie()
  .value(d => d.sales)
  .sort(null); // preserve original data order; omit to sort largest first

const arcs = pie(data); // array of arc descriptors
```

You then feed each arc descriptor into `d3.arc()` to produce the path string. The two-step split is intentional: `d3.pie` handles the math (proportion → angle), and `d3.arc` handles the geometry (angle → path string).

### `d3.stack` — A Quick Note

`d3.stack` follows the same pattern for stacked area charts. It takes an array of objects (each representing one time point) and a list of keys (each representing one series), and returns a stacked array where each series has been offset by the sum of the series below it. You feed the output into `d3.area` per series. This lesson does not build a full stacked chart, but the pattern is identical — configure a layout function, call it with data, draw with a generator.

```js
const stack = d3.stack().keys(["direct", "referral", "organic"]);

stack(salesByMonth);
// → [
//     [[0, 120], [0, 95], ...],      // "direct" series: [y0, y1] per row
//     [[120, 210], [95, 160], ...],  // "referral" stacked on top of direct
//     [[210, 340], [160, 300], ...]  // "organic" stacked on top of referral
//   ]
```

---

## The Workflow (Copy This)

### Part A — Line + Area Chart

**Step 1: Set up the SVG with the margin convention**

```js
const margin = { top: 20, right: 30, bottom: 40, left: 60 };
const width  = 800 - margin.left - margin.right;
const height = 400 - margin.top  - margin.bottom;

const svg = d3.select("#chart")
  .append("svg")
    .attr("width",  width  + margin.left + margin.right)
    .attr("height", height + margin.top  + margin.bottom)
  .append("g")
    .attr("transform", `translate(${margin.left},${margin.top})`);
```

**Step 2: Parse your data**

Always parse dates when they arrive — do not leave them as strings.

```js
const parseDate = d3.timeParse("%Y-%m-%d");

const raw = [
  { date: "2024-01-01", value: 420  },
  { date: "2024-02-01", value: 380  },
  { date: "2024-03-01", value: null }, // gap!
  { date: "2024-04-01", value: 510  },
  { date: "2024-05-01", value: 490  },
  { date: "2024-06-01", value: 620  },
];

const data = raw.map(d => ({
  date:  parseDate(d.date),
  value: d.value,
}));
```

**Step 3: Build scales (recap from L04)**

```js
const xScale = d3.scaleTime()
  .domain(d3.extent(data, d => d.date))
  .range([0, width]);

const yScale = d3.scaleLinear()
  .domain([0, d3.max(data, d => d.value ?? 0)])
  .nice()
  .range([height, 0]);
```

**Step 4: Add axes (recap from L05)**

```js
svg.append("g")
  .attr("transform", `translate(0,${height})`)
  .call(d3.axisBottom(xScale));

svg.append("g")
  .call(d3.axisLeft(yScale));
```

**Step 5: Configure the area generator**

```js
const area = d3.area()
  .defined(d => d.value !== null)
  .x(d => xScale(d.date))
  .y0(height)
  .y1(d => yScale(d.value))
  .curve(d3.curveCatmullRom);
```

**Step 6: Configure the line generator**

Reuse the same accessors — the line sits on top of the area:

```js
const line = d3.line()
  .defined(d => d.value !== null)
  .x(d => xScale(d.date))
  .y(d => yScale(d.value))
  .curve(d3.curveCatmullRom);
```

**Step 7: Append the area path, then the line path**

Draw the area first (it goes behind the line):

```js
svg.append("path")
  .datum(data)
  .attr("fill", "steelblue")
  .attr("fill-opacity", 0.2)
  .attr("d", area);

svg.append("path")
  .datum(data)
  .attr("fill", "none")
  .attr("stroke", "steelblue")
  .attr("stroke-width", 2)
  .attr("d", line);
```

Notice: `.datum(data)` binds the whole array to one element (not `.data()`). The generator receives the array in one call. This is the correct pattern for generators — see the Pitfalls section for why.

**Step 8: Verify gaps render correctly**

With `.defined(d => d.value !== null)`, the March data point should produce a visible gap in both the line and the shaded area.

---

### Part B — Donut Chart

**Step 1: Set up a centered SVG**

```js
const radius = 160;

const svg = d3.select("#donut")
  .append("svg")
    .attr("width",  radius * 2 + 40)
    .attr("height", radius * 2 + 40)
  .append("g")
    .attr("transform", `translate(${radius + 20},${radius + 20})`);
```

**Step 2: Your data**

```js
const data = [
  { label: "Direct",   value: 312 },
  { label: "Referral", value: 185 },
  { label: "Organic",  value: 248 },
  { label: "Social",   value: 97  },
];
```

**Step 3: Configure `d3.pie`**

```js
const pie = d3.pie()
  .value(d => d.value)
  .sort(null); // preserve data order

const arcs = pie(data);
```

**Step 4: Configure `d3.arc`**

```js
const arc = d3.arc()
  .innerRadius(radius * 0.55) // donut hole — set to 0 for a solid pie
  .outerRadius(radius);
```

You can also define a slightly expanded arc for hover states:

```js
const arcHover = d3.arc()
  .innerRadius(radius * 0.55)
  .outerRadius(radius + 10);
```

**Step 5: Color scale**

```js
const color = d3.scaleOrdinal()
  .domain(data.map(d => d.label))
  .range(d3.schemeTableau10);
```

**Step 6: Draw one path per arc descriptor**

```js
const slices = svg.selectAll("path")
  .data(arcs)
  .join("path")
    .attr("d", arc)              // arc generator is called with each arc descriptor
    .attr("fill", d => color(d.data.label))
    .attr("stroke", "white")
    .attr("stroke-width", 2);
```

Note: `d.data` gives you back your original datum (the `{ label, value }` object) from inside the arc descriptor.

**Step 7: Add centroid labels**

`arc.centroid(d)` returns the `[x, y]` midpoint of an arc — perfect for positioning labels:

```js
svg.selectAll("text")
  .data(arcs)
  .join("text")
    .attr("transform", d => `translate(${arc.centroid(d)})`)
    .attr("text-anchor", "middle")
    .attr("dominant-baseline", "middle")
    .attr("font-size", "13px")
    .attr("fill", "white")
    .text(d => d.data.label);
```

---

## Produce the Artifact

Below is a self-contained HTML file you can open in any browser. It contains both charts side by side.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L06 — Shape Generators</title>
  <style>
    body { font-family: sans-serif; display: flex; gap: 40px; padding: 40px; }
    #chart, #donut { flex-shrink: 0; }
  </style>
</head>
<body>

<div id="chart"></div>
<div id="donut"></div>

<script type="module">
import * as d3 from "https://cdn.jsdelivr.net/npm/d3@7/+esm";

/* ─── Line + Area ─────────────────────────────────────── */

const margin = { top: 20, right: 30, bottom: 40, left: 60 };
const W = 560 - margin.left - margin.right;
const H = 320 - margin.top  - margin.bottom;

const svg = d3.select("#chart")
  .append("svg")
    .attr("width",  W + margin.left + margin.right)
    .attr("height", H + margin.top  + margin.bottom)
  .append("g")
    .attr("transform", `translate(${margin.left},${margin.top})`);

const parseDate = d3.timeParse("%Y-%m-%d");

const raw = [
  { date: "2024-01-01", value: 420 },
  { date: "2024-02-01", value: 380 },
  { date: "2024-03-01", value: null },
  { date: "2024-04-01", value: 510 },
  { date: "2024-05-01", value: 490 },
  { date: "2024-06-01", value: 620 },
];

const data = raw.map(d => ({ date: parseDate(d.date), value: d.value }));

const xScale = d3.scaleTime()
  .domain(d3.extent(data, d => d.date))
  .range([0, W]);

const yScale = d3.scaleLinear()
  .domain([0, d3.max(data, d => d.value ?? 0)])
  .nice()
  .range([H, 0]);

svg.append("g").attr("transform", `translate(0,${H})`).call(d3.axisBottom(xScale).ticks(6));
svg.append("g").call(d3.axisLeft(yScale));

const isDefined = d => d.value !== null;

const areaGen = d3.area()
  .defined(isDefined)
  .x(d => xScale(d.date))
  .y0(H)
  .y1(d => yScale(d.value))
  .curve(d3.curveCatmullRom);

const lineGen = d3.line()
  .defined(isDefined)
  .x(d => xScale(d.date))
  .y(d => yScale(d.value))
  .curve(d3.curveCatmullRom);

svg.append("path").datum(data)
  .attr("fill", "steelblue").attr("fill-opacity", 0.15)
  .attr("d", areaGen);

svg.append("path").datum(data)
  .attr("fill", "none")
  .attr("stroke", "steelblue")
  .attr("stroke-width", 2)
  .attr("d", lineGen);

/* ─── Donut ───────────────────────────────────────────── */

const R = 130;

const svgD = d3.select("#donut")
  .append("svg")
    .attr("width", R * 2 + 40)
    .attr("height", R * 2 + 40)
  .append("g")
    .attr("transform", `translate(${R + 20},${R + 20})`);

const donutData = [
  { label: "Direct",   value: 312 },
  { label: "Referral", value: 185 },
  { label: "Organic",  value: 248 },
  { label: "Social",   value: 97  },
];

const pie = d3.pie().value(d => d.value).sort(null);
const arcs = pie(donutData);

const arc = d3.arc().innerRadius(R * 0.55).outerRadius(R);

const color = d3.scaleOrdinal()
  .domain(donutData.map(d => d.label))
  .range(d3.schemeTableau10);

svgD.selectAll("path")
  .data(arcs)
  .join("path")
    .attr("d", arc)
    .attr("fill", d => color(d.data.label))
    .attr("stroke", "white")
    .attr("stroke-width", 2);

svgD.selectAll("text")
  .data(arcs)
  .join("text")
    .attr("transform", d => `translate(${arc.centroid(d)})`)
    .attr("text-anchor", "middle")
    .attr("dominant-baseline", "middle")
    .attr("font-size", "12px")
    .attr("fill", "white")
    .text(d => d.data.label);
</script>
</body>
</html>
```

Save as `l06-generators.html` and open it. You should see:
- A line chart with a shaded area and a visible gap at March.
- A donut chart split into four labeled segments.

Experiment: change `d3.curveCatmullRom` to `d3.curveStep` and reload. Notice how the story the chart tells changes immediately without touching the data or the SVG structure. That is the power of separating the generator from the data.

---

## Pitfalls

### `.datum()` vs `.data()` with generators

**Mistake:** using `.data(data)` to bind to a path element.

```js
// WRONG — binds each datum to a separate element, none of which exist yet
svg.append("path").data(data).attr("d", line);
```

This does nothing useful: `.data()` is for joining an array to *multiple* elements. A generator needs the *entire array* in one call.

**Fix:** use `.datum()` to bind the whole array to one element.

```js
// CORRECT
svg.append("path").datum(data).attr("d", line);
```

`.datum()` binds a single value (here, the array itself) to one element, so when D3 evaluates `.attr("d", line)`, it calls `line(data)` — passing the full array to the generator.

---

### Forgetting `.defined()` on the area too

**Mistake:** adding `.defined()` to the line but not the area. The line gaps, but the area still draws a filled polygon that dips to the baseline through missing points.

**Fix:** always set `.defined()` on both generators with the same predicate, or extract the predicate into a named function and share it.

```js
const isDefined = d => d.value !== null && !isNaN(d.value);

const lineGen = d3.line().defined(isDefined)...;
const areaGen = d3.area().defined(isDefined)...;
```

---

### Curve choice that misrepresents the data

**Mistake:** using `d3.curveBasis` on financial data because it looks smooth. B-spline curves do not pass through the data points — they treat them as control points. Your line will visually miss the actual values.

**Fix:** use `d3.curveMonotoneX` or `d3.curveCatmullRom` when you need smoothness *and* accuracy. Use `d3.curveLinear` when in doubt. Reserve `d3.curveBasis` for decorative or approximate contexts.

---

### `d.data` vs `d` in a pie/arc context

**Mistake:** trying to access `d.label` on an arc descriptor.

```js
.text(d => d.label) // undefined — d is the arc descriptor, not your datum
```

**Fix:** remember that `d3.pie` wraps your original datum. Use `d.data` to reach it:

```js
.text(d => d.data.label) // correct
```

---

### `innerRadius` / `outerRadius` as functions vs constants

**Mistake:** always passing a constant for `outerRadius`, then wondering why individual slices can't be grown on hover.

**Fix:** both `innerRadius` and `outerRadius` accept accessor functions that receive the arc descriptor, just like `.x()` and `.y()` on a line. For hover effects, keep two arc generators (normal and expanded) and swap between them via transition — or pass a function that reads a flag:

```js
const arc = d3.arc()
  .innerRadius(R * 0.55)
  .outerRadius(d => d._hovered ? R + 10 : R);
```

---

### Not calling `.nice()` on the y scale

**Mistake:** the y domain ends exactly at the max data value, so the top data point lives on the chart border with no breathing room.

**Fix:** always call `.nice()` on linear scales used for axes. It rounds the domain outward to a human-friendly number. This was covered in L04 but it is easy to forget when you are focused on generators.

---

### Drawing the line before the area

**Mistake:** appending the line path before the area path. Because SVG renders in document order, the area (which comes second) paints over the line.

**Fix:** append the area first, then the line. The line will sit on top of the shaded region as intended.

---

## Terms Used

**Shape generator**
A D3 function that consumes a data array and returns an SVG path string. Examples: `d3.line()`, `d3.area()`, `d3.arc()`. You configure it with accessor methods, then call it with data.

**Accessor function**
A callback you pass to a generator method (`.x()`, `.y()`, `.value()`) that receives one datum and returns the relevant value. The generator calls this for every item in the array.

**`d` attribute**
The attribute on an SVG `<path>` element that contains the sequence of pen commands (`M`, `L`, `C`, `Z`, etc.) that define the shape. Shape generators produce the string that goes here.

**Curve interpolator**
A strategy object passed to `.curve()` that determines how a line or area connects its data points. Examples: `d3.curveLinear`, `d3.curveCatmullRom`, `d3.curveStep`.

**`.defined()`**
A method on `d3.line` and `d3.area` that accepts a predicate function. When the predicate returns `false` for a datum, the generator lifts its pen (emits a move rather than a line), creating a visible gap.

**`d3.area()`**
A generator like `d3.line` but with two y-accessors: `.y0()` (the baseline) and `.y1()` (the data value). Produces a filled polygon between the two.

**`d3.arc()`**
A generator that produces the `d` string for a wedge or ring segment. Accepts `innerRadius`, `outerRadius`, `startAngle`, and `endAngle`. Angles are in radians, measured clockwise from 12 o'clock.

**`d3.pie()`**
A layout function (not a renderer) that converts an array of values into arc descriptor objects with `startAngle`, `endAngle`, `value`, and `data` fields. Its output feeds directly into `d3.arc()`.

**Arc descriptor**
One object in the array returned by `d3.pie()`. Contains `startAngle`, `endAngle`, `value`, `index`, and `data` (your original datum). The `d3.arc()` generator accepts these directly.

**`arc.centroid(d)`**
A method on a configured `d3.arc` generator that returns the `[x, y]` midpoint of a given arc descriptor. Used to position labels inside slices.

**`.datum()`**
Binds a single value to a selection of one element without creating a data join. Used with generators because the generator needs the whole data array passed to it as a unit, not one element at a time.

**`d3.stack()`**
A layout function that offsets multiple series so they stack on top of each other. Its output feeds into `d3.area()` called once per series.

**`d3.schemeTableau10`**
A built-in D3 array of ten perceptually distinct colors. Useful as the range of an ordinal scale when you need categorical colors quickly.

---

## Going Deeper

**Experiment with every curve interpolator.** Build a simple chart with a dropdown that swaps the `.curve()` value and redraws. You will immediately feel when each one is and is not appropriate, which is more valuable than any table of descriptions.

**Try `d3.stack`.** Take the donut data from Part B, add a `month` dimension so you have multiple months of the same four categories, and use `d3.stack` with `d3.area` to produce a stacked area chart. You will see the same accessor pattern, now applied per-series in a loop.

**Explore `d3.symbol`.** Scatter plots need point markers. `d3.symbol()` is a generator that produces the `d` string for circles, crosses, diamonds, triangles, and more. It follows the same configure-then-call pattern.

**Read the D3 source for `d3.line`.** It is under `src/line.js` in the d3-shape repository on GitHub. The loop is about thirty lines. Seeing exactly how it calls your accessor function and builds the `M/L` string will demystify every generator permanently.

**Next rung (L07 — Transitions):** Everything you drew in this lesson is static. Transitions will let you animate a redraw — changing the `d` attribute of a path with a tween rather than a jump. The line generator becomes essential there: you will call it again with new data and let D3 interpolate the path string in between. The generator you built here is exactly the function you will hand to a transition's `.attrTween()`. That is what L07 covers.
