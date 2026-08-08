# Layouts and the SVG/Canvas Decision
> **Algorithms first, pixels second**: D3 layouts compute positions; you choose how to draw them — and when the DOM runs out of road, Canvas takes over.

**Tier:** Expert  ·  **Lesson handle:** Build a force-directed graph that settles via a tick loop and is draggable, then re-render the same node set on a Canvas with a quadtree for hit-testing, and write a short note on the count at which you would switch from SVG to Canvas.

---

## Intuition

Think of a city planner. The planner does not build roads — they compute where roads should go, then hand blueprints to construction crews. D3 layouts are that planner. A force simulation does not draw nodes; it fills in `node.x` and `node.y`. A treemap algorithm does not paint rectangles; it fills in `node.x0`, `node.y0`, `node.x1`, `node.y1`. Once the algorithm finishes its work, you reach for the drawing primitives you already know from earlier rungs — `select`, `attr`, path generators — and place every element where the layout told you to.

That separation is liberating. The same hierarchy object can feed a tree, a cluster, a partition, a treemap, or a pack — switching layouts is usually a one-line change because the drawing code is already written.

The second half of this lesson adds a harder question: *when do you stop using SVG at all?* SVG is a retained-mode system. Every `<circle>` you put on screen is a live DOM node that the browser tracks, styles, hit-tests, and repaints. That machinery is wonderful at a few dozen nodes, acceptable at a few hundred, and catastrophic at tens of thousands. Canvas is an immediate-mode surface: you paint pixels, the browser forgets everything, and no DOM overhead accumulates. The price you pay is that Canvas has no built-in hit-testing — which is where D3's quadtree earns its place.

---

## What's Actually Happening

### The layout families

**Force simulation (`d3-force`)**

A force simulation is a physics engine running inside your JavaScript thread. It maintains an array of node objects and an optional array of link objects, then applies a collection of *forces* at each time step. Forces are just functions that nudge node velocities:

- `d3.forceManyBody()` — Barnes-Hut approximation of repulsion (or attraction) between every pair of nodes. The `strength` parameter is negative for repulsion, positive for gravity.
- `d3.forceCenter(cx, cy)` — pulls the whole graph's centre of mass toward a point so the layout does not drift off screen.
- `d3.forceLink(links)` — a spring that tries to hold connected nodes a target `distance` apart.
- `d3.forceCollide(radius)` — prevents nodes from overlapping; radius can be a function of the datum.
- `d3.forceX(x)` / `d3.forceY(y)` — soft attractor along one axis, useful for separating groups.

Each time step is called a *tick*. After each tick the simulation emits a `"tick"` event. You listen to that event and update your SVG element positions or issue a Canvas `clearRect` + repaint. The simulation runs "hot" (alpha near 1) and cools toward zero over roughly 300 ticks by default, after which it stops and emits `"end"`. You can reheat it with `simulation.alpha(0.3).restart()` whenever data changes or the user drags a node.

**Hierarchy layouts (`d3-hierarchy`)**

All hierarchy layouts start from a root node produced by `d3.hierarchy(data)`. This root has `.children`, `.depth`, `.height`, `.value` (if you called `.sum()`), and pointers back to parents. `data` itself is just a plain nested object:

```json
{
  "name": "root",
  "children": [
    { "name": "engineering", "children": [
      { "name": "frontend", "value": 12 },
      { "name": "backend",  "value": 18 }
    ]},
    { "name": "sales", "value": 9 }
  ]
}
```

```js
const root = d3.hierarchy(data).sum(d => d.value);
```

The five drawing layouts share that root:

| Layout | What it fills in | Shape used |
|---|---|---|
| `d3.tree()` | `node.x`, `node.y` | Paths from parent to child |
| `d3.cluster()` | same as tree, but leaves are at equal depth | Paths |
| `d3.partition()` | `node.x0 y0 x1 y1` (sunburst when polar) | Rects or arcs |
| `d3.treemap()` | same as partition | Filled rects |
| `d3.pack()` | `node.x`, `node.y`, `node.r` | Circles |

You call the layout as a function: `tree(root)` mutates the root and all descendants in place and returns the root.

**Stack and streamgraph (`d3-shape`)**

`d3.stack()` is not in `d3-hierarchy` but belongs in the same "algorithm" family. It takes a dataset of rows and a list of series keys, and produces a stacked array where each series has `[y0, y1]` baseline/top pairs per row. Feed that output into `d3.area()` with `.y0(d => yScale(d[0]))` and `.y1(d => yScale(d[1]))` to get a stacked area or streamgraph. The `offset` and `order` options control how baselines are computed — `d3.stackOffsetWiggle` with `d3.stackOrderInsideOut` produces the classic StreamGraph that minimises visual wiggle.

### The SVG/Canvas decision

SVG is a DOM tree. Every element participates in:
- **style resolution** (CSS cascade)
- **layout** (even `position: absolute` elements force the browser to check containment)
- **hit-testing** (the browser walks the tree on every `mousemove`)
- **painting** (the GPU compositor must track layers)

That overhead is roughly constant per node. Empirically — and the D3 community's rule of thumb has remained stable across browser generations — SVG begins to stutter noticeably somewhere in the **low thousands of nodes**. The exact threshold depends on node complexity (a `<circle>` is cheaper than a `<g>` with six children), animation, and the user's hardware. A common practical guideline is:

- **Under ~500 nodes**: use SVG freely; you get CSS, DevTools inspection, and accessibility for free.
- **500–2 000 nodes**: profile before deciding; static or slowly-updating SVG may still be fine.
- **Over ~2 000 simultaneously-animated nodes**: switch the marks layer to Canvas. Keep SVG for axes, labels, legends (low node count, high interactivity).

Verify current guidance against the D3 docs and recent browser benchmarks — these numbers shift as browsers improve.

### Canvas hit-testing with a quadtree

On Canvas, a `mousemove` gives you pixel coordinates. You have no `.closest()`, no event delegation, no `pointer-events` CSS. You need spatial lookup. D3's `d3.quadtree()` indexes points in O(log n) per query:

```js
const qt = d3.quadtree()
  .x(d => d.x)
  .y(d => d.y)
  .addAll(nodes);

canvas.addEventListener("mousemove", event => {
  const [mx, my] = d3.pointer(event, canvas);
  const found = qt.find(mx, my, 20); // within 20px radius
  // found is the nearest node datum, or undefined
});
```

After a force tick that moves nodes, call `qt.x(d => d.x).y(d => d.y)` on a freshly built tree (or remove and re-add all points). Rebuilding is O(n log n) but fast enough for interactive frame rates on tens of thousands of points.

### The hybrid pattern

The cleanest large-scale pattern is:

1. **Canvas** for all the data marks — circles, links, paths drawn with the 2D context.
2. **SVG overlay** (same size, `position: absolute`, `pointer-events: none`) for axes, gridlines, and annotations.

The Canvas handles the heavy lifting; the SVG retains its crisp text, its CSS theming, and its accessibility attributes without incurring per-datum DOM cost.

---

## The Workflow (copy this)

### Part A — Force-directed graph on SVG

1. **Install modules**
   ```
   npm install d3-force d3-selection d3-drag d3-zoom
   ```
   Or import the full bundle: `import * as d3 from "d3";`

2. **Prepare data** — nodes array (objects with at least an `id`) and links array (objects with `source` and `target` referencing node ids or indices).

3. **Create the simulation**
   ```js
   const simulation = d3.forceSimulation(nodes)
     .force("link",    d3.forceLink(links).id(d => d.id).distance(80))
     .force("charge",  d3.forceManyBody().strength(-300))
     .force("center",  d3.forceCenter(width / 2, height / 2))
     .force("collide", d3.forceCollide(nodeRadius + 2));
   ```

4. **Draw links and nodes** — append SVG `<line>` elements for links and `<circle>` (or `<g>`) for nodes.

5. **Wire the tick handler**
   ```js
   simulation.on("tick", () => {
     linkSel
       .attr("x1", d => d.source.x)
       .attr("y1", d => d.source.y)
       .attr("x2", d => d.target.x)
       .attr("y2", d => d.target.y);
     nodeSel
       .attr("cx", d => d.x)
       .attr("cy", d => d.y);
   });
   ```

6. **Add drag** — drag fixes a node in place while the user holds it, then releases it:
   ```js
   function drag(simulation) {
     return d3.drag()
       .on("start", (event, d) => {
         if (!event.active) simulation.alphaTarget(0.3).restart();
         d.fx = d.x; d.fy = d.y;
       })
       .on("drag", (event, d) => {
         d.fx = event.x; d.fy = event.y;
       })
       .on("end", (event, d) => {
         if (!event.active) simulation.alphaTarget(0);
         d.fx = null; d.fy = null;
       });
   }
   nodeSel.call(drag(simulation));
   ```

   ```mermaid
   sequenceDiagram
       participant User
       participant Drag as d3.drag handler
       participant Sim as Simulation

       User->>Drag: mousedown on node
       Drag->>Sim: alphaTarget(0.3).restart()
       Drag->>Sim: d.fx = d.x, d.fy = d.y
       loop while dragging
           User->>Drag: mousemove
           Drag->>Sim: d.fx = event.x, d.fy = event.y
           Sim-->>Drag: tick event, node repositioned
       end
       User->>Drag: mouseup
       Drag->>Sim: alphaTarget(0)
       Drag->>Sim: d.fx = null, d.fy = null
       Sim-->>Sim: alpha decays back toward 0, graph settles
   ```

   *Dragging pins a node with fx/fy and keeps the simulation hot — releasing must reset alphaTarget or the layout never cools.*

7. **Update on data change** — call `simulation.nodes(newNodes)`, update link force data, bump alpha, restart.

### Part B — Same data on Canvas with a quadtree

1. **Add a `<canvas>` element** the same size as the SVG container. Set `canvas.width = width * devicePixelRatio` and scale the context: `ctx.scale(devicePixelRatio, devicePixelRatio)` for crisp rendering on HiDPI screens.

2. **Reuse the same simulation** — the physics does not care about the renderer.

3. **Replace the tick handler** with a Canvas repaint:
   ```js
   function ticked() {
     ctx.clearRect(0, 0, width, height);

     // draw links
     ctx.beginPath();
     ctx.strokeStyle = "#aaa";
     ctx.lineWidth = 1;
     links.forEach(d => {
       ctx.moveTo(d.source.x, d.source.y);
       ctx.lineTo(d.target.x, d.target.y);
     });
     ctx.stroke();

     // draw nodes
     nodes.forEach(d => {
       ctx.beginPath();
       ctx.arc(d.x, d.y, nodeRadius, 0, 2 * Math.PI);
       ctx.fillStyle = colorScale(d.group);
       ctx.fill();
       ctx.strokeStyle = "#fff";
       ctx.lineWidth = 1.5;
       ctx.stroke();
     });
   }
   simulation.on("tick", ticked);
   ```
   Note: batching all links into a single path before `.stroke()` is dramatically faster than one `beginPath/stroke` per link.

4. **Build and query the quadtree** on mousemove:
   ```js
   let qt = d3.quadtree().x(d => d.x).y(d => d.y).addAll(nodes);
   // rebuild after simulation cools (on "end" event or each tick for live hover)
   simulation.on("tick.qt", () => {
     qt = d3.quadtree().x(d => d.x).y(d => d.y).addAll(nodes);
   });

   canvas.addEventListener("mousemove", event => {
     const [mx, my] = d3.pointer(event);
     const hit = qt.find(mx, my, nodeRadius * 2);
     // highlight hit node, show tooltip via a positioned <div>
   });
   ```

5. **Highlight hovered node** — store `hoveredNode`, redraw in the tick handler or on demand.

### Part C — Write the threshold note

At the bottom of your file (or as a code comment), write:

> "Switch to Canvas when the count of simultaneously-animated SVG elements exceeds roughly 1 000–2 000 in modern browsers, or when profiling shows `rendering` or `painting` dominating frame time. Verify this against current browser benchmarks — the threshold rises as browser engines improve. For this project's dataset of N nodes: [your assessment]."

---

## Produce the Artifact

Below is a complete, runnable example. Copy it into an HTML file and open it in a browser. The first panel is SVG; the second is Canvas. They share one simulation.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>L09 — Force Graph: SVG vs Canvas</title>
  <style>
    body { font-family: sans-serif; display: flex; gap: 1rem; padding: 1rem; }
    svg, canvas { border: 1px solid #ddd; border-radius: 4px; }
    #tooltip {
      position: fixed; background: #222; color: #fff;
      padding: 4px 8px; border-radius: 4px; font-size: 12px;
      pointer-events: none; opacity: 0; transition: opacity 0.15s;
    }
  </style>
</head>
<body>
<div id="tooltip"></div>

<script type="module">
import * as d3 from "https://cdn.jsdelivr.net/npm/d3@7/+esm";

// ── 1. Synthetic dataset ──────────────────────────────────────────────────────
const NODE_COUNT = 60;
const LINK_COUNT = 80;

const nodes = Array.from({ length: NODE_COUNT }, (_, i) => ({
  id: i,
  group: Math.floor(Math.random() * 5),
}));

const links = Array.from({ length: LINK_COUNT }, () => ({
  source: Math.floor(Math.random() * NODE_COUNT),
  target: Math.floor(Math.random() * NODE_COUNT),
}));

// ── 2. Shared constants ───────────────────────────────────────────────────────
const W = 500, H = 460, R = 7;
const color = d3.scaleOrdinal(d3.schemeTableau10);

// ── 3. Shared simulation ──────────────────────────────────────────────────────
const simulation = d3.forceSimulation(nodes)
  .force("link",    d3.forceLink(links).id(d => d.id).distance(60))
  .force("charge",  d3.forceManyBody().strength(-200))
  .force("center",  d3.forceCenter(W / 2, H / 2))
  .force("collide", d3.forceCollide(R + 2));

// ── 4. SVG panel ──────────────────────────────────────────────────────────────
const svg = d3.select("body").append("svg")
  .attr("width", W).attr("height", H);

const linkSel = svg.append("g")
  .attr("stroke", "#bbb").attr("stroke-width", 1)
  .selectAll("line")
  .data(links).join("line");

const nodeSel = svg.append("g")
  .selectAll("circle")
  .data(nodes).join("circle")
  .attr("r", R)
  .attr("fill", d => color(d.group))
  .attr("stroke", "#fff").attr("stroke-width", 1.5)
  .call(drag(simulation));

nodeSel.append("title").text(d => `Node ${d.id}`);

// ── 5. Canvas panel ───────────────────────────────────────────────────────────
const dpr = window.devicePixelRatio || 1;
const canvas = d3.select("body").append("canvas")
  .attr("width",  W * dpr)
  .attr("height", H * dpr)
  .style("width",  W + "px")
  .style("height", H + "px")
  .node();

const ctx = canvas.getContext("2d");
ctx.scale(dpr, dpr);

// ── 6. Tick handler ───────────────────────────────────────────────────────────
simulation.on("tick", () => {
  // SVG update
  linkSel
    .attr("x1", d => d.source.x).attr("y1", d => d.source.y)
    .attr("x2", d => d.target.x).attr("y2", d => d.target.y);
  nodeSel
    .attr("cx", d => d.x).attr("cy", d => d.y);

  // Canvas repaint
  ctx.clearRect(0, 0, W, H);

  // batch all links into one path for performance
  ctx.beginPath();
  ctx.strokeStyle = "#bbb";
  ctx.lineWidth = 1;
  links.forEach(d => {
    ctx.moveTo(d.source.x, d.source.y);
    ctx.lineTo(d.target.x, d.target.y);
  });
  ctx.stroke();

  // draw nodes
  nodes.forEach(d => {
    ctx.beginPath();
    ctx.arc(d.x, d.y, R, 0, 2 * Math.PI);
    ctx.fillStyle = color(d.group);
    ctx.fill();
    ctx.strokeStyle = "#fff";
    ctx.lineWidth = 1.5;
    ctx.stroke();
  });
});

// ── 7. Quadtree for Canvas hit-testing ───────────────────────────────────────
let qt = buildQt();

function buildQt() {
  return d3.quadtree().x(d => d.x).y(d => d.y).addAll(nodes);
}

simulation.on("tick.qt", () => { qt = buildQt(); });

const tooltip = document.getElementById("tooltip");

canvas.addEventListener("mousemove", event => {
  const [mx, my] = d3.pointer(event);
  const hit = qt.find(mx, my, R * 2);
  if (hit) {
    tooltip.style.opacity = "1";
    tooltip.style.left = (event.clientX + 12) + "px";
    tooltip.style.top  = (event.clientY - 20) + "px";
    tooltip.textContent = `Node ${hit.id} · group ${hit.group}`;
  } else {
    tooltip.style.opacity = "0";
  }
});

canvas.addEventListener("mouseleave", () => { tooltip.style.opacity = "0"; });

// ── 8. Drag helper ────────────────────────────────────────────────────────────
function drag(sim) {
  return d3.drag()
    .on("start", (event, d) => {
      if (!event.active) sim.alphaTarget(0.3).restart();
      d.fx = d.x; d.fy = d.y;
    })
    .on("drag", (event, d) => {
      d.fx = event.x; d.fy = event.y;
    })
    .on("end", (event, d) => {
      if (!event.active) sim.alphaTarget(0);
      d.fx = null; d.fy = null;
    });
}
</script>
</body>
</html>
```

What you should see: two side-by-side panels running the same physics. The left (SVG) has native tooltips from `<title>` and native drag. The right (Canvas) has quadtree-powered hover tooltips. Performance profiling with DevTools will show SVG's "Recalculate Style" and "Layout" costs absent in the Canvas panel.

---

## Pitfalls

**1. Mutating node/link arrays the simulation already owns**

The simulation interns the `source` and `target` of each link as object references during `forceLink` initialisation. If you replace the `links` array without telling the simulation, the old references dangle.

Fix: call `simulation.force("link").links(newLinks)` and `simulation.nodes(newNodes)`, then `simulation.alpha(1).restart()`.

---

**2. Alpha decay confusion — "my graph won't stop jiggling"**

You set `alphaTarget(0.3)` during drag to keep the simulation hot, but forgot to reset it to `0` on drag end. The simulation never cools.

Fix: in the `"end"` handler, always call `simulation.alphaTarget(0)`.

---

**3. Canvas blur on HiDPI screens**

You set `canvas.width = W` instead of `W * devicePixelRatio`, so the canvas bitmap is lower resolution than CSS pixels. Everything looks soft.

Fix: always set `canvas.width = W * dpr`, `canvas.height = H * dpr`, then `ctx.scale(dpr, dpr)`. Render using logical pixels (W, H) everywhere after that.

---

**4. Rebuilding the quadtree every tick is too slow**

For very large n, rebuilding every tick costs noticeable CPU. The simulation fires ~60 ticks/second while hot.

Fix: rebuild only when needed. If you only need hit-testing after the simulation cools, build the quadtree once on the `"end"` event. For live hover during animation, benchmark on your target hardware and consider rebuilding every 3–5 ticks instead.

---

**5. Forgetting that `d3.pointer(event)` coordinates are relative to the element**

`d3.pointer(event)` with no second argument uses `event.currentTarget`. On a Canvas element that has been CSS-scaled but not DPR-scaled, the coordinates come back wrong.

Fix: pass the canvas element explicitly — `d3.pointer(event, canvas)` — or transform the result by `dpr` consistently.

---

**6. Hierarchy layouts: calling the layout before `.sum()`**

`d3.treemap()(root)` produces zero-area rectangles because `node.value` is undefined.

Fix: call `root.sum(d => d.value)` (or whatever accessor gives leaf size) before passing root to the layout.

---

**7. Stack: missing keys cause NaN baselines**

`d3.stack().keys(["a","b","c"])` returns `undefined` for rows that do not have a key, producing NaN positions.

Fix: normalize your data so every row has every key (use `d.a ?? 0`), or use `d3.stackOffsetDiverging` for data that legitimately has absent categories.

---

**8. Treating `fx`/`fy` as optional for pinned nodes**

You pin a node by setting `d.fx = d.x; d.fy = d.y`. If you later set only `d.fx = null` but forget `d.fy`, the node is pinned vertically forever.

Fix: always null out both `d.fx` and `d.fy` together.

---

**9. Using one big SVG `<g>` for Canvas-scale data**

A common mistake after learning SVG is to reach for a `<g>` container with ten thousand children when transitioning to Canvas patterns. SVG groups do not help Canvas performance; they only add DOM cost.

Fix: at Canvas scale, all drawing goes through `ctx`. There are no SVG elements for the marks layer.

---

**10. Streamgraph `stackOrderInsideOut` requires pre-sorted data**

The `InsideOut` order algorithm re-orders series internally, but the x-axis order of rows must be stable (time increasing, for instance). Shuffled input produces crossing bands.

Fix: sort your data by the x key before stacking.

---

## Terms Used

**Alpha (simulation)** — A number between 0 and 1 representing the simulation's "temperature". Forces scale with alpha; as alpha decays toward `alphaMin`, the layout cools and stops.

**Alpha target** — The value alpha decays toward. Set to 0 for normal cooling; set higher to keep the simulation running (during drag, for instance).

**Barnes-Hut approximation** — The algorithm used by `forceManyBody` to approximate n-body repulsion in O(n log n) rather than O(n²) by grouping distant nodes into a single super-node using a quadtree.

**Canvas (immediate mode)** — A bitmap surface where you issue draw commands and the browser retains only pixels, not objects. No DOM nodes accumulate; no per-node style resolution occurs.

**`d3.hierarchy(data)`** — Converts a nested plain-object tree into D3's internal node structure with parent/children pointers, depth, height, and value fields.

**`d3.quadtree()`** — A spatial index that partitions 2D space recursively into four quadrants, enabling O(log n) nearest-point lookup.

**`d3.stack()`** — An algorithm that takes tabular data and a list of series keys and produces `[y0, y1]` pairs per series per row, ready for stacked area or bar rendering.

**Fixed position (`fx`, `fy`)** — Setting `d.fx` and `d.fy` on a node overrides the simulation's computed position for that node, effectively pinning it in place.

**Force** — A function registered with the simulation that nudges node velocities at each tick. Examples: `forceManyBody`, `forceLink`, `forceCenter`, `forceCollide`.

**Hit-testing** — Determining which data element, if any, lies under the cursor. Automatic in SVG (via DOM events); manual in Canvas (via quadtree or geometry checks).

**Hybrid SVG/Canvas** — A rendering pattern where Canvas paints the data marks and a transparent SVG overlay paints axes, labels, and annotations, combining the performance of Canvas with the text quality and theming of SVG.

**Simulation (`d3.forceSimulation`)** — The engine that applies forces, integrates velocities, and emits tick events until alpha decays below a threshold.

**Streamgraph** — A stacked area chart with a `wiggle` baseline offset and `InsideOut` series order that minimises visual movement, making temporal flow legible.

**Tick** — One time step of the simulation. After each tick, node positions have been updated and the `"tick"` event fires.

**Treemap** — A layout that partitions a rectangle among leaf nodes proportionally to their values, revealing part-to-whole relationships in a space-efficient form.

---

## Going Deeper

**Force layouts**
- The D3 docs for `d3-force` describe every force, every parameter, and the `nBodyStrength` vs. `collide` trade-off in detail. Read them carefully before tuning; unintuitive interactions between forces are the main source of "my graph explodes" bugs.
- Mike Bostock's Observable notebooks on force-directed graphs demonstrate alpha tuning and performance tricks interactively.

**Hierarchy layouts**
- `d3.partition` in polar coordinates produces a sunburst. Applying a `d3.arc` generator to the `x0/x1/y0/y1` values converts the layout to radial — one line changes.
- `d3.pack` with padding produces circle-packing layouts that communicate relative magnitude without explicit axes.

**Canvas at scale**
- Study `OffscreenCanvas` and `requestAnimationFrame` for large animated datasets where even Canvas's single-threaded draw loop becomes a bottleneck.
- WebGL (via libraries like `regl` or `PIXI.js`) is the next tier beyond Canvas for millions of marks, using the GPU for geometry and shading.

**Quadtrees**
- D3's quadtree supports `.visit()` for custom spatial queries (frustum culling, radius searches). For large static datasets, consider a static spatial index like `rbush` which may outperform a D3 quadtree rebuilt from scratch each frame.

**Stack and streamgraph**
- Experiment with every `d3.stackOffset*` variant. `Diverging` handles negative values; `Expand` normalises to [0,1] for percentage views; `Silhouette` and `Wiggle` are for streamgraphs.
- Series order is as important as offset. `d3.stackOrderAppearance` works well for datasets where series appear and disappear over time.

**Bridge to rung 10 — Reusable Components**

You now know how to wire a simulation, pick a renderer, and build spatial indexes. The final rung asks: how do you package all this into a component your team can drop into any project? Rung 10 teaches the closure-based configuration pattern that makes a chart accept different data, different dimensions, and different themes without internal surgery — and how to integrate that component cleanly with React, Vue, or Svelte so that D3 owns the DOM it touches and the framework owns everything else.
