# Your First Tween and How GSAP Sees Properties
> **Animation is interpolation**: a tween is nothing more than an instruction to move a numeric value from A to B over time — GSAP handles the math, the timing, and the rendering.

**Tier:** Beginner  ·  **Lesson handle:** Animate a single card from off-screen to its resting position using `gsap.from`, then reproduce the same motion with `gsap.to` and `gsap.fromTo`, and explain out loud why `fromTo` exists.

---

## Intuition

Picture a director on a film set. She doesn't draw every frame herself — she tells the actor: *"Start off-stage left, walk to the mark in the center, take two seconds, ease into it."* That single instruction is enough. The crew handles the frames.

A **tween** is exactly that instruction. You tell GSAP:

- **Who** to animate (the target — a DOM element, an object, anything)
- **What** to change (the properties — x position, opacity, color, volume, a made-up number)
- **How long** it takes (duration)
- **How it feels** (easing — covered fully in L02)
- **Any other timing details** (delay, repeat, callbacks)

GSAP then plays every frame between your start state and your end state, updating the target's properties on each tick. You never write `requestAnimationFrame`. You never manually lerp. You just describe the destination, and GSAP drives there.

The deeper intuition: GSAP doesn't care whether it's animating a CSS property, a canvas context variable, a JavaScript object field, or a WebGL uniform. If it's numeric and GSAP can read and write it, GSAP can tween it. This is the property model — and it's what separates GSAP from CSS animations, which are fundamentally CSS-only.

---

## What's Actually Happening

### The three tween factories

GSAP exposes three functions for creating tweens. They share an identical signature except for which end of the journey you're describing.

```js
gsap.to(target, vars)
gsap.from(target, vars)
gsap.fromTo(target, fromVars, toVars)
```

**`gsap.to`** — the most common. You describe the *end state*. GSAP reads the current state of the target at the moment the tween starts, and interpolates toward your declared values.

```js
// The card is currently at its resting position.
// Animate it to x:0, opacity:1.
gsap.to(".card", { x: 0, opacity: 1, duration: 0.6 });
```

**`gsap.from`** — you describe the *start state*. GSAP reads the current state as the *destination* and starts from your declared values instead. This is the "enter from off-screen" pattern.

```js
// The card is already at its resting position in CSS.
// Start it at x:-200, opacity:0 and animate to where it currently sits.
gsap.from(".card", { x: -200, opacity: 0, duration: 0.6 });
```

**`gsap.fromTo`** — you declare *both* ends explicitly. GSAP ignores whatever the current state is and uses only what you provide. This is the most deterministic of the three.

```js
gsap.fromTo(".card",
  { x: -200, opacity: 0 },   // fromVars — explicit start
  { x: 0,    opacity: 1, duration: 0.6 }  // toVars — explicit end
);
```

### Why does `fromTo` exist if `from` can do the same thing?

`gsap.from` reads the target's *live* state at tween-start time to determine the destination. That's usually fine — but it can bite you in two situations:

1. **The element's state was already changed by a previous animation.** If another tween moved the card to `x: 50` before yours fires, `gsap.from` will animate *toward* `x: 50`, not toward `x: 0`. Surprise.
2. **You're inside a timeline with a delay, and properties may have shifted by the time the tween starts.** The "destination" you expected may no longer be the live state.

`gsap.fromTo` removes that uncertainty entirely — both endpoints are declared in code and cannot drift. For complex, repeating, or multi-step sequences, prefer `fromTo` any time both endpoints matter to correctness.

### The `vars` object — your single configuration surface

Every option you'll ever pass to a tween lives in the `vars` object (or `toVars` for `fromTo`). GSAP inspects this object and routes each key either to a property it will interpolate, or to a special control parameter it recognizes.

**Properties to animate** — any key that matches a DOM property, CSS variable, SVG attribute, or plain JS object field:

```js
{ x: 100, opacity: 0.5, rotation: 45, scaleX: 1.2 }
```

**Special control keys** — recognized by GSAP and not interpolated as properties:

| Key | What it does |
|---|---|
| `duration` | Length of the tween in seconds (default: 0.5) |
| `delay` | Seconds to wait before starting |
| `ease` | Easing function — "power2.out", "bounce.in", etc. |
| `repeat` | How many times to repeat (-1 = infinite) |
| `yoyo` | If true, alternates direction on each repeat |
| `stagger` | Per-element delay when target is an array (L04) |
| `onComplete` | Callback fired when the tween finishes |
| `onStart` | Callback fired when the tween begins |
| `onUpdate` | Callback fired on every frame |
| `id` | A string id so you can retrieve the tween later |
| `paused` | If true, tween starts paused |

You'll use `duration`, `ease`, and `delay` on almost every tween you write. The rest you'll reach for situationally.

### How GSAP reads and writes properties — the unified property model

This is the part most beginners don't fully appreciate, and it's what makes GSAP dramatically more powerful than CSS animations.

When you write `{ x: -200 }`, GSAP doesn't produce `left: -200px`. It writes to the element's `transform` matrix via its own transform cache. This means:

- `x` and `y` map to `translateX` / `translateY` in the transform string — but GSAP manages them as independent values, so animating `x` doesn't clobber a `rotation` you set separately.
- `rotation`, `rotationX`, `rotationY`, `skewX`, `skewY`, `scaleX`, `scaleY`, `scale` all live in the same transform without interfering with each other.
- CSS properties that are *not* transforms — like `opacity`, `backgroundColor`, `borderRadius`, `fontSize` — are handled by GSAP's CSS plugin, which is included automatically in the browser build.
- For SVG elements, GSAP can animate SVG attributes like `cx`, `cy`, `r`, `strokeWidth`, etc.
- For plain JavaScript objects (not DOM elements at all), GSAP animates the object's numeric fields directly — useful for canvas rendering, audio parameters, Three.js uniforms, and more.

The key rule: **if it's numeric and you can name it, GSAP can tween it.** The target doesn't have to be a DOM element.

### Targets — who GSAP animates

The first argument to any tween factory is the target. GSAP accepts:

- **A CSS selector string**: `".card"`, `"#hero"`, `"nav > ul > li"` — GSAP queries the DOM and resolves all matching elements. If multiple elements match, they all animate identically (for per-element staggering, see L04).
- **A DOM element reference**: `document.querySelector(".card")`, a React ref's `.current`, etc.
- **An array of elements or selectors**: `[el1, el2, ".card"]` — GSAP flattens and animates all of them.
- **A plain JavaScript object**: `{ volume: 0 }` — GSAP tweens the object's properties, and you read the updated value yourself each frame via `onUpdate`.

### Units and defaults

GSAP uses **pixels** for positional properties (`x`, `y`) by default. You can override with string values:

```js
gsap.to(".card", { x: "50%", duration: 1 });       // percentage of element width
gsap.to(".card", { x: "10vw", duration: 1 });       // viewport units
gsap.to(".card", { top: "2rem", duration: 1 });     // rem (CSS property, not transform)
```

For transforms (`x`, `y`, `rotation`, `scale`, etc.), always prefer the GSAP shorthand over the raw CSS `transform` string — it's cleaner and GSAP manages the compositing correctly.

---

## The Workflow (copy this)

This is the exact sequence to follow every time you write a new GSAP tween from scratch.

**1. Load GSAP.**

For quick experiments, use the CDN:

```html
<script src="https://cdn.jsdelivr.net/npm/gsap/dist/gsap.min.js"></script>
```

For a real project, install via npm and import:

```js
import gsap from "gsap";
```

Check the GSAP docs for the current package name and version — it changes occasionally.

**2. Set up the element's resting (final) state in CSS.**

Don't use CSS to hide or offset the element for animation purposes. Let CSS define where the element *belongs* when everything is settled. GSAP will handle where it starts.

```css
.card {
  width: 280px;
  padding: 24px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 24px rgba(0,0,0,0.1);
  /* No transform or opacity here — GSAP owns those during animation */
}
```

**3. Select your target.**

Decide whether to use a selector string or a direct element reference. For simple cases, selector strings are fine. For React / Vue / Svelte components, use refs so you're not relying on class names surviving a build.

**4. Choose your factory.**

- Use `gsap.from` when: the element is already at its final position in CSS, and you just want it to *arrive* from somewhere.
- Use `gsap.to` when: the element is at a known start state and you're driving it somewhere.
- Use `gsap.fromTo` when: you need to be explicit about both ends, or when the tween may fire at an unpredictable time.

**5. Build the `vars` object incrementally.**

Start with just `duration` and the property you care about. Confirm it works. Then add `ease`, then `delay`, then callbacks. Don't write a 12-property vars object on the first try.

```js
// Step 1 — does the motion happen at all?
gsap.from(".card", { x: -200, duration: 0.6 });

// Step 2 — add opacity
gsap.from(".card", { x: -200, opacity: 0, duration: 0.6 });

// Step 3 — tune the feel
gsap.from(".card", { x: -200, opacity: 0, duration: 0.6, ease: "power2.out" });
```

**6. Verify in the browser.**

Open DevTools. Check the element's computed styles during the animation. If something looks wrong, add an `onUpdate` callback and log the tweened value:

```js
gsap.from(".card", {
  x: -200,
  duration: 0.6,
  onUpdate() { console.log(gsap.getProperty(".card", "x")); }
});
```

---

## Produce the Artifact

Here is the complete HTML file to build and study. Your task is to:

1. Read through the skeleton.
2. Fill in the three commented sections — one for `gsap.from`, one for `gsap.to`, one for `gsap.fromTo`.
3. Toggle between them (comment out two, run one) and observe that the visual result is identical.
4. Then answer the reflection question at the bottom out loud or in writing.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>L01 — First Tween</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      background: #f0f4f8;
      font-family: system-ui, sans-serif;
    }

    .card {
      width: 280px;
      padding: 32px 24px;
      background: white;
      border-radius: 16px;
      box-shadow: 0 8px 32px rgba(0, 0, 0, 0.12);
      text-align: center;
    }

    .card h2 {
      margin: 0 0 8px;
      font-size: 1.4rem;
      color: #1a202c;
    }

    .card p {
      margin: 0;
      color: #718096;
      font-size: 0.95rem;
    }
  </style>
</head>
<body>

  <div class="card">
    <h2>Hello, GSAP</h2>
    <p>This card entered from off-screen.</p>
  </div>

  <!-- Load GSAP — check cdn.jsdelivr.net/npm/gsap for the current URL -->
  <script src="https://cdn.jsdelivr.net/npm/gsap/dist/gsap.min.js"></script>

  <script>
    // -------------------------------------------------------
    // ATTEMPT 1: gsap.from
    //
    // The card's resting position is defined by CSS (centered).
    // Tell GSAP where to START from, and it figures out the end.
    //
    // YOUR CODE HERE:
    // gsap.from(".card", { ... });
    // -------------------------------------------------------


    // -------------------------------------------------------
    // ATTEMPT 2: gsap.to
    //
    // For this to work, you need to set the card's initial state
    // in CSS or with a gsap.set() call before the tween fires.
    // Then drive it TO its resting position.
    //
    // Hint: add this above your tween —
    //   gsap.set(".card", { x: -200, opacity: 0 });
    //
    // YOUR CODE HERE:
    // gsap.to(".card", { ... });
    // -------------------------------------------------------


    // -------------------------------------------------------
    // ATTEMPT 3: gsap.fromTo
    //
    // Declare both start and end explicitly. No live-state reading.
    //
    // YOUR CODE HERE:
    // gsap.fromTo(".card", { ... }, { ... });
    // -------------------------------------------------------


    /*
      REFLECTION:
      All three produce the same visual result. So why does fromTo exist?

      Write one or two sentences here (as a comment) explaining:
      - What could go wrong if you used gsap.from inside a function that
        fires multiple times, and a previous animation had already moved
        the card to a different position?
    */
  </script>

</body>
</html>
```

### Reference solution

Once you have attempted it yourself, compare against this:

```js
// ATTEMPT 1 — gsap.from
gsap.from(".card", {
  x: -200,
  opacity: 0,
  duration: 0.7,
  ease: "power2.out"
});

// ATTEMPT 2 — gsap.to (requires pre-setting the start state)
gsap.set(".card", { x: -200, opacity: 0 });
gsap.to(".card", {
  x: 0,
  opacity: 1,
  duration: 0.7,
  ease: "power2.out"
});

// ATTEMPT 3 — gsap.fromTo
gsap.fromTo(
  ".card",
  { x: -200, opacity: 0 },
  { x: 0, opacity: 1, duration: 0.7, ease: "power2.out" }
);
```

All three produce an identical slide-in. The difference is entirely in *which values you manage explicitly versus let GSAP infer*.

---

## Pitfalls

### 1. Using `left`/`top` instead of `x`/`y`

**Mistake:**
```js
gsap.from(".card", { left: "-200px", duration: 0.6 });
```

**Problem:** `left` and `top` are CSS layout properties that trigger browser reflow on every frame. This is expensive and causes jank. They also only work if the element has `position: relative/absolute/fixed`.

**Fix:** Use `x` and `y` (which map to `translateX` / `translateY`) for all positional animation. They are compositor-friendly and require no layout recalculation.

```js
gsap.from(".card", { x: -200, duration: 0.6 });
```

---

### 2. Setting animation-related styles in CSS, then fighting GSAP

**Mistake:** Writing `opacity: 0` in your CSS stylesheet on an element you plan to animate in. The element starts invisible in all browsers, even before JavaScript loads. But worse — when GSAP reads the "current state" for a `gsap.to`, it reads `opacity: 0` and tries to animate *to* your declared value, not from zero.

**Fix:** Let CSS own only the element's *final, resting* appearance. Use GSAP (or `gsap.set`) to manage any pre-animation state. If you need the element invisible before JS loads (to avoid a flash), apply the hiding class from JavaScript itself:

```js
// Hide before GSAP takes over
document.querySelector(".card").style.opacity = "0";

// Then animate in
gsap.to(".card", { opacity: 1, x: 0, duration: 0.6, delay: 0.1 });
```

Or use `gsap.set` which applies values instantly with no interpolation:

```js
gsap.set(".card", { opacity: 0, x: -200 });
gsap.to(".card", { opacity: 1, x: 0, duration: 0.6 });
```

---

### 3. Forgetting `duration` and being confused by instant changes

**Mistake:**
```js
gsap.to(".card", { x: 100, opacity: 0.5 });
```

**Problem:** GSAP's default duration is 0.5 seconds — short enough that beginners sometimes think nothing happened, especially if they're looking at the wrong element.

**Fix:** Always specify `duration` explicitly while learning. It makes your intent clear and makes debugging easier.

```js
gsap.to(".card", { x: 100, opacity: 0.5, duration: 1 });
```

---

### 4. Targeting a selector that matches nothing

**Mistake:**
```js
gsap.from(".crd", { x: -200, duration: 0.6 }); // typo — class is "card"
```

**Problem:** GSAP will silently do nothing. No error is thrown. This is a common source of "why isn't it animating?" confusion.

**Fix:** Before writing the tween, verify your selector in the DevTools console:

```js
document.querySelectorAll(".card") // Should return NodeList with your element
```

If it returns an empty NodeList, fix the selector first.

---

### 5. Running GSAP before the DOM is ready

**Mistake:**
```html
<script>
  gsap.from(".card", { x: -200, duration: 0.6 }); // .card doesn't exist yet
</script>
<div class="card">...</div>
```

**Problem:** The script runs before the element is parsed, so GSAP finds nothing.

**Fix:** Either put your script tag at the bottom of `<body>` (after all elements), or wrap in a `DOMContentLoaded` listener:

```js
document.addEventListener("DOMContentLoaded", () => {
  gsap.from(".card", { x: -200, duration: 0.6 });
});
```

In modern frameworks (React, Vue, Svelte), run GSAP inside the component's mount lifecycle hook (`useEffect`, `onMounted`, `onMount`) for the same reason.

---

### 6. Confusing `gsap.from` in repeated contexts

**Mistake:**
```js
function animateCard() {
  gsap.from(".card", { x: -200, opacity: 0, duration: 0.6 });
}
// Called multiple times. Each time, GSAP reads the card's *current* position
// as the destination — but the card might be mid-animation.
```

**Problem:** If a previous tween moved the card to `x: 80`, calling `gsap.from` again will animate FROM `x: -200` TO `x: 80`, not to `x: 0`. The destination drifts.

**Fix:** Use `gsap.fromTo` so both endpoints are pinned:

```js
function animateCard() {
  gsap.fromTo(".card",
    { x: -200, opacity: 0 },
    { x: 0, opacity: 1, duration: 0.6 }
  );
}
```

---

## Terms Used

**Tween**
A single animation instruction that interpolates one or more properties on a target from a start value to an end value over a specified duration. The word comes from "in-between" — the frames between keyframes that animators once drew by hand.

**Target**
The thing being animated. Can be a CSS selector string, a DOM element, an array of elements, or a plain JavaScript object.

**`vars` object**
The configuration object passed to any tween factory. Contains both the properties to animate (e.g., `x`, `opacity`) and GSAP control parameters (e.g., `duration`, `ease`, `delay`). It is the single surface through which you configure a tween.

**`gsap.to`**
Tween factory that animates *to* the declared values from the target's current live state.

**`gsap.from`**
Tween factory that animates *from* the declared values to the target's current live state. Useful for entrance animations when the element is already at its resting position.

**`gsap.fromTo`**
Tween factory that requires explicit start *and* end values. The most deterministic of the three; ignores the element's live state entirely.

**`gsap.set`**
Instantly applies property values to a target with no interpolation. Equivalent to a zero-duration tween. Useful for setting up initial state before a `gsap.to`.

**Duration**
The length of the tween in seconds. Controlled via the `duration` key in `vars`. Defaults to 0.5 — always set it explicitly while learning.

**Delay**
The number of seconds GSAP waits after the tween is created before it starts playing. Set via the `delay` key in `vars`.

**Property model**
GSAP's internal system for reading and writing properties across DOM elements, SVG, and plain JS objects through a unified interface. This is why GSAP can animate CSS transforms, SVG attributes, and arbitrary object fields using the same API.

**Transform shorthand**
GSAP's named aliases for CSS transform components: `x`, `y`, `rotation`, `scale`, `scaleX`, `scaleY`, `skewX`, `skewY`, `rotationX`, `rotationY`. Always prefer these over raw `transform` strings.

**`gsap.getProperty`**
A utility that reads a single current property value from a target — useful for debugging and for reading tweened values in `onUpdate` callbacks.

---

## Going Deeper

You now have the core vocabulary: tween factories, the `vars` object, the property model. Every GSAP API you encounter from here forward is a variation on these primitives.

**Study next:**

- **GSAP Ease Visualizer** (gsap.com/docs/v3/Eases) — Interactive tool that lets you preview every named ease and its curve. Bookmark it; you will use it constantly.
- **`gsap.set`** — Read the brief docs entry. It's the same as a zero-duration tween and you'll reach for it constantly to snap elements to a starting position before an animation.
- **The GSAP Cheat Sheet** — The official quick-reference covers all special `vars` keys in one place.

**Bridge to L02 (Easing: The Feel of Motion):**
You've been writing `ease: "power2.out"` without knowing what it means. In the next lesson you'll learn the named ease families, what the `in` / `out` / `inOut` variants communicate emotionally, and how to use the ease visualizer to choose the right feel rather than guessing. Easing is what separates animation that *feels right* from animation that merely *moves*.
