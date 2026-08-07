# JavaScript — Reference

> Original reference written to mirror the scope of this skill's lesson ladder. Authoritative source: MDN JavaScript Guide (https://developer.mozilla.org/en-US/docs/Web/JavaScript) and the ECMAScript spec (https://tc39.es/ecma262/).

## Values, types, and `typeof`

JavaScript has seven primitive types — `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, `null` — plus `object` (which includes arrays, functions, dates, etc.). Primitives are immutable and compared by value; objects are compared by reference.

`typeof` is the runtime type probe, but it has two famous quirks: `typeof null === "object"` (a 1995 bug now frozen by the spec) and `typeof function(){} === "function"` (functions are callable objects). For everything else `typeof` returns the expected tag. To distinguish object subtypes, reach for `Array.isArray()`, `instanceof`, or `Object.prototype.toString.call(x)` which yields strings like `"[object Date]"`.

`number` is an IEEE-754 double, so integers are exact only up to `Number.MAX_SAFE_INTEGER` (2^53 − 1). Beyond that, use `bigint` (`10n`). `0.1 + 0.2 !== 0.3` is the canonical floating-point gotcha — compare with an epsilon or use integer cents for money.

## Coercion, truthiness, and equality

There are two equality operators. `===` (strict) compares type and value with no conversion. `==` (loose) applies the abstract-equality coercion algorithm, which produces surprises (`"" == 0`, `null == undefined`, `[] == ""`). Rule of thumb: always use `===` except the one idiomatic case `x == null`, which is true for both `null` and `undefined`.

Falsy values are exactly: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. Everything else is truthy — including `"0"`, `"false"`, `[]`, and `{}`. The `??` (nullish coalescing) operator only falls through on `null`/`undefined`, unlike `||` which falls through on any falsy value; use `??` when `0` or `""` are valid inputs. Optional chaining `?.` short-circuits to `undefined` on a nullish reference.

## Scope, hoisting, and the TDZ

`var` is function-scoped and hoisted with an initial value of `undefined`. `let`/`const` are block-scoped and hoisted too, but live in the **Temporal Dead Zone** from the top of the block until their declaration — accessing them early throws `ReferenceError`. Function declarations are fully hoisted (callable before their line); function expressions are not.

Prefer `const` by default, `let` when reassignment is needed, and avoid `var`. `const` prevents rebinding the identifier, not mutation of the referenced object.

## Closures and captured state

A closure is a function plus the lexical environment it was created in. The function keeps a live reference to outer variables, not a snapshot — which is why the classic `for (var i…) setTimeout(...)` logs the final value of `i` repeatedly, while `let` creates a fresh binding per iteration. Closures power module privacy, memoization, currying, and React hooks' stale-closure pitfalls.

## Objects, prototypes, and `this`

Every object has an internal `[[Prototype]]` link (exposed via `Object.getPrototypeOf` / `__proto__`). Property lookups walk the prototype chain until found or `null`. `class` syntax is sugar over prototype-based inheritance.

`this` is determined by **call site**, not definition site: a bare call → `undefined` (strict) or global object; a method call `obj.fn()` → `obj`; `new Fn()` → the new instance; `fn.call/apply/bind` → the explicit value. Arrow functions have no own `this` — they capture it lexically, which is exactly why they're used for callbacks that must keep the surrounding `this`.

## Collections and iteration

Beyond arrays and plain objects, use `Map` (any key type, ordered, sized) and `Set` (unique values) for real collection work; `WeakMap`/`WeakSet` hold keys weakly so entries are GC-eligible when the key is otherwise unreachable. Iteration protocols: an object is *iterable* if it has `[Symbol.iterator]`; `for…of`, spread, and destructuring consume iterables. `for…in` walks enumerable string keys (including inherited ones) and is a frequent bug source for arrays — prefer `for…of` or array methods.

Know the array toolkit cold: `map/filter/reduce`, `find/findIndex/some/every`, `flat/flatMap`, `at` (negative indexing), and the immutable-by-default `toSorted/toReversed/toSpliced/with` (ES2023).

## The event loop and async control

JS is single-threaded with an event loop. The call stack runs to completion, then the runtime drains the **microtask queue** (Promise callbacks, `queueMicrotask`) fully, then takes **one macrotask** (timers, I/O, DOM events) and repeats. This is why a resolved Promise's `.then` runs before a `setTimeout(…, 0)`.

```mermaid
flowchart TD
    A[Run call stack to completion] --> B{Microtask queue empty?}
    B -- No --> C[Run next microtask<br/>Promise .then, queueMicrotask]
    C --> B
    B -- Yes --> D[Take ONE macrotask<br/>timer, I/O, DOM event]
    D --> A
```

**Microtasks drain completely between every macrotask — so Promise callbacks always beat `setTimeout(…, 0)`.**

Promises model a single future value with states pending → fulfilled/rejected. `async/await` is syntactic sugar over promises; `await` suspends the async function and schedules resumption as a microtask. Concurrency primitives: `Promise.all` (fail-fast, all results), `allSettled` (never rejects), `race` (first settle), `any` (first fulfillment). A common performance bug is awaiting in a loop sequentially when the calls are independent — collect promises and `await Promise.all`.

## Generators, iterators, and modules

Generator functions (`function*`) produce iterators via `yield`, enabling lazy sequences and cooperative pausing; they underpin many state-machine and streaming patterns. ES modules (`import`/`export`) are static, statically analyzable (enabling tree-shaking), strict-mode by default, and have live bindings — importers see later mutations of exported `let`s. They differ from CommonJS (`require`/`module.exports`), which is dynamic and value-copied.

## Errors, immutability, and robustness

Throw `Error` subclasses, not strings, so stack traces survive. Use `try/catch/finally`; remember `await`ed rejections are caught by surrounding `try/catch`. `Object.freeze` gives shallow immutability; structural sharing or libraries (Immer) handle deep cases. Defensive habits: validate at boundaries, fail loudly in dev, narrow types before use.

## Memory, GC, and the runtime model

V8 uses a generational, mark-and-sweep garbage collector: short-lived objects in a young generation collected cheaply, survivors promoted to an old generation. Leaks come from unintended retention — lingering closures, detached DOM nodes held by JS, growing global caches, and forgotten timers/listeners. Hidden classes and inline caches mean monomorphic property access (consistent object shapes) is far faster than polymorphic; initialize all fields in a constructor and avoid deleting properties on hot objects.
