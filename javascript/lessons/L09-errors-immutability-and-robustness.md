# L09 — Errors, Immutability, and Defensive Robustness

> **Fragile vs. production-grade**: Code that breaks loudly and predictably, with state that cannot be mutated out from under you, is the difference between software that survives contact with the real world and software that fails mysteriously at 3 a.m.

**Tier:** Expert  ·  **Lesson handle:** Design a small typed-error hierarchy (`ValidationError`, `NetworkError`) using `cause` to chain origins, write a wrapper that converts both thrown and rejected failures into a consistent result, and produce a freeze-vs-const demo proving why `Object.freeze` is shallow and how to do a safe immutable nested update.

---

## Intuition

Picture a hospital operating room. Two things are non-negotiable:

1. **When something goes wrong, everyone hears about it immediately and precisely.** Not a vague "problem occurred" but "patient O2 saturation dropped below 90 — check the ventilator." The signal is typed, specific, and carries context about what caused it.

2. **The surgical tray is set once and stays set.** Nobody swaps out instruments mid-surgery, so every hand reaching in gets exactly what it expects.

JavaScript's error system and immutability tools are your versions of these two guarantees. Without them: errors are strings caught by some try/catch three levels up with no idea what actually failed, and objects are quietly mutated by a function you thought was a pure reader. With them: typed, chainable errors that carry full causal history, and values that are structurally locked so change always produces a new copy you can inspect.

This is not defensive programming as bureaucracy. It is defensive programming as *precision engineering* — the minimum mechanism that makes failures loud and state trustworthy.

---

## What's actually happening

### The Error object and its subclass protocol

Every JavaScript runtime provides `Error` as a constructor. When you `throw new Error("oops")`, the engine captures a stack trace on `.stack` and stores your message in `.message`. The `.name` property defaults to `"Error"`.

Subclassing `Error` is the standard way to introduce typed errors:

```js
class ValidationError extends Error {
  constructor(message, options) {
    super(message, options);
    this.name = "ValidationError";
  }
}
```

Two details matter here.

**You must set `this.name` explicitly.** The prototype chain gives you `ValidationError.prototype.name === "Error"` unless you override it. Without the assignment, `instanceof` works but `.name` lies.

**The `options` object (specifically `options.cause`) is the ES2022 error cause mechanism.** When you pass `{ cause: originalError }` to `super()`, the original error is stored on `this.cause`. This is the key to causal chaining — you can wrap a low-level failure in a domain-level error without discarding the original stack trace.

```js
try {
  JSON.parse(rawInput);
} catch (parseError) {
  throw new ValidationError("Invalid JSON in request body", { cause: parseError });
}
```

Now the caller catches a `ValidationError` and can inspect `.cause` to find the original `SyntaxError` with its own stack. No information is lost.

### throw / try / catch / finally — the actual control flow

`throw` is a statement. You can throw anything — a string, a number, an object literal — but you should always throw an `Error` instance because only `Error` instances carry stack traces.

`try/catch/finally` behaves like most languages with one critical wrinkle: **`finally` always runs, even when the `try` block returns.** A `return` inside `finally` *replaces* any value being returned from `try` or `catch`:

```js
function example() {
  try {
    return 1;
  } finally {
    return 2; // caller gets 2, not 1
  }
}
```

This is almost never what you want. Use `finally` for cleanup side-effects (closing handles, releasing locks) — never for producing return values.

`catch` receives whatever was thrown. If it cannot handle the error, re-throw it:

```js
try {
  await doSomething();
} catch (err) {
  if (err instanceof NetworkError) {
    // handle it
  } else {
    throw err; // not my problem, propagate
  }
}
```

Re-throwing is not an antipattern — it is the correct behavior when a catch block encounters an error type it does not own.

### Synchronous vs asynchronous error propagation

Synchronous throws bubble up the call stack frame by frame until caught. If nothing catches them, they terminate the current execution and (in browsers) surface as an uncaught exception.

`async` functions transform their internal throws into rejected promises. This is the key model shift: **in async land, errors travel as rejected promises, not as thrown exceptions.** `await` reverses this: it re-throws the rejection reason back into synchronous-looking control flow inside the async function.

```mermaid
flowchart TD
    A[Error occurs] --> B{Inside async function?}
    B -- no --> C[Sync throw unwinds call stack]
    C --> D{Caught by try/catch?}
    D -- yes --> E[Handler runs]
    D -- no --> F[Uncaught exception → window.onerror / uncaughtException]
    B -- yes --> G[Throw becomes rejected promise]
    G --> H{Awaited or .catch attached?}
    H -- yes, awaited --> I[await re-throws into caller's try/catch]
    I --> D
    H -- no --> J[Unhandled rejection → unhandledrejection event / Node kills process]
```

**Caption: the same error travels two different roads — sync throws unwind the stack, async throws become rejections, and `await` is the bridge that turns a rejection back into a throw.**

```js
async function fetchUser(id) {
  const res = await fetch(`/users/${id}`); // rejects on network failure
  if (!res.ok) throw new NetworkError(`HTTP ${res.status}`, { cause: res });
  return res.json();
}
```

If the caller uses `await fetchUser(id)` without a try/catch, the rejection propagates up to the next async boundary or becomes an unhandled rejection.

> **Common misconception:** `try/catch` around a call that *returns a promise* does not catch the rejection unless you `await` it inside the `try`. `try { fetchUser(id); } catch (e) {}` catches nothing — the promise rejects later, outside the block.

**Unhandled promise rejections** are a distinct runtime signal. Browsers fire an `unhandledrejection` event on `window`; Node.js fires `process.on('unhandledRejection', ...)`. In current versions of Node.js, an unhandled rejection terminates the process by default. Treat missing rejection handlers as bugs in the same category as missing catch blocks.

### The result pattern — converting failures to values

A powerful technique from functional programming is to make functions return a discriminated union — either a success value or an error — rather than throwing. Callers then pattern-match on the shape instead of wrapping every call in try/catch.

```js
// Either { ok: true, value: T } or { ok: false, error: Error }
async function safeCall(fn) {
  try {
    const value = await fn();
    return { ok: true, value };
  } catch (err) {
    return { ok: false, error: err instanceof Error ? err : new Error(String(err)) };
  }
}
```

This wrapper normalizes both synchronous throws and async rejections into the same shape. The caller never has to reason about which kind of failure happened — it just checks `result.ok`.

### const bindings vs frozen values

This is one of the most reliably misunderstood things in JavaScript.

`const` creates a binding that cannot be reassigned. It says nothing about the value itself:

```js
const user = { name: "Alice" };
user.name = "Bob"; // perfectly legal — the binding is const, the object is not
user = {};         // TypeError — cannot reassign a const binding
```

> **Common misconception:** `const` makes a value immutable. It only locks the *variable name* to the object; the object's properties remain fully mutable unless you freeze them.

`Object.freeze()` makes an object non-extensible and marks all own properties as non-writable and non-configurable. Assignments to frozen properties silently fail in sloppy mode and throw a `TypeError` in strict mode.

**But `Object.freeze` is shallow.** It only freezes the immediate properties of the object. Nested objects are not frozen:

```js
const config = Object.freeze({
  server: { host: "localhost", port: 3000 },
  timeout: 5000,
});

config.timeout = 9999;       // silently fails (or throws in strict mode)
config.server.host = "evil"; // succeeds — config.server is a separate unfrozen object
```

This is the trap. Shallow freeze gives a false sense of security for nested data. To achieve deep immutability you must either recursively freeze (risky with shared references) or adopt a structural-sharing approach where every update produces a new frozen object rather than mutating in place.

### Structural sharing for immutable updates

The idiomatic JavaScript approach is **spread + freeze**:

```js
function updateConfig(config, serverUpdates) {
  return Object.freeze({
    ...config,
    server: Object.freeze({ ...config.server, ...serverUpdates }),
  });
}

const config1 = Object.freeze({
  server: Object.freeze({ host: "localhost", port: 3000 }),
  timeout: 5000,
});

const config2 = updateConfig(config1, { port: 4000 });

console.log(config1.server.port); // 3000 — unchanged
console.log(config2.server.port); // 4000 — new object
```

The original object is never touched. For large nested objects, unmodified sub-trees are genuinely shared by reference — only the path you changed is copied:

```mermaid
graph TD
    C1[config1] --> S1[server v1<br/>port: 3000]
    C1 --> T[timeout: 5000]
    C2[config2] --> S2[server v2<br/>port: 4000]
    C2 -.shares unchanged parts.-> T
    S1 -.copied, not mutated.-> S2
```

**Caption: an immutable update copies only the changed path — everything else is shared by reference, so updates are cheap and the old version stays intact.**

`structuredClone()` is available in modern runtimes and produces a deep copy of most serializable values. It is useful when you need to hand a mutable working copy to code that expects to own its input, then freeze the result when you get it back.

### Fail-fast vs. recover

**Fail-fast** means detecting an invariant violation as early as possible and throwing rather than continuing with corrupt state. A function that receives `null` when it expects an object should throw immediately rather than propagate `null` until it causes a confusing TypeError five calls later.

```js
function processOrder(order) {
  if (!order || typeof order !== "object") {
    throw new ValidationError("processOrder: order must be a non-null object");
  }
  if (!order.id) {
    throw new ValidationError("processOrder: order.id is required");
  }
  // ... proceed knowing order is valid
}
```

**Recovery** is the deliberate decision to catch a known failure mode and continue with a fallback. Not all errors should crash the program — a failed network request for a user avatar should produce a default icon, not terminate a session.

The discipline is in deciding which errors are recoverable at which call site. Rule of thumb: **recover at the boundary of a feature or user action, not deep inside utilities**. Utilities should fail-fast and let the feature boundary decide whether to retry, fallback, or propagate to the user.

### Error boundaries in async code

In long-running servers and browser applications, you need a top-level handler that catches everything the lower layers failed to handle:

```js
// Node.js — last-resort handlers
process.on("uncaughtException", (err) => {
  logger.fatal({ err }, "Uncaught exception — shutting down");
  process.exit(1);
});

process.on("unhandledRejection", (reason) => {
  logger.fatal({ reason }, "Unhandled promise rejection — shutting down");
  process.exit(1);
});
```

These are **not** the primary error handling mechanism. They are the fire extinguisher on the wall — you hope never to use them, but their presence means a missed catch somewhere produces a clear crash log instead of silent data corruption.

---

## The workflow (copy this)

**Step 1 — Design your error taxonomy before writing handlers.**

List the distinct failure categories your feature can produce. Give each a class name. Ask: does the caller need to distinguish these types at runtime? If yes, each needs its own class. If a caller will treat them all the same way, a single class with a `.code` field may suffice.

**Step 2 — Create base and leaf classes.**

```js
class AppError extends Error {
  constructor(message, options) {
    super(message, options);
    this.name = "AppError";
  }
}

class ValidationError extends AppError {
  constructor(message, options) {
    super(message, options);
    this.name = "ValidationError";
    this.statusCode = 400;
  }
}

class NetworkError extends AppError {
  constructor(message, options) {
    super(message, options);
    this.name = "NetworkError";
    this.statusCode = 502;
  }
}
```

**Step 3 — Always chain causes.**

When catching a low-level error and re-wrapping it, pass the original as `cause`:

```js
catch (err) {
  throw new NetworkError("Failed to reach payments API", { cause: err });
}
```

**Step 4 — Write a `safeCall` wrapper for consistency.**

```js
async function safeCall(fn) {
  try {
    const value = await fn();
    return { ok: true, value };
  } catch (err) {
    const error = err instanceof Error ? err : new Error(String(err));
    return { ok: false, error };
  }
}
```

Use it at feature boundaries. Deep inside utilities, keep throwing.

**Step 5 — Apply `Object.freeze` at the right layer.**

Freeze configuration and constants when they are created. For domain objects that change, use update functions that return new frozen copies:

```js
const DEFAULTS = Object.freeze({
  retries: 3,
  timeout: 5000,
});

function withRetries(n, base = DEFAULTS) {
  return Object.freeze({ ...base, retries: n });
}
```

**Step 6 — Add top-level unhandled-rejection handlers in entry points.**

In every Node.js entry point, add `process.on("unhandledRejection", ...)`. In browsers, add `window.addEventListener("unhandledrejection", ...)`.

**Step 7 — Verify your error hierarchy with `instanceof`.**

```js
const e = new ValidationError("bad input");
console.assert(e instanceof ValidationError); // true
console.assert(e instanceof AppError);        // true — inheritance works
console.assert(e instanceof Error);           // true
console.assert(e.name === "ValidationError"); // true — explicit assignment works
```

---

## Produce the artifact

Below is the full skeleton. Fill in the `// TODO` sections, run it in Node.js or a browser console, and verify each assertion passes.

```js
"use strict"; // must be the first statement — freeze violations below will throw

// ─── 1. Error taxonomy ───────────────────────────────────────────────────────

class AppError extends Error {
  constructor(message, options) {
    super(message, options);
    this.name = "AppError";
  }
}

class ValidationError extends AppError {
  constructor(message, options) {
    super(message, options);
    this.name = "ValidationError";
    this.statusCode = 400;
  }
}

class NetworkError extends AppError {
  constructor(message, options) {
    super(message, options);
    this.name = "NetworkError";
    this.statusCode = 502;
  }
}

// ─── 2. Cause chaining demo ───────────────────────────────────────────────────

function parseUserInput(raw) {
  try {
    return JSON.parse(raw);
  } catch (err) {
    // TODO: throw a ValidationError with message "Invalid JSON in user input"
    //       and cause: err
    throw new ValidationError("Invalid JSON in user input", { cause: err });
  }
}

// Verify cause chaining
try {
  parseUserInput("not json");
} catch (err) {
  console.assert(err instanceof ValidationError, "should be ValidationError");
  console.assert(err.cause instanceof SyntaxError, "cause should be SyntaxError");
  console.assert(err.name === "ValidationError", "name should be ValidationError");
  console.log("Cause chain: ", err.message, "←", err.cause.message);
}

// ─── 3. safeCall wrapper ─────────────────────────────────────────────────────

async function safeCall(fn) {
  // TODO: wrap fn() in try/catch, return { ok: true, value } or { ok: false, error }
  // Handle both sync throws and async rejections.
  // Normalize non-Error throws into Error instances.
  try {
    const value = await fn();
    return { ok: true, value };
  } catch (err) {
    const error = err instanceof Error ? err : new Error(String(err));
    return { ok: false, error };
  }
}

// Simulated async operation that rejects
async function fetchData(id) {
  if (id < 0) throw new NetworkError(`No resource at id ${id}`);
  return { id, payload: "some data" };
}

(async () => {
  const good = await safeCall(() => fetchData(1));
  console.assert(good.ok === true, "good call should succeed");
  console.assert(good.value.id === 1, "should have correct id");

  const bad = await safeCall(() => fetchData(-1));
  console.assert(bad.ok === false, "bad call should fail");
  console.assert(bad.error instanceof NetworkError, "error should be NetworkError");
  console.log("safeCall bad result:", bad.error.message);

  // Non-Error throw (e.g. a string)
  const ugly = await safeCall(() => { throw "string throw"; });
  console.assert(ugly.ok === false, "ugly call should fail");
  console.assert(ugly.error instanceof Error, "non-Error throw normalized to Error");
  console.log("Normalized throw:", ugly.error.message);
})();

// ─── 4. freeze vs const demo ─────────────────────────────────────────────────

const CONFIG = Object.freeze({
  server: { host: "localhost", port: 3000 }, // NOT frozen — nested object
  timeout: 5000,
});

// Prove const does not freeze
const user = { name: "Alice" };
user.name = "Bob"; // allowed — const only locks the binding
console.assert(user.name === "Bob", "const does not prevent property mutation");

// Prove freeze is shallow
CONFIG.server.host = "hacked"; // succeeds — nested object is not frozen
console.assert(CONFIG.server.host === "hacked", "shallow freeze: nested object is mutable");

// Prove top-level is frozen (throws because of the top-of-file "use strict")
try {
  CONFIG.timeout = 9999;
} catch (e) {
  console.assert(e instanceof TypeError, "top-level freeze throws in strict mode");
  console.log("Caught freeze violation:", e.message);
}

// ─── 5. Safe immutable nested update ─────────────────────────────────────────

function deepFreezeConfig(config) {
  return Object.freeze({
    ...config,
    server: Object.freeze({ ...config.server }),
  });
}

const BASE_CONFIG = deepFreezeConfig({ server: { host: "localhost", port: 3000 }, timeout: 5000 });

function updateServerPort(config, newPort) {
  // TODO: return a new deepFrozen config with server.port replaced, no mutation
  return deepFreezeConfig({
    ...config,
    server: { ...config.server, port: newPort },
  });
}

const CONFIG_V2 = updateServerPort(BASE_CONFIG, 4000);

console.assert(BASE_CONFIG.server.port === 3000, "original unchanged");
console.assert(CONFIG_V2.server.port === 4000, "new config has updated port");
console.assert(BASE_CONFIG !== CONFIG_V2, "new object produced");

// Verify CONFIG_V2 is frozen
try {
  CONFIG_V2.timeout = 0;
} catch (e) {
  console.log("CONFIG_V2 correctly frozen:", e.message);
}

console.log("All assertions passed.");
```

**What you have built:**

- A three-level error class hierarchy (`Error → AppError → ValidationError/NetworkError`) with explicit `.name` and `.cause` chaining.
- A `safeCall` async wrapper that normalizes every failure mode — sync throw, async rejection, and non-Error throw — into one consistent `{ ok, value/error }` shape.
- A demonstration that `const` locks a binding while `Object.freeze` locks properties shallowly, and that nested objects require explicit freeze.
- An `updateServerPort` utility that produces new frozen objects rather than mutating, proving structural sharing.

---

## Pitfalls

### Pitfall 1 — Forgetting to set `this.name` in subclasses

**Symptom:** `err.name` returns `"Error"` even for `ValidationError` instances.

**Cause:** `Error.prototype.name` is `"Error"`. Subclass prototypes inherit this unless you set it.

**Fix:** Always set `this.name = "ValidationError"` (or the appropriate class name) in the constructor body after `super()`.

---

### Pitfall 2 — Catching everything and hiding errors

```js
try {
  doComplexThing();
} catch (err) {
  // silently swallow
}
```

**Symptom:** Code silently continues in a corrupt state. Bugs are invisible.

**Fix:** Only catch errors you can meaningfully handle at that call site. Re-throw anything else. A `console.error` without a re-throw is usually a bug.

---

### Pitfall 3 — Using `finally` to return a value

**Symptom:** Callers always receive the `finally` return value regardless of `try/catch` outcome.

**Fix:** Use `finally` only for side-effects (closing resources, decrementing counters). Never `return` from a `finally` block.

---

### Pitfall 4 — Assuming `const` means immutable

```js
const settings = { debug: false };
settings.debug = true; // this works
```

**Fix:** If you need the value to be immutable, `Object.freeze(settings)` at creation time. `const` alone is insufficient.

---

### Pitfall 5 — Trusting `Object.freeze` for nested objects

```js
const cfg = Object.freeze({ db: { url: "prod.db" } });
cfg.db.url = "localhost"; // this works — db is not frozen
```

**Symptom:** "Immutable" config gets silently modified.

**Fix:** Deep-freeze all nested objects, or use an update-function pattern that produces new frozen copies at every level.

---

### Pitfall 6 — Missing unhandled-rejection handlers in Node.js

**Symptom:** A rejected promise with no `.catch()` produces no visible error in development, but silently corrupts data or hangs a request in production. In current Node.js, it will terminate the process — which is better than silent corruption, but still a surprise.

**Fix:** Wire up `process.on("unhandledRejection", ...)` in every entry point. Treat an unhandled rejection as a bug on the same level as an uncaught exception.

---

### Pitfall 7 — Throwing non-Error values

```js
throw "something went wrong"; // no stack trace, no instanceof check
throw { code: 42 };           // no stack trace
```

**Fix:** Always `throw new SomeErrorClass(...)`. The `safeCall` wrapper in this lesson normalizes non-Error throws into `Error` instances, but the stack information is already lost by the time normalization happens.

---

### Pitfall 8 — Swallowing `cause` when re-wrapping errors

```js
catch (err) {
  throw new NetworkError("fetch failed"); // cause lost
}
```

**Symptom:** The outer error has no `.cause`, so you cannot find the original failure.

**Fix:** Always pass `{ cause: err }` when wrapping:

```js
catch (err) {
  throw new NetworkError("fetch failed", { cause: err });
}
```

---

### Pitfall 9 — Deep-freezing objects with shared references

If two parts of your state share a reference to the same nested object, deep-freezing from one side freezes it for both. Freezing a shared object is usually fine — immutability is the goal — but deep-freezing objects you do not own (e.g., objects returned by third-party libraries) can cause unexpected `TypeError`s elsewhere.

**Fix:** Deep-freeze only objects you own and control. For shared data, use structural sharing (spread into new frozen objects) rather than freezing in place.

---

## Terms used

**`Error` subclass** — A class that extends `Error` to produce a typed, named error object. Requires explicit `this.name` assignment and calling `super(message, options)`.

**`cause`** — A property on `Error` instances (ES2022) that holds the original error that caused this one. Set via `new Error("msg", { cause: originalErr })`. Enables causal chaining without losing stack traces.

**`throw`** — The statement that interrupts normal execution and begins unwinding the call stack looking for a `catch` block. Should always throw an `Error` instance.

**`try / catch / finally`** — The synchronous exception-handling construct. `catch` receives the thrown value. `finally` runs unconditionally and should never produce a return value.

**unhandled rejection** — A rejected promise that has no `.catch()` or `try/catch` around its `await`. Fires `unhandledRejection` on `process` in Node.js and `unhandledrejection` on `window` in browsers.

**result pattern** — A convention of returning `{ ok: true, value }` or `{ ok: false, error }` instead of throwing, so callers use pattern-matching instead of try/catch. Normalizes sync and async failure into one shape.

**fail-fast** — The practice of throwing immediately upon detecting an invariant violation rather than continuing with invalid state. Produces errors that are close in time and space to the root cause.

**`const` binding** — A variable declaration that prevents *reassignment* of the identifier. Does not make the referenced value immutable.

**`Object.freeze()`** — A runtime operation that makes an object's own properties non-writable and non-configurable, and prevents new property addition. Freeze is **shallow** — nested objects are unaffected.

**shallow immutability** — Immutability that applies only to the top-level properties of an object, not to nested values.

**deep immutability** — Immutability that applies recursively to all nested objects. Achieved by recursively calling `Object.freeze`, or by using an update function that produces new frozen copies at every level.

**structural sharing** — Producing a new immutable object by spreading unchanged parts and overriding only what changed. The unchanged sub-trees are shared by reference rather than copied, making updates efficient.

**`structuredClone()`** — A built-in runtime function that produces a deep copy of most serializable values (not functions, not DOM nodes). Useful for producing a mutable working copy before re-freezing.

**error boundary** — A top-level handler that catches any error not handled by lower layers. In Node.js: `process.on("uncaughtException")` and `process.on("unhandledRejection")`. In browsers: `window.onerror` and `window.addEventListener("unhandledrejection")`.

---

## Check yourself

1. You catch a `SyntaxError` from `JSON.parse` and want to throw a `ValidationError` instead, without losing the original stack. What exactly do you pass, and where does the original error end up?
2. Why does `err.name` return `"Error"` for a subclass that forgot one line in its constructor — and what is that line?
3. `const cfg = Object.freeze({ db: { url: "prod" } })` — which of these succeed: `cfg = {}`, `cfg.timeout = 1`, `cfg.db.url = "x"`? Why?
4. `try { fetchUser(1); } catch (e) { ... }` — the fetch rejects but the catch never runs. Why, and what is the fix?
5. Where should you recover from errors, and where should you fail fast?

<details><summary>Answers</summary>

1. Pass `{ cause: originalError }` as the second argument to the error constructor: `throw new ValidationError("Invalid JSON", { cause: err })`. The original error is stored on the new error's `.cause` property, with its own stack intact.
2. `Error.prototype.name` is `"Error"` and subclass prototypes inherit it. The missing line is `this.name = "ValidationError";` in the constructor after `super()`.
3. `cfg = {}` throws (const binding cannot be reassigned). `cfg.timeout = 1` fails — silently in sloppy mode, `TypeError` in strict mode — because the top level is frozen. `cfg.db.url = "x"` **succeeds** because `Object.freeze` is shallow; `cfg.db` is a separate unfrozen object.
4. `fetchUser` returns a promise; without `await`, the rejection happens after the `try` block has already exited, so it becomes an unhandled rejection. Fix: `await fetchUser(1)` inside the `try` (in an async function), or attach `.catch()`.
5. Recover at feature/user-action boundaries (retry, fallback, message to user). Fail fast deep inside utilities — throw immediately on invariant violations and let the boundary decide.

</details>

---

## TL;DR

- Subclass `Error` for typed errors; always set `this.name` explicitly and call `super(message, options)`.
- Chain origins with ES2022 `{ cause: err }` — wrap low-level failures in domain errors without losing the original stack.
- Only throw `Error` instances; strings and object literals carry no stack trace.
- `finally` always runs and its `return` overrides `try`/`catch` returns — use it for cleanup only.
- Async functions convert throws into rejected promises; `await` converts rejections back into throws. `try/catch` only catches a rejection if you `await` inside the block.
- Unhandled rejections kill the Node.js process by default — wire `process.on("unhandledRejection")` / `window` `unhandledrejection` in every entry point as a last resort, not primary handling.
- The result pattern (`{ ok: true, value } | { ok: false, error }`) via a `safeCall` wrapper normalizes all failure modes at feature boundaries; utilities should keep throwing (fail-fast).
- `const` locks the binding, not the value; `Object.freeze` locks properties but is **shallow** — nested objects stay mutable.
- Immutable updates: spread + freeze at every changed level; unchanged sub-trees are shared by reference (structural sharing). `structuredClone()` gives a deep mutable copy when needed.
- Deep-freeze only objects you own; recover at boundaries, fail fast in utilities.
