# Fiber reconciler visualizer

> React does not touch the DOM while figuring out what changed — it works on an invisible copy of the component tree, then swaps it in all at once — and understanding exactly where that split is explains every surprising behavior from tearing to stale closures.

## Intuition

Think of a theater stage being re-dressed between acts. The audience (the DOM) keeps watching act one while the crew works on act two's set pieces behind a curtain (the work-in-progress tree). Only when every prop is in place does the curtain drop and the swap happen — instantly, from the audience's point of view. That moment of dropping the curtain is the **commit phase**.

The script the crew follows is **reconciliation**: compare last act's notes (the current fiber tree) against the director's new vision (the result of calling your components), and produce a minimal list of scene changes. The two copies of the set existing at the same time is **double buffering**.

## What's actually happening

### Fibers

A **fiber** is an object React maintains for every node in your component tree. It stores component type, props, state, references to parent/child/sibling fibers, and the pending work to do. Each fiber has an **alternate** — its counterpart in the other tree. `currentFiber.alternate === wipFiber` and vice versa.

### Double buffering — two trees always

React keeps two trees:

- **Current tree** — mirrors what the user sees in the DOM right now.
- **Work-in-progress (WIP) tree** — being built by the current render. When a re-render starts, React clones the current fibers (cheap — only changed fields get new allocations) to create the WIP tree.

After commit, React atomically flips the root pointer: WIP becomes current. The old current is now the spare pool, recycled into WIP for the next render.

### Render phase (pure, interruptible)

React walks the WIP tree depth-first. For each fiber it calls your function component (or `render()`), diffs the returned elements against the current tree's children, and builds an **effect list** — a linked list of fibers that need DOM mutations, ref assignments, or effect firings.

This phase is **pure**: it reads state and props, produces new element descriptions, but **never touches the DOM**. Because it is side-effect-free, React can:
- Pause it when a higher-priority update arrives.
- Throw away the half-built WIP tree and restart.
- Eventually run parts of it off the main thread.

`useTransition` and `useDeferredValue` exploit this. They mark an update as low-priority, so the render phase can be interrupted mid-flight and replayed once urgent work finishes.

### Commit phase (synchronous, uninterruptible)

Once the WIP tree is fully reconciled, React enters the commit phase. This runs **synchronously** to completion — no yielding, no interruption. It has three sub-phases:

1. **beforeMutation** — snapshot DOM measurements (`getSnapshotBeforeUpdate`).
2. **mutation** — apply DOM insertions, updates, and deletions. Ref `.current` values are updated here.
3. **layout** — fire `useLayoutEffect` and `componentDidMount`/`componentDidUpdate` synchronously. At this point the DOM is updated but the browser has not painted yet.

After layout, React swaps the root pointer (WIP → current), then asynchronously drains **passive effects** (`useEffect`) in a future microtask/task.

### Tearing

In **legacy synchronous mode**, a render can never be interrupted, so all components in one render see the same store snapshot — no tearing possible. In **concurrent mode**, a render CAN be interrupted, then resumed. If an external store updates mid-render, some components read the old value and some read the new one — **tearing**: the UI is internally inconsistent.

`useSyncExternalStore` (React 18) fixes this by forcing a synchronous re-read after any interruption and restarting the render if the store changed.

### RSC vs client components

**Server Components** run on the server only. They have no state, no hooks, no event handlers. They output a serializable React tree (RSC payload) that the client deserializes. Because they never become fibers in the client's tree (only their output does), there is nothing to hydrate — no JS for those components ships to the browser.

**Client Components** are the classic React components. They ship JS, hydrate, hold state, and respond to user events. RSC and client components compose: a Server Component can render a client island (`"use client"` boundary), and streaming lets the server flush the server-rendered shell before slow data finishes.

## Walkthrough

The demo has three interactive panels:

### Panel 1 — Reconciler walkthrough

Steps through a single `setState` call (counter: 0 → 1) as 8 exact snapshots. Each snapshot shows:

- **Current tree** (left) — the tree the DOM reflects. Nodes are green when live, dimmed when about to be superseded.
- **Work-in-progress tree** (right) — being reconciled. Pending nodes are grey; the active node being reconciled has a blue ring; completed nodes turn green.
- **Phase badge** — tracks Idle → Render phase → Commit phase → Done.

The phase badge turning amber at step 7 marks the exact moment the commit becomes synchronous and uninterruptible. Step 8 shows the pointer swap: the WIP nodes relabel as the new current.

Use **Step** to advance one snapshot and predict the next state before clicking. Use **Play** for an automated walkthrough.

### Panel 2 — Tearing demo

Walks through 5 snapshots showing:

1. Consistent initial state.
2. ComponentA reads the store at value 1 during a concurrent render.
3. React yields; the store updates to 2.
4. ComponentB reads the store — gets 2. The red "Tearing detected" banner fires.
5. `useSyncExternalStore` snapshot: React detects the change and re-reads; both components agree on 2.

The key insight: tearing only happens with external stores read without `useSyncExternalStore`. React's own `useState`/`useReducer` are immune because they are inside the fiber — React controls when they update.

### Panel 3 — startTransition live demo

A real concurrent demo: type in the input to filter 500 items. Observe the label underneath the input:

- While typing, **render phase in progress (deferred: "…")** appears — the input (urgent) and the list (deferred) are in different phases simultaneously.
- Once React commits the list, the label says **committed** and both values agree.

This is the two-tree model in practice: the urgent update commits immediately (the input stays snappy), while the deferred WIP tree renders in the background across yielded slices.

## Tools

- **React (useState, useTransition, useDeferredValue)** — `startTransition` marks work as deferrable so the render phase can yield; `useDeferredValue` keeps a stale copy visible while the new WIP render runs in the background. Reach for these whenever a slow render is blocking a fast input.
- **useSyncExternalStore** — the correct way to read an external store in concurrent React; ensures every component in a render sees the same snapshot. Use it (or a library that wraps it, like Zustand) whenever you integrate a non-React store.
- **React DevTools → Profiler panel** — records every render with commit timing broken into lanes. The flame chart shows which components re-rendered and how long render vs commit took. Use it whenever you suspect unnecessary re-renders or a slow commit.
- **React DevTools → Components panel** — inspect fiber state, props, and hooks in the currently-committed tree; toggle `Highlight updates when components render` to see re-renders in real time.
- **Chrome DevTools → Performance panel** — records main-thread tasks. React's concurrent renders appear as multiple short `performConcurrentWorkOnRoot` tasks interspersed with input/paint tasks; legacy sync renders appear as one long uninterruptible task. Use it to confirm a transition is actually yielding.
- **`why-did-you-render` library** — patches React.memo and PureComponent to log unnecessary re-renders with prop diffs. Use during development when the Profiler shows a component re-rendering unexpectedly.
- **React `<StrictMode>`** — double-invokes render in development to surface impure renders (side effects in the render phase). If your component breaks on the second call, you have a side effect that must move to `useEffect`.
- **Chrome DevTools → Sources → async stack traces** — shows the async boundary between the render phase and `useEffect` callbacks; use when debugging an effect that fires at an unexpected time.
