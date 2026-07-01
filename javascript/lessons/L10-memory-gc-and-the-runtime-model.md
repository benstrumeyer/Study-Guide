# Memory, Garbage Collection, and the Runtime Model
> **Reason about the runtime**: Understand how values live and die in memory, where numeric precision silently fails, and how every prior rung of this ladder connects to the engine beneath the code.

**Tier:** Master  ·  **Lesson handle:** Diagnose a leaking module — identify the retaining reference (closure, timer, or listener holding objects alive), fix it with proper teardown or a weak reference, and explain the reachability that caused it; alongside, write a money/precision helper that avoids floating-point error and justifies BigInt vs Number for given ranges.

---

## Intuition

Imagine a city where every building is a JavaScript value. The city has a maintenance crew — the garbage collector — whose only job is to demolish buildings that nobody can reach anymore. Their rule is brutally simple: if there is no road from the city center (your running code, global scope, the call stack) to a building, that building gets torn down. It does not matter how long the building has been standing, how expensive it was to construct, or whether it once mattered. Unreachable means gone.

Most of the time this works perfectly. You create an object, use it, stop referencing it, and the maintenance crew quietly reclaims the space. You never think about it.

Memory leaks happen when a road exists that you forgot about. A closure you created to handle a one-time event still holds a reference to a large data structure. A `setInterval` you registered to poll an API never gets cleared, so the callback — and everything the callback closes over — stays pinned in memory forever. A DOM node gets removed from the page but a JavaScript object still holds a pointer to it, keeping the entire subtree alive in the engine's heap.

The numbers problem is quieter but just as real. JavaScript uses 64-bit floating-point (IEEE 754 double precision) for all ordinary numbers. That format has 53 bits of significand, which means it cannot represent every integer above a certain threshold, and it cannot represent most decimal fractions exactly. `0.1 + 0.2` is not `0.3`. This is not a JavaScript bug — it is the fundamental trade-off of binary floating point. The engine is doing exactly what the spec says. You just need to know when that matters and what to do about it.

This lesson makes both of these invisible layers visible.

---

## What's actually happening

### The heap, the stack, and the call stack

The JavaScript engine manages two primary memory regions:

**The call stack** holds stack frames — one frame per active function call. Each frame contains the function's local variables (primitive values are stored directly in the frame), its arguments, and the return address. The stack is fast, bounded, and automatic: when a function returns, its frame is popped and that memory is immediately reclaimed. Stack overflow (the actual error, not just the website) happens when you push frames faster than you pop them — typically runaway recursion.

**The heap** holds everything that outlives a single function call: objects, arrays, closures, strings (in most engines), and function objects themselves. The heap is larger, slower to allocate from, and requires active management. This is where garbage collection lives.

Primitives — `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint` — are value types. When you copy them, you get an independent copy. Objects (including arrays, functions, and closures) are reference types: a variable holds a pointer to a location on the heap, not the value itself. This distinction from L1 now has a concrete substrate: two variables pointing to the same object are two pointers to the same heap address.

### Reachability and mark-and-sweep

Modern JavaScript engines use a family of algorithms collectively called **mark-and-sweep**. The collector starts from a set of **GC roots** — the global object, the current call stack, any active closures, running web workers — and traverses every reference it can follow. Every reachable object gets marked. After the traversal, anything not marked is swept (freed).

The key insight: an object is alive if and only if there is a chain of references from a GC root to it. Break every chain and the object becomes eligible for collection. The collector does not care what the object contains, only whether it is reachable.

**Generational collection** is an optimization on top of this. The heap is divided into a young generation (nursery) and an old generation. New objects are allocated in the nursery. Most objects die young — the nursery is collected frequently and cheaply. Objects that survive several collections are promoted to the old generation, which is collected less frequently. This matches the empirical observation (the "generational hypothesis") that most allocations are short-lived.

V8 (Node.js and Chrome) implements this as Scavenger for the young generation and Mark-Compact (with concurrent and incremental phases to reduce pauses) for the old generation. The exact algorithm details and pause characteristics change with engine versions — consult current V8 or SpiderMonkey release notes for specifics rather than relying on any fixed numbers here.

### The classic leak sources

**1. Lingering closures**

A closure captures its entire surrounding lexical environment (L4). If a callback captures a large object and that callback is stored somewhere long-lived, the large object cannot be collected even if nothing else references it.

```js
function createProcessor() {
  const hugeDataset = loadMillionRows(); // large allocation
  const summary = summarize(hugeDataset); // small result

  // BUG: the closure captures hugeDataset, not just summary
  return function process(item) {
    return applyRules(item, hugeDataset);
  };
}
```

If `process` is the only thing you needed and `hugeDataset` was just a lookup table you built once, the fix is to make the closure not capture the full dataset:

```js
function createProcessor() {
  const hugeDataset = loadMillionRows();
  const rules = buildRuleIndex(hugeDataset); // derive what you actually need
  // hugeDataset is now unreferenced after this function returns

  return function process(item) {
    return applyRules(item, rules); // closure captures only rules
  };
}
```

**2. Forgotten timers**

`setInterval` (and `setTimeout` with recurring re-registration) keeps its callback — and everything the callback closes over — alive until the interval is cleared.

```js
// BUG: interval never cleared; callback and its closure live forever
class Dashboard {
  constructor(dataSource) {
    this.data = dataSource;
    setInterval(() => {
      this.render(this.data.fetch());
    }, 1000);
  }
}
```

Fix: store the timer ID and expose a teardown method.

```js
class Dashboard {
  constructor(dataSource) {
    this.data = dataSource;
    this._intervalId = setInterval(() => {
      this.render(this.data.fetch());
    }, 1000);
  }

  destroy() {
    clearInterval(this._intervalId);
  }
}
```

**3. Forgotten event listeners**

Adding a listener to a long-lived target (the `window`, a global event bus, a DOM node that outlives a component) without removing it when the subscriber goes away is a classic leak in both browser and Node.js code.

```js
// BUG: listener holds reference to the component forever
class Modal {
  constructor() {
    this.handleKey = (e) => { if (e.key === 'Escape') this.close(); };
    window.addEventListener('keydown', this.handleKey);
  }
}
// Even after modal is "gone" from the UI, the listener keeps it alive
```

Fix: remove the listener on teardown, or use `{ once: true }` for one-shot listeners.

```js
class Modal {
  constructor() {
    this.handleKey = (e) => { if (e.key === 'Escape') this.close(); };
    window.addEventListener('keydown', this.handleKey);
  }

  destroy() {
    window.removeEventListener('keydown', this.handleKey);
  }
}
```

**4. Detached DOM nodes**

When a DOM subtree is removed from the document but a JavaScript variable still holds a reference to a node in that subtree, the entire subtree stays alive in the heap — detached from the live document but still reachable through your variable.

```js
let cachedList = document.getElementById('items'); // holds the DOM node
document.body.removeChild(cachedList);             // detached from document
// cachedList still references the node; GC cannot collect it
cachedList = null;                                 // now it can be collected
```

Browser DevTools memory profilers show detached DOM trees explicitly — this is one of the most actionable things you can see in a heap snapshot.

**5. Unbounded caches (growing global maps)**

A cache that grows without a bound is a slow leak. Every entry you add is a reference that keeps its value alive.

```js
const cache = new Map(); // lives as long as the module

function getUser(id) {
  if (!cache.has(id)) {
    cache.set(id, fetchUser(id)); // never evicted
  }
  return cache.get(id);
}
```

Strategies: bounded LRU cache, time-based expiration, or — if cache keys are objects whose lifetimes already track what you want — WeakMap.

### WeakMap, WeakSet, WeakRef, and FinalizationRegistry

These four APIs exist precisely to hold references that do not count for reachability.

**WeakMap** holds key-value pairs where the key must be an object. If the key object becomes unreachable through all other references, the entry (key and value) can be collected — the WeakMap itself does not prevent it. WeakMap is non-iterable by design: you cannot enumerate its contents, because doing so could observe GC behavior, which is non-deterministic.

```js
const metadata = new WeakMap();

function annotate(obj, info) {
  metadata.set(obj, info); // does NOT keep obj alive
}

function getAnnotation(obj) {
  return metadata.get(obj);
}
// When obj is collected, its entry in metadata disappears automatically
```

This pattern is ideal for attaching private data to objects you do not own (or to avoid symbol collisions on objects you do own). It was the original motivation for the private fields proposal.

**WeakSet** is the same idea without values: a set of objects where membership does not prevent collection. Useful for "have I seen this object before" checks without keeping objects alive.

```js
const processed = new WeakSet();

function processOnce(obj) {
  if (processed.has(obj)) return;
  processed.add(obj);
  doWork(obj);
}
```

**WeakRef** lets you hold a weak reference to an object and dereference it with `.deref()`, which returns the object if it is still alive or `undefined` if it has been collected.

```js
let target = { data: 'expensive' };
const ref = new WeakRef(target);

target = null; // remove strong reference

// Later:
const obj = ref.deref();
if (obj) {
  // still alive
  use(obj);
} else {
  // collected; rebuild or skip
}
```

`WeakRef` is an escape hatch for caches and registries where you want "use this if it's still around, but don't keep it alive for me." It is not a substitute for proper lifecycle management — the timing of collection is engine-specific and not guaranteed to happen at any particular moment.

**FinalizationRegistry** lets you register a callback to be called after an object is collected, with a cleanup token you supply.

```js
const registry = new FinalizationRegistry((token) => {
  console.log(`Object with token "${token}" was collected`);
  cleanupExternalResource(token);
});

let expensive = acquireResource('db-connection');
registry.register(expensive, 'db-connection');

expensive = null; // now eligible for collection; callback fires eventually
```

The spec explicitly warns that finalization callbacks may fire late, may not fire at all in short-lived programs, and must not be relied upon for correctness. Use them for opportunistic cleanup of external resources (file handles, WebGL textures, native memory) as a safety net, not as a primary lifecycle mechanism.

### IEEE 754 and floating-point reality

JavaScript's `Number` type is a 64-bit IEEE 754 double-precision float. Every number you write — `1`, `3.14`, `1000000` — is stored in this format.

The format allocates 1 bit for sign, 11 bits for exponent, and 52 bits for the fractional part of the significand (with one implicit leading bit, giving 53 bits of precision total). This means:

- Any integer up to 2^53 - 1 (accessible as `Number.MAX_SAFE_INTEGER`) can be represented exactly.
- Integers beyond that threshold may not be representable exactly — successive representable values may be more than 1 apart.
- Most decimal fractions cannot be represented exactly in binary. `0.1` in binary is a repeating fraction, just as `1/3` is a repeating decimal. The closest representable double to `0.1` plus the closest representable double to `0.2` does not equal the closest representable double to `0.3`.

```js
console.log(0.1 + 0.2);           // 0.30000000000000004
console.log(0.1 + 0.2 === 0.3);   // false

console.log(Number.MAX_SAFE_INTEGER);         // 9007199254740991
console.log(Number.MAX_SAFE_INTEGER + 1);     // 9007199254740992
console.log(Number.MAX_SAFE_INTEGER + 2);     // 9007199254740992 (same!)
```

The `Number.EPSILON` constant is the smallest difference between 1 and the next representable double. It is often used for approximate equality comparisons, though its correct use requires care:

```js
function nearlyEqual(a, b, epsilon = Number.EPSILON) {
  return Math.abs(a - b) <= epsilon * Math.max(Math.abs(a), Math.abs(b));
}
```

**For money and financial calculations**, the standard approach is to work in the smallest unit of currency as an integer (cents, pence, satoshis) rather than in decimal fractions.

```js
// WRONG: floating-point error compounds
const price = 1.10;
const tax = price * 0.08;
const total = price + tax; // 1.1880000000000002

// RIGHT: work in cents
const priceCents = 110;
const taxCents = Math.round(priceCents * 0.08); // 9
const totalCents = priceCents + taxCents;        // 119
const display = (totalCents / 100).toFixed(2);   // "1.19"
```

**BigInt** (`7n`, `BigInt(7)`) is an arbitrary-precision integer type introduced in ES2020. It can represent integers of any size, with no upper bound (beyond available memory). It cannot represent fractions.

When to use each:

| Scenario | Use |
|---|---|
| Ordinary arithmetic, coordinates, indices | `Number` |
| Integer within 2^53 - 1 | `Number` (safe) |
| Integer beyond 2^53 - 1 (crypto IDs, database row IDs from 64-bit DBs, blockchain values) | `BigInt` |
| Money/financial amounts | Integer `Number` (cents) or `BigInt` (for very large values) |
| Fractional math where precision matters | Scale to integers; avoid float arithmetic |

BigInt and Number cannot be mixed in arithmetic without explicit conversion, which is by design — it forces you to make a conscious choice at the boundary.

```js
const big = 9007199254740993n; // precise, no rounding
const normal = 42;

// big + normal        // TypeError: Cannot mix BigInt and other types
// big + BigInt(normal) // OK: 9007199254741035n
```

### Synthesizing the prior rungs

Every lesson in this ladder feeds into how you reason about memory and correctness at the master level:

- **L1 (values and types)**: Primitives are copied by value; objects are copied by reference. At the engine level, "by reference" means "two pointers to the same heap address." Mutation through one is visible through the other because they point to the same memory.
- **L2 (coercion)**: Implicit coercions create temporary allocations — short-lived strings, wrapper objects — which is why they are fast in practice (they die in the nursery) but still have cost.
- **L3 (scope/hoisting)**: A variable that is in scope is reachable. Module-level `const` declarations create references that live for the lifetime of the module — they never go out of scope, so anything they point to never becomes collectible.
- **L4 (closures)**: A closure keeps its enclosing environment alive. Every captured variable in that environment is a reference. If a closure is long-lived (stored in an event listener, a timer, a module-level map), everything it captures is long-lived.
- **L5 (prototypes and `this`)**: Class instances hold a reference to their prototype. The prototype is shared, so it does not multiply the cost — but instance properties (including methods stored as own properties) each hold their references per-instance.
- **L6 (collections and iteration)**: `Map` and `Set` hold strong references to their keys and values. `WeakMap` and `WeakSet` hold weak references to keys. This is not academic — choosing the right collection determines whether objects can be collected.
- **L7 (event loop)**: Pending promises and scheduled tasks are GC roots. An unresolved promise that closes over a large object keeps that object alive until the promise settles. Microtask queues that never drain create the same problem.
- **L8 (generators and modules)**: A suspended generator holds its entire frame — all local variables — alive until it is either exhausted or garbage-collected. Module-level state is effectively permanent for the lifetime of the runtime.
- **L9 (errors and immutability)**: Frozen objects (from L9's immutability patterns) are still reachable through the same reference rules. Freezing an object does not affect its GC eligibility. Error objects with `.cause` chains retain references to every chained error — keep error chains short for long-lived logging systems.

---

## The workflow (copy this)

**Goal:** Diagnose a simulated leaking module, fix the leak, then write and validate a precision-safe money helper.

### Phase 1 — Find the leak

1. **Read the module** and list every place a callback, timer, or listener is registered. Ask for each: "What does this callback close over? Where is this registration stored? Is there a corresponding teardown?"

2. **Trace reachability manually.** Starting from the module's exports or the global object, draw (on paper or in comments) the reference chain to each long-lived allocation. If a large object is reachable only through a closure that is reachable through a timer that is never cleared — you found the leak.

3. **Identify the retaining reference.** Name it precisely: "The `setInterval` callback on line 14 closes over `this`, which holds `this.cache`, which grows without bound."

4. **Choose the fix:**
   - Timer/listener: add explicit teardown (clear the interval, remove the listener).
   - Closure capturing too much: derive and capture only what you need.
   - Growing map as a cache: replace strong `Map` entries with `WeakMap` keys (if the keys are objects), add an eviction policy, or cap the size.
   - Detached DOM nodes: null out the reference after removal.

5. **Verify the fix** by confirming that after teardown, no reference chain from any GC root reaches the previously-leaked objects.

### Phase 2 — Write the money helper

1. **Decide on representation.** For most currencies, work in the smallest denomination (integer cents). For values that might exceed `Number.MAX_SAFE_INTEGER` (very large financial values), use `BigInt`.

2. **Write `parseMoney(str)`** that converts a user-facing decimal string (e.g., `"12.49"`) to integer cents without using floating-point arithmetic. The trick: split on the decimal point and assemble the integer directly from the string parts.

3. **Write `formatMoney(cents)`** that converts integer cents back to a formatted string.

4. **Write arithmetic helpers** (`addMoney`, `multiplyMoney`) that operate on the integer representation. For multiplication by a floating-point rate (e.g., a tax rate), round at the very end.

5. **Write tests** covering: `0.1 + 0.2` in cents, large values near `MAX_SAFE_INTEGER`, rounding of fractional cents.

---

## Produce the artifact

Below is the skeleton. Fill in every `// TODO` before considering the lesson done.

```js
// ─── PART A: Leaking module — find and fix ────────────────────────────────────

/**
 * LEAKING VERSION — identify every leak, then produce a fixed version below.
 *
 * This module simulates a live data widget. It:
 *   1. Polls a data source on an interval.
 *   2. Listens to window resize events.
 *   3. Caches every result it has ever seen.
 *
 * Find all three leak sources. For each, name:
 *   - The retaining reference (what keeps the object alive)
 *   - What object is being kept alive longer than necessary
 *   - The fix
 */
class DataWidget {
  constructor(dataSource) {
    this.dataSource = dataSource;
    this.results = []; // grows forever — never trimmed

    // Leak 1: timer
    setInterval(() => {
      const data = this.dataSource.fetch();
      this.results.push(data);
      this.render(data);
    }, 500);

    // Leak 2: listener
    this.onResize = () => this.render(this.results.at(-1));
    window.addEventListener('resize', this.onResize);
  }

  render(data) {
    // pretend this updates the DOM
    console.log('render', data);
  }
}

// Leak 3: unbounded module-level cache
const widgetCache = new Map();
function getOrCreateWidget(id, dataSource) {
  if (!widgetCache.has(id)) {
    widgetCache.set(id, new DataWidget(dataSource));
  }
  return widgetCache.get(id);
}


// ─── FIXED VERSION ────────────────────────────────────────────────────────────

class DataWidgetFixed {
  constructor(dataSource, { maxResults = 100 } = {}) {
    this.dataSource = dataSource;
    this.maxResults = maxResults;
    this.results = [];

    // TODO: store timer ID so it can be cleared
    this._timerId = null;

    // TODO: register the interval, store the ID
    // this._timerId = setInterval(...)

    // TODO: store the bound handler and register the listener
    this._onResize = null;
    // this._onResize = () => ...
    // window.addEventListener(...)
  }

  render(data) {
    console.log('render', data);
  }

  destroy() {
    // TODO: clear the interval
    // TODO: remove the event listener
    // After this returns, no GC roots should point to this instance
    // through the timer or the listener.
  }
}

// TODO: replace widgetCache Map with a WeakMap (if keys are objects)
// or add an explicit remove(id) method that also calls widget.destroy().
const widgetCacheFixed = new Map();
function getOrCreateWidgetFixed(id, dataSource) {
  // TODO
}
function removeWidget(id) {
  // TODO: destroy and remove from cache
}


// ─── PART B: Precision-safe money helper ─────────────────────────────────────

/**
 * Converts a decimal string like "12.49" to integer cents (1249).
 * Must not use parseFloat or floating-point arithmetic.
 */
function parseMoney(str) {
  // TODO
  // Hint: split on '.', pad or truncate the fractional part to 2 digits,
  // then combine as an integer string and call parseInt.
}

/**
 * Formats integer cents (1249) as a string ("12.49").
 */
function formatMoney(cents) {
  // TODO
}

/**
 * Adds two cent amounts. Both must be integers.
 */
function addMoney(a, b) {
  // TODO
}

/**
 * Multiplies a cent amount by a rate (e.g., 1.08 for tax),
 * returning a rounded integer cent result.
 */
function multiplyMoney(cents, rate) {
  // TODO
}

// ─── TESTS ────────────────────────────────────────────────────────────────────

function assertEqual(label, actual, expected) {
  const pass = actual === expected;
  console.log(`${pass ? 'PASS' : 'FAIL'} ${label}`);
  if (!pass) console.log(`  expected: ${expected}, got: ${actual}`);
}

// parseMoney
assertEqual('parseMoney "0.10"',    parseMoney('0.10'),   10);
assertEqual('parseMoney "0.20"',    parseMoney('0.20'),   20);
assertEqual('parseMoney "1.99"',    parseMoney('1.99'),  199);
assertEqual('parseMoney "100.00"',  parseMoney('100.00'), 10000);
assertEqual('parseMoney "0.01"',    parseMoney('0.01'),    1);

// addMoney — this is where 0.1 + 0.2 === 0.3 must hold
assertEqual('0.10 + 0.20 = 0.30',
  addMoney(parseMoney('0.10'), parseMoney('0.20')),
  parseMoney('0.30')
); // must be true — integers, no float error

// formatMoney
assertEqual('formatMoney 199',   formatMoney(199),   '1.99');
assertEqual('formatMoney 10',    formatMoney(10),    '0.10');
assertEqual('formatMoney 10000', formatMoney(10000), '100.00');

// multiplyMoney — tax
const price = parseMoney('10.00'); // 1000 cents
assertEqual('10.00 * 1.08 rounds to 1080',
  multiplyMoney(price, 1.08), 1080
);

// BigInt boundary awareness
console.log('\n--- BigInt boundary ---');
console.log('MAX_SAFE_INTEGER:', Number.MAX_SAFE_INTEGER);
console.log('MAX_SAFE_INTEGER + 1 === MAX_SAFE_INTEGER + 2 (float):',
  Number.MAX_SAFE_INTEGER + 1 === Number.MAX_SAFE_INTEGER + 2
); // true — loss of precision
const big = BigInt(Number.MAX_SAFE_INTEGER);
console.log('BigInt preserves:',
  big + 1n === big + 2n
); // false — BigInt is exact
```

### Reference solution (read only after attempting)

```js
// parseMoney
function parseMoney(str) {
  const [whole, frac = ''] = str.split('.');
  const paddedFrac = frac.padEnd(2, '0').slice(0, 2);
  return parseInt(whole + paddedFrac, 10);
}

// formatMoney
function formatMoney(cents) {
  const whole = Math.floor(Math.abs(cents) / 100);
  const frac = String(Math.abs(cents) % 100).padStart(2, '0');
  return (cents < 0 ? '-' : '') + whole + '.' + frac;
}

// addMoney
function addMoney(a, b) { return a + b; }

// multiplyMoney
function multiplyMoney(cents, rate) {
  return Math.round(cents * rate);
}

// DataWidgetFixed
class DataWidgetFixed {
  constructor(dataSource, { maxResults = 100 } = {}) {
    this.dataSource = dataSource;
    this.maxResults = maxResults;
    this.results = [];

    this._timerId = setInterval(() => {
      const data = this.dataSource.fetch();
      if (this.results.length >= this.maxResults) this.results.shift();
      this.results.push(data);
      this.render(data);
    }, 500);

    this._onResize = () => this.render(this.results.at(-1));
    window.addEventListener('resize', this._onResize);
  }

  render(data) { console.log('render', data); }

  destroy() {
    clearInterval(this._timerId);
    window.removeEventListener('resize', this._onResize);
  }
}

const widgetCacheFixed = new Map();
function getOrCreateWidgetFixed(id, dataSource) {
  if (!widgetCacheFixed.has(id)) {
    widgetCacheFixed.set(id, new DataWidgetFixed(dataSource));
  }
  return widgetCacheFixed.get(id);
}
function removeWidget(id) {
  const widget = widgetCacheFixed.get(id);
  if (widget) {
    widget.destroy();
    widgetCacheFixed.delete(id);
  }
}
```

---

## Pitfalls

### Pitfall 1: Assuming GC is immediate

**Mistake:** Setting a reference to `null` and expecting the object to disappear right away, then being surprised by heap snapshots that still show it.

**Fix:** GC is non-deterministic. Setting a reference to `null` makes the object *eligible* for collection; when it is actually collected depends on the engine's scheduling. In tests, you cannot assert on GC timing. In production, you observe the effect over time through heap trends, not point-in-time snapshots immediately after nulling.

### Pitfall 2: WeakMap does not help if keys are primitives

**Mistake:** Trying to use a `WeakMap` with string or number keys.

```js
const m = new WeakMap();
m.set('hello', 42); // TypeError: Invalid value used as weak map key
```

**Fix:** WeakMap keys must be objects (or registered symbols). If your keys are strings (like user IDs), a regular `Map` with an explicit eviction strategy is the right tool.

### Pitfall 3: WeakRef.deref() returning undefined at unpredictable times

**Mistake:** Using `WeakRef` and not checking `.deref()` for `undefined`, treating the result as always present.

```js
const ref = new WeakRef(expensiveObj);
// later...
ref.deref().doSomething(); // TypeError if object was collected
```

**Fix:** Always guard with `const obj = ref.deref(); if (obj) { ... }`. Never assume a WeakRef is still alive.

### Pitfall 4: Comparing floats with ===

**Mistake:** Writing `result === 0.3` after floating-point arithmetic.

**Fix:** Either work in integers (for money) or use an epsilon comparison (for geometry, physics). The naive `Math.abs(a - b) < Number.EPSILON` fails for large numbers; the relative comparison in the lesson is more robust.

### Pitfall 5: Mixing BigInt and Number silently

**Mistake:** Forgetting that BigInt and Number cannot be mixed; expecting implicit coercion.

```js
const total = 9007199254740993n + 1; // TypeError — not a silent coercion
```

**Fix:** Convert explicitly at the boundary: `BigInt(x)` to promote a Number, or `Number(x)` to demote a BigInt (with awareness that demoting a large BigInt loses precision).

### Pitfall 6: FinalizationRegistry for correctness

**Mistake:** Using `FinalizationRegistry` as the primary mechanism to release a resource, assuming it will always fire promptly.

**Fix:** Use explicit `destroy()` / `close()` / `dispose()` methods as your primary lifecycle mechanism. `FinalizationRegistry` is a backup for the case where a caller forgot to call destroy — it should not be relied upon for timely or guaranteed cleanup.

### Pitfall 7: Module-level constants as accidental long-lived caches

**Mistake:** Writing a module-level `Map` or array as a "convenience cache" without thinking about its lifetime.

```js
// At module top level:
const recentUsers = [];
export function trackUser(u) { recentUsers.push(u); } // grows forever
```

**Fix:** Either bound the data structure (`recentUsers.length > 1000 && recentUsers.shift()`), expose a clear mechanism, use a WeakRef-based cache, or reconsider whether module-level state is the right scope at all.

### Pitfall 8: parseInt("0.30" * 100) for money parsing

**Mistake:** Multiplying a parsed float by 100 to get cents.

```js
Math.round(parseFloat('0.10') * 100) // 10 — seems fine
Math.round(parseFloat('1.005') * 100) // 100 instead of 101 — wrong
```

The float error has already been introduced by `parseFloat`. Fix: parse the string directly without going through float, as shown in `parseMoney` above.

---

## Terms used

**Heap** — The memory region where objects, arrays, closures, and other dynamically-sized values live. Managed by the garbage collector.

**Call stack** — The LIFO stack of active function frames. Local primitive values live here; object references on the stack point into the heap.

**GC root** — A reference that the garbage collector always treats as live: the global object, the current call stack, active closures, running threads. Anything reachable from a GC root is alive.

**Mark-and-sweep** — The family of GC algorithms that work by marking all reachable objects and then sweeping (freeing) everything not marked.

**Generational GC** — An optimization that divides the heap into a young generation (nursery) and an old generation, collecting the nursery frequently (because most allocations die young) and the old generation less often.

**Reachability** — An object is reachable if there exists a chain of references from a GC root to it. Reachability is the sole criterion for liveness.

**Memory leak** — A pattern where objects remain reachable (and therefore uncollectable) longer than intended, causing heap growth over time.

**Detached DOM node** — A DOM element that has been removed from the live document but is still referenced by a JavaScript variable, keeping it and its subtree alive in the heap.

**WeakMap** — A Map variant where keys are weakly held: if the key object has no other references, the entry can be collected. Non-iterable.

**WeakSet** — A Set variant where members are weakly held. Non-iterable.

**WeakRef** — A reference to an object that does not prevent it from being collected. Access the object with `.deref()`, which returns `undefined` if it has been collected.

**FinalizationRegistry** — A mechanism to register a cleanup callback that fires (non-deterministically) after a registered object is collected.

**IEEE 754** — The international standard for floating-point arithmetic. JavaScript's `Number` type is a 64-bit (double-precision) IEEE 754 value.

**Significand** — The precision bits of a floating-point number. IEEE 754 double has 53 bits of significand, limiting exact integer representation to 2^53 - 1.

**Number.MAX_SAFE_INTEGER** — The largest integer (2^53 - 1) that can be represented exactly as a JavaScript `Number`. Beyond this, consecutive integers may be indistinguishable.

**Number.EPSILON** — The smallest difference between 1.0 and the next representable double. Used as a baseline for relative floating-point comparisons.

**BigInt** — An arbitrary-precision integer type in JavaScript. Exact for any integer size; cannot represent fractions; cannot be mixed with `Number` in arithmetic without explicit conversion.

**Nursery / young generation** — The region of the heap where new objects are first allocated in a generational GC. Collected frequently; most objects die here.

**Finalization** — The process of running cleanup callbacks after an object's memory has been reclaimed. Timing is non-deterministic and not guaranteed for short-lived programs.

---

## Going deeper

**Heap profiling in practice.** Open Chrome DevTools (or use `--inspect` with Node.js and attach the DevTools profiler). Take a heap snapshot, interact with your application, take another snapshot, and use the "comparison" view to see what objects were created and not collected between the two. Detached DOM trees, growing arrays, and accumulating closures all show up clearly. This is the hands-on skill that makes the theory in this lesson actionable.

**The V8 blog and SpiderMonkey docs.** Engine internals change with every major release — concurrent marking, pointer compression, Orinoco, Maglev, Turbofan. Following the official engine blogs gives you the real picture of what optimizations exist and when they apply, rather than rules-of-thumb that may be outdated.

**`structuredClone` for deep copies.** L9 covered shallow immutability with `Object.freeze`. The platform now provides `structuredClone` for deep cloning objects (including `Map`, `Set`, `Date`, `ArrayBuffer`, and more) without libraries. Understanding that `structuredClone` creates independent heap allocations (no shared references) connects directly to the reachability model here.

**Decimal proposals.** The TC39 `Decimal` proposal (check its current stage) aims to bring a decimal numeric type to the language, eliminating the need for manual cent-scaling in financial code. Following its progress is the natural next step for the precision work in this lesson.

**This is the top of the ladder.** You have now traversed the full arc: from what a value *is* (L1), through how values are compared and coerced (L2), how names are bound (L3), how environments are captured (L4), how objects delegate (L5), how collections are structured (L6), how the event loop schedules work (L7), how code is packaged and lazily evaluated (L8), how errors are structured and state is protected (L9), and finally how the engine manages the memory and numbers that underlie all of it (L10). The next horizon is engine internals, language specification reading (the ECMA-262 spec is surprisingly readable once you have this foundation), and contributing to or following TC39 proposals — where the language itself is shaped.
