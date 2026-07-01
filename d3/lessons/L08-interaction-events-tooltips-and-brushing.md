# Interaction: Events, Tooltips, Zoom, and Brushing
> **Visualization becomes a tool**: D3's event model, pointer tracking, bisector-based crosshairs, brush range selection, and zoom transform turn a static chart into something the user can explore.

**Tier:** Advanced  ·  **Lesson handle:** Add a moving crosshair tooltip to the rung-6 line chart using a bisector to find the nearest datum, then drop a `d3.brush` on it so dragging a region emits a selected domain you could use to filter a second linked chart.

---

## Intuition

Picture a flight-tracking website. The map is beautiful but inert until you hover over a route and a callout card tells you the airline, gate, and delay. Click and drag a region of the map and the sidebar list filters to only those flights. That is interaction in its purest form: the pointer becomes a query, the selection becomes a filter, and two previously independent panels become a coordinated view.

D3 achieves the same thing with three collaborating ideas:

1. **Event listeners on SVG elements** — the same browser event system you already know (`click`, `mousemove`, `pointerenter`) but accessed through D3's `.on()` method, which automatically binds the datum living on that element to the handler.

2. **Pointer position math** — the `d3.pointer(event, container)` helper converts raw browser coordinates to the coordinate space of your SVG, and a **bisector** function does a binary search on your data array to find the nearest datum along the x-axis in O(log n) time.

3. **Gesture recognizers** — `d3-brush` wraps the drag-select gesture into a reusable behavior, just as `d3-zoom` wraps pan and pinch-to-zoom. You attach them to a group, listen for their events, and receive back a selection or transform that you apply to whatever other chart you like.

Think of these three pieces as: *listen → locate → respond*. The listener fires on user gesture. The locator maps pixels back to data. The responder updates DOM — whether that is moving a crosshair line, showing a tooltip card, or re-scaling a linked chart.

---

## What's Actually Happening

### The `.on()` method and datum binding

When you write:

```js
selection.on('mousemove', function(event, d) { ... });
```

D3 calls `addEventListener` on every node in the selection. The handler signature is `(event, d)` where `d` is the datum bound to that particular node via the data join you learned in rung 3. That binding is stored on the node itself as `node.__data__`; D3 just unpacks it for you. This is why you do not need a separate lookup table — the data travels with the element.

For elements that are not part of a data join (like an invisible overlay rectangle you draw purely to catch mouse events), `d` is `undefined` and you rely on `d3.pointer` to locate where in data-space the cursor sits.

### `d3.pointer(event, container)`

The browser's `event.clientX` / `event.clientY` are in viewport pixels. SVG has its own local coordinate system, potentially translated, scaled, or embedded inside a scrollable page. `d3.pointer(event, container)` subtracts the container's bounding box and accounts for any SVG `transform` currently applied, returning `[x, y]` in SVG user units. Always use this rather than `event.offsetX` — `offsetX` misbehaves on nested elements and across browsers.

### Bisector: binary search on sorted data

Given a sorted array of dates, `d3.bisector(d => d.date).left` returns a function that accepts `(array, value)` and binary-searches for the insertion point. You compare the neighbors at `index - 1` and `index` to find which datum is closer to the cursor's x value. This is O(log n) — fine for any real dataset.

```js
const bisect = d3.bisector(d => d.date).left;

function nearestDatum(xPixel) {
  const xDate = xScale.invert(xPixel);       // pixels → data domain
  const i = bisect(data, xDate, 1);          // binary search
  const a = data[i - 1];
  const b = data[i];
  return b && (xDate - a.date) > (b.date - xDate) ? b : a;
}
```

`xScale.invert` is the reverse of the scale you built in rung 4 — it maps pixels back to a domain value, which is why scales earn their keep: they are two-way.

### The invisible overlay

You rarely attach `mousemove` directly to the line path. A path's hit region is only the stroke itself — move the cursor one pixel to the side and the event stops firing. The fix is an invisible `<rect>` covering the full plot area, placed last in the SVG so it sits on top, with `fill: none` and `pointer-events: all`. All mouse events land on this rect; your handler then does the bisector math to find the nearest point.

### `d3-brush`

`d3.brushX()` is a behavior: you call it on a `<g>` element and it installs drag listeners that paint the familiar translucent selection rectangle. On every drag event it emits a `brush` event (and `start` / `end` variants) whose `event.selection` is `[x0, x1]` in pixel coordinates. Map those back through `xScale.invert` and you have a date range — the domain selection — ready to pass to a second chart.

```js
const brush = d3.brushX()
  .extent([[0, 0], [width, height]])
  .on('brush end', brushed);

brushGroup.call(brush);   // installs the behavior

function brushed(event) {
  if (!event.selection) return;          // click with no drag
  const [x0, x1] = event.selection.map(xScale.invert);
  // x0 and x1 are now Date objects — use them to filter or re-scale
}
```

D3 adds `<rect class="selection">` and handle rectangles to the group automatically; you can style them with CSS.

### `d3-zoom`

`d3.zoom()` works the same way — attach it to an element, listen for `zoom` events, and receive `event.transform`, a `d3.ZoomTransform` object with `.x`, `.y`, and `.k` (scale factor). The canonical pattern for semantic zoom (where axes and data points reposition rather than the whole SVG stretching) is:

```js
const zoom = d3.zoom()
  .scaleExtent([1, 8])
  .on('zoom', ({ transform }) => {
    const newX = transform.rescaleX(xScale);  // a rescaled copy
    xAxisGroup.call(xAxis.scale(newX));        // redraw axis
    path.attr('d', line.x(d => newX(d.date))); // redraw line
  });

svg.call(zoom);
```

`transform.rescaleX(scale)` returns a new scale — it does not mutate the original — so your brush (which still uses `xScale`) is unaffected.

### Coordinated views

A coordinated view is nothing more than two charts sharing a piece of state. That state might be a domain array, a Set of selected IDs, or a reactive store. The brush handler updates the state; the second chart's redraw function reads it. No framework required — a plain module-level variable and a `redraw()` call suffice for a single-page example.

### Pointer events and hit targets

`pointer-events: none` on elements that should not block mouse input (e.g., the crosshair lines themselves). `pointer-events: all` on invisible overlay rects that must catch events despite having `fill: none`. Getting this wrong is the most common cause of "my mousemove stops firing when the cursor crosses the path."

---

## The Workflow (copy this)

1. **Start from the rung-6 line chart** — you need an SVG with margin convention, an `xScale` (time), a `yScale` (linear), a `line` generator, and a `<path>` for the series.

2. **Add an overlay rect** — append a `<rect>` after the path, same width/height as the plot, `fill: none`, `pointer-events: all`. This is your event catcher.

3. **Build the bisector** — `const bisect = d3.bisector(d => d.date).left;`. Write a helper `nearest(xPx)` that inverts the scale, bisects, and returns the closest datum.

4. **Add crosshair elements** — two `<line>` elements (vertical and horizontal) and a `<circle>` snapped to the current point, plus a `<g>` tooltip group containing a `<rect>` background and `<text>` elements for label and value. Set all to `display: none` initially.

5. **Wire `mousemove` on the overlay rect** — call `d3.pointer`, find the nearest datum, position the crosshair elements, fill the tooltip text, and set everything to `display: block`.

6. **Wire `mouseleave`** — hide the crosshair group.

7. **Add a brush group** — append `<g class="brush">` before the overlay rect (so brush handles still receive pointer events). Create `d3.brushX()` with extent `[[0,0],[width,height]]` and call it on the group.

8. **Handle the brush event** — map `event.selection` through `xScale.invert` to get a date range. Log it first, then pass it to whatever linked view you want to update.

9. **Style** — CSS for `.selection` fill and stroke, crosshair stroke-dasharray, tooltip card background.

10. **Test edge cases** — drag to the very left edge (bisector returns index 0), hover beyond the last date, rapid mouse movement.

---

## Produce the Artifact

Below is a complete, self-contained example. It builds on the rung-6 line chart and adds a crosshair tooltip plus a brush whose selection is logged. Adapt the `data` array and accessor names to your own dataset.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>L08 – Interaction</title>
  <style>
    body { font-family: sans-serif; background: #f9f9f9; }

    /* Crosshair lines */
    .crosshair-x, .crosshair-y {
      stroke: #888;
      stroke-width: 1px;
      stroke-dasharray: 4 3;
      pointer-events: none;
    }

    /* Snap dot */
    .snap-dot {
      fill: steelblue;
      stroke: white;
      stroke-width: 2px;
      pointer-events: none;
    }

    /* Tooltip card */
    .tooltip-bg {
      fill: white;
      stroke: #ccc;
      rx: 4;
    }
    .tooltip-label {
      font-size: 11px;
      fill: #666;
    }
    .tooltip-value {
      font-size: 13px;
      font-weight: bold;
      fill: #222;
    }

    /* Brush */
    .brush .selection {
      fill: steelblue;
      fill-opacity: 0.15;
      stroke: steelblue;
      stroke-width: 1px;
    }
  </style>
</head>
<body>
<svg id="chart"></svg>

<script type="module">
import * as d3 from 'https://cdn.jsdelivr.net/npm/d3@7/+esm';

// ── 1. Data ──────────────────────────────────────────────────────────────────
// Replace with your real data. Each object must have { date: Date, value: number }.
const parseDate = d3.timeParse('%Y-%m-%d');
const raw = [
  { date: '2024-01-01', value: 42 },
  { date: '2024-02-01', value: 58 },
  { date: '2024-03-01', value: 51 },
  { date: '2024-04-01', value: 75 },
  { date: '2024-05-01', value: 63 },
  { date: '2024-06-01', value: 88 },
  { date: '2024-07-01', value: 72 },
  { date: '2024-08-01', value: 95 },
  { date: '2024-09-01', value: 84 },
  { date: '2024-10-01', value: 110 },
  { date: '2024-11-01', value: 99 },
  { date: '2024-12-01', value: 120 },
];
const data = raw.map(d => ({ date: parseDate(d.date), value: +d.value }));

// ── 2. Dimensions (margin convention from rung 4) ────────────────────────────
const margin = { top: 20, right: 30, bottom: 40, left: 50 };
const totalW  = 700;
const totalH  = 400;
const width   = totalW - margin.left - margin.right;
const height  = totalH - margin.top  - margin.bottom;

// ── 3. SVG scaffold ──────────────────────────────────────────────────────────
const svg = d3.select('#chart')
  .attr('width',  totalW)
  .attr('height', totalH);

const g = svg.append('g')
  .attr('transform', `translate(${margin.left},${margin.top})`);

// ── 4. Scales ────────────────────────────────────────────────────────────────
const xScale = d3.scaleTime()
  .domain(d3.extent(data, d => d.date))
  .range([0, width]);

const yScale = d3.scaleLinear()
  .domain([0, d3.max(data, d => d.value) * 1.1])
  .range([height, 0]);

// ── 5. Axes ──────────────────────────────────────────────────────────────────
g.append('g')
  .attr('transform', `translate(0,${height})`)
  .call(d3.axisBottom(xScale).ticks(6));

g.append('g')
  .call(d3.axisLeft(yScale));

// ── 6. Line generator and path ───────────────────────────────────────────────
const line = d3.line()
  .x(d => xScale(d.date))
  .y(d => yScale(d.value))
  .curve(d3.curveMonotoneX);

g.append('path')
  .datum(data)
  .attr('fill', 'none')
  .attr('stroke', 'steelblue')
  .attr('stroke-width', 2)
  .attr('d', line);

// ── 7. Bisector ──────────────────────────────────────────────────────────────
const bisect = d3.bisector(d => d.date).left;

function nearestDatum(xPixel) {
  const xDate = xScale.invert(xPixel);
  const i = bisect(data, xDate, 1);
  const a = data[i - 1];
  const b = data[i];
  if (!a) return b;
  if (!b) return a;
  return (xDate - a.date) > (b.date - xDate) ? b : a;
}

// ── 8. Crosshair elements ────────────────────────────────────────────────────
const crosshair = g.append('g')
  .attr('class', 'crosshair')
  .style('display', 'none');

crosshair.append('line').attr('class', 'crosshair-x')
  .attr('y1', 0).attr('y2', height);   // vertical line

crosshair.append('line').attr('class', 'crosshair-y')
  .attr('x1', 0).attr('x2', width);   // horizontal line

crosshair.append('circle')
  .attr('class', 'snap-dot')
  .attr('r', 5);

// ── 9. Tooltip card ──────────────────────────────────────────────────────────
const tooltip = g.append('g')
  .attr('class', 'tooltip-card')
  .style('display', 'none');

const tooltipBg = tooltip.append('rect')
  .attr('class', 'tooltip-bg')
  .attr('width', 120)
  .attr('height', 44)
  .attr('rx', 4)
  .attr('fill', 'white')
  .attr('stroke', '#ccc');

const tooltipLabel = tooltip.append('text')
  .attr('class', 'tooltip-label')
  .attr('x', 8).attr('y', 16);

const tooltipValue = tooltip.append('text')
  .attr('class', 'tooltip-value')
  .attr('x', 8).attr('y', 34);

const formatDate  = d3.timeFormat('%b %d, %Y');
const formatValue = d3.format(',.1f');

// ── 10. Overlay rect (the mouse catcher) ─────────────────────────────────────
// Placed after the crosshair so it sits on top and receives all pointer events.
// pointer-events: all is needed because fill: none would normally make it
// transparent to events in some browsers.
const overlay = g.append('rect')
  .attr('width', width)
  .attr('height', height)
  .attr('fill', 'none')
  .style('pointer-events', 'all');

// ── 11. Mouse handlers ───────────────────────────────────────────────────────
overlay
  .on('mouseenter', () => {
    crosshair.style('display', null);
    tooltip.style('display', null);
  })
  .on('mouseleave', () => {
    crosshair.style('display', 'none');
    tooltip.style('display', 'none');
  })
  .on('mousemove', function(event) {
    const [mx] = d3.pointer(event, g.node());
    const d = nearestDatum(mx);

    const cx = xScale(d.date);
    const cy = yScale(d.value);

    // Move vertical crosshair line
    crosshair.select('.crosshair-x')
      .attr('x1', cx).attr('x2', cx);

    // Move horizontal crosshair line
    crosshair.select('.crosshair-y')
      .attr('y1', cy).attr('y2', cy);

    // Snap dot
    crosshair.select('.snap-dot')
      .attr('cx', cx).attr('cy', cy);

    // Tooltip position — flip to left side when near right edge
    const tooltipW = 120;
    const tooltipX = cx + 10 + tooltipW > width ? cx - tooltipW - 10 : cx + 10;
    const tooltipY = Math.max(0, cy - 22);

    tooltip.attr('transform', `translate(${tooltipX},${tooltipY})`);
    tooltipLabel.text(formatDate(d.date));
    tooltipValue.text(formatValue(d.value));
  });

// ── 12. Brush ────────────────────────────────────────────────────────────────
// The brush group is inserted BEFORE the overlay so the overlay's pointer-events
// do not block the brush handle grabs. We re-raise the overlay after the brush.
const brushGroup = g.insert('g', '.crosshair')   // insert before crosshair
  .attr('class', 'brush');

const brush = d3.brushX()
  .extent([[0, 0], [width, height]])
  .on('brush end', brushed);

brushGroup.call(brush);

function brushed(event) {
  // A click without drag sets event.selection to null — ignore it
  if (!event.selection) return;

  const [x0, x1] = event.selection.map(xScale.invert);

  console.log('Brush selection (domain):',
    formatDate(x0), '→', formatDate(x1));

  // ── Linked view hook ──────────────────────────────────────────────────────
  // In a real two-panel dashboard you would call something like:
  //   detailChart.setDomain([x0, x1]);
  // For now, we just log. The key point: you now have Date objects
  // you can use to filter data for any other chart on the page.
}

// Raise the overlay so it intercepts mousemove even when no brush is active
overlay.raise();

</script>
</body>
</html>
```

### What each section demonstrates

| Section | Concept |
|---|---|
| `nearestDatum` | Bisector binary search + `xScale.invert` |
| Overlay `<rect>` | Hit-target pattern; `pointer-events: all` on `fill: none` |
| `mousemove` handler | `d3.pointer`, crosshair repositioning, tooltip flip logic |
| `brushGroup` insertion order | Why brushes must precede the overlay in the DOM |
| `brushed` callback | Reading `event.selection`, mapping to domain, linking views |

---

## Pitfalls

### 1. Attaching `mousemove` directly to the `<path>`

**Symptom:** The tooltip appears only when the cursor grazes the line stroke, vanishes the moment the cursor moves a few pixels away.

**Fix:** Add an invisible overlay `<rect>` covering the full plot area (see step 2 in the workflow). The path's hit area is only its stroke; the rect covers the entire plot.

---

### 2. Using `event.offsetX` instead of `d3.pointer`

**Symptom:** Tooltip snaps to wrong positions when the page is scrolled, when the SVG is embedded inside a transformed element, or when nested SVG elements fire the event.

**Fix:** Always use `d3.pointer(event, referenceNode)`. Pass the `<g>` that has the margin transform as the reference node, not the `<svg>` — otherwise you have to subtract the margins yourself.

---

### 3. The brush blocks the tooltip

**Symptom:** Once a brush selection exists, `mousemove` on the overlay stops firing because the brush's internal `<rect class="overlay">` sits on top.

**Fix:** Understand the DOM stacking order. D3's brush installs its own overlay rect. You need to either (a) place your mouse-catcher inside the brush group so brush events propagate out, or (b) re-raise your overlay rect after calling `.call(brush)`. The example above uses `.raise()` for clarity. In production, using `pointer-events: none` on the brush's selection rectangle and listening on a sibling element is cleaner.

---

### 4. Bisector returns index 0 or data.length

**Symptom:** Accessing `data[i - 1]` throws when `i === 0`, or `data[i]` is `undefined` when `i === data.length`.

**Fix:** Guard both neighbors:
```js
const a = data[i - 1];
const b = data[i];
if (!a) return b;
if (!b) return a;
```
This is shown in `nearestDatum` above.

---

### 5. Brush and zoom fighting each other

**Symptom:** You attach both `d3.brushX()` and `d3.zoom()` to the same element. Dragging triggers both.

**Fix:** Attach them to different elements. A common pattern is a "focus + context" chart: the smaller context chart has the brush; the larger focus chart has the zoom. Alternatively, use keyboard modifiers to switch modes. Never attach both behaviors to the same node without explicit mode switching.

---

### 6. Tooltip card text overflows its background rect

**Symptom:** Long date strings extend past the tooltip background.

**Fix:** Either size the `<rect>` dynamically after setting the text (measure with `node.getBBox()`), or use a fixed-width format. For production, an HTML `<div>` absolutely positioned over the SVG is far easier to style and avoids the text-measurement problem entirely:

```js
const tipDiv = d3.select('body').append('div')
  .style('position', 'absolute')
  .style('pointer-events', 'none')
  .style('display', 'none');

// In mousemove:
tipDiv
  .style('display', 'block')
  .style('left', (event.pageX + 12) + 'px')
  .style('top',  (event.pageY - 28) + 'px')
  .html(`<strong>${formatDate(d.date)}</strong><br>${formatValue(d.value)}`);
```

---

### 7. Forgetting `pointer-events: none` on crosshair elements

**Symptom:** The crosshair lines themselves catch mouse events, causing the tooltip to flicker or the `mouseleave` to fire prematurely when the cursor crosses a crosshair line.

**Fix:** Add `pointer-events: none` to every decorative element (crosshair lines, snap dot, tooltip group). Only the overlay rect should receive pointer events.

---

### 8. Brush `event.selection` is null on a simple click

**Symptom:** Clicking inside the chart area without dragging throws an error because `event.selection` is `null` and you try to destructure it.

**Fix:** Guard the callback immediately:
```js
function brushed(event) {
  if (!event.selection) return;  // click with no drag — do nothing
  ...
}
```

---

### 9. Linked chart does not update when brush moves

**Symptom:** The brush fires correctly (logged domain looks right) but the second chart never redraws.

**Fix:** Trace the data flow. The most common cause is that the second chart's redraw function closes over a stale reference to the original scale. The brush produces new domain values; the second chart must call `scale.domain(newDomain)` and then redraw its path, axis, and any other dependent elements. Confirm you are calling `redraw()` inside both `'brush'` and `'end'` events, not just `'end'`.

---

### 10. `xScale.invert` is not a function

**Symptom:** Runtime error when trying to convert brush pixel coordinates back to domain values.

**Fix:** `invert` only exists on continuous scales (time, linear, log, etc.). If you used `scaleBand` or `scaleOrdinal`, there is no built-in inverse. For ordinal scales you need a manual lookup: find the band whose `[x, x + bandwidth]` range contains the pixel.

---

## Terms Used

**`.on(type, handler)`**
D3's method for attaching a DOM event listener to every node in a selection. The handler receives `(event, datum)` — the datum is the value bound to that node by the data join.

**`d3.pointer(event, node)`**
Converts browser-viewport coordinates from a pointer event into the local coordinate space of `node`. Returns `[x, y]` in SVG user units.

**bisector**
`d3.bisector(accessor)` creates an object with `.left` and `.right` methods that binary-search a sorted array for an insertion point. Used to find the nearest datum to the cursor in O(log n) time.

**`scale.invert(pixels)`**
The reverse of a continuous scale: maps an output value (pixels) back to the input domain (e.g., a `Date`). Only available on continuous scales.

**overlay rect**
An invisible `<rect>` drawn over the full plot area with `fill: none` and `pointer-events: all`, used as a single, reliable target for mouse and touch events instead of trying to catch them on narrow path strokes.

**`d3.brushX()` / `d3.brushY()` / `d3.brush()`**
Behavior factories that install drag-select gesture handlers on a `<g>` element. Fire `start`, `brush`, and `end` events with `event.selection` containing pixel coordinates of the dragged extent.

**`event.selection`**
The current selection of a brush: `[x0, x1]` for `brushX`, `[[x0,y0],[x1,y1]]` for 2-D brush, or `null` if no selection exists.

**`d3.zoom()`**
Behavior factory for pan and zoom gestures. Fires `zoom` events with `event.transform`, a `d3.ZoomTransform` with `.x`, `.y`, `.k`.

**`transform.rescaleX(scale)`**
Returns a new copy of `scale` with its domain adjusted to reflect the current zoom transform, without mutating the original scale.

**semantic zoom**
Zooming strategy where data points and axes reposition/rescale to show more detail, as opposed to geometric zoom where the entire SVG image is simply scaled up.

**coordinated views**
Two or more charts sharing a piece of mutable state (e.g., a selected date range) so that interaction with one automatically updates the other.

**`pointer-events: none`**
CSS property that makes an element transparent to pointer (mouse/touch) events, letting them fall through to elements below.

**`pointer-events: all`**
CSS property that forces an element to receive pointer events even when it has `fill: none` or `opacity: 0`.

**crosshair**
A pair of perpendicular lines (one vertical, one horizontal) that follow the cursor and intersect at the snapped data point, giving the viewer precise x and y coordinates at a glance.

**snap-to-nearest**
The UX pattern where the tooltip and crosshair jump to the exact data point nearest the cursor rather than interpolating between points, making individual observations readable.

---

## Going Deeper

**Event delegation at scale** — When you have thousands of elements, individual `mouseover` listeners on each become expensive. Attach a single listener to the parent `<g>`, then read `event.target.__data__` to determine which child was hit. This is the same delegation pattern used in the DOM long before D3.

**HTML tooltip vs. SVG tooltip** — For anything more complex than a label and a value, use an absolutely positioned `<div>`. HTML lets you use CSS flexbox, borders, images, and system fonts without fighting `getBBox`. Position it with `event.pageX` / `event.pageY` plus a small offset. Remove or hide it on `mouseleave`.

**Touch and pointer events** — `mousemove` does not fire on touch screens. Use `pointermove` instead (it unifies mouse, touch, and stylus). For brush and zoom, D3 already handles touch events internally, but your custom overlay listeners need updating.

**Focus + context pattern** — A classic two-panel layout: a small "context" chart at the bottom shows the full date range with a brush; a tall "focus" chart at the top shows only the brushed range in detail. The brush's `end` handler updates the focus chart's `xScale.domain([x0, x1])` and redraws. This is covered in the official D3 brush examples and is the canonical way to explore time-series data.

**Debouncing and throttling** — `mousemove` fires at screen refresh rate (~60 Hz). If your update handler is expensive (redraws a large canvas, fires a network request), wrap it with `requestAnimationFrame` or a lodash-style `throttle`. Brush `'brush'` events also fire continuously while dragging; consider using only `'end'` if the linked redraw is slow.

**d3-zoom + d3-brush together** — Combining both requires careful thought about which element owns which gesture. The standard approach is a two-chart layout: brush on the context chart, zoom on the focus chart, with each updating the other's state when it changes.

**Rung 9 preview — Layouts and the SVG/Canvas decision** — Once your chart becomes interactive, performance matters. A force-directed graph with 5,000 nodes and drag-to-reposition is where the DOM stops scaling. Rung 9 introduces layout algorithms (force, tree, pack, stack) and teaches you when to abandon SVG in favor of a `<canvas>` with a quadtree for hit detection — the same interaction logic, but a fundamentally different rendering substrate.
