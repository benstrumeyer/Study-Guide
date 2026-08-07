# Hoisting, TDZ & Proxy Reactive State

> Before your code runs, the engine already knows every name in the scope — and `Proxy` lets you intercept every property write to build reactivity from first principles.

## Intuition

**Hoisting:** Imagine a librarian who reads every book title in the room before letting anyone open a book. By the time you ask for a title, the librarian already has the index — but some books are locked in a glass case (TDZ) until they're officially checked out.

**Proxy:** Think of a hotel concierge standing in front of every guest room. Any time a guest tries to enter or leave, the concierge is called first. You can log it, deny it, forward it, or do all three. A `Proxy` is that concierge for any JavaScript object.

## What's actually happening

### Hoisting

When the engine enters a scope it does two passes: **parse** then **execute**.

- **`function` declarations** — the entire binding (name + body) is available from the very first line. You can call `fnDecl()` *above* where it's written.
- **`var`** — the name is hoisted and set to `undefined`. Reads above the `=` line return `undefined`, not a ReferenceError.
- **`let` / `const`** — the name *is* hoisted (it's in the scope's binding record), but it sits in the **Temporal Dead Zone (TDZ)**. Any read or write before the declaration line throws `ReferenceError: Cannot access 'y' before initialization`. The TDZ ends the moment execution reaches the `let`/`const` line.

The key insight: TDZ is not "not hoisted." The binding *exists*; it is just intentionally unreadable. That's why the error message says "before initialization," not "not defined."

### Proxy & Reflect

`new Proxy(target, handler)` wraps an object. The `handler` is a plain object whose methods (called **traps**) intercept operations. Every trap has a corresponding `Reflect` method that does the default behavior, letting you augment rather than replace.

```js
const state = new Proxy(target, {
  set(target, key, value) {
    const ok = Reflect.set(target, key, value); // do the normal write
    notifySubscribers();                          // then tell listeners
    return ok;
  },
});
```

This is exactly how Vue 3's reactivity system works (minus scheduler batching). Every `store.state.x = 1` fires the `set` trap, which notifies every subscribed component.

### `===` vs `Object.is` vs `NaN`

- **`===`** (strict equality, "SameValueZero for `switch`/`Set`/`Map` internal use") has two surprising edge cases: `NaN !== NaN` (IEEE 754 rule) and `+0 === -0` (they collapse).
- **`Object.is(a, b)`** uses the SameValue algorithm: `NaN === NaN` is **true**, and `+0 === -0` is **false**. Use it when you genuinely need to distinguish `-0` (rare — signal processing) or detect `NaN` without `Number.isNaN`.
- **`Number.isNaN(v)`** is the safe NaN check — unlike the global `isNaN`, it does not coerce its argument.

## Walkthrough

The demo has three panels.

**Hoisting & TDZ panel** — steps through three phases for four bindings (`function`, `var`, `let`, `const`):

1. **Parse / hoist** — `function` and `var` immediately have values (`fn(){…}` and `undefined`). `let` and `const` show `<TDZ>` in red — this is the window where access would throw.
2. **Init** — execution reaches the declaration line; the TDZ lifts and both `let` and `const` now hold `undefined`.
3. **Assign** — the `=` expression runs; all four bindings show their final runtime value. Notice `const` accepts exactly one assignment — a second would throw `TypeError: Assignment to constant variable`.

Use "Step" to advance one phase at a time and predict the next state yourself. "Play" auto-advances.

**Proxy Reactive Store panel** — a real 30-line reactive store built on `Proxy`:

- Typing an item name and clicking "Add" mutates `store.state.items` directly. The Proxy `set` trap fires, calls `Reflect.set` to do the real write, then notifies all subscribers synchronously.
- Every React component that subscribed via `subscribe()` re-renders with the new snapshot.
- The **Proxy set-trap log** on the right records every trap invocation in real time — key name and the serialized value — so you can watch property writes propagate as you interact.
- "Apply Discount" writes `store.state.discount`, triggering another trap and re-render.
- Notice there is no framework magic: no `useState` in the store, no `@observable`, just a `Proxy` and a `Set` of callbacks.

**=== vs Object.is panel** — click any row on mobile to expand the explanation. The table highlights the two cases where the algorithms diverge: `NaN` and `±0`. These matter in practice when writing equality utilities, implementing `Array.prototype.includes` (which uses SameValueZero), or building a reactive system that needs to skip re-renders when the value hasn't truly changed.

## Tools

- **React `useState` / `useEffect`** — used only for the UI snapshot; the store itself is plain JS, proving Proxy reactivity is framework-agnostic.
- **`Proxy` / `Reflect`** — the mechanism taught here. Reach for `Proxy` when you need to intercept property access/mutation transparently (reactive state, validation, logging, access control). Always pair with `Reflect` to preserve default semantics.
- **`Object.is`** — use instead of `===` inside equality utilities or memoization checks where NaN-identity or -0 distinction matters.
- **`Number.isNaN`** — safe NaN guard; unlike `isNaN`, it does not coerce strings.
- **`structuredClone`** — used here to snapshot the Proxy target so React holds an immutable copy; use whenever you need a deep clone without a library.
- **Chrome DevTools → Sources panel, "Pause on exceptions"** — trigger TDZ by accessing `let` before its declaration; the debugger stops at the throw with the binding in scope so you can inspect the TDZ state.
- **Chrome DevTools → Console** — evaluate `Object.is(NaN, NaN)` and `Object.is(+0, -0)` directly to see the SameValue vs SameValueZero difference live.
- **DevTools → Performance panel** — if a Proxy subscriber list grows large (e.g., hundreds of fine-grained subscriptions), profile the `set` trap cost; coarse subscriptions + diffing is usually faster at scale.
- **`Proxy` + `has` trap** — `in` operator also trappable; useful for building safe sandboxes that report "property not found" instead of throwing.
