# What D3 Actually Is (and the DOM It Touches)
> **D3 is a DOM manipulation library, not a chart library**: it gives you precise, composable tools to bind data to document elements and control every pixel — nothing is drawn for you automatically.

**Tier:** Beginner  ·  **Lesson handle:** Hand-build a single SVG bar as a `<rect>` with hardcoded `x/y/width/height/fill` — no D3 helpers — and explain why `y` is measured from the top, then append that same rect using `d3.select().append()` so you see the DOM API D3 wraps.

---

## Intuition

Imagine you hired a graphic designer and gave them total creative freedom to make you a bar chart. They hand you back a polished PDF and you cannot change a single color without going back to them. That is what most charting libraries feel like — Highcharts, Chart.js, Recharts. They own the output. You configure; they render.

Now imagine instead you hired a master carpenter and said: "Here is my living room. Here is my wood, my stain, my hardware. Build me exactly what I describe." The carpenter does not guess what kind of shelf you want. Every dimension, every joint, every finish is under your direction. The carpenter is fast and skilled, but they execute *your* specification, not theirs.

D3 is the carpenter. The "wood" is your data. The "living room" is the browser's Document Object Model — the live tree of HTML and SVG elements that the browser renders. D3's job is to help you manipulate that tree with surgical precision in response to data. It does not decide what a bar chart looks like. It gives you the primitives to make any visual encoding you can describe.

This distinction matters enormously in practice. When a charting library does not support what you need — say, a beeswarm overlaid on a violin plot with custom interaction — you are stuck. With D3, every mark you can draw in SVG or Canvas, you can drive from data. The tradeoff is that you are responsible for more decisions, which is why understanding the underlying system — the DOM, SVG, and the coordinate system — is not optional background knowledge. It is the foundation everything else rests on.

---

## What's Actually Happening

### The DOM: a live tree the browser maintains

Every web page exists in memory as a tree of objects called the Document Object Model. When your HTML file contains:

```html
<svg width="400" height="300">
  <rect x="50" y="100" width="80" height="150" fill="steelblue" />
</svg>
```

the browser parses that markup and builds a tree: a `Document` node at the root, containing an `HTMLBodyElement`, which contains an `SVGSVGElement`, which contains an `SVGRectElement`. Each node is a live JavaScript object. You can reach into that tree from JavaScript, change an attribute, and the browser repaints — no page reload, no framework diffing algorithm. The change is immediate.

That is what D3 does. It reaches into the DOM tree. Every D3 operation ultimately calls the same browser APIs you could call yourself: `document.querySelector`, `element.setAttribute`, `element.appendChild`. D3 adds selection semantics and data binding on top, but the underlying machinery is the browser's own DOM API.

### SVG: a drawing vocabulary inside the DOM

SVG (Scalable Vector Graphics) is an XML vocabulary that the browser understands as part of the DOM. Unlike a `<canvas>` element — which is just a raster bitmap the browser draws and immediately forgets — every SVG shape is a DOM node you can inspect, style, and attach event listeners to. That is why D3 defaults to SVG: the elements stay in the tree and remain individually addressable.

The key SVG elements you will use constantly:

| Element | What it draws | Key attributes |
|---|---|---|
| `<svg>` | The coordinate canvas | `width`, `height` |
| `<rect>` | A filled rectangle | `x`, `y`, `width`, `height`, `fill` |
| `<circle>` | A filled circle | `cx`, `cy`, `r`, `fill` |
| `<line>` | A straight line | `x1`, `y1`, `x2`, `y2`, `stroke` |
| `<text>` | Text label | `x`, `y`, `text-anchor`, `dy` |
| `<path>` | Arbitrary shape | `d` (a mini-language of move/line/curve commands) |
| `<g>` | A group (no visual) | `transform` |

A `<g>` element is particularly useful. It has no visual representation of its own, but you can apply a `transform="translate(50, 20)"` to it and every child shifts by that offset. You will use `<g>` constantly to group related marks and apply shared transforms — especially for axes.

### The SVG coordinate system

This is where almost every beginner trips. In SVG, the origin `(0, 0)` is the **top-left corner**, and the `y` axis points **downward**. Moving right increases `x`. Moving down increases `y`. This is the opposite of the math-class coordinate system where `y` grows upward.

```
(0,0) ──────────────────── x increases →
  │
  │
  │
  y increases ↓
```

Why? SVG inherits its coordinate system from text layout. Text on a screen starts at the top-left and flows down, line by line. The system was designed for that flow, not for plotting equations.

The practical consequence: if you have data values and you want taller bars to reach *upward* visually, you have to think carefully. A bar with value `200` that should be `200px` tall in a `300px`-tall SVG does not start at `y=0`. It starts at `y=100` (the top of the bar from the top of the SVG) and extends down to `y=300` (the bottom). In formulas: `y = chartHeight - barHeight`, and the `height` attribute of the `<rect>` equals the bar height.

This is not a quirk you work around once. It is the coordinate system. Every chart you draw in SVG will involve this arithmetic. Internalizing it now saves hours of debugging later.

### D3 as a collection of modules

D3 is not a monolith. The library is split into many focused packages, each responsible for one concern. A few of the most important:

| Package | What it provides |
|---|---|
| `d3-selection` | The selection object, `select`, `selectAll`, `append`, `attr`, `style`, `text`, `on` |
| `d3-scale` | Scale functions: `scaleLinear`, `scaleBand`, `scaleOrdinal`, `scaleTime` |
| `d3-axis` | Axis generators that draw ticks and labels |
| `d3-shape` | Shape generators: `line`, `area`, `arc`, `pie` |
| `d3-transition` | Animated transitions between states |
| `d3-zoom` | Pan and zoom behavior |
| `d3-fetch` | Helpers for loading CSV, JSON, TSV |
| `d3-array` | Statistical helpers: `min`, `max`, `extent`, `sum`, `group` |

When you install the full `d3` package via npm, you get all of these bundled. When you load D3 from a CDN with a single `<script>` tag, you also get everything. But you can import only what you need — in a production build, importing only `d3-selection` and `d3-scale` rather than the full bundle significantly reduces the bytes you ship.

This modular design reflects a philosophy: D3 should be composable. You use the parts that fit your problem and ignore the rest. In this lesson we only need `d3-selection` — the module that gives you `d3.select()`.

### Loading D3: two paths

**Path 1: Script tag (fastest to start)**

```html
<script type="module">
  import * as d3 from "https://cdn.jsdelivr.net/npm/d3@7/+esm";
  // d3 is now available
</script>
```

Using the `+esm` variant from the CDN loads the ES module build, which supports tree-shaking in your browser's module system. You can also load the UMD/IIFE build, which attaches `d3` as a global variable — check the D3 documentation for the current recommended CDN snippet for whichever major version you're on.

**Path 2: npm + bundler (for real projects)**

```bash
npm install d3
```

Then in your JavaScript:

```js
import { select, scaleLinear, axisBottom } from "d3";
```

Or import the full namespace:

```js
import * as d3 from "d3";
```

The npm path integrates with Vite, Webpack, Rollup, or any modern bundler and lets you tree-shake away the modules you do not use. For anything beyond a quick prototype, this is the way to go.

### What `d3.select()` actually does

`d3.select()` takes a CSS selector string (or a DOM node directly) and returns a **Selection** object. A Selection is D3's core abstraction — a wrapper around one or more DOM nodes that adds a fluent API for reading and writing their attributes, styles, and content.

```js
const svg = d3.select("#chart");
```

`svg` here is not the raw `SVGSVGElement`. It is a D3 Selection object that *contains* that element. When you call `.attr("width", 400)` on it, D3 calls `element.setAttribute("width", "400")` on every node inside the selection — in this case, just one.

The chaining grammar:

```js
d3.select("#chart")
  .attr("width", 400)
  .attr("height", 300);
```

Each method on a Selection returns the same Selection, so you can chain calls. This is not magic — it is the ordinary JavaScript fluent interface pattern (also called method chaining). Every `.attr()`, `.style()`, `.text()` call on a Selection returns `this`.

`.append()` is slightly different: it appends a new child element to each node in the selection and returns a *new* Selection wrapping those children. So after:

```js
const rect = d3.select("svg").append("rect");
```

`rect` is a Selection containing the newly created `<rect>` element, not the `<svg>`. From that point, chaining on `rect` sets attributes on the rectangle.

---

## The Workflow (copy this)

Here is the exact sequence to follow when building your first SVG element by hand and then via D3:

**1. Create an HTML file with an inline `<svg>` element**

Give the SVG a fixed `width` and `height`. Think of the `<svg>` as your canvas — it defines the coordinate space you draw into. For learning, hardcoded pixel values are fine.

**2. Add a `<rect>` element directly in the HTML**

No JavaScript, no D3. Just raw SVG markup. Set `x`, `y`, `width`, `height`, and `fill` by hand. Open the file in a browser. You should see a colored rectangle. Congratulations — that is a bar chart with one bar.

**3. Reason through the coordinates**

Pick a bar that represents a value. Suppose your chart is `300px` tall and your bar represents the value `200` on a scale that tops out at `300`. The bar should be `200px` tall and sit at the bottom. Calculate: `y = 300 - 200 = 100`. The rect starts at `y=100` and has `height=200`. Confirm that matches what you see.

**4. Open DevTools and inspect the element**

In Chrome or Firefox, right-click the bar and choose Inspect. Find the `<rect>` node in the Elements panel. Try editing an attribute directly in DevTools — change `fill` to `"tomato"` or `width` to `"120"`. Watch the visual update immediately. This is proof that SVG elements are live DOM nodes.

**5. Remove the `<rect>` from the HTML**

The SVG is now empty. Your next task is to recreate the same rect using JavaScript.

**6. Add a `<script type="module">` block and import D3**

```html
<script type="module">
  import * as d3 from "https://cdn.jsdelivr.net/npm/d3@7/+esm";
</script>
```

**7. Use `d3.select()` and `append()` to create the rect**

Chain `.attr()` calls to set the same attributes your hardcoded markup had:

```js
d3.select("svg")
  .append("rect")
  .attr("x", 50)
  .attr("y", 100)
  .attr("width", 80)
  .attr("height", 200)
  .attr("fill", "steelblue");
```

**8. Verify in DevTools**

Inspect the SVG. You should see the `<rect>` node in the DOM tree, placed there by JavaScript. Its attributes should match what you set. The visual output should be identical to Step 2.

**9. Optionally, do the same with the raw DOM API**

Replace the D3 code with:

```js
const svg = document.querySelector("svg");
const rect = document.createElementNS("http://www.w3.org/2000/svg", "rect");
rect.setAttribute("x", 50);
rect.setAttribute("y", 100);
rect.setAttribute("width", 80);
rect.setAttribute("height", 200);
rect.setAttribute("fill", "steelblue");
svg.appendChild(rect);
```

This produces exactly the same result. D3 wraps this verbosity. Understanding the equivalence is the whole point of this lesson.

---

## Produce the Artifact

Below is a complete, self-contained HTML file. It begins with the hardcoded `<rect>`, which you comment out after inspecting it. Then the script block recreates the same rect via D3. Read every line, run it, and compare the two outputs in DevTools.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L01 — What D3 Is</title>
  <style>
    body {
      font-family: sans-serif;
      padding: 2rem;
      background: #f8f9fa;
    }
    h1 { font-size: 1.2rem; color: #333; }
    .label {
      font-size: 0.75rem;
      fill: #666;
    }
  </style>
</head>
<body>

  <h1>Step 1 — raw SVG markup (hardcoded rect)</h1>
  <!--
    This SVG has the coordinate origin at top-left.
    y=0 is the top; y=300 is the bottom.
    The rect starts at y=100 (100px from the top)
    and has height=200 (reaching down to y=300, the bottom).
    That means the bar represents 200 out of a 300px-tall canvas.
  -->
  <svg id="chart-raw" width="200" height="300"
       style="background:#fff; border:1px solid #ddd;">

    <!-- The bar -->
    <rect
      x="60"
      y="100"
      width="80"
      height="200"
      fill="steelblue"
    />

    <!-- A label so we remember what y=0 looks like -->
    <text x="10" y="12" class="label">y=0 (top)</text>
    <text x="10" y="296" class="label">y=300 (bottom)</text>
  </svg>

  <h1>Step 2 — same rect, created by D3</h1>
  <!--
    This SVG starts empty. The script below will append
    the identical rect using d3.select().append().
  -->
  <svg id="chart-d3" width="200" height="300"
       style="background:#fff; border:1px solid #ddd;">
    <!-- D3 will inject a <rect> here -->
  </svg>

  <script type="module">
    // Load the full D3 library from the CDN.
    // In a real project you'd: npm install d3, then import { select } from "d3"
    import * as d3 from "https://cdn.jsdelivr.net/npm/d3@7/+esm";

    // d3.select() returns a Selection wrapping the matched element.
    // .append("rect") creates a new <rect> child and returns a Selection
    // wrapping THAT new element — so subsequent .attr() calls set
    // attributes on the rect, not the svg.
    d3.select("#chart-d3")
      .append("rect")
      .attr("x", 60)
      .attr("y", 100)        // 100px from the top = "200px bar height" visual
      .attr("width", 80)
      .attr("height", 200)   // the bar's visual height in pixels
      .attr("fill", "steelblue");

    // Labels — same approach, just targeting text elements
    d3.select("#chart-d3")
      .append("text")
      .attr("x", 10)
      .attr("y", 12)
      .attr("class", "label")
      .text("y=0 (top)");

    d3.select("#chart-d3")
      .append("text")
      .attr("x", 10)
      .attr("y", 296)
      .attr("class", "label")
      .text("y=300 (bottom)");

    // ── BONUS: what the equivalent raw DOM calls look like ──────────────
    // Uncomment the block below to see the same rect added a third time
    // to a hypothetical #chart-raw2 element — purely for comparison.
    //
    // const NS = "http://www.w3.org/2000/svg";
    // const svg  = document.querySelector("#chart-raw");
    // const rect = document.createElementNS(NS, "rect");
    // rect.setAttribute("x", 60);
    // rect.setAttribute("y", 100);
    // rect.setAttribute("width", 80);
    // rect.setAttribute("height", 200);
    // rect.setAttribute("fill", "tomato"); // different color to distinguish
    // svg.appendChild(rect);
  </script>

</body>
</html>
```

**What to do with this file:**

1. Save it as `index.html` and open it in a browser.
2. You should see two identical blue bars side by side — one from raw markup, one from D3.
3. Open DevTools (F12), go to the Elements panel, and expand both `<svg>` elements. Confirm the `<rect>` nodes are present and identical.
4. In the raw SVG, try editing `y` from `100` to `0` directly in DevTools. The bar jumps to the top. Now change it to `200`. The bar shrinks. You are directly manipulating the DOM.
5. In the Console panel, type: `d3.select("#chart-d3 rect").attr("fill", "tomato")` and press Enter. The bar in the second chart turns red. This is live DOM manipulation from the console — exactly what D3 does programmatically.

---

## Pitfalls

### Pitfall 1: Forgetting `createElementNS` when using the raw DOM API

SVG elements live in a different XML namespace than HTML elements. If you call `document.createElement("rect")`, the browser creates an HTMLUnknownElement, not an SVGRectElement, and it will not render. You must use `document.createElementNS("http://www.w3.org/2000/svg", "rect")`.

**D3 handles this for you.** When you call `d3.select("svg").append("rect")`, D3 detects that the parent is an SVG element and automatically uses the SVG namespace. This is one of the first real conveniences D3 provides over raw DOM code.

### Pitfall 2: Confusing `attr` and `style`

D3 has two methods for setting visual properties: `.attr()` and `.style()`.

- `.attr("fill", "steelblue")` sets the SVG *attribute* `fill`. This works fine for SVG presentation attributes and is the idiomatic D3 approach for SVG geometry and basic styling.
- `.style("fill", "steelblue")` sets the element's *inline CSS style* (`style="fill: steelblue"`). Inline styles have higher specificity than attributes and will override your stylesheet.

For geometry attributes (`x`, `y`, `width`, `height`, `r`, `cx`, `cy`) always use `.attr()`. For styling you might want to control from CSS — `opacity`, `cursor`, `font-size` — prefer `.style()` or a CSS class. For SVG presentation attributes like `fill` and `stroke`, either works, but `.attr()` is conventional and gives your CSS rules a chance to override via a class.

### Pitfall 3: Confusing the `y` coordinate with "value"

Beginners often set `y = dataValue` and end up with a chart where small values produce tall bars (starting near the top of the SVG) and large values produce short bars (starting near the bottom). The fix is the formula: `y = chartHeight - barHeight`. Bars always grow from the bottom of the SVG upward.

A concrete example: chart is `300px` tall, values range `0–300`.

| Data value | Bar height (px) | y (rect attribute) | Visual |
|---|---|---|---|
| 300 | 300 | 0 | Full-height bar |
| 150 | 150 | 150 | Half-height bar |
| 0 | 0 | 300 | Invisible (zero-height) |

When you introduce D3 scales in Lesson 4, a `scaleLinear` will handle this calculation for you — but only if you understand *why* you're doing `rangeMax - value`. Scales do not eliminate the coordinate system; they encode it.

### Pitfall 4: `.append()` changes what the chain targets

This one bites everyone at least once. Consider:

```js
const svg = d3.select("svg");
svg.append("rect").attr("x", 10); // sets x on the rect — correct
svg.attr("fill", "steelblue");    // sets fill on the SVG — probably wrong
```

versus:

```js
d3.select("svg")
  .append("rect")
  .attr("x", 10)
  .attr("fill", "steelblue");    // sets fill on the rect — correct
```

Once you call `.append()`, you are working with the *child* selection. If you need to keep a reference to the parent and the child, assign them to separate variables:

```js
const svg  = d3.select("svg");
const rect = svg.append("rect");

svg.attr("width", 400);  // targets svg
rect.attr("x", 10);      // targets rect
```

### Pitfall 5: Loading D3 with a plain `<script>` tag, not a module

If you write:

```html
<script src="https://cdn.jsdelivr.net/npm/d3@7"></script>
<script>
  import * as d3 from "d3"; // SyntaxError! Can't use import in a classic script
</script>
```

Classic `<script>` tags cannot use ES module `import` syntax. Either use `<script type="module">` for ESM imports, or use the UMD CDN build (which attaches `d3` as a global variable) with a classic script tag. Check the current D3 documentation for the exact CDN URLs and recommended loading pattern for your use case.

### Pitfall 6: Forgetting that the SVG needs explicit dimensions

An `<svg>` without `width` and `height` attributes (or CSS dimensions) may render at a default size of `300×150` or collapse entirely depending on the browser and context. Always set explicit dimensions on your root `<svg>`. In later lessons you will learn to derive these from the container element dynamically; for now, hardcoding is correct.

---

## Terms Used

**DOM (Document Object Model)**
The browser's in-memory tree representation of an HTML or XML document. Every tag in your markup becomes a node in this tree. JavaScript can read and write any node directly; changes take effect immediately in the rendered page.

**SVG (Scalable Vector Graphics)**
An XML-based vocabulary for describing two-dimensional graphics. SVG elements are part of the DOM, so each shape is a live, individually addressable object — unlike canvas pixels, which the browser does not retain.

**Selection**
D3's core abstraction. A Selection wraps one or more DOM nodes and exposes a chainable API (`attr`, `style`, `text`, `on`, `append`, `data`, etc.) for reading and writing them in bulk.

**`d3.select()`**
The entry point to D3's selection system. Accepts a CSS selector string or a DOM node; returns a Selection wrapping the first matching element.

**`d3.selectAll()`**
Like `d3.select()` but wraps *all* matching elements in one Selection. Not used in this lesson but introduced here because it appears constantly from Lesson 2 onward.

**`.attr(name, value)`**
Sets an HTML/SVG attribute on every node in the Selection. Returns the same Selection, enabling chaining. With no `value` argument it reads the attribute instead.

**`.style(name, value)`**
Sets an inline CSS style property on every node in the Selection. Higher specificity than `.attr()` for presentation properties.

**`.append(tagName)`**
Creates a new element of the given tag name as a child of each node in the Selection, then returns a *new* Selection wrapping those created children.

**SVG coordinate system**
The space in which SVG elements are positioned. Origin `(0,0)` is the top-left corner of the `<svg>` element. `x` increases to the right; `y` increases downward.

**Namespace (XML)**
SVG elements require the namespace URI `http://www.w3.org/2000/svg` to be interpreted as SVG rather than HTML. D3 handles namespace inference automatically when appending to SVG parents.

**`<rect>`**
The SVG element for a filled rectangle. Positioned by `x` (left edge) and `y` (top edge); sized by `width` and `height`.

**`<g>` (group)**
An SVG grouping element with no visual output of its own. Used to organize related marks and apply shared transforms (e.g., `transform="translate(40, 20)"`).

**Presentation attribute**
An SVG attribute that controls visual appearance — `fill`, `stroke`, `opacity`, etc. These can be overridden by CSS. D3's `.attr()` sets them.

**Fluent interface / method chaining**
A pattern where methods return the object they were called on (`this`), enabling a sequence of calls to be written as one unbroken expression. D3 uses this throughout.

**ES module (`type="module"`)**
A script tag mode that enables the `import`/`export` syntax of modern JavaScript. Required when loading D3 via ESM CDN builds.

---

## Going Deeper

**Immediate next step — the D3 source**
Open `https://github.com/d3/d3-selection` in a browser and read the `src/select.js` file. It is short. You will recognize the namespace detection logic and the `element.setAttribute` calls inside D3's own `.attr()` implementation. Seeing the wrapper stripped away makes the abstraction concrete.

**SVG coordinate system — practice exercise**
Draw five `<rect>` elements at `x` values of `0, 80, 160, 240, 320`, all with `y=0` and `height=50`. Now draw the same five rects but make them "grow from the bottom" of a `200px`-tall SVG by setting `y = 200 - height` for each. Try changing heights dynamically in DevTools.

**`viewBox` and responsive SVGs**
Everything in this lesson uses fixed pixel dimensions. In real charts you want SVGs that resize with their container. The `viewBox` attribute and `preserveAspectRatio` are how SVG handles this. This topic returns properly in Lesson 10 (Responsive, Reusable Chart Components), but it is worth reading the MDN article on `viewBox` now so the concept has time to settle.

**What comes next — Lesson 2**
The next rung, *Selections: Grabbing Nodes and Setting Attributes*, goes deep on the Selection object you just touched. You will learn `selectAll`, how selections handle multiple nodes in parallel, the difference between `attr` and `property`, and how to attach event listeners — all of which are prerequisites for the data join in Lesson 3. The mental model to carry forward: a Selection is a set of nodes that you can command as a unit. Right now you have worked with sets of one. Next, you work with sets of many.
