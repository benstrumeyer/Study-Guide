# Reactivity depth

> Vue gives you four reactive wrappers — `ref`, `reactive`, `shallowRef`, `shallowReactive` — and the one you pick decides *how deep* Vue's proxy goes, which is the single biggest lever on reactivity performance.

## Intuition

Imagine you own a warehouse. `ref` is a security guard who checks every room, every shelf, every box, every item inside every box — any change anywhere is immediately noticed. `shallowRef` is a guard who only checks whether the *warehouse itself* has been swapped out for a different building. If you rearrange boxes inside, she doesn't notice — but she also doesn't slow you down with constant interior inspections.

For small warehouses, the thorough guard is fine. For a warehouse with 2,000 items you're replacing wholesale, you want the lazy one.

## What's actually happening

Vue's reactivity engine works by **wrapping objects in ES Proxies** that intercept property reads (`get`) and writes (`set`). When a read happens inside a `computed` or render function, Vue records the dependency (**track**). When a write happens, Vue notifies every recorded watcher (**trigger**).

The difference between the wrappers is *how many keys get proxied*:

- **`ref(value)`** — if `value` is an object, Vue recursively converts every nested property into a reactive proxy (via `reactive()` under the hood). Mutating `obj.someKey` triggers watchers automatically.
- **`reactive(obj)`** — same deep proxying, but without the `.value` wrapper. Designed for objects, not primitives.
- **`shallowRef(value)`** — only `.value` itself is watched. The contents of the object are *never* proxied. A mutation like `shallowData.value.key = 'x'` is invisible to Vue; you must reassign `.value` to signal a change.
- **`shallowReactive(obj)`** — like `reactive`, but only the top-level keys are tracked. Nested objects are plain, unproxied values.
- **`toRefs(reactiveObj)`** — converts each property of a `reactive` object into its own standalone `Ref`, so you can destructure without losing reactivity. Without it, `const { x } = reactive({ x: 1 })` gives you a plain number that Vue can no longer track.

The key rule: **use the shallowest wrapper that still gives you the reactivity you need.** Deep proxying 2,000 keys on every mutation adds measurable overhead; `shallowRef` pays only the cost of a single `.value` assignment.

## Walkthrough

This PoC builds a 2,000-key object — large enough to make the deep-vs-shallow cost visible — and lets you operate on it through both `ref` and `shallowRef` side-by-side.

**Stats rows:** Each wrapper shows a trigger counter (how many reactive updates it has fired) and a timing bar (how long the last operation took). Wider bar = slower.

**Mutate 1 key (ref):** Changes one random key directly (`deepData.value.item_N = x`). Because `ref` deeply proxies the object, Vue's proxy intercepts the assignment, walks the dependency graph, and schedules a re-render — even though only one value changed.

**Mutate 1 key (shallowRef):** Must spread the object into a new copy first, then reassign `.value`. The spread itself has a cost, but Vue never walks the interior — it only sees "`.value` changed" and triggers once. For truly huge objects this is faster; for small ones the spread overhead may dominate.

**Replace all (ref):** Assigns a brand-new 2,000-key object. Vue walks it immediately, recursively proxying every property — visible as a spike in the timing bar.

**Replace all (shallowRef):** Assigns a brand-new object without any proxying of its contents. The fastest path: one `.value` write, one trigger.

**Sample grids:** Show the first six keys of each wrapper's current object, updating after each operation, so you can confirm the data really changed.

**toRefs panel:** Demonstrates the `toRefs` use-case — a `reactive({ x, y })` point is destructured safely. Because each property is converted to a `Ref`, the `computed(distance)` re-runs whenever `state.x` or `state.y` changes, even though `x` and `y` look like standalone variables. Without `toRefs`, destructuring would silently copy the current value and break reactivity.

**The practical rule:**
- Use `ref` for primitives and small-to-medium objects where you want automatic inner tracking.
- Use `shallowRef` for large datasets, external objects (e.g. a parsed JSON blob), or anything you replace wholesale rather than mutate in place.
- Use `reactive` for component-local state bags (multiple related fields).
- Use `toRefs` whenever you need to destructure a `reactive` object without silently discarding reactivity — common at the boundary between a composable and the component that consumes it.

## Tools

- **Vue 3 reactivity runtime** (`ref`, `reactive`, `shallowRef`, `shallowReactive`, `toRefs`) — the subject of this PoC; each exported directly from `vue`.
- **Vue DevTools (browser extension)** — open the "Components" panel, select the demo, and watch individual `ref`/`computed` values update live; the "Timeline" tab shows exactly which effects were triggered by each mutation.
- **`performance.now()`** — used here to measure each operation's wall-clock cost without any framework overhead; useful for micro-benchmarking reactive operations.
- **Render functions (`h`)** — same semantics as `<template>`, used here to keep the PoC a single self-contained file with no SFC build step.
- **`computed()`** — cache a derived value and re-run only when its tracked dependencies change; used for `distance` in the `toRefs` panel and for the data samples.
- **`mount(el)` hook** — the lab's framework-agnostic entry point; returns a cleanup that calls `app.unmount()` so the Vue runtime tears down cleanly when you navigate away.
- **Vite** — powers the dev server and HMR; Vue SFCs compile via `@vitejs/plugin-vue`, though this PoC uses render functions and skips the SFC entirely.
