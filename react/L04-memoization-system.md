# Memoization as a system

> React re-renders a component whenever its parent re-renders — unless you opt out with `React.memo`, and only if every prop passes a referential equality check, which requires `useMemo` and `useCallback` to make objects and functions stable.

## Intuition

Imagine a whiteboard covered in sticky notes. Every time the meeting facilitator coughs (the parent re-renders), an assistant erases the whole board and rewrites every note from scratch — even the ones that didn't change. That's React by default.

`React.memo` is a bouncer at the door: "I'll only let you rewrite a note if the content actually changed." But the bouncer checks identity, not value — he remembers the *physical sticky note*, not the words on it. If you hand him a brand-new sticky with the same words written on it, he still lets the rewrite through. That's the referential identity trap: `() => {}` written twice in JavaScript produces two different objects that are `!==` each other, even though they look identical.

`useCallback` and `useMemo` are laminating machines: they keep handing back the *same* sticky note (same reference in memory) as long as the inputs haven't changed, so the bouncer correctly waves it through.

## What's actually happening

**Re-render causality.** React re-renders a component when its parent renders, its own state changes, or its context value changes. Without `React.memo`, a parent re-render always cascades down.

**`React.memo`.** Wraps a component so React skips rendering it if the new props are shallowly equal to the previous props. "Shallowly equal" means each prop passes `Object.is` — which for objects and functions compares **references**, not deep values.

**Referential identity.** Every render call produces new object and function literals:
```js
const fn = () => doThing(x);  // new object reference each render
const obj = { key: val };     // same — new reference
```
Even if the behavior is identical, `fn !== prevFn` — so `React.memo` sees a prop "change" and re-renders.

**`useCallback`.** Memoises a function across renders: returns the same function reference until the dependency array changes.
```js
const format = useCallback((n: number) => `item-${n}`, []); // stable forever
```

**`useMemo`.** Memoises a computed value: re-runs the factory only when dependencies change, otherwise returns the cached result.
```js
const total = useMemo(
  () => items.reduce((s, n) => s + n * multiplier, 0),
  [items, multiplier],
);
```

**The triangle.** The three APIs form a system: `React.memo` on the component, `useCallback` on function props, `useMemo` on derived data. Each is useless without the other two — memo with an unstable callback prop is no memo at all.

**When to reach for them.** These are escape hatches, not defaults. Use them when profiling shows unnecessary re-renders causing visible slowness. Premature memoization adds complexity and can even hurt performance (extra equality checks on every render).

## Walkthrough

The PoC puts four components side by side, each with a render-count badge that flashes red on re-render:

| Component | Memo? | Hook? |
|---|---|---|
| `ExpensiveList` | No | — |
| `MemoExpensiveList` | `React.memo` | receives `formatItem` |
| `TotalDisplay` | No | No `useMemo` |
| `MemoTotalDisplay` | No | `useMemo` on the total |

**"Bump unrelated state"** increments a counter that none of the children use. Watch the render badges:

- `ExpensiveList` and `TotalDisplay` re-render every time — they have no protection.
- `MemoExpensiveList` skips — its props didn't change (when `useCallback` is ON).
- `MemoTotalDisplay` also runs its component function, but `useMemo` returns the cached total without re-running `reduce`.

**"Change multiplier"** — now `MemoTotalDisplay` actually needs to recompute. Its memo dependency changed, so `reduce` runs. `MemoExpensiveList` still skips because `formatItem` didn't change.

**"useCallback OFF"** — toggle this and bump unrelated state again. `MemoExpensiveList` now re-renders on every bump even though the behavior of `formatItem` is identical. The explainer bar tells you why: each render creates a new function object, so `React.memo`'s equality check always fails. Toggle it back ON and it stops re-rendering.

**The log panel** records each re-render so you can count them across multiple interactions and compare the accumulation between the memoised and un-memoised variants.

**Edge cases to observe:**

- Memoisation is a hint, not a guarantee — React may re-render a memoised component anyway (e.g., during concurrent mode pre-rendering). Never rely on memo for correctness, only for performance.
- Adding an unnecessary dependency to `useCallback` or `useMemo` breaks the cache — the reference changes on every render just as if you had no hook at all.
- `useMemo` in `MemoTotalDisplay` doesn't prevent the component from running — it only prevents the expensive computation inside from re-running. The component still renders, but the memo skips the `reduce`.

## Tools

- **React DevTools → Profiler tab** — record a session and see exactly which components re-rendered, how long each took, and *why* (props/state/hooks change). This is the ground truth for memoization decisions.
- **React DevTools → Components tab → "Highlight updates when components render"** — toggle this in the settings gear; components flash on every re-render in the live page without needing a profile.
- **`React.memo`** — wraps a component; use when the component renders often and receives the same props from a frequently-updating parent.
- **`useMemo`** — caches a computed value; use when the computation is expensive and the inputs change less often than the parent renders.
- **`useCallback`** — caches a function reference; use when the function is passed as a prop to a memoised child or used as a dependency of another hook.
- **`why-did-you-render` (npm)** — monkey-patches React to log to the console whenever a component re-renders with equal props; useful for hunting down missed memoization without touching every component.
- **Chrome DevTools → Performance panel** — record long interactions to see React's scheduler tasks, find long tasks, and measure before/after memoization improvements in real user scenarios.
- **`console.count` / `useRef` render counters** — the simplest way to add a re-render count to any component during debugging; this PoC uses `useRef` counters for exactly this purpose.
