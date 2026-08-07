# Core Collections and Iteration Protocols
> **Right tool, right job**: Each collection type exists because a plain object or array was the wrong fit for something real.

**Tier:** Intermediate  ·  **Lesson handle:** Make a plain object iterable by implementing `Symbol.iterator` so it works with `for...of` and spread, then write a decision guide that picks Object vs Map vs Set vs WeakMap for five concrete scenarios.

---

## Intuition

Picture a busy kitchen with four types of storage:

- A **drawer** (plain Object): named slots — "spatula goes in the utensil drawer." The names are strings and you know them ahead of time.
- A **whiteboard** (Map): you write any label you want — a sticky note, a number, even another object — and look things up by that exact label. Order is preserved.
- A **basket of unique items** (Set): duplicates simply don't stick. You care about membership, not position.
- A **ghost shelf** (WeakMap/WeakSet): items disappear automatically when nothing else in the kitchen cares about them. You never clean it yourself.

Most JavaScript code reaches for the drawer by reflex, even when a whiteboard or basket would serve better. This lesson makes the choice deliberate.

The thread connecting all four is the **iteration protocol**: a standard contract any value can implement so that `for...of`, spread (`...`), destructuring, and `Array.from` all work on it without knowing what the value actually is. Arrays, Maps, and Sets speak this protocol natively. A plain object does not — but you can teach it to.

```mermaid
flowchart TD
    A[Need a collection] --> B{Keys or just values?}
    B -->|"Key → value pairs"| C{Keys known fixed strings?}
    B -->|Just values| D{Ordered list with duplicates?}
    C -->|Yes| E[Plain Object]
    C -->|"No — any key type, need .size,<br/>ordered iteration"| F{Should entries vanish when<br/>the key object is GC'd?}
    F -->|No| G[Map]
    F -->|Yes| H[WeakMap]
    D -->|Yes| I[Array]
    D -->|"No — unique values,<br/>fast membership"| J{Should members vanish<br/>when GC'd?}
    J -->|No| K[Set]
    J -->|Yes| L[WeakSet]
```

**The whole lesson in one decision tree: pick by key type, iteration needs, and whether entries should outlive their objects.**

---

## What's actually happening

### Arrays are specialized objects

An array is an object whose keys happen to be non-negative integers, with a `length` property kept in sync automatically and methods inherited from `Array.prototype`. Under the hood `[1, 2, 3]` is not a contiguous block of memory the way C arrays are — it is an object with properties `"0"`, `"1"`, `"2"`, and `"length"`. Engines optimize dense integer-keyed arrays aggressively, but the model is still objects.

```js
const a = [10, 20, 30];
console.log(Object.keys(a));   // ["0", "1", "2"]
console.log(typeof a);         // "object"
console.log(Array.isArray(a)); // true
```

Array methods split into two families you must keep straight:

**Mutating** (changes the array in place):

| Method | What it does |
|---|---|
| `push` / `pop` | add/remove from end |
| `shift` / `unshift` | remove/add at start (slow on large arrays) |
| `splice` | insert or remove at arbitrary index |
| `sort` | sorts in place (default: lexicographic — always pass a comparator) |
| `reverse` | reverses in place |
| `fill` | overwrites a range with a value |
| `copyWithin` | copies a slice to another position |

**Non-mutating** (returns a new value, original untouched):

| Method | What it returns |
|---|---|
| `map` | new array, same length, transformed values |
| `filter` | new array, subset matching predicate |
| `reduce` / `reduceRight` | single accumulated value |
| `slice` | new array, a copy of a range |
| `find` / `findIndex` | first matching element or its index |
| `some` / `every` | boolean, short-circuits |
| `flat` / `flatMap` | new array, flattened one (or more) levels |
| `concat` | new array, original + appended items |
| `join` | string |
| `indexOf` / `includes` | position or boolean |

The safe habit: prefer non-mutating forms in shared state. If you must mutate, be deliberate about it.

---

### Objects as string/symbol-keyed maps

A plain object `{}` is fine as a bag of named properties when:

- All keys are known strings (or symbols) at write time.
- You don't need reliable insertion order (objects do preserve insertion order for string keys in modern engines, but integer-like keys get sorted numerically first).
- You don't need the key count, because `Object.keys(obj).length` is an O(n) scan.
- You don't need a key that is not a string or symbol.

**Enumeration pitfalls** with plain objects:

```js
const obj = { a: 1, b: 2 };

// for...in walks the ENTIRE prototype chain
for (const key in obj) {
  // key might include inherited properties if obj's prototype was modified
  console.log(key);
}

// Safe: only own enumerable string keys
Object.keys(obj);    // ["a", "b"]
Object.values(obj);  // [1, 2]
Object.entries(obj); // [["a", 1], ["b", 2]]

// for...in on an array — don't do this
const arr = [10, 20];
arr.custom = "oops";
for (const k in arr) console.log(k); // "0", "1", "custom"
```

Rule of thumb: never use `for...in` on arrays. Rarely use it on objects; prefer `Object.keys/values/entries` with `for...of`.

---

### Map: when object falls short

`Map` is a key-value store where:

- **Any value can be a key** — objects, functions, numbers, DOM nodes.
- **Insertion order is guaranteed** for iteration.
- **Size is O(1)** via `.size`.
- **No prototype pollution** — a plain object inherits from `Object.prototype`, so `toString`, `constructor`, etc. are "pre-existing keys." A Map has none of that.

```js
const m = new Map();

const keyObj = { id: 1 };
m.set(keyObj, "found by reference");
m.set(42, "number key");
m.set("name", "string key too");

console.log(m.get(keyObj));  // "found by reference"
console.log(m.get({ id: 1 })); // undefined — different reference!
console.log(m.size);         // 3

// Iteration — insertion order guaranteed
for (const [key, value] of m) {
  console.log(key, "->", value);
}

// Convert to array of entries
const entries = [...m]; // [[keyObj, "found..."], [42, "number key"], ["name", "string key too"]]
```

> **Common misconception:** `m.get({ id: 1 })` should find the entry set with a different `{ id: 1 }` object. It won't — Map compares object keys by reference (SameValueZero), never by shape or contents. Two structurally identical objects are two different keys.

Map is iterable out of the box. `m[Symbol.iterator]` is the same function as `m.entries`.

Converting between Map and Object:

```js
// Object -> Map
const obj = { x: 1, y: 2 };
const map = new Map(Object.entries(obj));

// Map -> Object (only if all keys are strings/symbols)
const back = Object.fromEntries(map);
```

---

### Set: membership and deduplication

`Set` stores unique values in insertion order. Equality is determined by the SameValueZero algorithm — same as `===` except that `NaN` equals `NaN` for Set purposes.

```js
const s = new Set([1, 2, 2, 3, NaN, NaN]);
console.log([...s]); // [1, 2, 3, NaN] — NaN deduplicated

s.add(4);
s.delete(1);
console.log(s.has(2)); // true
console.log(s.size);   // 3

// Fast deduplicate an array
const unique = [...new Set(someArray)];

// Set iteration
for (const val of s) { /* ... */ }
```

Set has no indexed access (`s[0]` is `undefined`). If you need "the third element," convert to an array first. Set is optimized for fast `has` checks — faster than `Array.prototype.includes` on large collections because engines can use a hash table internally.

---

### WeakMap and WeakSet: memory-safe associations

The "Weak" prefix means the collection holds its keys **weakly** — the garbage collector can reclaim the key object if no other strong reference exists, and the entry silently disappears.

**WeakMap** rules:
- Keys must be objects (since ES2023, non-registered symbols are also allowed).
- Not iterable. No `.size`. No `.forEach`.
- Use it to associate private data with an object without preventing that object from being collected.

**WeakSet** rules:
- Values must be objects.
- Not iterable. No `.size`.
- Use it to tag objects (e.g., "has this DOM node been initialized?") without leaking memory.

```js
const cache = new WeakMap();

function process(domNode) {
  if (cache.has(domNode)) return cache.get(domNode);
  const result = expensiveComputation(domNode);
  cache.set(domNode, result);
  return result;
}
// When domNode is removed from the DOM and dereferenced everywhere else,
// the cache entry is automatically eligible for GC. No cleanup code needed.
```

If you used a regular Map here, the Map would keep the DOM node alive forever — a classic memory leak.

---

### The iteration protocol

JavaScript defines two related protocols:

**Iterable protocol**: an object is iterable if it has a method at `Symbol.iterator` that returns an **iterator**.

**Iterator protocol**: an iterator is an object with a `next()` method that returns `{ value: <anything>, done: <boolean> }`. When `done` is `true`, iteration ends. The `value` at that point is typically `undefined` or an optional "return value" (generators use this).

```mermaid
sequenceDiagram
    participant L as for...of loop
    participant I as iterable
    participant IT as iterator
    L->>I: [Symbol.iterator]()
    I-->>L: iterator object
    loop until done: true
        L->>IT: next()
        IT-->>L: { value, done: false }
    end
    L->>IT: next()
    IT-->>L: { value: undefined, done: true }
```

**Every iteration consumer is just this handshake: get an iterator once, then call `next()` until `done` is true.**

Built-in collections (Array, Map, Set) are **iterables**: their `[Symbol.iterator]()` returns a separate iterator object (an "Array Iterator," "Map Iterator," etc.) that tracks position. Those iterator objects are themselves also iterable — they return themselves — which is why `for...of` works on `m.entries()` directly.

**What consumes iterables:**

| Consumer | Notes |
|---|---|
| `for...of` | most common |
| Spread `[...x]` | creates array from iterable |
| Destructuring `const [a, b] = x` | pulls from iterator in order |
| `Array.from(x)` | same as spread but accepts a mapping function |
| `new Map(x)`, `new Set(x)` | constructor arg must be iterable of entries/values |
| `Promise.all(x)`, `Promise.race(x)` | iterable of promises |
| `yield*` inside a generator | delegates to another iterable |

**for...of vs for...in vs forEach:**

| | `for...of` | `for...in` | `forEach` |
|---|---|---|---|
| Works on | any iterable | any object (walks prototype chain) | arrays and array-likes with the method |
| Yields | values | enumerable string keys | values (callback style) |
| Can break early | yes (`break`) | yes (`break`) | no (must throw to exit) |
| Works with async | yes (with `for await...of`) | no | no |
| Use for | collections, generators | rarely — object key enumeration | quick callbacks, no early exit needed |

> **Common misconception:** `for...of` and `for...in` are interchangeable. They are opposites in practice: `for...of` consumes the iteration protocol and yields **values**; `for...in` enumerates **string keys**, including inherited ones, and is almost never what you want on an array.

---

### Implementing Symbol.iterator

The contract spelled out in full, then applied:

```js
const range = {
  from: 1,
  to: 5,

  [Symbol.iterator]() {
    let current = this.from;
    const last = this.to;
    return {
      next() {
        if (current <= last) {
          return { value: current++, done: false };
        }
        return { value: undefined, done: true };
      }
    };
  }
};

console.log([...range]);       // [1, 2, 3, 4, 5]
for (const n of range) {
  console.log(n);              // 1, 2, 3, 4, 5
}
const [first, second] = range; // first=1, second=2
```

The iterator returned by `[Symbol.iterator]()` is separate from the iterable here. That separation matters: multiple independent `for...of` loops over `range` each get their own iterator with their own `current`. If the iterable returned `this` as the iterator (a combined iterable-iterator), it would be single-use — a common gotcha with generators.

---

## The workflow (copy this)

Follow these steps in order when learning this rung:

1. **Audit your reflex.** Look at code you've written recently. Every time you used a plain object, ask: did it need non-string keys? `.size`? Guaranteed iteration order without prototype concern? If yes to any, that should have been a Map.

2. **Build the Array method instinct.** Before writing any array operation, ask: "does this need to mutate, or can I return a new value?" Default to non-mutating. Reach for `map`/`filter`/`reduce` before `push`/`splice`.

3. **Implement `Symbol.iterator` from scratch.** Do not reach for a generator yet (that is rung 8). Write the long form: an object literal with `[Symbol.iterator]()` returning another object literal with `next()`. This is the mechanical foundation generators abstract over.

4. **Verify the protocol with all four consumers.** After implementing `Symbol.iterator`, confirm it works with:
   - `for...of`
   - spread into an array `[...yourObj]`
   - destructuring `const [a, b, c] = yourObj`
   - `Array.from(yourObj)`

5. **Write the decision guide.** For each scenario below, name the right collection and write two sentences of reasoning before looking at the answers.

6. **Run the WeakMap example with DevTools.** Open the browser memory profiler. Create a WeakMap, attach a large object as both a key and in the value. Remove the external reference to the key. Force a GC run. Observe that the entry is gone. This cannot be done with a regular Map — verify that too.

---

## Produce the artifact

### Part 1: Make a plain object iterable

Fill in the skeleton. The object represents a paginated result set. When iterated, it should yield each item in `pages` in order, flattening across pages.

```js
const paginated = {
  pages: [
    ["alice", "bob"],
    ["carol", "dave"],
    ["eve"]
  ],

  [Symbol.iterator]() {
    // YOUR CODE HERE
    // Hint: track which page you're on and which index within the page.
    // When a page is exhausted, advance to the next page.
    // When all pages are exhausted, return { value: undefined, done: true }.
  }
};

// These should all work when your implementation is correct:
console.log([...paginated]);
// ["alice", "bob", "carol", "dave", "eve"]

for (const name of paginated) {
  console.log(name);
}
// alice
// bob
// carol
// dave
// eve

const [first, , third] = paginated;
console.log(first, third); // "alice" "carol"
```

**Reference implementation** (attempt before reading):

```js
[Symbol.iterator]() {
  let pageIndex = 0;
  let itemIndex = 0;
  const pages = this.pages;

  return {
    next() {
      // Advance past exhausted pages
      while (pageIndex < pages.length && itemIndex >= pages[pageIndex].length) {
        pageIndex++;
        itemIndex = 0;
      }
      if (pageIndex >= pages.length) {
        return { value: undefined, done: true };
      }
      return { value: pages[pageIndex][itemIndex++], done: false };
    }
  };
}
```

---

### Part 2: The collection decision guide

Five concrete scenarios. For each one: name the right collection, explain why in one or two sentences, and write a minimal code example.

---

**Scenario A — Cache keyed by DOM node**

You want to memoize the result of a layout calculation for DOM nodes. Multiple nodes may be active at once, but when a node is removed from the page you don't want the cache to keep it alive.

```js
// RIGHT CHOICE: WeakMap
// Reason: DOM nodes are objects, so they can be WeakMap keys.
// The cache entry is automatically eligible for GC when the node is
// dereferenced elsewhere — no manual cleanup, no memory leak.

const layoutCache = new WeakMap();

function getLayout(node) {
  if (!layoutCache.has(node)) {
    layoutCache.set(node, computeLayout(node));
  }
  return layoutCache.get(node);
}
```

Why not Map? A Map would hold a strong reference to the node, preventing GC even after the node is removed from the DOM.

---

**Scenario B — Ordered lookup table (insertion order matters)**

You are building a wizard with steps. Each step has a string key and metadata. You need to iterate the steps in the order they were registered, and also look up a step by its key in O(1).

```js
// RIGHT CHOICE: Map
// Reason: Map guarantees insertion-order iteration and O(1) key lookup.
// Plain objects preserve insertion order for string keys in modern engines,
// but Map makes this an explicit, documented guarantee with no prototype surprises.

const steps = new Map([
  ["personal-info", { label: "Personal Info", component: PersonalInfo }],
  ["shipping",      { label: "Shipping",       component: Shipping }],
  ["payment",       { label: "Payment",         component: Payment }],
  ["review",        { label: "Review",          component: Review }],
]);

// Iterate in registration order
for (const [key, step] of steps) {
  renderNavItem(key, step.label);
}

// O(1) lookup
const currentStep = steps.get("shipping");
```

Why not plain object? Technically works for string keys, but you get prototype keys in the mix (`constructor`, `toString`, etc.) unless you use `Object.create(null)`, and the intent is less clear.

---

**Scenario C — Deduplication**

You receive an array of user IDs from an API that may contain duplicates (paging artifacts). You need a unique list to pass to a downstream service.

```js
// RIGHT CHOICE: Set
// Reason: Set's core job is to hold unique values with O(1) membership checks.
// The deduplication is a one-liner and the intent is self-documenting.

const rawIds = [101, 202, 101, 303, 202, 404];
const uniqueIds = [...new Set(rawIds)];
// [101, 202, 303, 404]

// Or if you need to check membership frequently, keep it as a Set:
const idSet = new Set(rawIds);
console.log(idSet.has(202)); // true — O(1)
console.log(idSet.has(999)); // false — O(1)
```

Why not filter + indexOf? `Array.prototype.includes` is O(n) per call, so deduplication becomes O(n²). Set is O(n) total.

---

**Scenario D — Configuration bag with known string keys**

You have a module that accepts configuration options: `timeout`, `retries`, `baseUrl`. All keys are known at write time, all are strings, and you will access them by name, not iterate them in any particular order.

```js
// RIGHT CHOICE: plain Object (or a typed object in TypeScript)
// Reason: all keys are known strings, no runtime key generation,
// no prototype collision risk with these names, and object literal syntax
// is the clearest way to express a fixed configuration shape.

const config = {
  timeout: 5000,
  retries: 3,
  baseUrl: "https://api.example.com"
};

// Access by name — simple, fast, readable
fetch(`${config.baseUrl}/users`, { signal: AbortSignal.timeout(config.timeout) });
```

Why not Map? Map adds ceremony (`new Map([...])`, `.get()` everywhere) with no benefit when all keys are known strings. Plain object is the right abstraction here.

---

**Scenario E — Tracking "visited" objects without leaking memory**

You are writing a deep-clone utility. To handle circular references, you need to track which objects you have already visited during the traversal. When the clone is done, those tracked references should not be kept alive.

```js
// RIGHT CHOICE: WeakSet
// Reason: you only need membership testing (has this object been visited?),
// not key→value association. WeakSet holds objects weakly, so once the
// clone operation completes and the source graph is no longer referenced,
// everything in the WeakSet becomes eligible for GC automatically.

function deepClone(value, seen = new WeakSet()) {
  if (typeof value !== "object" || value === null) return value;
  if (seen.has(value)) return "[Circular]"; // or handle as needed
  seen.add(value);

  if (Array.isArray(value)) {
    return value.map(item => deepClone(item, seen));
  }

  const clone = {};
  for (const key of Object.keys(value)) {
    clone[key] = deepClone(value[key], seen);
  }
  return clone;
}
```

Why not a regular Set? A regular Set would keep every source object alive for the duration of the program (or until the Set itself is collected). WeakSet lets GC reclaim them as soon as they go out of scope naturally.

---

### Part 3: for...of over a Map, Set, and custom iterable

Confirm you can use `for...of` uniformly across all three:

```js
// Map — destructure the [key, value] pair
const scores = new Map([["alice", 95], ["bob", 87]]);
for (const [name, score] of scores) {
  console.log(`${name}: ${score}`);
}

// Set — just values
const tags = new Set(["js", "web", "tutorial"]);
for (const tag of tags) {
  console.log(tag);
}

// Custom iterable (range from above)
const range = {
  from: 1, to: 3,
  [Symbol.iterator]() {
    let n = this.from;
    const end = this.to;
    return { next() { return n <= end ? { value: n++, done: false } : { value: undefined, done: true }; } };
  }
};
for (const n of range) {
  console.log(n);
}

// Spread works identically for all three
console.log([...scores]); // [[...], [...]]
console.log([...tags]);   // ["js", "web", "tutorial"]
console.log([...range]);  // [1, 2, 3]
```

---

## Pitfalls

**Pitfall 1: Sorting numbers without a comparator**

```js
// WRONG
[10, 9, 2, 100].sort(); // [10, 100, 2, 9] — lexicographic!

// RIGHT
[10, 9, 2, 100].sort((a, b) => a - b); // [2, 9, 10, 100]
```

`Array.prototype.sort` converts elements to strings by default. Always pass a comparator when sorting numbers.

---

**Pitfall 2: Using a DOM node as a plain object key**

```js
// WRONG — toString() is called on the node, all nodes become "[object HTMLDivElement]"
const obj = {};
obj[domNode] = "data"; // key is the string "[object HTMLDivElement]"

// RIGHT — Map preserves object identity as the key
const map = new Map();
map.set(domNode, "data");
```

---

**Pitfall 3: Making the iterable return `this` as the iterator**

```js
// PROBLEMATIC — single-use iterable
const counter = {
  count: 0,
  [Symbol.iterator]() { return this; }, // 'this' IS the iterator
  next() {
    return this.count < 3
      ? { value: this.count++, done: false }
      : { value: undefined, done: true };
  }
};

[...counter]; // [0, 1, 2]
[...counter]; // [] — exhausted! count is already 3, never reset
```

Return a fresh iterator object from `[Symbol.iterator]()` so each iteration is independent.

---

**Pitfall 4: for...in on an array**

```js
const arr = [10, 20, 30];
arr.customProp = "oops";

for (const k in arr) {
  console.log(k); // "0", "1", "2", "customProp" — not what you wanted
}

// RIGHT
for (const v of arr) {
  console.log(v); // 10, 20, 30
}
```

---

**Pitfall 5: WeakMap key must be an object (or non-registered symbol)**

```js
const wm = new WeakMap();
wm.set("hello", 42); // TypeError: Invalid value used as weak map key
wm.set(42, "data");  // TypeError: Invalid value used as weak map key

// Keys must be objects
wm.set({}, "ok");            // fine
wm.set(document.body, "ok"); // fine
```

---

**Pitfall 6: Expecting Set to deduplicate objects by value**

```js
const s = new Set([{ id: 1 }, { id: 1 }]);
console.log(s.size); // 2 — two different object references, not "equal" objects

// Set uses SameValueZero (like ===), so object identity, not deep equality
// To deduplicate objects by value, you need to serialize to a string first,
// or use a different approach entirely.
const seen = new Set();
const unique = items.filter(item => {
  const key = JSON.stringify(item);
  if (seen.has(key)) return false;
  seen.add(key);
  return true;
});
```

---

**Pitfall 7: Forgetting that spread creates a shallow copy**

```js
const original = [{ x: 1 }, { x: 2 }];
const copy = [...original];

copy[0].x = 99;
console.log(original[0].x); // 99 — same object reference inside!
```

> **Common misconception:** `[...arr]` "copies the array," so the copy is fully independent. Spread (and `Array.from`, and `slice`) gives you a new array, but the elements are the same references. For deep independence, you need a deep clone.

---

**Pitfall 8: Mutating an array while iterating it**

```js
const arr = [1, 2, 3, 4, 5];
for (const item of arr) {
  if (item === 3) arr.splice(arr.indexOf(item), 1); // removes 3
  console.log(item); // 1, 2, 3, 5 — skips 4!
}
```

Modifying array length during `for...of` produces surprising results because the iterator captures a reference to the array, not a snapshot. Collect items to remove, then process after the loop.

---

## Terms used

**Array** — An object whose keys are non-negative integer indices, with a maintained `length` property and a rich set of methods on `Array.prototype`.

**Mutating method** — An array method that modifies the array in place and typically returns the modified array or a count (e.g., `push`, `sort`, `splice`).

**Non-mutating method** — An array method that returns a new value and leaves the original array unchanged (e.g., `map`, `filter`, `slice`).

**Map** — A key-value collection that accepts any value as a key, preserves insertion order, and exposes `.size`, `.get()`, `.set()`, `.has()`, `.delete()`.

**Set** — A collection of unique values that preserves insertion order, deduplicates using SameValueZero equality, and exposes `.size`, `.add()`, `.has()`, `.delete()`.

**WeakMap** — A key-value collection with object-only keys held weakly; entries are automatically removed when the key object has no other strong references. Not iterable.

**WeakSet** — A collection of objects held weakly; used for membership tagging without preventing GC. Not iterable.

**Iterable protocol** — The contract requiring an object to expose a `[Symbol.iterator]()` method that returns an iterator.

**Iterator protocol** — The contract requiring an object to expose a `next()` method returning `{ value, done }` pairs.

**Symbol.iterator** — The well-known Symbol that identifies the method JavaScript calls to begin iteration.

**SameValueZero** — The equality algorithm used by Map keys and Set values: same as `===` except `NaN` equals `NaN`.

**for...of** — A loop that consumes any iterable by calling `[Symbol.iterator]()` and advancing through `next()` calls.

**for...in** — A loop that enumerates the own and inherited enumerable string keys of an object; generally avoided on arrays.

**Spread operator (`...`)** — When applied to an iterable (e.g., `[...x]`), pulls all values out by invoking the iterator protocol.

**Destructuring** — Syntax that pulls values from an iterable (or properties from an object) into named variables; array destructuring consumes the iterable protocol.

**`Array.from`** — Converts any iterable or array-like to an array, with an optional mapping function as a second argument.

---

## Going deeper

The iteration protocol is not just a consumer feature — you can also **produce** values lazily through it. The next rung (L07) covers the event loop and async; the rung after that (L08) extends the iterator protocol with **generator functions** (`function*`), which let you pause execution mid-function and resume it, and **async generators** (`async function*`), which combine lazy production with awaitable values. A generator is nothing more than a function that automatically manages the state machine you wrote by hand in the `paginated` example above — the raw `{ value, done }` contract is exactly the prerequisite for generators to make sense.

---

## Check yourself

1. Why does a regular Map cause a memory leak when keyed by DOM nodes, but a WeakMap does not?
2. What does `[Symbol.iterator]()` need to return, and what method must that return value have?
3. Name two consumers of the iterable protocol other than `for...of`.
4. When should you reach for a plain object over a Map?
5. Why does `[...counter]` return `[]` the second time when the iterable returns `this` as its iterator?

<details><summary>Answers</summary>

1. A Map holds strong references to its keys, so even after the DOM node is removed from the page, the Map keeps it (and its entry) alive. A WeakMap holds keys weakly: once no other strong reference to the node exists, the GC can reclaim it and the entry disappears automatically.
2. It must return an **iterator**: an object with a `next()` method that returns `{ value, done }` objects, with `done: true` signaling the end.
3. Any two of: spread `[...x]`, array destructuring `const [a, b] = x`, `Array.from(x)`, `new Map(x)` / `new Set(x)`, `Promise.all(x)` / `Promise.race(x)`, `yield*`.
4. When all keys are known strings (or symbols) at write time, you access them by name rather than iterating, and you don't need `.size` or non-string keys — e.g., a fixed configuration shape.
5. Because the iterable and the iterator are the same object, iteration state (`count`) lives on it and is never reset. The first spread exhausts it; the second spread gets `done: true` immediately. Returning a fresh iterator object from `[Symbol.iterator]()` fixes this.

</details>

---

## TL;DR

- Arrays are objects with integer-string keys and a synced `length`; know which methods mutate (`push`, `sort`, `splice`) vs return new values (`map`, `filter`, `slice`) — default to non-mutating.
- Plain Object: fixed, known string keys accessed by name. Map: any key type, guaranteed insertion order, O(1) `.size`, no prototype baggage.
- Set: unique values via SameValueZero (reference identity for objects, `NaN` equals `NaN`); dedupe with `[...new Set(arr)]`.
- WeakMap/WeakSet: object keys held weakly — entries vanish with GC; not iterable, no `.size`. Use for caches and tags keyed by objects (e.g., DOM nodes).
- Iterable protocol: `[Symbol.iterator]()` returns an iterator; iterator protocol: `next()` returns `{ value, done }`.
- Consumers of iterables: `for...of`, spread, destructuring, `Array.from`, `new Map/Set`, `Promise.all`, `yield*`.
- Return a **fresh** iterator from `[Symbol.iterator]()` — returning `this` makes the iterable single-use.
- Never `for...in` on arrays; `sort()` without a comparator sorts lexicographically; spread copies are shallow; don't mutate an array mid-`for...of`.
