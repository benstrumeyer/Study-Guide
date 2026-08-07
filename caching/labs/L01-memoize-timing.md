# Memoize & timing

> A cache is a faster copy of something slower — memoization is the simplest possible cache: remember what the function returned last time so you never compute it twice.

## Intuition

Picture a chef who is asked the same prep question over and over: "How many grams of butter in one stick?" They calculate it once, write the answer on a sticky note, and every time someone asks again they just glance at the note — no calculation, instant answer.

That sticky note is the cache. The note-pad is the `Map`. Looking up the note is a **cache hit**. Calculating for the first time (before the note exists) is a **cache miss**. The only downside: if the answer changes (a new butter brand ships), the old note is wrong — that's the start of **cache invalidation**, the topic that makes caching hard.

This same pattern scales from a sticky note all the way to a CDN edge node holding a gigabyte of video: **fast copy, slow origin, lookup first**.

## What's actually happening

**Memoization** wraps a pure function — one that always returns the same output for the same input — in a closure that holds a lookup table (a `Map` in JavaScript). Before calling the real function it checks the map:

- **Hit** — the key is in the map; return the stored value immediately. Time cost: O(1) map lookup, typically sub-millisecond.
- **Miss** — the key is absent; call the real function, store the result, return it. Time cost: whatever the real function costs.

```ts
function memoize<T, R>(fn: (arg: T) => R): (arg: T) => R {
  const cache = new Map<T, R>();
  return (arg: T) => {
    if (cache.has(arg)) return cache.get(arg) as R;
    const result = fn(arg);
    cache.set(arg, result);
    return result;
  };
}
```

The `Map` is captured in the closure — it lives as long as the wrapper function lives. That's the **in-process cache**: it lives inside the same JavaScript process, in the same memory, and is gone when the process restarts.

**Why caching matters in general**

Every system has a speed hierarchy: CPU register → L1/L2/L3 cache → RAM → disk → network. Each step is roughly 10–1000× slower than the last. Caching means promoting data from a slower tier to a faster one. Memoization does this at the application layer (RAM). Redis does it between your app process and your database. A CDN does it between the user's browser and your origin server.

**What a CDN is**

A Content Delivery Network is a geographically distributed set of servers (called **edge nodes** or **PoPs**) that cache your static and semi-static responses close to users. When a user in Tokyo requests your image, they hit a Tokyo edge node instead of your US-East origin — a 5 ms round-trip instead of 180 ms. If the edge node has the file cached, it returns it immediately. If not (a miss), it fetches from origin, caches it, and serves it — just like memoize but for HTTP responses.

## Walkthrough

The PoC has two ways to drive the demo: a manual call and a preset sequence.

**Manual call**

1. Pick an input `n` using the quick-select buttons or the slider. Fibonacci(n) is the "slow function" — it burns ~200 ms of CPU on purpose so the speedup is viscerally obvious.
2. Click **Call fib(n)**. The first call is a **MISS** — the entry is absent from the `Map`, so `slowFibonacci` runs and the result is stored. You see ~200 ms in the timing badge.
3. Click the same input again. This time it is a **HIT** — `cache.has(n)` is true, the stored value is returned immediately, and the timing drops below 1 ms.
4. Click **Reset cache** to destroy the `Map` and start over. All previously cached inputs become misses again.

**Preset sequence**

Click **Run preset** to execute the sequence `fib(5, 10, 20, 30, 5, 10, 20, 5)` automatically. The first four calls are misses (~200 ms each). The next four are repeats — all hits, all sub-millisecond. The call log and the stats bar update live so you can see the hit rate climb.

**The stats bar** always shows total calls, hits, and misses. Hit rate = hits / total. A well-tuned cache aims for a high hit rate; a low hit rate means either the working set is too large, the TTL is too short, or the cache isn't being shared (e.g., multiple processes each with their own cold Map).

**Edge cases to explore**

- Every distinct input is a separate cache entry. fib(5) and fib(6) never share a hit.
- There is no TTL here — cached results live forever in this demo. In production you'd add expiry to prevent serving stale data.
- The cache is not bounded — if you called every value from 1 to 10,000, the Map would grow to 10,000 entries. Production memos add LRU eviction.

## Tools

- **`Map`** — JavaScript's built-in hash map; O(1) get/set for primitive keys. Use it as the backing store for any in-process cache.
- **`performance.now()`** — high-resolution wall-clock timer (sub-millisecond on modern browsers). Use it to measure how long a computation actually takes, not just estimate.
- **React `useRef`** — stores the memoized function across re-renders without triggering re-renders itself. The right hook when you need mutable, render-stable state.
- **Chrome DevTools → Performance panel** — record a trace to see exactly where CPU time goes; use it to confirm a memoized function's execution time collapses to near zero on hits.
- **Chrome DevTools → Memory panel (Heap snapshot)** — visualize how large a `Map` has grown; use it when you suspect an unbounded cache is leaking memory.
- **`lodash.memoize` / `memoizee`** — production-ready memoize with LRU eviction and TTL options; reach for these instead of a hand-rolled `Map` when you need bounded caching.
- **Redis** — the standard external cache for multi-process / multi-server scenarios; same hit/miss logic but shared across every instance of your service.
- **CDN (Cloudflare, Fastly, CloudFront)** — HTTP-layer cache at the edge; same idea as memoize but keyed on URL + request headers, with `Cache-Control` headers as the TTL knob.
