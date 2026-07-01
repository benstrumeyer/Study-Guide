# Responsive, Resilient ScrollTrigger Systems
> **From "works on my screen" to "works everywhere, every time"**: scope animations by breakpoint, survive layout shifts, batch reveals at scale, and clean up after yourself in SPAs.

**Tier:** Intermediate  ·  **Lesson handle:** Take the rung-5 pinned section and make it correct across breakpoints with `matchMedia`, batch a long list of cards into staggered reveals, and prove it survives resize and route changes without leaking or mismeasuring.

---

## Intuition

Imagine you built a beautiful pinned horizontal scroll section on your laptop. It pins perfectly, the trigger fires at exactly the right moment, the animation scrubs smoothly. You hand it to a colleague with a phone. It's broken — the panel is half off screen, the pin fires too early, text overlaps. You hand it to a QA engineer who resizes the window. The measurements are stale. You hand it to a React developer who uses client-side routing. Old ScrollTriggers from the previous page are still listening and firing on the new one.

The problem is not that ScrollTrigger is fragile. The problem is that ScrollTrigger measures the page once and trusts those measurements. If the page changes shape — because of a different viewport, a font load, a lazy image, or a route transition — and you don't tell ScrollTrigger about it, the measurements are wrong. It's like a surveyor who measures a field, goes home, someone plows new furrows overnight, and the surveyor refuses to re-measure because they already did that job.

Resilient ScrollTrigger work is about three disciplines:

1. **Scope**: Define which animations exist at which breakpoints so you never have conflicting or irrelevant animations running simultaneously.
2. **Refresh**: Know when layout changes invalidate measurements and trigger a remeasure at the right moment.
3. **Cleanup**: Kill what you no longer need, exactly when you no longer need it, leaving nothing behind.

Master these three disciplines and your animations will be as solid on a 375px phone as on a 4K monitor, on first load and after ten route transitions.

---

## What's actually happening

### The ScrollTrigger measurement model

When ScrollTrigger initializes, it reads the DOM synchronously: element positions, document height, viewport size. It converts your `start` and `end` strings (like `"top 80%"`) into pixel offsets. Those pixel offsets are cached. They do not update automatically when the page reflows.

This is intentional. Measuring the DOM is expensive. Reading `getBoundingClientRect()` on dozens of elements on every scroll event would crater performance. So ScrollTrigger measures once and holds those numbers.

The consequence is that any change to layout after initialization — a window resize, a font swap, an image that loaded late, a CSS class toggle that shifts content — makes ScrollTrigger's internal model drift from reality.

### `ScrollTrigger.refresh()`

`ScrollTrigger.refresh()` re-runs all the measurements for every active ScrollTrigger on the page. It reads the DOM again, recalculates pixel offsets, and updates the internal model to match reality. Calling it after any layout shift restores correctness.

GSAP fires `ScrollTrigger.refresh()` automatically on window `resize` after a brief debounce. You do not need to call it on resize yourself in most cases. But you do need to call it explicitly after any layout change that is not triggered by a resize — for example, after a dynamic content injection or after you programmatically toggle a class that changes element heights.

`invalidateOnRefresh: true` on a tween instructs GSAP to re-read the tween's starting values when `refresh()` runs. Without it, tweens remember their original from-values and animate from wrong numbers after a resize. This matters most for tweens whose start state is computed (e.g., `gsap.from()` tweens where `x` or `width` was captured at initialization time).

### `gsap.matchMedia()`

`gsap.matchMedia()` is the official mechanism for breakpoint-scoped animations. Under the hood it wraps the browser's `window.matchMedia` API, but it handles all the add/remove listener plumbing and — crucially — it integrates with GSAP's context system.

When you declare animations inside a `matchMedia` callback, GSAP wraps them in a `gsap.context()`. When the media query stops matching, GSAP automatically calls `context.revert()`, which undoes every tween and kills every ScrollTrigger that was created inside that context. When the media query starts matching again, the callback runs fresh and creates new animations.

This means you never manually check `window.innerWidth` inside a tween. You never try to kill specific ScrollTriggers by hand. You declare what should happen at each breakpoint and let the system maintain and tear down those declarations.

### `ScrollTrigger.batch()`

`ScrollTrigger.batch()` is designed for the "entrance reveal" pattern at scale: a list of cards, a grid of images, any collection of elements that should animate in as the user scrolls past them. Creating one ScrollTrigger per element works for a handful of items but degrades with hundreds: hundreds of scroll listeners, hundreds of position calculations, hundreds of DOM queries.

`batch()` uses a single intersection-observation strategy to group nearby elements that enter the viewport in the same scroll "moment" and fire a single callback for all of them at once. You get the visual of per-element animation with the cost of far fewer event handlers.

### The `revert()` / cleanup contract in SPAs

In a single-page app, components mount and unmount. If you create a ScrollTrigger inside a component and the component unmounts without cleaning up, the ScrollTrigger continues to fire against elements that may no longer be in the DOM. This produces silent errors, wrong animations on new pages, and eventual memory pressure.

`gsap.context()` is the tool for lifecycle-safe scoping. You create a context, run all your GSAP code inside it, and store the context object. When the component unmounts, you call `ctx.revert()`. Every tween and ScrollTrigger created inside that context is killed and its inline styles are removed. Nothing leaks.

---

## The workflow (copy this)

### Step 1 — Audit what is breakpoint-specific

Before writing a line of `matchMedia`, decide which animations need to be scoped and which do not. Scroll-driven reveals with no layout difference across breakpoints can be declared once outside any `matchMedia` block. Pinned panels, horizontal scroll sections, and any animation that depends on computed widths or pixel values that change with the viewport must be scoped.

Write a table:

| Animation | Needs breakpoint scope? | Reason |
|---|---|---|
| Card fade-in reveals | No | Same behavior at all sizes |
| Pinned horizontal panel | Yes | Only meaningful on wide viewports |
| Desktop side-by-side stagger | Yes | Stack layout on mobile |

### Step 2 — Set up `gsap.matchMedia()`

```js
const mm = gsap.matchMedia();

mm.add("(min-width: 768px)", (context) => {
  // Everything here runs only on tablet and wider.
  // context.conditions is available if you need to branch further.
  
  // All tweens and ScrollTriggers created here are scoped.
  // When the screen shrinks below 768px, they are automatically reverted.
  
  return () => {
    // Optional: explicit teardown for non-GSAP side effects
    // (event listeners you added manually, for example)
  };
});

mm.add("(max-width: 767px)", (context) => {
  // Mobile-only animations live here.
});
```

The returned cleanup function is optional but important if you set up anything outside GSAP's awareness inside the callback — a custom event listener, a ResizeObserver, a timer.

### Step 3 — Move your pinned section inside `matchMedia`

Take the pinned horizontal panel from L05 and move it wholesale into the wide-viewport callback:

```js
mm.add("(min-width: 1024px)", () => {
  const panels = gsap.utils.toArray(".panel");
  const track = document.querySelector(".h-track");

  gsap.to(track, {
    x: () => -(track.scrollWidth - window.innerWidth),
    ease: "none",
    scrollTrigger: {
      trigger: ".h-section",
      start: "top top",
      end: () => `+=${track.scrollWidth - window.innerWidth}`,
      pin: true,
      scrub: 1,
      invalidateOnRefresh: true,  // <-- re-reads x and end on resize
    },
  });
});
```

Note `invalidateOnRefresh: true`. The `x` value and the `end` value are both functions that depend on `track.scrollWidth` and `window.innerWidth`. Without this flag, GSAP would compute those once and cache them. With it, every `ScrollTrigger.refresh()` call re-invokes those functions and recalculates the correct pixel values.

### Step 4 — Add `ScrollTrigger.batch()` for card reveals

For a long list of cards — say, a portfolio grid or a news feed — replace individual ScrollTriggers with a single `batch()` call:

```js
// Outside matchMedia if behavior is the same everywhere,
// or inside if you want different reveal styles by breakpoint.

ScrollTrigger.batch(".card", {
  onEnter: (elements) => {
    gsap.from(elements, {
      opacity: 0,
      y: 40,
      duration: 0.6,
      ease: "power2.out",
      stagger: 0.1,
    });
  },
  onLeaveBack: (elements) => {
    gsap.to(elements, {
      opacity: 0,
      y: 40,
      duration: 0.3,
    });
  },
  // How far above the viewport bottom an element must be to be "batched together"
  batchMax: 5,       // max elements per batch
  start: "top 85%",  // when each element's top crosses 85% viewport height
});
```

`batch()` fires `onEnter` once per batch, not once per element. `elements` is an array of DOM nodes that all crossed the threshold in the same scroll tick. GSAP runs one tween on all of them with the stagger you specify.

### Step 5 — Handle post-load layout shifts

If your page has images that load after the initial render, they push content down and invalidate ScrollTrigger's measurements. The robust pattern is to delay initialization until images are loaded, or to call `refresh()` after they load:

```js
// Option A: Wait for load
window.addEventListener("load", () => {
  ScrollTrigger.refresh();
});

// Option B: Refresh after a specific image loads
const heroImage = document.querySelector(".hero-image");
heroImage.addEventListener("load", () => {
  ScrollTrigger.refresh();
});
```

If you use a font that affects layout (a display font that changes line heights), refresh after `document.fonts.ready`:

```js
document.fonts.ready.then(() => {
  ScrollTrigger.refresh();
});
```

### Step 6 — Wrap component-level code in `gsap.context()`

In any framework with component lifecycle (React, Vue, Svelte, Angular):

```js
// React example
import { useEffect, useRef } from "react";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

function AnimatedSection() {
  const containerRef = useRef(null);

  useEffect(() => {
    const ctx = gsap.context(() => {
      // All GSAP code goes inside here.
      // gsap.context() scopes by the DOM subtree of containerRef.current
      // when you pass it as the second argument.
      gsap.from(".card", {
        opacity: 0,
        y: 30,
        stagger: 0.1,
        scrollTrigger: {
          trigger: ".card-grid",
          start: "top 80%",
        },
      });
    }, containerRef); // <-- scope selector queries to this container

    return () => ctx.revert(); // cleanup on unmount
  }, []);

  return <div ref={containerRef}>...</div>;
}
```

The second argument to `gsap.context()` is a scope root. Any CSS selector string used inside the callback is queried relative to that element, not the entire document. This prevents your `.card` selector from accidentally matching cards in a different component that also uses `.card`.

### Step 7 — Test the full lifecycle

Do not ship without verifying:

1. Start on a wide viewport. Confirm the pinned section works.
2. Resize below 1024px. Confirm the pin disappears and no ghost ScrollTrigger fires.
3. Resize back up. Confirm the pin re-initializes correctly with accurate measurements.
4. Navigate away and back (in your SPA). Confirm no ScrollTrigger errors in the console and no stale animations on the new page.
5. Scroll through the card grid. Confirm batched reveals fire in coherent groups.
6. Open DevTools Performance, record a scroll, confirm no long tasks from ScrollTrigger calculations during the scroll.

---

## Produce the artifact

Below is the complete reference implementation. It assumes a page structure with a wide horizontal-scroll panel and a card grid beneath it.

```html
<!-- index.html -->
<section class="h-section">
  <div class="h-track">
    <div class="panel panel-1">Panel One</div>
    <div class="panel panel-2">Panel Two</div>
    <div class="panel panel-3">Panel Three</div>
  </div>
</section>

<section class="card-grid">
  <!-- 30+ cards -->
  <div class="card">Card 1</div>
  <div class="card">Card 2</div>
  <!-- ... -->
</section>
```

```css
/* Minimal structural CSS */
.h-section {
  overflow: hidden;
}

.h-track {
  display: flex;
  width: max-content;
}

.panel {
  width: 100vw;
  height: 100vh;
  flex-shrink: 0;
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
  padding: 4rem 2rem;
}

.card {
  height: 200px;
  background: #1e1e2e;
  border-radius: 12px;
  /* Cards start invisible; GSAP reveals them */
  opacity: 0;
}
```

```js
// animations.js
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

// ── 1. matchMedia: scope the pinned section to wide viewports ──────────────
const mm = gsap.matchMedia();

mm.add("(min-width: 1024px)", () => {
  const track = document.querySelector(".h-track");

  gsap.to(track, {
    x: () => -(track.scrollWidth - window.innerWidth),
    ease: "none",
    scrollTrigger: {
      trigger: ".h-section",
      start: "top top",
      end: () => `+=${track.scrollWidth - window.innerWidth}`,
      pin: true,
      scrub: 1,
      invalidateOnRefresh: true,
      // markers: true,  // uncomment to debug
    },
  });

  // Return an optional cleanup function for any non-GSAP side effects
  // set up in this callback. GSAP-created tweens/ScrollTriggers are
  // automatically reverted when the media query stops matching.
  return () => {};
});

// Mobile: a simple fade-in instead of the horizontal scroll
mm.add("(max-width: 1023px)", () => {
  gsap.from(".panel", {
    opacity: 0,
    y: 20,
    stagger: 0.15,
    duration: 0.8,
    ease: "power2.out",
    scrollTrigger: {
      trigger: ".h-section",
      start: "top 80%",
      toggleActions: "play none none reverse",
    },
  });
});

// ── 2. Batch card reveals — applies at all breakpoints ────────────────────
ScrollTrigger.batch(".card", {
  onEnter: (elements) => {
    gsap.to(elements, {
      opacity: 1,
      y: 0,
      duration: 0.5,
      ease: "power2.out",
      stagger: 0.08,
      overwrite: true,
    });
  },
  onLeaveBack: (elements) => {
    gsap.to(elements, {
      opacity: 0,
      y: 20,
      duration: 0.3,
      overwrite: true,
    });
  },
  batchMax: 6,
  start: "top 88%",
});

// ── 3. Refresh after late-loading assets ──────────────────────────────────
document.fonts.ready.then(() => ScrollTrigger.refresh());
window.addEventListener("load", () => ScrollTrigger.refresh());

// ── 4. SPA route-change cleanup (framework-agnostic example) ──────────────
// Call this when your router navigates away from the page.
export function destroyPageAnimations() {
  // If you used gsap.context() per component, call ctx.revert() there.
  // For a top-level cleanup, kill all ScrollTriggers:
  ScrollTrigger.getAll().forEach((t) => t.kill());
  // And revert the matchMedia instance so its contexts are cleaned up:
  mm.revert();
}
```

**React component integration pattern:**

```jsx
// HeroSection.jsx
import { useEffect, useRef } from "react";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

export function HeroSection() {
  const rootRef = useRef(null);

  useEffect(() => {
    const ctx = gsap.context(() => {
      // Selector strings here are scoped to rootRef.current
      const mm = gsap.matchMedia();

      mm.add("(min-width: 1024px)", () => {
        const track = rootRef.current.querySelector(".h-track");
        gsap.to(track, {
          x: () => -(track.scrollWidth - window.innerWidth),
          ease: "none",
          scrollTrigger: {
            trigger: rootRef.current.querySelector(".h-section"),
            start: "top top",
            end: () => `+=${track.scrollWidth - window.innerWidth}`,
            pin: true,
            scrub: 1,
            invalidateOnRefresh: true,
          },
        });
      });
    }, rootRef);

    return () => ctx.revert();
  }, []);

  return (
    <div ref={rootRef}>
      <section className="h-section">
        <div className="h-track">
          {/* panels */}
        </div>
      </section>
    </div>
  );
}
```

---

## Pitfalls

### Pitfall 1 — Running `matchMedia` inside a `useEffect` without `revert`

**What happens:** Every time the component re-renders, a new `matchMedia` listener is added. Old ones accumulate. Animations stack and fight each other.

**The fix:** Always store the `mm` instance and call `mm.revert()` in the cleanup return of `useEffect`. Better yet, wrap the whole block in `gsap.context()` and call `ctx.revert()` — the context cleans up any `matchMedia` instances created inside it.

---

### Pitfall 2 — Forgetting `invalidateOnRefresh` on function-based values

**What happens:** You have `x: () => -(track.scrollWidth - window.innerWidth)`. On resize, `ScrollTrigger.refresh()` fires. But because GSAP captured the computed value at initialization time (not the function itself), it re-uses the stale number. The animation slides too far or not far enough.

**The fix:** Add `invalidateOnRefresh: true` to the `scrollTrigger` config of any tween whose values depend on viewport-relative calculations. This forces GSAP to discard the cached from-values and re-compute them on every refresh.

---

### Pitfall 3 — Calling `ScrollTrigger.refresh()` before fonts or images load

**What happens:** You call `refresh()` at the end of your initialization script. Fonts haven't swapped yet. Images haven't loaded. Heights are wrong. Scroll positions are off by the height of late-loading content.

**The fix:** Hook `refresh()` to actual readiness signals — `document.fonts.ready` for fonts, `window.addEventListener("load", ...)` for images, or explicit callbacks after programmatic content injection. Do not assume `DOMContentLoaded` means the page has its final dimensions.

---

### Pitfall 4 — Using `ScrollTrigger.getAll().forEach(t => t.kill())` as a general cleanup strategy

**What happens:** In a large SPA, you may have animations on persistent UI (a sticky nav, a notification banner) that you do not want killed on route change. `getAll()` kills them too.

**The fix:** Use `gsap.context()` scoped to each page or component. Only revert the specific context, not everything. Alternatively, use GSAP's `id` property to target specific ScrollTriggers: `ScrollTrigger.getById("my-hero").kill()`.

---

### Pitfall 5 — Creating too many individual ScrollTriggers for list reveals

**What happens:** You write `gsap.utils.toArray(".card").forEach(card => { ScrollTrigger.create({ trigger: card, ... }) })`. On a page with 80 cards that's 80 ScrollTriggers, each measuring its own position. Scroll performance degrades. Memory footprint grows.

**The fix:** Use `ScrollTrigger.batch()`. It handles grouping and uses a more efficient intersection strategy. Reserve individual ScrollTriggers for elements that need genuinely independent, bespoke behavior.

---

### Pitfall 6 — Using CSS class breakpoints instead of `matchMedia` to toggle animations

**What happens:** You try to disable animations by toggling CSS classes or inline display properties. GSAP does not know about this and its ScrollTriggers continue firing. You end up fighting GSAP with CSS.

**The fix:** Own the breakpoint logic inside GSAP via `matchMedia`. The authoritative place to turn animations on and off is in GSAP's scoping system, not in CSS overrides applied on top of GSAP-managed styles.

---

### Pitfall 7 — Not handling the `revert` of batch ScrollTriggers in components

**What happens:** `ScrollTrigger.batch()` creates a ScrollTrigger internally. If you call it inside a component without a `gsap.context()` wrapper, that internal ScrollTrigger outlives the component. On unmount it tries to measure and animate elements that no longer exist.

**The fix:** Always put `ScrollTrigger.batch()` calls inside `gsap.context()` when they are component-scoped. The context captures the internally created ScrollTrigger and kills it on `ctx.revert()`.

---

## Terms used

**`gsap.matchMedia()`**
A GSAP utility that wraps `window.matchMedia` and integrates with GSAP's context system. Animations declared inside a `matchMedia` callback are automatically scoped and reverted when the media query stops matching.

**`gsap.context()`**
A GSAP scoping container that tracks every tween and ScrollTrigger created within a callback. Calling `ctx.revert()` kills all of them and removes their inline styles. Accepts an optional DOM element as a root for scoping selector queries.

**`invalidateOnRefresh`**
A ScrollTrigger config option (`true`/`false`). When `true`, GSAP discards any cached from-values on the associated tween and re-reads them fresh every time `ScrollTrigger.refresh()` runs. Essential for tweens with function-based or viewport-relative values.

**`ScrollTrigger.refresh()`**
Re-runs all position measurements for every active ScrollTrigger. Call explicitly after layout changes that are not caused by a window resize (which GSAP handles automatically after a debounce).

**`ScrollTrigger.batch()`**
A batch-optimized alternative to creating one ScrollTrigger per list element. Groups elements that enter the viewport in the same scroll tick and fires a single callback with an array of matched elements. Trades per-element control for significant performance savings.

**`batchMax`**
A `ScrollTrigger.batch()` option controlling how many elements can be grouped into a single batch callback. Tune this to control how many cards reveal simultaneously.

**`ctx.revert()`**
The cleanup method on a `gsap.context()` instance. Kills all tweens and ScrollTriggers created inside the context and reverts any inline styles GSAP applied.

**`mm.revert()`**
The cleanup method on a `gsap.matchMedia()` instance. Removes all media query listeners and reverts all contexts that were created inside the `mm.add()` callbacks.

**`ScrollTrigger.getById(id)`**
Retrieves a specific ScrollTrigger by its `id` string, allowing targeted kills without affecting unrelated ScrollTriggers.

**Selector scope**
The second argument to `gsap.context(root)`. When provided, all CSS selector strings used inside the context callback are resolved relative to `root` instead of `document`. Prevents cross-component selector collisions.

---

## Going deeper

**Coordinate with the render pipeline.** Everything in this lesson is still operating in the "write side" — you declare animations, GSAP manages them. The next rung (L07 — Performance) goes inside the rendering pipeline itself: why GSAP is fast, which CSS properties trigger layout and which do not, how to use the browser profiler to diagnose jank, and how `quickTo`/`quickSetter` let you drive high-frequency updates without generating garbage. Once you understand why `transform` is cheap and `width` is not, every animation decision you make becomes deliberate rather than guesswork.

**Revisit L05 after this lesson.** Everything from the L05 pinned horizontal scroll can now be made production-safe by wrapping it in a `matchMedia` block and adding `invalidateOnRefresh`. The pattern is: L05 gives you the animation; L06 gives you the system that keeps it honest.

**Further reading:**
- GSAP docs on `gsap.matchMedia()` — covers `context.conditions` for querying which conditions are active within a single callback that handles multiple media queries simultaneously.
- GSAP docs on `ScrollTrigger.batch()` — covers `interval`, `proxyMethodByName`, and the `onRefresh` hook for fine-tuning batch behavior.
- GSAP ScrollTrigger migration guide for React/Vue/Svelte — official guidance on lifecycle integration patterns for each framework. Always check these against the current release; the patterns have evolved as frameworks' own reactivity models have matured.
