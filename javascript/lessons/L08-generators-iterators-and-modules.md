# L08 — Generators, Lazy Iteration, and the Module Systems
> **Pull, don't push**: generators let you describe infinite sequences and consume them only as fast as you need them; modules let you describe dependencies so the runtime can load them in the right order.

**Tier:** Advanced  ·  **Lesson handle:** Write a generator that produces an infinite lazy sequence with a `take(n)` consumer, plus an async generator that paginates an async data source consumed by `for await...of`; then author the same tiny utility as both an ESM module and a CJS module and list the concrete behavioral differences.

---

## Intuition

Imagine a vending machine that manufactures the snack only after you press the button. It does not pre-manufacture a million bags in advance; it makes one, hands it over, then waits for the next button press. If you walk away after three bags, the other 999,997 are never made. That is lazy evaluation in a sentence.

A JavaScript **generator** is that vending machine. You call it once to get the machine (the *generator object*), then press the button repeatedly by calling `.next()`. The function body runs up to the next `yield` keyword, hands you the yielded value, and freezes — preserving its entire local state — until you press the button again. The function body never runs ahead of your demand.

Now imagine the vending machine also has an *inbox slot*. You can push a coin in at the same time as you press the button, and the machine can read that coin to decide what to make next. That is **two-way communication**: `yield` not only sends a value out, it can also receive a value back in via `generator.next(value)`.

The **module system** operates on a different axis but shares the same structural insight: describe the shape of a dependency at authoring time, let the runtime figure out the wiring. ESM (ECMAScript Modules) does this statically — the engine reads every `import` statement before executing any code, builds a graph, and resolves live bindings. CommonJS does it dynamically — `require()` is a function call that runs at execution time, returning a snapshot of the exported object at that moment. Both ship modules; they make very different promises about when and how the wiring happens.

---

## What's actually happening

### Generator mechanics

A generator function is written with `function*` (the asterisk is mandatory and position-agnostic — `function *foo` and `function* foo` are both legal, but `function* foo` is the conventional style). Calling it does *not* execute the body. It returns a **generator object** that implements both the *iterator protocol* (`next()`) and the *iterable protocol* (`[Symbol.iterator]()`). The body only starts running on the first `.next()` call.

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

Each `.next()` call returns `{ value, done }`. While the body has more `yield` statements to reach, `done` is `false`. When the function returns (explicitly with `return`, or by falling off the end), the final call returns `{ value: returnValue, done: true }`.

Because a generator object is also iterable (it returns `this` from `[Symbol.iterator]()`), you can pass it directly into `for...of`, spread syntax, or destructuring — all of which internally call `.next()` in a loop. They stop automatically when `done: true`.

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

The first `.next()` call starts execution and runs until the first `yield`. The value passed to the *first* `.next()` is always discarded — there is no `yield` expression waiting to receive it yet. This off-by-one is the single most common source of confusion.

**`yield*`** delegates to another iterable. `yield* [1, 2, 3]` is equivalent to a `for...of` loop that yields each element individually. It works with any iterable, including other generators.

**`return()` and `throw()`** are the other two methods on the generator protocol. `gen.return(value)` terminates the generator immediately with `{ value, done: true }`. `gen.throw(err)` injects an exception at the current `yield` point, which can be caught with `try/catch` inside the body.

### Async generators

Async generators combine `async function*` syntax. Every `yield` produces a Promise under the hood, and `for await...of` unwraps each one:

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

The caller does not see the individual fetches; it sees one batch of items at a time, delivered lazily:

```js
for await (const batch of paginate('/api/users')) {
  processBatch(batch);
}
```

The `for await...of` loop calls `.next()`, receives a Promise, `await`s it, checks `done`, and loops. If the loop is broken early (`break` or an uncaught exception), the async generator's `return()` method is called automatically, which gives the body a chance to clean up resources in a `try/finally` block — the same cleanup mechanism as sync generators.

### ESM — ECMAScript Modules

ESM is the *static* module system baked into the language specification. The key properties:

**Static structure.** `import` declarations must appear at the top level of a file (not inside an `if` or a function). The engine can read all imports *before executing any code* and build a complete dependency graph. This enables tree-shaking, circular dependency handling, and top-level `await`.

**Live bindings.** An ESM import is not a copy. It is a live read-only binding to the exported variable in the originating module. If module A exports `let count = 0` and later increments it, module B's imported `count` sees the new value automatically. This is fundamentally different from CJS.

**Top-level `await`.** An ESM module can `await` at the top level. The module is treated as an async task in the dependency graph, and any module that imports it will automatically wait for it to resolve before executing. This is impossible in CJS.

**Named exports and default exports.**

```js
// named — importers choose the name with { }
export const PI = 3.14159;
export function add(a, b) { return a + b; }

// default — one per module, importer chooses any name
export default function multiply(a, b) { return a * b; }
```

A module can have both. Named exports are the idiomatic choice for utilities because they are statically analyzable (bundlers can tree-shake them). Default exports are common for frameworks that expect one thing per file (React components, etc.).

**Dynamic import.** When you genuinely need to load a module lazily at runtime — based on a condition, a route, or user action — use `import()` (the function form):

```js
const { parse } = await import('./heavy-parser.js');
```

This returns a Promise that resolves to the module namespace object. It is the ESM equivalent of `require()` and the only way to load ESM conditionally. It works in both ESM and CJS files.

### CommonJS (CJS)

CJS is the module system Node.js shipped with and that the ecosystem used for roughly a decade before ESM landed.

**Dynamic `require()`.**

```js
const fs = require('fs');
const utils = require('./utils');
```

`require()` is an ordinary function call. It executes synchronously, running the target file top-to-bottom if it has not been loaded before, then returning `module.exports`. Because it is a function call, you *can* call it inside an `if`, inside a loop, or with a dynamically computed path — none of which ESM allows statically.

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

You imported the value `0`, not a live reference to `count`. To observe changes you must either re-read the property from the module object (`require('./counter').count`) or export a getter function.

**`module.exports` vs `exports`.**

`exports` is initially a reference to `module.exports`. If you assign to `exports.foo = ...` you are adding to the same object. If you assign `exports = something` you have severed the reference and `module.exports` is unchanged — the file exports the original empty object. Prefer `module.exports = ...` for clarity.

**CJS in Node.js today.** Files with `.cjs` extension are always CJS. Files with `.js` extension are CJS unless the nearest `package.json` contains `"type": "module"`. Files with `.mjs` extension are always ESM. This matters when you author packages for others.

### The dual-package hazard

If you ship a package that provides both an ESM entry and a CJS entry (a "dual package"), consumers can end up importing *both* at runtime: one import via `import` and one via `require()`. Because the two module systems cache separately, you now have two copies of your module's state — two separate instances of any singletons, event emitters, or registries you export. This is the dual-package hazard. The pragmatic mitigations are: (a) ship ESM-only if your minimum Node version supports it; (b) if you must dual-package, write a thin CJS wrapper that re-exports the ESM via `import()` so there is only one instance.

Verify the current Node.js and bundler documentation for the `exports` field in `package.json` — the conditional exports syntax is the right tool for dual-package wiring and the details evolve.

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
In `function* adder() { const x = yield; }`, the value you pass to the *first* `.next(value)` is thrown away. The body starts running from the top and pauses at the first `yield` before it can read anything. Only the *second* and later `.next(value)` calls deliver values to `yield` expressions. Wrap your startup call with a descriptive variable name like `gen.next() // prime the generator` to communicate intent.

**`for...of` on a generator consumes it.**
Generators are one-shot by default. Once exhausted (`done: true`), every subsequent `.next()` returns `{ value: undefined, done: true }`. To make a re-startable generator, wrap the factory call: `const fresh = () => naturals()`.

**Forgetting `await` in `for await...of`.**
Writing `for (const x of asyncGen())` instead of `for await (const x of asyncGen())` iterates the async generator object itself (the `AsyncGenerator`) rather than its yielded values. You will get one value: the generator object. No error is thrown, which makes this especially sneaky.

**`async function*` cannot use `yield*` with a sync iterable directly for async delegation.**
`yield*` in an async generator *does* work with sync iterables — it will yield each element synchronously in sequence. But if you need to delegate to another async generator (e.g., `yield* anotherAsyncGen()`), that also works. The confusion arises when mixing: `yield*` on a plain Promise does *not* await it; you need `yield await promise` or restructure.

**Default export vs named export misnaming in CJS interop.**
When a CJS module is imported into ESM via `import cjsMod from './clamp.cjs'`, the CJS `module.exports` object becomes the ESM default import. To get named exports from a CJS module inside ESM, you must destructure the default: `import cjsMod from './clamp.cjs'; const { clamp } = cjsMod;`. Named-import syntax (`import { clamp } from './clamp.cjs'`) may work in some bundlers but is not guaranteed in all environments — verify your toolchain's behavior.

**Confusing `exports` and `module.exports` in CJS.**
`exports` is just a convenience reference that initially points at `module.exports`. Reassigning `exports = { ... }` breaks the reference; `module.exports` remains an empty object. Always use `module.exports = { ... }` when replacing the whole export.

**Top-level `await` stalls the entire import graph.**
ESM's top-level `await` is powerful but dangerous. Any module that `import`s a module with a pending top-level `await` will not begin executing until that await resolves. A slow database connection or a `fetch` at module load time will block everything that depends on it. Reserve top-level `await` for truly essential initialization (loading config, establishing a single shared connection) and document it.

**The dual-package hazard is silent.**
If your package ships both ESM and CJS, Node can end up loading both entry points. Your singleton (a cache, a registry, a global event bus) will exist twice with no relationship between them. No warning is emitted. The symptom is mysterious state inconsistency. Audit your `package.json` exports field carefully, and check bundler behavior in your specific toolchain.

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
A generator that can `await` inside its body. Yields Promises, consumed by `for await...of`.

**`for await...of`**
A loop that unwraps the Promises yielded by an async iterator, one at a time, awaiting each before continuing.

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
- Study the `tc39/proposal-iterator-helpers` proposal (now Stage 4 as of this writing — verify current status) which adds `.map()`, `.filter()`, `.take()`, and others directly to the iterator prototype, replacing many hand-rolled generator adapters.
- Explore how Redux Saga and RxJS use generators and observables for managing complex async side-effect flows.
- Understand the relationship between generators and coroutines — JavaScript generators are single-threaded coroutines, sharing conceptual DNA with Python generators and Lua coroutines.

**Modules:**
- Read the Node.js documentation on ESM interoperability, the `exports` conditional field in `package.json`, and the `--input-type` flag. These details evolve with each Node release.
- Study how Rollup's tree-shaking relies on ESM's static structure — it cannot tree-shake CJS because arbitrary code might depend on any export at runtime.
- Learn about `import.meta` — the ESM equivalent of `__dirname`/`__filename` in CJS — and `import.meta.url` for path resolution in ESM files.
- Investigate the bundler-specific behavior of named imports from CJS modules (Webpack, Rollup, esbuild each handle this slightly differently).

**Bridge to Rung 9 — Errors, Immutability, and Defensive Robustness:**
You have now built generators that can `throw()` into their bodies and modules that export frozen interfaces. The next rung deepens both ideas: how to design error taxonomies that compose cleanly (using `cause` chaining), and how to use `Object.freeze`, `Object.seal`, and structural cloning to make state that cannot be mutated out from under you. The same defensive thinking that makes a generator's `finally` block trustworthy applies to every public boundary in a production codebase.
