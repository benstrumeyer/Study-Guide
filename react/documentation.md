# React — Reference

> Original reference written to mirror the scope of this skill's lesson ladder. Authoritative source: react.dev (https://react.dev/learn) and the API reference (https://react.dev/reference/react).

## JSX and the component model

A React component is a function that takes props and returns a description of UI (a React element tree). JSX is sugar for `React.createElement`/`jsx` calls — `<Foo bar={1}/>` becomes a call producing a plain object, not DOM. Components must start with a capital letter (lowercase is treated as a host/DOM tag). Rendering is **declarative**: you describe what the UI should look like for the current state, and React figures out the DOM operations.

Keep components **pure** during render: no side effects, no mutation of props/state/module variables, same inputs → same JSX. Side effects belong in event handlers or effects.

## Props and composition

Props are the read-only inputs to a component; data flows one way, parent → child. Composition (passing elements via `children` or render props) is React's answer to most reuse problems — prefer it over inheritance, which React doesn't use. Lifting state up (moving shared state to the closest common ancestor) coordinates sibling components.

## State and events

`useState` returns the current value and a setter. State updates are **asynchronous and batched** — calling the setter schedules a re-render; reading the variable immediately after still sees the old value. Use the functional updater `setCount(c => c + 1)` when the next value depends on the previous, especially across multiple updates in one handler. State should be treated as immutable: replace objects/arrays, never mutate in place. Event handlers receive synthetic events; React uses delegation under the hood but the API matches the DOM.

## Effects and the lifecycle

`useEffect` runs *after* the browser paints, for synchronizing with external systems (subscriptions, network, DOM measurements, non-React widgets). The dependency array controls re-runs: `[]` = after mount, `[a, b]` = when a/b change, omitted = every render. Return a cleanup function to tear down subscriptions/timers — it runs before the next effect and on unmount. In React 18+ Strict Mode, effects mount→unmount→remount in dev to surface missing cleanup.

## Hooks, deeply, and the rules

Hooks are functions starting with `use` that hook into React features. **Two rules, enforced by lint:** call hooks only at the top level (never in conditions, loops, or nested functions) and only from React functions. The reason is that React tracks hook state positionally by call order. Core hooks: `useState`, `useReducer` (for complex/related state transitions), `useRef` (mutable box that doesn't trigger renders; also DOM refs), `useMemo`/`useCallback` (cache values/functions across renders), `useContext`, `useLayoutEffect` (runs synchronously before paint — for measurements that must avoid flicker), `useId`, `useTransition`, `useDeferredValue`, and `use` (read a promise/context, React 19).

## When NOT to use effects

A major modern theme. Don't use effects to: transform data for rendering (compute it during render, memoize if expensive); reset state on prop change (use a `key`); handle user events (put logic in the handler); or sync state that could be derived. Effects are for *synchronizing with systems outside React*. Overusing them causes extra renders, waterfalls, and bugs.

## Rendering, reconciliation, and keys

When state changes, React re-renders the component and **diffs** the new element tree against the previous one (reconciliation). It reuses DOM nodes where the element type matches at the same position; differing types unmount and remount. **Keys** give list children a stable identity across renders so React can match, reorder, and preserve their state — use stable IDs, never array indices for dynamic lists. Changing a component's `key` is the deliberate way to force a full remount and reset its state.

## State architecture, context, and tradeoffs

Keep state as local as possible; lift only what's shared. `useContext` distributes values without prop-drilling but **any context value change re-renders all consumers** — split contexts by update frequency, memoize provider values, or reach for a store (Zustand, Redux Toolkit, Jotai) when you need selectors and fine-grained subscriptions. Server cache state (data from APIs) is a different problem than client UI state — use TanStack Query / RTK Query rather than stuffing it into context.

## Concurrency, Suspense, and performance

React 18's concurrent renderer can interrupt, pause, and resume rendering. `useTransition` marks updates as non-urgent so typing stays responsive while an expensive list re-renders; `useDeferredValue` lets a value lag behind. **Suspense** lets a component "wait" for async work and show a fallback, composing loading states declaratively. Performance levers: avoid unnecessary renders (`React.memo`, stable callbacks, state colocation), virtualize long lists, and use the React DevTools Profiler before optimizing. React 19's compiler can auto-memoize, reducing manual `useMemo`/`useCallback`.

## Server Components and app architecture

React Server Components (RSC) render on the server, never ship their JS to the client, and can access server resources directly (DB, filesystem) — they reduce bundle size and let you fetch data without a round trip. They interleave with Client Components (`"use client"`), which provide interactivity and state. Server Actions (`"use server"`) let client code invoke server functions for mutations. Frameworks (Next.js App Router) orchestrate the RSC payload, streaming, and caching. The architectural shift: think in terms of where code runs (server vs client boundary) as a first-class design decision.
