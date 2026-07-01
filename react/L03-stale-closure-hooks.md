# Stale closures & custom hooks

> React closures freeze the world at render time — understanding exactly what that means is the difference between effects that work and effects that lie to you.

## Intuition

Imagine you write yourself a sticky note that says "the score is 0, remind me every 30 seconds." You hand it to a robot and walk away. The score changes to 5, then 10. The robot doesn't care — it faithfully reads your note and keeps announcing "score is 0" because **the note never changed**.

That note is a closure. Every time React renders your component it creates a fresh snapshot of all the local variables. An effect callback captures that snapshot. If the effect doesn't re-run (because the dependency array doesn't include the value), it keeps reading the old snapshot forever — a **stale closure**.

## What's actually happening

**Closures in JavaScript** are functions that close over variables in the scope where they were created. In React, every render creates new variables (`count`, `items`, etc.) and new function objects that close over them. After a render, that generation's variables are frozen; only a re-render produces a new generation.

`useEffect` is given a callback on each render. Whether that callback **replaces** the previous one depends on the dependency array:

- `[]` — effect runs once; the callback is from the *first* render and never replaced. Its closed-over values are forever stale.
- `[count]` — effect re-runs each time `count` changes; the new callback closes over the *current* `count`.
- no array — effect re-runs after every render (rarely correct).

Two escape hatches avoid re-running while still reading fresh data:

1. **Functional updater** — `setState(prev => prev + 1)` reads the latest state from React, not from the closure.
2. **Ref pattern** — store the latest value in a `ref` (`ref.current = value` in a separate effect); the interval reads `ref.current` instead of the closed-over variable.

**Derived vs stored state:** if a value can be computed from existing state, computing it is always safer than storing it separately. Stored copies require manual synchronization — miss one `setState` call and they drift. `items.length` is always `items.length`; a separate `count` state is only correct if you remember to update it everywhere.

**Rules of hooks — and why:** hooks must be called at the top level, never inside conditions or loops. React tracks hooks by *call order*. If a condition skips a hook on one render, the order shifts and every subsequent hook reads the wrong slot — silent corruption. The rule isn't arbitrary taste; it's a consequence of the implementation.

**Custom hooks** are just functions whose names start with `use`. They can call other hooks, and they can encapsulate the full stateful logic — state, effects, memoization — behind a clean interface. The *logic* is reusable without the JSX.

**`useReducer`** replaces `useState` when state transitions are complex or when multiple pieces of state always update together. A reducer centralizes the logic and makes every transition explicit and testable.

## Walkthrough

The PoC has three tabs, each isolating one concept.

### Tab 1 — Stale closures

Two counters, both increment via `+1` and both run `setInterval` to log what they see.

**Buggy counter:** `useEffect` is given `[]`. The interval callback closes over `count = 0` at mount time. Click `+1` several times and watch the log: it always says `count = 0` no matter how high the displayed count climbs. The displayed value is correct because `setCount` works fine; only the *interval's reading* of `count` is stale.

**Fixed counter:** a second `useEffect` syncs `count` into a `ref` on every render (`countRef.current = count`). The interval reads `countRef.current` instead of the closed-over `count`. Because refs are mutable objects that survive renders, `countRef.current` is always the latest value. The dep array stays `[]` safely because nothing inside the interval's callback is a closed-over primitive.

### Tab 2 — Derived vs stored state

An items array and a text input. Add items with Enter or the Add button; remove the first item.

The **stored count** (red panel) is a `useState` initialized to 3 and incremented on Add. But the "Remove first" button only removes from the array — it "forgets" to decrement the count. The two pieces of state drift immediately. This is a realistic bug: it's easy to update state in the happy path and miss it in edge paths.

The **derived count** (green panel) is just `items.length` — not stored anywhere, computed on every render. It's impossible to forget because there's nothing to maintain.

### Tab 3 — Custom hooks

**`useToggle(initial?)`** wraps `useState` with a stable `toggle` callback built from `useCallback`. The stability matters: if `toggle` were a plain arrow function declared in render, it would be a new function object every render, breaking `React.memo` children that receive it as a prop.

**`useFetch<T>(url)`** uses `useReducer` to drive three states — loading, data, error — atomically. A plain multi-`useState` version risks showing stale data while the loading flag is also true. The reducer makes every transition explicit. The effect also creates an `AbortController` and cancels the request on cleanup (when the URL changes or the component unmounts), preventing a response from a superseded request from clobbering the current one. Switch between post IDs quickly: the previous fetch is cancelled, never lands.

## Tools

- **React** — `useState`, `useEffect`, `useReducer`, `useCallback`, `useRef` are the primitives this PoC is built on; reach for them in exactly this hierarchy before adding libraries.
- **`useReducer`** — prefer over multiple `useStates` when state transitions have more than one branch or when several fields always change together.
- **`useCallback` / `useMemo`** — stabilize function and object references so memoized children don't re-render unnecessarily; the dep array rules are identical to `useEffect`.
- **React DevTools (browser extension)** — shows the component tree, each component's current state/props, and whether hooks have the values you expect; use it when a component behaves as if it's reading stale data.
- **React DevTools → Profiler panel** — record an interaction to see which components re-rendered, how long each took, and *why* (what prop/state changed); essential for diagnosing unnecessary renders caused by unstable references.
- **Chrome DevTools → Sources → breakpoints** — step into an effect callback and inspect closure variables directly; use when the log-based approach isn't enough to pinpoint exactly which snapshot is captured.
- **`eslint-plugin-react-hooks`** — the `exhaustive-deps` rule statically detects missing dependency-array entries; this is the compiler-level enforcement of the rules of hooks and catches stale closures before they reach production.
- **`AbortController`** — the Web Platform primitive for cancelling fetch; always pair it with async effects that fire off network requests so that navigating away or changing params doesn't deliver stale responses.
