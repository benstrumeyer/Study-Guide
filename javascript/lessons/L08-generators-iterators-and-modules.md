# L08 — Generators, Lazy Iteration, and the Module Systems
> **Pull, don't push**: generators let you describe infinite sequences and consume them only as fast as you need them; modules let you describe dependencies so the runtime can load them in the right order.

**Tier:** Advanced  ·  **Lesson handle:** Write a generator that produces an infinite lazy sequence with a `take(n)` consumer, plus an async generator that paginates an async data source consumed by `for await...of`; then author the same tiny utility as both an ESM module and a CJS module and list the concrete behavioral differences.

---

## Intuition

Imagine a vending machine that manufactures the snack only after you press the button. It makes one, hands it over, then waits for the next press. If you walk away after three bags, the rest are never made. That is lazy evaluation in a sentence.

A JavaScript **generator** is that vending machine. You call it once to get the machine (the *generator object*), then press the button repeatedly by calling `.next()`. The function body runs up to the next `yield`, hands you the yielded value, and freezes — preserving its entire local state — until the next press. The body never runs ahead of your demand.

The machine also has an *inbox slot*: you can push a coin in with the button press, and the machine reads it to decide what to make next. That is **two-way communication** — `yield` sends a value out *and* can receive a value back via `generator.next(value)`.

The **module system** operates on a different axis but shares the same structural insight: describe the shape of a dependency at authoring time, let the runtime figure out the wiring. ESM (ECMAScript Modules) does this statically — the engine reads every `import` before executing any code, builds a graph, and resolves live bindings. CommonJS does it dynamically — `require()` is a function call that runs at execution time and returns a snapshot of the exported object at that moment.

---

## What's actually happening

### Generator mechanics

A generator function is written with `function*` (the asterisk is mandatory; `function* foo` is the conventional placement). Calling it does *not* execute the body. It returns a **generator object** that implements both the *iterator protocol* (`next()`) and the *iterable protocol* (`[Symbol.iterator]()`). The body only starts running on the first `.next()` call.

> **Common misconception:** Calling a generator function runs its body. It doesn't — it only builds the generator object. Not a single line of the body executes until the first `.next()`.

```js
function* counter() {
  let n = 0;
  while (true) {
    yield n++;         // pauses here, sends n out
  }
}

const gen = counter(); // body has not run yet
console.log(gen.next()); // { value: 0, done: false }
console.log(gen.next()); // { value: 1, done: false }
```

Each `.next()` call returns `{ value, done }`. While there are more `yield`s to reach, `done` is `false`. When the function returns (explicitly or by falling off the end), the final call returns `{ value: returnValue, done: true }`.

Because a generator object is also iterable (its `[Symbol.iterator]()` returns `this`), you can pass it directly into `for...of`, spread syntax, or destructuring — all of which call `.next()` in a loop and stop at `done: true`.

**Two-way communication** is the less-used superpower. The value passed to `.next(injectedValue)` becomes the *result* of the `yield` expression inside the body:

```js
function* adder() {
  let total = 0;
  while (true) {
    const addend = yield total;   // sends total out; receives addend in
    total += addend ?? 0;
  }
}

const a = adder();
a.next();        // start the generator (first next() value is ignored)
a.next(10);      // { value: 10, done: false }
a.next(5);       // { value: 15, done: false }
```

```mermaid
sequenceDiagram
    participant C as Caller
    participant G as Generator body
    C->>G: next()  — starts body
    G-->>C: yields total (0), body frozen at yield
    C->>G: next(10) — 10 becomes result of yield
    G-->>C: yields total (10), frozen again
    C->>G: next(5)
    G-->>C: yields total (15)
```
**Every `next(value)` resumes the frozen body by handing `value` to the pending `yield`, and the body runs until the next `yield` sends a value back out.**

The first `.next()` starts execution and runs to the first `yield`; any value passed to that *first* call is discarded — no `yield` expression is waiting to receive it yet. This off-by-one is the single most common source of confusion.

> **Common misconception:** `gen.next(x)` delivers `x` to the yield you're *about* to reach. Wrong direction — it delivers `x` to the yield the body is currently *paused on*. That's why the first `.next()`'s argument goes nowhere.

**`yield*`** delegates to another iterable. `yield* [1, 2, 3]` is equivalent to a `for...of` loop that yields each element individually. It works with any iterable, including other generators.

**`return()` and `throw()`** complete the generator protocol. `gen.return(value)` terminates the generator immediately with `{ value, done: true }`. `gen.throw(err)` injects an exception at the current `yield` point, catchable with `try/catch` inside the body.

### Async generators

Async generators use `async function*`. Each `.next()` returns a Promise of `{ value, done }`, and `for await...of` unwraps them one at a time:

```js
async function* paginate(url) {
  let page = 1;
  while (true) {
    const res = await fetch(`${url}?page=${page}`);
    const data = await res.json();
    if (!data.items.length) return;
    yield data.items;
    page++;
  }
}
```

The caller never sees the individual fetches — just one batch at a time, delivered lazily:

```js
for await (const batch of paginate('/api/users')) {
  processBatch(batch);
}
```

If the loop exits early (`break` or an exception), the async generator's `return()` method is called automatically, giving the body a chance to clean up resources in a `try/finally` block — the same cleanup mechanism as sync generators.

### ESM — ECMAScript Modules

ESM is the *static* module system baked into the language specification. The key properties:

**Static structure.** `import` declarations must appear at the top level of a file (not inside an `if` or a function). The engine reads all imports *before executing any code* and builds a complete dependency graph. This enables tree-shaking, principled circular-dependency handling, and top-level `await`.

**Live bindings.** An ESM import is not a copy. It is a live read-only binding to the exported variable in the originating module. If module A exports `let count = 0` and later increments it, module B's imported `count` sees the new value automatically. This is fundamentally different from CJS.

> **Common misconception:** `import { count } from './a.js'` copies the current value of `count`. It doesn't — it creates a read-only *window* onto A's variable. When A mutates it, every importer sees the change.

**Top-level `await`.** An ESM module can `await` at the top level. The module becomes an async task in the dependency graph, and anything that imports it waits for it to resolve before executing. Impossible in CJS.

**Named exports and default exports.**

```js
// named — importers choose the name with { }
export const PI = 3.14159;
export function add(a, b) { return a + b; }

// default — one per module, importer chooses any name
export default function multiply(a, b) { return a * b; }
```

A module can have both. Named exports are idiomatic for utilities because they are statically analyzable (bundlers can tree-shake them). Default exports are common where a framework expects one thing per file (React components, etc.).

**Dynamic import.** To load a module lazily at runtime — based on a condition, a route, or user action — use the function form `import()`:

```js
const { parse } = await import('./heavy-parser.js');
```

This returns a Promise resolving to the module namespace object. It is the only way to load ESM conditionally, and it works in both ESM and CJS files.

### CommonJS (CJS)

CJS is the module system Node.js shipped with, and the ecosystem's default for roughly a decade before ESM landed.

**Dynamic `require()`.**

```js
const fs = require('fs');
const utils = require('./utils');
```

`require()` is an ordinary function call. It executes synchronously, running the target file top-to-bottom if it has not been loaded before, then returning `module.exports`. Because it is just a function call, you *can* call it inside an `if`, inside a loop, or with a computed path — none of which ESM's static syntax allows.

**Value snapshot, not live binding.**

```js
// counter.js (CJS)
let count = 0;
module.exports = { count, increment() { count++; } };
```

```js
const { count, increment } = require('./counter');
increment();
console.log(count); // still 0 — you got a copy at require() time
```

You imported the value `0`, not a live reference. To observe changes you must re-read the property from the module object (`require('./counter').count`) or export a getter function.

**`module.exports` vs `exports`.**

`exports` starts as a reference to `module.exports`. Assigning `exports.foo = ...` adds to the same object; assigning `exports = something` severs the reference, and the file exports the original empty object. Prefer `module.exports = ...` when replacing the whole export.

**Which system runs a file in Node.js today:**

```mermaid
flowchart TD
    A[File to load] --> B{Extension?}
    B -->|.mjs| E[Always ESM]
    B -->|.cjs| C[Always CJS]
    B -->|.js| D{"Nearest package.json has 'type': 'module'?"}
    D -->|yes| E
    D -->|no| C
```
**Extension wins outright; `.js` files defer to the nearest `package.json`'s `"type"` field, defaulting to CJS.**

### The dual-package hazard

If you ship a package with both an ESM entry and a CJS entry (a "dual package"), consumers can end up loading *both* at runtime — one via `import`, one via `require()`. The two module systems cache separately, so you now have two copies of your module's state: two instances of any singleton, event emitter, or registry you export. Mitigations: (a) ship ESM-only if your minimum Node version allows it; (b) if you must dual-package, write a thin CJS wrapper that re-exports the ESM via `import()` so there is only one instance.

Verify the current Node.js and bundler documentation for the `exports` field in `package.json` — conditional exports is the right tool for dual-package wiring and the details evolve.

---

## The workflow (copy this)

**Part 1 — Sync lazy generator**

1. Write `function* naturals()` that yields 0, 1, 2, ... infinitely.
2. Write `function take(n, iterable)` that collects the first `n` values into an array and returns it. Use `for...of` internally — do not call `.next()` manually.
3. Verify: `take(5, naturals())` returns `[0, 1, 2, 3, 4]`.
4. Write `function* map(fn, iterable)` and `function* filter(pred, iterable)` as generator adapters (they accept an iterable and yield a transformed iterable). Compose them to get the first 5 even squares from `naturals()`.

**Part 2 — Two-way communication**

5. Write `function* accumulator()`. On each `.next(n)` call it should yield the running total so far. Test it manually with three `.next()` calls.

**Part 3 — Async generator**

6. Write a `sleep(ms)` helper using `setTimeout` wrapped in a Promise.
7. Write `async function* ticker(intervalMs)` that yields the current timestamp every `intervalMs` milliseconds, indefinitely.
8. Write a consumer that uses `for await...of` to collect 4 ticks, then `break`s. Verify cleanup by putting a `try/finally` in `ticker` and logging when it exits.

**Part 4 — The module systems**

9. Create a tiny utility that exports one named export (`clamp(value, min, max)`) and one default export (a description string). Write it twice:
   - `clamp.mjs` (ESM, using `export` / `export default`)
   - `clamp.cjs` (CJS, using `module.exports = { clamp, default: description }`)
10. In a separate ESM file, import both with `import` and with `await import()`. Note any differences.
11. Write down — in comments or a README — the five behavioral differences you observe (see Produce the artifact below).

---

## Produce the artifact

Below is a skeleton. Fill in every `// TODO` comment. Do not skip the `finally` block or the module comparison section.

```js
// ─────────────────────────────────────────────
// Part 1: Infinite lazy sequence
// ─────────────────────────────────────────────

function* naturals() {
  // TODO: yield 0, 1, 2, ... forever
}

function take(n, iterable) {
  // TODO: collect first n values; return array
}

function* map(fn, iterable) {
  // TODO: yield fn(x) for each x in iterable
}

function* filter(pred, iterable) {
  // TODO: yield x for each x where pred(x) is true
}

// Compose: first 5 even squares from naturals()
const evenSquares = filter(
  n => n % 2 === 0,
  map(n => n * n, naturals())
);
console.log(take(5, evenSquares)); // [0, 4, 16, 36, 64]

// ─────────────────────────────────────────────
// Part 2: Two-way communication
// ─────────────────────────────────────────────

function* accumulator() {
  let total = 0;
  while (true) {
    // TODO: yield total; receive next addend via next(value)
  }
}

const acc = accumulator();
acc.next();          // start
console.log(acc.next(10).value); // 10
console.log(acc.next(5).value);  // 15
console.log(acc.next(3).value);  // 18

// ─────────────────────────────────────────────
// Part 3: Async generator + for await...of
// ─────────────────────────────────────────────

function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

async function* ticker(intervalMs) {
  try {
    while (true) {
      await sleep(intervalMs);
      yield Date.now();
    }
  } finally {
    // TODO: log "ticker cleaned up" — verify this fires on break
    console.log('ticker cleaned up');
  }
}

async function runTicker() {
  const ticks = [];
  for await (const ts of ticker(100)) {
    ticks.push(ts);
    if (ticks.length >= 4) break; // break triggers finally
  }
  console.log('collected ticks:', ticks.length); // 4
}

runTicker();

// ─────────────────────────────────────────────
// Part 4a: clamp.mjs (ESM — save as .mjs or set "type":"module")
// ─────────────────────────────────────────────

// export function clamp(value, min, max) {
//   return Math.min(Math.max(value, min), max);
// }
// export default 'clamp(value, min, max) → number clamped to [min, max]';

// ─────────────────────────────────────────────
// Part 4b: clamp.cjs (CJS — save as .cjs)
// ─────────────────────────────────────────────

// function clamp(value, min, max) {
//   return Math.min(Math.max(value, min), max);
// }
// const description = 'clamp(value, min, max) → number clamped to [min, max]';
// module.exports = { clamp, default: description };

// ─────────────────────────────────────────────
// Part 4c: consumer.mjs — import both, compare
// ─────────────────────────────────────────────

// import { clamp, default as desc } from './clamp.mjs';
// const cjsMod = require('./clamp.cjs'); // not legal in ESM — use dynamic import instead
// const cjsMod = await import('./clamp.cjs'); // dynamic import works in ESM

/*
  BEHAVIORAL DIFFERENCES (fill in after running):
  1. Static vs dynamic: ESM imports are hoisted and resolved before code runs;
     CJS require() runs at the line where it appears.
  2. Live bindings vs value copies: mutating an exported variable in ESM is
     visible to importers; CJS importers see a snapshot taken at require() time.
  3. Top-level await: allowed in ESM modules; a SyntaxError in CJS.
  4. Circular dependencies: ESM handles them via live bindings (partially
     initialized modules are visible); CJS returns an incomplete exports object
     at the point of the cycle, which can be undefined.
  5. File extension / package.json "type" field determines which system runs
     a .js file; .mjs is always ESM, .cjs is always CJS — regardless of
     package.json settings.
*/
```

When you run the sync portion you should see:
```
[0, 4, 16, 36, 64]
10
15
18
```
When the async portion resolves (roughly 400ms later):
```
ticker cleaned up
collected ticks: 4
```

---

## Pitfalls

**Calling the generator function repeatedly creates a new generator each time.**
`take(5, naturals())` is safe. But `const gen = naturals(); take(5, gen); take(5, gen);` — the second `take` resumes from where the first left off (value 5), not from 0. If you need two independent sequences, call `naturals()` twice.

**The first `.next()` value is always discarded.**
In `function* adder() { const x = yield; }`, the value passed to the *first* `.next(value)` is thrown away — the body starts from the top and pauses at the first `yield` before it can read anything. Only the second and later `.next(value)` calls deliver values to `yield` expressions. Comment your startup call (`gen.next() // prime the generator`) to communicate intent.

**`for...of` on a generator consumes it.**
Generators are one-shot. Once exhausted (`done: true`), every subsequent `.next()` returns `{ value: undefined, done: true }`. To make a re-startable sequence, wrap the factory call: `const fresh = () => naturals()`.

**Forgetting `await` in `for await...of`.**
Writing `for (const x of asyncGen())` instead of `for await (const x of asyncGen())` throws a `TypeError` — an async generator implements `Symbol.asyncIterator`, not `Symbol.iterator`, so it is not sync-iterable. The error message ("is not iterable") can be confusing when the object plainly *looks* like a generator; the missing `await` after `for` is the tell.

**`yield*` in an async generator does not await a plain Promise.**
`yield*` in an async generator works with sync iterables (yields each element in sequence) and with other async generators (`yield* anotherAsyncGen()`). But `yield*` applied to a bare Promise does *not* await it — use `yield await promise` or restructure.

**Default export vs named export misnaming in CJS interop.**
When a CJS module is imported into ESM via `import cjsMod from './clamp.cjs'`, the CJS `module.exports` object becomes the ESM default import. To get named values, destructure the default: `const { clamp } = cjsMod;`. Named-import syntax (`import { clamp } from './clamp.cjs'`) may work in some bundlers and newer Node versions but is not guaranteed everywhere — verify your toolchain's behavior.

**Confusing `exports` and `module.exports` in CJS.**
`exports` is a convenience reference that initially points at `module.exports`. Reassigning `exports = { ... }` breaks the reference; `module.exports` remains an empty object. Always use `module.exports = { ... }` when replacing the whole export.

**Top-level `await` stalls the entire import graph.**
Any module that `import`s a module with a pending top-level `await` will not begin executing until that await resolves. A slow database connection or a `fetch` at module load time blocks everything downstream. Reserve top-level `await` for truly essential initialization and document it.

**The dual-package hazard is silent.**
If your package ships both ESM and CJS, Node can load both entry points, and your singleton (a cache, a registry, a global event bus) exists twice with no relationship between the copies. No warning is emitted; the symptom is mysterious state inconsistency. Audit your `package.json` `exports` field and check bundler behavior in your specific toolchain.

---

## Terms used

**Generator function** (`function*`)
A function that, when called, returns a generator object rather than executing its body immediately.

**Generator object**
The value returned by calling a generator function. Implements both the iterator protocol (`.next()`, `.return()`, `.throw()`) and the iterable protocol (`[Symbol.iterator]()`).

**Iterator protocol**
An object that has a `.next()` method returning `{ value, done }` pairs.

**Iterable protocol**
An object that has a `[Symbol.iterator]()` method returning an iterator. `for...of`, spread, and destructuring consume iterables.

**`yield`**
The keyword inside a generator that pauses execution and sends a value out. Also receives a value back when `.next(value)` is called with an argument.

**`yield*`**
Delegates to another iterable, yielding each of its values in turn.

**Lazy evaluation**
Computing values only when they are demanded, not in advance. Generators are the primary lazy-evaluation mechanism in JavaScript.

**Async generator** (`async function*`)
A generator that can `await` inside its body. Its `.next()` returns Promises, consumed by `for await...of`.

**`for await...of`**
A loop that unwraps the Promises produced by an async iterator, one at a time, awaiting each before continuing.

**ESM (ECMAScript Modules)**
The language-standard module system. Uses `import`/`export` at the top level, builds a static dependency graph before execution, and provides live bindings.

**CJS (CommonJS)**
Node.js's original module system. Uses `require()` (a synchronous function call) and `module.exports`, returning a snapshot of exported values at call time.

**Live binding (ESM)**
An ESM import is a read-only reference to the exported variable, not a copy. It reflects mutations made in the originating module after import time.

**Value snapshot (CJS)**
`require()` returns the value of `module.exports` at the time of the call. Subsequent mutations to the exporting module's variables are not visible through the snapshot.

**Named export**
An export identified by a specific name (`export const foo = ...`). Importers use `{ foo }` syntax.

**Default export**
One-per-module anonymous export (`export default ...`). Importers choose any local name.

**Dynamic `import()`**
The function-form of import that returns a Promise resolving to the module namespace object. The only way to conditionally or lazily load an ESM module at runtime.

**Dual-package hazard**
The risk that a package shipping both ESM and CJS entries gets loaded twice in the same runtime, creating two independent module instances.

**Top-level `await`**
An `await` expression at the top level of an ESM module (outside any function). The module pauses until the awaited value resolves; dependent modules wait as well.

**`package.json` `"type"` field**
Controls whether `.js` files in a package are treated as ESM (`"type": "module"`) or CJS (default). `.mjs` and `.cjs` extensions always override this field.

---

## Going deeper

**Generators:**
- Read the ECMAScript specification section on GeneratorObject to understand the state machine (suspended, running, completed, closed) formally.
- Study the iterator helpers proposal (`tc39/proposal-iterator-helpers`, finished/Stage 4 and shipping in modern engines) which adds `.map()`, `.filter()`, `.take()`, and others directly to the iterator prototype, replacing many hand-rolled generator adapters.
- Explore how Redux Saga and RxJS use generators and observables for managing complex async side-effect flows.
- Understand the relationship between generators and coroutines — JavaScript generators are single-threaded coroutines, sharing conceptual DNA with Python generators and Lua coroutines.

**Modules:**
- Read the Node.js documentation on ESM interoperability, the `exports` conditional field in `package.json`, and the `--input-type` flag. These details evolve with each Node release.
- Study how Rollup's tree-shaking relies on ESM's static structure — it cannot tree-shake CJS because arbitrary code might depend on any export at runtime.
- Learn about `import.meta` — the ESM equivalent of `__dirname`/`__filename` in CJS — and `import.meta.url` for path resolution in ESM files.
- Investigate the bundler-specific behavior of named imports from CJS modules (Webpack, Rollup, esbuild each handle this slightly differently).

**Bridge to Rung 9 — Errors, Immutability, and Defensive Robustness:**
You have now built generators that can `throw()` into their bodies and modules that export frozen interfaces. The next rung deepens both ideas: how to design error taxonomies that compose cleanly (using `cause` chaining), and how to use `Object.freeze`, `Object.seal`, and structural cloning to make state that cannot be mutated out from under you. The same defensive thinking that makes a generator's `finally` block trustworthy applies to every public boundary in a production codebase.

---

## Check yourself

1. What does calling a generator function do, and when does the body actually start executing?
2. In two-way communication, why is the value passed to the *first* `.next(value)` always discarded?
3. Module A (ESM) exports `let count = 0` and later increments it. Module B (CJS) does the equivalent with `module.exports = { count }`. What does an importer of each see after the increment, and why?
4. What happens if you write `for (const x of asyncGen())` instead of `for await (const x of asyncGen())`?
5. What is the dual-package hazard, and what is the symptom when it bites?

<details><summary>Answers</summary>

1. It returns a generator object without running any of the body. The body starts executing on the first `.next()` call and runs until the first `yield`.
2. Because `.next(value)` delivers its argument to the `yield` the body is currently paused on. Before the first `.next()`, the body hasn't started, so no `yield` is waiting to receive anything — the argument goes nowhere.
3. The ESM importer sees `1` — imports are live read-only bindings to the exporting module's variable. The CJS importer still sees `0` — `require()` returned a snapshot of the value at call time; only re-reading the property off the module object (or a getter) shows the change.
4. A `TypeError` is thrown: async generators implement `Symbol.asyncIterator` but not `Symbol.iterator`, so plain `for...of` finds nothing iterable.
5. A dual package (shipping both ESM and CJS entries) can be loaded through both systems in one process; the two module caches are separate, so any exported singleton exists twice. The symptom is silent, mysterious state inconsistency — no warning is emitted.

</details>

---

## TL;DR

| Idea | The one thing to remember |
|---|---|
| Generator (`function*`) | Calling it builds a paused machine; each `.next()` runs the body to the next `yield` |
| Laziness | Values are produced only on demand — infinite sequences are fine if consumers `take(n)` |
| Two-way `yield` | `.next(v)` hands `v` to the *currently paused* `yield`; the first `.next()`'s argument is discarded |
| One-shot | Exhausted generators stay done; call the factory again for a fresh sequence |
| `async function*` | `.next()` returns Promises; consume with `for await...of` (plain `for...of` throws TypeError) |
| Early exit cleanup | `break` out of `for...of`/`for await...of` triggers the generator's `finally` |
| ESM | Static imports resolved before execution; live read-only bindings; top-level `await` allowed |
| CJS | `require()` is a runtime function call returning a value snapshot; no top-level `await` |
| Which system runs `.js`? | `.mjs`/`.cjs` are fixed; `.js` follows nearest `package.json` `"type"`, defaulting to CJS |
| Dual-package hazard | Shipping both entries can load your module twice → duplicated singletons, no warning |
