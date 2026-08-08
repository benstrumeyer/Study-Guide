# Caching Patterns and Stampede Control
> **The cache is not magic**: every read-through and write strategy is a deliberate contract with your database — and a hot expiring key without a plan is a self-inflicted outage.

**Tier:** Novice  ·  **Lesson handle:** Implement cache-aside in front of a slow data source, then deliberately trigger a stampede on a hot key expiring and add a mitigation (a short lock or jittered TTL) — measure the difference in backend load.

---

## Intuition

Imagine your local library has one copy of a wildly popular novel. Normally the librarian fetches books from a massive off-site warehouse that takes 30 seconds to deliver. The library's front shelf is a cache: if the book is there, you grab it in seconds. If it is not there (a "miss"), somebody has to go to the warehouse.

Now imagine 500 students all line up the moment the shelf copy expires at midnight. Every single one of them triggers a warehouse request at the same instant. The warehouse buckles. That is a cache stampede.

Redis as a cache is that front shelf. Your database is the warehouse. Most of the time, Redis makes reads feel instant. But the moment a popular key expires and you have no plan for that moment, every concurrent reader sprints to the database simultaneously — producing a spike of backend load that is proportional to your traffic, not your careful engineering.

This lesson is about that contract: how reads and writes flow through the cache, how you know when cached data is out of date, and what you do to stop the stampede when the shelf goes empty.

---

## What's Actually Happening

### The four caching strategies

There is not one way to cache. There are four common patterns, each with a different answer to the question: "who is responsible for keeping the cache in sync with the database?"

#### 1. Cache-aside (lazy loading)

Cache-aside is the most common pattern and the one you should reach for by default. The application owns all the logic.

```
Read path:
  1. Check Redis for the key.
  2. If HIT  → return cached value.
  3. If MISS → query the database.
  4.           Write result into Redis with a TTL.
  5.           Return the value.

Write path:
  1. Write the new value to the database.
  2. DELETE (or update) the key in Redis.
```

The critical insight in the write path: you almost always **delete** the key rather than updating it. Updating sounds more efficient, but it introduces a race: two concurrent writers can interleave such that the older value wins. Deleting forces the next read to re-populate from the freshest database state.

The staleness window is bounded by your TTL. Between a database write and the next cache miss (or key expiry), readers may see old data. That is acceptable for most use cases.

#### 2. Read-through

A read-through cache sits in front of the database and handles population automatically. The application always reads from the cache; the cache layer itself calls the database on a miss and stores the result transparently.

The difference from cache-aside is ownership: in read-through, the cache (or a cache client library) is responsible for population. The application code is simpler — it just calls `cache.get(key)` — but the cache layer needs to know how to talk to your database. This is common in managed solutions (e.g., AWS ElastiCache with write-through support) but less typical when you're talking directly to Redis.

#### 3. Write-through

On every write, the application updates both the cache and the database synchronously before returning to the caller. The cache is never stale because it is always updated alongside the source of truth.

The tradeoff: higher write latency (you're doing two writes), and you pay to cache data that may never be read. Write-through is appropriate when read-after-write consistency is critical and cache misses are expensive.

#### 4. Write-behind (write-back)

The application writes to the cache only. The cache layer asynchronously flushes to the database later. Writes are fast; reads always hit cache. The danger: if Redis goes down before the flush, you lose data. This pattern trades durability for write throughput, and demands careful thought about what you can afford to lose.

---

### Cache invalidation: why it's genuinely hard

Phil Karlton's observation — "there are only two hard things in computer science: cache invalidation and naming things" — is not a joke. It is a warning.

The problem is consistency across two systems that can fail independently.

Consider:

1. You update a user's profile in the database.
2. You attempt to delete the Redis key.
3. Redis is momentarily unreachable. The delete fails.
4. Now the database has new data; Redis has stale data.
5. The TTL is 10 minutes. Readers get the wrong profile for up to 10 minutes.

This is not an edge case. Networks partition. Redis restarts. Deploys happen. Any invalidation strategy must answer: what happens when the invalidation step fails?

**Strategy A: TTL as the safety net.** Always set a TTL. Even if your explicit invalidation logic fails, the stale key will eventually expire. The question is: what staleness window is acceptable? For a product listing on an e-commerce site, 60 seconds of staleness is usually fine. For an account balance, it is not.

**Strategy B: Event-driven invalidation.** Rather than invalidating synchronously in the write path, publish a "data changed" event to a queue. A consumer invalidates cache keys asynchronously. This decouples the write path from cache invalidation but adds latency and infrastructure. It also shifts the failure mode: if the consumer is behind, staleness grows.

**Strategy C: Version tagging / cache busting.** Include a version number in the key: `user:42:v7`. When you update user 42, you don't invalidate — you just start writing to `user:42:v8`. Old keys eventually expire. This is elegant and race-free, but it means you can never reuse old versions, and key proliferation requires careful TTL discipline.

**The honest truth:** there is no perfect invalidation strategy. Every approach trades correctness, availability, latency, and complexity. The job is to choose the tradeoff that matches what your application can tolerate.

---

### TTL as an invalidation crutch

TTL is seductive because it is simple. Set an expiry, and the cache self-heals. No invalidation logic required.

The problem: TTL-only invalidation means your cache is never consistent with the database — it is always eventually consistent, bounded by the TTL window. For reads that happen one second before expiry, the data might be almost as old as the TTL itself.

Use TTL as a backstop, not as your primary invalidation mechanism. Where you can, do explicit invalidation on write. Where you cannot (because you don't control the write path, or because events are unpredictable), use a TTL short enough that staleness is acceptable.

---

### The thundering herd / cache stampede

When a hot key expires, every concurrent request for that key finds a miss at the same instant. Every one of them then queries the database. If you have 1,000 requests per second hitting that key, you generate 1,000 simultaneous database queries in the milliseconds after expiry. Your database, which was handling 1 query per second for that row (because 999 were served from cache), is now asked to handle a spike orders of magnitude higher.

This is not a pathological edge case. It is the normal behavior of a popular cache key under load. The more effective your cache is at absorbing traffic, the more abrupt the spike when it misses.

Four mitigations exist. You should know all of them and choose based on your context.

#### Mitigation 1: Per-key locking (mutex)

When a miss occurs, before querying the database, acquire a short-lived Redis lock for that specific key. Only the request that acquires the lock queries the database and repopulates the cache. All other concurrent requests wait or return a stale value.

```python
import redis
import time

r = redis.Redis()
LOCK_TIMEOUT = 5  # seconds
LOCK_KEY = "lock:product:42"
CACHE_KEY = "product:42"

def get_product():
    # Try the cache first
    cached = r.get(CACHE_KEY)
    if cached:
        return cached

    # Cache miss — try to acquire the lock
    acquired = r.set(LOCK_KEY, "1", nx=True, ex=LOCK_TIMEOUT)

    if acquired:
        # We hold the lock — query the database
        result = query_database_for_product(42)
        r.setex(CACHE_KEY, 60, result)
        r.delete(LOCK_KEY)
        return result
    else:
        # Someone else holds the lock — wait briefly and retry
        time.sleep(0.05)
        return get_product()  # retry — cache should be warm now
```

The lock key uses `SET ... NX EX` which is atomic: set only if not exists, with an expiry. The expiry is critical — if the lock-holder crashes, the lock must self-expire or you deadlock.

The tradeoff: requests that don't win the lock must wait. For very high concurrency and slow database queries, this wait can cascade. A common refinement is to return a stale value if one exists (a "stale-while-revalidate" approach) rather than waiting.

```mermaid
sequenceDiagram
    participant A as Client A
    participant B as Client B
    participant R as Redis
    participant DB as Database

    A->>R: GET product:42
    R-->>A: nil (cache miss)
    B->>R: GET product:42
    R-->>B: nil (cache miss)
    A->>R: SET lock:product:42 1 NX EX 5
    R-->>A: OK (lock acquired)
    B->>R: SET lock:product:42 1 NX EX 5
    R-->>B: nil (lock held by A)
    B->>B: sleep and retry
    A->>DB: query product 42
    DB-->>A: product data
    A->>R: SETEX product:42 60 data
    A->>R: DEL lock:product:42
    B->>R: GET product:42
    R-->>B: product data, cache now warm
```
*Only the lock-holder queries the database; everyone else waits and retries against the now-warm cache.*

#### Mitigation 2: Jittered TTLs

The simplest mitigation: don't let all related keys expire at the same time. Add a random offset to each TTL.

```python
import random

BASE_TTL = 300  # 5 minutes
JITTER = 60     # up to 1 minute of jitter

ttl = BASE_TTL + random.randint(0, JITTER)
r.setex(key, ttl, value)
```

If you bulk-populate a cache (e.g., pre-warming after a deploy), without jitter every key expires simultaneously and you get a synchronized stampede. Jitter spreads expiries across time, smoothing the load curve.

Jitter does not prevent stampedes on a single hot key — it prevents synchronized stampedes across many keys. Both problems matter.

#### Mitigation 3: Probabilistic early recomputation (XFetch)

This is the most elegant mitigation and worth understanding even if you don't implement it immediately.

The idea: don't wait for the key to expire. Start recomputing it probabilistically as the expiry approaches, weighted by how long the computation takes. Slow computations should be triggered earlier.

The XFetch algorithm computes a score for each read:

```
current_time - (delta * beta * log(random()))
```

Where `delta` is the time the last recomputation took, and `beta` controls aggressiveness (1.0 is a standard default). When this score exceeds the key's expiry time, the current request triggers a recompute — even though the key is still technically valid. One request shoulders the recompute cost; the key is refreshed before it ever actually expires.

The practical upshot: under the XFetch scheme, a key serving high traffic essentially never expires in a way that all readers see simultaneously. The recompute happens while the old value is still being served.

This is more complex to implement but produces the smoothest behavior of any mitigation strategy.

#### Mitigation 4: Request coalescing (deduplication)

At the application layer (often in a service mesh or a shared in-process cache), multiple concurrent requests for the same key can be collapsed into one. The first request goes to the database; subsequent requests wait for that result rather than issuing their own queries.

This is less about Redis and more about application architecture — a singleflight pattern (the name used in Go's standard library). It is extremely effective because it collapses the fan-out before it ever reaches Redis or the database.

---

### Negative caching

A miss does not just happen for keys that have expired. It happens for keys that never existed. If an attacker (or a bug) generates requests for thousands of non-existent user IDs, each one misses the cache and hits the database.

Negative caching: cache the fact that a key does not exist.

```python
result = r.get(CACHE_KEY)

if result == b"__NULL__":
    return None  # we know this doesn't exist

if result is None:
    # true miss — query the database
    db_result = query_database(id)
    if db_result is None:
        # store a sentinel value with a short TTL
        r.setex(CACHE_KEY, 30, "__NULL__")
        return None
    else:
        r.setex(CACHE_KEY, 300, serialize(db_result))
        return db_result
```

Use a short TTL for negative entries — 30 seconds to a few minutes. You do not want to cache "does not exist" for too long, because the data might legitimately be created soon.

Without negative caching, a miss-storm on non-existent keys is effectively a denial-of-service attack on your database, even if the requests are legitimate.

---

## The Workflow (Copy This)

This is a complete implementation workflow. Follow each step in order.

### Step 0: Define your cache key scheme

Before writing any code, write down your key naming convention.

```
<entity>:<id>            →  product:42
<entity>:<id>:<field>    →  user:99:profile
<scope>:<entity>:<id>    →  us-east:product:42
```

Keys are a shared namespace. Inconsistent naming causes bugs that are hard to trace. Decide on the convention now.

### Step 1: Implement cache-aside for a single entity

```python
import redis
import json
import time

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

# Simulate a slow database (replace with real DB calls)
def fetch_from_db(product_id):
    time.sleep(0.5)  # simulate 500ms query
    return {"id": product_id, "name": f"Product {product_id}", "price": 9.99}

def get_product(product_id):
    cache_key = f"product:{product_id}"

    # 1. Try cache
    cached = r.get(cache_key)
    if cached:
        print(f"  [HIT]  {cache_key}")
        return json.loads(cached)

    # 2. Cache miss — fetch from database
    print(f"  [MISS] {cache_key} — querying database")
    result = fetch_from_db(product_id)

    # 3. Store in cache with TTL
    r.setex(cache_key, 60, json.dumps(result))

    return result

def update_product(product_id, new_data):
    # 1. Write to database first
    write_to_db(product_id, new_data)  # your real DB write

    # 2. Invalidate (delete) the cache key
    cache_key = f"product:{product_id}"
    r.delete(cache_key)
    print(f"  [DEL]  {cache_key}")
```

### Step 2: Verify it works — and measure the miss cost

```python
import time

print("=== First access (cold cache) ===")
start = time.time()
get_product(42)
print(f"  Time: {time.time() - start:.3f}s")

print("\n=== Second access (warm cache) ===")
start = time.time()
get_product(42)
print(f"  Time: {time.time() - start:.3f}s")
```

You should see something like:
```
=== First access (cold cache) ===
  [MISS] product:42 — querying database
  Time: 0.502s

=== Second access (warm cache) ===
  [HIT]  product:42
  Time: 0.001s
```

The 500x difference in latency is why caching exists.

### Step 3: Deliberately trigger a stampede

```python
import threading

def simulate_stampede(product_id, num_threads=50):
    db_calls = []
    lock = threading.Lock()

    def worker():
        # Directly hit "miss" path to simulate simultaneous expiry
        result = fetch_from_db(product_id)  # bypass cache
        with lock:
            db_calls.append(1)

    # Delete the key to simulate expiry
    r.delete(f"product:{product_id}")

    # Fire all threads simultaneously
    threads = [threading.Thread(target=worker) for _ in range(num_threads)]
    start = time.time()
    for t in threads:
        t.start()
    for t in threads:
        t.join()
    elapsed = time.time() - start

    print(f"Stampede: {len(db_calls)} DB calls in {elapsed:.2f}s")

simulate_stampede(42, num_threads=50)
```

You will see all 50 threads hitting the database simultaneously. This is the stampede.

### Step 4: Add a per-key lock mitigation

```python
import redis
import json
import time
import threading

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

def get_product_with_lock(product_id, max_retries=5):
    cache_key = f"product:{product_id}"
    lock_key = f"lock:product:{product_id}"

    for attempt in range(max_retries):
        # 1. Try cache
        cached = r.get(cache_key)
        if cached:
            return json.loads(cached)

        # 2. Try to acquire the lock (atomic SET NX EX)
        acquired = r.set(lock_key, "1", nx=True, ex=5)

        if acquired:
            try:
                # Double-check: another holder may have populated the cache
                cached = r.get(cache_key)
                if cached:
                    return json.loads(cached)

                # We hold the lock — fetch from DB
                result = fetch_from_db(product_id)
                r.setex(cache_key, 60, json.dumps(result))
                return result
            finally:
                r.delete(lock_key)
        else:
            # Someone else is fetching — wait briefly and retry
            time.sleep(0.02 * (attempt + 1))  # small backoff

    # Fallback: query DB directly if lock never acquired
    return fetch_from_db(product_id)
```

### Step 5: Add jitter to prevent synchronized mass-expiry

```python
import random

def set_with_jitter(key, value, base_ttl, jitter_range):
    ttl = base_ttl + random.randint(0, jitter_range)
    r.setex(key, ttl, value)

# Instead of:
r.setex(cache_key, 300, json.dumps(result))

# Use:
set_with_jitter(cache_key, json.dumps(result), base_ttl=300, jitter_range=60)
```

### Step 6: Add negative caching

```python
NEGATIVE_SENTINEL = "__NULL__"
NEGATIVE_TTL = 30  # short — entity might be created soon

def get_product_with_negative_cache(product_id):
    cache_key = f"product:{product_id}"

    cached = r.get(cache_key)
    if cached == NEGATIVE_SENTINEL:
        return None  # known non-existent
    if cached:
        return json.loads(cached)

    # Miss — query DB
    result = fetch_from_db(product_id)

    if result is None:
        r.setex(cache_key, NEGATIVE_TTL, NEGATIVE_SENTINEL)
        return None

    r.setex(cache_key, 300, json.dumps(result))
    return result
```

### Step 7: Measure with vs. without mitigation

Run two benchmarks — 50 concurrent threads hitting an expired key — once with naive cache-aside and once with the lock. Count DB calls. You should see the locked version producing exactly 1 DB call regardless of concurrency.

---

## Produce the Artifact

Below is a complete, runnable module you can copy into a `cache_demo.py` file. Fill in `fetch_from_db` and `write_to_db` with your actual data source calls.

```python
"""
L04 Artifact: Cache-aside with stampede control
Requirements: redis-py  (pip install redis)
              A local Redis instance on localhost:6379
"""

import redis
import json
import time
import random
import threading

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

# ---------------------------------------------------------------------------
# Simulated slow data source (replace with real DB calls)
# ---------------------------------------------------------------------------

_db_call_count = 0
_db_call_lock = threading.Lock()

def fetch_from_db(entity_id):
    global _db_call_count
    with _db_call_lock:
        _db_call_count += 1
    time.sleep(0.1)  # simulate 100ms query
    return {"id": entity_id, "value": f"data-for-{entity_id}"}

def reset_db_counter():
    global _db_call_count
    with _db_call_lock:
        _db_call_count = 0

def get_db_call_count():
    with _db_call_lock:
        return _db_call_count

# ---------------------------------------------------------------------------
# Helpers
# ---------------------------------------------------------------------------

NEGATIVE_SENTINEL = "__NULL__"

def _set_with_jitter(key, value, base_ttl, jitter_range=0):
    ttl = base_ttl + random.randint(0, jitter_range)
    r.setex(key, ttl, value)

# ---------------------------------------------------------------------------
# Strategy A: naive cache-aside (no stampede protection)
# ---------------------------------------------------------------------------

def get_naive(entity_id, ttl=60):
    key = f"entity:{entity_id}"
    cached = r.get(key)
    if cached:
        return json.loads(cached)
    result = fetch_from_db(entity_id)
    if result is None:
        r.setex(key, 30, NEGATIVE_SENTINEL)
        return None
    _set_with_jitter(key, json.dumps(result), base_ttl=ttl, jitter_range=0)
    return result

# ---------------------------------------------------------------------------
# Strategy B: cache-aside with per-key lock (stampede protected)
# ---------------------------------------------------------------------------

def get_protected(entity_id, base_ttl=60, jitter_range=15, max_retries=5):
    key = f"entity:{entity_id}"
    lock_key = f"lock:{key}"

    for attempt in range(max_retries):
        cached = r.get(key)
        if cached == NEGATIVE_SENTINEL:
            return None
        if cached:
            return json.loads(cached)

        # Try to acquire the lock
        acquired = r.set(lock_key, "1", nx=True, ex=5)
        if acquired:
            try:
                # Double-check after acquiring
                cached = r.get(key)
                if cached and cached != NEGATIVE_SENTINEL:
                    return json.loads(cached)

                result = fetch_from_db(entity_id)
                if result is None:
                    r.setex(key, 30, NEGATIVE_SENTINEL)
                    return None
                _set_with_jitter(key, json.dumps(result), base_ttl, jitter_range)
                return result
            finally:
                r.delete(lock_key)
        else:
            # Back off briefly and retry
            time.sleep(0.02 * (attempt + 1))

    # Fallback: go to DB directly rather than fail entirely
    return fetch_from_db(entity_id)

# ---------------------------------------------------------------------------
# Write path: invalidate on update
# ---------------------------------------------------------------------------

def update_entity(entity_id, new_data):
    # 1. Write to database (your real DB call here)
    # write_to_db(entity_id, new_data)

    # 2. Delete the cache key — do NOT update it (avoids race conditions)
    key = f"entity:{entity_id}"
    r.delete(key)
    r.delete(f"lock:{key}")  # clean up any stale lock too

# ---------------------------------------------------------------------------
# Demo: measure DB calls under concurrent load
# ---------------------------------------------------------------------------

def run_stampede_demo():
    entity_id = 1
    NUM_THREADS = 40

    for strategy_name, strategy_fn in [
        ("Naive (no protection)", get_naive),
        ("Protected (per-key lock)", get_protected),
    ]:
        # Force a cold miss
        r.delete(f"entity:{entity_id}")
        r.delete(f"lock:entity:{entity_id}")
        reset_db_counter()

        results = []
        threads = [
            threading.Thread(target=lambda: results.append(strategy_fn(entity_id)))
            for _ in range(NUM_THREADS)
        ]

        start = time.time()
        for t in threads:
            t.start()
        for t in threads:
            t.join()
        elapsed = time.time() - start

        db_calls = get_db_call_count()
        print(f"\n--- {strategy_name} ---")
        print(f"  Threads:  {NUM_THREADS}")
        print(f"  DB calls: {db_calls}  (ideal: 1)")
        print(f"  Elapsed:  {elapsed:.2f}s")

if __name__ == "__main__":
    run_stampede_demo()
```

**Expected output (approximate):**

```
--- Naive (no protection) ---
  Threads:  40
  DB calls: 40  (ideal: 1)
  Elapsed:  0.11s

--- Protected (per-key lock) ---
  Threads:  40
  DB calls: 1   (ideal: 1)
  Elapsed:  0.14s
```

The naive version makes 40 DB calls. The protected version makes 1. The extra 40ms in the protected version is the wait time for non-lock-holders to retry and find the warm cache.

---

## Pitfalls

### Pitfall 1: Updating the cache on write instead of deleting

**Mistake:**
```python
# WRONG — race condition between two concurrent writers
r.setex(cache_key, 60, json.dumps(new_value))
```

**Why it breaks:** Two concurrent writes (A and B) can interleave such that B's DB write finishes last but A's cache write lands last, leaving the cache pointing to A's stale value.

**Fix:** Delete the key on write. Let the next reader repopulate from the database.
```python
r.delete(cache_key)
```

---

### Pitfall 2: Forgetting the lock expiry

**Mistake:**
```python
acquired = r.set(lock_key, "1", nx=True)  # no expiry!
```

**Why it breaks:** If the lock-holder crashes before deleting the lock, the key persists forever. No other thread can ever repopulate the cache. This is a deadlock.

**Fix:** Always set an expiry on the lock key. Choose a duration slightly longer than your worst-case DB query time.

```python
acquired = r.set(lock_key, "1", nx=True, ex=5)
```

---

### Pitfall 3: No double-check after acquiring the lock

**Mistake:**
```python
if acquired:
    result = fetch_from_db(entity_id)  # might already be warm
    r.setex(cache_key, 60, json.dumps(result))
```

**Why it breaks:** Another process may have already populated the cache between your miss and your lock acquisition. You query the DB unnecessarily.

**Fix:** Re-check the cache after acquiring the lock.

```python
if acquired:
    cached = r.get(cache_key)
    if cached:
        return json.loads(cached)  # someone already warmed it
    result = fetch_from_db(entity_id)
    r.setex(cache_key, 60, json.dumps(result))
```

---

### Pitfall 4: Cache stampede from synchronized bulk-loading

**Mistake:** Pre-warming 10,000 cache keys with the same TTL.

```python
for product_id in all_products:
    r.setex(f"product:{product_id}", 300, fetch_from_db(product_id))
```

**Why it breaks:** In 5 minutes, all 10,000 keys expire simultaneously. Traffic that was entirely cache-served suddenly becomes 10,000 concurrent DB queries.

**Fix:** Always add jitter to bulk-loaded keys.

```python
for product_id in all_products:
    ttl = 300 + random.randint(0, 60)
    r.setex(f"product:{product_id}", ttl, fetch_from_db(product_id))
```

---

### Pitfall 5: Missing negative caching on enumerable miss patterns

**Mistake:** An endpoint that queries `/api/users/<id>` and the user does not exist. Each request misses the cache and hits the DB.

**Why it breaks:** If an attacker or a bug generates many non-existent IDs, each one lands a DB query. The cache protects you on hits — it does nothing on misses without negative caching.

**Fix:** Cache the "not found" result with a short TTL.

```python
if db_result is None:
    r.setex(cache_key, 30, "__NULL__")
    return None
```

---

### Pitfall 6: Using a TTL as your only invalidation strategy for correctness-critical data

**Mistake:** Setting a 10-minute TTL on an account balance or order status and considering it "done."

**Why it breaks:** A user can update their order status and see the old one for up to 10 minutes. For most data this is acceptable; for correctness-critical data it is a bug.

**Fix:** Use explicit invalidation on write. TTL is the backstop, not the mechanism.

---

### Pitfall 7: Forgetting that `r.set(lock_key, "1", nx=True, ex=5)` is atomic but `GET` + `SET` is not

**Mistake:**
```python
# WRONG — not atomic
if not r.get(lock_key):
    r.set(lock_key, "1", ex=5)
```

**Why it breaks:** Another thread can acquire the lock between your GET and your SET. Two threads both see the key absent and both set it.

**Fix:** Always use the `NX` flag — it makes the check-and-set atomic.

```python
acquired = r.set(lock_key, "1", nx=True, ex=5)
```

---

## Terms Used

**Cache-aside (lazy loading):** A caching pattern in which the application code is responsible for checking the cache on read and populating it on miss. The cache is only loaded when data is actually requested.

**Read-through:** A pattern in which a cache layer sits between the application and the database and handles miss-population automatically. The application only interacts with the cache interface.

**Write-through:** On every write, the application updates both the cache and the database synchronously. Keeps the cache always consistent with the database at the cost of higher write latency.

**Write-behind (write-back):** The application writes to the cache only. The cache layer asynchronously flushes to the database later. Fast writes; risk of data loss on cache failure.

**Cache invalidation:** The act of removing or updating a cache entry when the underlying data changes. The fundamental hard problem: ensuring the cache does not serve stale data.

**Staleness window:** The period of time during which cached data may differ from the current database state. Bounded by TTL in TTL-only invalidation; bounded by replication lag in event-driven invalidation.

**Cache stampede (thundering herd):** When a popular key expires and many concurrent requests find a miss simultaneously, each triggering a backend query, causing a spike in database load proportional to traffic.

**Per-key lock:** A Redis key used as a mutex to ensure only one request repopulates a cache entry at a time. Implemented with `SET NX EX` for atomic acquire-with-expiry.

**Jittered TTL:** A cache expiry time with a random offset added to prevent synchronized expiry of many related keys.

**Probabilistic early recomputation (XFetch):** A strategy that begins recomputing a cache value before it expires, weighted by computation cost, eliminating the miss entirely under continuous traffic.

**Request coalescing (singleflight):** An application-layer pattern that collapses multiple concurrent identical requests into a single upstream call. The result is shared with all waiters.

**Negative caching:** Caching the fact that a key does not exist in the source of truth, to prevent repeated misses from hitting the database for non-existent entities.

**Sentinel value:** A special marker stored in the cache (e.g., `"__NULL__"`) to indicate a deliberately cached negative result, distinguishable from an absent key.

**Double-check locking:** After acquiring a lock, re-checking the cache before querying the database, to avoid redundant queries when another process already warmed the key.

---

## Going Deeper

**Cache invalidation patterns to study:**
- Cache-aside vs. read-through: the practical difference in framework design (Spring Cache, Rails caching middleware, AWS ElastiCache).
- The XFetch algorithm paper (Vattani et al., "Optimal Probabilistic Cache Stampede Prevention") — a short, readable academic paper with a clean derivation of the score function.
- Singleflight in Go's `golang.org/x/sync/singleflight` package — the canonical implementation of request coalescing.
- The "stale-while-revalidate" HTTP cache directive, and how to implement the same semantics in Redis.

**What to measure in your own systems:**
- Cache hit rate — if it is below ~90% for a hot-path cache, investigate key design or TTL settings.
- DB query rate before and after adding caching — the delta is your cache's value.
- Spike shape during cache-miss events — this reveals whether stampede mitigation is working.

**Bridge to L05 — Memory Management and Eviction Policies:**

Everything in this lesson assumed Redis had room to hold your cached keys. But Redis lives entirely in RAM, and RAM is finite. What happens when your cache fills up? Redis does not silently fail — it enforces an eviction policy that you configure, and that policy is a declaration of intent: which keys are expendable, and which must survive memory pressure? L05 opens the box on the eviction policy matrix and the reality of LRU/LFU approximation, so that "the cache is full" becomes a managed condition rather than a surprise.
