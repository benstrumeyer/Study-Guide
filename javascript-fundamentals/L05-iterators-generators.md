# Iteration & laziness

> A generator is a function that can pause in the middle and hand you a value, then resume exactly where it left off — giving you an infinite or expensive sequence one element at a time, with zero wasted work.

## Intuition

Think of a generator like a vending machine with an infinite supply of items. You walk up, press a button (`.next()`), and exactly one item comes out. The machine does nothing until you press again — it doesn't pre-fill a shelf. Compare that to `Array.from({length: Infinity})`, which would try to fill every slot at once and crash.

A **lazy pipeline** chains these machines together: a `filter` machine takes from the source machine, a `map` machine takes from the filter, and a `take` machine is the last consumer. The pull travels backward through the chain: `take` asks `map`, `map` asks `filter`, `filter` asks `range` — and only then does `range` produce one number. Nothing moves without demand.

**Async generators** are the same idea over time: instead of `yield value` you `await something` then `yield value`, letting you model a slow stream (network, file, events) with the exact same `for…of` syntax.

## What's actually happening

JavaScript's **iterator protocol** is two contracts:

1. An **iterable** has a `[Symbol.iterator]()` method that returns an **iterator**.
2. An **iterator** has a `.next()` method that returns `{ value, done }`.

`for…of`, spread (`[...iter]`), destructuring, and `Array.from` all call this protocol automatically. A `function*` (generator function) is syntactic sugar that implements both contracts: calling it returns a `Generator` object (which is both iterable and iterator), and each `yield` statement becomes a suspension point — the engine saves the entire stack frame and returns `{ value, done: false }` to whoever called `.next()`.

Because each suspension preserves the local variables (the generator *closes over* its own frame), you get persistent state for free — no class, no external variable.

`async function*` adds `await` inside the body; `.next()` now returns a `Promise<{ value, done }>`, and `for await…of` handles the promise chain.

Key insight: **laziness means doing only what's asked**. A `filter` that rejects the first million values of an infinite sequence does so only when a downstream `take(5)` demands exactly 5 passing values — never more.

## Walkthrough

**Panel 1 — manual step-through**

Click "Create generator" and a `rangeGen(0, 1)` generator is stored in a React ref. Each click of ".next() →" calls the generator's `.next()` method once and logs the returned value. You can click forever because the generator body is an infinite `while (true)` loop with a `yield` — it only advances when you call `.next()`. This makes the pause-and-resume execution tangible: the generator is genuinely suspended between clicks, not pre-computing a big array.

**Panel 2 — lazy pipeline**

Clicking "Run" executes three chained generator wrappers over the same infinite `rangeGen`:

1. `lazyFilter(rangeGen(0,1), n => n % 2 === 0)` — skips odd numbers.
2. `lazyMap(evens, n => n * n)` — squares each passing value.
3. `take(squared, k)` — pulls exactly `k` items and returns the array.

The slider controls `k`. Raise it to 10 and only 10 even squares are ever computed, even though the source is infinite. Lower it to 1 and only one number is ever produced. All three wrappers are generator functions using `for…of` internally — the pull chain is automatic.

**Panel 3 — async generator**

"Start stream" calls `asyncRange(1, 6, 300)`, an `async function*` that does `await setTimeout(300)` before each `yield`. A `for await…of` loop in the handler drives it; each iteration resumes when the await resolves. The log shows values arriving one every 300 ms. "Stop" sets an abort flag that breaks the loop — demonstrating that the consumer controls the pace and can cancel at any point.

## Tools

- **`function*` / `yield`** — declare a generator; every `yield` is a suspension point; use for lazy or infinite sequences, stateful iteration, or cooperative multitasking.
- **`[Symbol.iterator]`** — the hook that makes any object work with `for…of`, spread, and destructuring; implement it to make custom data structures iterable.
- **`async function*` / `for await…of`** — the async version; models any push-or-pull stream (WebSocket messages, paginated API, file chunks) with readable sequential code.
- **`.next(value)`** — generators can receive values back: `const input = yield result` lets the caller inject data on each resume; used in Redux-Saga and similar coroutine-based frameworks.
- **Chrome DevTools → Sources, "Scope" pane** — pause inside a generator on a breakpoint and "Local" shows the generator's own frame; you can see the loop variable frozen mid-loop.
- **Chrome DevTools → Performance panel** — if a generator or async loop is blocking the main thread, a long task appears; use it to confirm laziness is actually deferring work, not just restructuring it.
- **`Array.from(iterable)` / spread `[...iterable]`** — the quickest way to materialize a finite iterable into an array; never use on an infinite generator (hangs).
- **`itertools` pattern (Python-inspired)** — combining `range`, `map`, `filter`, `zip`, `take` as separate lazy combinators is a well-known functional style; in production JS/TS the `iter-tools` npm package or native `Iterator.prototype` (TC39 proposal, Stage 3+) provide these.
