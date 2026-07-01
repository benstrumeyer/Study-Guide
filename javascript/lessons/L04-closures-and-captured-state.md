# Closures and Captured State
> **Retained environments**: A closure is a function bundled with the lexical environment it was born in — the single most powerful idiom in JavaScript.

**Tier:** Novice  ·  **Lesson handle:** Implement three small utilities purely with closures — a counter factory, a `once()` wrapper that runs a function at most one time, and a `memoize()` for a pure unary function — then explain exactly what each retained environment holds and why it stays alive.

---

## Intuition

Picture a backpack.

When a function is defined, JavaScript lets it pack a backpack with every variable it can see at that moment — its own parameters, the local variables of any enclosing function, anything reachable from that scope. When the function later travels somewhere else — gets returned, stored in an array, passed as a callback — it carries that backpack with it. That backpack is the **closure**.

Here is the critical point that separates programmers who understand closures from those who merely use them: the backpack does not contain *copies* of those variables. It contains *live references* to the storage slots themselves. If the value inside a slot changes, the function sees the new value the next time it opens the backpack and reads it.

Consider a snack shop analogy. You hire a cashier (a function). On their first day you give them a key to the register drawer (a variable in an enclosing scope). They carry that key home with them every night. Whoever is still on shift and changes the cash in the drawer — the cashier will see the new balance tomorrow when they unlock it. The key is not a photograph of the money; it is the actual key.

This single idea — that inner functions hold live references to the variables of their surrounding scope — explains nearly every "surprising" closure behavior you will encounter.

---

## What's Actually Happening

### The lexical environment

Every time a block of code runs, the JavaScript engine creates a **lexical environment**: a record that maps every name declared in that scope to its current value, plus a reference to the outer lexical environment (forming the scope chain you studied in L03).

When a function object is created — not called, *created* — the engine attaches a `[[Environment]]` slot to it, pointing at the lexical environment that was active at the moment of creation. This internal slot is what the spec calls the function's **closure**. Every function in JavaScript has one; it is not optional.

```
outer call:
  Lexical Environment {
    count: 0          <-- the storage slot
    outer: global env
  }
    |
    +-- inner function [[Environment]] points here
```

When the inner function is returned and the outer call frame exits, you might expect those variables to be garbage-collected. They are not — because the inner function's `[[Environment]]` slot still points to that lexical environment. The garbage collector sees a live reference, so the record stays alive. The outer function's *call stack frame* is gone, but the *variable storage* remains.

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

`add5` carries an `[[Environment]]` that has `x = 5`. When you call `add5(3)`, the engine evaluates `x` by walking up the scope chain and finding it in that retained environment. The outer `makeAdder` frame is long gone; `x` is still there.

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

Both `increment` and `read` were created inside `makeMutable`, so they share the same `[[Environment]]`. They are looking at *the same `value` slot*. When `increment` changes it, `read` sees the new value. This is how closures create private, mutable state.

### The scope chain at work

A closure does not just retain the immediately-enclosing scope — it retains the entire chain.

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

`inner` can read `id` from `outer`'s environment and `tag` from the global environment because the chain is live all the way up.

### Memory lifetime

A closure keeps its entire retained environment alive as long as the function is reachable. If you store closures in long-lived data structures (module-level arrays, event listener registries, caches without eviction), every variable that was in scope when those closures were created stays in memory. This is not a bug — it is the mechanism — but it is the main reason closures are the most common source of JavaScript memory leaks.

---

## The Workflow (copy this)

Use this procedure any time you need stateful behavior without a class or a global:

1. **Identify the private state.** Write down what data needs to persist across calls and who is allowed to see it.

2. **Write an outer function that owns that state.** Declare the variables locally. They will not be accessible from outside.

3. **Write inner function(s) that read or mutate the state.** These automatically capture the outer environment.

4. **Return the inner function(s).** Return a single function if one operation is needed, or an object of functions if multiple operations share the same state.

5. **Call the outer function to instantiate.** Each call produces an independent closure with its own private environment.

6. **Explain what survives in the backpack.** For every closure you create, be able to say: "This function retains environment X, which contains variables A, B, C. It stays alive because this function is referenced by Y."

---

## Produce the Artifact

Below are three utilities to implement. Each skeleton compiles and runs; your job is to replace every `// TODO` with real code and then answer the "What does the closure retain?" question for each one in a comment.

### Utility 1: Counter factory

A counter factory returns an object with three methods that share private state. Each call to `makeCounter` must produce an *independent* counter — calling one must not affect another.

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

Each call to `makeCounter` creates a fresh lexical environment containing its own `current`, `start`, and `step` slots. The four returned methods all have their `[[Environment]]` pointing at *that specific call's* environment. `a` and `b` are independent because each invocation of `makeCounter` produced a separate environment — they are distinct backpacks.

---

### Utility 2: `once()`

`once` is a higher-order function: it accepts any function `fn` and returns a new function. The returned function will call `fn` the first time it is invoked and capture the return value. On every subsequent call it returns that cached return value without calling `fn` again.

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

The returned function retains an environment with three slots: `called` (a boolean), `result` (initially `undefined`, then the return value of `fn`), and `fn` itself (the original function reference). `fn` is captured because it was a parameter of `once` — parameters live in the same lexical environment as the function body's local declarations. As long as the returned wrapper is reachable anywhere, `fn`, `called`, and `result` all stay in memory.

A subtle point: after the first call, `fn` has done its job but it remains in memory because the closure still holds a reference to it. If `fn` is a large anonymous function or closes over a large data structure, this matters. A production-grade `once` might null out `fn` after first call:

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

Memoize wraps a *pure unary function* (one argument, no side effects, same input always gives the same output) and caches its results. The first call with a given argument runs `fn`; subsequent calls with the same argument return the cached value instantly.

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

The returned function retains an environment with two slots: `fn` and `cache`. The `Map` object lives on the heap; the closure holds a reference to it. Every unique argument you call the wrapper with adds one entry to that `Map`. The `Map` itself is never garbage-collected as long as the wrapper function is reachable, because the closure's environment references it, and the environment is referenced by the function's `[[Environment]]` slot.

This is the memory tradeoff of memoization: speed for memory. For a function called with many distinct inputs over a long-lived application, an unbounded memoize cache can grow without limit. Real memoization libraries add LRU eviction policies — but that is a concern for the caching layer, not the closure mechanism itself.

**Why `Map` instead of a plain object?**

A plain object `{}` would work for string and integer keys, but `Map` handles any key type correctly (objects, arrays, `null`, `undefined`) and has no inherited properties that could collide with input values like `"constructor"` or `"__proto__"`. Prefer `Map` as the default cache structure.

---

## Closures Over Loop Variables

This is the single most famous closure pitfall. It deserves its own section because the correct fix requires understanding the mechanism, not just the symptom.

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

Why? `var` is function-scoped, not block-scoped (you learned this in L03). There is exactly **one** `i` variable for the entire loop, and all three functions close over the same slot. By the time any of them runs, the loop has finished and that one slot holds `3`.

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

`let` in a `for` loop creates a *new binding* for `i` per iteration. Each iteration's block gets its own lexical environment with its own `i` slot. Each function closes over a different environment, so each sees a different value.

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

The IIFE (Immediately Invoked Function Expression) creates a new function scope on each iteration. The current value of `i` is passed as `captured` and frozen as a parameter in that scope. The inner function closes over `captured`, not over `i`, so each iteration's closure sees a different value.

Understanding why the broken version breaks — one slot, shared by all — and why both fixes work — each creating a distinct slot per iteration — is the clearest possible demonstration that closures capture variable *slots*, not values.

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

The IIFE runs once, creates a lexical environment containing `_count`, `_step`, and `_validate`, and returns an object of closures. Because the IIFE's environment is not accessible from outside — only the returned object is — those private variables are effectively encapsulated. The returned methods are the only code that can reach into that environment.

ES modules achieve the same isolation at the file level without the IIFE boilerplate, but the mechanism is identical: a lexical environment that only the exported functions can reach.

---

## Factory Functions and Partial Application

A **factory function** is any function whose job is to produce other functions or objects with closure-captured configuration. `makeCounter` above is one. Here is another pattern you will see constantly: **partial application**.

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

Each call to `partial` produces a closure over `fn` and `presetArgs`. `double` and `triple` are independent functions that each carry a different `presetArgs` array in their backpacks. The environment is read-only in this case — nothing mutates it — but it is still a live retained environment, not a value snapshot.

---

## Pitfalls

### 1. Expecting capture-by-value

**Mistake:** Assuming a closure captures the value of a variable at the moment the function is defined.

```js
let message = 'hello';
const greet = () => console.log(message);

message = 'goodbye';
greet(); // "goodbye", not "hello"
```

**Fix:** Remember — the backpack contains the *slot*, not a copy of the value. If you need a snapshot, copy explicitly:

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

**Mistake:** Returning multiple functions from one object literal defined outside a factory — all sharing the same single environment.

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

This is not necessarily a bug — it is the mechanism working correctly. But programmers who do not understand it expect the console.log to say "done" or expect the returned function to always say "pending." The closure sees *whichever value the slot holds at the moment the function is called*.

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

## Going Deeper

### What to study next

- **Prototype chain and `this` (L05 of this series).** Closures give you one pattern for encapsulation; prototypes give you another. Class syntax is prototypal delegation with syntactic sugar, and `this` is resolved by four binding rules at call time — not at definition time, which trips up everyone who has just mastered closures.

- **WeakRef and FinalizationRegistry.** If you want precise control over what a closure keeps alive, modern JavaScript exposes weak references. These are advanced; study them after you have a solid grip on how normal references work.

- **Functional programming patterns.** Closures are the foundation of currying, composition, and transducers. Once you can predict exactly what environment a function retains, you can chain and compose them confidently.

- **Memory profiling.** Open Chrome DevTools → Memory → take a Heap Snapshot before and after creating a batch of closures. You will see the retained environments as `(closure)` entries in the snapshot. This makes the abstract mechanism concrete.

### Bridge to the next rung

L05 covers **objects, the prototype chain, and `this`-binding.** You have just seen that closures provide privacy and state by hiding variables in retained environments. The prototype system provides a different kind of sharing: objects that delegate property lookups to a shared prototype object rather than copying methods onto every instance. The collision between these two models — and the question of *when to use which* — is one of the most practically important design decisions in JavaScript. You are ready for it.
