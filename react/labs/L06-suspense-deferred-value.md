# Suspense & useDeferredValue

> React's concurrent features let you tell the renderer which updates are urgent and which can wait — so the UI stays responsive even when a slow render is in flight.

## Intuition

Imagine a restaurant that takes orders two ways: dine-in (urgent, table is watching) and catering orders (non-urgent, can fulfill between rushes). The kitchen never pauses the urgent dine-in ticket to finish a catering run. It takes the dine-in ticket first, and fits the catering work into idle moments.

`useDeferredValue` works the same way. Your input value is the dine-in ticket — urgent, processed immediately. The filtered list is the catering order — React will rerender it when the urgent work is done, not before. The old list stays visible (slightly dimmed) until the new one is ready, instead of freezing the input.

`Suspense` is a different restaurant metaphor: the waiter brings you bread while your main course is being cooked. The fallback is the bread. React shows it until the async component is ready, then swaps seamlessly.

## What's actually happening

React's **concurrent renderer** can interrupt and resume render work. That's what makes these APIs possible.

**`useDeferredValue(value)`**
Returns a copy of `value` that **trails** the original. React updates the urgent version synchronously (re-rendering anything that reads it), then schedules the deferred version at lower priority. If a new urgent update arrives before the deferred render finishes, React throws away the deferred work and starts over with the latest deferred value. The input is never blocked.

Compared to `setTimeout`: `useDeferredValue` is cooperative with React's scheduler — it doesn't add arbitrary delay, it just yields to higher-priority work. `setTimeout` adds real wall-clock delay and can't be cancelled.

**`startTransition(() => setState(…))`**
Marks a state update as non-urgent. React still runs it synchronously in the same event, but if a more urgent update arrives (another keystroke) before it commits, React can interrupt and restart. `useDeferredValue` is `startTransition` for a value you don't control.

**`Suspense`**
When a component throws a Promise (via `React.lazy`, or a data-fetching library), React walks up the tree to find the nearest `<Suspense>` boundary and renders its `fallback` instead. When the promise resolves, React rerenders the children. Multiple siblings can suspend simultaneously — React coordinates them to avoid a cascade of spinners.

**Error boundaries**
When a component throws during render (not a Promise, a real error), React looks for the nearest class component that implements `getDerivedStateFromError`. That component catches the error and returns new state, triggering a fallback render. `componentDidCatch` is for side effects (logging). Hooks cannot be error boundaries — class components only.

**`createPortal(children, domNode)`**
Renders `children` into `domNode` instead of the current DOM parent, while keeping them in the React tree. Events bubble through the React tree, not the DOM tree. Context works normally. Use it for modals, tooltips, and dropdowns that need to escape `overflow:hidden` or a `z-index` stacking context.

## Walkthrough

The demo has four tabs, each isolating one concept.

**useDeferredValue tab**

There are 2000 items. Each `SlowItem` burns ~0.2ms of CPU on purpose — so rendering 100 filtered items costs around 20ms, enough to feel janky.

- Toggle to **Sync mode** and type quickly. Every keystroke forces a synchronous re-render of the full list before the input updates again. The input lags or freezes.
- Switch to **useDeferredValue mode**. The input updates instantly on every keystroke. The list lags behind by at most one render cycle. The state panel shows both the urgent value (what you typed) and the deferred value (what the list is rendering). When they differ, the list dims (`opacity-60`) and shows "stale" — React is working on catching up but the old results are still visible.

The key insight: `deferredQuery !== query` tells you whether a stale render is in flight. You can use this to show a loading indicator without any async operation.

**Suspense tab**

Clicking "Reload" remounts the lazy component. `React.lazy` wraps a dynamic `import()` — here it's faked with a 1.5s `setTimeout`. While the module resolves, `<Suspense fallback={<Spinner/>}>` renders the spinner. When the promise resolves, React swaps in the real component. The `key` prop on `<Suspense>` forces a remount so you can see the fallback repeatedly.

**Error boundary tab**

Toggling "throw error" makes `BrokenWidget` throw during render. The `ErrorBoundary` class component catches it via `getDerivedStateFromError`, stores the error in state, and renders the fallback. The rest of the app is completely unaffected — the boundary contains the damage. Clicking "Try again" calls `setState({ error: null })` to reset the boundary. The `key` on `<ErrorBoundary>` automatically resets it when the throw toggle changes.

**Portal tab**

The button is rendered deep inside the layout. Clicking it renders a modal via `createPortal(…, document.body)`. Open DevTools → Elements and watch the modal appear as a direct child of `<body>`, not inside the component hierarchy. Despite the DOM escape, the close button's `onClick` still fires correctly because React event delegation works on the React tree.

## Tools

- **React DevTools → Profiler** — record an interaction and find exactly which components re-rendered, how long each took, and whether a deferred render was interrupted. Essential for diagnosing jank.
- **React DevTools → Components** — inspect the `deferredValue` in the hook list; watch it trail the real value while you type.
- **`useDeferredValue`** — use when you have a value that drives an expensive render but you don't own the state setter (e.g., the value comes from a parent). If you own the setter, prefer `startTransition`.
- **`startTransition`** — use when you own the state setter and want to mark a transition as non-urgent (e.g., tab switches, page navigation).
- **`React.lazy` + `Suspense`** — use for code-split route components and data-fetching boundaries. Every route boundary should be wrapped in a `Suspense` fallback.
- **`ErrorBoundary`** — wrap each major feature section independently so one broken widget can't blank the whole page. Log errors in `componentDidCatch` to your error tracker.
- **`createPortal`** — use for modals, tooltips, dropdowns, and any UI that must escape a stacking context or `overflow:hidden` ancestor.
- **Chrome DevTools → Performance panel** — record while typing in sync vs deferred mode; compare "Long tasks" (red marks). Sync mode will show 50ms+ tasks; deferred mode will show short urgent tasks followed by a deferred render.
- **DevTools → Performance Monitor** — watch "Frames/sec" drop to under 30 in sync mode vs staying at 60 in deferred mode during fast typing.
