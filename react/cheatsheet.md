# React Cheatsheet

## The one screen

```jsx
// ---- the mental model ----
// UI = f(state). You never touch the DOM; you describe what it should look like
// for the current state, and React reconciles the difference.

// ---- hooks: the rules ----
// 1. Only at the top level — never in a condition, loop or nested function.
// 2. Only from a component or another hook.
// Why: hooks are matched to state slots BY CALL ORDER, not by name.

const [n, setN] = useState(0)
setN(n + 1)                      // stale if called twice in one tick
setN(prev => prev + 1)           // functional form — always correct

useEffect(() => {
  const id = setInterval(tick, 1000)
  return () => clearInterval(id)  // cleanup runs before re-run AND on unmount
}, [dep])                         // [] = once on mount; omitted = every render

const memo = useMemo(() => expensive(a), [a])       // cache a VALUE
const cb   = useCallback(() => doThing(a), [a])     // cache a FUNCTION identity
const ref  = useRef(null)                           // mutable box, no re-render

// ---- you probably don't need an effect ----
// derived from props/state?      compute during render
// responding to a user action?   do it in the event handler
// syncing to something EXTERNAL? that is what effects are for

// ---- keys ----
{items.map(x => <Row key={x.id} />)}   // stable id — NEVER the array index
// index keys corrupt state when the list reorders, inserts or deletes.

// ---- the stale closure, the #1 bug ----
useEffect(() => {
  const id = setInterval(() => setN(n + 1), 1000)   // BROKEN: n frozen at 0
  return () => clearInterval(id)
}, [])
// fix: setN(prev => prev + 1) — never read state you didn't list as a dep
```

**Three answers that separate senior from junior:** state updates are *batched and asynchronous*, so read the previous value with the functional form; `useMemo`/`useCallback` are **not** free — they cost memory and only pay off across a memo boundary or a dep array; and most `useEffect` calls in real codebases shouldn't exist, because the value is derivable during render or belongs in an event handler.

---

*Full reference below.*

## Rendering & reconciliation

A render is React **calling your function** to get a description. Commit is when it touches the DOM. A component re-renders when its state changes, its parent re-renders, or its context value changes — **not** when props are "different" (React doesn't check unless you use `memo`).

```jsx
export default memo(Row)                      // skip re-render if props are shallow-equal
memo(Row, (prev, next) => prev.id === next.id) // custom comparison
```

Reconciliation compares by **type and position**. Different type → unmount and remount, losing all state. Same type → update in place. Keys tell React which item is which within a list.

## Hooks reference

| Hook | Use it for |
|---|---|
| `useState` | local component state |
| `useReducer` | state with several related transitions |
| `useEffect` | syncing with something outside React (subscriptions, timers, non-React widgets) |
| `useLayoutEffect` | measuring DOM before paint — blocks paint, use sparingly |
| `useMemo` / `useCallback` | stabilise a value / function identity across renders |
| `useRef` | mutable value that must not trigger a render; DOM handles |
| `useContext` | read a context value |
| `useId` | SSR-safe unique ids for a11y attributes |
| `useSyncExternalStore` | subscribe to an external store, tear-free |
| `useTransition` / `useDeferredValue` | mark an update non-urgent so input stays responsive |
| `useOptimistic` | show the expected result before the server confirms |

## Effects — the decision

```jsx
// ❌ derived state in an effect
useEffect(() => setFull(`${first} ${last}`), [first, last])
// ✅ just compute it
const full = `${first} ${last}`

// ❌ resetting state on prop change
useEffect(() => setDraft(''), [userId])
// ✅ give the subtree a key and let React remount it
<Editor key={userId} />
```

Legitimate effects: subscriptions, timers, event listeners on `window`, imperative widgets, analytics on mount, and syncing to `localStorage`.

Every effect needs cleanup if it created something. In StrictMode dev, effects run **twice on mount** deliberately — to surface missing cleanup.

## State architecture

- **Local** by default. Lift only when a second component needs it.
- **Context** for low-frequency, widely-read values (theme, current user, locale). Every consumer re-renders when the value changes — memoise the value object.
- **Server state** (data from an API) is not UI state: use TanStack Query / RTK Query / a loader. It needs caching, revalidation and staleness, which `useState` + `useEffect` will not give you.
- **URL** is state too — filters, tabs and pagination usually belong in the query string.

## Forms

```jsx
<input value={v} onChange={e => setV(e.target.value)} />  // controlled
<input defaultValue={v} ref={ref} />                       // uncontrolled
```

Controlled for validation-as-you-type and dependent fields; uncontrolled for large or simple forms where re-rendering per keystroke costs more than it's worth.

## Performance, in the order you should try it

1. **Measure** with the Profiler. Don't guess.
2. Fix the render *count* first — move state down, or lift content up as `children` so it isn't re-created.
3. Then `memo` + `useMemo` at a genuine boundary. Memoising a component whose props change every render does nothing.
4. Virtualise long lists.
5. `useTransition` / `useDeferredValue` for expensive updates that shouldn't block typing.

`children` passed from a parent don't re-render when the parent's state changes — they were created in the grandparent's render. That's the cheapest optimisation in React and it needs no memo.

## Concurrency & Suspense

```jsx
<Suspense fallback={<Spinner />}><Profile /></Suspense>
const [isPending, startTransition] = useTransition()
startTransition(() => setQuery(next))   // keeps the input responsive
```

React may render, pause, and resume. Renders must be pure — no mutation of props/state, no side effects during render.

## Server Components (App Router)

- Server Components are the default; they run only on the server, can be `async`, can query a DB, and ship **no JS** to the client.
- `"use client"` marks a boundary — that component and its imports go to the browser.
- Server Components can't use hooks, state or event handlers. Client Components can't be `async`.
- Props crossing the boundary must be serialisable. Functions can't cross (except Server Actions).

## Gotchas that show up in interviews

- **Index as key** silently corrupts state on reorder — the classic checkbox-follows-the-wrong-row bug.
- **State updates are async and batched**; `setN(n+1)` twice in one handler increments once.
- **Stale closures**: an effect with `[]` captures the first render's variables forever.
- `useEffect` runs *after* paint; `useLayoutEffect` before — use the latter only for measurement.
- Mutating state doesn't re-render: `arr.push(x)` then `setArr(arr)` is a no-op — same reference.
- `useMemo` is a *hint*, not a guarantee; React may discard the cache.
- Conditional hooks throw, because slots are matched by call order.
