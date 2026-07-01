# JavaScript — The Language Deeply: Dictionary

> Exhaustive alphabetically sorted glossary of JavaScript terms of art. Each entry is 1–3 sentences with a brief example where it clarifies. Accuracy note: qualitative descriptions are used for version-sensitive limits and sizes — verify current engine specs and docs.

---

## A

**Abstract equality** (`==`) — Equality operator that performs type coercion before comparing; `"5" == 5` is `true` because the string is converted to a number. The full algorithm is defined by the Abstract Equality Comparison spec steps and has many surprising edge cases. Prefer strict equality (`===`) unless you deliberately want coercion.

**Abstract operation** — A named algorithm described in the ECMAScript specification that is not directly callable in JS but is invoked internally (e.g., `ToPrimitive`, `ToNumber`, `ToString`). Understanding abstract operations explains why coercion behaves the way it does.

**Array exotic object** — An ordinary object that additionally keeps its `length` property in sync with the highest numeric index, making it behave like a list. Arrays are objects, not a separate type; `typeof [] === "object"`.

**Array.from** — Static method that creates a new array from any iterable or array-like object (has `length` and indexed properties). Accepts an optional mapping function: `Array.from({length: 3}, (_, i) => i)` yields `[0, 1, 2]`.

**async/await** — Syntactic sugar over promises that lets you write asynchronous code in a synchronous style. An `async` function always returns a promise; `await` pauses execution of that function until the awaited promise settles, without blocking the event loop.

**async generator** — A function declared `async function*` that combines generator and async semantics; it produces values over time by yielding promises, consumed with `for await...of`. Useful for streaming data sources such as paginated APIs or file reads.

**Autoboxing** — The implicit, temporary wrapping of a primitive value in its corresponding wrapper object when you access a property or method on it. `"hello".toUpperCase()` works because the engine momentarily boxes `"hello"` into a `String` object, calls the method, then discards the wrapper.

---

## B

**BigInt** — A built-in numeric type that can represent integers of arbitrary size, written with an `n` suffix (`9007199254740993n`). BigInt and `Number` cannot be mixed in arithmetic without explicit conversion; `1n + 1` throws a `TypeError`.

**Binding** — An association between an identifier (name) and a value within a scope; created by `var`, `let`, `const`, function declarations, parameters, and import statements. In ESM, exported bindings are live (see: live bindings).

**Block scope** — The scope created by a pair of curly braces `{}` (e.g., `if`, `for`, bare blocks); `let` and `const` are block-scoped, while `var` is not. Variables declared with `let`/`const` inside a block are inaccessible outside it.

---

## C

**Call stack** — A LIFO (last-in, first-out) data structure the JavaScript engine uses to track active function invocations; each call pushes a frame, each return pops one. A stack overflow occurs when recursion runs deep enough to exhaust the stack's capacity.

**call / apply / bind** — Three `Function.prototype` methods that explicitly set `this`. `call(thisArg, ...args)` invokes immediately with individual arguments; `apply(thisArg, argsArray)` invokes immediately with an array; `bind(thisArg, ...args)` returns a new, permanently bound function without calling it.

**Class** — Syntactic sugar introduced in ES2015 for the prototype-based inheritance pattern; `class Foo extends Bar {}` creates a constructor function `Foo` whose `prototype` inherits from `Bar.prototype`. Under the hood it is still prototypal delegation — classes do not introduce a new object model.

**Closure** — A function that retains a reference to its lexical environment even when invoked outside that environment. The closed-over variables stay alive as long as the closure itself is reachable, which is a common source of both power and memory leaks.

```js
function makeCounter() {
  let n = 0;
  return () => ++n;          // closes over `n`
}
const count = makeCounter();
count(); // 1
count(); // 2
```

**Coercion** — The automatic or explicit conversion of a value from one type to another. Implicit coercion is triggered by operators (`+`, `==`, template literals); explicit coercion uses `Number()`, `String()`, `Boolean()`, etc.

**CommonJS (CJS)** — The module system popularised by Node.js, using `require()` to load modules synchronously and `module.exports` / `exports` to expose values. CJS modules are evaluated at load time and exports are copied values, not live bindings (contrast: ESM).

**Computed property name** — A property key determined at runtime by an expression in square brackets: `{ [expr]: value }`. Useful for dynamically generating keys, e.g., `{ [Symbol.iterator]() {} }`.

**Concurrency** — JavaScript's execution model is single-threaded but concurrent in the sense that asynchronous work can overlap in perceived time via the event loop. True parallelism requires Web Workers or Worker Threads.

---

## D

**Dead zone** — See: temporal dead zone.

**Delegation** — JavaScript's inheritance mechanism: when you read a property not found on an object, the engine walks up the prototype chain to find it on a linked object. This is prototype-based delegation rather than class-based copying.

**Destructuring** — Syntax that extracts values from arrays or properties from objects into distinct variables in one expression. `const { a, b } = obj` and `const [x, y] = arr` are array and object destructuring respectively; defaults and renaming are supported.

**Dynamic import** — The expression `import(specifier)` that loads an ESM module asynchronously at runtime and returns a promise resolving to the module namespace object. Enables code-splitting and conditional loading that static `import` declarations cannot.

---

## E

**ECMAScript (ES)** — The specification that standardises JavaScript, published by ECMA International (TC39 committee). Version suffixes (ES5, ES2015/ES6, ES2020, etc.) indicate the year or version in which features were standardised.

**Engine** — The runtime that parses, compiles, and executes JavaScript source code (e.g., V8 in Chrome/Node, SpiderMonkey in Firefox, JavaScriptCore in Safari). Modern engines use JIT compilation, not pure interpretation.

**Enumerable** — A property descriptor attribute; when `enumerable: true` the property shows up in `for...in` loops and `Object.keys()`. Properties added normally are enumerable by default; those added via `Object.defineProperty` default to non-enumerable.

**Error.cause** — An optional second argument to the `Error` constructor (`new Error("msg", { cause: originalErr })`) that chains errors together for better diagnostic trails. Accessible as `err.cause`; standardised in ES2022.

**ESM (ECMAScript Modules)** — The official JavaScript module system using static `import`/`export` declarations. ESM modules are parsed before execution (enabling static analysis and tree-shaking), exports are live bindings, and top-level `await` is supported.

**Event loop** — The mechanism that continuously checks whether the call stack is empty and, if so, picks the next task from a queue to execute. It coordinates macrotasks, microtasks, I/O callbacks, and rendering in a single thread.

**Execution context** — The internal record the engine creates each time code runs; it holds the variable environment, lexical environment, and `this` binding for that invocation. The global execution context exists for the lifetime of the program.

---

## F

**Falsy** — A value that coerces to `false` in a boolean context. The complete falsy set is: `false`, `0`, `-0`, `0n`, `""` (empty string), `null`, `undefined`, and `NaN`. Everything else is truthy.

**FinalizationRegistry** — An object that lets you register a callback to be called after a target object has been garbage-collected. Useful for cleanup of external resources; the callback timing is non-deterministic and engine-dependent (do not rely on it for critical logic).

**Floating promise** — A promise that is created and not `await`ed or `.catch()`-ed; if it rejects, the rejection may go unhandled. This is a common async bug: `async function bad() { doAsyncThing(); }` — the returned promise is floating.

**for...of** — An iteration statement that consumes any iterable (arrays, strings, Maps, Sets, generators, etc.) by calling the iterable protocol. Contrast with `for...in`, which iterates over enumerable property keys (usually not what you want on arrays).

**Function declaration** — A `function foo() {}` statement that is fully hoisted: the name and the function body are available throughout the enclosing scope before the declaration line. Contrast with function expression, which is not hoisted.

**Function expression** — A function assigned to a variable: `const foo = function() {}`. The variable binding is hoisted (to `undefined` for `var`, or to the TDZ for `let`/`const`) but the function value is not assigned until that line executes.

---

## G

**Garbage collection (GC)** — Automatic memory management that reclaims memory occupied by objects no longer reachable from any root. JavaScript engines use various strategies (primarily mark-and-sweep) so you never call `free()` explicitly.

**Generator** — A function declared with `function*` that can pause its execution at each `yield` expression and resume later, producing a lazy sequence of values. Calling a generator function returns a generator object conforming to both the iterable and iterator protocols.

```js
function* range(n) {
  for (let i = 0; i < n; i++) yield i;
}
[...range(3)]; // [0, 1, 2]
```

**Getter / setter** — Accessor property descriptors that define `get` and/or `set` functions to be called when a property is read or written. Defined inline with `{ get prop() {} }` or via `Object.defineProperty`.

**Global object** — The top-level object whose properties are globally accessible; `window` in browsers, `global` in Node.js, `globalThis` in any modern environment. Variables declared with `var` at the top level become properties of the global object.

---

## H

**Hoisting** — The engine's behaviour of processing declarations before executing code in a scope. `var` declarations are hoisted and initialised to `undefined`; function declarations are hoisted and fully initialised; `let`/`const` are hoisted but not initialised (temporal dead zone).

---

## I

**IEEE 754** — The binary floating-point standard that JavaScript's `Number` type follows (double-precision 64-bit). This is why `0.1 + 0.2 !== 0.3` and why there is a maximum safe integer; always verify current spec docs for precise bit layouts.

**IIFE (Immediately Invoked Function Expression)** — A function expression that is called immediately after definition: `(function() { /* ... */ })()`. Historically used to create a local scope before block scoping existed; still occasionally useful for self-contained setup.

**Iterable protocol** — A contract an object fulfils by implementing `[Symbol.iterator]()` which returns an iterator object. Arrays, strings, Maps, Sets, generators, and NodeLists are built-in iterables; anything iterable can be used with `for...of`, spread, and destructuring.

**Iterator protocol** — A contract an object fulfils by implementing a `next()` method that returns `{ value, done }` objects. When `done` is `true`, iteration is complete. A generator object satisfies both the iterable and iterator protocols.

---

## L

**Lexical environment** — The internal data structure the engine uses to map identifiers to values within a given scope; each call to a function or entry into a block creates a new lexical environment linked to its outer (enclosing) one, forming the scope chain.

**Lexical scope (static scope)** — A scoping rule where the scope of a variable is determined by where it is written in the source code, not where functions are called. JavaScript is lexically scoped; closures capture their lexical environment.

**Live bindings** — In ESM, an exported name is a live binding: if the exporting module updates the variable, the importing module sees the new value immediately. This is the key difference from CommonJS, where `require()` copies the value at import time.

---

## M

**Macrotask (task)** — A unit of work picked from the task queue by the event loop (e.g., `setTimeout` callback, `setInterval` callback, I/O event, script evaluation). After each macrotask the engine drains the microtask queue before picking the next macrotask.

**Map** — A keyed collection that allows any value (including objects) as keys and preserves insertion order. Unlike plain objects, Maps do not conflate data keys with prototype properties, making them safer for arbitrary key-value storage.

**Mark-and-sweep** — The dominant garbage collection algorithm: the engine starts from root references, marks every reachable object, then sweeps away unmarked ones. Modern engines use generational and incremental variants to reduce pause times.

**Memory leak** — A situation where memory that is no longer needed remains reachable (and thus not collected) because a reference to it is unintentionally kept alive — common causes include global variables, forgotten event listeners, and closures holding stale references.

**Memoization** — A caching technique where the result of a pure function call is stored keyed by its arguments so repeated calls with the same inputs return the cached value without recomputation.

```js
function memoize(fn) {
  const cache = new Map();
  return (...args) => {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}
```

**Microtask** — A high-priority callback scheduled by promises (`.then`/`.catch`/`.finally`), `queueMicrotask()`, and `MutationObserver`; the microtask queue is fully drained after every task (and after each macrotask) before the event loop moves on. This is why promise callbacks always run before the next `setTimeout`.

**Module** — A self-contained unit of code with its own scope; top-level variables are not global. ESM modules are singletons: the same instance is shared across all importers.

---

## N

**NaN (Not-a-Number)** — A special `Number` value representing an invalid or indeterminate numeric result (e.g., `0/0`, `parseInt("x")`). Crucially, `NaN !== NaN` — it is the only value in JS not equal to itself; use `Number.isNaN()` to test for it reliably.

**Nullish coalescing** (`??`) — An operator that returns the right-hand side only when the left-hand side is `null` or `undefined` (not merely falsy). `0 ?? "default"` returns `0`; `null ?? "default"` returns `"default"`. Contrast with `||`, which triggers on any falsy value.

**Number** — The primary numeric type in JavaScript, a 64-bit IEEE 754 double-precision float that represents both integers and fractions. It has special values: `Infinity`, `-Infinity`, and `NaN`.

**Number.MAX_SAFE_INTEGER** — The largest integer that can be exactly represented without loss of precision in a 64-bit float. Integers beyond this value may not round-trip correctly; use `BigInt` for larger integers. Check current documentation for the exact value.

---

## O

**Object** — Any non-primitive value in JavaScript; a collection of key-value pairs (properties) with a prototype link. Functions, arrays, dates, maps, sets, and regular expressions are all objects.

**Object.create** — Creates a new object whose prototype is the provided argument: `Object.create(proto)`. Passing `null` creates a truly prototype-free dictionary object, useful to avoid prototype pollution.

**Object.freeze** — Makes an object shallowly immutable: existing properties cannot be added, removed, or reconfigured, and data properties cannot be written. Deeply nested objects are not frozen; use recursive freezing or `structuredClone` + freeze for deep immutability.

**Object.is** — A comparison function that behaves like `===` but handles two edge cases: `Object.is(NaN, NaN)` is `true` and `Object.is(0, -0)` is `false`. Use it when you need to distinguish these special numeric values.

**Optional chaining** (`?.`) — An operator that short-circuits to `undefined` if the left-hand side is `null` or `undefined` rather than throwing. `user?.address?.city` safely navigates a chain of potentially-absent properties.

---

## P

**Primitive** — One of the seven basic, immutable value types in JavaScript: `string`, `number`, `bigint`, `boolean`, `undefined`, `null`, and `symbol`. Primitives are passed and compared by value, not by reference.

**Promise** — An object representing the eventual completion (or failure) of an asynchronous operation; it can be in one of three states: pending, fulfilled, or rejected. Promises chain via `.then()` and `.catch()`, and are consumed with `async/await`.

**Promise.all** — Takes an iterable of promises and returns a promise that fulfils with an array of results when all input promises fulfil, or rejects immediately when any one rejects (fail-fast). Use `Promise.allSettled` when you want all outcomes regardless of failures.

**Promise.allSettled** — Returns a promise that fulfils with an array of outcome objects (`{ status, value }` or `{ status, reason }`) after all input promises settle, whether fulfilled or rejected.

**Promise.any** — Returns a promise that fulfils as soon as any of the input promises fulfils; rejects with an `AggregateError` only if all inputs reject.

**Promise.race** — Returns a promise that settles (fulfils or rejects) as soon as the first input promise settles, discarding the rest.

**Property descriptor** — An internal record describing a property's attributes. Data descriptors have `value` and `writable`; accessor descriptors have `get` and `set`. Both share `enumerable` and `configurable`. Inspected with `Object.getOwnPropertyDescriptor`.

**Prototype chain** — The linked list of objects connected via their internal `[[Prototype]]` slot (accessible as `__proto__` or via `Object.getPrototypeOf`). Property lookup walks this chain until the property is found or the chain ends at `null`.

---

## Q

**queueMicrotask** — A global function that schedules a callback in the microtask queue, identical in timing to a resolved promise `.then()` callback but without creating a promise object. Useful for deferring work to after the current synchronous code but before the next macrotask.

---

## R

**Reachability** — An object is reachable if it can be accessed via any chain of references starting from a root (global variables, the call stack, registers). Unreachable objects are eligible for garbage collection.

**Reference type** — Any non-primitive; objects are compared and assigned by reference (the memory address), not by value. Two objects with identical contents are not `===` equal unless they are literally the same object.

**Rest parameter** (`...args`) — A function parameter prefixed with `...` that collects all remaining arguments into a real array. Unlike the legacy `arguments` object, rest parameters work with arrow functions and can be destructured.

---

## S

**Scope** — The region of code where a binding is accessible. JavaScript has global scope, function scope (for `var`), and block scope (for `let`/`const`).

**Scope chain** — The nested series of lexical environments from the innermost scope outward to the global scope; identifier lookup walks this chain. Established at function definition time (not call time), making JavaScript lexically scoped.

**Set** — A collection of unique values in insertion order; adding a duplicate is a no-op. Provides O(1) `has`, `add`, and `delete` (hash-based). Unlike arrays, Sets do not support index access.

**Shadowing** — When a variable declared in an inner scope has the same name as one in an outer scope; the inner binding "shadows" the outer one within its scope. The outer binding still exists and is accessible outside the inner scope.

**Signed zero** — IEEE 754 has two zeros: `+0` and `-0`. They compare as equal with `===`, but `Object.is(0, -0)` is `false`. Division by signed zero produces `Infinity` or `-Infinity` respectively, which can silently affect calculations.

**Spread** (`...`) — Syntax that expands an iterable (in call expressions or array literals) or an object's own enumerable properties (in object literals). `[...a, ...b]` concatenates iterables; `{ ...a, ...b }` shallow-merges objects.

**strict equality** (`===`) — Equality operator that compares both value and type without coercion; `"5" === 5` is `false`. The only exception to reflexivity is `NaN === NaN`, which is `false`.

**strict mode** — An opt-in restricted subset of JavaScript enabled by `"use strict";` or automatically inside ES modules and classes. It eliminates silent errors (e.g., assigning to undeclared variables throws), disables legacy features, and improves optimisability.

**structuredClone** — A global function that deep-clones a value using the Structured Clone Algorithm, handling many built-in types (Date, Map, Set, ArrayBuffer, etc.) that `JSON.parse(JSON.stringify(...))` cannot. It does not clone functions or prototype chains.

**Structural sharing** — An immutability optimisation where new data structures share unchanged portions of the old structure rather than copying everything. Not a built-in JS language feature, but used by immutable data libraries (e.g., Immer, Immutable.js) to keep cloning cheap.

**Symbol** — A primitive type where every `Symbol()` call produces a guaranteed-unique value, usable as an object property key that cannot collide with string keys. Well-known symbols (e.g., `Symbol.iterator`, `Symbol.toPrimitive`) customise built-in language behaviours.

**Symbol.iterator** — The well-known symbol used as the key for the method that makes an object iterable. `obj[Symbol.iterator]()` must return an iterator. Built-in iterables (Array, String, Map, Set) implement this method.

**Symbol.toPrimitive** — A well-known symbol; a method on an object keyed by this symbol is called by the engine during coercion (via `ToPrimitive`), receiving a `hint` argument (`"number"`, `"string"`, or `"default"`) so the object can control how it converts itself.

---

## T

**Temporal dead zone (TDZ)** — The period between entering a block scope and the `let`/`const` declaration being evaluated; accessing the binding during this period throws a `ReferenceError`. The name refers to the fact that the binding is technically registered (hoisted) but not yet initialised.

**this-binding** — The value of the `this` keyword inside a function; determined differently depending on how the function is called. Regular functions get their `this` from the call site; arrow functions inherit `this` from their enclosing lexical scope. `call`, `apply`, and `bind` override it.

**Top-level await** — The ability to use `await` at the top level of an ES module (outside any `async` function). The module is treated as implicitly async; importing modules wait for the dependency's top-level awaits to settle before proceeding.

**ToPrimitive** — An abstract operation the engine invokes to convert an object to a primitive. It first checks for `Symbol.toPrimitive`; otherwise tries `valueOf()` then `toString()` (or the reverse order depending on the hint: `"string"` checks `toString` first).

**try/catch/finally** — JavaScript's exception-handling construct. Code in `try` runs normally; if it throws, control jumps to `catch` (which receives the error). `finally` always runs regardless of whether an exception was thrown or caught, and even if `try` or `catch` returns.

**truthiness** — A value is truthy if it coerces to `true` in a boolean context. Every value is truthy except the eight falsy values. Used implicitly by `if`, `||`, `&&`, `!`, and the ternary `?:`.

**typeof** — A unary operator that returns a string identifying a value's type: `"undefined"`, `"boolean"`, `"number"`, `"bigint"`, `"string"`, `"symbol"`, `"function"`, or `"object"`. Notable quirk: `typeof null === "object"` (a historical bug, not intended semantics).

---

## U

**undefined** — The primitive value automatically assigned to declared-but-uninitialised variables, missing function parameters, and absent object properties. Also the explicit return value of functions that return nothing. Not the same as `null`, which is an explicit empty-object reference.

**Unhandled rejection** — A promise that rejects and has no `.catch()` handler or `await` in a `try/catch`. Modern runtimes emit an `unhandledRejection` event (Node) or a console warning (browsers) and may terminate the process in future Node versions.

---

## V

**Value vs reference** — Primitive values are stored and copied by value; two variables holding `42` are completely independent. Object values (objects, arrays, functions) are stored by reference; assigning an object to another variable copies the reference (pointer), so both variables see mutations.

**var** — The pre-ES2015 variable declaration keyword; function-scoped (or global-scoped), hoisted and initialised to `undefined`, and not block-scoped. Re-declaration in the same scope is silently allowed. Avoid in modern code; use `let` or `const` instead.

---

## W

**WeakMap** — A Map variant where keys must be objects and key-value pairs are held weakly: if the key object has no other references, the pair can be garbage-collected. Not iterable and has no `size`; useful for private data or caches keyed by object identity.

**WeakRef** — Holds a weak reference to an object: calling `.deref()` returns the object if it is still alive, or `undefined` if it has been collected. Useful for optional caches; the object must be kept alive by other strong references if needed.

**WeakSet** — A Set variant where values must be objects and are held weakly. Not iterable; useful for tagging objects (e.g., "has this DOM node been processed?") without preventing garbage collection.

**Wrapper object** — The object form of a primitive type, created explicitly with `new String("x")`, `new Number(1)`, or `new Boolean(true)`. Nearly always a mistake to use explicitly; the engine creates transient wrapper objects automatically during autoboxing. `typeof new String("x") === "object"`.

---

## Y

**yield** — The keyword used inside a `function*` generator to pause execution and emit a value to the consumer. `yield expr` pauses and sends `expr`; the generator resumes when `.next(resumeValue)` is called, and `resumeValue` becomes the result of the `yield` expression inside the generator.

**yield*** — Delegates iteration to another iterable or generator, forwarding all its values to the outer generator's consumer. `yield* [1, 2, 3]` is equivalent to yielding each element individually.

---

*Last updated: 2026-06-14. Verify engine-specific behaviour and spec-precise limits against MDN and the current ECMAScript specification.*
