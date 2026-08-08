# The Plugin Ecosystem: Flip, MotionPath, Draggable
> **Expand the engine**: GSAP's plugin layer solves the hard animation problems the core deliberately leaves to specialists — layout transitions, path following, and rich drag interactions.

**Tier:** Expert  ·  **Lesson handle:** Build a layout that animates between two arrangements with Flip on a reorder, sends an element along a curved MotionPath, and makes a panel Draggable with bounds and snap — wiring all three into one coherent interaction.

---

## Intuition

Think of GSAP's core engine as a precision lathe. It interpolates numbers beautifully — opacity, x, scaleX, whatever you hand it. But a lathe does not bend pipe, and it does not drill holes. For that you reach for the right attachment.

GSAP's plugins are attachments. Each one solves a class of problem that would require painful, fragile, hand-rolled math if you tried to wedge it into raw tweens. They don't replace the core model — they extend it. Every plugin still outputs tweens, still sits on timelines, still obeys easing and duration. The API surface you learned in the first eight lessons carries forward completely. You are just handing a harder instruction to the same engine.

The three plugins this lesson covers each handle a problem that comes up constantly on real products:

**Flip** handles *state-change animation* — the case where you want to animate between two layout states that the DOM, not GSAP, defines. Think reordering a card grid, moving an element from one container to another, or expanding a collapsed panel. Normally you'd have to calculate pixel deltas yourself. Flip does the math.

**MotionPath** handles *path-following animation* — the case where an element needs to travel along a curve, not a straight line. Backgrounds in hero sections, icons orbiting a central element, game tokens moving along a board. You describe the path in SVG; MotionPath handles position and (optionally) rotation.

**Draggable** handles *drag interactions* — the case where the user's pointer or touch controls an element's position, with optional bounds, inertia, and snapping. It composes cleanly with Flip and timelines so that a throw can launch the next animation.

A fourth concept runs underneath all three: the plugin registration system. GSAP plugins must be registered before use. Understanding why, and understanding how to import only what you need for tree-shaking, is what separates production code from prototype code.

---

## What's Actually Happening

### The plugin registration model

GSAP ships its core engine and its plugins as separate modules. When a plugin registers itself — via `gsap.registerPlugin(Flip, MotionPathPlugin, Draggable)` — it installs new capabilities into the shared gsap namespace. Registration is a one-time, application-level operation; do it once at startup, usually in your root file.

Why require explicit registration at all? Tree-shaking. Modern bundlers (Vite, Webpack, Rollup) can eliminate code that is imported but never referenced at execution time. If plugins auto-registered on import, the bundler couldn't prove they were unused and would bundle everything. Explicit registration keeps your bundle lean: import only the plugins you actually call, register them, and the rest stays out of the build.

```js
import { gsap } from "gsap";
import { Flip } from "gsap/Flip";
import { MotionPathPlugin } from "gsap/MotionPathPlugin";
import { Draggable } from "gsap/Draggable";

gsap.registerPlugin(Flip, MotionPathPlugin, Draggable);
```

In a no-bundler/CDN context you get a UMD build where plugins auto-register on load, but the explicit call is still harmless and is good habit.

### Licensing tiers

Before going further: GSAP has a free tier and a paid Club tier. The free tier covers the core engine, ScrollTrigger, and several plugins including Flip, MotionPathPlugin, and Draggable. Some plugins — including MorphSVG, SplitText, InertiaPlugin (the full physics-quality version), and a few others — require a Club GreenSock or Club GSAP membership. The exact plugin-to-tier mapping changes as GSAP evolves, so always verify against current docs at gsap.com before shipping. This lesson uses only plugins that are in the free tier at the time of writing, but treat that as a starting point, not a guarantee.

---

### Flip: the FLIP technique, mechanized

The FLIP technique (First, Last, Invert, Play) is a UI pattern coined by Paul Lewis. The idea is elegant:

1. **First** — record where elements are *right now*, before any DOM change.
2. **Last** — make your DOM change (reorder, reparent, show/hide). Elements jump to their new positions instantly.
3. **Invert** — immediately offset each element back to its old visual position using `transform`, making it *appear* as though nothing moved yet.
4. **Play** — animate the transforms back to zero, so the elements appear to glide from old to new position.

The browser only does one layout pass (at step 2). The animation runs entirely in the compositor via transforms. This is why FLIP is fast — it converts expensive layout animation into cheap transform animation.

```mermaid
flowchart TD
  First["First<br/>record positions<br/>Flip.getState()"] --> Last["Last<br/>mutate the DOM<br/>(reorder, reparent, resize)"]
  Last --> Invert["Invert<br/>offset elements back to their<br/>old position via transform"]
  Invert --> Play["Play<br/>animate the transform offset to zero<br/>Flip.from()"]
```
*One real layout pass at "Last"; everything from "Invert" onward is transform-only and compositor-friendly.*

GSAP's Flip plugin mechanizes all four steps. You never manually calculate pixel offsets. Flip records positions via `Flip.getState()`, you do your DOM mutation, then `Flip.from(state, options)` runs the invert-and-play automatically.

```js
// Step 1: record
const state = Flip.getState(".card");

// Step 2: mutate — GSAP doesn't care how you do this
container.appendChild(cardToMove);

// Steps 3+4: invert and play
Flip.from(state, {
  duration: 0.6,
  ease: "power2.inOut",
  stagger: 0.05,
  onEnter: els => gsap.from(els, { opacity: 0, scale: 0.8 }),
  onLeave: els => gsap.to(els, { opacity: 0, scale: 0.8 }),
});
```

`Flip.getState()` accepts a selector string, a NodeList, or an array of elements. It snapshots each element's bounding rect and computed transforms before the DOM change. `Flip.from()` then creates a timeline (a real GSAP timeline, fully composable) that runs the invert-and-play animation. The returned timeline can be added to a parent timeline, paused, reversed — it's just a timeline.

The `onEnter` and `onLeave` callbacks receive elements that entered or left the recorded set during the DOM mutation. This is how you animate new elements flying in and removed elements flying out, keeping everything in sync.

One more important option: `absolute`. When set to `true`, Flip temporarily makes animating elements `position: absolute` during the transition. This prevents the layout from reflowing as elements move — essential when animating grid children that would push siblings around mid-animation.

```js
Flip.from(state, {
  duration: 0.5,
  absolute: true,
  ease: "expo.inOut",
});
```

---

### MotionPath: path-following animation

MotionPathPlugin lets a GSAP tween target move along an SVG path or an explicit array of points. Under the hood, it samples the path's length at each tick, computes the (x, y) coordinate for the current progress, and sets the element's `x` and `y` accordingly. All the length math that would be painful with raw SVG APIs is handled internally.

The most common usage: pass a path selector or path data string to the `motionPath` property in a `gsap.to()` call.

```js
gsap.to(".token", {
  duration: 3,
  ease: "power1.inOut",
  motionPath: {
    path: "#track",        // SVG <path> element
    align: "#track",       // keep element centered on path
    autoRotate: true,      // rotate element to follow path tangent
    alignOrigin: [0.5, 0.5],
  },
});
```

`path` — the SVG path element or path data string to follow.

`align` — if provided, GSAP offsets the element's position so it visually aligns to the path (accounting for the element's own size and transform origin). When `align` equals `path`, the element tracks the path precisely.

`autoRotate` — when `true`, the element rotates to match the tangent of the path at each point, so it looks like it is actually *traveling along* the curve rather than sliding sideways. You can pass a number instead of `true` to add a fixed rotation offset (useful when your element's "nose" isn't pointing at 0°).

`alignOrigin` — `[x, y]` as fractions of the element's width/height, defining which point of the element tracks the path. `[0.5, 0.5]` is the center; `[0.5, 1]` would put the bottom center on the path.

`start` and `end` — fractions (0–1) letting you animate along only a portion of the path.

The path itself does not have to be visible. A common pattern is an SVG with `display: none` that exists purely as an invisible track. MotionPath will still sample it correctly.

You can also pass a raw array of `{x, y}` points and GSAP will build a smooth curve through them via a Catmull-Rom spline:

```js
gsap.to(".element", {
  duration: 2,
  motionPath: {
    path: [
      { x: 0, y: 0 },
      { x: 200, y: -100 },
      { x: 400, y: 50 },
      { x: 600, y: 0 },
    ],
    curviness: 1.5,
  },
});
```

`curviness` controls how aggressively the spline curves between points. `0` is straight line segments; `2` is very loopy.

---

### Draggable: pointer and touch drag with physics

Draggable wraps an element in a pointer/touch event system and — crucially — feeds position back into GSAP so that all transforms stay in sync. Without Draggable, you might set `element.style.left` with pointer events and then try to animate with GSAP, which sets `transform: translate()`. They conflict. Draggable keeps everything on the same transform pipeline.

```js
const [draggable] = Draggable.create(".panel", {
  type: "x,y",
  bounds: "#container",
  inertia: true,
  snap: {
    x: value => Math.round(value / 100) * 100,
    y: value => Math.round(value / 100) * 100,
  },
  onDragEnd() {
    console.log("landed at", this.x, this.y);
  },
});
```

`Draggable.create()` returns an array of Draggable instances (one per element matched). The destructured first element is the instance you interact with.

`type` — what axes are draggable. `"x"`, `"y"`, `"x,y"` (both), or `"rotation"` (rotational drag around a center point).

`bounds` — constrains dragging to a container (selector, element, or `{minX, maxX, minY, maxY}` object). The element cannot be dragged beyond the bounds of the container.

`inertia` — when `true`, releasing the drag continues motion with momentum and decays to a stop. This requires InertiaPlugin, which is a Club-tier plugin. If you don't have it, omit `inertia: true` and the drag stops immediately on release. Always check current licensing docs.

`snap` — a function (or object with `x`/`y` functions) that receives the post-inertia resting value and returns the snapped value. Runs after the throw decays, pulling the element to the nearest grid point, angle, or custom target. This is where you implement magnetic docking or grid alignment.

`onDragStart`, `onDrag`, `onDragEnd` — callback hooks. Inside these, `this` is the Draggable instance, giving you `this.x`, `this.y`, `this.deltaX`, `this.deltaY`, `this.target`, `this.isDragging`, and more.

Draggable also fires standard GSAP events (`onPress`, `onRelease`) and dispatches DOM custom events if you need to listen from outside GSAP.

To programmatically move a Draggable element, use GSAP to animate its position and then call `draggable.update()` to sync the internal state:

```js
gsap.to(".panel", { x: 200, y: 100, onComplete: () => draggable.update() });
```

---

### How plugins compose with the core model

The key insight: all three plugins produce or consume standard GSAP tweens and timelines. Flip.from() returns a timeline. MotionPathPlugin adds a property handler that gets called every tick alongside opacity, scale, or anything else in the same tween. Draggable's callbacks can trigger gsap.to() calls that join existing timelines.

This means you can:

- Add a Flip timeline to a master timeline as a labeled section.
- Scrub a MotionPath tween with ScrollTrigger (set `scrub: true`).
- Have Draggable's `onDragEnd` kick off a Flip state transition.
- Nest a MotionPath tween inside a staggered timeline.

The composition surface is the same `tween → timeline → ScrollTrigger` stack from lessons 3 through 6. Plugins add new *inputs* to that stack, not a new stack.

---

## The Workflow (copy this)

This workflow wires all three plugins into a single coherent demo: a card grid that reorders with Flip, a token that flies along a curved path, and a sidebar panel that is draggable with snap.

**1. Register all plugins once at app startup.**

```js
import { gsap } from "gsap";
import { Flip } from "gsap/Flip";
import { MotionPathPlugin } from "gsap/MotionPathPlugin";
import { Draggable } from "gsap/Draggable";

gsap.registerPlugin(Flip, MotionPathPlugin, Draggable);
```

Do this before any component or module that uses animation runs. In a React/Vue/Svelte app, put it in your root entry file, not in a component.

**2. Build the Flip reorder.**

Set up a button that shuffles cards. On click:

```js
const grid = document.querySelector(".grid");
const cards = [...grid.querySelectorAll(".card")];

document.querySelector("#shuffle").addEventListener("click", () => {
  // Step 1: record state before the DOM change
  const state = Flip.getState(cards);

  // Step 2: mutate — randomize order in the DOM
  gsap.utils.shuffle(cards).forEach(card => grid.appendChild(card));

  // Steps 3+4: Flip animates the delta
  Flip.from(state, {
    duration: 0.7,
    ease: "power2.inOut",
    stagger: 0.04,
    absolute: true,
  });
});
```

`gsap.utils.shuffle()` is a built-in utility that shuffles an array in place and returns it.

**3. Build the MotionPath flight.**

Add an SVG track to your HTML (can be `visibility: hidden`):

```html
<svg width="600" height="200" style="position:absolute; pointer-events:none;">
  <path id="track"
    d="M 0,100 C 150,-50 300,250 600,100"
    fill="none" stroke="rgba(0,0,0,0.1)" />
</svg>
```

Trigger the flight on a button:

```js
document.querySelector("#launch").addEventListener("click", () => {
  gsap.fromTo(".token",
    { x: 0, y: 0 },
    {
      duration: 1.8,
      ease: "power2.inOut",
      motionPath: {
        path: "#track",
        align: "#track",
        autoRotate: true,
        alignOrigin: [0.5, 0.5],
      },
    }
  );
});
```

**4. Build the Draggable panel.**

```js
const [panel] = Draggable.create(".sidebar", {
  type: "x,y",
  bounds: ".workspace",
  edgeResistance: 0.65,
  snap: {
    x: v => Math.round(v / 50) * 50,
    y: v => Math.round(v / 50) * 50,
  },
  onDragEnd() {
    // After the panel snaps, run a Flip transition on the card grid
    // (the grid reacts to the panel's new position changing available width)
    const state = Flip.getState(".card");
    // ... layout change triggered by new panel position ...
    Flip.from(state, { duration: 0.5, ease: "power1.inOut" });
  },
});
```

`edgeResistance` gives a "rubber band" feel as you approach the bounds boundary. Values closer to 1 feel stiffer.

**5. Connect them into one coherent interaction.**

The power comes from chaining. When the user throws the panel to a new docked position, `onDragEnd` fires a Flip to reflow the grid. When the grid reorders, `Flip.from()` returns a timeline you can `then()` off to launch the token flight:

```js
function onShuffleClick() {
  const state = Flip.getState(cards);
  gsap.utils.shuffle(cards).forEach(card => grid.appendChild(card));

  const flipTl = Flip.from(state, {
    duration: 0.6,
    ease: "power2.inOut",
    stagger: 0.04,
    absolute: true,
  });

  // After the Flip finishes, launch the token
  flipTl.then(() => {
    gsap.to(".token", {
      duration: 1.5,
      motionPath: { path: "#track", align: "#track", autoRotate: true },
    });
  });
}
```

---

## Produce the Artifact

Below is a self-contained HTML file you can open in a browser directly (uses CDN). Read it end-to-end before running — each section is annotated with what it demonstrates.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L09 — Flip + MotionPath + Draggable</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, sans-serif;
      background: #0f0f0f;
      color: #eee;
      min-height: 100vh;
    }

    /* ── Layout ──────────────────────────────────────── */
    .workspace {
      display: flex;
      gap: 24px;
      padding: 24px;
      height: 100vh;
      position: relative;
      overflow: hidden;
    }

    /* ── Draggable sidebar ───────────────────────────── */
    .sidebar {
      width: 220px;
      min-width: 220px;
      background: #1e1e2e;
      border-radius: 12px;
      padding: 16px;
      cursor: grab;
      user-select: none;
      border: 1px solid #333;
      position: relative; /* Draggable needs positioned context */
    }
    .sidebar:active { cursor: grabbing; }
    .sidebar h2 { margin: 0 0 12px; font-size: 14px; color: #888; text-transform: uppercase; }

    /* ── Main content ────────────────────────────────── */
    .main {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 20px;
      position: relative;
    }

    /* ── Controls ────────────────────────────────────── */
    .controls { display: flex; gap: 12px; flex-wrap: wrap; }
    button {
      padding: 10px 20px;
      border: none;
      border-radius: 8px;
      background: #5d3fd3;
      color: #fff;
      font-size: 14px;
      cursor: pointer;
      transition: background 0.2s;
    }
    button:hover { background: #7b5ea7; }

    /* ── Card grid ───────────────────────────────────── */
    .grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }
    .card {
      background: #1e1e2e;
      border: 1px solid #333;
      border-radius: 10px;
      padding: 20px;
      text-align: center;
      font-size: 13px;
      color: #ccc;
    }
    .card span {
      display: block;
      font-size: 28px;
      margin-bottom: 6px;
    }

    /* ── Track + token ───────────────────────────────── */
    .track-layer {
      position: absolute;
      top: 0; left: 0;
      width: 100%; height: 100%;
      pointer-events: none;
    }
    .token {
      position: absolute;
      top: 80px; left: 0;
      width: 36px; height: 36px;
      background: #f97316;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 18px;
    }
  </style>
</head>
<body>

<div class="workspace" id="workspace">

  <!-- Draggable sidebar -->
  <div class="sidebar" id="sidebar">
    <h2>Panel</h2>
    <p style="font-size:13px; color:#666; margin:0;">Drag me around the workspace. I snap to a 50px grid on release.</p>
  </div>

  <!-- Main content area -->
  <div class="main">

    <div class="controls">
      <button id="btn-shuffle">Shuffle Cards (Flip)</button>
      <button id="btn-launch">Launch Token (MotionPath)</button>
    </div>

    <!-- Card grid — Flip animates reorder here -->
    <div class="grid" id="grid">
      <div class="card"><span>🎸</span>Guitar</div>
      <div class="card"><span>🥁</span>Drums</div>
      <div class="card"><span>🎹</span>Piano</div>
      <div class="card"><span>🎺</span>Trumpet</div>
      <div class="card"><span>🎻</span>Violin</div>
      <div class="card"><span>🪗</span>Accordion</div>
      <div class="card"><span>🎷</span>Saxophone</div>
      <div class="card"><span>🪕</span>Banjo</div>
    </div>

    <!-- SVG track (invisible in production; stroke shown faintly here for debug) -->
    <svg class="track-layer" id="track-svg" aria-hidden="true">
      <path
        id="track"
        d="M 36,100 C 200,20 400,180 700,100"
        fill="none"
        stroke="rgba(255,255,255,0.08)"
        stroke-width="2"
        stroke-dasharray="6,6"
      />
    </svg>

    <!-- Token that follows the MotionPath -->
    <div class="token" id="token" aria-hidden="true">🚀</div>

  </div>
</div>

<!-- GSAP via CDN — free tier includes Flip, MotionPathPlugin, Draggable -->
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/Flip.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/MotionPathPlugin.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/Draggable.min.js"></script>

<script>
  // ── 1. Register plugins ───────────────────────────────────────────────────
  gsap.registerPlugin(Flip, MotionPathPlugin, Draggable);

  // ── 2. Flip — card shuffle ────────────────────────────────────────────────
  const grid  = document.getElementById("grid");
  const cards = [...grid.querySelectorAll(".card")];

  document.getElementById("btn-shuffle").addEventListener("click", () => {
    // Record positions BEFORE the DOM change
    const state = Flip.getState(cards);

    // Mutate: shuffle order in the DOM
    gsap.utils.shuffle(cards).forEach(card => grid.appendChild(card));

    // Invert + Play: Flip handles the rest and returns a timeline
    const flipTl = Flip.from(state, {
      duration: 0.65,
      ease: "power2.inOut",
      stagger: 0.04,
      absolute: true,            // prevents reflow during animation
    });

    // Chain: after cards settle, auto-launch the token
    flipTl.then(launchToken);
  });

  // ── 3. MotionPath — token flight ──────────────────────────────────────────
  function launchToken() {
    // Reset token to start of path
    gsap.set("#token", { x: 0, y: 0 });

    gsap.to("#token", {
      duration: 1.6,
      ease: "power1.inOut",
      motionPath: {
        path: "#track",
        align: "#track",
        autoRotate: true,
        alignOrigin: [0.5, 0.5],
      },
    });
  }

  // Manual launch button
  document.getElementById("btn-launch").addEventListener("click", launchToken);

  // ── 4. Draggable — sidebar panel ──────────────────────────────────────────
  const [sidebarDraggable] = Draggable.create("#sidebar", {
    type: "x,y",
    bounds: "#workspace",
    edgeResistance: 0.65,

    // Snap to a 50px grid on release
    snap: {
      x: v => Math.round(v / 50) * 50,
      y: v => Math.round(v / 50) * 50,
    },

    onDragEnd() {
      // After dragging the panel, re-Flip the cards to reflect
      // any layout shift (in this demo the grid doesn't actually
      // reflow, but this is where you'd wire it in a real app).
      console.log(
        `Panel snapped to x:${Math.round(this.x)} y:${Math.round(this.y)}`
      );
    },
  });
</script>

</body>
</html>
```

Save this as `l09-demo.html` and open it in a browser. You should see:

- A draggable sidebar panel that snaps to a 50px grid on release.
- Eight cards in a grid. Click "Shuffle Cards" — they animate to their new positions. After they settle, the rocket token automatically flies along the dashed curve.
- The "Launch Token" button triggers the flight independently.

This is the complete composed interaction. Each plugin does its job; GSAP's timeline model stitches them together.

---

## Pitfalls

**Forgetting to register plugins.**

Symptoms: nothing animates, or you get a warning like `"gsap: Cannot tween a null target"`. Fix: always call `gsap.registerPlugin(...)` before any animation code runs. Put it at the top of your entry file, not inside components.

**Calling `Flip.getState()` after the DOM change.**

The entire point of Flip is to capture positions *before* mutation. If you call `getState()` after moving elements, Flip has no delta to invert — the animation is a no-op or produces garbage positions. Fix: always snapshot, then mutate, never the reverse.

**MotionPath path coordinates are in the wrong coordinate space.**

If your element flies off to a strange position, the path element's coordinate system (its parent SVG's viewport) doesn't match the animating element's coordinate system. Fix: put the SVG in the same stacking context as the element you're animating, or use `align` to let GSAP compute the offset automatically. `align: "#track"` is almost always what you want.

**Draggable conflicts with GSAP transforms.**

If you set `element.style.left` or `element.style.top` directly (not via GSAP) and then attach Draggable, the internal state goes out of sync. Fix: use only GSAP (`gsap.set`, `gsap.to`) to position elements that will be Draggable, and call `draggable.update()` after any programmatic position change.

**Using `inertia: true` without InertiaPlugin.**

In the CDN build, `inertia: true` silently does nothing if InertiaPlugin isn't loaded; in a bundler, it throws. InertiaPlugin is a Club-tier plugin. Fix: check your licensing tier, load InertiaPlugin if you have access, or implement simpler momentum with a custom ease instead.

**Not cleaning up Draggable instances in SPAs.**

If you mount/unmount components repeatedly, Draggable attaches event listeners that won't be removed unless you call `draggable.kill()`. Fix: in React's `useEffect`, Vue's `onUnmounted`, or Svelte's `onDestroy`, store the instance and call `.kill()` on teardown. Lesson 10 covers `gsap.context` as the unified cleanup solution for all of this.

**Absolute positioning during Flip causing visual artifacts.**

`absolute: true` temporarily makes elements `position: absolute` during the Flip transition. If the container has `overflow: hidden`, absolutely-positioned elements will clip at its boundary mid-animation. Fix: set `overflow: visible` on the container during the Flip, or omit `absolute: true` and accept that siblings may shift slightly mid-animation.

**Applying `autoRotate` when the asset faces the wrong direction.**

`autoRotate: true` aligns the element's right edge (0° in SVG) to the path tangent. If your asset faces upward by default, it will appear to travel sideways. Fix: pass `autoRotate: 90` (or whatever offset corrects for the asset's default orientation).

---

## Terms Used

**Flip (plugin)** — GSAP plugin that implements the FLIP technique: records element positions before a DOM change, then animates the delta as compositor-friendly transforms.

**FLIP technique** — First, Last, Invert, Play. A UI pattern that converts expensive layout changes into cheap transform animations by capturing bounding rects before and after a DOM mutation.

**`Flip.getState()`** — Records the current position, size, and transform of the target elements. Must be called *before* any DOM mutation.

**`Flip.from(state, options)`** — Runs the invert-and-play step. Returns a GSAP timeline. Accepts `onEnter`/`onLeave` callbacks for entering/leaving elements.

**`absolute`** — Flip option that temporarily makes animating elements `position: absolute` during the transition to prevent layout reflow mid-animation.

**MotionPathPlugin** — GSAP plugin that animates an element along an SVG path or array of points, handling length sampling and optional rotation alignment.

**`motionPath`** — The property key used inside a `gsap.to()` vars object to specify MotionPath options: `path`, `align`, `autoRotate`, `alignOrigin`, `start`, `end`.

**`autoRotate`** — MotionPath option that rotates the element to match the path tangent at each frame. Accepts `true` or a number (degree offset).

**`align`** — MotionPath option that offsets the element's position so it visually tracks the path, accounting for the element's size and transform origin.

**`alignOrigin`** — MotionPath option specifying which point of the element (as `[xFraction, yFraction]`) tracks the path.

**Draggable** — GSAP plugin that makes an element moveable via pointer or touch events, outputting coordinates through GSAP's transform system.

**`Draggable.create(target, options)`** — Factory that returns an array of Draggable instances. Options include `type`, `bounds`, `inertia`, `snap`, and lifecycle callbacks.

**`bounds`** — Draggable option constraining drag to a container element or explicit rect. The element cannot be dragged beyond the boundary.

**`edgeResistance`** — Draggable option giving a rubber-band feel near bounds. Higher values feel stiffer.

**`snap`** — Draggable option: a function or object of functions that receive the post-inertia resting value and return a corrected value (e.g., grid-snapping).

**InertiaPlugin** — Separate Club-tier plugin that adds physics-based throw momentum to Draggable. Required for `inertia: true` to have any effect.

**`gsap.registerPlugin()`** — One-time call that installs a plugin into the GSAP namespace. Required for bundler tree-shaking to work correctly.

**Club GreenSock / Club GSAP** — The paid membership tier that unlocks premium plugins. Exact plugin-to-tier mapping should be verified at gsap.com.

**`draggable.kill()`** — Removes all event listeners and cleans up a Draggable instance. Required in SPAs to prevent listener leaks on unmount.

**`draggable.update()`** — Syncs a Draggable instance's internal position state after the element has been moved programmatically via GSAP.

---

## Going Deeper

**Flip + scroll**: Try feeding a Flip timeline into a ScrollTrigger with `scrub: true`. The card reorder becomes a scroll-driven layout morph — a technique common on portfolio sites.

**MotionPath + draw-on**: Animate `stroke-dashoffset` on the path element in sync with the token's `motionPath` progress so the track appears to draw itself as the element travels along it. Combine both in a single timeline.

**Draggable + Flip**: When a dragged element is dropped into a new container, call `Flip.getState()` before the DOM reparenting and `Flip.from()` immediately after. The result is a drag-and-drop reorder where items animate naturally into their new slots — the interaction pattern used in kanban boards and list builders.

**InertiaPlugin deep dive**: If you have Club access, InertiaPlugin exposes a physics solver you can use independently of Draggable — for spinning wheels, elastic sliders, or any element you want to decelerate with realistic momentum.

**gsap.utils**: Explore the full `gsap.utils` namespace. It contains `shuffle`, `clamp`, `mapRange`, `interpolate`, `toArray`, and more — small utilities that eliminate a lot of boilerplate in plugin-heavy code.

**Rung 10 bridge**: You now have a toolkit that can handle almost any animation problem. The final rung asks: how do you build a *system* out of these tools? Lesson 10 covers `gsap.context` for lifecycle-safe scoping and teardown, a shared motion language across a product, and coordination strategies when dozens of timelines and ScrollTriggers coexist in a framework-based app. The move from "I can animate anything" to "our team animates consistently and safely" is what separates expert from master.
