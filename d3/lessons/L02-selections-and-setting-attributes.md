# Selections: Grabbing Nodes and Setting Attributes

> **The selection is D3's cursor**: every attribute, style, and text change flows through it, and chaining keeps your intent readable top-to-bottom.

**Tier:** Beginner  ·  **Lesson handle:** Select an existing SVG, append a group of three hardcoded circles, and set their radius, fill, and position purely through chained `.attr()`/`.style()` calls — proving you can drive the DOM from a selection without yet using data.

---

## Intuition

Imagine you are a lighting director on a theatre stage. You do not walk up to each bulb individually and rewire it. Instead you point a control board at a group of fixtures — the spotlights over stage-left, say — and you turn a single knob that dims all of them at once. You never touched the bulbs. You spoke to a representation of them.

That control board is D3's **selection**.

A selection is an object that holds references to one or more DOM nodes. Once you have it, every method you call — `.attr()`, `.style()`, `.text()` — propagates to every node in the group simultaneously. You do not write a loop. You do not query the DOM again. You just keep calling methods on the same object, stacking changes in a readable chain that reads almost like a sentence: *"Take these circles, set the radius to 30, fill them steelblue, move them to x=100."*

The second intuition worth building right now is that the chain does not return different objects at each step. Almost every D3 selection method returns **the same selection** so that the next method has something to call on. This is called **method chaining** and it is the grammatical backbone of all D3 code. Once you see it, you see it everywhere.

---

## What's Actually Happening

### The Selection Object

When you write:

```js
const svg = d3.select('#chart');
```

D3 queries the live DOM for the element with `id="chart"` and wraps the result in a `Selection` object. Internally a selection is a nested array of arrays — groups of nodes, with a parent tracking context — but you almost never interact with that structure directly. What matters is that the object exposes a rich API of chainable methods.

`d3.select(selector)` returns a selection containing **at most one** node — the first match. `d3.selectAll(selector)` returns a selection containing **all** matching nodes. Both accept any valid CSS selector string, or an actual DOM node/NodeList if you already have one from vanilla JS.

```js
d3.select('#chart')        // one element by id
d3.select('.tooltip')      // one element by class (first match)
d3.selectAll('circle')     // all circle elements in the document
d3.selectAll('.bar')       // all elements with class "bar"
```

Selections can also be **scoped** — called on an existing selection rather than on `d3` itself — which limits the search to descendants of the nodes already in the selection:

```js
const svg = d3.select('#chart');
const circles = svg.selectAll('circle'); // only circles inside #chart
```

This is the pattern you will use almost exclusively in practice. It keeps queries local and predictable.

### `.attr()` — SVG and HTML Attributes

```js
selection.attr(name, value)
```

`.attr()` sets an **attribute** on every node in the selection. Attributes are part of the markup itself — things like `cx`, `cy`, `r` on a circle, or `d` on a path, or `width` and `height` on an SVG element. They are the structural properties of the element.

```js
circle.attr('cx', 150)
      .attr('cy', 100)
      .attr('r', 30);
```

When you call `.attr()` with two arguments (name and value), it sets the attribute and returns the selection — so the next `.attr()` call chains directly. When you call `.attr()` with only a name, it **gets** the current attribute value and returns a string (not the selection), so you cannot chain after a getter.

### `.style()` — CSS Properties

```js
selection.style(property, value)
```

`.style()` sets an **inline CSS style** on the element. Visual presentation properties — color, font, opacity, stroke width — generally live here, though there is overlap with SVG's own presentational attributes (more on that in the Pitfalls section).

```js
circle.style('fill', 'steelblue')
      .style('stroke', '#333')
      .style('stroke-width', '2px');
```

The third optional argument to `.style()` is a priority string (`'important'`) for edge cases you will rarely need.

### `.text()` and `.html()`

For text-bearing elements like `<text>`, `<tspan>`, `<title>`, or any HTML element:

```js
selection.text('Hello, D3');   // sets textContent (safe, no XSS)
selection.html('<em>Hi</em>'); // sets innerHTML (powerful but risky)
```

Prefer `.text()` unless you genuinely need to inject markup.

### `.classed()`

```js
selection.classed('active', true);   // adds class "active"
selection.classed('active', false);  // removes class "active"
selection.classed('active');         // returns boolean — breaks chain
```

`.classed()` is a toggle helper for CSS classes. The second argument is a boolean. It is smarter than manually concatenating class strings because it leaves other existing classes untouched.

### `.property()`

```js
input.property('value', 'default text');
checkbox.property('checked', true);
```

`.property()` is for DOM **properties** — the live JavaScript object state that does not always map 1:1 to an attribute. The canonical example is `<input>` elements: `value` is a property (reflects current user input), while the `value` attribute is only the initial value. Use `.property()` when you need to interact with form controls or other mutable DOM state.

### `.append()` and `.remove()`

```js
const g = svg.append('g');           // adds a <g> child, returns selection of the new <g>
const circle = g.append('circle');   // adds a <circle> inside that <g>
```

`.append(tagName)` creates a new child element of the given type, inserts it as the last child of each node in the selection, and returns a **new selection** pointing at the appended elements. This is the first point in the chain where the selection changes — after `.append()`, all subsequent calls act on the newly created elements, not the parent.

`.remove()` is the inverse: it detaches every node in the selection from the DOM and returns the detached selection.

```js
svg.selectAll('.old-bar').remove();
```

### `.insert()`

Like `.append()`, but takes a second argument — a CSS selector for the sibling before which to insert:

```js
svg.insert('rect', 'circle')  // inserts a rect before the first circle
```

This matters when z-order (paint order) is important, since SVG paints elements in document order.

---

## The Workflow (Copy This)

Here is the canonical sequence for placing hardcoded shapes with D3 selections. Follow these steps in order.

**1. Create an HTML file with an SVG element.**

You need a target node before D3 can select anything.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L02 — Selections</title>
</head>
<body>
  <svg id="chart" width="500" height="300"></svg>

  <script src="https://cdn.jsdelivr.net/npm/d3@7/dist/d3.min.js"></script>
  <script src="chart.js"></script>
</body>
</html>
```

Always load D3 before your own script. Check the D3 releases page for the current version number — do not hard-code a version you read somewhere without verifying.

**2. Select the SVG from JavaScript.**

```js
// chart.js
const svg = d3.select('#chart');
```

Open the browser console and type `svg.node()` — you will see the actual DOM element. This is how you verify a selection grabbed what you intended.

**3. Append a group element to act as a container.**

```js
const g = svg.append('g')
    .attr('transform', 'translate(50, 50)');
```

`<g>` is SVG's grouping element. It has no visual presence itself but accepts a `transform` attribute that shifts all its children at once. Wrapping your shapes in a `<g>` and translating it is the seed of the **margin convention** you will formalize in Lesson 4.

**4. Append three circles inside the group.**

Here is where chaining does real work. Each `.append()` returns a selection of the new element, and every `.attr()` call after it configures that element before you move on.

```js
// First circle
g.append('circle')
    .attr('cx', 0)
    .attr('cy', 0)
    .attr('r', 30)
    .attr('fill', 'steelblue');

// Second circle
g.append('circle')
    .attr('cx', 100)
    .attr('cy', 0)
    .attr('r', 40)
    .attr('fill', 'tomato');

// Third circle
g.append('circle')
    .attr('cx', 200)
    .attr('cy', 50)
    .attr('r', 25)
    .style('fill', 'seagreen')
    .style('stroke', '#333')
    .style('stroke-width', '3px');
```

Notice the third circle uses `.style()` instead of `.attr('fill', ...)` for its fill. Both work — for now. The Pitfalls section explains when they diverge.

**5. Open the file in a browser and inspect the DOM.**

Right-click any circle, choose "Inspect". You will see `<circle cx="..." cy="..." r="..." fill="...">` in the Elements panel, exactly as if you had typed it by hand. D3 produced real DOM nodes — there is no virtual layer between what D3 wrote and what the browser rendered. This is the key fact from Lesson 1 made concrete.

**6. Experiment with `.classed()` and `.text()`.**

Add a label near each circle to practice `.text()`:

```js
g.append('text')
    .attr('x', 0)
    .attr('y', 50)
    .attr('text-anchor', 'middle')
    .style('font-size', '12px')
    .text('Alpha');
```

Toggle a CSS class to change visual state without touching inline styles:

```js
// In your CSS or a <style> block:
// .highlighted { stroke: gold; stroke-width: 4px; }

d3.select('circle')   // selects the first circle
    .classed('highlighted', true);
```

---

## Produce the Artifact

Below is the complete `chart.js` for this lesson. It produces an SVG with three styled circles and three text labels, all placed with chained selections. Type it out rather than copy-pasting — the muscle memory of the chain syntax is the point.

```js
// chart.js — L02: Selections and Setting Attributes

const svg = d3.select('#chart');

// Container group, shifted from the top-left corner
const g = svg.append('g')
    .attr('transform', 'translate(60, 120)');

// --- Circle 1: positioned by attributes, filled by attribute ---
g.append('circle')
    .attr('cx', 0)
    .attr('cy', 0)
    .attr('r', 40)
    .attr('fill', 'steelblue')
    .attr('opacity', 0.85);

g.append('text')
    .attr('x', 0)
    .attr('y', 55)
    .attr('text-anchor', 'middle')
    .style('font-family', 'sans-serif')
    .style('font-size', '13px')
    .text('steelblue');

// --- Circle 2: fill via .style() to demonstrate the difference ---
g.append('circle')
    .attr('cx', 130)
    .attr('cy', 0)
    .attr('r', 50)
    .style('fill', 'tomato')
    .style('opacity', '0.85');

g.append('text')
    .attr('x', 130)
    .attr('y', 65)
    .attr('text-anchor', 'middle')
    .style('font-family', 'sans-serif')
    .style('font-size', '13px')
    .text('tomato');

// --- Circle 3: stroke + fill, .classed() for a CSS class ---
g.append('circle')
    .attr('cx', 270)
    .attr('cy', -20)
    .attr('r', 35)
    .attr('fill', 'seagreen')
    .attr('stroke', '#333')
    .attr('stroke-width', 3);

g.append('text')
    .attr('x', 270)
    .attr('y', 28)
    .attr('text-anchor', 'middle')
    .style('font-family', 'sans-serif')
    .style('font-size', '13px')
    .text('seagreen');

// Demonstrate .classed(): add a CSS class to the last circle
d3.selectAll('circle')
    .filter((d, i) => i === 2)   // third circle (index 2)
    .classed('featured', true);
```

Add this to your HTML's `<head>` to make `.featured` visible:

```html
<style>
  .featured {
    stroke: gold;
    stroke-width: 5px;
  }
</style>
```

When you load the page you should see three circles of different sizes and colors, each labeled, with the third circled in gold. Every visual property was set from JavaScript — the SVG markup you wrote was nothing but `<svg id="chart" ...>`.

### What to verify

- Open DevTools Elements panel. Each `<circle>` should have `cx`, `cy`, `r`, and either a `fill` attribute or an inline `style="fill:..."`, matching exactly which method you used.
- The `<g>` element should have `transform="translate(60, 120)"`.
- The third circle should have `class="featured"` in the markup.
- Removing `d3.select('#chart')` from `chart.js` (or changing the id to a nonexistent element) should produce no visible output and no error — D3 silently returns an empty selection rather than throwing.

---

## Pitfalls

### 1. `.attr('fill', ...)` vs `.style('fill', ...)` — they both work until CSS enters the picture

SVG defines `fill`, `stroke`, `stroke-width`, `opacity`, and a handful of others as **presentational attributes** that can be set either as attributes or as CSS properties. Both work, and the result looks identical in most cases.

The difference matters when stylesheets are involved. **CSS specificity always wins over presentational attributes.** If your stylesheet says `.bar { fill: orange; }` and you try to override it with `.attr('fill', 'steelblue')`, steelblue will lose. But `.style('fill', 'steelblue')` adds an inline style, which beats a class rule.

The practical guidance: use `.attr()` for geometry and structure (`cx`, `cy`, `r`, `d`, `transform`). Use `.style()` for visual presentation, especially anything you might want to override from CSS. Be consistent within a project.

### 2. `.attr()` with only one argument returns a string, not the selection

```js
// This breaks the chain — circle is now a string, not a selection
const circle = g.append('circle')
    .attr('cx', 100)
    .attr('r');         // getter! returns "0" or null, not the selection
    // .attr('fill', 'steelblue')  <-- TypeError: .attr is not a function
```

If you need to read a value out mid-chain, save the selection to a variable first, then read from it separately.

```js
const circle = g.append('circle').attr('cx', 100).attr('r', 30);
const currentR = circle.attr('r'); // read separately, after chain is done
```

### 3. `d3.select` vs `d3.selectAll` — the silent wrong-count bug

`d3.select('.bar')` returns a selection containing **one** element (the first match), even if a hundred `.bar` elements exist. Calling `.attr()` on it will only change one. If you meant all of them, use `d3.selectAll('.bar')`.

This bug is silent and partial — some elements change, most do not — which makes it easy to miss in a small example and maddening to track down in a large one.

### 4. `.append()` changes what the chain is targeting

This catches beginners constantly:

```js
const g = svg.append('g');   // g is now a selection of the <g>
g.attr('transform', 'translate(50,50)');  // sets on <g> — correct

const circle = g.append('circle');  // circle is a selection of the <circle>
g.attr('r', 30);    // this sets r on the <g>, which has no effect
circle.attr('r', 30);  // this is what you meant
```

The chain after `.append()` targets the new child, not the parent. Keep track of which variable holds which selection.

### 5. Forgetting units on style values

`.attr()` values for SVG geometry (`cx`, `cy`, `r`) are **unitless numbers** — SVG user units, which in an unscaled SVG equal pixels.

`.style()` values for CSS properties often require explicit units:

```js
circle.style('stroke-width', 3);      // may work but is technically wrong
circle.style('stroke-width', '3px');  // correct
```

For SVG presentation attributes used via `.style()`, unitless numbers are valid per the SVG spec. For layout-related CSS properties (`width`, `height`, `font-size`), always include the unit string.

### 6. Trying to select elements that do not exist yet

If your script runs before the DOM is parsed, `d3.select('#chart')` returns an empty selection (no nodes). The chain will not throw — it just silently does nothing — and you will spend twenty minutes wondering why the SVG is empty.

Fix: always place your `<script>` tags at the end of `<body>` (after the SVG), or wrap your code in a `DOMContentLoaded` listener. The HTML template in the Workflow section above demonstrates the correct placement.

### 7. `.text()` on a non-text element has no visible effect

`<circle>` elements do not render text content. If you call `.text('hello')` on a circle selection, the string goes into the DOM's `textContent` but SVG ignores it. Use a sibling `<text>` element positioned near the circle for labels.

---

## Terms Used

**Selection**
The core D3 object — a wrapper around one or more DOM nodes that exposes a chainable API for reading and writing attributes, styles, properties, and content.

**`d3.select(selector)`**
Returns a selection of at most one DOM node matching the CSS selector. Returns an empty selection (not an error) if nothing matches.

**`d3.selectAll(selector)`**
Returns a selection of all DOM nodes matching the CSS selector, in document order.

**Method chaining**
A programming pattern where each method returns the object it was called on (or a related object), enabling consecutive method calls in a single expression without intermediate variables.

**`.attr(name[, value])`**
Gets or sets an HTML/SVG attribute on every node in the selection. When called as a setter, returns the selection (chainable).

**`.style(property[, value[, priority]])`**
Gets or sets an inline CSS style on every node in the selection. When called as a setter, returns the selection (chainable).

**`.text([value])`**
Gets or sets the `textContent` of every node in the selection.

**`.classed(names[, value])`**
Adds (true) or removes (false) one or more CSS class names from every node in the selection. Does not disturb other existing classes.

**`.property(name[, value])`**
Gets or sets a DOM property (not attribute) — used primarily for form input state (`value`, `checked`).

**`.append(tagName)`**
Creates and inserts a new child element of the given tag inside each node in the selection. Returns a new selection targeting the appended elements.

**`.remove()`**
Detaches every node in the selection from the DOM. Returns the (now detached) selection.

**`.insert(tagName, before)`**
Like `.append()` but inserts before the first sibling matching the `before` selector.

**Presentational attribute**
An SVG attribute (`fill`, `stroke`, `opacity`, etc.) that is functionally equivalent to the corresponding CSS property, but lives in the element's attribute list rather than its style block. Can be overridden by CSS.

**Scoped selection**
A selection created by calling `.select()` or `.selectAll()` on an existing selection rather than on `d3` directly, limiting the DOM search to descendants of the parent selection's nodes.

**Empty selection**
A selection containing zero nodes. D3 returns empty selections instead of throwing when a query finds nothing. All chained methods on an empty selection are no-ops.

---

## Going Deeper

### The attr/style decision in production code

In real codebases you will often see a project-wide convention: geometry attributes (`cx`, `cy`, `r`, `d`, `x`, `y`, `width`, `height`, `transform`) go through `.attr()`, while visual presentation (`fill`, `stroke`, `font-size`, `opacity`) goes through either `.style()` or a stylesheet. The stylesheet approach centralizes theming; the inline-style approach keeps all state in JavaScript where transitions can interpolate it. Lesson 7 (Transitions) will make the tradeoff concrete, because D3's transition engine can interpolate `.style()` values but requires explicit configuration to interpolate `.attr()` values that are colors or lengths.

### Reading back values

Both `.attr()` and `.style()` work as getters when called with one argument. `.style()` as a getter has a second optional argument — `true` — that requests the **computed** style (resolved after stylesheets) rather than just the inline value. This is occasionally useful for measuring an element that has no inline style.

### The `selection.each()` and `selection.call()` patterns

`.each(function)` executes a function once per node in the selection, receiving the node's datum (data), index, and the full group. It is the escape hatch when a chained expression is not expressive enough. `.call(function)` executes a function once on the entire selection — the pattern used for D3 components and generators (axes, brushes, zooms) throughout the intermediate lessons.

### From selectAll to the data join

Every `selectAll` in this lesson selected elements that already existed. In Lesson 3 you will call `selectAll` on elements that **do not exist yet** — an empty selection — and then bind data to it. D3 computes the difference between the data array and the empty selection and hands you an `enter` selection of placeholder nodes ready to receive a `.append()`. That mechanism — the data join — is D3's central contribution to declarative DOM programming, and everything in this lesson is the vocabulary you need to read it fluently.

> **Next up — Lesson 3: The Data Join (enter / update / exit).** You already know how to grab a selection and set its attributes. The next rung teaches you to bind an array of data to a selection so that one datum drives one element — and so that adding, removing, or changing data automatically produces the right DOM mutations without a manual loop.
