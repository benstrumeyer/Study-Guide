# Reactive form (Vue)

> Vue's reactivity is a spreadsheet for your UI: change one cell and every formula that depends on it recomputes, and only the affected cells repaint — automatically, with no "when X changes, update Y" wiring.

## Intuition

In a spreadsheet you write `=A1+B1` once and forget it; change `A1` and the total just updates. Vue works the same way. Your state cells are `ref`s. Your formulas are `computed`s. The visible sheet is the DOM. You never manually push updates around — you change a cell, and everything downstream reacts.

## What's actually happening

Vue wraps reactive state in **proxies**. When a `computed` (or the render function) *reads* a `ref`, Vue records that dependency — "this computation depends on this value" (**track**). When you later *write* the `ref`, Vue looks up everything that read it and re-runs them (**trigger**). A `ref`'s value lives behind `.value` precisely so reads and writes can be intercepted; in templates Vue unwraps it for you.

A `computed` is a *derived* value: it caches its result and only recomputes when one of its tracked dependencies actually changes. The render then patches **only** the DOM nodes whose inputs changed — a targeted update, not a full re-render. This is "fine-grained reactivity": the dependency graph, not a diff of the whole tree, decides what updates.

## Walkthrough

This PoC is a Vue 3 app mounted through the lab's framework-agnostic `mount(el)` hook — proving non-React PoCs live in the same shell — built with render functions (`h(...)`) so the whole thing is one self-contained file with no SFC build step.

State: two `ref`s, `name` and `email`. Derived values: `emailValid = computed(() => /regex/.test(email.value))` and `canSubmit = computed(() => name non-empty && emailValid)`. Notice these are *derived, never stored* — there is no `isValid` variable you must remember to update; it's recomputed from its sources whenever they change.

Interactions:
- Typing in a field runs `model.value = e.target.value`. That write **triggers** every computed and render that read it.
- The email error message is conditional on `emailValid` — it appears/disappears with no explicit toggle, because its visibility is a function of reactive state.
- The submit button's `disabled` is bound to `!canSubmit`; it enables itself the instant both conditions hold.
- The right-hand **live preview** reads `name`/`email`/`canSubmit` directly, so it mirrors the form keystroke-by-keystroke — the clearest demonstration that one source of truth drives multiple views.
- Submitting reads the current values into a confirmation; editing again clears it (another reactive dependency).

The mount function returns a cleanup that calls `app.unmount()`, so navigating away tears the Vue app down cleanly inside the React shell.

## Tools

- **Vue 3 reactivity runtime** (`ref`, `computed`, proxy track/trigger) — the entire lesson; use `ref` for state, `computed` for anything *derived* from it.
- **Render functions (`h`)** — used instead of `<template>` only to keep the PoC one dependency-light file; semantics are identical to `<script setup>`.
- **`mount(el)` hook** — the lab's framework-agnostic mount; how a non-React app lives inside the React shell, with a cleanup that calls `app.unmount()`.
- **Vue DevTools (browser extension)** — inspect the component tree and, crucially, watch `ref`/`computed` values update live and see which dependencies triggered a re-render; the primary Vue debugging tool.
- **`watchEffect` / `console.log` in a computed** — quick way to log exactly when a dependency fires during development.
- **Vite** — dev server / HMR powering the shell; Vue SFCs compile through `@vitejs/plugin-vue` when you use `.vue` files.

This same `ref → computed → DOM` model, scaled up, is what `v-model`, watchers, and component reactivity are built on.
