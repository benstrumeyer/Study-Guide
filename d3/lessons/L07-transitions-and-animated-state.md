# Transitions: Animating Between States
> **Motion as meaning**: Transitions turn a static redraw into a readable animation that preserves the viewer's sense of object identity.

**Tier:** Advanced  ·  **Lesson handle:** Make the rung-3 data join animate: entering bars grow from the baseline, updating bars ease to new positions, exiting bars shrink and fade — with a staggered delay — and gate the motion behind a `prefers-reduced-motion` check.

---

## Intuition

Imagine you are watching a bar chart on a dashboard. The data refreshes. If the bars just snap to their new heights instantaneously, you have to do real cognitive work to figure out what changed: you need to compare what you remember with what you now see, bar by bar, color by color. Your working memory is doing the job that the visualization should be doing.

Now imagine the bars slide smoothly to their new heights. Bars that grow tell you "this went up." Bars that shrink tell you "this went down." A bar that slides sideways tells you the category moved. You do not have to remember the before state — you watch the transition and the information transfers directly.

This is not decoration. It is what perceptual psychologists call **object permanence** applied to graphics. The viewer's visual system tracks objects through time, so if a circle labeled "Product A" smoothly moves and resizes rather than disappearing and reappearing, the viewer correctly concludes that Product A changed — rather than concluding that Product A vanished and something new arrived.

D3 transitions are built on exactly this insight. They do not add animation on top of a finished chart. They are first-class citizens of the data join you already know. Entering elements announce their arrival. Updating elements communicate their change. Exiting elements signal their departure. The transition system ensures those three acts happen simultaneously, smoothly, and interruptibly.

The concrete analogy: think of a theatrical stage change in full view of the audience. Props slide in from the wings, existing pieces rearrange themselves, old pieces slide off. The audience never loses the thread. That is what `.transition()` does to your DOM.

---

## What's Actually Happening

### The transition object

When you call `.transition()` on a selection, D3 creates a **transition object** — a lightweight wrapper around the same set of DOM nodes, but with a different internal pipeline. Instead of setting attributes immediately, calls like `.attr()` and `.style()` register **tweens**: functions that will be called once per animation frame with a normalized progress value `t` that runs from `0` to `1`.

D3's scheduler (built on `requestAnimationFrame`) advances all active transitions on each frame, evaluates their easing functions to turn elapsed time into a progress value, and calls every registered tween. The tween computes the interpolated value and writes it directly to the DOM node. This is why transitions are efficient: there is one rAF loop, not one timer per element.

### Easing functions

The easing function is what turns raw elapsed time — a linear ramp from 0 to 1 — into a progress value that may accelerate, decelerate, overshoot, or bounce. D3 ships a large library of easing functions under `d3-ease`. The default is `d3.easeCubicInOut`, which is a gentle S-curve: it starts slow, accelerates through the middle, then decelerates into the final position. This mimics the physics of real objects and feels natural to human perception. You can replace it with `.ease(d3.easeBounceOut)` or any function that maps `[0,1]` to `[0,1]` (or slightly beyond, for overshoot effects).

### Interpolators

D3 knows how to interpolate numbers, colors, SVG transforms, and even SVG path strings. When you call `.attr("width", newValue)`, D3 inspects the current value, the target value, and picks the right interpolator automatically. For colors it interpolates in Lab color space (perceptually uniform) by default if you use `d3.interpolateHcl` explicitly, but the automatic interpolator for color strings interpolates in RGB — be aware of this if you care about color quality. For `d` path strings, D3 will do basic string interpolation, which works only if the two paths have the same number of commands; otherwise you need a custom tween or a flattening technique (covered in Going Deeper).

### Named transitions and interruption

Every transition belongs to a **name**. If you create a second transition on the same element with the same name, it **interrupts** the first one. The element instantly jumps to wherever the interrupted transition left it, and the new transition starts from that mid-animation state. This is correct behavior — not a bug — because it lets you handle rapid user interactions (e.g., a slider the user drags quickly) without queuing up a backlog of animations that play after the user has stopped caring.

You can give transitions explicit names: `.transition("update-bars")`. Named transitions only interrupt transitions of the same name, so you can run truly simultaneous transitions on the same element as long as they touch different attributes and carry different names.

### The transition scheduler

`duration` sets how long the transition runs in milliseconds. `delay` sets how long D3 waits before starting it. Both can be a constant or a function of `(datum, index)` — and that index-based function is the key to staggering.

The key execution order to commit to memory:

1. Selection `.data(newData)` — bind data, compute enter/update/exit.
2. `.join()` or manual enter/update/exit handling — add/remove DOM nodes synchronously.
3. `.transition()` on each sub-selection — register tweens that will run asynchronously.
4. rAF loop fires — tweens execute every frame until `delay + duration` is exhausted.
5. `"end"` event fires on each element when its transition completes.

Steps 1–3 are synchronous JavaScript. Steps 4–5 are asynchronous, driven by the browser's paint loop.

```mermaid
sequenceDiagram
    participant Code as Your Code
    participant Sel as D3 Selection
    participant Browser as Browser rAF Loop

    Code->>Sel: selection.data(newData)
    Sel-->>Code: enter, update, exit sub-selections
    Code->>Sel: .join() or manual enter/exit handling
    Sel-->>Code: DOM nodes added/removed (synchronous)
    Code->>Sel: .transition().attr(...)
    Sel-->>Browser: tweens registered
    loop every animation frame
        Browser->>Browser: advance elapsed time, apply easing
        Browser->>Sel: write interpolated value to DOM
    end
    Browser-->>Code: "end" event fires per element
```

*Data binds synchronously; the tweens it registers run asynchronously on the browser's frame loop until each element's transition ends.*

---

## The Workflow (copy this)

Follow these steps in order every time you add transitions to a data join.

**1. Audit your data join first.**
Transitions do not fix a broken join; they expose it. Make sure your join is working correctly without animation before you add `.transition()`. Entering, updating, and exiting elements must each contain exactly what you expect.

**2. Capture the transition once; pass it in or share the settings.**
Define your duration and ease in one place so all three join phases are synchronized:

```js
const t = svg.transition()
  .duration(600)
  .ease(d3.easeCubicInOut);
```

Passing `t` to sub-selections (`.transition(t)`) ensures they all share the same timeline. If you call `.transition().duration(600)` independently on enter, update, and exit, small floating-point differences can cause them to desynchronize.

**3. Handle enter, update, and exit explicitly — do not collapse them into `.join()`'s implicit merge when you need different animations.**

```js
const bars = g.selectAll(".bar").data(data, d => d.key);

const enter = bars.enter().append("rect").attr("class", "bar");
const update = bars; // existing elements
const exit = bars.exit();
```

**4. Set the enter elements' initial (pre-animation) state synchronously, before the transition.**

```js
enter
  .attr("x", d => xScale(d.key))
  .attr("y", yScale(0))          // start at baseline
  .attr("width", xScale.bandwidth())
  .attr("height", 0)             // start collapsed
  .attr("opacity", 0);
```

**5. Merge enter and update, then apply the transition to the combined selection.**

```js
enter.merge(update)
  .transition(t)
  .delay((d, i) => i * 40)      // stagger by index
  .attr("y", d => yScale(d.value))
  .attr("height", d => yScale(0) - yScale(d.value))
  .attr("opacity", 1);
```

**6. Animate the exit selection separately.**

```js
exit
  .transition(t)
  .attr("y", yScale(0))
  .attr("height", 0)
  .attr("opacity", 0)
  .remove();                     // D3 removes the node after the transition ends
```

**7. Gate all transitions behind `prefers-reduced-motion`.**

```js
const prefersReduced = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
const duration = prefersReduced ? 0 : 600;

const t = svg.transition().duration(duration).ease(d3.easeCubicInOut);
```

Setting duration to `0` does not skip the transition — it completes it instantly in the next frame, which is actually correct: it still fires the `"end"` event and processes `.remove()` calls. Do not conditionally omit `.transition()` entirely if subsequent code depends on transition events.

**8. Listen for `"end"` if you need to chain behavior.**

```js
enter.merge(update)
  .transition(t)
  .attr("y", d => yScale(d.value))
  .on("end", function(event, d) {
    // fired once per element, after its transition completes
  });
```

Note: `.on("end", ...)` on a transition fires once per element, not once for the whole selection. If you need to know when the last element finishes, see Going Deeper for the pattern using `transition.end()` which returns a Promise.

---

## Produce the Artifact

Below is a complete, self-contained example. It builds on the bar chart from rung 3 (the data join lesson) and rung 4 (scales). Copy it into a single HTML file and open it in a browser.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L07 — D3 Transitions</title>
  <style>
    body { font-family: sans-serif; background: #fafafa; }
    .bar { fill: steelblue; }
    .bar-label { font-size: 11px; fill: #333; text-anchor: middle; }
    button { margin: 4px; padding: 6px 14px; cursor: pointer; }
  </style>
</head>
<body>
  <h2>Monthly Revenue — click to cycle datasets</h2>
  <button id="next">Next dataset</button>
  <svg id="chart"></svg>

  <script type="module">
    import * as d3 from "https://cdn.jsdelivr.net/npm/d3@7/+esm";

    // --- Data -----------------------------------------------------------
    const datasets = [
      [
        { key: "Jan", value: 42 },
        { key: "Feb", value: 61 },
        { key: "Mar", value: 38 },
        { key: "Apr", value: 79 },
        { key: "May", value: 55 },
      ],
      [
        { key: "Feb", value: 70 },
        { key: "Mar", value: 90 },
        { key: "Apr", value: 45 },
        { key: "Jun", value: 30 },
        { key: "Jul", value: 88 },
      ],
      [
        { key: "Jan", value: 20 },
        { key: "Apr", value: 50 },
        { key: "Aug", value: 95 },
        { key: "Sep", value: 60 },
        { key: "Oct", value: 33 },
        { key: "Nov", value: 77 },
      ],
    ];
    let datasetIndex = 0;

    // --- Layout ---------------------------------------------------------
    const margin = { top: 30, right: 20, bottom: 40, left: 50 };
    const totalWidth = 600;
    const totalHeight = 360;
    const width  = totalWidth  - margin.left - margin.right;
    const height = totalHeight - margin.top  - margin.bottom;

    const svg = d3.select("#chart")
      .attr("width",  totalWidth)
      .attr("height", totalHeight);

    const g = svg.append("g")
      .attr("transform", `translate(${margin.left},${margin.top})`);

    // Axes groups (appended once; updated each render)
    const xAxisG = g.append("g").attr("class", "x-axis").attr("transform", `translate(0,${height})`);
    const yAxisG = g.append("g").attr("class", "y-axis");

    // --- Scales ---------------------------------------------------------
    const xScale = d3.scaleBand().range([0, width]).padding(0.2);
    const yScale = d3.scaleLinear().range([height, 0]);

    // --- Motion preference ---------------------------------------------
    const prefersReduced = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
    const DURATION = prefersReduced ? 0 : 600;
    const STAGGER  = prefersReduced ? 0 : 40;

    // --- Render function -----------------------------------------------
    function render(data) {
      // Update scales
      xScale.domain(data.map(d => d.key));
      yScale.domain([0, d3.max(data, d => d.value) * 1.1]).nice();

      // Shared transition — all three join phases share this timeline
      const t = g.transition()
        .duration(DURATION)
        .ease(d3.easeCubicInOut);

      // Update axes (they animate too, for free)
      xAxisG.transition(t).call(d3.axisBottom(xScale));
      yAxisG.transition(t).call(d3.axisLeft(yScale).ticks(5));

      // --- DATA JOIN ---------------------------------------------------
      const bars = g.selectAll(".bar")
        .data(data, d => d.key);   // key function = object identity by month name

      // EXIT: shrink to baseline, then remove
      bars.exit()
        .transition(t)
        .attr("y", yScale(0))
        .attr("height", 0)
        .attr("opacity", 0)
        .remove();

      // ENTER: create rect at baseline (height 0, opacity 0)
      const barEnter = bars.enter()
        .append("rect")
        .attr("class", "bar")
        .attr("x",       d => xScale(d.key))
        .attr("y",       yScale(0))        // start at baseline
        .attr("width",   xScale.bandwidth())
        .attr("height",  0)
        .attr("opacity", 0);

      // UPDATE + ENTER merged: animate to final position with stagger
      barEnter.merge(bars)
        .transition(t)
        .delay((d, i) => i * STAGGER)
        .attr("x",       d => xScale(d.key))
        .attr("width",   xScale.bandwidth())
        .attr("y",       d => yScale(d.value))
        .attr("height",  d => yScale(0) - yScale(d.value))
        .attr("opacity", 1);

      // --- LABELS ------------------------------------------------------
      const labels = g.selectAll(".bar-label")
        .data(data, d => d.key);

      labels.exit()
        .transition(t)
        .attr("opacity", 0)
        .remove();

      const labelEnter = labels.enter()
        .append("text")
        .attr("class", "bar-label")
        .attr("x", d => xScale(d.key) + xScale.bandwidth() / 2)
        .attr("y", yScale(0) - 4)
        .attr("opacity", 0)
        .text(d => d.value);

      labelEnter.merge(labels)
        .transition(t)
        .delay((d, i) => i * STAGGER)
        .attr("x",       d => xScale(d.key) + xScale.bandwidth() / 2)
        .attr("y",       d => yScale(d.value) - 4)
        .attr("opacity", 1)
        .text(d => d.value);   // text is not interpolatable — set directly
    }

    // --- Initial render ------------------------------------------------
    render(datasets[datasetIndex]);

    // --- Button --------------------------------------------------------
    document.getElementById("next").addEventListener("click", () => {
      datasetIndex = (datasetIndex + 1) % datasets.length;
      render(datasets[datasetIndex]);
    });
  </script>
</body>
</html>
```

Walk through what this does:

- The **key function** `d => d.key` on the data join is what gives D3 the information to distinguish entering, updating, and exiting bars. "Jan" in dataset 0 is the same bar as "Jan" in dataset 2 — D3 slides it to its new position rather than destroying it and creating a new one.
- The **exit transition** collapses bars to the baseline before `.remove()`. If you called `.remove()` without a transition the bars would vanish instantly.
- The **enter initial state** places bars at `y = yScale(0)` (the baseline) with `height = 0`. This is the "from" state of the animation. Without it, entering bars would pop in at full height from wherever the attribute was last set (which would be undefined, defaulting to 0 in y — the top of the chart).
- The **stagger delay** `i * STAGGER` means bars animate in sequence from left to right rather than all at once. This directs the viewer's eye and helps them distinguish individual data points.
- The **shared transition object** `t` ensures exits, updates, and enters all synchronize to the same 600ms window. If a bar is updating (already existed) and you stagger it 200ms, it starts at the 200ms mark of the overall 600ms transition.
- The **axes** animate for free: `xAxisG.transition(t).call(d3.axisBottom(xScale))` causes the tick labels to fade in/out and positions to interpolate just like the bars.
- **Text is not interpolatable** as a continuous value — you cannot smoothly animate a number label from "42" to "61" character by character in a meaningful way. The code sets `.text()` directly inside the transition, which causes it to switch at the start of the transition. If you want animated counter text, you need a custom tween (see Going Deeper).

---

## Pitfalls

### Pitfall 1: Forgetting to set the enter element's initial state

**Symptom:** New bars appear to grow from the top of the chart downward, or fly in from `(0, 0)`.

**Cause:** You called `.transition().attr("y", finalY).attr("height", finalH)` on entering elements without first setting their starting `y` and `height`. D3 interpolates from the element's *current* attribute values. If they were never set, those attributes default to browser defaults — usually `0` — which can be anywhere depending on the SVG coordinate system.

**Fix:** Always set the complete initial state synchronously on the enter selection **before** calling `.transition()`.

```js
// Wrong
barEnter.transition(t).attr("y", d => yScale(d.value)).attr("height", h);

// Right
barEnter
  .attr("y", yScale(0))      // set initial state FIRST, no transition
  .attr("height", 0)
  .transition(t)             // NOW transition to final state
  .attr("y", d => yScale(d.value))
  .attr("height", d => yScale(0) - yScale(d.value));
```

### Pitfall 2: Calling `.remove()` without a transition on exit elements

**Symptom:** Exiting bars vanish instantly while entering and updating bars animate smoothly. This looks jarring and confusing — bars disappear mid-animation.

**Fix:** Chain `.transition(t)` before `.remove()`. D3 will wait for the transition to complete, then remove the node.

```js
bars.exit()
  .transition(t)
  .attr("height", 0)
  .attr("opacity", 0)
  .remove();   // fires AFTER the transition ends
```

### Pitfall 3: Not using a key function on `.data()`

**Symptom:** Updating bars jump to wrong positions. A bar labeled "Apr" might animate into the position where "Jan" ended up. Or, bars that should update instead exit and re-enter at random.

**Cause:** Without a key function, D3 matches by index. If the new dataset has a different length or order, the index correspondence is wrong.

**Fix:** Always pass a key function when your dataset can change order or length.

```js
// Wrong — matched by array index
g.selectAll(".bar").data(newData)

// Right — matched by the month name
g.selectAll(".bar").data(newData, d => d.key)
```

### Pitfall 4: Creating a new transition object for each sub-selection

**Symptom:** Enter, update, and exit animations desynchronize — exits finish while enters are still starting, or bars flicker because update completes before exit.

**Cause:** Each `.transition().duration(600)` call creates an independent timeline anchored to the moment it was created. Sub-millisecond differences in JS execution time become visible as desync.

**Fix:** Create one shared transition and pass it to all three sub-selections.

```js
const t = g.transition().duration(600).ease(d3.easeCubicInOut);

bars.exit().transition(t).attr("opacity", 0).remove();
barEnter.merge(bars).transition(t).attr("y", d => yScale(d.value));
```

### Pitfall 5: Animating text content with `.text()` inside a transition

**Symptom:** The label reads "42" through the entire animation and then snaps to "61" at the end — or, if `.text()` is called before `.transition()`, it snaps at the beginning. Either way, no smooth counter effect.

**Cause:** SVG/HTML text content cannot be interpolated the same way numeric attributes can. `.text()` inside a transition sets the text content immediately at the transition start (or at some frame if using a tween), not at completion.

**Fix for "snap at start":** Call `.text()` inside a `.tween()` call that fires at `t=1`, or just accept the snap and design around it. If you want a counting animation, use a `tween`:

```js
selection.transition(t)
  .tween("text", function(d) {
    const self = this;
    const start = +self.textContent || 0;
    const end   = d.value;
    const fmt   = d3.format(",d");
    return function(t) {
      self.textContent = fmt(Math.round(start + (end - start) * t));
    };
  });
```

### Pitfall 6: Ignoring interruption — transitions pile up on rapid interaction

**Symptom:** User clicks "Next dataset" three times quickly. The chart animates through two intermediate states before reaching the final one, even though the user is already looking at a completely different view. The animation lags behind reality.

**Cause:** Each click schedules a new transition. If the previous one has not finished, two transitions coexist on the same element (if they have different names) or the older one is interrupted (if same name).

**Fix:** D3 interrupts same-named transitions automatically — this is correct behavior. Make sure all your transitions share the same name (or use the default unnamed transition) so a rapid second click interrupts the first. You do not need to debounce clicks; you need to not use different named transitions for sequential updates.

```js
// All renders use the same name: default (unnamed)
const t = g.transition().duration(600);
// They interrupt each other correctly.
```

### Pitfall 7: Forgetting `prefers-reduced-motion`

**Symptom:** A user with vestibular disorders or motion sensitivity experiences nausea or discomfort from your chart. You fail a basic accessibility audit.

**Fix:** Check the media query and set duration to `0` for those users. This is not optional for production work.

```js
const duration = window.matchMedia("(prefers-reduced-motion: reduce)").matches ? 0 : 600;
```

Consider also listening for changes at runtime — a user may toggle this system preference while your page is open:

```js
const motionQuery = window.matchMedia("(prefers-reduced-motion: reduce)");
motionQuery.addEventListener("change", () => {
  // re-render or update your duration variable
});
```

### Pitfall 8: Animating `d` path attributes across differently structured paths

**Symptom:** A line or area morphs through visually broken intermediate shapes — spikes, collapses, or knots — when the number of data points changes between updates.

**Cause:** D3's default string interpolator for the `d` attribute works character by character. If the two path strings have different numbers of SVG commands, the interpolation is meaningless geometrically.

**Fix:** Keep path element counts stable by filtering or padding data, or use a dedicated path interpolation library such as `flubber`. For bar charts (rects), this pitfall does not apply — each bar is a separate element. It only bites you with single-path line/area charts. This is covered more in Going Deeper.

---

## Terms Used

**Transition object**
The return value of `.transition()` on a selection. It references the same DOM nodes but queues tweens instead of setting values immediately.

**Tween**
A function registered on a transition that is called on every animation frame with a normalized progress value `t ∈ [0, 1]`. It computes and writes the intermediate value for one attribute or style on one element.

**Easing function**
A function that maps linear time progress `[0, 1]` to a potentially non-linear output used as the `t` argument to tweens. Examples: `d3.easeCubicInOut`, `d3.easeBounceOut`, `d3.easeLinear`. Controls the "feel" of the motion.

**Interpolator**
A function that takes a `t` value and returns a blended value between a start and end. D3 selects interpolators automatically for numbers, colors, and transforms; you can provide custom ones via `.attrTween()` or `.tween()`.

**Duration**
The length of time (milliseconds) a transition runs, set via `.duration(ms)`. Can be a constant or a function of `(datum, index)`.

**Delay**
The time (milliseconds) D3 waits before starting a transition, set via `.delay(ms)` or `.delay((d, i) => i * 40)` for staggering. Delay and duration are independent: a 100ms delay plus 600ms duration means the element finishes at 700ms.

**Stagger**
A pattern where delay is a function of index — `(d, i) => i * 40` — causing elements to animate in sequence rather than all at once. Directs the viewer's eye and helps distinguish individual elements.

**Interruption**
When a second transition starts on an element that already has an active transition of the same name, the first transition is canceled at its current interpolated state and the second one begins from there. This is D3's default behavior and is intentional.

**Named transition**
A transition created with `.transition("name")`. Named transitions only interrupt other transitions of the same name, allowing truly concurrent animations of different attributes on the same element.

**`"end"` event**
A transition event that fires on each element when that element's transition completes. Registered with `.on("end", handler)`. Note: it fires per-element, not once for the whole selection.

**`transition.end()`**
Returns a Promise that resolves when all elements in the transition have completed. The modern way to chain behavior after a complete transition without manually counting `"end"` events.

**`prefers-reduced-motion`**
A CSS media feature (`(prefers-reduced-motion: reduce)`) that reflects the user's operating-system preference for reduced motion. Accessible charts respect this by setting animation duration to `0` when it is set.

**Key function**
The second argument to `.data()`: a function `(datum) => uniqueId` that tells D3 how to match incoming data to existing DOM elements. Essential for correct enter/update/exit computation when data order or length changes.

---

## Going Deeper

### `transition.end()` — the modern Promise-based approach

Instead of counting `"end"` events manually, `selection.transition(t).end()` returns a Promise that resolves when every element in the selection has completed its transition. This makes it easy to chain sequential animations:

```js
await barEnter.merge(bars).transition(t).attr("y", d => yScale(d.value)).end();
// bars are done — now animate labels
await labelSelection.transition(t2).attr("opacity", 1).end();
```

### Custom tweens for path morphing

When the `d` attribute path string changes in shape (different numbers of commands), automatic interpolation produces garbage. The library **flubber** provides shape-aware morphing — it decomposes polygons and matches vertices before interpolating. Integrate it as a custom tween:

```js
import { interpolate } from "flubber";

selection.transition(t)
  .attrTween("d", function(d) {
    const prev = this.getAttribute("d");
    const next = pathGenerator(d);
    return interpolate(prev, next);
  });
```

### Animating axis tick labels individually

D3's built-in axis transition animates the entire axis group. If you want fine-grained control — fading in new tick labels while fading out old ones — you can render ticks manually using the scale's `.ticks()` and `.tickFormat()` methods, then apply your own data join to `<text>` elements. This is advanced but worth understanding for polished charts.

### `d3.interpolateHcl` vs. default color interpolation

Default color interpolation for `fill` and `stroke` goes through RGB space, which can produce desaturated muddy colors in the middle of the transition (e.g., blue to red passes through a gray). Use `d3.interpolateHcl` explicitly for perceptually uniform color transitions:

```js
selection.transition(t)
  .attrTween("fill", function(d) {
    return d3.interpolateHcl(this.getAttribute("fill"), newColor(d));
  });
```

### Coordinating transitions across multiple chart elements

When a chart has bars, a line overlay, and axis labels that all need to animate together, the shared-transition-object pattern (`const t = svg.transition()...`) is the cleanest solution. For more complex orchestration — staggered phases, second-order animations — consider `transition.delay()` relative to the shared timeline, or use `transition.end()` to chain phases.

### The canvas fallback

Transitions are fundamentally tied to the DOM. Once you have thousands of animated elements, rAF + tween overhead on DOM nodes becomes the bottleneck. At that scale, you would move rendering to a `<canvas>` element and write your own animation loop using `d3.timer` — D3's lower-level scheduler that does not require DOM elements. This is covered in rung 9 (Layouts and the SVG/Canvas Decision).

### What rung 8 builds on this

Rung 8 (Interaction: Events, Tooltips, Zoom, and Brushing) will teach you to fire transitions in response to user gestures. The pattern you learned here — capture a shared `t`, apply it to enter/update/exit — is exactly what you will call inside a `"zoom"` handler or a `"brush"` callback. The visual feedback of a smooth zoom or a brushed highlight depends on the same transition mechanics you now control.
