# Composables & scoped slots

> Composables are functions that encapsulate reactive logic; scoped slots are the mechanism that lets a parent control a child's rendering without duplicating the child.

## Intuition

**Composables** are like power-strip adapters: you plug a reusable capability (track the mouse, fetch some data) into any component that needs it, without copy-pasting the wiring. The logic — including lifecycle hooks, cleanup, and internal state — lives inside the composable. Callers get back a bag of reactive refs and pay nothing extra.

**Scoped slots** are like a customizable vending machine. The machine (child component) handles the mechanics — shelf layout, row iteration, data flow — but it passes a *token* back through the slot so the person filling the machine (parent) can decide what label to print on each item. The machine and the label designer never need to merge into one giant component.

**Provide/inject** is like putting a sticky note on the office fridge: one component writes it once, and any descendant — no matter how deeply nested — can read it without threading props through every level in between.

## What's actually happening

**Composables.** A composable is just a plain function called inside `setup()`. It can call `ref`, `computed`, `watch`, `onMounted`, `onUnmounted`, and any other Composition API — those hooks register against the *currently-active component instance* (the one whose `setup()` is running). That's the only magic: calling a composable inside `setup` correctly ties its lifecycle and reactivity to the host component. Return whatever reactive state the caller needs; it stays live because it's a `ref`, not a plain value.

**Slots.** A slot is a render-function callback the parent passes to the child. A *scoped* slot receives *scope data* from the child — `{ row, col, value }` in this case — and returns VNodes. The child calls `slots.cell({ row, col, value })` to get the parent's rendering for that cell. Named slots work the same way: `slots.header()` renders whatever the parent put in `<template #header>`. The child decides *where* to place each slot; the parent decides *what* each slot looks like.

**Provide/inject.** The root component calls `provide(KEY, value)` where `KEY` is a typed `InjectionKey<T>`. Any descendant calls `inject(KEY)` to read it. Importantly, if the provided value is a `ref`, descendants see the *same ref* — changes anywhere propagate through normal Vue reactivity, not through any event bus or prop drilling.

## Walkthrough

The demo has two tabs: **Composables** and **Scoped Slots**.

**Composables tab:**

- `useMouse` registers a `mousemove` listener in `onMounted` and removes it in `onUnmounted`. It returns `{ x, y }` as `ref`s. The dot on the canvas follows your cursor in real time — not because of any code in `App`, but because `App` just renders `mouseX.value` and `mouseY.value`, which are reactive.
- `useFetch` runs a `fetch` call in `onMounted`, sets `loading`, then resolves to `data` or `error`. App consumes `{ data: posts, loading, error }` with no knowledge of how the fetch is performed. Swap the URL or the fetch strategy inside the composable and the component never changes.

**Scoped Slots tab (DataTable):**

- `DataTable` receives `rows` and `columns` as props. It renders the `<table>` boilerplate — header row, body iteration, striped rows, hover state.
- For each cell it calls `slots.cell({ row, col, value })`. The parent fills this slot and returns different markup depending on `col.key`: a monospace badge for IDs, bold text for titles, muted text for body. The same slot callback handles every column; the parent branches on `col.key`.
- The `header` and `footer` named slots let the parent inject a custom caption and attribution line without `DataTable` needing a `title` or `footer` prop for every possible use case.
- **Theme via provide/inject.** `App` provides `{ accent }` (a `ref`) at the root. `DataTable` injects it to pick its border and text accent colors. Clicking Emerald / Sky / Violet at the top right changes `accent.value` once; both the tab buttons and the table borders update — no props were threaded through.

**Composition vs Options API.** Everything here uses the Composition API (`setup`, `ref`, `computed`, `provide`, `inject`). The key advantage is *extractability*: `useMouse` and `useFetch` cannot exist in the Options API because `mounted` and `data` are instance hooks, not composable functions. Options API expresses behavior as a bag of named options; Composition API expresses it as plain functions that compose.

## Tools

- **Vue 3 Composition API** (`ref`, `computed`, `onMounted`, `onUnmounted`) — the foundation of composables; every Composition API primitive is callable inside a composable.
- **`provide` / `inject`** — pass data down the component tree without prop drilling; use a typed `InjectionKey<T>` for safety.
- **Slots API (`slots.header()`, `slots.cell(scope)`)** — call named or scoped slot functions inside `setup`'s returned render function; the child calls it, the parent fills it.
- **`defineComponent`** — wraps a component with full TypeScript inference; no SFC compiler required when using render functions.
- **Vue DevTools (browser extension)** — inspect the component tree, watch injected values, and see which slot rendered what; the "Provide/Inject" panel shows the full provide chain at a glance.
- **Vite + `@vitejs/plugin-vue`** — powers the dev server; the plugin compiles `.vue` SFCs, but render-function components like these work without it.
- **`console.log` inside a composable** — fastest way to verify that `onMounted`/`onUnmounted` fire correctly and that the returned refs are updating; add temporary `watchEffect(() => console.log(x.value))` in the composable while debugging.
- **Network panel (DevTools)** — verify that `useFetch` fires exactly once per mount and that the cleanup path does not fire a redundant request on unmount.
