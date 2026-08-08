---
title: "React — From Components to Architecture: Concepts Ladder"
tags: [react, study-guide, concepts, frontend]
---

# React — From Components to Architecture

React is a small idea with large consequences: describe what the UI should look like right now, and let the library figure out how to make the screen match. This ladder climbs from that first idea — a component is a function that returns a description — all the way to architecting a production app where some components never touch the browser at all. Each rung names the concept cluster, explains why it matters, and gives you a single concrete handle: the thing you can do (and explain) that proves you own the rung before stepping to the next.

---

## Rung 1 — [Beginner] JSX and the Component Model

**Cluster:** What a component is, JSX as a description (not HTML), elements vs. components, the single-root rule and Fragments, expressions in braces, conditional and list rendering, and the mental model that a component is just a function that returns a description of UI. Why JSX compiles to plain function calls (the runtime's `jsx()` factory) and why that matters.

JSX is syntactic sugar that the build tool transforms into calls to React's `jsx()` factory — every angle bracket is really a function call that returns a plain JavaScript object describing a node. Understanding this dissolves a class of future bugs: JSX is not HTML, it is a data structure. A component is a function from props to that data structure; React calls it, compares the result to the last result, and updates only what changed.

**Handle:** Build a static profile-card page from three nested components you wrote yourself — header, body, footer — passing nothing but using conditional rendering and a mapped list. You can explain, line by line, what each piece of JSX becomes after compilation.

---

## Rung 2 — [Beginner] Props and Composition

**Cluster:** Passing data down via props, props as read-only, default and destructured props, `children` as a prop, composition over configuration, lifting shared UI into reusable components, and the one-way data flow rule. Why mutating props is forbidden and what "data flows down" actually buys you.

Props are the public API of a component: a plain object the parent owns and the child reads. Making them read-only is what keeps data flow predictable — if children could write back up, you would have no reliable mental model of when or why the screen changes. `children` is just another prop key, which means any component can act as a layout shell, accepting arbitrary UI as its content rather than encoding that content in configuration.

**Handle:** Refactor the rung-1 page into a generic, reusable `Card` component that accepts a `title`, body content via `children`, and an optional `badge` prop — then render three different cards from one component. Nothing is hardcoded; everything configurable comes through props.

---

## Rung 3 — [Novice] State, Events, and useState

**Cluster:** Local component state with `useState`, event handlers, controlled inputs, state-driven re-rendering, immutable updates (replace, never mutate), updater functions for state derived from previous state, lifting state up to a common parent, and the difference between state and props. Why setting state schedules a render rather than changing the screen synchronously.

`useState` returns a snapshot of a value and a setter. Calling the setter does not change the variable you hold — it tells React "schedule a re-render and give the component a new snapshot." This is why `setState(x); console.log(x)` still shows the old value: the variable you captured is from the current render, and the new one does not exist yet. Immutable updates matter for the same reason: React uses referential equality to detect changes, so mutating in place means it never sees a difference.

```mermaid
sequenceDiagram
    participant Render1 as Render #1
    participant React
    participant Render2 as Render #2
    Render1->>React: setCount(x), schedule a re-render
    Render1->>Render1: console.log(x), still the old snapshot
    React->>Render2: begin the new render
    Render2-->>Render2: count is now the new snapshot
```

*Calling the setter never changes the variable you're holding — it just asks React for a future render with a new one.*

**Handle:** Build a working to-do list — add, toggle-complete, and delete items — with a controlled text input. State lives in the right place (lifted to the list parent), updates are immutable, and you use the functional updater form (`setItems(prev => ...)`) where the next state depends on the previous.

---

## Rung 4 — [Novice] Effects and Synchronizing with the Outside World

**Cluster:** `useEffect` for synchronizing with external systems (network, subscriptions, timers, non-React widgets), the dependency array, cleanup functions, why effects run after render, the meaning of an empty vs. populated vs. omitted dependency array, and Strict Mode's deliberate double-invocation in development. Fetching data in an effect and handling race conditions with cleanup.

An effect is not a lifecycle hook in the classical sense — it is a synchronization mechanism. The question it answers is: "given the current state and props, what external side effect should currently be active?" The dependency array tells React when to re-synchronize. Strict Mode intentionally mounts-unmounts-remounts every component in development to expose effects that are not properly cleaned up; if double-invocation breaks your app, the cleanup function is missing or wrong.

**Handle:** Wire the to-do app to a fake API: load items on mount, show a loading state, and cancel or ignore a stale request when dependencies change — proving your cleanup function prevents a race condition you can demonstrate (e.g., by slowing the network and rapidly changing the dependency).

---

## Rung 5 — [Intermediate] The Hooks Toolkit and the Rules of Hooks

**Cluster:** The full core toolkit and when each applies: `useRef` (mutable boxes and DOM access), `useReducer` (state machines and complex transitions), `useContext` (reading shared values), `useMemo`/`useCallback` (referential stability and expensive computation), plus the Rules of Hooks (top level only, same order every render) and *why* they exist — hooks are positional, tied to call order. How `useState` is really `useReducer` underneath.

React stores hooks in a linked list keyed by call order. Every render must call the exact same hooks in the exact same sequence; a conditional hook would shift every subsequent hook to the wrong slot in the list, silently corrupting state. `useReducer` is the right tool when the next state depends on the previous state in non-trivial ways or when multiple sub-values move together — it makes transitions explicit and testable as pure functions. `useMemo` and `useCallback` exist to preserve referential identity across renders, not primarily to save computation.

**Handle:** Rewrite the to-do app's state with `useReducer` (actions: `add` / `toggle` / `delete` / `clear`), add a `useRef` to auto-focus the input on mount, and articulate exactly why a hook inside an `if`-statement breaks React. You can map each hook to the problem it solves.

---

## Rung 6 — [Intermediate] When NOT to Use an Effect

**Cluster:** The most common React anti-pattern: reaching for `useEffect` when you shouldn't. Deriving values during render instead of syncing to state, transforming data without an effect, handling user events in event handlers (not effects), resetting state with a `key`, the effect-chain trap, and the distinction between "reacting to a render" vs. "reacting to an event." Recognizing effects that exist only to copy props or state into other state.

If an effect's only job is to watch one piece of state and write a derived value into another piece of state, you have an effect-chain: every render triggers the effect, which schedules another render, which triggers the effect again. The fix is almost always to compute the derived value inline during render — it runs synchronously, requires no cleanup, and never lags a frame behind. The rule of thumb: effects are for *external* systems. If there is no external system involved, there probably should not be an effect.

```mermaid
flowchart TD
    subgraph Chain["Effect-chain: costs an extra render every time"]
    A[State changes] --> B[Render]
    B --> C[Effect fires]
    C --> D[Effect writes derived state]
    D --> B
    end
    subgraph Direct["Derive during render: no extra render"]
    E[State changes] --> F[Render]
    F --> G["derived = compute(state)"]
    end
```

*The effect version loops back through another render; deriving inline settles in the same pass.*

**Handle:** Audit the to-do app (plus a deliberately over-effected example you construct) and delete every unnecessary effect — converting derived state to render-time computation and moving event logic out of effects — until only true external-synchronization effects remain. You can justify each survivor.

---

## Rung 7 — [Advanced] The Rendering Model: Reconciliation, Keys, and the Compiler

**Cluster:** How React renders — the render phase vs. commit phase, diffing/reconciliation, why React re-renders children when a parent renders, the role and rules of keys (stable identity, never index-as-key for reordering lists), batching, bailout conditions, `React.memo` and referential equality, and what the React Compiler (auto-memoization, stable as of v1.0 released October 2025) changes about manual `useMemo`/`useCallback`. Reading why a component re-rendered.

Reconciliation is React comparing the tree returned by this render to the tree returned by the last render. Keys give React a stable identity for list items across renders; using array index as a key for a reorderable list causes React to reuse the wrong DOM node and component instance — corrupting local state and misplacing input focus. The React Compiler (v1.0, stable, integrated with Next.js ≥ 15.3.1, Vite, and Expo) automatically inserts memoization at build time, which reduces but does not eliminate the need to understand referential equality — you still need the mental model to diagnose cases the compiler does not optimize. Check the current React Compiler docs for opt-out directives and configuration specifics, as they evolve.

```mermaid
flowchart TD
    A["List reorders: [Cat, Dog] to [Dog, Cat]"] --> B{"Key strategy?"}
    B -->|"index as key"| C["React sees key 0 and key 1 unchanged,<br/>reuses the same DOM node and instance in place"]
    C --> D["Wrong item keeps the old local state and focus"]
    B -->|"stable id as key"| E["React matches by id and moves the right node"]
    E --> F["State and focus follow the correct item"]
```

*Same reorder, two key strategies — one preserves identity, the other silently swaps it.*

**Handle:** Diagnose and fix a list that loses input focus and corrupts state on reorder (a classic index-key bug), then use the React DevTools Profiler to identify and eliminate one wasteful re-render — explaining whether the Compiler would have handled it automatically. Check current docs for the Compiler's exact stability and config story.

---

## Rung 8 — [Advanced] State Architecture: Context, Co-location, and Tradeoffs

**Cluster:** Architecting state across a real app — local vs. lifted vs. global, co-locating state near where it's used, the cost of Context (every consumer re-renders on value change) and how to mitigate it (splitting contexts, memoizing values, stable references), server-state vs. client-state as distinct categories, and the tradeoffs between Context, a reducer-based store, and external libraries (Zustand/Jotai/Redux Toolkit-style for client state; TanStack Query for server state) without dogma. `forwardRef` and `useImperativeHandle` for DOM access across component boundaries — and why refs are a last resort.

Context is not a performance solution — it is a convenience solution for avoiding prop drilling. Every time the context value changes, every subscribed consumer re-renders, regardless of whether it uses the changed part of the value. Splitting a large context into smaller ones (one for stable values, one for frequently-changing values) is the most straightforward mitigation. Server state — data that lives on a server and may be stale — has fundamentally different requirements from client state, and tools like TanStack Query exist precisely to manage cache, staleness, deduplication, and background re-fetching rather than shoehorning that into `useState`.

**Handle:** Take a multi-screen app with prop-drilling and state sprawl, produce a written state map (what is local, what is lifted, what is contextual, what is server-state), and refactor accordingly — splitting one bloated context to kill a re-render storm and justifying every placement decision.

---

## Rung 9 — [Expert] Concurrency, Suspense, and Performance at Scale

**Cluster:** React's concurrent rendering and the tools that ride on it: `useTransition` (marking non-urgent updates so React can interrupt them), `useDeferredValue` (deferring expensive derived UI until the browser is idle), Suspense for declarative loading boundaries, error boundaries paired with Suspense for resilient UIs, the `use()` API for reading promises and context — including its unique ability to be called conditionally and inside loops, unlike any other hook, code-splitting with `lazy`/Suspense, and large-list strategies (virtualization/windowing). Keeping a heavy UI responsive under load.

`useTransition` lets you mark a state update as non-urgent: React will start rendering the update but can interrupt it if a more urgent update (like a keystroke) arrives, keeping the UI responsive. `useDeferredValue` defers updating a derived value until after urgent renders are committed — useful for expensive filtered lists. `use()`, introduced in React 19, reads a Promise or context synchronously inside a component; React will throw to the nearest Suspense boundary while the Promise is pending and resume when it resolves. Critically, `use()` can be placed inside conditionals and loops, making it uniquely flexible. Verify current API shape and behavior at react.dev before relying on edge cases.

**Handle:** Build a search-over-large-dataset screen that stays responsive: wrap the filtering update in a transition, use `useDeferredValue` for the expensive results list, add a Suspense boundary with an error boundary fallback for a lazily-loaded detail panel, and demonstrate via the Profiler that typing never blocks.

---

## Rung 10 — [Master] Server Components and Full-App Architecture

**Cluster:** Architecting a modern React app end to end — React Server Components (run only on the server, zero client bundle cost, direct data and secret access) vs. Client Components (`'use client'` boundary), how the two compose (Server Components can render Client Components as children; the reverse requires passing Server Component output as `children` props), Server Functions (the current canonical term; `'use server'` directive, formerly called "Server Actions"), the form/action hooks (`useActionState`, `useFormStatus`, `useOptimistic`) for mutations with progressive enhancement, streaming and Suspense on the server, the rendering spectrum (static / server / streaming / client), framework integration (Next.js App Router is the primary production vehicle today), and testing the whole thing (React Testing Library philosophy: test behavior over implementation, async/Suspense utilities). Owning the full data-flow and rendering strategy of a production app.

React Server Components render on the server before the client bundle is assembled — they never ship their code to the browser and can directly access databases, secrets, and the filesystem. The `'use client'` directive marks the boundary at which code transitions to the client bundle; everything above that boundary in the import tree is a Server Component by default. Mutations flow through Server Functions (`'use server'`), which can be called from Client Components as async functions or wired as form `action` props. `useActionState` tracks the pending/error/result state of a Server Function call; `useFormStatus` exposes the pending state to child inputs within the same form; `useOptimistic` lets you apply an optimistic update immediately and roll it back if the function fails. These APIs are stable as of React 19 — check react.dev for any surface-area changes, as this area moves fast.

```mermaid
flowchart TD
    A["Server Component"] -->|"imports and renders directly"| B["Client Component"]
    C["Server Component"] -->|"renders, passes result as children prop"| D["Client Component wrapper"]
    D -->|"renders {children}"| E["Server Component output"]
    F["Client Component"] -.->|"cannot import a Server Component"| G["blocked"]
```

*The only way a Server Component's output ends up inside a Client Component is via `children` — never a direct import.*

**Handle:** Design and document the architecture for a real feature in an RSC-capable framework: decide server vs. client for each component, implement one mutation as a Server Function with optimistic UI via `useOptimistic`, stream the page with Suspense, and write behavior-focused tests for both a Client Component and the Server Function. Produce an architecture decision record explaining every boundary. Verify exact API names and limits against current docs before shipping.

---

*Verify fast-moving details — especially Rung 7 (Compiler config), Rung 9 (`use()` edge cases), and Rung 10 (Server Functions surface area) — against [react.dev](https://react.dev) before relying on them in production code. These areas evolved significantly through 2024–2025 and continue to move.*
