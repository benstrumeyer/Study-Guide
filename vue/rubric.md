---
title: "Vue — Rubric"
tags: [vue, study-guide, rubric, frontend]
---

# Vue — Rubric

Ten levels, one per lesson in this guide. Each level says what you can actually *do*, and then gives the honest signal that you are stuck between that level and the next — the specific thing that still surprises you.

Read the level descriptions before you pick a number. The useful answer is the lowest level whose "can do" you can demonstrate without looking anything up, not the highest level whose vocabulary you recognize.

Companion route up: [./concepts.md](./concepts.md).

---

## Level 1 — Reactive state and derived values

**Source lesson:** [./lessons/L01-reactive-form.md](./lessons/L01-reactive-form.md)

**You can:** Hold state in `ref`s and express everything downstream of that state as `computed` rather than as a second variable you remember to update. You can build a form where field validity, an error message's visibility, a submit button's `disabled` binding, and a live preview panel all derive from the same two `ref`s. You can explain why a `ref` has a `.value` at all — reads and writes have to be interceptable — and what "track on read, trigger on write" means when you say it. You know a `computed` caches and only recomputes when a tracked dependency actually changed.

**Stuck between 1 and 2 if:** you still find yourself writing an `isValid` variable and then hunting for every place that has to keep it up to date. Deriving-vs-storing is the whole level; if you store, you are still below it.

---

## Level 2 — Choosing your reaction: watch, watchEffect, lifecycle

**Source lesson:** [./lessons/L02-watch-effect.md](./lessons/L02-watch-effect.md)

**You can:** Pick between `watch` and `watchEffect` on purpose and defend the pick. You know `watch` is lazy with an explicit source and hands you `(newVal, oldVal)`, which makes it the right call for compare-before-and-after logic; `watchEffect` is eager, auto-tracks whatever it reads on its first run, and gives you no old value. You reach for `{ immediate: true }` deliberately instead of being confused that `watch` didn't fire on setup. You know `ref` wraps a single value and `reactive` wraps a plain object that must not be destructured. You cancel watchers and release resources in `onUnmounted`, and you know all of this rides the same batching scheduler.

**Stuck between 2 and 3 if:** a `watchEffect` fires when you didn't expect it and you have to guess why, instead of reading the function body and pointing at the reactive read that caused it.

---

## Level 3 — Extracting logic: composables, slots, provide/inject

**Source lesson:** [./lessons/L03-composables-slots.md](./lessons/L03-composables-slots.md)

**You can:** Write a composable — a plain function called inside `setup()` that owns its own `ref`s, its own `onMounted`/`onUnmounted`, and returns live reactive state — and explain that the only "magic" is that lifecycle hooks register against the currently-active component instance. You can build a component that owns structure while the caller owns presentation, by calling scoped slot functions with scope data and letting the parent branch on it. You can hand a `ref` down through `provide`/`inject` with a typed injection key so that deeply nested consumers update through normal reactivity instead of prop drilling.

**Stuck between 3 and 4 if:** you can consume composables but every new reusable behavior still ends up copy-pasted into components, or your only tool for "the parent needs to customize this" is adding another prop.

---

## Level 4 — Reactivity depth as a performance lever

**Source lesson:** [./lessons/L04-shallow-ref-perf.md](./lessons/L04-shallow-ref-perf.md)

**You can:** Choose between `ref`, `reactive`, `shallowRef`, and `shallowReactive` by asking how deep the proxy needs to go, and apply the rule: use the shallowest wrapper that still gives you the reactivity you need. You know that mutating inside a `shallowRef` is invisible to Vue and that you signal change by reassigning `.value`. You know that deep proxying a large object costs real, measurable time, and that the shallow path trades a spread for skipping the interior walk — which is a win for large objects and can be a loss for small ones. You reach for `toRefs` at a composable boundary so destructuring a `reactive` object doesn't silently produce dead plain values.

**Stuck between 4 and 5 if:** your reactivity choices are habit rather than argument — you can say `shallowRef` is "faster" but can't say what work it is actually skipping, or you have been bitten by a destructured `reactive` object and patched it without understanding the cause.

---

## Level 5 — Escape hatches: Teleport, KeepAlive, custom directives

**Source lesson:** [./lessons/L05-teleport-keep-alive.md](./lessons/L05-teleport-keep-alive.md)

**You can:** Recognize the three problems Vue's built-in escape hatches exist for and reach for the right one. You use `Teleport` when a node's logical home and its required DOM home differ — a modal that must escape a parent's `overflow` or stacking context — and you know props, events and reactivity still flow through the component tree unchanged; only placement moves. You use `KeepAlive` when unmounting would throw away state a user expects to survive (tabs, multi-step forms), you know the instance is cached rather than destroyed, and you use `onActivated`/`onDeactivated` for the cache-hit path plus `max` to bound memory. You write a custom directive when the need is genuinely imperative DOM work — focus, measurement, attaching a third-party library — that no data binding can express.

**Stuck between 5 and 6 if:** you know these features exist but each one is a thing you copy from a snippet rather than a decision you make from the symptom (clipped modal, lost tab state, "I need the element itself").

---

## Level 6 — Application shape: store plus router plus guards

**Source lesson:** [./lessons/L06-pinia-auth-spa.md](./lessons/L06-pinia-auth-spa.md)

**You can:** Wire a whole small application, not a component. You define a Pinia store with state, getters and actions, install it once, and treat it as one shared reactive instance that components, composables and router guards all read. You put authorization in `router.beforeEach` — one gatekeeper consulting the store — rather than sprinkling "am I allowed to be here?" checks across components, and you know a guard runs outside component context so it needs the Pinia instance passed explicitly. You use route `meta` for route-level flags, you return `true` / a redirect path / `false` from the guard on purpose, and you defer a route's module with `defineAsyncComponent` so it loads on first visit.

**Stuck between 6 and 7 if:** your components still contain permission checks, or state that two unrelated views both need is passed by props and events instead of being read twice from one store.

---

## Level 7 — Server rendering and the hydration contract

**Source lesson:** [./lessons/L07-nuxt-hydration.md](./lessons/L07-nuxt-hydration.md)

**You can:** Explain what hydration actually does — Vue adopts the server's existing DOM node by node, attaching listeners and bindings rather than creating nodes — and therefore why a mismatch is expensive: Vue warns and re-renders the subtree, giving back the benefit SSR was bought for. You can name the two canonical causes on sight: time-dependent values that differ between server and client, and environment branches that render nodes the server never emitted. You fix the second class by deferring that content until after hydration with `ClientOnly` so it never joins the node-by-node comparison. You know the isomorphic fetch reads the serialized payload on the client instead of re-requesting, while a raw fetch always makes a real call — and you can confirm which happened by whether a second request appears on load.

**Stuck between 7 and 8 if:** hydration warnings are noise you scroll past rather than a specific diagnosis, or you can name the fix without being able to say what the comparison it protects is comparing.

---

## Level 8 — The engine underneath: track, trigger, scheduling

**Source lesson:** [./lessons/L08-reactivity-internals.md](./lessons/L08-reactivity-internals.md)

**You can:** Explain the whole reactivity system from the bottom: a proxy `get` trap calls track and adds the currently-running effect to a set keyed by target and key; a `set` trap calls trigger and re-runs that set. You know an effect is any function Vue manages — a render function, a computed getter, a watch source — and that Vue points a global "active effect" at it while it runs, which is the entire dependency-discovery mechanism. From that one model you can re-derive the rest of this guide: why `.value` exists (you cannot proxy a primitive), why `reactive` doesn't need it, why deep and shallow behave differently, and why a burst of synchronous writes produces one render — effects are queued into a microtask and flushed once per tick. You can explain what a synchronous flush costs you: chained sync watchers re-enter each other inside one call frame, turning Vue's batching into a cascade, and you know the fix is to stop chaining writes rather than to add more watchers. You reach for a manual trigger on a shallow ref when you have deliberately mutated its interior, and you group a composable's effects into a scope so they stop together.

**Stuck between 8 and 9 if:** you can recite track/trigger but the guide's earlier levels still feel like ten separate rules rather than consequences of that one mechanism.

---

## Level 9 — Publishing for other people: plugins and library components

**Source lesson:** [./lessons/L09-component-library.md](./lessons/L09-component-library.md)

**You can:** Ship code for callers who are not in your codebase. You know Vue's plugin contract is one `install(app, options)` method, and inside it you register components globally, attach config for Options API consumers via global properties, and provide the same config for Composition API consumers and composables to inject. You author components with explicit props and emits, with prop validators that give a runtime warning in development at no production cost, because a library's callers can't be corrected by a code review. You design for accessibility as part of the component rather than as the consumer's job — a semantic landmark role, an optional title, a slot for arbitrary body content. You know a plugin that only touches component registration, global properties and provide is inherently SSR-safe, and that any browser-API code must be guarded so the library doesn't break server rendering — and you ship declaration files so consumers get types on every prop and event.

**Stuck between 9 and 10 if:** you build components that work in your app but assume things about it — a global stylesheet, a store that happens to exist, the presence of `window` — and you find out at a consumer's build rather than at yours.

---

## Level 10 — Architecture across runtimes: islands

**Source lesson:** [./lessons/L10-cross-framework-islands.md](./lessons/L10-cross-framework-islands.md)

**You can:** Make the framework itself a per-slot decision instead of a per-application one. You reduce every island to the same two-operation contract — mount into an element, return a cleanup — and you know Vue supplies it directly, since each `createApp` is a fully isolated application with its own component tree, reactivity scope, plugin registry and injection context. You can state the consequence honestly: two apps on one page are two separate worlds that cannot inject from each other or share a store unless you bridge them deliberately, and that isolation is precisely the property that makes the seam real. You choose islands when a rewrite can't be afforded — the boundary lets one slot change runtime while its neighbor doesn't — and you know the server-side version of the same idea is shipping the shell as static HTML and hydrating only the interactive islands. You own teardown: cleanup handles are held by the shell and called on unmount, including mid-animation, and you can verify slot isolation in the DOM.

**Stuck at 10 if:** you can describe islands but your shell leaks — a cleanup handle isn't held, listeners survive teardown, or one island reaches into another's subtree. The architecture is only real if the boundary holds under unmount.

---

*Every level above is derived from the lesson linked under it. If a level feels vague, the lesson is the concrete version.*
