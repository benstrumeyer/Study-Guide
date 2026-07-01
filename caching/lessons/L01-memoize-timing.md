# L01 — Memoization & the Timing Instinct

> **A cache is a faster copy of something slower**: check the copy first, fall back to the original only on a miss, and measure the win as a real number before you trust it.

**Tier:** Beginner  ·  **Lesson handle:** A hand-written `memoize` wrapper around a deliberately slow function, a timing harness that prints cold-call time, warm-call time, and speedup factor, plus a one-line comment naming exactly when the cached value would become wrong.

---

## Intuition

Picture a head chef running a busy kitchen. Every ten minutes a line cook shouts the same question across the pass: "Chef, how long does the duck breast need to rest?" The chef could stop what she's doing, mentally reconstruct the entire recipe, and answer fresh every time. Or — and this is what she actually does — she grabs a yellow sticky note, writes *duck breast: 8 minutes*, and slaps it on the side of the expediting station. Next time someone asks, she glances left, reads the note, and answers in under a second. The duck breast didn't get faster. The recipe didn't change. The sticky note is simply a faster copy of a slower source.

That sticky note is a cache. The expediting station's wall is the store — in our code, a `Map`. The moment the chef reads the note without opening a cookbook, that is a **cache hit**. The first time she had to think hard and then write the note down, that was a **cache miss followed by a write-back**. If she peels the note off because the recipe changed, that is **eviction** — deliberately discarding the copy so the next miss forces a fresh answer.

Now notice something: if the duck breast recipe genuinely never changes, the sticky note is perfect forever. But if someone updates the recipe — maybe the new sous-chef switches to a hotter pan and now it needs only six minutes — the note becomes a lie. The chef is confidently giving wrong instructions. The copy is stale. This is the first crack in every caching system you will ever build, and it appears right here at the simplest possible level: memoizing a single function.

The beautiful thing is that this same shape — sticky note, wall, hit, miss, eviction, staleness — scales from a `Map` in one JavaScript file all the way to a CDN edge node serving millions of requests per second. The vocabulary does not change. The trade-offs do not change. The danger does not change. Only the latency numbers and the blast radius get larger. Start here, understand it completely, and the rest of the ladder is recognizing the same pattern at each new scale.

---

## What's actually happening

### What memoization is

Memoization is the practice of making a function remember its own results. The first time you call `slowFn(42)`, it does the real work and produces an answer. Memoization says: store that answer somewhere, keyed by the argument `42`. The second time you call `slowFn(42)`, skip the real work entirely — just return the stored answer.

The word comes from Latin *memorandum* (a thing to be remembered). It is not the same as "memorization" — you are not memorizing the function, you are giving it a memory. Programmers sometimes conflate the two words; do not let that confuse you.

The store is almost always a key/value structure. In JavaScript, a plain `Map` is idiomatic because it handles non-string keys correctly and has predictable performance. In Python, a `dict` is the natural choice. The key is whatever makes the inputs unique enough to distinguish one result from another. For a single-argument numeric function, the number itself is a fine key. For multi-argument functions, you need to think more carefully — more on this in the Pitfalls section.

### Hit, miss, and eviction defined precisely

These three words appear in every caching conversation for the rest of your career. Define them once, define them tightly.

A **cache hit** is: the key was present in the store, so we returned the stored value without touching the origin. The origin — the slow thing — was never called. In code this is an `if (cache.has(key)) return cache.get(key)` that returns early.

A **cache miss** is: the key was absent from the store, so we fell through to the origin, paid the full cost, got the real answer, stored it, and returned it. A miss always touches the origin. A miss also always populates the store (in a basic memoize — some caches choose not to, but set that aside for now).

**Eviction** is: deliberately or automatically removing an entry from the store. Deliberate eviction is when you say "the recipe changed, peel off the sticky note." Automatic eviction happens when the store has a limited size and needs to make room for a new entry — it applies an **eviction policy** (most commonly LRU, least-recently-used: throw out the entry you accessed longest ago). A basic `Map`-based memoize has no eviction policy, which is a real problem we will discuss in the Pitfalls section.

### The origin

**Origin** is the thing the cache is in front of. For a memoized function, the origin is the function body itself — the CPU cycles, the database query, the network call, whatever makes it expensive. For an HTTP cache, the origin is the server. For Redis in front of a database, the origin is the database. The term is consistent across every layer of the caching stack. Always know what your origin is, because a cache miss means paying the origin's full cost.

### Why memoization within one call-site is safe — sometimes

The reason a basic memoize can work correctly is that some functions are **pure**: given the same inputs, they always return the same output, and they have no side effects. If `computePrimeFactors(840)` will return `[2, 2, 2, 3, 5, 7]` today, tomorrow, next year, and in any universe where arithmetic works, then caching that result is not just safe — it is obviously correct. The copy cannot lie because the original cannot change.

This is the key question to ask before memoizing anything: *Is the output fully determined by the inputs, and will that relationship hold for as long as the cached value might be used?* If yes, memoize freely. If no, you are not caching; you are scheduling a future lie.

### When the origin can change underneath you — staleness

Now consider a different function: `getUserDisplayName(userId)`. You call it with `userId = 17`, it hits the database and returns `"Maria Vasquez"`. You store that in your Map. Tomorrow Maria updates her display name to "Maria V." Your function is called again with `userId = 17`. You get a cache hit. You return `"Maria Vasquez"`. You have just lied.

This is **staleness**: the cached value no longer matches what the origin would return. The copy disagrees with the source of truth. Staleness is not a failure mode to avoid — it is a fundamental property of every cache everywhere. You cannot have a cache that is both always fast and always perfectly fresh. The entire discipline of caching is about choosing where on that spectrum to sit, for which data, and then making that choice explicit and deliberate.

At Rung 1 you do not need to solve staleness. You need to see it clearly and name it. When you write your memoize wrapper, you will add exactly one comment: *"This value becomes wrong when [the thing it represents changes]."* That comment is the beginning of cache design.

### The same shape at every scale

This is worth spending a moment on because it is one of those structural insights that makes the whole caching ladder feel unified rather than like ten separate topics.

A sticky note on a kitchen wall has a **store** (the note), an **origin** (the chef's memory and cookbook), a **key** (the question asked), a **value** (the answer), and a **staleness condition** (the recipe changes).

A `Map` in a Node.js process has a **store** (the Map), an **origin** (the slow function), a **key** (the function arguments), a **value** (the return value), and a **staleness condition** (the underlying data changes).

A Redis cluster in front of a PostgreSQL database has a **store** (Redis), an **origin** (PostgreSQL), a **key** (usually a namespaced string like `user:17:display_name`), a **value** (the serialized result), and a **staleness condition** (a database row changes).

A CDN edge node in front of an application server has a **store** (the edge's disk or memory), an **origin** (the app server), a **key** (the URL plus any relevant headers), a **value** (the HTTP response), and a **staleness condition** (the content on the server changes).

Same shape. Same vocabulary. Different numbers. When you understand Rung 1 to the bone, you are already 60% of the way to understanding the entire ladder, because you already know the shape. The remaining 40% is learning how each layer controls staleness, how layers compose, and what failure modes emerge at scale.

### Timing: prove the win as a number

One of the most common mistakes in caching is adding a cache, feeling good about it, and shipping without measuring anything. "It must be faster" is not engineering — it is wishful thinking. Sometimes the cache is slower than you expected. Sometimes the hit rate is terrible and the miss overhead negates the gain. Sometimes the function was never the bottleneck and caching it bought nothing at all.

The discipline of **timing instinct** means you always produce a cold-call number and a warm-call number, and you compute a speedup factor — a real ratio, not a vibe. If the speedup factor is 500x, great, ship it. If it is 1.3x, ask why before committing to the complexity. If it is 0.9x, your cache is slower than not caching; that needs an explanation.

For a memoized function, cold call means the very first invocation with a given argument — the map is empty, there is a guaranteed miss, and you pay the full origin cost. Warm call means any subsequent invocation with the same argument — there is a guaranteed hit, and you pay only the map lookup cost. The ratio between those two durations is your speedup factor.

In JavaScript, `performance.now()` gives sub-millisecond timing. For a function that takes tens or hundreds of milliseconds, wrapping it in a simple before/after is sufficient. For functions that take microseconds, you need to call them in a loop and average, because the timer resolution is not fine enough for a single measurement. Know which situation you are in.

---

## The workflow (copy this)

Follow these steps in order. Do not skip the timing step.

1. **Write the slow function.** Make it genuinely slow — a `sleep`-equivalent or a heavy computation. If you are prototyping, a `sleep(200)` (two hundred milliseconds) is fine. The key property: same input always produces same output. Call it `slowFn`. Verify it works by calling it directly once.

2. **Write a `memoize` wrapper.** The wrapper takes any function as its argument and returns a new function that has a `Map` attached. When the returned function is called, it checks the map for the key before calling the original. On a miss it calls the original, stores the result, and returns it. On a hit it returns the stored result immediately. No framework, no library — write it by hand so you understand every line.

3. **Wrap your slow function.** `const memoSlowFn = memoize(slowFn)`. From this point on, use the wrapped version.

4. **Build a timing harness.** Before the cold call, record `t0 = performance.now()`. Call `memoSlowFn` with a specific argument. Record `t1 = performance.now()`. The cold-call duration is `t1 - t0`. Immediately repeat the same call with the same argument — record `t2` before and `t3` after. The warm-call duration is `t3 - t2`. Compute speedup as `coldDuration / warmDuration`.

5. **Print the results.** Log cold time, warm time, and speedup factor. Read the numbers. If anything looks wrong — warm call takes as long as cold, speedup is less than 2x — stop and debug before moving on.

6. **Add the staleness comment.** Above or inside your `memoize` call site, add a comment: `// Stale when: [name the exact condition under which the origin's answer would differ from the cached value]`. This comment forces you to think about the assumption you are making. It will feel awkward on a toy example. That awkwardness is the point.

7. **Inspect the Map.** After both calls, log `memoSlowFn.cache.size` (if you exposed the map on the wrapper). Confirm it is 1. This is the entire cache: one entry, one key, one value.

---

## Produce the artifact

Copy this into a file called `memoize-harness.js` and fill in the marked sections.

```js
// memoize-harness.js
// Rung 1 artifact: hand-written memoize wrapper + timing harness

// ─── 1. The slow function ────────────────────────────────────────────────────
// Replace this with whatever expensive computation you want to demonstrate.
// IMPORTANT: must be pure — same input always produces same output.
function slowFn(n) {
  // Simulate a slow operation: spin for ~200 ms
  const end = Date.now() + 200;
  while (Date.now() < end) { /* busy wait */ }
  return n * n; // trivial result; the cost is purely in the delay
}

// ─── 2. The memoize wrapper ───────────────────────────────────────────────────
function memoize(fn) {
  const cache = new Map();

  function memoized(...args) {
    // Build a cache key from all arguments.
    // For primitive arguments this is fine. See Pitfalls for the object case.
    const key = JSON.stringify(args);

    if (cache.has(key)) {
      return cache.get(key); // HIT — never calls fn
    }

    const result = fn(...args); // MISS — call the origin
    cache.set(key, result);     // write-back: populate the store
    return result;
  }

  memoized.cache = cache; // expose for inspection
  return memoized;
}

// ─── 3. Wrap the slow function ───────────────────────────────────────────────
// Stale when: [FILL IN — e.g., "the squaring formula changes" or, for a
//              real function, "the database row for key N is updated"]
const memoSlowFn = memoize(slowFn);

// ─── 4 & 5. Timing harness ───────────────────────────────────────────────────
const ARG = 7; // the argument we will call both times

const t0 = performance.now();
const coldResult = memoSlowFn(ARG);
const t1 = performance.now();
const coldMs = t1 - t0;

const t2 = performance.now();
const warmResult = memoSlowFn(ARG);
const t3 = performance.now();
const warmMs = t3 - t2;

const speedup = coldMs / warmMs;

console.log(`Argument:    ${ARG}`);
console.log(`Cold call:   ${coldMs.toFixed(3)} ms  →  result: ${coldResult}`);
console.log(`Warm call:   ${warmMs.toFixed(3)} ms  →  result: ${warmResult}`);
console.log(`Speedup:     ${speedup.toFixed(0)}x`);
console.log(`Cache size:  ${memoSlowFn.cache.size} entry`);

// ─── What to expect ──────────────────────────────────────────────────────────
// Cold call:  ~200 ms (pays the full busy-wait)
// Warm call:  < 1 ms  (Map.get is a hash-table lookup)
// Speedup:    200x – 500x depending on your machine
//
// If warm call is unexpectedly slow, check that you are passing the same
// argument both times (same value, not a new object reference).
```

The staleness note (fill in the blank in the `Stale when:` comment) is the minimum required artifact. A complete answer names a concrete real-world condition, not just "data changes." For the toy `slowFn` above, an honest note might be: *"Stale when: never — squaring is a mathematical identity; there is no origin that can change. Safe to cache indefinitely."* For a real function querying a database: *"Stale when: the row for key N is updated or deleted in the users table."*

---

## Pitfalls

**Pitfall 1: Caching an impure function**

The tell: your memoized function returns results that seem plausible but occasionally wrong — a timestamp that never advances, a random number that always repeats, a counter that stops incrementing.

Fix: Before memoizing any function, ask one question out loud: "Does this function depend on anything other than its arguments?" If yes — system clock, random seed, global state, I/O, a database — it is not pure, and memoization will produce stale results from the first warm call onward. Either remove the impurity (pass the timestamp as an argument), or accept that your cache needs an expiry mechanism (covered at Rung 2 and beyond with TTL). A memoize wrapper with no TTL is only correct for pure functions.

**Pitfall 2: Unbounded Map growth — no eviction**

The tell: your process memory climbs indefinitely. You memoize a function called with thousands of distinct arguments over the lifetime of a server process, and the Map grows to hold all of them. Eventually you hit an out-of-memory error or the garbage collector starts thrashing.

Fix: A plain `Map` has no eviction policy. It never forgets anything. For a function with a small, bounded input space (five possible user IDs, twelve possible locale codes) this is fine. For a function called with unbounded inputs (arbitrary URLs, arbitrary user-supplied strings), you must either add a size cap with an eviction policy (LRU is the standard choice — see Rung 2 for the Redis analogue) or accept that the Map is a session-scoped cache that gets discarded when the process ends. Name the bound explicitly in a comment. If you cannot name it, you do not have a plan.

**Pitfall 3: Keying by object identity instead of object value**

The tell: every call is a miss even though you are passing "the same" arguments. Cache size grows one entry per call. You see a speedup of exactly 1x — caching bought nothing.

Fix: In JavaScript, `{}` === `{}` is false — two object literals with identical contents are distinct references. If you use an object as a Map key directly, you will get a different key slot for every call even if the objects are deeply equal. The `JSON.stringify(args)` approach in the artifact handles this for plain objects and arrays, but it has its own edge cases (key ordering, `undefined` values, circular references). For production code, choose a stable serialization strategy appropriate to your argument type. For primitives — numbers, strings, booleans — direct keying is fine.

**Pitfall 4: Mutating the cached return value**

The tell: after a warm hit, the result looks different from the cold result — fields have been added or removed, arrays have been shuffled. Bugs are intermittent and depend on call order.

Fix: When you return a value from the cache, you are returning a reference to the same object that is stored in the Map. If the caller mutates it — pushes to an array, writes a property — they are mutating the cached entry itself. Every subsequent call will see the mutated version. Fix this by either returning a deep copy from the cache (`structuredClone(cache.get(key))` in modern JavaScript) or by making the return value immutable (`Object.freeze`). For primitive return values — numbers, strings — this is a non-issue, which is one reason toy examples always return numbers. Be conscious of the difference when you move to real data.

**Pitfall 5: Assuming the win without measuring**

The tell: you add memoization, say "that should be faster," and ship. Later you discover the function was called with 10,000 distinct arguments, producing a hit rate near zero, while the JSON.stringify key-building overhead added measurable cost to every miss. Or you discover the function took 0.3 ms to begin with and the cache saved 0.1 ms — invisible in any real workload.

Fix: Run the timing harness from this lesson's workflow every time you add a cache. Record the cold time, warm time, speedup factor, and realistic hit rate. A speedup of 200x means nothing if your hit rate is 0.5%. The actual throughput improvement is roughly `speedup × hit_rate`, and that number needs to be large enough to justify the complexity and the staleness risk you are accepting. Measure first. Ship second.

**Pitfall 6: Forgetting that the cache is not the source of truth**

The tell: a bug report says "the data is wrong" and it takes you two hours to realize the database was updated but the cache was never cleared. The symptom looks like a data bug but it is actually a staleness bug.

Fix: When you add any cache, document — in the code, not just in your head — what the source of truth is and under what conditions the cached value diverges from it. This is the staleness comment from Step 6 of the workflow. It is not optional. A cache without a staleness contract is a landmine with a timer you cannot see.

---

## Terms used

- **Cache**: A faster copy of something slower, held closer to the consumer. The defining property is that the cache is not the source of truth — it is a copy, and copies can become wrong.

- **Memoization**: A specific caching technique where a function stores its return values, keyed by its input arguments, so repeated calls with the same arguments skip the function body entirely.

- **Cache hit**: An access where the requested key was found in the store, so the origin was not contacted. The caller received a stored value.

- **Cache miss**: An access where the requested key was absent from the store, so the origin was contacted, the result was computed and stored, and then returned.

- **Eviction**: The removal of one or more entries from a cache store. Eviction can be explicit (you delete a key) or automatic (the store is full and applies an eviction policy to make room).

- **Eviction policy**: The rule used to decide which entry to remove when automatic eviction is needed. LRU (least-recently-used) is the most common: discard the entry that was accessed longest ago.

- **Origin**: The authoritative, slower source that the cache sits in front of. A cache miss always contacts the origin. The origin is the source of truth; the cache is a copy.

- **Source of truth**: The system that holds the definitive, always-correct version of a value. Every cache implicitly has a source of truth it is a copy of.

- **Staleness**: The condition where a cached value no longer matches what the origin would return today. Staleness is not a bug — it is an inherent property of any cache. Managing it is the central challenge of cache design.

- **Freshness-vs-speed trade-off**: The unavoidable tension: the longer you keep a cached value, the faster and cheaper your system becomes, but the more out-of-date that value may be. Every caching decision places you somewhere on this spectrum, explicitly or not.

- **In-process cache**: A cache that lives inside the same process as the code using it — a Map, a dict, a local variable. Access is extremely fast (nanoseconds) but the cache is not shared across processes or machines, and it disappears when the process exits.

---

## Going deeper

**Read:** The Wikipedia article on memoization is short and accurate. Read the section on "Functional memoization" to see how the concept generalizes to higher-order functions. Then read about LRU cache implementation — the classic version uses a doubly-linked list behind a hash map — to understand how eviction policies work mechanically.

**Practice:** Extend your `memoize` wrapper with a `maxSize` argument. When the Map reaches `maxSize` entries, evict the least-recently-used entry before adding a new one. To track recency, maintain a separate array or doubly-linked list of keys in access order. This is the core of every bounded in-process cache. Verify with a test that the Map never exceeds `maxSize` entries. Time the overhead the LRU bookkeeping adds to each hit and miss — you will find it is still far smaller than the origin cost for anything genuinely expensive.

**Practice:** Change `slowFn` to call `Date.now()` and return the current timestamp. Observe that memoization breaks: every warm call returns the timestamp from the cold call, which is wrong. This is the impure-function pitfall made visible. Then ask: "What would I need to add to fix this?" The answer — an expiry time per entry, checked on each hit — is exactly what a TTL does. You have just discovered why TTLs exist.

**Bridge to Rung 2:** Everything so far lives in one process, in memory, in a Map. The moment you run two Node.js processes (two servers behind a load balancer, for example), you have two separate Maps, two separate caches, and no coordination between them. A write that invalidates a cache entry in process A does nothing to process B's Map. To share a cache across processes and machines, you need a separate, centralized cache store — and that is exactly what Redis is. Rung 2 takes the same hit/miss/write-back pattern you built here and shows you how to do it with Redis, which also introduces TTL as the basic mechanism for expressing staleness tolerance. The mental model is identical. The infrastructure is just bigger.
