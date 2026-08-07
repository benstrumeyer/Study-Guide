# JavaScript Fundamentals — The Full Ladder

JavaScript looks like a scripting language for shuffling data around a page, but underneath it is a single-threaded runtime with its own scheduling model, its own memory model, an engine that secretly compiles your objects into fixed-shape records, and a public standards process that keeps adding syntax on a multi-year cadence. This lesson takes you from "I can transform an array" all the way to "I understand why V8 is fast, why memory leaks happen, and how tomorrow's JS syntax gets into your build today."

By the end of Level 10 you'll be able to: reason correctly about value vs. reference semantics and coercion; build and debug closures; explain and use the prototype chain and `this`-binding tools; predict the exact output order of any mix of sync code, promises, and timers; write lazy, infinite-safe iteration with generators; use `Proxy`/`Reflect` to build reactivity and understand hoisting/TDZ precisely; reason about V8's hidden classes and inline caches well enough to keep hot code fast; manage memory lifecycles with `WeakMap`/`WeakRef`/`FinalizationRegistry` and read/transform an AST like a codemod does; author a runtime-agnostic library with a real type-safety and benchmarking discipline; and track a TC39 proposal from idea to shipped syntax, shimming and transforming it safely in the meantime.

The ten levels build directly on each other: 1–3 are the data/function/object foundations everything else assumes; 4–5 add time and laziness; 6 adds the engine's pre-execution behavior and a first look at metaprogramming; 7–8 go under the hood of the engine itself (performance, memory); 9–10 are architect-level concerns — authoring code other people depend on and tracking the language's own evolution.

## How to use this lesson

Read it top to bottom once, then use it as a voice-mode reference: ask "explain the microtask/macrotask ordering again" or "quiz me on hidden classes" and dig into any level out loud. Each level ends with a **Prove it** — a concrete hands-on task; do it (mentally or on a scratch file) before moving on.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Foundational | Transform data safely with `map`/`filter`/`reduce`, understanding value vs. reference and truthiness |
| 2 | Foundational | Build and debug closures; explain why `memoize`/`once`/`debounce` retain private state |
| 3 | Foundational | Explain and use the prototype chain, `Object.create`, and `call`/`apply`/`bind` |
| 4 | Intermediate | Predict exact execution order across the call stack, microtask queue, and macrotask queue |
| 5 | Intermediate | Write lazy, protocol-correct iteration with iterators, generators, and async generators |
| 6 | Intermediate/Advanced | Reason precisely about hoisting/TDZ and build reactive state with `Proxy`/`Reflect` |
| 7 | Advanced | Explain V8 hidden classes and inline cache states well enough to keep hot paths monomorphic |
| 8 | Advanced | Manage object lifecycles with `WeakMap`/`WeakRef`/`FinalizationRegistry`; read and mutate an AST |
| 9 | Expert | Author a runtime-agnostic library with type-level tests and honest benchmarks |
| 10 | Expert | Track a TC39 proposal through its stages and safely shim/transform pre-stage-4 syntax |

---

## Level 1 — Data-Transform Playground

**Capability.** Transform data safely with `map`/`filter`/`reduce`, understanding value vs. reference and truthiness underneath them.

**Concept cluster:** primitives vs. references (value vs. reference assignment), coercion and truthiness (the falsy set), `Array.prototype.filter`, `Array.prototype.map`, `Array.prototype.reduce`, spread syntax as shallow copy, pure transforms.

**Teaching**

JavaScript has exactly two value categories, and confusing them is the single most common source of "why did my object change when I didn't touch it" bugs. **Primitives** — `number`, `string`, `boolean`, `null`, `undefined`, `symbol`, `bigint` — are assigned **by value**: `let b = a` gives `b` an independent copy, and mutating `b` never touches `a`. **Objects** (including arrays and functions) are assigned **by reference**: `let b = a` makes `b` point at the *same* object in memory, so `b.x = 1` also changes what `a.x` reads, because there is only one object and two names for it. Picture handing a co-worker the actual order slip (reference) versus a photocopy (value) — mutating the slip mutates what both of you are holding; mutating your own photocopy doesn't touch theirs.

This is exactly why `map`, `filter`, and `reduce` are designed the way they are: they are **pure transforms** — none of them mutate the source array, and each returns a new value. `filter` keeps the original tickets that pass a boolean test but never touches them; `map` runs every surviving item through a stamp that produces a *copy* with changes; `reduce` walks the mapped items and folds them into one final accumulated value. Because objects are references, the standard way to "change one field" on a copy is the shallow-copy spread: `{...obj, score: obj.score * 2}` creates a brand-new object that inherits every field of the old one except the one you override — the original is untouched. The key word is *shallow*: if a field is itself an object, the copy still points at that same nested object, so a spread copy is not a deep copy.

Underneath every `if`, `&&`, `||`, or filter predicate that returns a bare value (not an explicit boolean), JavaScript performs **coercion to boolean**. The falsy set is small, fixed, and worth memorizing exactly: `false, 0, 0n, "", null, undefined, NaN`. Everything else is truthy — including `[]`, `{}`, the string `"0"`, and `-1`. So `filter(item => item.score)` silently drops every row whose score is exactly `0`, even if some other field (like an `active` flag) says the row should stay — because the filter only ever looks at the truthiness of what the predicate returns. This convenience is worth naming explicitly whenever you rely on it, because a reviewer skimming `item => item.score` may assume it means "score exists" rather than "score is truthy."

`reduce(fn, initialValue)` takes a reducer `(accumulator, currentItem) => nextAccumulator` and an initial value. Skip the initial value and `reduce` uses the array's first element as the starting accumulator instead — fine when you know the array is non-empty, a runtime error (`TypeError: Reduce of empty array with no initial value`) if it might not be.

**Prove it.** Build a five-row data table with an editable numeric score and a boolean flag per row; wire up a live pipeline — `filter` → `map` → `reduce` — where changing any row's score immediately re-derives every downstream stage, and add a toggle so you can watch `item.active === true` filtering behave differently from a bare `item.score` truthy filter on a row where score is `0`.

---

## Level 2 — Functions & Closures

**Capability.** Build and debug closures; explain why `memoize`, `once`, and `debounce` retain private state between calls.

**Concept cluster:** closures and lexical scope, first-class functions, `this` binding vs. closures, arrow-function lexical `this`, rest/spread parameters, `Map` as a cache, garbage collection and closure retention.

**Teaching**

A function in JavaScript is a value — first-class — meaning it can be stored in a variable, passed as an argument, and returned from another function. The interesting behavior happens at the moment a function is *created*: it captures a **live reference** to the lexical scope it was defined inside — not a snapshot of the values at that instant, but an ongoing link to the actual variable environment. That captured environment *is* the closure. Think of it as a backpack the inner function packs the moment it's born, carrying every variable it can currently see, and no one outside that function can reach inside the backpack. Because the closure keeps a live reference to that environment, the garbage collector cannot reclaim those variables as long as the closure itself is reachable — which is precisely the mechanism that lets state "survive" after the outer function has already returned and vanished from the call stack.

Three classic utilities are just three different backpacks:

- **`memoize(fn)`** closes over a `Map` used as a cache. On each call, build a key from the arguments (commonly `JSON.stringify(args)`), return the cached value on a hit, or compute once, store, and return on a miss. Calling `square(2)` twice logs "computing" only on the first call — proof the cache survived between calls in the closure, not in some external file-level variable. The caveat: the cache key is structural, so subtly different argument *shapes* (e.g. object key order) can produce different cache entries even for "the same" logical input.
- **`once(fn)`** closes over a boolean flag and a stored result. The first call runs `fn`, stores its return value, and flips the flag; every subsequent call short-circuits and returns the stored value without re-running `fn`. This is the mechanism behind one-time initialization code that's safe to call redundantly.
- **`debounce(fn, ms)`** closes over a single timer handle. Every call clears whatever timer is currently pending and schedules a fresh one `ms` milliseconds out, so only the last call in a rapid burst actually fires — like an elevator door that resets its close-timer every time someone steps back in, only actually closing once the flow of people stops. Wiring `debounce` to an input's `onChange` means typing quickly produces exactly one delayed "search fired" event, ~`ms` after the last keystroke.

`this` is a separate concept from closures and is the thing most likely to trip you up next to them: a regular function's `this` is determined by *how it is called* (the call site), not by where it's defined. An arrow function has **no own `this`** at all — it lexically inherits whatever `this` is in the enclosing scope, exactly the way it inherits any other closed-over variable. Rest/spread parameters (`...args`) let a wrapper function (like `memoize`'s wrapper) accept and forward any signature transparently, without hard-coding a specific parameter list.

**Prove it.** Implement `memoize`, `once`, and `debounce` from scratch (no library), wire each to a visible call-log, and demonstrate: a memoized `square` that logs "computing" exactly once for repeated identical calls; a `once`-wrapped `init` that logs its "ran" line exactly once no matter how many times it's invoked; and a debounced search handler wired to a text input that fires exactly once, ~500ms after you stop typing a burst of keystrokes.

---

## Level 3 — Objects & Prototypes

**Capability.** Explain and use the prototype chain, `Object.create`, and `call`/`apply`/`bind` to control both property lookup and the `this` context of function calls.

**Concept cluster:** the `[[Prototype]]` internal slot and prototype chain, delegation (vs. copying) as the inheritance model, `Object.create`, own vs. inherited properties (`Object.keys`, `hasOwnProperty`), `fn.call`, `fn.apply`, `fn.bind` (and `bind`'s returned function as a closure).

**Teaching**

Every JavaScript object carries a hidden internal slot, `[[Prototype]]`, pointing at another object (or at `null`). Property access — `obj.method` — triggers a lookup algorithm specified by the language itself, not a runtime quirk: check `obj`'s own properties first; if not found, follow `[[Prototype]]` to the next object and repeat, recursively, until the property is found or the chain terminates at `null`. Objects never *copy* methods down from a parent — they **delegate** the lookup upward at call time. Picture an org chart for looking things up: ask Rex the dog "can you speak?"; Rex checks his own pockets first (own properties), finds nothing, so he asks his manager `DogProto`, who has a `speak` method — found. If `DogProto` didn't have it, the search keeps climbing to `AnimalProto`, then to `Object.prototype`, then hits `null` and stops.

`Object.create(proto)` is the primitive operation underneath this model: it creates a brand-new object whose `[[Prototype]]` is set directly to `proto`, with no constructor ceremony at all — and it's exactly what `class` syntax desugars to under the hood. Building a two-level hierarchy by hand looks like: `AnimalProto` is a plain object holding a `speak` method; `DogProto = Object.create(AnimalProto)` then gets its *own* `speak` (which **overrides** Animal's, because the engine finds `DogProto`'s version first while walking the chain) plus a `fetch` method; `createDog` does `Object.create(DogProto)` and stamps only instance-specific own properties (`name`, `breed`) onto the result. The resulting instance has **zero methods of its own** — every method call walks the chain at runtime. That's exactly why `Object.keys(dog)` lists only `name` and `breed`: inherited methods are not own properties, so `hasOwnProperty` won't find them either, and `Object.getPrototypeOf(obj)` is how you read the `[[Prototype]]` slot directly to confirm a chain matches what you expect.

`this` inside a regular function is determined by the call site, and three built-ins exist specifically to control it:

- **`fn.call(ctx, ...args)`** — invokes `fn` immediately with `this` set to `ctx`, args passed individually.
- **`fn.apply(ctx, args)`** — identical, but args arrive as an array (handy when you're forwarding an `arguments` object or a spread you already have as an array).
- **`fn.bind(ctx, ...partial)`** — returns a *new* function with `this` and any leading arguments permanently locked in. This returned function is itself a closure: it closes over the original function reference and the locked `this`/partial-args, so every later call automatically picks those up without re-specifying them. Implementing `myBind` by hand makes this concrete: it closes over `original` and `partial`, returns a `bound` function that, when later invoked with more args, prepends the partial args and calls `original.apply(ctx, [...partial, ...newArgs])`.

**Prove it.** Build a two-level `Animal → Dog` hierarchy purely with `Object.create` (no `class`), render its prototype chain as a visual left-to-right sequence terminating at `null`, then hand-roll `myBind`/`myCall`/`myApply` and demonstrate a bound function whose locked `this.user` and pre-filled first argument both show up correctly when called later with additional arguments.

---

## Level 4 — Event-Loop Simulator

**Capability.** Predict the exact execution order across the call stack, the microtask queue, and the macrotask queue for any mix of synchronous code, promises, and timers.

**Concept cluster:** the single-threaded call stack, the microtask queue, the macrotask (task) queue, the event-loop drain algorithm, `setTimeout` semantics, `Promise.then` scheduling.

**Teaching**

JavaScript runs on exactly one thread with exactly one **call stack** — the one place code is ever actually executing. Synchronous code runs to completion on that stack; nothing else can interleave mid-execution. Asynchronous work is *handed off* to the runtime (timers, network, DOM events) and its callback is *queued*, not executed immediately — this is the crucial fact that makes async code non-blocking without JavaScript ever running two things at once.

There are two queues with different priority, and the difference between them is the entire subject:

- **Microtask queue** — `Promise.then/catch/finally`, `queueMicrotask`, `await` continuations. Once the call stack empties, the loop drains this queue **completely**, including any *new* microtasks that draining schedules along the way.
- **Macrotask (task) queue** — `setTimeout`/`setInterval`, I/O, UI events, `MessageChannel`. The loop takes exactly **one** macrotask per iteration of the loop.

The full cycle: run sync code to completion → stack empties → drain **all** microtasks (fully, recursively) → take **one** macrotask → drain all microtasks again → repeat. Picture a chef alone at a pass (the call stack) with two trays: a microtask tray of quick follow-ups from the dish just finished, and a macrotask tray of whole new tickets. The chef's one rule: never take a new ticket while any follow-up remains on the microtask tray. Finish every follow-up, *then* take exactly one new ticket, then drain follow-ups again.

This produces the fact that surprises almost everyone: `setTimeout(fn, 0)` does **not** mean "run now" — it means "queue `fn` as a macrotask," which always sits behind every currently-pending microtask, regardless of source-code order. Walk the canonical example:

```js
console.log('A');
setTimeout(() => console.log('D'), 0);
Promise.resolve().then(() => console.log('C'));
console.log('B');
```

`A` logs synchronously. The `setTimeout` callback is queued as a macrotask (even at 0ms, it cannot jump the line). The `.then` callback is queued as a microtask. `B` logs synchronously. The synchronous function returns and the stack empties — only *now* can the event loop act. Microtasks drain first and fully: `C` logs. Only then does the loop take one macrotask: `D` logs. Final order: **A · B · C · D** — not the `A B D C` most people guess, because they reason from source order rather than from queue priority. The same priority rule governs real frameworks: a UI state update flushed as a microtask lands before a `setTimeout` callback does, and code that floods `queueMicrotask` can starve rendering and input entirely, since the loop never reaches the macrotask queue (where UI events live) until microtasks are exhausted.

**Prove it.** Given any short program mixing `console.log`, `setTimeout(..., 0)`, and `Promise.resolve().then(...)`, write out the call-stack/microtask-queue/macrotask-queue state after every line executes, then predict the final console output order before running it — and be able to explain in one sentence why `setTimeout(fn, 0)` never preempts a pending promise callback.

---

## Level 5 — Iterators & Generators

**Capability.** Write lazy, protocol-correct iteration with iterators, generators, and async generators — sequences that do only the work that's actually demanded.

**Concept cluster:** the iterator protocol (`Symbol.iterator`, `.next()` returning `{value, done}`), generator functions (`function*`, `yield` as a suspension point), laziness and lazy pipelines, async generators (`async function*`, `for await…of`), two-way communication via `.next(value)`.

**Teaching**

JavaScript's **iterator protocol** is two small contracts working together: an **iterable** has a `[Symbol.iterator]()` method that returns an **iterator**; an **iterator** has a `.next()` method returning `{ value, done }`. `for…of`, spread (`[...iter]`), destructuring, and `Array.from` all invoke this protocol automatically — implement `[Symbol.iterator]` on any custom data structure and it instantly works with all of them.

A `function*` (generator function) is syntactic sugar that implements *both* contracts at once: calling it returns a `Generator` object that is itself both iterable and an iterator, and every `yield` statement inside it becomes a suspension point — the engine saves the *entire stack frame* and hands `{ value, done: false }` back to whoever called `.next()`. Because each suspension preserves the generator's own local variables, you get persistent state for free between calls, with no class and no external variable needed — the generator closes over its own frame the same way a closure does. Picture a vending machine with an infinite supply: you press a button (`.next()`) and exactly one item comes out; the machine does nothing until you press again. It never pre-fills a shelf, unlike `Array.from({length: Infinity})`, which tries to materialize everything at once and hangs or crashes.

**Laziness means doing only what's asked**, and lazy pipelines are the concrete payoff: chain several generator wrappers — `lazyFilter(source, predicate)`, `lazyMap(filtered, transform)`, `take(mapped, k)` — and the *pull* travels backward through the chain: `take` asks `map` for one value, `map` asks `filter`, `filter` asks the source generator, and only then does the source actually produce one number. A `filter` step sitting in front of an infinite source rejects however many values it needs to along the way, but only when a downstream `take(5)` actually demands exactly 5 passing values — never more, no matter how large the source conceptually is.

`async function*` extends the same idea across time: instead of `yield value`, the body does `await something` then `yield value`, so a slow stream (network, file, event source) can be modeled with the identical `for…of`-flavored syntax — specifically `for await…of`, which drives the generator and unwraps the `Promise<{ value, done }>` that `.next()` now returns. A consumer loop can also `break` out early, which is how you cancel an in-flight async stream cleanly — the `for await…of` loop stops calling `.next()` and the pace/cancellation is entirely in the consumer's hands.

Generators also support two-way communication: `const input = yield result` lets the *caller* inject a value back into the generator on the next `.next(value)` call — the mechanism underneath coroutine-based frameworks like Redux-Saga.

**Prove it.** Implement an infinite `rangeGen(start, step)` generator and step it manually via repeated `.next()` calls to confirm it's genuinely suspended (not pre-computing); then chain `lazyFilter` (even numbers) → `lazyMap` (square) → `take(k)` over that same infinite source and show that raising `k` from 1 to 10 computes exactly that many even squares and no more, however large the underlying source is.

---

## Level 6 — Hoisting, TDZ & Proxy Reactive State

**Capability.** Reason precisely about hoisting and the temporal dead zone, and build reactive state from first principles using `Proxy` and `Reflect`.

**Concept cluster:** hoisting as a parse-then-execute two-pass process, `var` vs. `let`/`const` hoisting, the Temporal Dead Zone (TDZ), `Proxy` and handler traps, pairing traps with `Reflect`, `===` vs. `Object.is` vs. `Number.isNaN` and the `NaN`/`±0` edge cases.

**Teaching**

When the engine enters a scope, it makes two passes: **parse** (which registers every name it will need) then **execute** (which runs your code line by line). Picture a librarian who reads every book title in the room before letting anyone open a book — she already has the full index by the time you ask, but some books are locked in a glass case until officially checked out. The four binding kinds behave differently under this model:

- **`function` declarations** — the entire binding, name *and* body, is available from the very first line of the scope. You can call `fnDecl()` above the line where it's textually written.
- **`var`** — the name is hoisted and initialized to `undefined` immediately. Reading it above its `=` line returns `undefined`, not an error.
- **`let` / `const`** — the name *is* hoisted (the binding exists in the scope's record from the start), but it sits in the **Temporal Dead Zone** until execution reaches its declaration line. Any read or write during the TDZ throws `ReferenceError: Cannot access 'y' before initialization` — note the message says "before initialization," not "not defined," because the crucial insight is that TDZ is *not* "un-hoisted": the binding exists, it is just intentionally unreadable until initialized. The TDZ ends the instant execution reaches the `let`/`const` line; `const` additionally accepts exactly one assignment ever — a second throws `TypeError: Assignment to constant variable`.

`Proxy` and `Reflect` let you intercept and augment the fundamental operations on an object. `new Proxy(target, handler)` wraps `target`; `handler` is a plain object whose methods (called **traps**) intercept operations like property reads and writes. Every trap has a matching `Reflect` method that performs the *default* behavior, so the idiomatic pattern augments rather than replaces:

```js
const state = new Proxy(target, {
  set(target, key, value) {
    const ok = Reflect.set(target, key, value); // do the normal write
    notifySubscribers();                          // then tell listeners
    return ok;
  },
});
```

This is, minus scheduler batching, exactly how Vue 3's reactivity system works: every `store.state.x = 1` fires the `set` trap, which performs the real write via `Reflect.set` and then notifies every subscribed listener — with no framework magic beyond a `Proxy` and a `Set` of callback functions. Picture a hotel concierge in front of every guest room: any attempt to enter or leave calls the concierge first, who can log it, deny it, forward it, or all three — that's what a `Proxy` is for any JavaScript object. The `has` trap works the same way for the `in` operator, useful for building sandboxes that report "property not found" instead of throwing.

Finally, three equality tools diverge in exactly two edge cases, both worth memorizing: `===` (strict equality) says `NaN !== NaN` (an IEEE 754 rule) and `+0 === -0` (they collapse to equal). `Object.is(a, b)` uses the SameValue algorithm instead: `Object.is(NaN, NaN)` is **true**, and `Object.is(+0, -0)` is **false** — reach for it when you genuinely need to distinguish `-0` from `+0` (rare, mostly signal-processing code) or detect `NaN` without a separate check. `Number.isNaN(v)` is the safe way to test for `NaN` specifically — unlike the global `isNaN()`, it does not coerce its argument first, so `Number.isNaN("foo")` correctly returns `false` where global `isNaN("foo")` would (surprisingly) return `true`.

**Prove it.** Step through the parse/init/assign lifecycle of one `function`, one `var`, one `let`, and one `const` binding declared in the same scope, narrating what each looks like at each phase (including the TDZ state for `let`/`const`); then build a ~30-line reactive store on `Proxy` whose `set` trap calls `Reflect.set` and notifies subscribers, and confirm a UI re-renders on every state mutation with zero framework state hooks inside the store itself.

---

## Level 7 — Inline Caches & Hidden Classes

**Capability.** Explain V8's hidden-class and inline-cache model well enough to write code that stays fast — specifically, to keep hot property-access sites monomorphic.

**Concept cluster:** hidden classes (shapes/maps), shape transitions, inline caches and their three states (monomorphic, polymorphic, megamorphic), the Ignition interpreter and TurboFan JIT, deoptimization.

**Teaching**

When you write `{ x: 1, y: 2 }`, V8 does not store those properties in a hash table. Instead it assigns the object a **hidden class** (also called a shape or map) — an internal descriptor recording exactly where each property lives, e.g. "`x` is at byte-offset 8, `y` is at byte-offset 16." Property reads then become direct memory loads instead of hash lookups. Two objects share a hidden class **if and only if** they have the same properties added in the same order: `{x:1,y:2}` and `{x:9,y:0}` share one; `{x:1,y:2}` and `{y:2,x:1}` do not, because the properties were added in a different order. Adding a property *after* construction triggers a **shape transition** — V8 creates a new hidden class and transitions the object from the old shape to the new one, and any compiled code that had assumed the old shape is now invalid for that object.

Every property-access site in your code (`obj.x`) carries an attached **inline cache (IC)** that records which hidden class(es) it has seen there and the matching byte offset, so subsequent hits skip the lookup entirely. There are three states:

- **Monomorphic** — the site has seen exactly 1 shape. A direct memory-offset load; the optimizing compiler can reduce this to essentially one machine instruction.
- **Polymorphic** — 2–4 shapes seen. V8 keeps a small dispatch table; still compiled, but with a branch per shape — acceptable for genuinely union-typed data (e.g. API responses with optional fields), as long as you stay under about 4 shapes at one call site.
- **Megamorphic** — 5+ shapes. The IC gives up and is evicted; every access at that site falls back to a generic runtime hash-table lookup, and the optimizing compiler **bails out (deoptimizes)** any function that hits this site.

Picture a librarian handing out books: seeing only one shelving system, she memorizes the exact route and is instant (monomorphic); seeing three or four systems, she keeps a small cheat-sheet per system and stays fast (polymorphic); seeing twenty systems, she gives up memorizing and looks up the layout from scratch every time (megamorphic) — real time lost on every single request.

Under this sits V8's two execution tiers: **Ignition**, the bytecode interpreter every function starts in, and **TurboFan**, the optimizing JIT that compiles hot loops to machine code using the IC feedback gathered so far — "this call site has always seen shape C0, so assume that and skip the check." When that assumption breaks (a new, unexpected shape shows up at a site TurboFan had optimized), a **deoptimization** occurs: the frame is thrown back down to Ignition and the IC resets. Enough deopts in a hot path and performance craters, invisibly, from the outside.

Two practical takeaways follow directly: build all of an object's properties **up front**, in a consistent order, rather than adding fields piecemeal after construction — even if the *final* shape looks identical to a stable version, constructing it incrementally still generates a shape transition for every instance, polluting the IC at every call site that reads them. And avoid mixing 5+ shapes at one hot read site — prefer homogeneous arrays of same-shaped objects over heterogeneous ones inside tight loops.

**Prove it.** Run three microbenchmarks of 500,000 property reads each — one over 1,000 objects all created as `{x: i}` (monomorphic), one cycling through 4 progressively-larger shapes (polymorphic), one with 20 distinct per-object shapes (megamorphic) — using `performance.now()` to time each, and confirm the monomorphic case measurably beats the megamorphic case (commonly 2–5×) on the same engine.

---

## Level 8 — Memory & AST Explorer

**Capability.** Manage object lifecycles correctly with `WeakMap`/`WeakRef`/`FinalizationRegistry`, and read/traverse/mutate an AST the way a codemod or linter auto-fixer does.

**Concept cluster:** reachability and garbage collection, `Map` as a strong reference (and its leak risk), `WeakMap`, `WeakRef`, `FinalizationRegistry`, the Abstract Syntax Tree (ESTree shape), the codemod pipeline (parse → traverse → mutate → generate), the visitor pattern.

**Teaching**

JavaScript is garbage-collected: the engine periodically identifies objects no longer **reachable** from any root (globals, stack frames, closures) and frees them. "Reachable" means some *strong* reference somewhere still points at the object. Picture a cloakroom: you hand in your coat (an object) and get a ticket (a reference). A `Map<object, V>` is a second attendant who *also* writes down your coat number independently — even after you throw away your own ticket, that attendant's copy means the coat can never be discarded, because the `Map` holds a strong reference to every key it stores. This is the classic listener/cache leak: store DOM nodes or object instances as `Map` keys and forget `map.delete(key)` when you're done with them, and those objects can never be reclaimed even though every other part of the program has forgotten about them — and the bug is invisible in the UI, only visible via a heap snapshot or by watching the `Map`'s `.size` grow past the number of items you can actually see.

A **`WeakMap<object, V>`** holds only a **weak** reference to each key — like an attendant who writes your coat number in pencil: the moment *you* discard your own ticket (nothing else strongly references that key object), the GC is free to collect the key, and its associated value simply disappears with it, automatically. The trade-off for this automatic cleanup: you cannot iterate a `WeakMap` or ask its size, because its contents can vanish at any moment outside your control. `WeakRef<T>` generalizes the idea to hold a weak reference to *any* single object, dereferenced on demand via `.deref()` (which returns `undefined` once the target's been collected) — useful for caches where a stale miss is an acceptable cost. `FinalizationRegistry` registers a callback that fires *after* a target object is actually collected; the spec does not guarantee it fires promptly or even at all, but in practice engines like V8 and SpiderMonkey do fire it, which makes it genuinely useful for debugging leak fixes and for releasing external (non-GC-tracked) resources tied to a JS object.

Separately: parsing JavaScript source turns text into an **Abstract Syntax Tree (AST)** — an object graph where every language construct is a typed node, following the community-standard **ESTree** shape (Babel extends it slightly). A **codemod** is a script that (1) **parses** source into this tree, (2) **traverses** it — typically via a **visitor pattern**, "call this handler whenever you see a node of type `VariableDeclaration`" — (3) **mutates** matching nodes (e.g., flip `node.kind` from `"var"` to `"const"`), and (4) **prints** the modified tree back to source with a generator that preserves formatting where it can. This is exactly how Babel plugins, ESLint's `--fix`, and `jscodeshift`'s bulk file migrations all work — the visitor pattern means only the nodes you care about are ever touched; everything else in the tree passes through unchanged. A minimal real Babel plugin looks like:

```js
export default function() {
  return {
    visitor: {
      VariableDeclaration(path) {
        if (path.node.kind === 'var') path.node.kind = 'const';
      },
    },
  };
}
```

**Prove it.** Build a small demo with a "leaky" mode using a plain `Map` as a cache keyed by object — removing an item from the visible list but never calling `map.delete`, so the Map's `.size` visibly diverges from the list length — next to a "safe" mode using a `WeakMap` for the same cache plus a `FinalizationRegistry` that logs when a removed key is actually reclaimed; separately, hand-parse three `var` declarations into a tiny AST, run a visitor that flips every `kind: "var"` to `kind: "const"`, and re-print the transformed source.

---

## Level 9 — Runtime-Agnostic Micro-Lib

**Capability.** Author a small library that behaves identically across Node, Bun, Deno, and the browser, backed by a real type-safety contract and honest performance benchmarks.

**Concept cluster:** portability (avoiding runtime-specific globals), the iteration protocol as a target interface (not "Array-only"), TypeScript function overloads for type-preserving composition, type-level tests (`Expect<Equal<A, B>>`), `performance.now()` as a cross-runtime benchmarking primitive, retry-with-backoff as an async design pattern.

**Teaching**

A runtime-agnostic library is a power strip: it doesn't care whether the plugged-in appliance is a lamp or a toaster, only that the plug fits the socket — and the "socket" here is a precisely-defined public API and its types, built only from language primitives and well-known web-platform APIs (`performance.now`, `setTimeout`, `for…of`) rather than runtime-specific globals like `process`, `Deno.env`, or `Bun.file`. Three concerns define a well-authored library:

- **Portability** — stick to primitives available everywhere, so the same code runs unmodified in Node, Bun, Deno, or a browser.
- **Type safety** — your published types are a contract with every caller. If a return type accidentally widens (say, from `string` to `string | undefined`), callers break silently at runtime unless something catches the change at compile time.
- **Performance guarantees** — a benchmark run in the same runtime the library will actually be used in is the only honest way to set a perf budget; `performance.now()` exists as a high-resolution timer in every one of these runtimes, which is exactly why it's the right primitive to standardize benchmarks on instead of `Date.now()` (which floors at ~1ms).

Concretely: **`pipe(value, ...fns)`** does left-to-right function composition; at runtime it's a plain `reduce`, but the interesting part is purely in the types — one TypeScript **overload** per arity (1 through 4 steps) lets the compiler infer each step's return type from the previous step's output, with no `as` casts anywhere. Overloads are compile-time-only declarations; they generate no runtime code. **`chunk(iterable, size)`** splits any `Iterable<T>` into arrays of at most `size` elements using only `for…of` — critically, it never calls `.slice`, `.splice`, or `.length`, which are Array-*only* members, so it works unmodified over `Set`s, `Map`s, and generator sequences. This is runtime-agnostic *by design*: writing against the iteration protocol rather than against `Array` specifically is what keeps a function maximally composable. **`retry(fn, options)`** implements async retry with exponential back-off — each attempt doubles the wait (`baseDelayMs * 2^i`) — and per-attempt timeouts are implemented as a race between the real promise and a `setTimeout`-backed rejection, deliberately avoiding `AbortController` so the code stays compatible with environments that lack it.

**Type-level tests** are the mechanism that catches API regressions the moment they happen, not the moment a test suite runs: `Expect<Equal<A, B>>` resolves to a compile error unless `A` and `B` are the *exact* same type (using a distributive-conditional trick to distinguish `any` from a concrete type). These assertions live directly in the library source file so they can never drift out of sync, are checked purely by `tsc --noEmit` in CI with no test runner involved, and are erased entirely by the compiler — zero bytes shipped in the output. Finally, a **benchmark harness** built on `performance.now()` warms the engine up first (letting the JIT optimize the hot path, the same monomorphic-vs-megamorphic concern from Level 7), then measures a tight loop and reports the **median** rather than the mean — median resists being skewed by a stray GC pause the way a mean would be.

**Prove it.** Write `pipe` with per-arity TypeScript overloads and confirm (by hovering in an editor) that the inferred return type changes correctly at each step; write `chunk` and run it unmodified over an array, a `Set`, and a hand-written generator to prove it never assumes `Array`; add one `Expect<Equal<A,B>>` type test per exported function and confirm `tsc --noEmit` fails the build the moment you deliberately widen a return type.

---

## Level 10 — TC39 Proposal Pipeline

**Capability.** Track a TC39 proposal through its stages and safely use pre-stage-4 language features today via a hand-written runtime shim and a syntax transform.

**Concept cluster:** TC39 stages 0–4, runtime shims for proposed built-ins, transforms/transpiler plugins for proposed syntax, an org-level polyfill strategy keyed to stage.

**Teaching**

New JavaScript features don't simply appear — they move through a public committee process with five numbered checkpoints, and understanding those checkpoints is what lets an architect safely use tomorrow's feature today. **Stage 0** is just an idea. **Stage 1** means the committee has accepted it as worth exploring and a named champion owns it. **Stage 2** means the actual spec text is being written. **Stage 3** means browser vendors are implementing it and filing bugs against the spec text itself. **Stage 4** means two independent implementations have passed the full conformance test suite — the feature is frozen and will ship in the next ECMAScript edition. Picture TC39 as a food-safety board for new syntax: a champion proposes a new ingredient, the board runs it through the five checkpoints, and only at "finished" (stage 4) does it ship everywhere — before that, you can still taste it in your own kitchen, but you have to write the recipe yourself.

Two different kinds of "writing the recipe yourself" correspond to two different kinds of proposals:

- **Runtime shim** — used when a proposal defines a new *built-in* (an `Observable` class, `Temporal`, `Record`). You install a class or function matching the spec's interface; it runs in every engine today because it's just ordinary JavaScript. The risk: you're implementing a spec that isn't final, so the shim may need updates as the spec text itself changes underneath you.
- **Transform (transpiler plugin)** — used when a proposal introduces new *syntax* (the `|>` pipe operator, decorators, optional chaining before it reached stage 4). The engine's own parser won't even lex a file using unrecognized syntax without crashing, so a Babel/SWC/esbuild plugin acts as a **visitor** over the AST that matches specific node shapes and rewrites them into equivalent nodes the engine already understands: `source → parse → AST → generate → output`. A pipe-operator transform, concretely, parses `a |> b |> c` into a left-nested tree `Pipe(Pipe(a, b), c)`, then a generator folds that tree by turning every `Pipe(l, r)` into `r(l)` recursively, collapsing the whole chain into ordinary nested calls: `c(b(a))`.

An **org polyfill strategy** turns these two mechanisms into a concrete stage-keyed policy: stage 0–1 proposals are experimental-only, never shipped to production, because the spec itself will still change; stage 2–3 proposals are allowed behind a feature flag paired with a hand-rolled shim plus a build transform, with every TC39 meeting's notes reviewed for breaking changes to the spec; stage 4 proposals mean the shim becomes dead code — delete it and rely on the native engine, using a `browserslist` + `core-js` combination only for the transition window while some target browsers haven't caught up yet. One notable exception worth calling out: for a proposal like `Temporal` that has an actively-maintained reference-implementation polyfill (`@js-temporal/polyfill`), the right move is using that community polyfill rather than hand-rolling your own shim, since it tracks the evolving spec text for you.

**Prove it.** Implement a stage-1-style `Observable` class from scratch with `map`/`filter`/`take` operators that are all lazy (nothing runs until `.subscribe()` is called), demonstrate a synchronous chain where `.take(3)` provably stops upstream emission early, and separately build a tiny parse → AST → generate pipeline that desugars `a |> b |> c` into `c(b(a))`, confirming the AST always nests left-to-right.

---

## Glossary

- **Primitive** — a value type (`number`, `string`, `boolean`, `null`, `undefined`, `symbol`, `bigint`) copied by value on assignment.
- **Reference (object)** — arrays, functions, and plain objects; assignment copies a pointer to shared memory, not the data itself.
- **Truthy / falsy** — JavaScript's implicit boolean coercion; the falsy set is exactly `false, 0, 0n, "", null, undefined, NaN`.
- **Pure transform** — a function (like `map`/`filter`/`reduce`) that returns a new value without mutating its input.
- **Shallow copy** — a copy (e.g. via spread `{...obj}`) where top-level fields are duplicated but nested objects remain shared references.
- **Closure** — a function bundled with a live reference to the lexical scope it was created in, letting it read/write those variables after the outer function has returned.
- **Lexical scope** — the scope structure determined by where code is physically written, which closures capture.
- **`this` (call-site binding)** — for regular functions, determined by how the function is invoked, not where it's defined; arrow functions instead inherit `this` lexically.
- **`call` / `apply` / `bind`** — built-ins for controlling a function's `this`: `call` (individual args), `apply` (args as array), `bind` (returns a new function with `this` and leading args locked in).
- **`[[Prototype]]`** — the internal slot every object carries, pointing to another object or `null`, walked on every property lookup.
- **Prototype chain** — the sequence of objects visited via `[[Prototype]]` during property lookup, ending at `null`.
- **Delegation** — the inheritance model where lookups are forwarded up the chain rather than properties being copied down.
- **`Object.create(proto)`** — creates an object whose `[[Prototype]]` is set directly to `proto`.
- **Call stack** — the single execution context stack JavaScript's one thread runs on.
- **Microtask queue** — holds `Promise` continuations and `queueMicrotask` callbacks; drained completely before the next macrotask.
- **Macrotask (task) queue** — holds `setTimeout`/`setInterval`/I/O/UI-event callbacks; exactly one is taken per event-loop iteration.
- **Event loop** — the algorithm: run sync code, drain all microtasks, take one macrotask, repeat.
- **Iterator protocol** — an iterable exposes `[Symbol.iterator]()`; an iterator exposes `.next()` returning `{value, done}`.
- **Generator (`function*` / `yield`)** — a function whose execution can pause at `yield` and resume later, preserving its stack frame as private state.
- **Laziness** — computing only what's actually demanded by a downstream consumer, never more.
- **Async generator (`async function*` / `for await…of`)** — a generator whose `.next()` returns a `Promise`, modeling asynchronous streams.
- **Hoisting** — the engine's pre-execution pass that registers every binding name in a scope before running any code.
- **Temporal Dead Zone (TDZ)** — the window between a `let`/`const` binding's hoisting and its initialization, during which access throws.
- **`Proxy` / trap** — an object wrapper whose handler methods (traps) intercept fundamental operations like property get/set.
- **`Reflect`** — the companion API providing the default behavior for each `Proxy` trap, letting a trap augment rather than replace it.
- **`Object.is` (SameValue)** — an equality algorithm where `NaN` equals itself and `+0` does not equal `-0` (opposite of `===` on both counts).
- **Hidden class (shape / map)** — V8's internal descriptor recording an object's property layout, shared by all objects with identically-ordered properties.
- **Shape transition** — the new hidden class created when a property is added to an object after construction.
- **Inline cache (IC)** — per-call-site cache of hidden classes seen, in one of three states: monomorphic (1 shape), polymorphic (2–4), megamorphic (5+, evicted).
- **Ignition / TurboFan** — V8's bytecode interpreter and its optimizing JIT compiler, respectively.
- **Deoptimization** — TurboFan discarding an optimized compilation and falling back to Ignition when an assumed hidden class turns out wrong.
- **Reachability** — an object is alive to the garbage collector only if some strong reference chain reaches it from a root.
- **`WeakMap` / `WeakRef` / `FinalizationRegistry`** — collections/primitives that hold non-preventing (weak) references to objects, enabling automatic cleanup, with `FinalizationRegistry` firing a callback after collection.
- **AST (Abstract Syntax Tree)** — a typed tree representation of parsed source code, following the ESTree node shape.
- **Codemod / visitor pattern** — a script that parses source to an AST, traverses it with type-keyed handler functions, mutates matching nodes, and regenerates source.
- **Runtime-agnostic** — code built only from language primitives and universal web-platform APIs, portable across Node/Bun/Deno/browser.
- **Type-level test (`Expect<Equal<A,B>>`)** — a compile-time-only assertion that two types are identical, erased at compile with zero runtime cost.
- **`performance.now()`** — a sub-millisecond, cross-runtime high-resolution timer, the standard basis for benchmarks.
- **TC39 stages (0–4)** — the standards committee's proposal pipeline from idea (0) to shipped, conformance-tested feature (4).
- **Shim** — a hand-written runtime implementation of a proposed built-in, used before the engine ships it natively.
- **Transform (transpiler plugin)** — an AST-level rewrite that desugars proposed syntax into syntax the current engine already understands.
