# Reactivity internals

> Vue's reactivity system is a dependency graph that builds itself at runtime: as your code reads reactive state, Vue silently records "you depend on this", and when that state changes, Vue re-runs exactly the things that depended on it — nothing more, nothing less.

## Intuition

Think of a spreadsheet formula: `=A1*B1`. The sheet doesn't ask you which cells the formula depends on — it watches while the formula evaluates, sees it read A1 and B1, and records those as dependencies. Change A1, and only formulas that read A1 are recalculated. Vue does exactly this at runtime, for arbitrary JavaScript.

The same mechanism explains every Vue primitive: why `ref` needs `.value`, why `computed` caches, why `watch` only fires when the right thing changes, and why mutating a `shallowRef`'s inner property silently does nothing.

## What's actually happening

**Track and trigger** are the two operations that make reactivity work.

1. Vue wraps reactive objects in **ES Proxy**. The proxy's `get` trap calls `track(target, key)` — it adds the currently-running *effect* to a `Set` stored under `target[key]`. The proxy's `set` trap calls `trigger(target, key)` — it re-runs every effect in that set.

2. An **effect** is any function Vue manages: a component's render function, a `computed` getter, a `watchEffect` callback, a `watch` source. Before running the function, Vue sets a global `activeEffect` pointer to it. Every reactive `get` that fires while `activeEffect` is set records the dependency. After the function returns, Vue clears the pointer.

3. **Why `.value`?** A JavaScript primitive like `42` is passed by value — you can't put a Proxy on `42`. Wrapping it in `{ value: 42 }` gives you an object, so the Proxy `get`/`set` traps can fire when you read or write `.value`. `reactive()` skips `.value` because its argument is already an object. This is the entire reason for the asymmetry — not API taste, but JS semantics.

4. **deep vs shallow.** `ref({ nested: { count: 0 } })` recursively wraps every nested object in a Proxy at access time, so reads at any depth are tracked. `shallowRef` only proxies the top-level `{ value }` box — it tracks when you replace `.value` entirely, not when you mutate a property inside it. Use `shallowRef` for large external data structures (serialized API payloads, canvas buffers) where you control mutation and don't want Vue's recursion overhead.

5. **Effect scheduling.** By default Vue queues triggered effects into a microtask and flushes them once per tick — a `Promise.then` after all synchronous mutations. This means ten synchronous writes to the same ref produce one re-render, not ten. `flush:'sync'` bypasses this queue and runs the watcher inline, inside the triggering `set` call. Chaining sync watchers creates a **watcher cascade** — A writes B, B's watcher fires immediately and writes C, C's watcher fires, etc. — multiple synchronous render passes where Vue's default batching would give you one.

6. **Vapor mode.** Vue's upcoming Vapor compiler generates code that updates the DOM directly from reactive reads, without a virtual DOM diff. Where vDOM compares two trees and patches differences, Vapor sets up fine-grained effect functions that target specific DOM nodes. The same track/trigger engine powers both; the difference is what the effect *does*: vDOM Vapor patches a sub-tree, Vapor patches a single attribute or text node.

## Walkthrough

This PoC has three interactive sections, each isolating one mechanism.

**Mini reactivity engine (top section).** The `makeRef`/`makeReactive`/`track`/`trigger`/`makeEffect` functions at the top of `mount.ts` are not Vue imports — they are a self-contained ~55-line engine. `makeEffect` sets `activeEffect`, calls the fn (which reads two `makeRef` boxes and records itself as a dep on each), then clears `activeEffect`. When you click `a++` or `b++`, the proxy `set` trap fires `trigger`, which finds the recorded effect and re-runs it, updating `engineProduct`. The log shows you the exact values after each trigger. This is Vue's whole reactivity model; everything else is optimization and ergonomics built on top.

**Watcher cascade (middle section).** Two Vue `watch` calls each use `flush:'sync'`. When you click "trigger cascade":
- `source.value` is written → Vue triggers sync watchers immediately.
- Watcher 1 fires: writes `derived1`, logging the change.
- That write triggers Watcher 2 immediately (still inside Watcher 1's body).
- Watcher 2 fires: writes `derived2`, logging again.
All three updates happen within a single JS call frame. With Vue's default async flush you'd see one batched render; `flush:'sync'` reveals the cascade. The fix in production code: remove `flush:'sync'` (use it only when you need the new value synchronously before the next paint), or restructure so watchers don't chain-write reactive state.

**Deep vs shallow (bottom section).** `deepState` is a plain `ref` wrapping a nested object — Vue recursively wraps every nested object in a Proxy, so mutating `deepState.value.nested.count++` is tracked and the watcher fires. `shallowState` is also a plain `ref`, but the demo shows the key insight: if you use `shallowRef` (or rely on shallow tracking), mutating the inner property does not trigger watchers. Only replacing `.value` entirely triggers the proxy `set`. The "mutate shallow (inner)" button logs a message manually to show the watcher *did not fire*, while "replace shallow (.value)" shows it does.

## Tools

- **Vue 3 Proxy-based reactivity** (`ref`, `reactive`, `shallowRef`, `shallowReactive`, `computed`, `watchEffect`) — the production API over the track/trigger engine; always prefer these over hand-rolling the engine in real code.
- **`watch` with `{ flush }` option** — `'pre'` (default before render), `'post'` (after render, default for `watchEffect`), `'sync'` (inline, for debugging or specific timing needs). Misuse of `'sync'` is the most common source of watcher cascades.
- **Vue DevTools (browser extension)** — "Timeline" tab shows component re-renders, watcher invocations, and the exact reactive dependency graph for any component; the most direct way to see track/trigger in action without `console.log`.
- **`triggerRef(ref)`** — manually trigger watchers on a `shallowRef` after an imperative inner mutation; the escape hatch when you need shallow tracking but still must notify Vue of a change.
- **`effectScope()`** — group effects and watchers so they can all be stopped together; essential for composables that set up multiple watchers.
- **`getCurrentInstance()`** — access the current component instance from inside a composable; useful for debugging which component owns a watcher.
- **Chrome DevTools Performance panel** — record a "cascade" scenario and read the flame chart to see synchronous watcher re-entries; look for "Vue: update" frames stacked inside each other.
- **`console.time` / `performance.mark`** — measure how many microseconds a deep reactive read over a large object costs vs a shallow one; the quantitative argument for `shallowRef` on large payloads.
