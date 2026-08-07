# JavaScript Fundamentals — Rubric

Ten levels, one per lesson, in the order the guide teaches them. Each level says what you can
actually **do** at that level, and gives the honest signal that you are stuck between this level
and the next.

Related: [Concepts — the route up](./concepts.md) · [Debugging](./debug.md) · [Tools](./tools.md) · [High-level lesson](./high-level-lesson.md)

---

## Level 1 — Data transforms and the value/reference split
Lesson: [L01 — Data-transform playground](./lessons/L01-data-transform-playground.md)

**You can:**
- Say which of two variables share an object and which hold independent copies, and predict
  whether mutating one is visible through the other.
- Reach for `filter` / `map` / `reduce` instead of a `for` loop + `push`, and state that each
  returns a new value rather than mutating the source.
- Recite the falsy set (`false`, `0`, `0n`, `""`, `null`, `undefined`, `NaN`) and explain why
  `[]` and `{}` and `"0"` are truthy.
- Use `{...obj}` inside a `map` to override one field, and name that the copy is **shallow** —
  nested objects are still shared.
- Pass `reduce` an explicit initial value and explain what breaks when you don't on an empty array.

**Stuck between 1 and 2 when:** you can write the pipeline, but a bug where "changing the copy
changed the original" still surprises you, or you use a truthy predicate like
`filter(i => i.score)` without noticing it silently drops the zero rows.

---

## Level 2 — Closures as private, persistent state
Lesson: [L02 — Functions & closures](./lessons/L02-functions-closures.md)

**You can:**
- Explain that a created function captures a live link to its defining scope, not a snapshot of
  the values.
- Build `memoize`, `once`, and `debounce` from scratch, and name what each one keeps in its
  closure (a `Map` cache, a done-flag plus saved value, a timer handle).
- Distinguish `this` (set by the call site for regular functions, lexically inherited by arrows)
  from closure capture, which is a separate mechanism.
- Forward an arbitrary signature through a wrapper with rest/spread.
- Recognize closures in the wild: caching expensive work, guarding one-time setup, taming
  `onChange` / `scroll` / `resize` floods.

**Stuck between 2 and 3 when:** you can use `debounce` from a library but can't say where the
timer lives between calls, or you conflate "what `this` is" with "what the closure captured."

---

## Level 3 — Prototype chains and explicit `this`
Lesson: [L03 — Objects & prototypes](./lessons/L03-objects-prototypes.md)

**You can:**
- Trace a property lookup: own properties first, then follow `[[Prototype]]` link by link until
  found or until the chain hits `null`.
- Build a two-level hierarchy with `Object.create` alone, and explain that `class` desugars to
  this same machinery.
- Tell own from inherited with `Object.keys` / `hasOwnProperty`, and explain why methods living
  on the prototype don't show up there.
- Pick correctly between `call` (known arg list), `apply` (args as an array), and `bind`
  (returns a new function with `this` and leading args locked in).
- Implement `bind` yourself and articulate that the returned function is itself a closure over
  the original function and the locked context.

**Stuck between 3 and 4 when:** you can call `.bind(this)` by habit but can't say what object the
engine would otherwise have used, or you think an instance "has" the methods you can call on it.

---

## Level 4 — The event loop and execution order
Lesson: [L04 — Event-loop simulator](./lessons/L04-event-loop-simulator.md)

**You can:**
- State the loop's rule from memory: run sync code, empty the stack, **drain all microtasks**,
  take **one** macrotask, drain microtasks again.
- Sort a callback into the right queue — `Promise.then/catch/finally`, `queueMicrotask`, and
  `await` continuations are microtasks; `setTimeout`/`setInterval`, I/O, UI events, and
  `MessageChannel` are macrotasks.
- Predict the output of a mixed sync / `setTimeout(…, 0)` / promise program and explain why
  source order does not decide it.
- Explain why `setTimeout(fn, 0)` never jumps ahead of a pending microtask.
- Name the failure mode where a flood of microtasks starves rendering and input.

**Stuck between 4 and 5 when:** you get the canonical ordering right by memorization but can't
reason about a novel program, or you still describe async work as "running in the background"
rather than as callbacks queued for a single thread.

---

## Level 5 — Iteration protocol and laziness
Lesson: [L05 — Iteration & laziness](./lessons/L05-iterators-generators.md)

**You can:**
- State the two contracts: an iterable has `[Symbol.iterator]()`; an iterator has `.next()`
  returning `{ value, done }`. Name what consumes them — `for…of`, spread, destructuring,
  `Array.from`.
- Write a `function*`, explain that each `yield` is a suspension point where the engine preserves
  the whole frame, and use that preserved frame as state instead of a class.
- Chain lazy combinators (`filter` → `map` → `take`) over an infinite source and explain the
  pull direction: demand travels backward from the last consumer.
- Write an `async function*` and drive it with `for await…of`, including letting the consumer
  cancel mid-stream.
- Say why `[...iter]` on an infinite generator hangs, and use `.next(value)` to inject data back
  into a generator on resume.

**Stuck between 5 and 6 when:** you can write a generator but still materialize the whole
sequence into an array before filtering — restructuring the code without actually deferring work.

---

## Level 6 — Hoisting, TDZ, Proxy reactivity, and equality
Lesson: [L06 — Hoisting, TDZ & Proxy Reactive State](./lessons/L06-proxy-reactive-state.md)

**You can:**
- Describe the parse-then-execute passes and what each binding form gives you before its line
  runs: a `function` declaration is fully callable, `var` reads as `undefined`, `let`/`const` are
  hoisted but in the **Temporal Dead Zone** and throw on access.
- Explain why the TDZ error says "before initialization" rather than "not defined" — the binding
  exists, it is deliberately unreadable.
- Build a reactive store from `new Proxy(target, handler)` with a `set` trap that calls
  `Reflect.set` for the real write and then notifies subscribers — no framework required.
- Name the two places `===` and `Object.is` diverge: `NaN` and `±0`, and pick `Number.isNaN`
  over the coercing global `isNaN`.
- Use `structuredClone` to snapshot mutable state into an immutable copy.

**Stuck between 6 and 7 when:** you can wire the `set` trap but skip `Reflect`, replacing default
semantics instead of augmenting them; or you treat "hoisted" and "usable" as the same thing.

---

## Level 7 — The engine's object model: hidden classes and inline caches
Lesson: [L07 — Engine model: inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md)

**You can:**
- Explain a hidden class as a shape descriptor mapping property names to byte offsets, and state
  the identity rule: same properties **added in the same order**.
- Classify a property-access site as monomorphic (1 shape), polymorphic (2–4 shapes), or
  megamorphic (5+ shapes, IC evicted, generic hash lookup) and say what each costs.
- Describe the two tiers — Ignition interprets bytecode, TurboFan compiles hot code from IC
  feedback — and what a deoptimization is when an assumption breaks.
- Spot the shape-transition trap: building `{ x }` and adding `y` later produces a different
  hidden class than `{ x, y }` built at once, polluting every call site that reads those objects.
- Time a microbenchmark honestly with `performance.now()` rather than `Date.now()`.

**Stuck between 7 and 8 when:** you can recite mono/poly/megamorphic but reach for these fixes on
cold code that never mattered, or you assert a function is optimized without checking with the
V8 tracing flags.

---

## Level 8 — Memory lifecycle and source-as-data
Lesson: [L08 — Memory & AST explorer](./lessons/L08-memory-leak-ast.md)

**You can:**
- Reason about reachability: the GC frees what no root (global, stack frame, closure) can reach.
- Choose between `Map` (strong keys, enumerable, sized — for data you own) and `WeakMap` (weak
  keys, non-enumerable, auto-cleaning — for metadata on objects you don't own), and name the
  classic listener/cache leak that follows from the wrong choice.
- Use `WeakRef` + `.deref()` for a cache where a miss is acceptable, and `FinalizationRegistry`
  for post-collection cleanup — while stating that its timing is not guaranteed.
- Describe a codemod's four steps — parse, traverse with a visitor, mutate matching nodes,
  print — and say why that beats a regex rewrite.
- Read an ESTree/Babel node and name the fields you'd target (e.g. a `VariableDeclaration`'s
  `kind`, a declarator's `id.name` and `init`).
- Confirm a leak the UI cannot show you, via heap snapshots or a growing collection size.

**Stuck between 8 and 9 when:** you reach for `WeakMap` as a general "safer Map" without being
able to say which reference was strong before, or you write transforms against text because you
haven't yet inspected the real node shapes.

---

## Level 9 — Authoring a library other people depend on
Lesson: [L09 — Runtime-agnostic micro-lib](./lessons/L09-runtime-agnostic-lib.md)

**You can:**
- Write against language primitives and the iteration protocol rather than runtime-specific
  globals, so a function accepts any `Iterable<T>` — arrays, Sets, Maps, generators — not just
  arrays.
- Thread types through a composition function with per-arity TypeScript overloads instead of
  casting, and state that overloads are compile-time only.
- Write compile-time API-regression tests with the `Expect<Equal<A, B>>` pattern, kept in the
  library file and checked with `tsc --noEmit` — no test runner, zero output bytes.
- Implement async retry with exponential back-off (`baseDelayMs * 2^i`) and per-attempt timeouts,
  choosing primitives that survive environments lacking newer APIs.
- Build an honest micro-benchmark: warm up so the JIT settles, then report the **median** so a
  stray GC pause doesn't skew the number — and include a hand-rolled baseline to prove the
  abstraction is free.
- Validate what you actually publish before releasing it.

**Stuck between 9 and 10 when:** your library works on your machine but is written against
`Array` rather than the protocol, or you report benchmark means and treat a single run as a
result.

---

## Level 10 — Living ahead of the language
Lesson: [L10 — TC39 Proposal Pipeline](./lessons/L10-tc39-proposal-pipeline.md)

**You can:**
- Describe stages 0–4 and what each one actually guarantees, up to stage 4 meaning two
  independent implementations passed the conformance suite and the feature is frozen.
- Tell apart the two ways to use a not-yet-shipped feature: a **runtime shim** (ordinary JS
  implementing a proposed built-in) versus a **transform** (a build-time visitor rewriting new
  *syntax* the parser can't even lex).
- Write a parse → tree → generate pipeline that desugars a syntax proposal into calls the engine
  already understands, which is structurally what a Babel plugin does with `path.replaceWith()`.
- Implement a lazy operator chain with a real subscription lifecycle — nothing runs until
  subscribe, and teardown actually tears down.
- State an org policy per stage: 0–1 experimental only, 2–3 behind a flag with shim + transform
  and active tracking of committee changes, 4 delete the shim and rely on the engine, with a
  browser-targets-driven polyfill set for the transition window.
- Prefer a maintained community polyfill over hand-rolling when one tracks the spec.

**At this level you are no longer stuck between levels** — you are making judgment calls about
risk, and the honest signal of a gap is shipping stage-1 syntax to production, or keeping a shim
alive long after the engine caught up.
