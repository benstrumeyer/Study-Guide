# Performance: Animating With the Browser, Not Against It
> **Compositor vs. main thread**: the browser has a fast lane for certain properties — learn to stay in it

**Tier:** Advanced  ·  **Lesson handle:** Profile a janky scroll-driven animation, identify the expensive properties causing paint/layout, refactor it onto transform/opacity with a `quickTo`-driven pointer follower, and show a before/after frame-time improvement in the performance panel.

---

## Intuition

Picture a restaurant kitchen. There is one head chef — the browser's main thread — who handles every order that comes in: parse HTML, run JavaScript, recalculate styles, do layout, and paint pixels. When that chef is busy, everything stalls. Tables wait. Food gets cold.

Now imagine a dedicated expediter whose only job is to slide finished plates out to tables. That is the compositor thread. It does not cook; it just moves plates. And it is very, very fast.

Certain CSS properties — `transform` and `opacity` being the two canonical ones — are handled entirely by the expediter. Once the layer is painted and uploaded to the GPU, changing `transform` or `opacity` never sends work back to the head chef. The compositor can recompose layers on its own, often hitting 60 fps or more even when the main thread is under load.

Every other visual property — `width`, `height`, `top`, `left`, `background-color`, `box-shadow`, `font-size`, `padding`, `margin` — makes the head chef stop what they are doing, recalculate how everything on the page fits together (layout), and repaint pixels (paint). Do that 60 times a second and you will feel every dropped frame.

GSAP is fast for two reasons. First, it nudges you toward `transform` and `opacity` through its API design. Second, it runs a single shared `requestAnimationFrame` loop for your entire page, so you never accidentally schedule competing rAF loops. The engine batches all your tweens into one pass per frame. None of this is magic — it is just disciplined cooperation with the browser's own architecture.

---

## What's actually happening

### The rendering pipeline

Every frame the browser renders goes through some or all of these stages, in order:

1. **JavaScript** — your code runs, GSAP applies property values
2. **Style** — computed styles are recalculated
3. **Layout** (also called reflow) — the browser figures out where every box is on the page
4. **Paint** — pixels are drawn into layer bitmaps
5. **Composite** — layer bitmaps are assembled and pushed to the screen

Skipping later stages is always faster. `transform` and `opacity` skip layout and paint entirely — they only trigger composite. Every other geometric or visual property re-triggers layout and/or paint.

```mermaid
flowchart TD
  W["GSAP writes a property value this frame"] --> Q{"transform or opacity?"}
  Q -->|"yes"| C["Composite<br/>(compositor thread only)"]
  Q -->|"no — width, top, left,<br/>background-color, box-shadow, etc."| L["Layout"]
  L --> P["Paint"]
  P --> C
```
*Compositor-only properties skip two of the four pipeline stages; everything else pays for layout and paint on every frame.*

### What triggers what

| Property examples | Triggers |
|---|---|
| `transform`, `opacity` | Composite only |
| `color`, `background-color`, `box-shadow` | Paint + Composite |
| `width`, `height`, `top`, `left`, `margin`, `padding`, `font-size` | Layout + Paint + Composite |

Animating `left` vs. `translateX` is not a stylistic preference — it is a pipeline-depth choice. `left` triggers layout 60 times a second. `translateX` does not.

### Layer promotion and will-change

For the compositor to handle a layer independently, that layer must be promoted out of the default stacking context and uploaded to the GPU as its own texture. The browser promotes layers automatically when it detects that a `transform` or `opacity` animation is active. You can hint it to promote earlier with `will-change: transform` — this tells the browser "this element is about to animate; get the texture ready now."

The cost: every promoted layer consumes GPU memory and increases compositing overhead. Promoting hundreds of elements simultaneously can hurt performance more than the layout thrash you were trying to avoid. Use `will-change` surgically — add it just before an animation starts, remove it when the animation ends.

GSAP's `force3D` option (on by default when animating transforms) triggers layer promotion by applying `translateZ(0)` or `translate3d(0,0,0)` automatically. This is fine for most use cases; just be aware it is happening.

### Layout thrash

Layout thrash is what happens when you mix DOM reads and writes in a loop. Reading `element.offsetWidth` forces the browser to flush any pending style/layout changes so the value is accurate. If you then immediately write a style that changes layout and read again in the next iteration, you force a layout recalculation every single iteration.

```js
// Layout thrash — do not do this
elements.forEach(el => {
  const width = el.offsetWidth; // forces layout flush
  el.style.width = (width * 1.1) + 'px'; // invalidates layout
});
```

The fix is to batch all reads before all writes:

```js
// Batched — layout runs once
const widths = elements.map(el => el.offsetWidth); // all reads
elements.forEach((el, i) => {
  el.style.width = (widths[i] * 1.1) + 'px'; // all writes
});
```

GSAP handles this automatically for properties it controls: it reads initial values once and writes on each rAF tick, never interleaving with your JavaScript reads.

### gsap.ticker — the single shared rAF loop

GSAP owns one `requestAnimationFrame` loop for your entire page. Every tween, timeline, and ScrollTrigger shares it. This matters because `requestAnimationFrame` itself has overhead — if five libraries each register their own rAF loop, you pay that overhead five times and risk them firing in an uncoordinated order.

You can tap into GSAP's loop directly:

```js
gsap.ticker.add((time, deltaTime, frame) => {
  // runs once per frame, in sync with all GSAP animations
  myCustomUpdate(time);
});
```

This is the right way to drive any per-frame logic — pointer tracking, physics integration, canvas updates — because it keeps everything on the same heartbeat.

### quickSetter and quickTo

For high-frequency updates — mouse tracking, scroll listeners, touch events — creating and killing tweens on every event is wasteful. Each tween allocation creates a new object, initializes defaults, and registers with the ticker. If a user moves their mouse 200 times a second, 200 tween objects per second is unnecessary garbage.

`gsap.quickSetter` creates a highly optimized setter function for a single property on a single target. It skips tween allocation entirely and applies the value directly through GSAP's render pipeline on the next tick:

```js
const setX = gsap.quickSetter('#cursor', 'x', 'px');
const setY = gsap.quickSetter('#cursor', 'y', 'px');

window.addEventListener('mousemove', e => {
  setX(e.clientX);
  setY(e.clientY);
});
```

`gsap.quickTo` (added in GSAP 3.10) goes further — it gives you a quickSetter but with easing and duration, so values are interpolated smoothly rather than snapping. It is the correct primitive for a smooth cursor follower:

```js
const moveX = gsap.quickTo('#follower', 'x', { duration: 0.3, ease: 'power3' });
const moveY = gsap.quickTo('#follower', 'y', { duration: 0.3, ease: 'power3' });

window.addEventListener('mousemove', e => {
  moveX(e.clientX);
  moveY(e.clientY);
});
```

Every call to `moveX` or `moveY` updates the destination of a single persistent tween rather than spawning a new one. Zero garbage, zero allocation on each event.

### Profiling: how to actually see the problem

Open Chrome DevTools (or Firefox's performance tools — the concepts are identical). The Performance panel records a timeline of every main-thread activity including JavaScript execution, style recalculation, layout, paint, and compositing.

The key column to watch is the frame chart at the top. Each bar is one frame. A frame that exceeds your target frame time (16.7 ms for 60 fps) is colored red or yellow. Click it. Below you will see a flame chart of what consumed time inside that frame. A tall purple "Layout" block is a reflow. A tall green "Paint" block is pixel painting. If those blocks are wide and repeating every frame, you are triggering layout or paint in your animation loop.

The Layers panel (accessible from the three-dot menu in DevTools) shows you which elements are promoted to their own compositor layers and how much GPU memory they consume. Too many layers and you will see composite time grow.

---

## The workflow (copy this)

This is the procedure to take a janky animation and make it fast. Follow it in order.

**1. Record a baseline.**
Open DevTools > Performance. Enable "Screenshots" and "Web Vitals." Click Record, interact with the janky animation for 3–5 seconds, click Stop. Note the worst frame times and what categories (Layout, Paint, Composite, JS) are eating them.

**2. Identify the offending properties.**
In the Summary panel at the bottom, look at the breakdown: purple = rendering (layout + style), green = painting, yellow = scripting. Click individual frames in the flame chart. Find the function calls or property names driving the expensive work.

**3. Replace layout-triggering properties.**
Audit every property being animated. Substitute:
- `left` / `right` / `top` / `bottom` → `x` / `y` (GSAP's shorthand for `translateX` / `translateY`)
- `width` / `height` → `scaleX` / `scaleY` (be careful about how scale affects children and text)
- Avoid animating `margin`, `padding`, `font-size`, `border-width`

**4. Replace paint-triggering properties.**
- `background-color` changes on every frame → pre-bake into two states and fade between them using `opacity` on overlay elements
- `box-shadow` → fake with a pre-rendered pseudo-element and animate its `opacity`
- `filter` (blur, drop-shadow) → expensive; animate sparingly and prefer CSS transitions for simple cases

**5. Apply will-change surgically.**
For elements that animate on user interaction (hover, scroll-in), add `will-change: transform` just before the animation starts and remove it in the `onComplete`:

```js
gsap.to(card, {
  x: 40,
  duration: 0.4,
  onStart() { card.style.willChange = 'transform'; },
  onComplete() { card.style.willChange = 'auto'; }
});
```

Do not set `will-change` globally in CSS on many elements. Check the Layers panel to confirm you have not promoted hundreds of layers unnecessarily.

**6. Move high-frequency updates to quickTo / quickSetter.**
Any property updated from a `mousemove`, `scroll`, or `touchmove` listener belongs in a quickSetter or quickTo, not a `gsap.to` called on every event.

**7. Drive per-frame logic through gsap.ticker.**
Any custom per-frame code (canvas drawing, physics, manual interpolation) should be added to `gsap.ticker.add()` rather than registering a competing rAF.

**8. Record an after profile.**
Repeat step 1. Compare frame times. Look specifically for the disappearance of Layout and Paint blocks from the frame detail.

---

## Produce the artifact

Below is a complete before/after example. The "before" version animates `top`/`left` in response to mouse movement, causing layout thrash on every frame. The "after" version uses `transform` via `quickTo` and is compositor-only.

### The HTML scaffold

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L07 — Performance Demo</title>
  <style>
    body { margin: 0; background: #0d0d0d; height: 200vh; overflow-x: hidden; }

    /* Shared cursor follower styles */
    .follower {
      position: fixed;
      width: 40px;
      height: 40px;
      border-radius: 50%;
      border: 2px solid #7df9ff;
      pointer-events: none;
      /* DO NOT set will-change here globally */
    }

    /* A grid of cards to animate on scroll — our "janky" demo elements */
    .card-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 24px;
      padding: 80px 40px;
    }
    .card {
      height: 180px;
      background: #1a1a2e;
      border-radius: 12px;
    }
  </style>
</head>
<body>

  <div class="follower" id="follower"></div>

  <div class="card-grid">
    <!-- generate 16 cards -->
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
    <div class="card"></div>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/ScrollTrigger.min.js"></script>
  <script>
    gsap.registerPlugin(ScrollTrigger);

    // ─────────────────────────────────────────────
    // BEFORE: janky cursor follower
    // Updates top/left on every mousemove → layout every frame
    // ─────────────────────────────────────────────
    /*
    const follower = document.getElementById('follower');
    window.addEventListener('mousemove', e => {
      // This spawns a new tween on every event — allocates garbage
      gsap.to(follower, {
        top: e.clientY - 20,
        left: e.clientX - 20,
        duration: 0.3
      });
    });
    */

    // ─────────────────────────────────────────────
    // AFTER: compositor-only cursor follower
    // Uses quickTo → transform only → no layout, no paint
    // ─────────────────────────────────────────────
    const follower = document.getElementById('follower');

    // Set initial position via transform so the element starts on the
    // compositor layer from the beginning — no left/top involved at all.
    gsap.set(follower, { xPercent: -50, yPercent: -50 });

    const moveX = gsap.quickTo(follower, 'x', { duration: 0.35, ease: 'power2.out' });
    const moveY = gsap.quickTo(follower, 'y', { duration: 0.35, ease: 'power2.out' });

    window.addEventListener('mousemove', e => {
      moveX(e.clientX);
      moveY(e.clientY);
    });

    // ─────────────────────────────────────────────
    // BEFORE: cards animate width and box-shadow on scroll
    // → layout + paint every frame
    // ─────────────────────────────────────────────
    /*
    document.querySelectorAll('.card').forEach(card => {
      gsap.fromTo(card,
        { width: '60%', boxShadow: '0 0 0px rgba(125,249,255,0)' },
        {
          width: '100%',
          boxShadow: '0 0 40px rgba(125,249,255,0.6)',
          scrollTrigger: {
            trigger: card,
            start: 'top 85%',
            end: 'top 40%',
            scrub: true
          }
        }
      );
    });
    */

    // ─────────────────────────────────────────────
    // AFTER: cards animate scaleX and opacity (+ a pseudo-glow via opacity)
    // → compositor only, no layout, no paint per frame
    // ─────────────────────────────────────────────
    document.querySelectorAll('.card').forEach(card => {
      // The glow effect is baked as a CSS box-shadow on a ::before pseudo-element
      // (set in CSS, not animated). We animate only opacity of the card itself
      // to reveal the glow — paint happens once, composite handles the rest.

      gsap.fromTo(card,
        { scaleX: 0.75, opacity: 0 },
        {
          scaleX: 1,
          opacity: 1,
          ease: 'power2.out',
          scrollTrigger: {
            trigger: card,
            start: 'top 85%',
            end: 'top 40%',
            scrub: true
          }
        }
      );
    });

    // ─────────────────────────────────────────────
    // Bonus: custom per-frame logic via gsap.ticker
    // instead of a competing rAF loop
    // ─────────────────────────────────────────────
    let frameCount = 0;
    const counterEl = document.createElement('div');
    counterEl.style.cssText = 'position:fixed;top:12px;left:12px;color:#7df9ff;font:12px monospace;';
    document.body.appendChild(counterEl);

    gsap.ticker.add(() => {
      // Shared tick — no extra rAF cost
      frameCount++;
      counterEl.textContent = `frame ${frameCount}`;
    });
  </script>
</body>
</html>
```

### What to observe in DevTools after each version

**With the "before" code uncommented:**
1. Open DevTools > Performance, record 5 seconds of mouse movement.
2. In the flame chart, click any active frame. Look for purple "Recalculate Style" + "Layout" blocks repeating.
3. Note frame times — on a mid-range laptop you may see frames at 20–30 ms, well over the 16.7 ms budget.

**With the "after" code:**
1. Repeat the recording.
2. Layout blocks disappear. You should see only a thin composite call.
3. Frame times drop, often to 2–4 ms for the cursor update alone, leaving the rest of the frame budget free.

---

## Pitfalls

### Pitfall 1: Animating `top`/`left` instead of `x`/`y`

**Mistake:** Using `gsap.to(el, { top: 100, left: 200 })` because it feels more intuitive — "I want it 100px from the top."

**Why it hurts:** `top` and `left` are layout properties. Changing them on every frame forces a layout recalculation per frame.

**Fix:** Use `gsap.to(el, { y: 100, x: 200 })`. GSAP's `x` and `y` are shorthands for `translateX` and `translateY`. Same visual result, compositor-only cost.

One exception: if the element uses `position: static` (not positioned), transforms still work, but verify visually that the result is what you intend. Elements that are absolutely positioned from a different origin may need a `gsap.set` to establish the initial position via transform before you start animating.

---

### Pitfall 2: Blanketing everything with `will-change`

**Mistake:**
```css
* { will-change: transform; }
/* or */
.card { will-change: transform; } /* applied to 200 cards */
```

**Why it hurts:** Each `will-change` element is promoted to its own GPU layer immediately and stays there. If you have many elements, you exhaust GPU memory, increase compositing time, and can actually make the page slower than without any promotion at all. The Layers panel will show hundreds of tiny textures.

**Fix:** Apply `will-change` transiently — add it in `onStart`, remove it in `onComplete`. Or use GSAP's `force3D: true` on the tween itself, which scopes the promotion to the tween's active duration.

---

### Pitfall 3: Calling `gsap.to` inside a mousemove or scroll listener

**Mistake:**
```js
window.addEventListener('mousemove', e => {
  gsap.to('#cursor', { x: e.clientX, y: e.clientY, duration: 0.2 });
});
```

**Why it hurts:** This creates a new tween object on every mouse event. At 120 Hz, that is 120 tween allocations per second. Each tween goes through GSAP's full initialization path. The garbage collector eventually runs and causes frame drops (GC pauses).

**Fix:** Use `gsap.quickTo` (with duration/easing) or `gsap.quickSetter` (instantaneous). These reuse a single internal structure rather than allocating new ones.

---

### Pitfall 4: Running per-frame logic in a separate `requestAnimationFrame`

**Mistake:**
```js
function tick() {
  doSomething();
  requestAnimationFrame(tick);
}
requestAnimationFrame(tick);
```

**Why it hurts:** You now have two rAF loops — GSAP's and yours. They may fire in different orders relative to each other, causing one-frame lag between animation state and your logic. They also double the rAF callback overhead.

**Fix:**
```js
gsap.ticker.add(() => {
  doSomething();
});
```

Now your logic fires in the same tick as GSAP's renders, in the right order.

---

### Pitfall 5: Animating `filter` on every frame without awareness of the cost

**Mistake:**
```js
gsap.to(el, { filter: 'blur(10px)', scrollTrigger: { scrub: true } });
```

**Why it hurts:** `filter` (blur in particular) triggers paint. It does not trigger layout, but painting a blurred layer is expensive — the blur kernel must sample many surrounding pixels. Scrubbing this on scroll means painting every frame.

**Fix:** If the blur is a reveal effect (blurred → sharp), consider whether you can achieve the illusion with an opacity transition instead. If blur is essential, minimize the size of the affected element and test on target hardware. You can also animate a CSS `backdrop-filter` on a pseudo-element overlay and fade it with `opacity`, which reduces the painted area.

---

### Pitfall 6: Forgetting that `scaleX`/`scaleY` affects children

**Mistake:** Replacing `width` animation with `scaleX` without considering that text inside the element will also stretch.

**Why it hurts:** Scaling a card with text produces visually distorted type.

**Fix:** For elements with text content, prefer `clipPath` animation or structure the animation so the text element is a sibling, not a child, of the scaled container. Alternatively, counter-scale the text: if the container scales to `0.5` on X, the text gets `scaleX(2)` to compensate. Or simply accept opacity-only animations for text-heavy cards.

---

### Pitfall 7: Reading layout-triggering properties inside a GSAP callback

**Mistake:**
```js
gsap.ticker.add(() => {
  const rect = el.getBoundingClientRect(); // forces layout flush
  gsap.set(other, { x: rect.left });
});
```

**Why it hurts:** `getBoundingClientRect()`, `offsetWidth`, `offsetHeight`, `scrollTop` — all force the browser to flush pending style/layout changes before returning an accurate value. If you call these inside your tick function after GSAP has written transform values, you force a layout recalculation mid-frame.

**Fix:** If you must read layout values at runtime, do so before GSAP writes, or cache the values in a separate event listener that runs outside the rAF loop (e.g., a `ResizeObserver` callback).

---

## Terms used

**Compositor thread**
A browser thread separate from the main thread whose only job is to assemble pre-painted GPU layer bitmaps and push them to the screen. Animations that only require compositing never block the main thread.

**Layout (reflow)**
The browser stage where it calculates the position and size of every box on the page. Triggered by changes to geometric CSS properties. Expensive because it is synchronous and cascading — changing one element can invalidate the layout of many others.

**Paint**
The browser stage where it rasterizes (draws into bitmaps) the pixels for one or more layers. Triggered by changes to visual properties like `background-color`, `box-shadow`, and `filter`. Less expensive than layout, but still requires CPU work proportional to the painted area.

**Compositor-only properties**
`transform` and `opacity`. Changes to these properties, on a promoted layer, skip layout and paint and are handled entirely by the compositor thread. The gold standard for smooth animation.

**Layer promotion**
The act of moving a DOM element out of the default stacking context into its own GPU texture. Enables compositor-only updates. Triggered automatically by `transform`/`opacity` animations, or hinted explicitly with `will-change`.

**will-change**
A CSS property that hints to the browser that an element is likely to be animated, prompting early layer promotion. Should be applied transiently (just before animation, removed after) and to specific elements only.

**force3D**
A GSAP tween option (default: `'auto'`) that controls whether GSAP appends `translateZ(0)` to promote an element to a compositor layer during the animation. When `'auto'`, GSAP promotes the element for the duration of the animation and demotes it afterward.

**gsap.ticker**
GSAP's shared `requestAnimationFrame` loop. All tweens, timelines, ScrollTriggers, and custom per-frame callbacks share one heartbeat. Reduces rAF overhead and keeps animation state synchronized.

**gsap.quickSetter**
A factory that returns a highly optimized setter function for one property on one target. Applies values on the next GSAP tick without allocating a full tween object. Ideal for instantaneous high-frequency updates (raw mouse position).

**gsap.quickTo**
Like `quickSetter` but with duration and easing — updates the destination of a persistent internal tween on each call. Ideal for smoothly-interpolated high-frequency updates (cursor followers, spring-like tracking).

**Layout thrash**
The performance anti-pattern of interleaving DOM reads and writes inside a loop, forcing the browser to repeatedly flush and recalculate layout. Avoided by batching all reads before all writes.

**GC pause (garbage collection pause)**
A momentary halt in JavaScript execution while the engine reclaims memory from objects that are no longer referenced. In animation, frequent object allocation (new tweens per event) causes more frequent GC runs, which appear as random frame drops.

**Frame time**
The time in milliseconds to render a single frame. At 60 fps the budget is ~16.7 ms. Frames that exceed this budget appear as jank (dropped frames, stuttering). Visible in the DevTools Performance panel as red-tipped bars.

---

## Going deeper

The concepts in this lesson compound when combined:

- **Scroll and performance**: ScrollTrigger's `scrub` mode drives an animation from the scroll position, meaning any paint or layout cost you trigger is paid on every scroll tick, not once. This is why the cards-on-scroll example earlier in the guide are the most common source of scroll jank. Apply this lesson's principles there first.

- **The Layers panel**: spend time in DevTools > More tools > Layers after you add any `will-change` declarations. Watch GPU memory. If you see hundreds of layers or GPU memory climbing past a few hundred MB, you have over-promoted.

- **FLIP technique**: sometimes you genuinely need to animate a layout change — an element changing size, position, or parent. The GSAP Flip plugin (covered in L09) solves this without triggering layout mid-animation: it reads positions before and after the layout change, then animates the difference using `transform` only.

- **The `inert` attribute and visibility**: during heavy animations, marking off-screen content as `inert` or `visibility: hidden` (not `display: none`, which re-triggers layout) prevents the browser from considering it during style recalculation, reducing the scope of work.

- **Profiling on target hardware**: always profile on the slowest device your users will have, not your development machine. A 16-core workstation will hide sins that a mid-range Android phone will expose. Use Chrome's CPU throttling (4x slowdown) to simulate weaker hardware.

**Bridge to L08 — Accessibility:** Once your animations are smooth, ask whether they should run at all for users who have requested reduced motion. `prefers-reduced-motion` is not just an accessibility concern — it is also a performance win, since users who opt out of motion are often on lower-powered devices. L08 shows how to wire this into your GSAP setup so that reduced-motion users get a coherent, intentional experience rather than a blank page.
