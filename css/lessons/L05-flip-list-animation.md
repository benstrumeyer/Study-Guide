# FLIP list-reorder animation

> FLIP is a four-step technique that turns expensive layout changes into cheap `transform` animations — letting the browser compositor run them at 60fps without touching the layout thread.

## Intuition

Imagine you want to move a sticky note from the top of a whiteboard to the bottom. The naive approach is to *erase* it and *draw* it in the new spot — that's what `top`/`left` CSS animations do: the browser recalculates layout on every frame, which is expensive.

FLIP does something cleverer: **teleport the note instantly to its new position, then slide a transparent overlay back to where it started and dissolve it**. From the viewer's perspective it looks like the note glided. Under the hood, only a `transform` was animated — the cheapest thing the browser knows how to do.

The name spells out the four steps: **F**irst → **L**ast → **I**nvert → **P**lay.

## What's actually happening

Modern browsers have two rendering paths:

- **Main thread** — parses style, runs layout (geometry), paints pixels. Slow. Triggered by changes to `top`, `left`, `width`, `height`, `padding`, etc.
- **Compositor thread** — handles `transform` and `opacity` animations entirely on the GPU. Fast. Never touches layout.

The goal of every performance-conscious animation is to stay on the compositor thread. FLIP gets you there:

1. **First** — before the DOM changes, snapshot every item's position with `el.getBoundingClientRect()`.
2. **Last** — let the DOM update (React re-renders, items are in their new positions). Read the new `getBoundingClientRect()` for every item.
3. **Invert** — apply a `transform: translate(dx, dy)` that moves each item back to where it *visually was*, with `transition: none`. The user sees nothing change.
4. **Play** — on the next animation frame, set `transition: transform 420ms ease` and `transform: none`. Each item now animates from its fake old position to its real new position. Because only `transform` is changing, the compositor handles it.

`useLayoutEffect` is the right hook for reading the DOM *after* React commits but *before* the browser paints, which is exactly where steps 2–3 belong.

**`will-change: transform`** tells the browser to promote the element to its own compositor layer *in advance*, avoiding the one-frame cost of creating a layer at animation start. The tradeoff: each layer consumes GPU memory (textures). Use it for elements that animate frequently; don't spray it everywhere.

## Walkthrough

The PoC renders seven labeled items in a column.

**Shuffle / Sort A→Z / Sort Z→A** — three buttons reorder the list. Hit Shuffle repeatedly to watch items cross paths. Hit Sort to animate from a scrambled order to alphabetical (or reverse).

**The `useFlip` hook** (in `Demo.tsx`) wires up the technique:
- `captureRef(id)` is a factory that returns a `ref` callback for each item. React calls it with the DOM element after mount, letting the hook keep a `Map<id → HTMLElement>`.
- Before each render's effects, `rects.current` holds the *previous* positions captured at the end of the last `useLayoutEffect`.
- Inside `useLayoutEffect`, new positions are read, deltas computed, the invert transform applied (synchronously, so the browser never paints the "wrong" frame), then `requestAnimationFrame` schedules the play phase.

**`will-change` toggle** — check the checkbox and open **DevTools → Layers panel**. With it off, items share a layer. With it on, each item gets its own layer (you'll see seven additional entries). This is the canonical way to see layer promotion live; it's also how you catch accidental layer explosions in production.

**Show FLIP steps** — expands a colour-coded breakdown of the four phases so you can match the code to the concept while interacting.

**Edge cases the code handles:**
- If `dx === 0 && dy === 0`, no animation is applied (item didn't move).
- Items that leave the DOM (`el === null`) are removed from the node map so stale refs never run.
- `transition: none` is set *synchronously* before `rAF` so the invert snap is invisible — if you forget this, you get a double-animate glitch.

## Tools

- **`el.getBoundingClientRect()`** — returns an element's viewport-relative position and size. The First and Last reads in FLIP both use this. Use it whenever you need to measure DOM geometry before or after an update.
- **`useLayoutEffect`** — fires synchronously after React commits the DOM but before the browser paints. Essential for measuring-then-mutating the DOM in the same frame. Use it any time you need to read layout and immediately correct it.
- **`requestAnimationFrame`** — schedules a callback just before the next paint. Used here to ensure the browser has "seen" the invert transform before the play transition is applied. Use it whenever an animation needs to start in the next paint cycle.
- **`will-change: transform`** — hints to the browser that this element will animate, prompting early layer promotion. Use sparingly on elements that animate frequently; audit with the Layers panel.
- **CSS `transform`** — the only layout-free way to animate position. `translate(x, y)` moves without triggering layout. Prefer it over `top`/`left` for anything animated.
- **CSS `transition`** — declares which properties animate and how. `transition: transform 420ms ease` applied just before clearing a transform is the Play step.
- **Chrome DevTools → Layers panel** — shows every compositor layer and its memory cost. Open it while toggling `will-change` to see layer creation and destruction in real time.
- **Chrome DevTools → Performance panel** — record a shuffle; look for purple "Composite Layers" records. If you see orange "Layout" or green "Paint" during the animation, something is escaping the compositor — usually because `top`/`left` or a layout-triggering property crept in.
- **Chrome DevTools → Rendering overlay → "Paint flashing"** — green rectangles flash on repaint. A FLIP animation done correctly should show *no* green during the animation phase.
