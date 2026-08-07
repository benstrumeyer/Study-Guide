# Memory, Garbage Collection, and the Runtime Model
> **Reason about the runtime**: Understand how values live and die in memory, where numeric precision silently fails, and how every prior rung of this ladder connects to the engine beneath the code.

**Tier:** Master  ·  **Lesson handle:** Diagnose a leaking module — identify the retaining reference (closure, timer, or listener holding objects alive), fix it with proper teardown or a weak reference, and explain the reachability that caused it; alongside, write a money/precision helper that avoids floating-point error and justifies BigInt vs Number for given ranges.

---

## Intuition

Imagine a city where every building is a JavaScript value. The maintenance crew — the garbage collector — demolishes any building with no road from the city center (your running code, global scope, the call stack). Unreachable means gone, no matter how expensive the building was to construct or how long it has stood.

Most of the time this works invisibly: you create an object, stop referencing it, and the space is reclaimed. **Memory leaks happen when a road exists that you forgot about.** A closure for a one-time event still holds a large data structure. A `setInterval` never gets cleared, pinning its callback — and everything the callback closes over — forever. A DOM node is removed from the page but a JavaScript variable still points at it, keeping the whole subtree alive.

The numbers problem is quieter but just as real. JavaScript uses 64-bit IEEE 754 double-precision floating point for all ordinary numbers. With 53 bits of significand, it cannot represent every large integer, and it cannot represent most decimal fractions exactly. `0.1 + 0.2` is not `0.3`. That is not a JavaScript bug — it is the fundamental trade-off of binary floating point. You just need to know when it matters and what to do about it.

This lesson makes both invisible layers visible.

---

## What's actually happening

### The heap, the stack, and the call stack

The engine manages two primary memory regions:

**The call stack** holds one frame per active function call: local variables (primitives stored directly in the frame), arguments, and the return address. It is fast, bounded, and automatic — when a function returns, its frame is popped and reclaimed immediately. Stack overflow happens when you push frames faster than you pop them, typically runaway recursion.

**The heap** holds everything that outlives a single call: objects, arrays, closures, strings (in most engines), and function objects. It is larger, slower to allocate from, and requires active management. This is where garbage collection lives.

Primitives — `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`, strings-as-values — copy by value. Objects (including arrays, functions, closures) are reference types: the variable holds a pointer to a heap location. The L1 distinction now has a concrete substrate: two variables pointing to the same object are two pointers to the same heap address.

### Reachability and mark-and-sweep

Modern engines use a family of algorithms collectively called **mark-and-sweep**. The collector starts from the **GC roots** — the global object, the current call stack, active closures, running workers — and traverses every reference it can follow, marking each object it reaches. Anything unmarked is swept (freed).

The key insight: **an object is alive if and only if a chain of references connects a GC root to it.** Break every chain and it becomes eligible for collection. The collector does not care what the object contains, only whether it is reachable.

```mermaid
graph TD
    R[GC roots: globals, call stack, active closures] --> A[app state object]
    R --> T[setInterval callback]
    A --> B[user list]
    T --> C[closure environment]
    C --> D[hugeDataset]
    X[orphaned object] -.->|no path from a root| G[swept / freed]
    D -->|reachable via forgotten timer| K[stays alive = leak]
```

**Anything with a reference path from a GC root survives collection — a leak is just a path you forgot exists.**

> **Common misconception:** "The GC frees objects I'm no longer *using*." It frees objects that are no longer *reachable*. A reference you forgot about — in a timer, a listener, a module-level map — counts as use, forever.

**Generational collection** is an optimization on top of this. New objects are allocated in a young generation (nursery), which is collected frequently and cheaply; survivors of several collections are promoted to an old generation, collected less often. This matches the "generational hypothesis": most allocations die young.

V8 (Node.js and Chrome) implements this as Scavenger for the young generation and Mark-Compact (with concurrent and incremental phases to reduce pauses) for the old generation. Exact algorithms and pause characteristics change with engine versions — consult current V8 or SpiderMonkey release notes rather than fixed numbers.

### The classic leak sources

**1. Lingering closures**

A closure captures its surrounding lexical environment (L4). If a callback captures a large object and is stored somewhere long-lived, the large object cannot be collected.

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

Fix: derive what you need, and make the closure capture only that:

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

`setInterval` (and recurring `setTimeout` re-registration) keeps its callback — and everything the callback closes over — alive until cleared.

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

Adding a listener to a long-lived target (`window`, a global event bus, a DOM node that outlives a component) without removing it is a classic leak in both browser and Node.js code.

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

When a DOM subtree is removed from the document but a JavaScript variable still references a node in it, the entire subtree stays alive — detached from the live document but reachable through your variable.

```js
let cachedList = document.getElementById('items'); // holds the DOM node
document.body.removeChild(cachedList);             // detached from document
// cachedList still references the node; GC cannot collect it
cachedList = null;                                 // now it can be collected
```

> **Common misconception:** Removing a node from the document frees it. Removal only cuts the *document's* reference; any surviving JavaScript reference keeps the node — and its whole subtree — in the heap. Browser DevTools heap snapshots show "detached" DOM trees explicitly, making this one of the most actionable things to look for.

**5. Unbounded caches (growing global maps)**

A cache that grows without bound is a slow leak — every entry is a reference keeping its value alive.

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

**WeakMap** holds key-value pairs where the key must be an object. If the key object becomes unreachable through all other references, the entry (key and value) can be collected — the WeakMap itself does not prevent it. WeakMap is non-iterable by design: enumeration could observe GC behavior, which is non-deterministic.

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

This pattern is ideal for attaching private data to objects you do not own — it was the standard way to emulate private state before class private fields existed.

**WeakSet** is the same idea without values: membership does not prevent collection. Useful for "have I seen this object before" checks.

```js
const processed = new WeakSet();

function processOnce(obj) {
  if (processed.has(obj)) return;
  processed.add(obj);
  doWork(obj);
}
```

**WeakRef** holds a weak reference you dereference with `.deref()`, which returns the object if still alive or `undefined` if collected.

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

`WeakRef` is an escape hatch for caches and registries: "use this if it's still around, but don't keep it alive for me." It is not a substitute for lifecycle management — collection timing is engine-specific and unguaranteed.

**FinalizationRegistry** registers a callback to run after an object is collected, with a cleanup token you supply.

```js
const registry = new FinalizationRegistry((token) => {
  console.log(`Object with token "${token}" was collected`);
  cleanupExternalResource(token);
});

let expensive = acquireResource('db-connection');
registry.register(expensive, 'db-connection');

expensive = null; // now eligible for collection; callback fires eventually
```

The spec explicitly warns that finalization callbacks may fire late, or never in short-lived programs, and must not be relied on for correctness. Use them as an opportunistic safety net for external resources (file handles, WebGL textures, native memory), not as a primary lifecycle mechanism.

### IEEE 754 and floating-point reality

JavaScript's `Number` is a 64-bit IEEE 754 double-precision float. Every number you write — `1`, `3.14`, `1000000` — is stored in this format: 1 sign bit, 11 exponent bits, and 52 fraction bits (plus one implicit leading bit = 53 bits of precision). This means:

- Any integer up to 2^53 - 1 (`Number.MAX_SAFE_INTEGER`) is representable exactly.
- Beyond that threshold, successive representable values may be more than 1 apart.
- Most decimal fractions cannot be represented exactly in binary. `0.1` in binary is a repeating fraction, just as `1/3` is a repeating decimal. The closest double to `0.1` plus the closest double to `0.2` does not equal the closest double to `0.3`.

```js
console.log(0.1 + 0.2);           // 0.30000000000000004
console.log(0.1 + 0.2 === 0.3);   // false

console.log(Number.MAX_SAFE_INTEGER);         // 9007199254740991
console.log(Number.MAX_SAFE_INTEGER + 1);     // 9007199254740992
console.log(Number.MAX_SAFE_INTEGER + 2);     // 9007199254740992 (same!)
```

> **Common misconception:** `0.1 + 0.2 !== 0.3` is a JavaScript quirk. It is IEEE 754 behavior shared by Python, Java, C, and every language using binary doubles. The engine is doing exactly what the spec says.

`Number.EPSILON` is the smallest difference between 1 and the next representable double. It anchors approximate-equality comparisons, used carefully:

```js
function nearlyEqual(a, b, epsilon = Number.EPSILON) {
  return Math.abs(a - b) <= epsilon * Math.max(Math.abs(a), Math.abs(b));
}
```

**For money and financial calculations**, the standard approach is to work in the smallest currency unit as an integer (cents, pence, satoshis).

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

**BigInt** (`7n`, `BigInt(7)`) is an arbitrary-precision integer type (ES2020). It represents integers of any size (bounded only by memory) but cannot represent fractions.

```mermaid
flowchart TD
    Q[What kind of numeric value?] --> F{Fractional?}
    F -->|yes, money| C[Scale to integer cents / smallest unit]
    F -->|yes, geometry or physics| N1[Number + epsilon comparison]
    F -->|no, integer| S{Can it exceed 2^53 - 1?}
    S -->|no| N2[Number — exact and fast]
    S -->|yes: 64-bit DB IDs, crypto, blockchain| B[BigInt]
    C --> S2{Totals can exceed 2^53 - 1?}
    S2 -->|no| N3[integer Number cents]
    S2 -->|yes| B
```

**Decision rule: never do fractional float math where exactness matters — scale to integers, and step up to BigInt only past 2^53 - 1.**

BigInt and Number cannot be mixed in arithmetic without explicit conversion — by design, forcing a conscious choice at the boundary.

```js
const big = 9007199254740993n; // precise, no rounding
const normal = 42;

// big + normal        // TypeError: Cannot mix BigInt and other types
// big + BigInt(normal) // OK: 9007199254741035n
```

### Synthesizing the prior rungs

Every lesson in this ladder feeds into how you reason about memory and correctness at the master level:

- **L1 (values and types)**: "By reference" means "two pointers to the same heap address." Mutation through one is visible through the other because they share memory.
- **L2 (coercion)**: Implicit coercions create temporary allocations — short-lived strings, wrapper objects — cheap because they die in the nursery, but not free.
- **L3 (scope/hoisting)**: A variable in scope is reachable. Module-level `const` declarations never go out of scope, so anything they point to never becomes collectible.
- **L4 (closures)**: A closure keeps its enclosing environment alive. If the closure is long-lived (listener, timer, module-level map), everything it captures is long-lived.
- **L5 (prototypes and `this`)**: Instances share one prototype, so it does not multiply cost — but own properties hold their references per-instance.
- **L6 (collections and iteration)**: `Map`/`Set` hold strong references; `WeakMap`/`WeakSet` hold weak key references. Choosing the right collection determines whether objects can be collected.
- **L7 (event loop)**: Pending promises and scheduled tasks are GC roots. An unresolved promise that closes over a large object keeps it alive until the promise settles.
- **L8 (generators and modules)**: A suspended generator holds its entire frame — all locals — until exhausted or collected. Module-level state is effectively permanent.
- **L9 (errors and immutability)**: Freezing an object does not affect its GC eligibility. Error `.cause` chains retain every chained error — keep chains short in long-lived logging systems.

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

1. **Decide on representation.** For most currencies, work in the smallest denomination (integer cents). For values that might exceed `Number.MAX_SAFE_INTEGER`, use `BigInt`.

2. **Write `parseMoney(str)`** converting a decimal string (e.g., `"12.49"`) to integer cents without floating-point arithmetic. The trick: split on the decimal point and assemble the integer directly from the string parts.

3. **Write `formatMoney(cents)`** converting integer cents back to a formatted string.

4. **Write arithmetic helpers** (`addMoney`, `multiplyMoney`) on the integer representation. For multiplication by a floating-point rate (e.g., tax), round at the very end.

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

**Fix:** GC is non-deterministic. Nulling a reference makes the object *eligible* for collection; when it is actually collected depends on engine scheduling. You cannot assert on GC timing in tests. In production, observe heap trends over time, not point-in-time snapshots immediately after nulling.

### Pitfall 2: WeakMap does not help if keys are primitives

**Mistake:** Trying to use a `WeakMap` with string or number keys.

```js
const m = new WeakMap();
m.set('hello', 42); // TypeError: Invalid value used as weak map key
```

**Fix:** WeakMap keys must be objects (or non-registered symbols). If your keys are strings (like user IDs), a regular `Map` with an explicit eviction strategy is the right tool.

### Pitfall 3: WeakRef.deref() returning undefined at unpredictable times

**Mistake:** Using `WeakRef` without checking `.deref()` for `undefined`.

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

**Mistake:** Expecting implicit coercion between BigInt and Number.

```js
const total = 9007199254740993n + 1; // TypeError — not a silent coercion
```

**Fix:** Convert explicitly at the boundary: `BigInt(x)` to promote a Number, or `Number(x)` to demote a BigInt (aware that demoting a large BigInt loses precision).

### Pitfall 6: FinalizationRegistry for correctness

**Mistake:** Using `FinalizationRegistry` as the primary mechanism to release a resource, assuming it fires promptly.

**Fix:** Use explicit `destroy()` / `close()` / `dispose()` methods as the primary lifecycle mechanism. `FinalizationRegistry` is a backup for the caller who forgot — never relied on for timely or guaranteed cleanup.

### Pitfall 7: Module-level constants as accidental long-lived caches

**Mistake:** Writing a module-level `Map` or array as a "convenience cache" without thinking about its lifetime.

```js
// At module top level:
const recentUsers = [];
export function trackUser(u) { recentUsers.push(u); } // grows forever
```

**Fix:** Bound the data structure (`recentUsers.length > 1000 && recentUsers.shift()`), expose a clear mechanism, use a WeakRef-based cache, or reconsider whether module-level state is the right scope at all.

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

**GC root** — A reference the garbage collector always treats as live: the global object, the current call stack, active closures, running threads. Anything reachable from a GC root is alive.

**Mark-and-sweep** — The family of GC algorithms that mark all reachable objects and then sweep (free) everything unmarked.

**Generational GC** — An optimization dividing the heap into a young generation (nursery), collected frequently because most allocations die young, and an old generation, collected less often.

**Reachability** — An object is reachable if a chain of references connects a GC root to it. Reachability is the sole criterion for liveness.

**Memory leak** — Objects remaining reachable (and therefore uncollectable) longer than intended, causing heap growth over time.

**Detached DOM node** — A DOM element removed from the live document but still referenced by a JavaScript variable, keeping it and its subtree alive in the heap.

**WeakMap** — A Map variant where keys are weakly held: if the key object has no other references, the entry can be collected. Non-iterable.

**WeakSet** — A Set variant where members are weakly held. Non-iterable.

**WeakRef** — A reference that does not prevent collection. Access the object with `.deref()`, which returns `undefined` if it has been collected.

**FinalizationRegistry** — A mechanism to register a cleanup callback that fires (non-deterministically) after a registered object is collected.

**IEEE 754** — The international standard for floating-point arithmetic. JavaScript's `Number` type is a 64-bit (double-precision) IEEE 754 value.

**Significand** — The precision bits of a floating-point number. IEEE 754 double has 53 bits of significand, limiting exact integer representation to 2^53 - 1.

**Number.MAX_SAFE_INTEGER** — The largest integer (2^53 - 1) representable exactly as a `Number`. Beyond this, consecutive integers may be indistinguishable.

**Number.EPSILON** — The smallest difference between 1.0 and the next representable double. Baseline for relative floating-point comparisons.

**BigInt** — An arbitrary-precision integer type. Exact for any integer size; cannot represent fractions; cannot mix with `Number` in arithmetic without explicit conversion.

**Nursery / young generation** — The heap region where new objects are first allocated in a generational GC. Collected frequently; most objects die here.

**Finalization** — Running cleanup callbacks after an object's memory has been reclaimed. Timing is non-deterministic and not guaranteed for short-lived programs.

---

## Going deeper

**Heap profiling in practice.** Open Chrome DevTools (or use `--inspect` with Node.js and attach the DevTools profiler). Take a heap snapshot, interact with your application, take another, and use the "comparison" view to see what was created and not collected. Detached DOM trees, growing arrays, and accumulating closures all show up clearly. This is the hands-on skill that makes this lesson's theory actionable.

**The V8 blog and SpiderMonkey docs.** Engine internals change with every major release — concurrent marking, pointer compression, Orinoco, Maglev, Turbofan. The official engine blogs give the real picture of what optimizations exist and when they apply, rather than rules-of-thumb that may be outdated.

**`structuredClone` for deep copies.** L9 covered shallow immutability with `Object.freeze`. The platform provides `structuredClone` for deep cloning objects (including `Map`, `Set`, `Date`, `ArrayBuffer`, and more) without libraries. `structuredClone` creates independent heap allocations — no shared references — which connects directly to the reachability model here.

**Decimal proposals.** The TC39 `Decimal` proposal (check its current stage) aims to bring a decimal numeric type to the language, eliminating manual cent-scaling in financial code. Following its progress is the natural next step for the precision work in this lesson.

**This is the top of the ladder.** You have traversed the full arc: what a value *is* (L1), how values are compared and coerced (L2), how names are bound (L3), how environments are captured (L4), how objects delegate (L5), how collections are structured (L6), how the event loop schedules work (L7), how code is packaged and lazily evaluated (L8), how errors are structured and state is protected (L9), and how the engine manages the memory and numbers underneath all of it (L10). The next horizon: engine internals, reading the ECMA-262 spec (surprisingly readable with this foundation), and following or contributing to TC39 proposals — where the language itself is shaped.

---

## Check yourself

1. What is the single criterion the garbage collector uses to decide whether an object can be freed, and what are the GC roots it starts from?
2. Name the three classic leak sources in a UI component class and the fix for each.
3. Why can't a `WeakMap` be iterated, and what must its keys be?
4. Why does `0.1 + 0.2 !== 0.3`, and what is the standard fix for money math?
5. When is `BigInt` required instead of `Number`, and what happens if you add a BigInt and a Number directly?

<details><summary>Answers</summary>

1. Reachability: an object is freed only when no chain of references connects any GC root to it. Roots include the global object, the current call stack, active closures, and running workers/threads.
2. (a) Uncleared timers (`setInterval`) — store the ID and `clearInterval` in a `destroy()` method; (b) unremoved event listeners on long-lived targets — store the handler and `removeEventListener` on teardown (or `{ once: true }`); (c) unbounded caches/arrays — bound them (LRU, TTL, size cap) or use `WeakMap` when keys are objects.
3. Iterating a WeakMap would let you observe which entries the GC has collected, exposing non-deterministic GC behavior. Keys must be objects (or non-registered symbols) — primitives like strings throw.
4. `Number` is a binary IEEE 754 double; `0.1` and `0.2` are repeating fractions in binary, so their nearest representable doubles sum to something other than the nearest double to `0.3`. Fix: represent money as integers in the smallest unit (cents) and round only at display/final-multiplication boundaries.
5. Use `BigInt` for integers that can exceed 2^53 - 1 (`Number.MAX_SAFE_INTEGER`) — 64-bit database IDs, crypto values, blockchain amounts. Adding a BigInt and a Number directly throws a `TypeError`; you must convert explicitly at the boundary.

</details>

---

## TL;DR

- The GC frees only **unreachable** objects: no reference chain from a GC root (globals, call stack, active closures) means collected — nothing else matters.
- The **call stack** holds function frames and primitives; the **heap** holds objects, closures, and everything that outlives a call.
- The classic leaks: uncleared **timers**, unremoved **listeners**, over-capturing **closures**, **detached DOM nodes** still referenced, and **unbounded caches**. Fix: explicit `destroy()` teardown, capture less, bound or weaken caches.
- **WeakMap/WeakSet** hold keys/members weakly (object keys only) — entries vanish when the key dies. **WeakRef** gives opt-in weak access via `.deref()`. **FinalizationRegistry** is a cleanup safety net, never a primary lifecycle mechanism.
- GC timing is **non-deterministic** — nulling a reference makes an object eligible, not gone.
- `Number` is an IEEE 754 double: exact integers only up to 2^53 - 1 (`Number.MAX_SAFE_INTEGER`); most decimal fractions are inexact (`0.1 + 0.2 !== 0.3`) in every language using binary doubles.
- **Money**: work in integer smallest units (cents); parse strings directly to integers (never via `parseFloat * 100`); round once, at the end.
- **BigInt** for integers beyond 2^53 - 1; it cannot hold fractions and cannot mix with `Number` without explicit conversion.
- Never compare floats with `===` — use integers or a relative-epsilon comparison scaled by `Number.EPSILON`.
