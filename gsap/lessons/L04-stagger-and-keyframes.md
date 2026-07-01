# Stagger and Keyframes: Many Targets, Multi-Step Motion
> **One declaration, many lives**: animate a whole collection expressively — controlling rhythm, origin, and choreography — without writing a loop.

**Tier:** Novice  ·  **Lesson handle:** Animate a grid of items in with a grid-aware staggered entrance radiating from the center, where each item follows a multi-step keyframe path rather than a straight A-to-B move.

---

## Intuition

Picture a concert hall where a thousand musicians raise their bows at once. That is not stagger — that is a single tween applied to every element simultaneously. Now picture the same hall where the conductor cues the front row first, then the second, then the third, the ripple spreading back through the orchestra like a wave rolling toward the rear wall. That is stagger.

Stagger is about *time offset*. Each element in your collection gets the same animation, but each one starts a little later than the one before it. The total effect feels alive because the viewer's eye is dragged through space by the motion wave. A simultaneous entrance is a wall. A staggered entrance is a crowd.

Keyframes are a different but complementary idea. A single tween moves a target from state A to state B in a straight line (modulated by easing). But what if the journey should have a *detour* — rise up, then settle down, or flash bright before fading in? Keyframes let you define multiple waypoints inside one tween. The tween still has a single duration and a single target, but internally it follows several steps.

When you combine the two — stagger across a grid, keyframes along each element's path — you get motion that feels like it was hand-choreographed, written in one compact block of code.

---

## What's Actually Happening

### How GSAP Processes a Multi-Target Tween

When you pass an array (or a CSS selector that matches multiple nodes) as the first argument to `gsap.to()`, GSAP doesn't secretly write a loop for you. It constructs **one Tween instance** whose internal target list contains every matched element. That tween manages a single timeline position and a single vars object. Stagger is a property *on that tween's vars* that tells GSAP how to offset each individual target's start time within the tween's own duration.

This matters for performance: one tween in the playhead stack, one set of property calculations per frame (spread across targets), one object to `.kill()` when you're done.

### The stagger Property: Three Levels of Control

**Level 1 — A plain number.**

```js
gsap.to(".card", { opacity: 1, stagger: 0.1 });
```

Each card starts 0.1 seconds after the previous one. GSAP works through the NodeList in DOM order. Total duration of the tween grows by `(numberOfTargets - 1) * 0.1` seconds on top of whatever `duration` you set.

**Level 2 — The stagger config object.**

```js
gsap.to(".card", {
  opacity: 1,
  stagger: {
    amount: 1.2,   // total seconds to spread across ALL elements
    from: "center",
    ease: "power2.inOut",
  }
});
```

`amount` vs `each` is the single most important distinction in the stagger config object:

- **`each`**: the gap between each consecutive element's start. If you have 20 cards and `each: 0.1`, the last card starts 1.9 s after the first, regardless of how many cards there are.
- **`amount`**: the total time budget to divide across all elements. If you have 20 cards and `amount: 1.2`, each card gets 1.2/19 ≈ 0.063 s between starts. Add 40 cards and each gap shrinks proportionally. The wave always takes the same wall-clock time regardless of count.

Use `each` when the *gap feeling* should be constant. Use `amount` when the *wave duration* should be constant.

**Level 3 — Grid-aware stagger.**

```js
gsap.to(".card", {
  opacity: 1,
  stagger: {
    amount: 1.5,
    from: "center",
    grid: "auto",          // or [rows, columns] explicitly
    axis: null,            // null = true radial distance; "x" or "y" to collapse to one axis
    ease: "power2.out",
  }
});
```

When `grid` is provided, GSAP measures the *spatial distance* from each element to the `from` origin and uses that distance to compute the time offset. Elements closer to the origin animate first (or last, depending on configuration). This is what produces the "ripple from center" effect that looks hand-crafted but isn't.

`grid: "auto"` introspects the elements' bounding boxes to infer rows and columns. You can override with an explicit `[rows, cols]` array if your layout is CSS Grid and the DOM order doesn't match spatial order.

`axis` controls whether the distance measurement is 2D radial (`null`), horizontal-only (`"x"`), or vertical-only (`"y"`). A `null` axis produces a circular ripple. `"x"` produces a vertical-stripe reveal. `"y"` produces a horizontal-stripe reveal.

**The `from` value** can be:
- `"start"` — DOM order, first element begins first (default)
- `"end"` — reversed DOM order
- `"center"` — radiates outward from the center element
- `"edges"` — radiates inward from the corners
- `"random"` — shuffled, each run looks different
- A zero-based index — radiates from that specific element

### Keyframes: Waypoints Inside a Single Tween

There are two syntaxes. Both produce the same result.

**Array form** — each object in the array is a set of properties to reach, with an optional `duration` override per step:

```js
gsap.to(".card", {
  keyframes: [
    { y: -30, scale: 1.1, duration: 0.25 },
    { y: 0,   scale: 1,   duration: 0.4,  ease: "bounce.out" },
  ]
});
```

Each step begins where the previous one left off. You can give individual steps their own `ease` and `duration`. Steps without a `duration` share the remaining tween time equally.

**Object/percent form** — keys are percentages of total tween duration:

```js
gsap.to(".card", {
  duration: 0.8,
  keyframes: {
    "0%":   { opacity: 0, y: 40, scale: 0.8 },
    "60%":  { opacity: 1, y: -10, scale: 1.05 },
    "100%": { opacity: 1, y: 0,  scale: 1 },
    ease: "power2.out",         // default ease across all steps
  }
});
```

The percent form mirrors CSS keyframe syntax, which makes it easy to port an existing CSS animation into GSAP or express designs that thinking in percentages naturally (e.g., "it should peak at the 60% mark").

### Composing Stagger with Keyframes

When you put both in the same tween, the keyframe path applies to each element *individually*, and the stagger offset determines when each element's keyframe sequence begins. The effect: element 0 starts its multi-step journey immediately, element 1 starts the same journey 0.1 s later, and so on. Each card traces an identical arc through space, just offset in time.

```js
gsap.to(".card", {
  duration: 0.8,
  keyframes: {
    "0%":   { opacity: 0, y: 40, scale: 0.85 },
    "55%":  { opacity: 1, y: -12, scale: 1.05 },
    "100%": { opacity: 1, y: 0,   scale: 1 },
  },
  stagger: {
    amount: 1.4,
    from: "center",
    grid: "auto",
    ease: "power2.inOut",
  },
  ease: "none",   // outer ease is "none" so the keyframe eases drive the feel
});
```

Note the `ease: "none"` on the outer tween. When you use keyframes, the outer ease controls how GSAP distributes *progress* across the whole tween — setting it to `"none"` (linear) lets each step's individual ease do the work without a second layer of easing distorting the rhythm. If you set both outer ease and per-step eases, they compound, which often produces unexpected acceleration.

---

## The Workflow (Copy This)

1. **Identify your targets.** Give every card a shared class (e.g., `.grid-item`). Confirm the selector matches what you expect: `document.querySelectorAll('.grid-item').length` in the console.

2. **Set initial state with `gsap.set()` or CSS.** Hide the cards before the animation runs so they don't flash in on load.
   ```js
   gsap.set(".grid-item", { opacity: 0, y: 40, scale: 0.85 });
   ```

3. **Write the keyframe path for one card.** Test it on a single element first, ignoring stagger entirely. Confirm the arc feels right.
   ```js
   gsap.to(".grid-item:first-child", {
     duration: 0.8,
     keyframes: {
       "0%":   { opacity: 0, y: 40, scale: 0.85 },
       "55%":  { opacity: 1, y: -12, scale: 1.05 },
       "100%": { opacity: 1, y: 0,   scale: 1 },
     },
     ease: "none",
   });
   ```

4. **Add stagger to all targets.** Replace the single-element selector with the group selector and add the stagger config.
   ```js
   gsap.to(".grid-item", {
     duration: 0.8,
     keyframes: { /* same as above */ },
     ease: "none",
     stagger: {
       amount: 1.4,
       from: "center",
       grid: "auto",
       ease: "power2.inOut",
     },
   });
   ```

5. **Tune `amount` and `from`.** Increase `amount` if the wave feels rushed. Try `"edges"` or a specific index for `from` to change the radial origin.

6. **Tune the keyframe arc.** Adjust the overshoot percentage (the `55%` step) and the `y` offset at that step. Try different eases on individual steps.

7. **Wrap in a ScrollTrigger or timeline trigger.** Once the animation feels right on its own, integrate it into your page's trigger mechanism (covered in L05).

---

## Produce the Artifact

Below is a complete, self-contained example. Drop it into a plain HTML file with GSAP loaded from the CDN.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L04 — Stagger + Keyframes Grid</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: #0f0f14;
      font-family: system-ui, sans-serif;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(6, 80px);
      grid-template-rows: repeat(4, 80px);
      gap: 12px;
    }

    .grid-item {
      background: linear-gradient(135deg, #6c63ff 0%, #3ec6e0 100%);
      border-radius: 12px;
      /* GSAP will handle opacity/transform — don't set them here */
    }

    button {
      margin-top: 32px;
      padding: 10px 28px;
      border: none;
      border-radius: 8px;
      background: #6c63ff;
      color: #fff;
      font-size: 1rem;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <div class="grid" id="grid">
    <!-- 24 cells: 6 columns × 4 rows -->
  </div>

  <button id="replay">Replay</button>

  <!-- GSAP core from CDN — check gsap.com for the current URL -->
  <script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
  <script>
    // 1. Build the grid programmatically so we don't write 24 divs by hand
    const grid = document.getElementById("grid");
    for (let i = 0; i < 24; i++) {
      const item = document.createElement("div");
      item.className = "grid-item";
      grid.appendChild(item);
    }

    // 2. Hide all items before we animate
    gsap.set(".grid-item", { opacity: 0, y: 40, scale: 0.8 });

    // 3. The animation function — returns the tween so we can replay it
    function runEntrance() {
      return gsap.to(".grid-item", {
        duration: 0.75,
        ease: "none",                 // let keyframe eases drive the feel

        // Multi-step path per card
        keyframes: {
          "0%":   { opacity: 0, y: 40,  scale: 0.8  },
          "50%":  { opacity: 1, y: -14, scale: 1.08, ease: "power2.out" },
          "100%": { opacity: 1, y: 0,   scale: 1,    ease: "back.out(1.5)" },
        },

        // Grid-aware stagger radiating from center
        stagger: {
          amount: 1.2,         // total wave duration across all elements
          from: "center",      // ripple outward from center cell
          grid: "auto",        // infer rows/cols from element positions
          axis: null,          // true radial distance (circular ripple)
          ease: "power2.inOut" // the stagger itself accelerates then decelerates
        },
      });
    }

    // 4. Run on load
    runEntrance();

    // 5. Replay button: reset and re-run
    document.getElementById("replay").addEventListener("click", () => {
      gsap.set(".grid-item", { opacity: 0, y: 40, scale: 0.8 });
      runEntrance();
    });
  </script>
</body>
</html>
```

**Experiment checklist:**
- Change `from: "center"` to `from: "edges"` and watch the ripple invert.
- Change `axis: null` to `axis: "x"` — the ripple collapses into a vertical stripe sweep.
- Change `amount: 1.2` to `amount: 0.2` — the wave compresses into an almost-simultaneous burst.
- Change `amount: 1.2` to `amount: 3` — the wave stretches into a slow cascade.
- Add a third keyframe stop at `"75%"` to create a longer hang at the apex.
- Replace the outer `ease: "none"` with `ease: "power2.out"` and notice how the timing of each step warps.

---

## Pitfalls

### Pitfall 1: Confusing `amount` and `each`

**Symptom:** You change the number of cards in your grid and the wave speed changes dramatically, or the wave takes forever when there are many items.

**Fix:** If the wave duration should be *independent of item count*, use `amount`. If the *gap between items* should be constant (e.g., "always 80ms between adjacent cards"), use `each`. For responsive grids where count varies, prefer `amount`.

---

### Pitfall 2: Double-easing with keyframes

**Symptom:** The animation feels sluggish or weird at the start, like it's easing into an ease. Individual step eases don't feel right.

**Fix:** Set the outer tween's `ease: "none"`. The outer ease controls how the playhead moves through the whole tween. When keyframes define per-step eases, a second outer ease compounds the effect. Linear outer + per-step eases = clean, predictable motion.

---

### Pitfall 3: `grid: "auto"` not detecting rows/columns correctly

**Symptom:** The ripple doesn't look centered — it fans out diagonally or from the wrong element.

**Cause:** `grid: "auto"` measures bounding boxes at the time the tween is created. If the grid hasn't been laid out yet (e.g., the tween runs before first paint, or inside a `DOMContentLoaded` that fires before CSS is applied), GSAP may measure all elements at position 0,0 and treat them as a single column.

**Fix:** Run the tween after the layout has settled. `window.addEventListener("load", ...)` is safer than `DOMContentLoaded` for this. Alternatively, pass the explicit grid: `grid: [4, 6]` (rows then columns) and bypass introspection.

---

### Pitfall 4: Initial state flashing before `gsap.set()`

**Symptom:** The cards briefly appear at full opacity before the animation makes them invisible.

**Fix:** Set the initial state in CSS, not only in GSAP. Either add `opacity: 0` to your `.grid-item` CSS rule, or call `gsap.set()` *synchronously* in a `<script>` tag in the `<head>` (before the elements paint). If using a framework, set the initial state in the component's initial render, not in a `useEffect`.

---

### Pitfall 5: Killing the tween while it's mid-stagger

**Symptom:** You kill the tween (e.g., on a route change) and some elements are left partially animated — stuck in a mid-keyframe state.

**Fix:** Call `.kill()` on the tween reference, then immediately call `gsap.set(".grid-item", { clearProps: "all" })` (or reapply your known resting state) to snap every element back to a clean baseline. Storing the tween in a variable lets you kill it precisely:
```js
let entrance = runEntrance();
// later:
entrance.kill();
gsap.set(".grid-item", { clearProps: "opacity,transform" });
```

---

### Pitfall 6: Stagger on a selector that also matches parent/wrapper elements

**Symptom:** The parent container gets animated alongside the children, producing a jumbled result.

**Fix:** Be specific. If your wrapper is also a `.grid-item`, either change the class name hierarchy or use `:scope > .grid-item` with `querySelectorAll`. Passing an array explicitly (`[el1, el2, el3]`) eliminates ambiguity entirely.

---

### Pitfall 7: Percent-form keyframes with properties that don't interpolate

**Symptom:** A property like `display` or `visibility` doesn't animate smoothly between keyframe steps.

**Fix:** GSAP animates numeric values. Non-numeric properties (`display`, `visibility`, `pointerEvents`) can only be set at specific keyframe boundaries, not interpolated. For visibility transitions, animate `opacity` instead. For `display`, set it in a `onStart` or `onComplete` callback on the relevant step, or use `autoAlpha` (GSAP's combined opacity + visibility shorthand).

---

## Terms Used

**Stagger**
The time offset applied between each element in a multi-target tween. Can be a plain number (gap in seconds between each element) or a config object with advanced control over amount, origin, grid layout, axis, and ease.

**`amount`**
A stagger config property: the total number of seconds to spread across all elements in the collection. The per-element gap is derived by dividing `amount` by `(numberOfElements - 1)`. Count-agnostic — the wave takes the same wall-clock time regardless of how many items are animated.

**`each`**
A stagger config property: the fixed gap in seconds between each consecutive element's start time. The total wave duration scales with item count.

**`from`**
A stagger config property: the origin element from which the stagger wave radiates. Accepts `"start"`, `"end"`, `"center"`, `"edges"`, `"random"`, or a zero-based index integer.

**`grid`**
A stagger config property: tells GSAP to measure spatial distance between elements and their stagger origin, enabling true radial ripples. Accepts `"auto"` (GSAP infers layout from bounding boxes) or an explicit `[rows, cols]` array.

**`axis`**
A stagger config property used with `grid`: controls whether distance is measured in 2D (`null`, radial ripple), horizontal only (`"x"`, vertical stripe), or vertical only (`"y"`, horizontal stripe).

**Keyframes (array form)**
A way to define multiple animation steps inside a single tween by passing an array of property objects. Each step starts where the last one ended. Steps can have individual `duration` and `ease` values.

**Keyframes (percent/object form)**
A way to define animation waypoints as percentages of total tween duration. Keys are strings like `"0%"`, `"50%"`, `"100%"`. Mirrors CSS `@keyframes` syntax. A top-level `ease` property inside the object sets the default ease across all steps.

**Outer ease**
The ease applied to the tween as a whole, controlling how GSAP distributes progress across the entire duration. When using keyframes with per-step eases, this should typically be `"none"` (linear) to avoid compounding with the step-level eases.

**`gsap.set()`**
A zero-duration tween used to immediately place elements in a known state without animation. Used to establish initial state before a tween runs, or to snap elements to a clean state after killing a tween mid-flight.

**`clearProps`**
A special GSAP property (valid in `gsap.set()` and as an end-state in tweens) that removes inline styles GSAP has applied, restoring the element to its CSS-driven state. Useful for cleanup after animations end.

---

## Going Deeper

### Stagger + Timeline

The examples in this lesson run the stagger tween as a standalone call. In production you will usually want it to be a beat in a larger orchestration — a hero section that first fades in a heading, then triggers the grid entrance. Drop the stagger tween into a timeline with the position parameter you learned in L03:

```js
const tl = gsap.timeline();
tl.from(".hero-heading", { opacity: 0, y: 20, duration: 0.5 })
  .to(".grid-item", {
    duration: 0.75,
    ease: "none",
    keyframes: { /* ... */ },
    stagger: { amount: 1.2, from: "center", grid: "auto" },
  }, "-=0.1");  // overlap by 0.1s so the grid starts while heading is finishing
```

### The `repeat` and `repeatDelay` Properties on Stagger Tweens

Every individual element's sub-tween inside a stagger can repeat. Add `repeat: -1` (infinite) and `yoyo: true` to the outer tween and you get each card pulsing on its own phase-offset loop — a simple way to build an idle animation for a loading state.

### `gsap.utils.distribute()`

Under the hood, the stagger config object uses `gsap.utils.distribute()` to map element positions to time offsets. You can call `distribute()` directly to compute custom stagger arrays, which is useful when your layout isn't a regular grid or when you want non-linear spacing between elements.

### Performance Note

Stagger tweens that operate on large collections (hundreds of elements) are still a single tween object, so scheduling overhead is low. The heavier cost is the per-frame style application to many DOM nodes. For very large collections, prefer animating `transform` and `opacity` only (compositor-friendly properties), and consider `will-change: transform, opacity` on the items during the animation — a topic covered in depth in L07.

---

**Bridge to L05 — ScrollTrigger:** You now control the *shape* of an animation (stagger timing, keyframe arc) and can make it feel hand-crafted at any scale. The next question is: *when does it run?* L05 teaches you to tie the start — and optionally the entire scrubbing progress — of any tween or timeline to the user's scroll position, which is the foundation of nearly every modern marketing site.
