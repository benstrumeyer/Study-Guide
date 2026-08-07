# Closures and Captured State
> **Retained environments**: A closure is a function bundled with the lexical environment it was born in — the single most powerful idiom in JavaScript.

**Tier:** Novice  ·  **Lesson handle:** Implement three small utilities purely with closures — a counter factory, a `once()` wrapper that runs a function at most one time, and a `memoize()` for a pure unary function — then explain exactly what each retained environment holds and why it stays alive.

---

## Intuition

Picture a backpack.

When a function is defined, JavaScript lets it pack a backpack with every variable it can see at that moment — its own parameters, the local variables of any enclosing function, anything reachable from that scope. When the function later travels somewhere else — gets returned, stored in an array, passed as a callback — it carries that backpack with it. That backpack is the **closure**.

Here is the critical point: the backpack does not contain *copies* of those variables. It contains *live references* to the storage slots themselves. If the value inside a slot changes, the function sees the new value the next time it reads it. The backpack holds keys to the drawers, not photographs of their contents.

> **Common misconception:** Closures capture the *value* a variable had when the function was defined. They don't — they capture the variable's storage *slot*. Mutations after capture are fully visible to the closure.

This single idea — inner functions hold live references to the variables of their surrounding scope — explains nearly every "surprising" closure behavior you will encounter.

---

## What's Actually Happening

### The lexical environment

Every time a block of code runs, the engine creates a **lexical environment**: a record mapping every name declared in that scope to its current value, plus a reference to the outer lexical environment (the scope chain from L03).

When a function object is *created* — not called, created — the engine attaches an internal `[[Environment]]` slot to it, pointing at the lexical environment active at that moment. This retained reference is what makes the function a closure. Every function in JavaScript has one; it is not optional.

```mermaid
graph TD
    F["inner function<br/>[[Environment]] slot"] --> O["outer call's lexical env<br/>count: 0"]
    O --> G["global lexical env<br/>tag: 'session-1'"]
    style F fill:#e8f0fe,stroke:#4285f4
```

**Every function holds a live pointer up the whole environment chain — that pointer, not the call stack, is what keeps variables alive.**

When the inner function is returned and the outer call frame exits, you might expect those variables to be garbage-collected. They are not — the inner function's `[[Environment]]` slot still points at that environment, the garbage collector sees a live reference, and the record survives. The outer function's *call stack frame* is gone; the *variable storage* remains.

### Captured by reference

```js
function makeAdder(x) {
  return function add(y) {
    return x + y;   // x is read from [[Environment]] at call time
  };
}

const add5 = makeAdder(5);
console.log(add5(3)); // 8
```

`add5` carries an `[[Environment]]` that has `x = 5`. When you call `add5(3)`, the engine resolves `x` by walking the scope chain into that retained environment. The `makeAdder` frame is long gone; `x` is still there.

Now watch what happens when the slot is *mutated* after capture:

```js
function makeMutable() {
  let value = 0;

  return {
    increment() { value += 1; },
    read()      { return value; },
  };
}

const m = makeMutable();
m.increment();
m.increment();
console.log(m.read()); // 2
```

Both `increment` and `read` were created inside the same call, so they share the same `[[Environment]]` — the same `value` slot. When `increment` changes it, `read` sees the new value. This is how closures create private, mutable state.

### The scope chain at work

A closure retains the *entire* chain, not just the immediately-enclosing scope.

```js
const tag = 'session-1';

function outer() {
  const id = 42;

  function inner() {
    // inner's [[Environment]] -> outer's env -> global env
    console.log(tag, id);  // both reachable
  }

  return inner;
}

outer()(); // "session-1" 42
```

`inner` reads `id` from `outer`'s environment and `tag` from the global environment because the chain is live all the way up.

### Memory lifetime

A closure keeps its retained environment alive as long as the function is reachable. Store closures in long-lived structures (module-level arrays, event listener registries, caches without eviction) and every variable in scope at creation time stays in memory. This is not a bug — it is the mechanism — but it is the main reason closures are the most common source of JavaScript memory leaks.

---

## The Workflow (copy this)

Use this procedure any time you need stateful behavior without a class or a global:

1. **Identify the private state.** What data persists across calls, and who may see it?

2. **Write an outer function that owns that state.** Declare the variables locally; they will not be accessible from outside.

3. **Write inner function(s) that read or mutate the state.** These automatically capture the outer environment.

4. **Return the inner function(s).** One function for one operation; an object of functions when several operations share state.

5. **Call the outer function to instantiate.** Each call produces an independent closure with its own private environment.

6. **Explain what survives in the backpack.** For every closure: "This function retains environment X, containing A, B, C. It stays alive because this function is referenced by Y."

---

## Produce the Artifact

Three utilities to implement. Each skeleton runs as-is; replace every `// TODO` with real code, then answer the "What does the closure retain?" question in a comment.

### Utility 1: Counter factory

Returns an object of methods sharing private state. Each call to `makeCounter` must produce an *independent* counter.

```js
function makeCounter(start = 0, step = 1) {
  // TODO: declare your private state here

  return {
    increment() {
      // TODO: advance the counter by step
    },
    decrement() {
      // TODO: retreat the counter by step
    },
    value() {
      // TODO: return the current count
    },
    reset() {
      // TODO: return to the starting value
    },
  };
}

// ---- reference output (do not modify) ----
const a = makeCounter(10, 2);
a.increment();
a.increment();
console.log(a.value()); // 14

const b = makeCounter();
b.increment();
console.log(b.value()); // 1
console.log(a.value()); // still 14 — a and b are independent

// ANSWER THIS (replace with your own words):
// What variables does each returned object's closure retain?
// Why do `a` and `b` not share state?
```

**Reference implementation** (study after attempting):

```js
function makeCounter(start = 0, step = 1) {
  let current = start;

  return {
    increment() { current += step; },
    decrement() { current -= step; },
    value()     { return current; },
    reset()     { current = start; },
  };
}
```

Each call to `makeCounter` creates a fresh lexical environment with its own `current`, `start`, and `step` slots, and all four returned methods point at *that call's* environment. `a` and `b` are independent because each invocation produced a separate environment — distinct backpacks.

---

### Utility 2: `once()`

`once` is a higher-order function: given any function `fn`, it returns a wrapper that calls `fn` on first invocation, caches the return value, and returns that cached value on every later call without calling `fn` again.

```js
function once(fn) {
  // TODO: declare state to track whether fn has been called
  // TODO: declare state to hold the result

  return function (...args) {
    // TODO: if fn has not been called yet, call it, store result, mark as called
    // TODO: always return the stored result
  };
}

// ---- reference output ----
let callCount = 0;
function expensiveSetup() {
  callCount += 1;
  return { ready: true };
}

const setup = once(expensiveSetup);
const r1 = setup();
const r2 = setup();
const r3 = setup('ignored argument');

console.log(r1 === r2);   // true  — same object reference
console.log(callCount);   // 1     — expensiveSetup ran exactly once
console.log(r3.ready);    // true

// ANSWER THIS:
// What exactly does the closure returned by once() retain?
// What keeps `fn` itself alive in memory?
```

**Reference implementation:**

```js
function once(fn) {
  let called = false;
  let result;

  return function (...args) {
    if (!called) {
      result = fn(...args);
      called = true;
    }
    return result;
  };
}
```

The wrapper retains three slots: `called`, `result`, and `fn` itself — parameters live in the same lexical environment as the body's local declarations. As long as the wrapper is reachable, all three stay in memory.

A subtle point: after the first call, `fn` has done its job but remains in memory because the closure still references it. If `fn` closes over a large data structure, this matters. A production-grade `once` nulls it out:

```js
function once(fn) {
  let result;
  return function (...args) {
    if (fn) {
      result = fn(...args);
      fn = null; // release the reference
    }
    return result;
  };
}
```

This is a real-world example of deliberately managing what a closure keeps alive.

---

### Utility 3: `memoize()`

Memoize wraps a *pure unary function* (one argument, no side effects, same input → same output) and caches its results. First call with a given argument runs `fn`; repeats return the cached value instantly.

```js
function memoize(fn) {
  // TODO: declare a cache — what data structure fits best?

  return function (arg) {
    // TODO: if arg is already in cache, return cached result
    // TODO: otherwise call fn(arg), store result in cache, return it
  };
}

// ---- reference output ----
let fibCalls = 0;

function slowFib(n) {
  fibCalls += 1;
  if (n <= 1) return n;
  return slowFib(n - 1) + slowFib(n - 2); // intentionally not memoized internally
}

const fastFib = memoize(slowFib);
console.log(fastFib(10)); // 55
const callsAfterFirst = fibCalls;

fibCalls = 0;
console.log(fastFib(10)); // 55 — returned from cache
console.log(fibCalls);    // 0  — fn was not called again

// ANSWER THIS:
// What does the closure retain, and how does the cache grow over time?
// What is the memory tradeoff of an unbounded cache?
```

**Reference implementation:**

```js
function memoize(fn) {
  const cache = new Map();

  return function (arg) {
    if (cache.has(arg)) {
      return cache.get(arg);
    }
    const result = fn(arg);
    cache.set(arg, result);
    return result;
  };
}
```

The wrapper retains two slots: `fn` and `cache`. Every unique argument adds one `Map` entry, and the `Map` is never garbage-collected while the wrapper is reachable — the closure's environment references it.

This is the memoization tradeoff: speed for memory. For a long-lived application with many distinct inputs, an unbounded cache grows without limit. Real memoization libraries add LRU eviction — but that is a caching-layer concern, not part of the closure mechanism.

**Why `Map` instead of a plain object?**

A plain object `{}` works for string and integer keys, but `Map` handles any key type correctly (objects, arrays, `null`, `undefined`) and has no inherited properties that could collide with input values like `"constructor"` or `"__proto__"`. Prefer `Map` as the default cache structure.

---

## Closures Over Loop Variables

The single most famous closure pitfall. The correct fix requires understanding the mechanism, not just the symptom.

### The broken version

```js
const fns = [];
for (var i = 0; i < 3; i++) {
  fns.push(function () {
    console.log(i);
  });
}

fns[0](); // 3  — not 0!
fns[1](); // 3  — not 1!
fns[2](); // 3  — not 2!
```

Why? `var` is function-scoped, not block-scoped (L03). There is exactly **one** `i` for the entire loop, all three functions close over that one slot, and by the time any of them runs the loop has finished and the slot holds `3`.

```mermaid
graph TD
    subgraph varloop ["var loop - broken"]
        A1[fn 0] --> S["single slot i = 3"]
        A2[fn 1] --> S
        A3[fn 2] --> S
    end
    subgraph letloop ["let loop - fixed"]
        B1[fn 0] --> T0["iteration env: i = 0"]
        B2[fn 1] --> T1["iteration env: i = 1"]
        B3[fn 2] --> T2["iteration env: i = 2"]
    end
```

**`var` gives all closures one shared slot; `let` gives each iteration its own slot — that difference is the whole bug and the whole fix.**

### Fix 1: `let` (the modern way)

```js
const fns = [];
for (let i = 0; i < 3; i++) {
  fns.push(function () {
    console.log(i);
  });
}

fns[0](); // 0
fns[1](); // 1
fns[2](); // 2
```

`let` in a `for` loop creates a *new binding* for `i` per iteration. Each iteration's block gets its own lexical environment with its own `i` slot, so each function closes over a different environment.

### Fix 2: IIFE (the pre-ES6 way — still appears in legacy code)

```js
const fns = [];
for (var i = 0; i < 3; i++) {
  fns.push((function (captured) {
    return function () { console.log(captured); };
  })(i));
}

fns[0](); // 0
fns[1](); // 1
fns[2](); // 2
```

The IIFE (Immediately Invoked Function Expression) creates a new function scope each iteration. The current value of `i` is passed in and frozen as the parameter `captured`; the inner function closes over `captured`, not `i`.

Both fixes work the same way — each iteration gets a distinct slot — which is the clearest possible demonstration that closures capture variable *slots*, not values.

---

## The Module and IIFE Pattern for Privacy

Before ES modules were available everywhere, the standard way to hide implementation details was to wrap a library in an IIFE and return only the public API:

```js
const counter = (function () {
  // everything declared here is private
  let _count = 0;
  let _step  = 1;

  function _validate(n) {
    if (typeof n !== 'number') throw new TypeError('step must be a number');
    return n;
  }

  // only the returned object is accessible to callers
  return {
    setStep(n) { _step = _validate(n); },
    increment() { _count += _step; },
    value()     { return _count; },
  };
})();

counter.increment();
counter.increment();
console.log(counter.value()); // 2
console.log(counter._count);  // undefined — not accessible
```

The IIFE runs once, creates an environment containing `_count`, `_step`, and `_validate`, and returns an object of closures. That environment is unreachable from outside — the returned methods are the only code that can touch it, so the private variables are effectively encapsulated.

ES modules achieve the same isolation at the file level without the IIFE boilerplate; the mechanism is identical — a lexical environment only the exported functions can reach.

---

## Factory Functions and Partial Application

A **factory function** is any function whose job is to produce other functions or objects with closure-captured configuration. `makeCounter` is one. Another pattern you will see constantly: **partial application**.

```js
function multiply(a, b) {
  return a * b;
}

function partial(fn, ...presetArgs) {
  return function (...laterArgs) {
    return fn(...presetArgs, ...laterArgs);
  };
}

const double = partial(multiply, 2);
const triple = partial(multiply, 3);

console.log(double(5));  // 10
console.log(triple(5));  // 15
console.log(double(triple(4))); // 24
```

Each call to `partial` produces a closure over `fn` and `presetArgs`. `double` and `triple` each carry a different `presetArgs` array in their backpacks. Nothing mutates this environment, but it is still a live retained environment, not a value snapshot.

---

## Pitfalls

### 1. Expecting capture-by-value

**Mistake:** Assuming a closure captures a variable's value at the moment the function is defined.

```js
let message = 'hello';
const greet = () => console.log(message);

message = 'goodbye';
greet(); // "goodbye", not "hello"
```

**Fix:** The backpack contains the *slot*, not a copy. If you need a snapshot, copy explicitly:

```js
const snapshot = message; // copy the value into a new slot
const greet = () => console.log(snapshot); // closes over snapshot, not message
```

---

### 2. The `var`-in-a-loop bug

**Mistake:** Using `var` inside a loop and closing over the loop variable.

```js
for (var i = 0; i < 5; i++) {
  setTimeout(() => console.log(i), 0);
}
// prints 5 five times
```

**Fix:** Use `let`. One new slot per iteration.

```js
for (let i = 0; i < 5; i++) {
  setTimeout(() => console.log(i), 0);
}
// prints 0 1 2 3 4
```

---

### 3. Unintentionally keeping large objects alive

**Mistake:** A closure that only needs one property of a large object retains the entire object.

```js
function process(bigData) {
  const id = bigData.id; // you only need this

  // but if you accidentally close over `bigData` instead of `id`...
  return function () {
    return bigData.id; // bigData (possibly megabytes) stays alive
  };
}
```

**Fix:** Extract only what you need into a local variable before creating the closure.

```js
function process(bigData) {
  const id = bigData.id;
  return function () { return id; }; // only `id` is retained
}
```

---

### 4. Shared state when you wanted independence

**Mistake:** Defining an object of functions outside a factory — all sharing one environment.

```js
// BUG: one shared environment for all instances
let count = 0;
const counter = {
  increment() { count++; },
  value()     { return count; },
};

// There is only one `count`. You cannot make independent counters.
```

**Fix:** Wrap in a factory function so each call creates a fresh environment.

```js
function makeCounter() {
  let count = 0;
  return {
    increment() { count++; },
    value()     { return count; },
  };
}
```

---

### 5. Forgetting that closures survive async callbacks

**Mistake:** Assuming a closure's state reflects the value at the time the async callback was registered.

```js
function fetchThenLog(url) {
  let status = 'pending';

  fetch(url).then(() => {
    status = 'done';
  });

  // This logs immediately — before fetch resolves
  console.log(status); // "pending"

  return () => console.log(status); // returns a closure
}

const check = fetchThenLog('/api/data');
// call check() after a delay and it will say "done"
```

This is not a bug — it is the mechanism working correctly. The closure sees *whichever value the slot holds at the moment the function is called*, so the returned function reports "pending" before the fetch resolves and "done" after.

---

## Terms Used

**Closure**
A function combined with its retained lexical environment — the `[[Environment]]` internal slot that keeps the surrounding scope alive as long as the function is reachable. Every function in JavaScript has one.

**Lexical environment**
The runtime record that maps each name in a scope to its storage slot, plus a reference to the outer lexical environment. Created fresh every time a block or function executes.

**Retained environment**
A lexical environment that has outlived the call that created it, kept alive by a closure's `[[Environment]]` reference.

**Capture by reference**
The behavior whereby a closure holds a live reference to a variable's storage slot, not a snapshot of its value at capture time. Mutating the variable after the closure is created is visible to the closure.

**Factory function**
A function whose purpose is to create and return other functions or objects, with the returned functions closing over configuration state local to the factory call.

**Partial application**
Creating a new function by pre-filling some of an existing function's arguments via a closure, deferring the remaining arguments to later calls.

**IIFE (Immediately Invoked Function Expression)**
A function defined and called in the same expression — `(function() { ... })()` — used to create a private scope. Historically used for module encapsulation before ES modules.

**Higher-order function**
A function that accepts a function as an argument, returns a function, or both. `once()`, `memoize()`, and `partial()` are all higher-order functions.

**`[[Environment]]`**
The internal (non-accessible from user code) slot on every function object that points to the lexical environment active when the function was created. It is the mechanical definition of "what a closure retains."

**Unbounded cache**
A memoization cache with no eviction policy — entries accumulate indefinitely. A memory risk for long-lived applications with large or diverse input spaces.

---

## Check yourself

1. A closure "captures" a variable. What exactly does it capture — and what does it *not* capture?
2. `makeCounter()` is called twice, producing `a` and `b`. Why don't they share state, mechanically?
3. Why does the `var`-in-a-loop version print the final value from every callback, and why does switching to `let` fix it?
4. Your `memoize()` wrapper has been running in a server for a month. What is growing, and what keeps the garbage collector from reclaiming it?
5. In the production-grade `once()`, why set `fn = null` after the first call?

<details><summary>Answers</summary>

1. It captures a live reference to the variable's **storage slot** (via the function's `[[Environment]]` pointer to the enclosing lexical environment). It does *not* capture a copy of the value — later mutations of the slot are visible to the closure.
2. Each call to `makeCounter` creates a **fresh lexical environment** with its own `current`/`start`/`step` slots. `a`'s methods point at one environment, `b`'s at another — two separate backpacks.
3. `var` is function-scoped, so the whole loop shares **one** `i` slot; every callback closes over that same slot, which holds the final value when the callbacks run. `let` creates a **new binding per iteration**, so each callback closes over its own slot.
4. The `Map` cache grows by one entry per unique argument. The wrapper function's `[[Environment]]` references the environment holding `cache`, so as long as the wrapper is reachable, the entire `Map` (and every cached result) is reachable too.
5. After the first call, `fn` is never needed again, but the closure would otherwise keep it — and everything *it* closes over — alive forever. Nulling the slot releases that reference so the GC can reclaim it.

</details>

---

## TL;DR

- A closure = a function + its `[[Environment]]` pointer to the lexical environment where it was created. Every JS function has one.
- Closures capture **slots, not values** — mutations after capture are visible.
- Functions created in the same call share one environment → shared private mutable state (the factory pattern: `makeCounter`).
- Each *call* to a factory creates a fresh environment → independent instances.
- The retained environment stays alive as long as the closure is reachable — the #1 source of JS memory leaks (unbounded caches, listener registries, accidentally-captured big objects).
- `var` in a loop = one shared slot (all callbacks see the final value); `let` = one slot per iteration. IIFE is the legacy fix.
- IIFE modules and ES modules both get privacy the same way: an environment only the exported closures can reach.
- `once()`, `memoize()`, `partial()` are higher-order functions built entirely on captured state; know exactly which slots each retains.

---

## Going Deeper

### What to study next

- **Prototype chain and `this` (L05 of this series).** Closures give you one pattern for encapsulation; prototypes give you another. Class syntax is prototypal delegation with syntactic sugar, and `this` is resolved by four binding rules at call time — not at definition time, which trips up everyone who has just mastered closures.

- **WeakRef and FinalizationRegistry.** If you want precise control over what a closure keeps alive, modern JavaScript exposes weak references. These are advanced; study them after you have a solid grip on how normal references work.

- **Functional programming patterns.** Closures are the foundation of currying, composition, and transducers. Once you can predict exactly what environment a function retains, you can chain and compose them confidently.

- **Memory profiling.** Open Chrome DevTools → Memory → take a Heap Snapshot before and after creating a batch of closures. You will see the retained environments as `(closure)` entries in the snapshot. This makes the abstract mechanism concrete.

### Bridge to the next rung

L05 covers **objects, the prototype chain, and `this`-binding.** Closures provide privacy and state by hiding variables in retained environments. The prototype system provides a different kind of sharing: objects that delegate property lookups to a shared prototype rather than copying methods onto every instance. When to use which is one of the most practically important design decisions in JavaScript. You are ready for it.
