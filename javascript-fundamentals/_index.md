# JavaScript Fundamentals

## The ladder

1. [Data-transform playground](./lessons/L01-data-transform-playground.md) — Primitives copied vs objects shared by reference, truthiness/coercion, and the pure map/filter/reduce pipeline with shallow spread copies.
2. [Functions & closures](./lessons/L02-functions-closures.md) — Closures as a live link to the defining scope, built from scratch as memoize, once, and debounce, plus how `this` differs from capture.
3. [Objects & prototypes](./lessons/L03-objects-prototypes.md) — Property lookup delegating up the [[Prototype]] chain via Object.create, own vs inherited properties, and call/apply/bind with a hand-rolled myBind.
4. [Event-loop simulator](./lessons/L04-event-loop-simulator.md) — One thread and one call stack with two queues: drain all microtasks, then take exactly one macrotask, explaining surprising output orders.
5. [Iteration & laziness](./lessons/L05-iterators-generators.md) — The iterable/iterator protocol, generators as resumable frames, lazy filter/map/take pipelines over infinite sources, and async generators.
6. [Hoisting, TDZ & Proxy Reactive State](./lessons/L06-proxy-reactive-state.md) — Parse-then-execute hoisting and the Temporal Dead Zone, a reactive store built on Proxy set traps with Reflect, and === vs Object.is.
7. [Engine model: inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md) — V8 hidden classes and shape transitions, monomorphic/polymorphic/megamorphic inline caches, and the Ignition/TurboFan deoptimization cycle.
8. [Memory & AST explorer](./lessons/L08-memory-leak-ast.md) — Reachability and GC with Map vs WeakMap, WeakRef and FinalizationRegistry, plus codemods that parse, traverse, mutate, and print an AST.
9. [Runtime-agnostic micro-lib](./lessons/L09-runtime-agnostic-lib.md) — Authoring a portable library: iteration-protocol APIs, TypeScript overloads, compile-time Expect<Equal> type tests, retry with back-off, and honest median benchmarks.
10. [TC39 Proposal Pipeline](./lessons/L10-tc39-proposal-pipeline.md) — TC39 stages 0-4 and the per-stage org policy, using a runtime shim for proposed built-ins and a parse/generate transform for proposed syntax.

## Reference

- [Rubric](./rubric.md) — rate yourself
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
