# Runtime-agnostic micro-lib

> Authoring a shared library means writing code that survives in every runtime it lands in, ships a type surface that makes regressions impossible, and comes with benchmarks that prove it stays fast — all without leaking implementation details into the public API.

## Intuition

Imagine a power strip. You don't care whether the appliance plugged into it is a lamp, a phone charger, or a toaster — as long as the plug fits the socket, it works. A runtime-agnostic library is the same: it defines a precise socket shape (the public API and its types), then runs in any runtime that speaks that shape — Node, Bun, Deno, or a browser.

The three problems every well-authored library solves:

- **Portability** — avoid runtime-specific globals (`process`, `Deno.env`, `Bun.file`). Stick to language primitives and well-known web platform APIs (`performance.now`, `setTimeout`, `for…of`).
- **Type safety** — your types are a contract. If a function's return type accidentally widens from `string` to `string | undefined`, callers break silently. Type-level tests catch this at compile time, not at runtime.
- **Performance guarantees** — a benchmark that runs in the same runtime the library will be used in is the only honest way to set a perf budget. `performance.now()` exists in all of them.

## What's actually happening

**`pipe(value, ...fns)`** — left-to-right function composition using TypeScript overloads. The trick is writing one overload per arity (1-through-4 steps shown here) so TypeScript can infer the return type of each step from the previous one without a cast. The runtime implementation is a plain `reduce`. Overloads don't exist at runtime — they're compile-time declarations only.

**`chunk(iterable, size)`** — splits any `Iterable<T>` into arrays of at most `size` elements using only `for…of`. Because it never calls `.slice`, `.splice`, or `.length` — Array-only methods — it accepts Sets, Maps, generator sequences, and anything else that implements the iteration protocol. Runtime-agnostic by design, not by accident.

**`retry(fn, options)`** — async retry with exponential back-off. Each attempt doubles the wait: `baseDelayMs * 2^i`. Per-attempt timeouts use a race between the real promise and a `setTimeout`-backed rejection — no `AbortController` needed, which keeps it compatible with environments that don't have it.

**`Expect<Equal<A, B>>`** — the canonical type-level test pattern. `Equal<A, B>` resolves to `true` only when A and B are the exact same type (it uses a distributive conditional trick to distinguish `any` from concrete types). `Expect<true>` is satisfied; `Expect<false>` is a compile error. The assertions live in `lib.ts` and are erased entirely by the TypeScript compiler — zero bytes in the output.

**`bench.ts`** — a micro-benchmark harness built on `performance.now()`, which every modern runtime exposes as a global. It warms up the engine (lets the JIT optimize), then measures a tight loop and reports the median in microseconds. Median is better than mean for benchmark results because a few GC pauses won't skew it.

## Walkthrough

The demo has five tabs, each exercising a different facet of the library.

**pipe tab** — enter any string, then click "Run pipe." Each of the four steps is logged with its input and output, so you can see exactly how the value transforms at each stage. The important part is the TypeScript in `lib.ts`: hover over any `pipe` call in an editor and you'll see the inferred return type change at each step. That's the overloads doing work.

**chunk tab** — enter a comma-separated list of numbers and a chunk size. Errors surface immediately (non-numeric input, size < 1). The output shows each chunk as a bracketed group. Try changing the size from 3 to 1 or to a number larger than the list — you'll see a single-element chunk and a single group respectively. These are the edge cases the implementation handles.

**retry tab** — set "Fail first N attempts" and "Max attempts," then click Run. A simulated async task fails the first N attempts and succeeds on the next. Each attempt appears in a timeline with its wall-clock timestamp, so you can see the exponential back-off gaps grow: ~200ms, ~400ms, ~800ms. If `failUntil >= maxAttempts`, every attempt fails and the promise rejects — shown as an all-red timeline.

**Benchmarks tab** — click "Run benchmarks" to measure `pipe` (number pipeline vs string pipeline) and `chunk` (array input vs Set input vs a hand-rolled `for…of` baseline). The baseline confirms that `chunk`'s abstraction cost is negligible — it's essentially the same loop. Results show both ops/sec and µs/op, with a bar chart for at-a-glance comparison. Results vary by machine and browser JIT state; refresh and re-run to see variance.

**Type tests tab** — shows the `Expect<Equal<…>>` assertions embedded in `lib.ts`, with a simulated failure case commented out. The key insight: these don't run at runtime. If you rename a return type in `lib.ts`, `tsc` catches it immediately without any test runner.

## Tools

- **TypeScript overloads** — write one overload signature per call shape (no implementation type exposed), then a single implementation. Overloads let `pipe`'s return type thread through each step without `as any`. Use when a function's output type depends on its input type(s).
- **`Expect<Equal<A,B>>` type tests** — catch API regressions at compile time. Add them to the library file itself so they're always in sync. Run with `tsc --noEmit` in CI — no test runner needed.
- **`performance.now()`** — the cross-runtime high-resolution timer. Available in browsers, Node (≥ 16 as a global), Bun, and Deno. Use it instead of `Date.now()` when sub-millisecond precision matters or when measuring short loops.
- **Iteration protocol (`for…of`)** — anything that implements `[Symbol.iterator]` works: arrays, strings, Sets, Maps, generator functions. Write your library against the protocol, not against `Array`, to keep it maximally composable.
- **`tsc --noEmit`** — compile-check without producing output files. Ideal for CI type-check and type-test runs. Add to your `package.json` as a `typecheck` script.
- **Chrome DevTools → Performance panel** — record a benchmark run to see where time actually goes (JS evaluation, GC pauses, JIT deoptimizations). Look for red "Long task" bars that shouldn't exist.
- **Chrome DevTools → Sources → Scope pane** — set a breakpoint inside `retry`'s closure and inspect `attempts`, `baseDelayMs`, and `lastError` live. Confirms the closure state you designed.
- **Node.js `--expose-gc` + `global.gc()`** — force a GC cycle before each benchmark iteration to get stable timings in Node. Not needed in the browser where DevTools controls GC.
- **`vitest bench` / `mitata`** — production benchmark libraries; they handle warm-up, outlier trimming, and statistical confidence intervals for you. The hand-rolled harness in `bench.ts` is educational; reach for a library in production.
- **`publint`** — a CLI tool that validates your `package.json` `exports` map, ensuring the published surface matches what bundlers and runtimes can actually resolve. Run it before every release.
