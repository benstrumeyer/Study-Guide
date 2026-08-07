# JavaScript Fundamentals — Dictionary

Every term this guide uses, defined plainly, alphabetical within each letter group. Each entry
links back to the lesson where the term is actually taught.

Related: [Concepts — the ladder](./concepts.md) · [Rubric](./rubric.md) · [Debugging](./debug.md) · [Tools](./tools.md)

---

## A

**Accumulator** — the running value a `reduce` callback carries from one call to the next, starting from the initial value you pass and ending as the final return. See [L01 — Data-transform playground](./lessons/L01-data-transform-playground.md).

**AST (Abstract Syntax Tree)** — the tree of typed nodes a parser produces from source text, where every language construct (a `VariableDeclaration`, an `Identifier`, an `init` expression) becomes a labeled node instead of raw text. See [L08 — Memory & AST explorer](./lessons/L08-memory-leak-ast.md).

**Async generator** — an `async function*`; adds `await` inside a generator body, so each `.next()` call returns a `Promise<{ value, done }>` instead of the value directly. See [L05 — Iteration & laziness](./lessons/L05-iterators-generators.md).

## C

**Call / apply / bind** — three ways to control what `this` is when a function runs: `call` invokes immediately with a given `this` and listed args, `apply` does the same with args as an array, and `bind` returns a new function with `this` (and optionally leading args) permanently locked in. See [L03 — Objects & prototypes](./lessons/L03-objects-prototypes.md).

**Call stack** — the single place JavaScript actually executes code; synchronous calls push frames onto it and it must be empty before the event loop will run any queued callback. See [L04 — Event-loop simulator](./lessons/L04-event-loop-simulator.md).

**Closure** — a function bundled with a live reference to the scope it was created in, so it keeps reading and writing those variables after the outer function has returned. See [L02 — Functions & closures](./lessons/L02-functions-closures.md).

**Codemod** — a script that parses source into an AST, walks it with a visitor, mutates matching nodes, and prints the result back to source — the mechanism behind ESLint `--fix`, Babel plugins, and `jscodeshift`. See [L08 — Memory & AST explorer](./lessons/L08-memory-leak-ast.md).

## D

**Debounce** — a wrapper that closes over a timer handle; each call clears the pending timer and schedules a new one, so only the last call in a burst of calls actually fires. See [L02 — Functions & closures](./lessons/L02-functions-closures.md).

**Deoptimization** — what happens when a TurboFan-compiled function's assumptions about an object's hidden class break; the frame is thrown back to the Ignition interpreter and the inline cache is reset. See [L07 — Engine model: inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md).

## E

**ESTree** — the standard shape for a JavaScript AST that most parsers (Babel, acorn) target, defining node types like `VariableDeclaration` and their fields. See [L08 — Memory & AST explorer](./lessons/L08-memory-leak-ast.md).

**Event loop** — the cycle that lets a single-threaded runtime handle async work: run sync code until the stack empties, drain the microtask queue completely, take exactly one macrotask, then drain microtasks again. See [L04 — Event-loop simulator](./lessons/L04-event-loop-simulator.md).

**Exponential back-off** — a retry strategy where each failed attempt doubles the wait before the next attempt (`baseDelayMs * 2^i`), used so repeated failures don't hammer a resource at a fixed rate. See [L09 — Runtime-agnostic micro-lib](./lessons/L09-runtime-agnostic-lib.md).

## F

**FinalizationRegistry** — a registry that runs a callback after an object it was watching has been garbage collected; not guaranteed to fire immediately (or at all, per spec), but useful for debugging and releasing external resources. See [L08 — Memory & AST explorer](./lessons/L08-memory-leak-ast.md).

**First-class function** — the property that functions in JS are ordinary values: they can be stored in variables, passed as arguments, and returned from other functions, which is what makes `memoize`, `once`, and `debounce` possible as wrappers. See [L02 — Functions & closures](./lessons/L02-functions-closures.md).

**For await…of** — the loop form that drives an async iterable, resuming each iteration when the underlying promise from `.next()` resolves. See [L05 — Iteration & laziness](./lessons/L05-iterators-generators.md).

## G

**Garbage collection (GC)** — the engine's periodic process of finding objects no longer reachable from any root (global, stack frame, closure) and freeing their memory. See [L08 — Memory & AST explorer](./lessons/L08-memory-leak-ast.md).

**Generator** — a function (`function*`) that can pause mid-body at a `yield` and resume later exactly where it left off, implementing both the iterable and iterator contracts automatically. See [L05 — Iteration & laziness](./lessons/L05-iterators-generators.md).

## H

**Hidden class (shape / map)** — V8's internal descriptor for an object's property layout — which properties exist, in what order, at what offset — used so property reads can become direct memory loads instead of hash lookups. See [L07 — Engine model: inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md).

**Hoisting** — the engine's pre-execution pass that registers every declared name in a scope before any code runs; `function` declarations are fully usable immediately, `var` is set to `undefined`, and `let`/`const` exist but sit in the Temporal Dead Zone until their line. See [L06 — Hoisting, TDZ & Proxy Reactive State](./lessons/L06-proxy-reactive-state.md).

## I

**Ignition** — V8's bytecode interpreter; every function starts executing here before any optimizing compiler gets involved. See [L07 — Engine model: inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md).

**Inline cache (IC)** — the per-call-site record V8 keeps of which hidden class(es) a property access has seen, letting repeat accesses skip straight to a known offset instead of a generic lookup. See [L07 — Engine model: inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md).

**Iterable** — an object with a `[Symbol.iterator]()` method that returns an iterator; what `for…of`, spread, destructuring, and `Array.from` all call under the hood. See [L05 — Iteration & laziness](./lessons/L05-iterators-generators.md).

**Iterator protocol** — the two-part contract behind iteration: an iterable exposes `[Symbol.iterator]()`, and the iterator it returns exposes `.next()`, which returns `{ value, done }`. See [L05 — Iteration & laziness](./lessons/L05-iterators-generators.md).

## L

**Lazy evaluation** — doing only the work that's actually demanded; a lazy pipeline (`filter` → `map` → `take`) pulls values backward through its stages so an infinite source only ever produces exactly as many values as a downstream consumer asks for. See [L05 — Iteration & laziness](./lessons/L05-iterators-generators.md).

**Lexical scope** — the rule that a function's captured environment is determined by where it was *written* in the source, not by how or where it's later called; this is the environment a closure carries with it. See [L02 — Functions & closures](./lessons/L02-functions-closures.md).

## M

**Macrotask queue** — the queue holding whole new callbacks from timers, I/O, and UI events (`setTimeout`, `setInterval`, clicks); the event loop takes exactly one macrotask per loop iteration. See [L04 — Event-loop simulator](./lessons/L04-event-loop-simulator.md).

**Median vs mean** — for benchmark results, the median (middle value) is preferred over the mean (average) because a few outlier GC pauses skew the mean but barely move the median. See [L09 — Runtime-agnostic micro-lib](./lessons/L09-runtime-agnostic-lib.md).

**Megamorphic** — the state of a property-access call site that has seen five or more distinct hidden classes; the inline cache is evicted and every access falls back to a generic runtime lookup, and TurboFan bails out of any compiled code that hits it. See [L07 — Engine model: inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md).

**Memoize** — a wrapper that closes over a cache (typically a `Map`); on each call it builds a key from the arguments, returns a cached value on a hit, or computes, stores, and returns on a miss. See [L02 — Functions & closures](./lessons/L02-functions-closures.md).

**Microtask queue** — the queue holding `Promise` continuations (`.then`/`.catch`/`.finally`), `queueMicrotask` callbacks, and `await` resumptions; the event loop drains this queue completely — including microtasks it schedules along the way — before taking the next macrotask. See [L04 — Event-loop simulator](./lessons/L04-event-loop-simulator.md).

**Micro-benchmark** — a short, warmed-up timing loop (typically built on `performance.now()`) used to measure the cost of a small operation honestly, in the runtime the code will actually ship in. See [L09 — Runtime-agnostic micro-lib](./lessons/L09-runtime-agnostic-lib.md).

**Monomorphic** — the state of a property-access call site that has seen exactly one hidden class; the fastest case, since the inline cache can compile a single direct memory-offset load. See [L07 — Engine model: inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md).

## O

**Object.create(proto)** — creates a new object whose `[[Prototype]]` is set directly to `proto`, the primitive operation that `class` syntax desugars to. See [L03 — Objects & prototypes](./lessons/L03-objects-prototypes.md).

**Object.is** — an equality check using the SameValue algorithm: unlike `===`, `Object.is(NaN, NaN)` is `true` and `Object.is(+0, -0)` is `false`. See [L06 — Hoisting, TDZ & Proxy Reactive State](./lessons/L06-proxy-reactive-state.md).

**Once** — a wrapper that closes over a `done` flag and a stored result; the first call runs the wrapped function and remembers its output, every later call just returns the stored value without re-running anything. See [L02 — Functions & closures](./lessons/L02-functions-closures.md).

**Own vs inherited property** — an own property lives directly on the object itself (found by `Object.keys` or `hasOwnProperty`); an inherited property is found only by walking the prototype chain, which is why methods defined on a shared prototype don't show up in `Object.keys(instance)`. See [L03 — Objects & prototypes](./lessons/L03-objects-prototypes.md).

## P

**Polymorphic** — the state of a property-access call site that has seen two to four distinct hidden classes; still compiled, but the inline cache now keeps a small dispatch table with a branch per shape. See [L07 — Engine model: inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md).

**Polyfill strategy** — an org's policy for when a not-yet-native language feature is safe to ship: experimental-only at early TC39 stages, behind a feature flag with a hand-rolled shim at mid stages, and deleted in favor of the native engine once the feature reaches stage 4. See [L10 — TC39 Proposal Pipeline](./lessons/L10-tc39-proposal-pipeline.md).

**Primitive vs reference** — primitives (`number`, `string`, `boolean`, `null`, `undefined`, `symbol`, `bigint`) are assigned by value, so a copy is independent; objects (including arrays and functions) are assigned by reference, so two names pointing at the same object see each other's mutations. See [L01 — Data-transform playground](./lessons/L01-data-transform-playground.md).

**Prototype chain** — the sequence of objects the engine walks when looking up a property: check the object's own properties, then follow its `[[Prototype]]` link to the next object, repeating until the property is found or the chain ends at `null`. See [L03 — Objects & prototypes](./lessons/L03-objects-prototypes.md).

**Proxy** — an object that wraps a target and intercepts operations on it (property reads, writes, deletion, and more) through handler methods called traps. See [L06 — Hoisting, TDZ & Proxy Reactive State](./lessons/L06-proxy-reactive-state.md).

## R

**Reachability** — the property of an object being accessible from some root (a global, a stack frame, a closure) via a chain of strong references; garbage collection only reclaims objects that are no longer reachable. See [L08 — Memory & AST explorer](./lessons/L08-memory-leak-ast.md).

**Reducer** — the callback passed to `reduce`, shaped `(accumulator, currentItem) => nextAccumulator`, applied once per array element to fold the array down to a single value. See [L01 — Data-transform playground](./lessons/L01-data-transform-playground.md).

**Reflect** — a built-in object whose methods mirror the default behavior of each Proxy trap (`Reflect.set`, `Reflect.get`, and so on), used inside a trap to perform the normal operation before or after adding custom behavior. See [L06 — Hoisting, TDZ & Proxy Reactive State](./lessons/L06-proxy-reactive-state.md).

**Runtime-agnostic** — code that avoids runtime-specific globals (`process`, `Deno.env`, `Bun.file`) and sticks to language primitives and widely available web-platform APIs, so it runs unmodified in Node, Bun, Deno, and the browser. See [L09 — Runtime-agnostic micro-lib](./lessons/L09-runtime-agnostic-lib.md).

**Runtime shim** — a hand-written implementation (a class or function) that gives a proposed built-in (like a stage-1 `Observable`) real runtime behavior in engines today, ahead of the feature landing natively. See [L10 — TC39 Proposal Pipeline](./lessons/L10-tc39-proposal-pipeline.md).

## S

**SameValue vs SameValueZero** — two related equality algorithms: `Object.is` uses SameValue, where `NaN` equals `NaN` and `+0` does not equal `-0`; `===` behaves like SameValueZero for most practical purposes, where `NaN !== NaN` but `+0 === -0`. See [L06 — Hoisting, TDZ & Proxy Reactive State](./lessons/L06-proxy-reactive-state.md).

**Shallow copy (spread)** — `{...obj}` creates a new object that copies the source's top-level fields; nested objects inside it are still shared references, which is why the copy is shallow, not deep. See [L01 — Data-transform playground](./lessons/L01-data-transform-playground.md).

**Shape transition** — what happens when a property is added to an object after construction: V8 creates a new hidden class and moves the object onto it, which can pollute an inline cache even if the object's final shape matches other objects built differently. See [L07 — Engine model: inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md).

**Strong vs weak reference** — a strong reference (a plain variable, a `Map` key) keeps the object it points to reachable and un-collectable; a weak reference (a `WeakMap` key, a `WeakRef`) does not, so the object can still be garbage collected while the weak reference exists. See [L08 — Memory & AST explorer](./lessons/L08-memory-leak-ast.md).

**Subscription teardown** — the cleanup logic a subscription's setup function returns (or otherwise exposes) to release resources — like calling `clearInterval` — when a consumer unsubscribes or a sequence completes. See [L10 — TC39 Proposal Pipeline](./lessons/L10-tc39-proposal-pipeline.md).

## T

**TC39 stages 0–4** — the staged process a JavaScript language proposal moves through: stage 0 is an idea, stage 1 means the committee accepted it with a champion, stage 2 means spec text is being written, stage 3 means browser vendors are implementing it, and stage 4 means two independent implementations passed conformance and the feature is frozen for the next edition. See [L10 — TC39 Proposal Pipeline](./lessons/L10-tc39-proposal-pipeline.md).

**Temporal Dead Zone (TDZ)** — the window between a scope being entered and a `let`/`const` binding's declaration line, during which the binding exists but any read or write throws a `ReferenceError`. See [L06 — Hoisting, TDZ & Proxy Reactive State](./lessons/L06-proxy-reactive-state.md).

**This binding** — for a regular function, `this` is determined by the call site (how the function is invoked), not by where it was defined; an arrow function has no own `this` and inherits it lexically from its enclosing scope instead. See [L02 — Functions & closures](./lessons/L02-functions-closures.md) and [L03 — Objects & prototypes](./lessons/L03-objects-prototypes.md).

**Transform / transpiler plugin** — a visitor over an AST that matches certain node shapes and rewrites them into equivalent nodes the engine already understands, used when a proposal introduces new syntax the parser can't lex yet (like the `|>` pipe operator). See [L10 — TC39 Proposal Pipeline](./lessons/L10-tc39-proposal-pipeline.md).

**Trap** — a handler method on a `Proxy`'s handler object (like `set` or `has`) that intercepts a specific operation performed on the proxy's target. See [L06 — Hoisting, TDZ & Proxy Reactive State](./lessons/L06-proxy-reactive-state.md).

**TurboFan** — V8's optimizing JIT compiler; it compiles hot functions to machine code using inline-cache feedback, assuming the shapes it has seen so far will keep showing up, and deoptimizes back to Ignition when that assumption breaks. See [L07 — Engine model: inline caches & hidden classes](./lessons/L07-ic-hidden-classes.md).

**Truthy / falsy** — JavaScript's implicit boolean coercion in conditional contexts; the falsy set is fixed and small (`false`, `0`, `0n`, `""`, `null`, `undefined`, `NaN`), and everything else — including `[]`, `{}`, and `"0"` — is truthy. See [L01 — Data-transform playground](./lessons/L01-data-transform-playground.md).

**Type-level test** — a compile-time-only assertion (the `Expect<Equal<A, B>>` pattern) that a type equals exactly what's expected; it's erased entirely by the TypeScript compiler and catches an API type regression with no test runner needed. See [L09 — Runtime-agnostic micro-lib](./lessons/L09-runtime-agnostic-lib.md).

**TypeScript overload** — writing one function-signature declaration per call shape (with a single shared implementation underneath), so a function's return type can be inferred precisely from its specific input type rather than widened to a union. See [L09 — Runtime-agnostic micro-lib](./lessons/L09-runtime-agnostic-lib.md).

## V

**Visitor pattern** — the traversal style used to walk an AST: register a handler per node type, and the walker calls your handler only when it encounters a matching node, leaving everything else untouched. See [L08 — Memory & AST explorer](./lessons/L08-memory-leak-ast.md).

## W

**WeakMap** — a `Map`-like collection that holds only a weak reference to each key; once nothing else strongly references a key object, the entry (and its value) can be garbage collected automatically, and the collection can't be iterated or sized. See [L08 — Memory & AST explorer](./lessons/L08-memory-leak-ast.md).

**WeakRef** — a wrapper that holds a weak reference to any single object; call `.deref()` to get the object back, or `undefined` if it has already been collected — useful for caches where a stale miss is acceptable. See [L08 — Memory & AST explorer](./lessons/L08-memory-leak-ast.md).

## Y

**Yield / suspension point** — a `yield` statement inside a generator function is where execution pauses; the engine saves the entire stack frame at that point and hands `{ value, done: false }` back to whoever called `.next()`, resuming exactly there on the next call. See [L05 — Iteration & laziness](./lessons/L05-iterators-generators.md).

**[[Prototype]]** — the internal slot every object carries, pointing to another object (or `null`), that the prototype chain lookup follows on every property access. See [L03 — Objects & prototypes](./lessons/L03-objects-prototypes.md).
