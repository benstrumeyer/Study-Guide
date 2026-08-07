# JavaScript — The Language Deeply

JavaScript rewards people who understand what the engine is actually doing. Most "weird behavior" and most misused abstractions trace back to a handful of foundational ideas that are easy to skip when you learn by copying patterns. This is a ten-level climb: from the atom of a value, up through comparison, scope, closures, objects and prototypes, collections, async control flow, generators and modules, error handling and immutability, and finally the memory model that underlies all of it. Each level builds on the one before — by Level 10 you'll be able to reason about *why* JavaScript code behaves the way it does, not just pattern-match "this is how you do X."

**How to use this lesson:** Read it top to bottom, in order — the levels are cumulative. Talk through the "Prove it" prompt at the end of each level out loud before moving on; it's designed for voice back-and-forth, so ask questions, predict outputs before checking them, and have me quiz you.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Know the seven primitive types vs. objects, and the `typeof` map's quirks |
| 2 | Beginner | Predict coercion, truthiness, and every flavor of equality |
| 3 | Novice | Draw the scope chain; reason precisely about hoisting and the TDZ |
| 4 | Novice | Explain closures as retained environments; use them deliberately |
| 5 | Intermediate | Trace the prototype chain and predict `this` under all four binding rules |
| 6 | Intermediate | Choose Array/Object/Map/Set/WeakMap deliberately; implement the iterator protocol |
| 7 | Advanced | Narrate the event loop's microtask/macrotask ordering; compose promises correctly |
| 8 | Advanced | Write generators and async generators; explain ESM vs. CJS structurally |
| 9 | Expert | Design chainable typed error hierarchies; reason about shallow vs. deep immutability |
| 10 | Master | Reason about reachability-based GC, memory leaks, and floating-point reality |

---

## Level 1 — Values, Types, and the `typeof` Map

**Capability:** Name all seven primitives, explain why they aren't objects, and predict `typeof` for anything — including its historical bugs.

**Cluster:** the seven primitives vs. objects; value vs. reference semantics; what `typeof` really returns (`typeof null === 'object'`, `typeof function === 'function'`); literals, wrapper objects, autoboxing.

### Teaching

Every JavaScript value sits on one of two shelves. The **primitives shelf** holds data that sits still: `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint` — exactly seven, no more, ever. Primitives are copied on assignment: two variables holding `42` are completely independent. The **objects shelf** holds containers that live at a heap address: plain objects, arrays, functions, dates, Maps, Sets, everything else. Assigning an object copies the *reference* (the address), not the contents — so `const b = a; b.x = 99` also changes what `a.x` reports, because both point at the same thing. This single distinction — value semantics vs. reference semantics — explains a huge fraction of "why did my object change unexpectedly" bugs, and it explains why `{} === {}` is `false` (two different addresses) while `a === a` is `true` (same address).

`typeof` predates the spec's later cleanups, so it carries two permanent warts. First: `typeof null === 'object'`. In the original engine implementation, values were tagged pointers, and the tag for objects was `000` — which is also what a null pointer looks like, so `null` got misclassified. It was caught almost immediately but can never be fixed without breaking the web. Work around it with `x === null`, never with `typeof`. Second: `typeof function(){} === 'function'` — functions are objects, but `typeof` gives them a special-cased tag as a convenience, since "callable" is such a common thing to check. Everything else non-primitive — arrays, dates, regexes, Maps, Sets, plain objects — all report `"object"` from `typeof`; you cannot distinguish them that way. For that you need `Array.isArray()` (reliable across contexts, unlike `instanceof`), `Object.prototype.toString.call(x)` (the nuclear option — returns strings like `"[object Array]"`, `"[object Null]"`, unambiguous for anything built-in), or `instanceof` (tests whether a constructor's `.prototype` sits in the value's chain — works for custom classes, breaks across iframes/realms).

`NaN` is a genuine `number` — `typeof NaN === 'number'` — it's just a number value that means "this arithmetic had no valid result." `NaN` is the only value in JavaScript not equal to itself (`NaN !== NaN`), so detect it with `Number.isNaN()`, never `===`, and never the legacy global `isNaN()` (which coerces its argument to a number first, so `isNaN("hello")` is `true` — usually not what you want).

**Autoboxing** explains how `"hello".toUpperCase()` works even though string primitives aren't objects: the engine temporarily wraps the primitive in its corresponding wrapper object (`String`, `Number`, `Boolean`), runs the method, then discards the wrapper immediately. You never see this happen. But creating wrapper objects explicitly with `new String("x")` is almost always a mistake — `typeof new String("x")` is `"object"`, not `"string"`, and `new String("x") === "x"` is `false`. Worse, `new Boolean(false)` is a truthy object, since all objects are truthy regardless of what they wrap — `if (new Boolean(false))` runs the branch. Use `String()`, `Number()`, `Boolean()` *without* `new` for explicit primitive coercion.

**Prove it:** Build `classifyValue(x)` — check `x === null` first (before `typeof`, since `typeof null` lies), then branch on `typeof`, then for `"object"` results drill down with `Array.isArray`, `instanceof Date/RegExp/Map/Set`, falling back to `"object"`. Pair it with a one-page `typeof` cheat sheet annotating every gotcha (null, NaN, arrays, functions, wrapper objects, undeclared names).

---

## Level 2 — Coercion, Truthiness, and Equality

**Capability:** Predict every falsy/truthy value without trial and error; trace `==` through the spec's actual coercion algorithm; know exactly how `Object.is` diverges from `===`.

**Cluster:** implicit/explicit coercion (`ToNumber`, `ToString`, `ToPrimitive`, `ToBoolean`); the falsy set; `==` vs `===` and the abstract equality algorithm; `Object.is`; `+`'s dual personality; `??` vs `||`.

### Teaching

JavaScript's `==` operator is not "loose" in some vague sense — it runs a short, deterministic, fully-specified algorithm. Internalize the small set of conversions and you can *derive* any surprising comparison instead of memorizing it.

**ToBoolean** is a whitelist, not a computation: exactly eight falsy values — `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN` — and everything else, including `"0"`, `[]`, and `{}`, is truthy. It never routes through ToNumber — `Boolean("0")` is `true` even though `Number("0")` is `0`; it's an independent lookup.

> **Common misconception:** "Empty things are falsy." No — `[]` and `{}` are truthy (all objects are). Only the eight whitelisted values are falsy.

**ToNumber**: `true`→`1`, `false`→`0`, `null`→`0`, `undefined`→`NaN`, strings are parsed after trimming whitespace (`""`→`0`, `"hello"`→`NaN`), objects go through `ToPrimitive` first.

**ToPrimitive**: converts an object to a primitive by checking `Symbol.toPrimitive` first, then falling back to `valueOf()` then `toString()` (or the reverse for a `"string"` hint). Plain objects produce `"[object Object]"`; arrays join their elements with commas (`[1,2]` → `"1,2"`, `[]` → `""`).

**The Abstract Equality Comparison** (`==`), simplified: if the types match, defer to `===`. If one side is `null`/`undefined` and the other is the other of the pair, they're `true` — this is the *only* thing `null` equals besides itself. If number vs. string, convert the string to a number and retry. If a boolean is involved, convert it to a number and retry. If an object meets a primitive, run `ToPrimitive` on the object and retry. Otherwise, `false`. Each retry converts something closer to a primitive, so it always terminates.

```mermaid
flowchart TD
    A["a == b"] --> B{Same type?}
    B -- yes --> C["defer to ==="]
    B -- no --> D{"null vs undefined pair?"}
    D -- yes --> E[true]
    D -- no --> F{Boolean involved?}
    F -- yes --> G["boolean → number, retry"]
    F -- no --> H{Number vs string?}
    H -- yes --> I["string → number, retry"]
    H -- no --> J{Object vs primitive?}
    J -- yes --> K["ToPrimitive(object), retry"]
    J -- no --> L[false]
```

**Every `==` comparison is just this loop: convert one side closer to a primitive number and retry until types match.**

Trace `[] == ![]`: `![]` first — `[]` isn't falsy, so `![]` is `false`. Now `[] == false`. Boolean converts: `[] == 0`. Object converts via ToPrimitive: `"" == 0`. String converts: `0 == 0` → `true`. Every "wtf" comparison unfolds exactly this mechanically.

**Strict equality** (`===`) never coerces: different types are always unequal, with two spec-mandated quirks — `NaN === NaN` is `false` (matching IEEE 754), and `-0 === +0` is `true` (strict equality can't tell signed zeros apart). **`Object.is(a, b)`** patches exactly those two cases: `Object.is(NaN, NaN)` is `true`, `Object.is(-0, +0)` is `false`. Reach for it when you need to distinguish `NaN`-identity or zero-sign; `Map`/`Set` internally use a close cousin called SameValueZero (like `Object.is` but treating `-0` and `+0` as equal).

The `+` operator has a split personality that `-`, `*`, `/` do not: it calls `ToPrimitive` on both sides, and if *either* result is a string, it concatenates; otherwise it adds numerically. That's why `1 + "2"` is `"12"` but `1 - "2"` is `-1` — subtraction has no string mode, so both operands get forced through `ToNumber`.

**`??` vs `||`**: `a || b` returns `b` whenever `a` is *falsy* — which silently swallows `0`, `""`, and `false` as "missing." `a ?? b` returns `b` only when `a` is `null` or `undefined`, preserving legitimate falsy values. `setVolume(0)` with `level || 50` incorrectly resets volume to 50; `level ?? 50` correctly keeps it at 0. Default to `??` whenever a default might collide with a legitimate falsy value.

**Prove it:** Build an annotated equality table for a dozen classics (`[] == ![]`, `'' == 0`, `null == undefined`, `NaN === NaN`, `false == "0"`, `[0] == 0`, `{} == "[object Object]"`, etc.), writing out the coercion chain for each. Then state the one rule for when `==` is safe: comparing against `null`/`undefined` deliberately (`x == null` catches both at once), or when both sides are already the same type (so `==` degrades to `===` immediately).

---

## Level 3 — Scope, Hoisting, and the Temporal Dead Zone

**Capability:** Draw the scope chain for any nested function; know precisely what `var` vs. `let`/`const` do differently during hoisting.

**Cluster:** lexical scoping; function vs. block scope; `var`/`let`/`const` hoisting differences; the TDZ; function declarations vs. expressions; the global object and accidental globals; shadowing and scope-chain lookup.

### Teaching

Before a single statement executes, the engine makes a **creation-phase** pass over every scope, registering every name it will need. Function declarations are hoisted *completely* — name and body both — so you can call one before its source line. `var` is hoisted and initialized to `undefined` immediately; the name exists from the top of the enclosing function, but its assigned value isn't filled in until the assignment line runs. `let` and `const` are also hoisted, but placed in the **Temporal Dead Zone (TDZ)**: the binding exists in memory, yet any read or write before its declaration line throws a `ReferenceError`. Only after execution reaches the declaration does the TDZ lift.

> **Common misconception:** "`let`/`const` aren't hoisted." They are — the binding is registered during the creation phase like everything else. The difference is initialization: `var` starts as `undefined`; `let`/`const` start uninitialized (TDZ) and throw on access until their declaration line runs.

This matters concretely for shadowing: if an inner scope redeclares a name with `const` that also exists in an outer scope, accessing that name *anywhere in the inner scope, even before the inner declaration line*, throws — because the inner TDZ covers the entire inner scope, not just the lines after the declaration. The inner binding shadows the outer one for the whole block, TDZ and all.

**Scope is lexical**: a name's visibility is fixed by where it's written in source, not by how or when the code is called. When the engine can't find a name in the current scope, it walks the **scope chain** outward — current scope, then enclosing, then its enclosing, up to global — and throws `ReferenceError` (strict mode) if nothing matches anywhere.

`var` is function-scoped (or global-scoped): it ignores block boundaries entirely, so a `var` declared inside an `if` or `for` leaks out to the whole enclosing function. `let`/`const` are block-scoped: they exist only inside the `{}` that directly contains them. This difference produces the single most famous JavaScript bug: `for (var i = 0; i < 3; i++) { setTimeout(() => console.log(i), 0) }` logs `3, 3, 3` — there is exactly **one** `i` binding shared by all three callbacks, and by the time any of them runs the loop has already finished. Swap `var` for `let` and it logs `0, 1, 2`, because `let` creates a **fresh binding per loop iteration** — each callback closes over a genuinely distinct `i`.

Function *declarations* (`function foo(){}`) are fully hoisted; function *expressions* (`const foo = function(){}` or arrows) follow the hoisting rules of whatever keyword holds them — calling one before its assignment gives `undefined` (for `var`, producing a confusing `TypeError: foo is not a function`) or a TDZ `ReferenceError` (for `let`/`const`). Note also: **class declarations are not fully hoisted** like function declarations — they behave like `let`/`const`, sitting in the TDZ, which surprises people who expect classes to act like functions.

Assigning to an undeclared name in non-strict ("sloppy") mode silently creates a property on the global object (`window` in browsers, `global` in Node) — an **accidental global**, a classic source of state leaking across a codebase. Strict mode (automatic in ES modules and classes) turns this into a thrown error instead.

**Prove it:** Write a quiz of snippets that each log a value, predicting for each whether the output is a concrete value, `undefined`, or `ReferenceError` — reasoning from the creation phase and TDZ before running anything. Then take a `var`-riddled loop bug and convert it to a correct `let` version.

---

## Level 4 — Closures and Captured State

**Capability:** Explain a closure as a function bundled with its retained lexical environment; use closures deliberately for private, mutable state.

**Cluster:** what a closure is; capturing variables by reference, not value; the module/IIFE pattern for privacy; factory functions and partial application; closures over loop variables; memory implications of long-lived closures.

### Teaching

Picture a backpack. When a function is *created* (not called — created), the engine attaches an internal `[[Environment]]` slot pointing at the lexical environment active at that moment — every variable it can see, all the way up the scope chain. When that function later travels elsewhere (gets returned, stored, passed as a callback), it carries that backpack with it. This is a **closure**, and every function in JavaScript has one; it's not an opt-in feature.

> **Common misconception:** Closures capture *values* frozen at creation time. They don't — the backpack holds **live references to storage slots**, not copies. If the slot's value changes after the closure was created, the closure sees the new value the next time it reads it; it's reading the actual slot, not a photograph.

```js
function makeMutable() {
  let value = 0;
  return { increment() { value += 1; }, read() { return value; } };
}
const m = makeMutable();
m.increment(); m.increment();
m.read(); // 2 — increment and read share the same retained `value` slot
```

Both methods were created inside the same call to `makeMutable`, so they share one `[[Environment]]`. This is exactly how closures create private, mutable state — and it's why each *separate call* to a factory function produces an *independent* closure: `makeCounter(10)` and `makeCounter()` don't share state because each invocation creates its own fresh lexical environment.

When the outer function's call-stack frame exits, you might expect its local variables to be garbage-collected — they aren't, because the returned closure's `[[Environment]]` slot still points at that environment, so the GC sees it as reachable. This is the mechanism, not a bug, but it's also the primary source of unintentional memory retention: a closure stored in a long-lived cache, an event listener registry, or a module-level array keeps its *entire* enclosing environment alive for as long as it's reachable — even variables it never actually uses, if they're in the same scope. The fix is deliberate: extract only what you need into a local variable *before* creating the closure, so the closure captures the small thing, not the large enclosing object.

The **IIFE (Immediately Invoked Function Expression)** and module pattern use closures on purpose for encapsulation: wrap private state in `(function(){ ... })()`, expose only a returned object of methods, and everything else becomes unreachable from outside — because only the returned closures can reach into that hidden environment. ES modules achieve the same isolation at the file level without the boilerplate, but the underlying mechanism is identical.

**Factory functions** are functions whose purpose is to produce other functions/objects carrying closure-captured configuration — `makeCounter` is one. **Partial application** is the closely related pattern of pre-filling some arguments via a closure and deferring the rest: `partial(multiply, 2)` returns a function that closes over `fn` and the preset `2`, giving you `double`.

The classic **closures-over-loop-variables** bug is the `var`-loop problem from Level 3 restated as a closure phenomenon: with `var`, there's one shared slot, so every closure created in the loop reads the same final value. With `let`, each iteration gets its own binding, so each closure reads its own value. The pre-ES6 fix was an IIFE that captured the current value as a parameter, freezing it per iteration — same effect, different mechanism.

**Prove it:** Implement three utilities purely with closures — a `makeCounter(start, step)` factory returning independent counter objects, a `once(fn)` wrapper that calls `fn` at most once and caches the result (and can null out `fn` afterward to release the reference), and a `memoize(fn)` using a `Map` cache (preferred over a plain object because it accepts any key type and has no inherited-property collision risk). For each, explain exactly what variables the retained environment holds and why it stays alive.

---

## Level 5 — Objects, the Prototype Chain, and `this`-Binding

**Capability:** Read/write property descriptors; trace prototype delegation manually; predict `this` for any call site using the four binding rules.

**Cluster:** property descriptors (`value`, `writable`, `enumerable`, `configurable`); getters/setters; the prototype chain and delegation; `__proto__` vs. `Object.getPrototypeOf` vs. `.prototype`; `Object.create`; the four `this`-binding rules; arrow functions opting out via lexical `this`; `class` as sugar over prototypes.

### Teaching

Every property you write is really a **property descriptor**: a record with `value` and `writable` (data properties), or `get`/`set` (accessor properties), plus `enumerable` (does it show in `for...in`/`Object.keys`?) and `configurable` (can the descriptor be changed or deleted?) shared by both. Assigning literally (`obj.x = 42`) defaults all four flags to permissive; `Object.defineProperty` lets you lock any of them down explicitly, and defaults to non-enumerable when used this way — which is exactly why built-in array methods don't clutter `for...in`. Getters/setters look like plain property access to callers but run code on every read/write — the mechanism behind reactive frameworks.

Every object carries an internal `[[Prototype]]` slot — a hidden link the engine follows whenever a property lookup fails on the object itself. Read it with `Object.getPrototypeOf(obj)` (spec-correct); `obj.__proto__` still works but is legacy. `Object.create(proto)` builds this chain directly: it creates a new object whose `[[Prototype]]` is `proto`, so property lookups that miss on the new object *delegate* upward. Property lookup is precisely: check own properties, if missing follow `[[Prototype]]` and repeat, terminate at `null` returning `undefined`.

Before `class` existed, the pattern was a constructor function plus its `.prototype` object — and the naming is genuinely confusing: `Dog.prototype` is **not** "the prototype of `Dog`" (that's `Function.prototype`, since `Dog` itself is a function object) — it **is** the object that becomes `[[Prototype]]` of every instance made with `new Dog()`. The `new` keyword does four things: creates a fresh empty object, sets its `[[Prototype]]` to `Constructor.prototype`, calls the constructor with `this` bound to that new object, and returns it (unless the constructor explicitly returns a different object). `class` syntax desugars into exactly this pattern — no new runtime mechanism, just nicer syntax plus guardrails (always strict, cannot be called without `new`, `super` wiring handled for you). `extends` wires up *two* parallel chains: `Dog.prototype`'s `[[Prototype]]` becomes `Animal.prototype` (for instance methods), and `Dog`'s own `[[Prototype]]` becomes `Animal` (so static methods are inherited too).

`this` inside a regular function is resolved fresh at **call time**, by exactly one of four rules, in priority order:

1. **`new` binding** (highest) — calling with `new` makes `this` the freshly created object.
2. **Explicit binding** — `.call(ctx, ...)`, `.apply(ctx, [...])`, or `.bind(ctx)` (which returns a *new* permanently-bound function) override everything below.
3. **Implicit binding** — calling as a method (`obj.fn()`) makes `this` the object left of the dot. This is lost the instant you detach the function (`const fn = obj.fn; fn()` — `this` is `undefined`/global, not `obj`).
4. **Default binding** (lowest) — no other rule applies: `globalThis` in sloppy mode, `undefined` in strict mode (which includes all class bodies, always).

```mermaid
flowchart TD
    A[What is this?] --> B{Arrow function?}
    B -- yes --> C["Lexical: this of enclosing scope at definition"]
    B -- no --> D{"Called with new?"}
    D -- yes --> E[The freshly created object]
    D -- no --> F{"call / apply / bind?"}
    F -- yes --> G[The explicitly passed ctx]
    F -- no --> H{"Called as obj.fn()?"}
    H -- yes --> I[The object left of the dot]
    H -- no --> J["Default: undefined (strict) / globalThis (sloppy)"]
```

**To resolve `this`, check arrow-ness first, then walk the four rules in priority order at the call site.**

**Arrow functions opt out entirely.** They have no `this` of their own; a `this` reference inside an arrow looks up the enclosing *lexical* scope at the time the arrow was *defined* — exactly like closures capture variables. This is why arrows are the right tool for callbacks inside a method (they inherit the instance's `this`) and the wrong tool for methods placed directly on a prototype (there, "enclosing lexical scope at definition time" is *not* the instance — it's whatever scope surrounded the class body itself). Arrow functions cannot be constructors (`new` on one throws) and ignore `call`/`apply`/`bind` attempts to override their `this`.

**Prove it:** Recreate a small class hierarchy two ways — with `class`, and with raw prototypes plus `Object.create` and a factory function — proving behavioral identity. Then write a `describe()` function and call it four ways (bare call, as a method, via `.call`, via `new`), predicting `this` before each call.

---

## Level 6 — Core Collections and Iteration Protocols

**Capability:** Choose Array/Object/Map/Set/WeakMap/WeakSet deliberately based on their real tradeoffs; implement the iterable/iterator protocol by hand.

**Cluster:** Array as specialized object, mutating vs. non-mutating methods; Object as string/symbol-keyed map and its enumeration pitfalls; Map/Set with arbitrary keys and insertion order; WeakMap/WeakSet; the iterable/iterator protocols (`Symbol.iterator`); `for...of` vs `for...in` vs `forEach`; spread/destructuring as iterable consumers.

### Teaching

An array is not a contiguous memory block the way a C array is — it's an object whose keys happen to be non-negative integers (`"0"`, `"1"`, `"2"`, ...) with a `length` property the engine keeps in sync automatically. `typeof [] === "object"` and `Object.keys([10,20,30])` gives `["0","1","2"]` — proof of the underlying model, even though engines optimize dense arrays aggressively. Array methods split into two families you must keep straight: **mutating** (`push`/`pop`/`shift`/`unshift`/`splice`/`sort`/`reverse`/`fill` — changes the array in place) and **non-mutating** (`map`/`filter`/`reduce`/`slice`/`find`/`some`/`every`/`flat`/`concat` — returns a new value, leaves the original untouched). Default to non-mutating forms, especially on shared state. A perennial trap: `sort()` with no comparator sorts lexicographically, so `[10, 9, 2, 100].sort()` gives `[10, 100, 2, 9]` — always pass `(a,b) => a - b` for numeric sorts.

A plain `{}` is fine when keys are known strings/symbols ahead of time and you don't need guaranteed iteration order semantics, a reliable `.size`, or non-string keys. Its enumeration pitfall: `for...in` walks the **entire prototype chain**, not just own properties — which is why you should almost never use `for...in` on arrays (it'll pick up any custom properties you attached, plus indices as strings) and should prefer `Object.keys/values/entries` for objects generally.

**Map** fixes what Object can't: any value can be a key (objects, functions, numbers), insertion order is guaranteed for iteration, `.size` is O(1), and there's no prototype-pollution risk (`toString`, `constructor` aren't pre-existing "keys" the way they implicitly are on `{}`). Map is natively iterable — `for...of` over a Map yields `[key, value]` pairs in insertion order.

**Set** stores unique values in insertion order, using the SameValueZero equality algorithm (like `===` except `NaN` equals itself for Set purposes — so `new Set([NaN, NaN])` has size 1). It has no indexed access; convert to an array if you need positional access. Deduplicating an array is the classic one-liner: `[...new Set(arr)]`.

**WeakMap/WeakSet** hold their keys (WeakMap) or members (WeakSet) *weakly*: if nothing else references the key object, the garbage collector can reclaim it, and the entry silently vanishes — no manual cleanup required. This is exactly the mechanism you want for a cache keyed by DOM nodes: a regular `Map` would keep every node alive forever (a real memory leak) even after it's removed from the page; a `WeakMap` lets the node (and its cache entry) get collected the moment nothing else needs it. The tradeoff: WeakMap/WeakSet are not iterable and have no `.size` — because enumerating them would expose non-deterministic GC timing to your code. Keys must be objects (or non-registered symbols) — `wm.set("hello", 42)` throws.

The **iterable protocol**: an object is iterable if it has a `[Symbol.iterator]()` method returning an **iterator** — an object with a `.next()` method returning `{ value, done }`. When `done` is `true`, iteration ends. `for...of`, spread (`[...x]`), destructuring (`const [a,b] = x`), `Array.from(x)`, `Promise.all(x)`, and `yield*` all consume this same protocol — meaning anything you make iterable by implementing `[Symbol.iterator]` automatically works with all of them. Contrast the three loop forms: `for...of` consumes any iterable and yields *values*; `for...in` enumerates *enumerable string keys* walking the whole prototype chain (rarely what you want, and dangerous on arrays); `forEach` is a callback-style array/array-like iteration with no early-exit (`break` doesn't work — you'd need to throw).

A subtlety worth internalizing: the object returned by `[Symbol.iterator]()` should generally be a *fresh* iterator each time, separate from the iterable itself. If an iterable returns `this` as its own iterator (a combined iterable-iterator, which generators actually do), it becomes single-use — exhausted after one full traversal, with no way to restart without creating a new instance.

**Prove it:** Implement `[Symbol.iterator]` on a plain object (e.g., a paginated result set that flattens pages) so it works correctly with `for...of`, spread, and destructuring — verify each consumer independently. Then write a five-scenario decision guide: WeakMap for a DOM-node-keyed cache, Map for an insertion-ordered lookup table, Set for deduplication, plain Object for a fixed-key config bag, WeakSet for tracking visited objects during a deep clone without leaking memory.

---

## Level 7 — The Event Loop and Async Control Flow

**Capability:** Narrate exactly what happens when async code completes; correctly order interleaved sync/microtask/macrotask output; compose promises correctly.

**Cluster:** single-threaded call stack; the event loop's macrotask and microtask queues; why microtasks drain fully before the next macrotask; callbacks/callback hell; promises as state machines; `async`/`await` as sugar; `Promise.all`/`allSettled`/`race`/`any`; floating promises, `await` in a loop, swallowed rejections.

### Teaching

JavaScript has one **call stack**: one function executes at a time, run to completion — no other JS code interrupts it mid-execution. Async operations (timers, network, disk) are handled outside that single thread, and their completion callbacks get *queued* rather than run immediately. There are two queues with different priority. The **microtask queue** holds Promise reaction callbacks (`.then`/`.catch`/`.finally`), `async`/`await` resumptions, and `queueMicrotask` callbacks. The **macrotask queue** holds `setTimeout`/`setInterval` callbacks, I/O callbacks, and UI events.

One iteration of the **event loop**: pick exactly one macrotask, run it to completion (stack empties), then drain the **entire** microtask queue — including any new microtasks spawned while draining others — before picking the next macrotask. This asymmetry is the whole model: microtasks always fully exhaust before the next macrotask is even considered, no matter how many new ones get scheduled mid-drain. That's why a chain of resolved `.then` callbacks always runs before a `setTimeout(fn, 0)` callback scheduled at the same moment.

```mermaid
flowchart TD
    A[Pick ONE macrotask] --> B[Run it to completion — stack empties]
    B --> C{Microtask queue empty?}
    C -- no --> D[Run next microtask]
    D --> C
    C -- yes --> E[Render / housekeeping]
    E --> A
```

**One macrotask per loop turn, then the microtask queue drains completely — including microtasks spawned mid-drain — before the next macrotask runs.**

> **Common misconception:** `setTimeout(fn, 0)` means "run immediately." It actually means "run after the current task and every pending microtask, at the very next opportunity."

A **Promise** is a state machine with exactly three states: pending, fulfilled, rejected. Transitions are one-way and permanent — once settled, a promise's outcome never changes, which is precisely what makes `.then` chaining predictable. Even calling `.then` on an *already-resolved* promise still defers the callback to the microtask queue rather than running it inline — synchronous code registered after `.then()` always logs before the `.then` callback fires.

`async`/`await` is syntactic sugar over exactly this promise machinery: an `async function` always returns a Promise (even if it never awaits anything internally — calling it and forgetting to `await`/handle the result is a classic bug, since you get a `Promise` object, not the resolved value). `await expr` suspends the function, and the *resumption* after `await` is scheduled as a microtask once `expr` settles — meaning every `await` is a potential yield point where other microtasks (and, once the microtask queue drains, macrotasks) can run.

Concurrent composition — four static methods, each with a distinct contract: `Promise.all(arr)` resolves with all results once every input fulfills, but rejects immediately the moment *any one* rejects (fail-fast — the other in-flight promises keep running in the background, their results discarded); `Promise.allSettled(arr)` waits for every input to settle regardless of outcome and returns an array of `{status, value|reason}` objects — the right choice when partial failure is acceptable; `Promise.race(arr)` settles as soon as the *first* input settles, whichever way; `Promise.any(arr)` fulfills as soon as any input fulfills, rejecting only if *all* reject (with an `AggregateError`).

Serial `await` inside a loop over independent operations is a real, measurable performance bug: `for (const id of ids) { const r = await fetch(id); }` waits for each fetch before starting the next, when they could all run at once. The fix is `Promise.all(ids.map(id => fetch(id)))` — launch everything simultaneously, then await the aggregate.

**Prove it:** Given a snippet mixing synchronous `console.log`, a `setTimeout(fn, 0)`, and a resolved-promise `.then` chain, write down the predicted output *before* running it, justifying every line by which queue it came from and when that queue gets drained. Then take a serial chain of independent `await`s and refactor it into a correct `Promise.all` version, with a second variant using `Promise.allSettled` for partial-failure tolerance.

---

## Level 8 — Generators, Lazy Iteration, and the Module Systems

**Capability:** Write generators and async generators for lazy/infinite sequences; articulate the structural differences between ESM and CommonJS.

**Cluster:** generator functions and `yield`; lazy/infinite sequences; two-way communication via `generator.next(value)`; async generators and `for await...of`; ESM (static, live bindings, top-level `await`) vs. CommonJS (`require`, dynamic, value copies); named vs. default exports; dynamic `import()`; module resolution and the dual-package hazard.

### Teaching

A **generator function** (`function* foo(){}`) does *not* run its body when called — it returns a **generator object** implementing both the iterator protocol (`.next()`) and the iterable protocol (`[Symbol.iterator]()`). The body only starts executing on the first `.next()` call, and each `yield` pauses execution there, preserving all local state, until the next `.next()` call resumes it. This is lazy evaluation made concrete: an infinite `function* naturals() { let n=0; while(true) yield n++; }` never actually computes ahead of demand — walk away after taking 5 values and the rest are simply never generated.

**Two-way communication** is the less-obvious half of the mechanism: the value you pass to `.next(value)` becomes the *result* of the `yield` expression currently paused inside the body. The off-by-one to remember: the value passed to the very *first* `.next()` call is always discarded, because the body hasn't reached any `yield` expression yet to receive it — it only starts running from the top on that first call. Only the second and later `.next(value)` calls actually deliver a value inward. `yield*` delegates to another iterable, forwarding each of its values individually — equivalent to a `for...of` loop that yields each element, and it works for delegating to another generator too.

**Async generators** (`async function*`) combine both: every `yield` effectively produces a Promise, and `for await...of` unwraps each one in turn — calling `.next()`, awaiting the resulting promise, checking `done`, and looping. This is the natural shape for paginating an async data source: the caller sees one batch of items at a time, without knowing there's a fetch happening underneath. If the consuming loop `break`s early, the generator's `.return()` is called automatically, letting a `try/finally` inside the generator body clean up — the same cleanup guarantee as synchronous generators.

**ESM vs. CommonJS** is a structural, not stylistic, difference. ESM's `import`/`export` declarations must appear at the top level (never inside an `if` or function), so the engine can read the entire dependency graph *before executing any code* — enabling tree-shaking and correct handling of circular dependencies. ESM exports are **live bindings**: if the exporting module later mutates its exported variable, every importer sees the new value immediately, because they're not holding a copy — they're holding a read-only reference to the same storage slot. ESM also supports **top-level `await`**: an `await` outside any function at a module's top level, which makes any module importing it wait for it to resolve before running — powerful, but dangerous if you `await` something slow at load time, since it stalls the entire dependent import graph.

CommonJS's `require()` is an ordinary, synchronous function call — you can call it inside an `if`, a loop, or with a dynamically computed path, none of which static ESM `import` permits. Critically, `require()` returns a **value snapshot** taken at call time, not a live binding: if a CJS module later increments its exported `count`, an importer that already destructured `{ count } = require(...)` still holds the old value — you'd need to re-read the property from the module object, or export a getter function, to observe the change. `exports` is initially just an alias for `module.exports`; reassigning `exports = {...}` breaks that alias (so `module.exports` stays whatever it originally was), while `module.exports = {...}` correctly replaces the whole export — prefer the latter for clarity.

**Dynamic `import()`** — the function form — is the one way to load a module conditionally or lazily at runtime, in either ESM or CJS files; it returns a Promise resolving to the module namespace object.

The **dual-package hazard**: if a library ships both an ESM entry and a CJS entry, a consumer app can end up loading *both* — one via `import`, one via `require()` — which cache separately, producing two independent instances of any singleton, event emitter, or registry the library exports, with no relationship between them and no warning emitted. The mitigations are shipping ESM-only where possible, or a thin CJS wrapper that re-exports the ESM build via `import()` so only one instance ever exists. The precise resolution rules live in a package's `package.json` `"exports"` field — verify current Node.js/bundler docs, since these details evolve.

**Prove it:** Write an infinite lazy generator plus a `take(n)` consumer, and an async generator that paginates a source consumed by `for await...of`. Then author the same small utility once as ESM, once as CJS, and list the concrete behavioral differences you observe (static vs. dynamic resolution, live bindings vs. value copies, top-level await legality, circular-dependency behavior, extension/`"type"`-field rules).

---

## Level 9 — Errors, Immutability, and Defensive Robustness

**Capability:** Design typed, chainable error hierarchies; draw a firm line between `const` (binding immutability) and `Object.freeze` (shallow value immutability); write functions that fail loudly.

**Cluster:** `Error` and custom subclasses with `cause`; `throw`/`try`/`catch`/`finally`; sync vs. async error propagation; unhandled-rejection signals; fail-fast vs. recover; `Object.freeze` and `const`; structural sharing for cheap immutable updates.

### Teaching

`throw new Error("msg")` captures a stack trace onto `.stack` and stores your message. Always throw `Error` instances (or subclasses), never bare strings or objects — only `Error` instances carry a stack trace, and throwing a string loses that diagnostic information permanently. Subclassing `Error` is how you build a typed error taxonomy: `class ValidationError extends Error { constructor(msg, opts) { super(msg, opts); this.name = "ValidationError"; } }`. Two details are easy to skip and both matter: you must **explicitly assign `this.name`** — the inherited `Error.prototype.name` is `"Error"`, so without the override, `instanceof` checks work but `.name` lies about what kind of error this is. And the second argument to `Error`'s constructor, `{ cause: originalError }` (ES2022), is the mechanism for **causal chaining**: wrap a low-level failure in a domain-level error without losing the original — the caller catches the high-level `ValidationError` and can still inspect `.cause` to find the original `SyntaxError` with its own stack trace intact.

`try/catch/finally` behaves as expected with one sharp edge: `finally` **always** runs, even if `try` or `catch` returned a value — and if `finally` itself returns a value, that value *silently replaces* whatever `try`/`catch` was about to return. This is almost never what you want; use `finally` exclusively for side-effecting cleanup (closing handles, releasing locks), never to produce a return value. A `catch` block that can't meaningfully handle what it caught should re-throw — that's not an anti-pattern, it's correct behavior when a handler doesn't own that error type.

The sync/async boundary changes how errors travel. Synchronous throws unwind the call stack looking for a `catch`. Inside an `async function`, a thrown error instead becomes a **rejected promise** — errors in async code travel as rejected promises, not as raised exceptions — and `await` is what reverses this, re-throwing the rejection reason back into synchronous-looking `try/catch` control flow. An **unhandled rejection** — a promise that rejects with no `.catch` and no enclosing `await`/`try` — is a distinct, environment-specific signal: `process.on('unhandledRejection', ...)` in Node (which, in current Node versions, terminates the process by default), `window.addEventListener('unhandledrejection', ...)` in browsers. Treat a missing rejection handler as seriously as a missing catch block.

The **result pattern** — returning `{ ok: true, value }` or `{ ok: false, error }` instead of throwing — normalizes both synchronous throws and async rejections (and even non-`Error` throws, like a bare string) into one consistent shape a caller can pattern-match on, rather than wrapping every call site in `try/catch`.

**Fail-fast vs. recover** is a deliberate design choice, not an accident: a function that receives invalid input should throw *immediately*, rather than propagating `null`/garbage several calls deeper where it produces a confusing failure far from its root cause. Recovery — catching a known failure and substituting a fallback — is legitimate, but the discipline is deciding *where*: recover at the boundary of a feature or user action, and let deep utility functions fail-fast, so the feature boundary is the one place deciding whether to retry, fall back, or surface the error to the user.

> **Common misconception:** `const` makes a value immutable. **`const` locks a binding, not a value** — `const user = {name:"Alice"}; user.name = "Bob"` is completely legal. You cannot *reassign* `user` to a different object, but you can freely mutate the one it points to.

`Object.freeze(obj)` is the actual value-level lock: it makes an object non-extensible and marks its own properties non-writable/non-configurable — assignments silently fail (sloppy mode) or throw `TypeError` (strict mode). But `Object.freeze` is **shallow**: freezing `{ server: {...}, timeout: 5000 }` locks `timeout` but leaves `server` — a separate, unfrozen object — fully mutable; `config.server.host = "evil"` succeeds even on a "frozen" config. True deep immutability requires recursively freezing every nested object, or better, adopting **structural sharing**: produce a brand-new frozen object on every update by spreading the unchanged parts and overriding only what changed (`Object.freeze({...config, server: Object.freeze({...config.server, port: newPort})})`), leaving the original completely untouched and letting unmodified sub-trees be shared by reference rather than copied. `structuredClone()` is a built-in deep-clone for most serializable values (not functions, not prototype chains) — useful for handing off a mutable working copy that you re-freeze once you get it back.

**Prove it:** Design a small typed-error hierarchy (`AppError` → `ValidationError`/`NetworkError`) chaining origins with `cause`; write a `safeCall` wrapper that converts both thrown and rejected failures into a consistent `{ok, value|error}` result, normalizing non-`Error` throws too; and produce a freeze-vs-`const` demo proving `Object.freeze`'s shallowness plus a safe immutable nested-update function.

---

## Level 10 — Memory, Garbage Collection, and the Runtime Model

**Capability:** Reason about object lifetime through reachability; identify classic leak patterns; understand IEEE 754 floating-point reality and when to reach for `BigInt`.

**Cluster:** how values live in memory; reachability-based GC and mark-and-sweep/generational collection at a conceptual level; classic leak sources and how `WeakMap`/`WeakSet`/`WeakRef`/`FinalizationRegistry` mitigate them; IEEE 754 floating-point reality (`0.1+0.2`, safe-integer limits, `BigInt`); synthesizing every prior level.

### Teaching

The engine manages two memory regions. The **call stack** holds one frame per active function call — fast, bounded, automatically reclaimed the instant a function returns (runaway recursion exhausting it is a stack overflow). The **heap** holds everything that can outlive a single call: objects, arrays, closures, function objects — larger, slower to allocate from, and actively managed by the garbage collector. Primitives are value types living directly in a frame; objects are reference types — a variable on the stack holds a pointer into the heap, and two variables pointing at the same object are, concretely, two pointers to the same heap address (which is the real substrate under Level 1's "reference semantics").

Modern engines collect memory via **mark-and-sweep**: starting from a set of **GC roots** (the global object, the current call stack, active closures, running workers), the collector traverses every reference it can follow and marks each reachable object; anything unmarked afterward gets swept. **An object is alive if and only if some chain of references connects a GC root to it — nothing else matters.** Break every chain and it becomes eligible for collection, regardless of how large, expensive, or recently used it was. **Generational GC** is the practical optimization layered on top: most objects die young (the "generational hypothesis"), so the heap splits into a frequently-collected young generation (nursery) and a less-frequently-collected old generation for survivors — V8 implements this as Scavenger (young) plus incremental Mark-Compact (old); exact algorithm details shift across engine versions, so verify current engine docs rather than trusting fixed numbers.

The classic leak sources are all the same idea wearing different clothes — **an unintended reference chain kept a road open to the city center**: (1) a closure that captures a large object it doesn't actually need (capture only the derived summary, not the whole dataset); (2) a `setInterval`/recurring timer never cleared, which keeps its callback — and everything that callback closes over — alive indefinitely (store the timer ID, expose a `destroy()` that calls `clearInterval`); (3) an event listener registered on a long-lived target (`window`, a global bus) and never removed when its subscriber goes away (store the bound handler, `removeEventListener` on teardown); (4) a detached DOM node — removed from the document but still referenced by a JS variable, keeping the whole subtree reachable and visible as such in heap-snapshot diffs; (5) an unbounded cache — a `Map` or array that grows forever with no eviction policy, each entry a live reference holding its value in memory.

`WeakMap`/`WeakSet`/`WeakRef`/`FinalizationRegistry` exist specifically to hold references that **do not count toward reachability**. `WeakMap` holds keys weakly — object-only keys, non-iterable by design (enumerating would expose non-deterministic GC timing) — ideal for attaching data to objects you don't own, or caches keyed by lifetime-matching objects (DOM nodes). `WeakSet` is the same idea for membership-only tracking. `WeakRef` lets you hold a reference that doesn't prevent collection; `.deref()` returns the object if still alive, or `undefined` if collected — always guard against the `undefined` case, never assume a `WeakRef` target survives. `FinalizationRegistry` lets you register a cleanup callback that fires *after* an object is collected — but the spec explicitly warns this timing is non-deterministic and may never fire in short programs; use it only as an opportunistic safety net for external-resource cleanup, never as your primary lifecycle mechanism (keep explicit `destroy()`/`close()` methods as the real mechanism).

JavaScript's `Number` is a 64-bit IEEE 754 double: 1 sign bit, 11 exponent bits, 52 explicit fraction bits (53 bits of precision counting the implicit leading bit). Any integer up to `Number.MAX_SAFE_INTEGER` (2^53 − 1) is exactly representable; beyond that, consecutive integers can become literally indistinguishable (`MAX_SAFE_INTEGER + 1 === MAX_SAFE_INTEGER + 2` is `true`). Most decimal fractions have no exact binary representation — `0.1` in binary is a repeating fraction, the same way `1/3` repeats in decimal — so `0.1 + 0.2 !== 0.3`; this is not a JavaScript bug, it's the fundamental cost of binary floating point, present in every language that uses IEEE 754. The practical fix for money: never do arithmetic in decimal dollars — work in the smallest currency unit (integer cents) and only format back to a decimal string for display; round any rate-multiplication (tax, etc.) at the very last step. **`BigInt`** (`42n`) provides arbitrary-precision integers with no upper bound, for values genuinely beyond `MAX_SAFE_INTEGER` (64-bit database IDs, crypto/blockchain values) — but it cannot represent fractions, and cannot be mixed with `Number` in arithmetic without an explicit conversion, which is by design: it forces you to make the precision tradeoff consciously at the boundary rather than getting silently coerced.

This level is explicitly **synthesis**: a variable in scope (Level 3) is a reachable reference; a closure (Level 4) keeps its whole captured environment alive as long as it's reachable; class instances (Level 5) hold references to a shared prototype plus per-instance own properties; `Map`/`Set` hold strong references to their contents while `WeakMap`/`WeakSet` (Level 6) don't; a pending promise or scheduled task (Level 7) is itself a GC root, so an unresolved promise closing over a large object keeps it alive until settlement; a suspended generator (Level 8) holds its entire paused frame alive until exhausted or collected; a frozen object or a chained `.cause` error (Level 9) is still governed by the exact same reachability rules — freezing doesn't affect GC eligibility, and long `.cause` chains keep every linked error (and whatever it closed over) alive. Every earlier concept about value semantics, async scheduling, and object lifetime converges here into one deliberate, engine-aware mental model.

**Prove it:** Diagnose a simulated leaking module — a widget with an uncleared timer, an unremoved listener, and an unbounded module-level cache — naming the exact retaining reference for each leak and fixing it with proper teardown (or a `WeakMap`/eviction policy). Alongside, write `parseMoney`/`formatMoney`/`addMoney`/`multiplyMoney` helpers that do all arithmetic in integer cents, proving `0.10 + 0.20` (in cents) exactly equals `0.30` (in cents) — something the naive float version cannot guarantee.

---

## Glossary

**Abstract equality** (`==`) — Coercing equality operator; converts types via a specified algorithm before comparing.

**Abstract operation** — A named internal spec algorithm (e.g., `ToPrimitive`) not directly callable but invoked implicitly by operators.

**Array exotic object** — An ordinary object that keeps `length` in sync with its highest numeric index.

**Array.from** — Builds a new array from any iterable or array-like, with an optional mapping function.

**async/await** — Syntactic sugar over promises for synchronous-looking async code; `async` functions always return a Promise.

**async generator** — `async function*`; yields values over time (as Promises), consumed via `for await...of`.

**Autoboxing** — Implicit, transient wrapping of a primitive in its wrapper object when a property/method is accessed on it.

**BigInt** — Arbitrary-precision integer type (`7n`); cannot mix with `Number` without explicit conversion.

**Binding** — An identifier-to-value association within a scope, created by declarations, parameters, or imports.

**Block scope** — Scope created by `{}`; `let`/`const` respect it, `var` does not.

**Call stack** — LIFO structure tracking active function invocations.

**call / apply / bind** — Methods that explicitly set `this`: immediately with a list (`call`) or array (`apply`), or permanently via a new function (`bind`).

**Class** — Syntactic sugar over the prototype/constructor pattern; still prototypal delegation underneath.

**Closure** — A function plus its retained lexical environment, kept alive as long as the function is reachable.

**Coercion** — Automatic or explicit type conversion.

**CommonJS (CJS)** — Node's original module system; synchronous `require()`, `module.exports`, value-copy exports.

**Computed property name** — A property key computed at runtime via `[expr]` in an object literal.

**Concurrency** — Overlapping work via the event loop on one thread; not the same as parallelism.

**Dead zone** — See Temporal Dead Zone.

**Delegation** — JavaScript's inheritance mechanism: property lookups walk the prototype chain.

**Destructuring** — Extracting array elements or object properties into named variables in one expression.

**Dynamic import** — `import(specifier)`; loads an ESM module asynchronously at runtime, returning a Promise.

**ECMAScript (ES)** — The specification standardizing JavaScript.

**Engine** — The runtime that parses/compiles/executes JS (V8, SpiderMonkey, JavaScriptCore).

**Enumerable** — Descriptor flag controlling visibility in `for...in`/`Object.keys`.

**Error.cause** — Second-argument option on `Error` for chaining an original error without losing its stack.

**ESM (ECMAScript Modules)** — Static `import`/`export` module system; live bindings; supports top-level `await`.

**Event loop** — Mechanism that repeatedly picks a macrotask, runs it, drains microtasks, repeats.

**Execution context** — Internal record holding a scope's variable environment, outer reference, and `this` binding.

**Falsy** — Coerces to `false`: `false, 0, -0, 0n, "", null, undefined, NaN`.

**FinalizationRegistry** — Registers a callback fired (non-deterministically) after an object is collected.

**Floating promise** — A created promise that's never `await`ed or `.catch`ed; rejections may go unhandled.

**for...of** — Consumes any iterable via the iterable protocol.

**Function declaration** — `function foo(){}` at statement position; fully hoisted.

**Function expression** — A function assigned to a variable; hoisting follows the variable's keyword.

**Garbage collection (GC)** — Automatic reclamation of memory for unreachable objects.

**Generator** — `function*`; pauses at `yield`, resumes on `.next()`, producing a lazy sequence.

**Getter / setter** — Accessor descriptors invoked on property read/write.

**Global object** — Top-level globally-accessible object (`window`/`global`/`globalThis`).

**Hoisting** — Registering declarations during the creation phase, before any statement executes.

**IEEE 754** — The floating-point standard behind JS's `Number` type.

**IIFE** — A function defined and invoked immediately, historically used to fake block scope.

**Iterable protocol** — Contract requiring `[Symbol.iterator]()` returning an iterator.

**Iterator protocol** — Contract requiring `.next()` returning `{ value, done }`.

**Lexical environment** — Runtime record mapping names to storage slots plus a link to the outer environment.

**Lexical scope** — Scope determined by source position, not call site.

**Live bindings** — ESM exports reflect the exporter's current value, not a snapshot.

**Macrotask (task)** — setTimeout/setInterval/I/O/UI-event callback; one processed per event-loop iteration.

**Map** — Keyed collection accepting any key type, insertion-order iteration.

**Mark-and-sweep** — GC algorithm: mark all reachable objects from roots, sweep the rest.

**Memory leak** — Memory kept reachable (and thus uncollectable) longer than intended.

**Memoization** — Caching a pure function's results keyed by its arguments.

**Microtask** — Promise reactions/`queueMicrotask`/`MutationObserver`; drained fully after every task.

**Module** — Self-contained code unit with its own scope; ESM modules are singletons.

**NaN** — Invalid-numeric-result value; the only value not equal to itself; test with `Number.isNaN()`.

**Nullish coalescing (`??`)** — Returns the right side only when the left is `null`/`undefined`.

**Number** — 64-bit IEEE 754 double; covers integers and fractions plus `Infinity`/`NaN`.

**Number.MAX_SAFE_INTEGER** — Largest exactly-representable integer (2^53 − 1).

**Object** — Any non-primitive; a keyed collection with a prototype link.

**Object.create** — Creates an object with a specified `[[Prototype]]`.

**Object.freeze** — Shallow immutability: locks an object's own properties; nested objects unaffected.

**Object.is** — `===` with `NaN`-equals-`NaN` and `-0`-not-equals-`+0` patches.

**Optional chaining (`?.`)** — Short-circuits to `undefined` instead of throwing on `null`/`undefined` access.

**Primitive** — One of seven immutable basic types, compared/copied by value.

**Promise** — Object representing eventual async completion/failure; pending/fulfilled/rejected.

**Promise.all / allSettled / race / any** — Static composition methods with distinct fail-fast/settle-all/first-wins/first-success semantics.

**Property descriptor** — Internal record of a property's value/accessor plus writable/enumerable/configurable flags.

**Prototype chain** — Linked `[[Prototype]]` objects walked during property lookup.

**queueMicrotask** — Schedules a callback in the microtask queue directly.

**Reachability** — An object is alive iff reachable via some reference chain from a GC root.

**Reference type** — Non-primitives; compared/assigned by address.

**Rest parameter** (`...args`) — Collects remaining arguments into a real array.

**Scope** — Region where a binding is accessible.

**Scope chain** — Nested lexical environments walked during name lookup, from innermost outward.

**Set** — Unique-value collection, insertion order, SameValueZero equality.

**Shadowing** — An inner-scope declaration hiding an outer one of the same name.

**Signed zero** — `+0`/`-0`; equal under `===`, distinguished by `Object.is`.

**Spread (`...`)** — Expands an iterable or object's own enumerable properties.

**Strict equality (`===`)** — No coercion; `NaN !== NaN` is the only reflexivity exception.

**Strict mode** — Restricted JS subset eliminating silent errors; automatic in modules/classes.

**structuredClone** — Deep-clones most built-in types without libraries.

**Structural sharing** — Immutable-update technique reusing unchanged sub-structures.

**Symbol** — Guaranteed-unique primitive usable as a collision-free property key.

**Symbol.iterator** — Well-known symbol identifying the method that makes an object iterable.

**Symbol.toPrimitive** — Well-known symbol customizing an object's `ToPrimitive` conversion.

**Temporal dead zone (TDZ)** — Period between a `let`/`const`/class binding's creation and its declaration line, where access throws.

**this-binding** — `this`'s call-time-determined value; arrow functions inherit it lexically instead.

**Top-level await** — `await` at an ESM module's top level, outside any function.

**ToPrimitive** — Converts an object to a primitive via `Symbol.toPrimitive`, then `valueOf`/`toString`.

**try/catch/finally** — Exception handling; `finally` always runs and should never `return`.

**truthiness** — Coerces to `true`; everything except the eight falsy values.

**typeof** — Returns a type-tag string; notably wrong for `null`, special-cased for functions.

**undefined** — Value of an uninitialized/absent slot; distinct from the intentional-emptiness `null`.

**Unhandled rejection** — A rejected promise with no catch/await handling it.

**Value vs reference** — Primitives copy by value; objects copy by reference (the pointer).

**var** — Pre-ES2015 declaration; function-scoped, hoisted to `undefined`.

**WeakMap / WeakSet** — Object-keyed collections holding weakly; non-iterable; entries vanish when keys become unreachable.

**WeakRef** — A reference that doesn't prevent collection; `.deref()` may return `undefined`.

**Wrapper object** — `new String/Number/Boolean(...)`; almost always a mistake to create explicitly.

**yield / yield\*** — Pauses a generator sending a value out (and receiving one back via `.next(v)`); `yield*` delegates to another iterable.

## TL;DR

- **Values (L1):** Seven primitives copied by value; everything else is a heap object copied by reference. `typeof null === 'object'` is a permanent bug — check `x === null`.
- **Equality (L2):** Eight falsy values, whitelist not computation. `==` is a small deterministic coercion loop; `===` never coerces; `Object.is` patches only `NaN` and `-0`. Prefer `??` over `||` for defaults.
- **Scope (L3):** Everything is hoisted; `var` initializes to `undefined`, `let`/`const` sit in the TDZ and throw early. `var` is function-scoped; `let` gets a fresh binding per loop iteration.
- **Closures (L4):** Every function carries its lexical environment — live slots, not value snapshots. That's how private state works, and how memory leaks start.
- **Objects & `this` (L5):** Property lookup walks the prototype chain; `class` is sugar over it. `this` resolves at call time: `new` > explicit (`call`/`bind`) > implicit (`obj.fn()`) > default. Arrows inherit `this` lexically.
- **Collections (L6):** Map for arbitrary keys/order/size, Set for uniqueness, WeakMap/WeakSet for lifetime-matched data. Anything with `[Symbol.iterator]` works with `for...of`, spread, and destructuring.
- **Async (L7):** One macrotask per loop turn, then the microtask queue drains fully. Promises settle once, permanently. Use `Promise.all` for parallel independent work, `allSettled` for partial-failure tolerance.
- **Generators & modules (L8):** Generators are pausable, lazy iterators; async generators pair with `for await...of`. ESM is static with live bindings; CJS is dynamic with value snapshots.
- **Errors & immutability (L9):** Throw `Error` subclasses with `cause` chaining; async errors travel as rejections until `await` re-throws them. `const` locks the binding; `Object.freeze` locks the value — shallowly.
- **Memory (L10):** An object lives iff a reference chain from a GC root reaches it. Leaks are unintended chains: timers, listeners, detached DOM, unbounded caches. Numbers are IEEE 754 doubles — use integer cents for money, `BigInt` beyond 2^53 − 1.