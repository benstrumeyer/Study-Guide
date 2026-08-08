# The Data Join: enter / update / exit
> **D3's central mental model**: Stop thinking "loop and append" — think declaratively about the correspondence between data and DOM.

**Tier:** Novice  ·  **Lesson handle:** Render a bar chart from an array, redraw with a changed array, watch enter/update/exit handle the diff automatically via a key function.

---

## Intuition

Imagine you run a small café with a chalkboard menu. Every morning you write today's specials on the board — maybe five items. The next morning some items are gone, some are the same, and a new one appeared. You have three jobs:

1. **Erase** the items that are no longer on the menu.
2. **Update** the price or description of items that carried over.
3. **Write** the brand-new items that weren't there before.

You do not erase the whole board and rewrite everything from scratch, because that wastes chalk, loses the context of what changed, and makes it hard for a customer watching to follow along.

D3's data join is the chalkboard algorithm. You hand it your new list of specials (the data array) and it figures out — for each DOM element already on screen — whether that element corresponds to a datum that still exists, a datum that is new, or a datum that has left. It hands you back three sub-selections — **enter**, **update**, and **exit** — each scoped to exactly the elements that need that kind of work. You write the logic for each case once, and D3 applies it only where needed.

This is why experienced D3 practitioners say the library is *declarative*. You declare what the document should look like for each datum. D3 resolves the difference between what is already there and what should be there. You never write a loop that counts existing bars and decides whether to add or remove one.

The payoff is not just cleanliness. It is **object constancy** — when a bar represents "Sales in March" and you add new data, that bar does not disappear and reappear in a new position. It *moves*. The viewer's eye can follow it. That is only possible if D3 knows which DOM element maps to which datum across redraws, and that requires a key function, which this lesson covers in full.

---

## What's actually happening

### Binding data to nodes

When you call `.data(array)` on a selection, D3 does two things simultaneously:

1. It assigns each element in `array` to a node in the current selection, storing the datum as a special `__data__` property on the raw DOM node.
2. It computes a *join* — a diff between the new data array and the existing bound data — and produces three derived selections.

```js
const selection = d3.selectAll("rect").data(dataset);
```

After this call, `selection` itself is the **update selection**: nodes that existed before *and* have a matching datum in the new array. From it you can also retrieve:

- `selection.enter()` — a placeholder selection for data items that have no existing DOM node yet.
- `selection.exit()` — a selection of DOM nodes whose bound datum is no longer in the new array.

Nothing visible happens yet. You have only computed the diff. You decide what to do with each part.

### How matching works: index vs. key

By default D3 matches by *position*. Datum at index 0 goes to the first node, datum at index 1 to the second, and so on. This is fast and sufficient for static charts, but it breaks object constancy. If your array goes from `["A","B","C"]` to `["B","C","D"]` (A removed, D added), index-matching assigns "B" to the first node that previously held "A". The bar does not smoothly slide; it snaps to a new label. Worse, if you animate, the wrong bar animates.

The fix is a **key function** — a second argument to `.data()`:

```js
selection.data(dataset, d => d.name)
```

The key function receives a datum (or, for existing nodes, the node's *previously bound* datum) and returns a string identifier. D3 uses these strings as a dictionary: it matches existing nodes to new data items by key, not by array position. A node whose key is not in the new data moves to exit. A datum whose key has no existing node generates an enter placeholder. A datum whose key matches a node goes to update.

This single decision — index-join vs. key-join — is the source of most confusing D3 behavior beginners encounter when data changes.

### The three selections in detail

```mermaid
stateDiagram-v2
    [*] --> NoNode: datum not yet bound to any element
    NoNode --> Entering: key matches a new datum only
    Entering --> Present: .append() creates the real element
    Present --> Present: key matches a datum on every render<br/>(update selection)
    Present --> Exiting: key no longer present in new data
    Exiting --> [*]: .remove()
```

*A DOM node's life across repeated data joins — enter creates it, update keeps it in sync, exit removes it.*

**Enter selection**

Each enter placeholder is a virtual node. It does not exist in the DOM yet. You call `.append("elementType")` on it to create the real element:

```js
selection.enter()
  .append("rect")
  .attr("x", d => xScale(d.name))
  .attr("y", d => yScale(d.value))
  .attr("width", xScale.bandwidth())
  .attr("height", d => height - yScale(d.value))
  .attr("fill", "steelblue");
```

After `.append()`, the enter selection contains real `<rect>` elements. Attributes set here are the *initial* state — think of it as setting the starting position before any transition.

**Update selection**

The update selection (the raw result of `.data()`) contains nodes that persisted across the redraw. They already have the right element type; you only need to adjust attributes that reflect the changed data:

```js
selection
  .attr("x", d => xScale(d.name))
  .attr("y", d => yScale(d.value))
  .attr("height", d => height - yScale(d.value));
```

You do *not* need to re-append. The element is already there; you are just repositioning it.

**Exit selection**

Exit contains DOM nodes with no corresponding datum. The simplest thing is to remove them:

```js
selection.exit().remove();
```

But you can also fade them out, shrink them to zero height, or slide them off screen before removing — the exit selection is just a normal D3 selection, so any attribute or transition works on it.

### The modern `.join()` shorthand

D3 (version 5+) introduced `selection.join()` as a convenience wrapper. In its simplest form it calls enter/append, removes exits, and merges update with enter so you write shared logic once:

```js
d3.selectAll("rect")
  .data(dataset, d => d.name)
  .join("rect")             // enter: appends <rect>, exit: removes, returns enter+update merged
  .attr("x", d => xScale(d.name))
  .attr("y", d => yScale(d.value))
  .attr("width", xScale.bandwidth())
  .attr("height", d => height - yScale(d.value))
  .attr("fill", "steelblue");
```

This is excellent for static charts or charts where enter and update should look identical. When you need *different* behavior per phase (e.g., new bars fade in from zero height, exiting bars fade out), pass separate callbacks:

```js
d3.selectAll("rect")
  .data(dataset, d => d.name)
  .join(
    enter  => enter.append("rect").attr("opacity", 0),     // initial state
    update => update,                                       // pass through
    exit   => exit.remove()                                 // or animate out
  )
  .attr("x", d => xScale(d.name))     // applied to merged enter+update
  .attr("y", d => yScale(d.value))
  .attr("height", d => height - yScale(d.value))
  .attr("fill", "steelblue")
  .attr("opacity", 1);                // final state — enter bars fade in
```

The three-callback form gives you the full power of the classic pattern with a cleaner structure. The `.join()` return value is the *merged* enter and update selection, so attributes chained after it apply to both new and surviving elements.

### Where `.append()` lives in the DOM

When you call `.append()` on an enter selection, D3 inserts elements *before* the next sibling of the enter placeholder's parent. In practice this means new elements appear at the end of the container by default. If order matters (e.g., for stacked bars or layered elements), you can use `.lower()`, `.raise()`, or manage insertion order explicitly. For simple bar charts this rarely matters.

### The merge pattern (classic, pre-join)

Before `.join()` existed, the canonical pattern was:

```js
const bars = svg.selectAll("rect").data(dataset, d => d.name);

// Exit
bars.exit().remove();

// Enter
const barsEnter = bars.enter().append("rect")
  .attr("fill", "steelblue");

// Update + Enter merged
bars.merge(barsEnter)
  .attr("x", d => xScale(d.name))
  .attr("y", d => yScale(d.value))
  .attr("width", xScale.bandwidth())
  .attr("height", d => height - yScale(d.value));
```

`.merge()` combines an enter selection with an update selection into one. You will see this pattern throughout older codebases and Stack Overflow answers. Understanding it prevents confusion when you read existing D3 v4/v5 examples.

---

## The workflow (copy this)

1. **Set up your container once.** Append an `<svg>` and a `<g>` for the chart body outside your render function. This structure does not change between redraws.

2. **Write a `render(data)` function.** Everything inside it assumes it may be called repeatedly with different arrays.

3. **Rebuild your scales inside render.** The domain changes with the data; the range stays fixed. Call `xScale.domain(data.map(d => d.name))` and `yScale.domain([0, d3.max(data, d => d.value)])` at the top of render.

4. **Run the join with a key function.** `const bars = g.selectAll("rect").data(data, d => d.name)`. The key function is what buys you object constancy.

5. **Handle exit first (optional but conceptually clean).** `bars.exit().remove()`. Remove stale elements before inserting new ones to avoid duplicate key collisions on the DOM.

6. **Use `.join()` or the merge pattern to handle enter and update together.** Set all data-driven attributes: `x`, `y`, `width`, `height`.

7. **Call render a second time with different data.** Open the browser's element inspector and watch which `<rect>` elements appear, disappear, and move. This is the moment the mental model clicks.

8. **Add a key mismatch test.** Change the key function to `(d, i) => i` (index-based). Call render with the same two arrays. Observe that bars do not track their datum — every bar looks like it updated, but the mapping is wrong. Then restore the name-based key and observe the difference.

---

## Produce the artifact

Below is a self-contained HTML file. Open it in a browser. Click the button to swap datasets. The bar chart redraws; bars for names that appear in both datasets slide to new positions, new bars appear, and removed bars vanish.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L03 — Data Join</title>
  <style>
    body { font-family: sans-serif; padding: 1rem; }
    button { margin-bottom: 1rem; padding: 0.4rem 1rem; cursor: pointer; }
    .bar { fill: steelblue; }
    .label { font-size: 12px; fill: #333; text-anchor: middle; }
  </style>
</head>
<body>
  <button id="toggle">Swap data</button>
  <svg id="chart"></svg>

  <script type="module">
    import * as d3 from "https://cdn.jsdelivr.net/npm/d3@7/+esm";

    // ── Two datasets with overlapping names ──────────────────────────────────
    const datasetA = [
      { name: "Alpha",   value: 80  },
      { name: "Beta",    value: 150 },
      { name: "Gamma",   value: 60  },
      { name: "Delta",   value: 120 },
    ];

    const datasetB = [
      { name: "Beta",    value: 90  },   // survivor — value changed
      { name: "Gamma",   value: 200 },   // survivor — value changed
      { name: "Epsilon", value: 110 },   // newcomer
      { name: "Zeta",    value: 40  },   // newcomer
    ];
    // Alpha and Delta will exit. Epsilon and Zeta will enter.
    // Beta and Gamma will update (move to new heights).

    // ── Dimensions ───────────────────────────────────────────────────────────
    const margin = { top: 20, right: 20, bottom: 40, left: 40 };
    const width  = 500 - margin.left - margin.right;
    const height = 300 - margin.top  - margin.bottom;

    // ── One-time SVG setup ───────────────────────────────────────────────────
    const svg = d3.select("#chart")
      .attr("width",  width  + margin.left + margin.right)
      .attr("height", height + margin.top  + margin.bottom);

    const g = svg.append("g")
      .attr("transform", `translate(${margin.left},${margin.top})`);

    // Placeholder groups so axes render behind bars
    const xAxisG = g.append("g").attr("transform", `translate(0,${height})`);
    const yAxisG = g.append("g");

    // ── Scales (created once, domains updated in render) ─────────────────────
    const xScale = d3.scaleBand().range([0, width]).padding(0.2);
    const yScale = d3.scaleLinear().range([height, 0]);

    const xAxis = d3.axisBottom(xScale);
    const yAxis = d3.axisLeft(yScale).ticks(5);

    // ── Render function ───────────────────────────────────────────────────────
    function render(data) {
      // 1. Update scale domains
      xScale.domain(data.map(d => d.name));
      yScale.domain([0, d3.max(data, d => d.value)]).nice();

      // 2. Redraw axes
      xAxisG.call(xAxis);
      yAxisG.call(yAxis);

      // 3. DATA JOIN — key function = d.name
      g.selectAll("rect.bar")
        .data(data, d => d.name)
        .join(
          // ENTER: new bars start at the bottom (height 0)
          enter => enter.append("rect")
            .attr("class", "bar")
            .attr("x",      d => xScale(d.name))
            .attr("y",      height)          // start at baseline
            .attr("width",  xScale.bandwidth())
            .attr("height", 0),              // grow from zero

          // UPDATE: survivors pass through to shared logic below
          update => update,

          // EXIT: departing bars shrink to zero then are removed
          exit => exit
            .attr("y",      height)
            .attr("height", 0)
            .remove()
        )
        // Shared attr: applied to merged enter + update
        .attr("x",      d => xScale(d.name))
        .attr("y",      d => yScale(d.value))
        .attr("width",  xScale.bandwidth())
        .attr("height", d => height - yScale(d.value));

      // 4. Value labels (same join pattern)
      g.selectAll("text.label")
        .data(data, d => d.name)
        .join("text")
        .attr("class", "label")
        .attr("x", d => xScale(d.name) + xScale.bandwidth() / 2)
        .attr("y", d => yScale(d.value) - 4)
        .text(d => d.value);
    }

    // ── Initial render + toggle ───────────────────────────────────────────────
    let showingA = true;
    render(datasetA);

    document.getElementById("toggle").addEventListener("click", () => {
      showingA = !showingA;
      render(showingA ? datasetA : datasetB);
    });
  </script>
</body>
</html>
```

### What to observe

- Open DevTools Elements panel before clicking the button.
- The `<rect>` for "Beta" and "Gamma" are the *same DOM nodes* after the swap — their `y` and `height` attributes change, but the element is not removed and re-added. Watch the node highlight in the inspector.
- The `<rect>` elements for "Alpha" and "Delta" disappear from the DOM entirely.
- Two brand-new `<rect>` elements appear for "Epsilon" and "Zeta".
- Now temporarily change the key function from `d => d.name` to `(d, i) => i`. Click the button again. Notice that the DOM nodes do not leave and enter — they all land in update. "Alpha"'s bar takes on "Beta"'s data, and so on. The labels jump without regard for which name is which. That is the index-join bug.

### Extend it

After you have the basic version working, try these:

1. Add a third dataset with entirely different names. Call `render(datasetC)` on a second button click. Confirm that all current bars exit and all new bars enter.
2. Sort the data array before passing it to `render`. The key function ensures bars track their datum regardless of array order — verify that the `<rect>` for "Beta" stays "Beta" even when "Beta" is at index 0 in one dataset and index 2 in another.
3. Push a new item into the current dataset and call `render` again without a button — just from the console: `window._render([...datasetA, { name: "Eta", value: 55 }])`. Expose `render` on `window` to enable this.

---

## Pitfalls

### Forgetting the key function

**Symptom:** Bars seem to update but the labels are wrong, or bars animate to the wrong positions when data is reordered.

**Why it happens:** Without a key function, D3 matches by index. Adding an item at the front of the array shifts all subsequent items into the "wrong" DOM node.

**Fix:** Always pass a key function when your data has natural identities: `d => d.id`, `d => d.name`, `d => d.isoDate`. Reserve index-matching for data with no stable identity (anonymous histogram bins, etc.).

---

### Selecting the wrong element type

**Symptom:** Every redraw appends more and more elements. The chart doubles in size.

**Why it happens:** `g.selectAll("rect")` selects *all* `<rect>` elements inside `g`, including axes tick marks (which are also `<rect>` elements in some D3 axis implementations). The join compares your data against axis rects, finds mismatches, and appends duplicates.

**Fix:** Scope your selections with a class: `g.selectAll("rect.bar")`. Then your enter appends `rect.bar`, and the selectAll only targets those. Never use a bare tag selector for joins in a complex SVG.

---

### Operating on enter when you mean update (and vice versa)

**Symptom:** Newly added bars are missing attributes (appear at 0,0 with no height), or survivors do not reposition when data changes.

**Why it happens:** Setting attributes only on `enter()` means survivors never update. Setting them only on the update selection means new elements never get initialized.

**Fix:** Use `.join("rect")` for the simple case so enter and update receive the same attribute logic. Use the three-callback form only when the two phases need genuinely different behavior. When using the classic `enter/merge` pattern, always call `.merge(enterSelection)` before setting shared attributes.

---

### Mutating the data array between renders

**Symptom:** The join behaves unpredictably; some elements do not exit when they should.

**Why it happens:** D3 reads bound data off the DOM nodes (`node.__data__`). If you mutate your source array in place (e.g., `dataset.splice(0, 1)`), D3 compares the mutated array against the (now also mutated) bound data and may find no difference.

**Fix:** Treat data arrays as immutable. Produce a new array for each render: `render([...originalArray.filter(...)])`. Mutation bugs are especially common when using JavaScript `sort()` in place — use `[...array].sort(...)` to avoid them.

---

### Calling `.data()` on an empty selection vs. a populated one

**Symptom:** On the first call everything works. On the second call nothing updates.

**Why it happens:** If you re-create the `<svg>` or `<g>` element on every render, the selectAll finds nothing, and all data goes to enter every time. There is no continuity.

**Fix:** Create the container *once* outside the render function. The selectAll inside render will find the elements from the previous call and correctly compute the diff.

---

### Not handling exit

**Symptom:** Old bars remain on screen after the data shrinks.

**Why it happens:** The exit selection is returned but you never act on it. D3 does not auto-remove; you must explicitly `.remove()` (or otherwise handle) exit nodes.

**Fix:** At minimum, `selection.exit().remove()`. If you want a visual farewell, animate first, then remove from inside a `.on("end", ...)` handler or a transition's `.end()` promise (covered in L07).

---

### The `<text>` label and `<rect>` bar going out of sync

**Symptom:** After a swap, bars are in the right place but labels float at old positions, or vice versa.

**Why it happens:** Two separate joins — one for `rect.bar`, one for `text.label` — each need their own key function. If you give them different keys (or forget the key on one), they track different datum identities.

**Fix:** Use the same key function for every join that represents the same conceptual data item. A helper function `const key = d => d.name` defined once prevents drift.

---

## Terms used

**data join**
The process of reconciling a new data array against existing DOM nodes to produce enter, update, and exit selections. The join is initiated by calling `.data(array)` on a selection.

**enter selection**
The subset of the data array that has no corresponding DOM node. Calling `.append()` on it creates the missing elements.

**update selection**
The DOM nodes that have a matching datum in the new data array. This is the direct return value of `.data()`. These nodes already exist and need their attributes refreshed.

**exit selection**
The DOM nodes whose bound datum is absent from the new data array. Retrieved via `.exit()`. These nodes should be removed or animated away.

**key function**
A second argument to `.data()` that returns a string identifier for each datum (and for each existing node's bound datum). D3 uses these strings to match data to nodes by identity rather than position, enabling object constancy.

**object constancy**
The perceptual principle that a visual mark representing a data item should be the same physical mark across redraws. When a datum's bar slides rather than disappears-and-reappears, the viewer can track what changed. Requires a key function.

**`.join()`**
A D3 convenience method that wraps the enter/exit/merge pattern. In its one-argument string form it appends the named element on enter, removes on exit, and returns a merged enter+update selection. In its three-callback form it gives explicit control over each phase.

**`.merge()`**
Combines two selections into one. Used in the classic pre-join pattern to combine the enter selection (after `.append()`) with the update selection so a single chain of attribute setters applies to both.

**`__data__`**
The property D3 writes on raw DOM nodes to store bound data. You can read it in DevTools (`$0.__data__`) to inspect what a node is bound to. Understanding this property demystifies how D3 "remembers" data between renders.

**index-based join**
The default matching strategy: datum at index *i* matches the node at position *i* in the selection. Fast, but breaks object constancy when the array order changes.

---

## Going deeper

The data join is the load-bearing foundation under everything else in D3. Every lesson from here on calls `.data()` — scales feed the axes, shape generators consume per-element data, transitions animate between join phases. The more fluent you are here, the faster every subsequent rung lands.

**Practice drill:** Take a static bar chart you already have (from L02) and deliberately add and remove items from the dataset by wiring up two buttons: "+ item" and "- item". Watch the join handle it. Time yourself until you can write the join from memory without consulting docs.

**Read:** The D3 documentation for `selection.data`, `selection.join`, and `selection.enter`. Mike Bostock's 2012 essay "Thinking with Joins" is the original articulation of this mental model and remains the clearest explanation of *why* the three-phase structure exists. Search "Thinking with Joins Bostock" — it is short and worth reading twice.

**Next rung — L04: Scales.** Once you can think in data joins, the next gap is the mismatch between data units (sales figures, dates, category names) and pixel coordinates. Scales are the pure functions that bridge those worlds. You will learn `scaleLinear`, `scaleBand`, `scaleTime`, and `scaleOrdinal`, and you will internalize the margin convention that gives your axes room to breathe — eliminating every magic-number pixel offset from your code.
