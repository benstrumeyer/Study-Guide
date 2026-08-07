# useEffect and Context

> `useEffect` synchronizes a component with the outside world — and its cleanup function is the part most developers skip until it burns them.

## Intuition

Think of `useEffect` as a **post-it note stuck to the door after you leave a room**. React renders (paints the room), then — after the browser has drawn pixels — it reads your post-it and does what it says: start a fetch, subscribe to a WebSocket, set a timer. When you leave the room (unmount or re-render), React reads a second post-it: the **cleanup function**. That note says "cancel the timer, unsubscribe the socket" — undoing anything the first note started.

The two traps that catch everyone:

1. **Forgetting the cleanup note.** A fetch resolves after the component unmounts, calls `setState`, and React logs "state update on unmounted component" — or worse, silently corrupts state in another mounted instance.
2. **A wrong dependency array.** Stale closures read old values; an empty `[]` when it shouldn't be misses re-runs; a missing dep means the effect never syncs. React StrictMode catches the first trap by deliberately running effect → cleanup → effect on mount.

`useContext` is simpler: a single `createContext` call produces a context object; a `Provider` wraps your tree and hands down a value; any descendant calls `useContext(ctx)` and gets that value — no prop-drilling through layers of components that don't care.

## What's actually happening

**`useEffect(fn, deps)`**

- Runs *after* the browser commits DOM changes — never during render.
- React compares `deps` by reference (`Object.is`). If any dep changed since last render, the previous cleanup runs, then `fn` runs again.
- `deps = []` means "run once on mount, cleanup on unmount." No array means "run after every render" (rare; almost always a mistake).
- The return value of `fn` is the cleanup function. Return nothing if there is nothing to clean up.

**StrictMode double-invoke**

In development, React mounts → runs effect → runs cleanup → mounts again. This is intentional: it surfaces bugs where cleanup is missing. Your code must survive this cycle. If you see two log lines on first load, that is why.

**`useContext`**

`createContext(defaultValue)` creates a context. The `defaultValue` only matters when there is no matching `Provider` above the consumer. Wrap the tree in `<Ctx.Provider value={...}>` to supply a real value. Every consumer re-renders when `value` changes (by reference). Keep the value stable (wrap in `useMemo` or `useState`) to avoid accidental re-renders.

**Controlled vs uncontrolled inputs**

A **controlled** input has `value={state}` and `onChange` — React is the source of truth. Every keystroke flows: DOM event → `onChange` → `setState` → re-render → updated `value` prop. An **uncontrolled** input has `defaultValue` (or nothing) — the DOM owns the value and you read it with a `ref`. Controlled inputs are easier to validate, transform, and test; prefer them unless you have a good reason not to.

## Walkthrough

The PoC has four interactive sections:

**Fetch on mount (+ cleanup)**

On mount, `useEffect` starts a simulated 900ms fetch wrapped in an `AbortController`. When the fetch resolves, it calls `setPost`. The Event log below tracks every `effect`, `cleanup`, and `abort` event so you can watch them fire in order.

- **Refetch button** — increments a counter in the dependency array, triggering effect → cleanup → new effect. Click it fast and the log shows "cleanup ran → abort" before the previous fetch resolves — preventing stale data from landing.
- **StrictMode trace** — on first load in development, watch for the cleanup/abort pair before the real fetch resolves. That is StrictMode proving your cleanup works.

**Theme via useContext**

A `ThemeCtx` context is created at the top of the file. The root `<Demo>` component wraps everything in `<ThemeCtx.Provider value={{ theme, toggle }}>`. Both `FetchDemo` and `ContextDemo` call `useContext(ThemeCtx)` — they read `theme` and call `toggle` without receiving either as a prop. Toggle the theme and watch both sections respond.

**Controlled vs uncontrolled inputs**

Two inputs sit side-by-side. The controlled input shows its value reflected back from React state in real time — type a character and state immediately mirrors it. The uncontrolled input stores its value in the DOM; React does not know what is in it unless you read a ref. This is the entire difference: who owns the value.

**Event log**

The scrolling log at the bottom is the teaching surface for `useEffect`. Each entry is color-coded: purple for effects, amber for cleanups, red for aborts, green for resolved data. The ordering — effect, then cleanup, then effect again — is exactly the StrictMode lifecycle, visible without needing DevTools.

## Tools

- **React** — the component model; `useState`, `useEffect`, `useContext`, `createContext`, `useCallback` are all from `react`.
- **`AbortController` / `AbortSignal`** — the standard Web API for canceling fetches and async operations; pair one with every `useEffect` that starts an async task so the cleanup can cancel it.
- **`framer-motion` (`AnimatePresence`, `motion.div`)** — animates mount/unmount of the fetched result and log entries; use it when you want smooth enter/exit transitions without managing animation state manually.
- **`lucide-react`** — icon components; use for UI affordance without shipping a heavy icon font.
- **React DevTools (browser extension) → Components panel** — inspect context values live: select any component and see which contexts it consumes and their current value. Use it when a context consumer is not updating as expected.
- **React DevTools → Profiler panel** — record a session and see which components re-rendered after a context value change; use it when a `Provider` value change is causing too many re-renders.
- **Chrome DevTools → Sources → breakpoints** — set a breakpoint inside a `useEffect` or its cleanup to confirm the execution order; use it when the log order surprises you.
- **Chrome DevTools → Network panel** — watch the real browser abort a real fetch when the cleanup fires; use it to verify `AbortController` actually cancels the network request (you will see it as "canceled" in the status column).
- **`eslint-plugin-react-hooks`** — the `exhaustive-deps` rule flags missing or incorrect dependency arrays at lint time; use it in every project to catch stale-closure bugs before they reach review.
