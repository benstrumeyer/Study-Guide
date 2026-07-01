# Lesson 2 — Redis in Front of a Database

> **A fast in-memory store between your app and your database makes repeated reads cost microseconds instead of milliseconds — but it can serve data that's no longer current, and you have to own that bet.**

**Tier:** Beginner  ·  **Lesson handle:** A working read path where the app checks Redis, falls back to a real or simulated-slow database on miss, writes the result back with an explicit TTL, and a short writeup naming the chosen TTL and the staleness window it accepts.

---

## Intuition

Picture a coffee shop with a regular who comes in every morning and orders the same thing: a large oat-milk latte, extra shot, no sugar. The first time, the barista has to ask, write it down, and make it from scratch. But after that, the barista sticks a sticky note on the counter: "Alex — large oat-milk latte, extra shot." Next morning Alex walks in, the barista glances at the note and starts pouring before Alex even opens their mouth. The whole interaction takes five seconds instead of two minutes.

That sticky note is Redis.

Now notice a few things. The sticky note can go stale. If Alex switches to almond milk next week and the note still says oat milk, the barista will make the wrong drink. The note is only useful because it is faster to read than to ask. And the note takes up physical space on the counter — you can only have so many before the counter is cluttered and you have to throw some away.

There is one more detail: the note has an expiry. The barista decided that any note older than two weeks gets thrown away, because people's orders tend to change within that window and you'd rather ask again than serve something wrong. That expiry is a TTL — a time-to-live. When you choose a TTL of, say, sixty seconds, you are making a specific bet: "this data probably won't change within sixty seconds, and if it does, serving a sixty-second-old version of it is acceptable." If that bet is wrong, someone gets oat milk when they wanted almond milk. You have to decide how much you care.

That is the entire mental model for Rung 2. Everything else is mechanics.

---

## What's actually happening

### What Redis is

Redis is an in-memory data store. It holds data in RAM rather than on disk, which is why reads and writes are so fast — RAM access is orders of magnitude faster than even a fast SSD, and orders of magnitude faster still than a round-trip to a database over a network. Redis is a separate process, usually a separate server or container, that your application connects to over TCP. It speaks a simple text-based protocol. You store values under string keys. You can store strings, numbers, lists, hashes, sets, and a handful of other types, but for basic database caching the most common pattern is to store the serialized result of a database query under a string key.

A minimal interaction looks like this:

```
SET user:42 '{"id":42,"name":"Alex","plan":"pro"}' EX 60
GET user:42
```

`SET` stores a value. `EX 60` attaches a TTL of sixty seconds — after sixty seconds Redis will automatically delete the key. `GET` retrieves the value, or returns nil if the key doesn't exist or has expired.

### Why an out-of-process store beats an in-process Map

Rung 1 introduced memoization: keeping a dictionary in memory inside your running process. That works for a single process, but it breaks down in almost every production scenario.

**Survival across restarts.** When your application process crashes or deploys, its in-process memory evaporates. Every cache entry you built up over the past hour is gone. Redis is a separate process; your app restarts and Redis still has all its keys.

**Shared across instances.** Modern applications run as multiple instances behind a load balancer — perhaps four identical app servers handling traffic. Each one has its own in-process memory. If instance A caches user 42's profile, and the next request for user 42 goes to instance B, instance B gets a miss and hits the database anyway. You get no leverage from the cache you built. Redis is centralized: all four instances read from and write to the same store, so one miss followed by a write benefits all subsequent requests from all instances.

**Bounded memory with eviction.** A process-local dictionary will grow without limit until you run out of memory and the process dies or the OS starts swapping. Redis is configured with a maximum memory limit, and when it reaches that limit, it applies an eviction policy to decide which keys to remove. We will come back to eviction policies shortly.

**Atomic operations.** Redis executes individual commands atomically. This matters more in later rungs (preventing cache stampedes, maintaining counters), but it is worth knowing from the start: operations like `INCR` or `SETNX` ("set if not exists") cannot be half-executed. In-process dictionaries have no such guarantee without explicit locking.

### The canonical read path

The pattern you will implement most of the time is called cache-aside (Rung 3 will go much deeper here, but you need the skeleton now). The application is responsible for talking to both Redis and the database, and it follows this sequence:

```
1. Compute the cache key for the requested data.
2. Issue GET <key> to Redis.
3. If the result is non-nil (a cache hit):
     Deserialize and return the cached value. Done.
4. If the result is nil (a cache miss):
     Query the database for the data.
     Serialize the result.
     Issue SET <key> <serialized-result> EX <ttl> to Redis.
     Return the result. Done.
```

This is sometimes called "check, miss, fetch, write back." The diagram in words:

```
Request
  │
  ▼
Redis GET ──── HIT ──────────────────────────► Return value
  │
  └── MISS
        │
        ▼
      Database query
        │
        ▼
      Redis SET with TTL
        │
        ▼
      Return value
```

Every step matters. The key computation must be deterministic — the same logical request must produce the same key every time. The serialization format (JSON, MessagePack, binary) must be consistent; if you write JSON and read expecting MessagePack, you get garbage. The TTL must be explicit; never omit it.

### TTL as a bet

When you write `EX 60`, you are making a specific, nameable claim: "I believe this data will not change within the next sixty seconds, or if it does change, serving a sixty-second-stale version of it is acceptable to users and to the business."

That is not a casual default. It is a decision with consequences. Sixty seconds of staleness on a user's display name is probably fine — nobody changes their name frequently, and even if they do, waiting a minute for the UI to catch up is harmless. Sixty seconds of staleness on a product's inventory count is a real problem if you're selling the last unit and a competing order could arrive within that window.

Different data classes call for different TTLs:

- **Static reference data** (country codes, config values that change only on deploys): TTLs in the range of hours or even the length of a deployment cycle.
- **User profile data** (name, avatar, preferences): TTLs in the range of minutes.
- **Session-adjacent data** (shopping cart, pending actions): very short TTLs, or event-based invalidation (Rung 4).
- **Inventory, balances, anything that changes transactionally**: probably should not be cached with a plain TTL at all, or should use a TTL measured in single-digit seconds with a fallback to always reading from the database on writes.

The discipline is: write down the TTL you chose and the staleness window you are accepting. Do not leave it as a magic number in code. Put it in a comment, a constant with a descriptive name, or a configuration key. "TTL_USER_PROFILE_SECONDS = 120 # users update profiles infrequently; 2-minute staleness is acceptable" is a decision artifact. A bare `60` in the middle of a function is a trap for the next developer.

### The freshness-vs-speed trade-off in one sentence

Longer TTL means faster average response and more risk of serving stale data; shorter TTL means fresher data and more load on the database.

This is not a bug in the design. It is the fundamental tradeoff of every caching system. You are exchanging accuracy for speed. Sometimes the exchange rate is excellent — the data changes so rarely that even a one-hour TTL is almost always fresh. Sometimes the exchange rate is terrible — the data changes every few seconds and any TTL at all causes visible inconsistency. Knowing where your data falls on that spectrum is the skill.

### Eviction policies

Redis is bounded. You configure a maximum memory size (`maxmemory`), and when Redis reaches it, it has to remove something to make room for new writes. The rule it follows is the eviction policy.

The most common policy in caching scenarios is **LRU — least-recently-used**: when memory is full, evict the key that was accessed least recently. The intuition is that a key nobody has asked for in a long time is probably not worth keeping around compared to one that was just accessed.

Other policies exist — LFU (least-frequently-used, which differentiates between a key accessed twice last week and one accessed two thousand times last week), TTL-based eviction (remove keys closest to expiry first), and random eviction. The right choice depends on your access pattern. For a general read-through database cache with heterogeneous TTLs, `allkeys-lru` or `allkeys-lfu` are reasonable starting points.

The important thing to internalize now is that **a cache is bounded by design**. It is not a persistent store. It will lose data under memory pressure, and that is fine — the database is the source of truth, and a cache miss is never a data-loss event, only a slower response.

### The new failure mode: Redis being unavailable

An in-process dictionary cannot go down independently of your application. Redis can. The network between your app and Redis can partition. Redis can run out of memory and start refusing writes. Redis can be restarted for maintenance.

This means every Redis call in your read path is a potential failure point that did not exist when you were querying the database directly. You must decide what to do when Redis throws an error or times out:

**Option A — fail open (fallback to database):** Catch the Redis error, log it, and proceed as if the key was a miss. The database query runs, the result is returned, and the write-back to Redis may or may not succeed (you can attempt it and swallow errors). The application degrades gracefully; users see slower responses but not errors.

**Option B — fail closed (surface the error):** Treat a Redis failure as an application error. This is almost never the right choice for a read path, because Redis being down should not make your application completely non-functional when the database is still available.

For most applications, fail-open is correct. The cost is additional database load during a Redis outage, which is why you want to monitor Redis availability and alert quickly. The benefit is that your application keeps serving requests.

---

## The workflow (copy this)

This is the sequence you follow every time you add Redis caching to a database query.

**Step 1 — Stand up Redis.**
Run Redis locally for development. The simplest path is a Docker container:

```
docker run -d -p 6379:6379 redis:7
```

Confirm it is reachable. In production you would use a managed Redis service. The connection string is typically `redis://localhost:6379` for local development.

**Step 2 — Choose your key scheme.**
Decide how to name keys. A good key scheme encodes the entity type and the identifying parameters:

```
user:{userId}              → user:42
product:{productId}        → product:7891
query:products:page:{n}    → query:products:page:3
```

Use a colon-separated hierarchy. Keep keys short but unambiguous. Document the scheme somewhere central — key collisions and key-decoding bugs are surprisingly common when multiple developers are inventing key patterns independently.

**Step 3 — Write the read path.**
Implement the check-miss-fetch-writeback sequence. In pseudocode:

```python
def get_user(user_id):
    key = f"user:{user_id}"

    # 1. Check cache
    cached = redis.get(key)
    if cached is not None:
        return deserialize(cached)

    # 2. Miss — query database
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    if user is None:
        return None  # Don't cache a missing record yet (see Pitfalls)

    # 3. Write back with TTL
    redis.set(key, serialize(user), ex=USER_PROFILE_TTL_SECONDS)

    return user
```

**Step 4 — Choose an explicit TTL and name it.**
Define a named constant for every TTL you introduce. Group related constants together. Document the staleness window each one accepts:

```python
# User profile data — users update profiles infrequently.
# Accepting up to 2 minutes of staleness.
USER_PROFILE_TTL_SECONDS = 120

# Product catalog — prices can change; accept up to 30 seconds.
PRODUCT_TTL_SECONDS = 30
```

**Step 5 — Handle Redis failures.**
Wrap Redis calls to fail open:

```python
def get_user(user_id):
    key = f"user:{user_id}"

    try:
        cached = redis.get(key)
        if cached is not None:
            return deserialize(cached)
    except RedisError as e:
        log.warning("Redis GET failed, falling back to DB", error=e)

    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    if user is None:
        return None

    try:
        redis.set(key, serialize(user), ex=USER_PROFILE_TTL_SECONDS)
    except RedisError as e:
        log.warning("Redis SET failed, skipping cache write", error=e)

    return user
```

**Step 6 — Write the staleness window document.**
Before you ship, write down what you decided and why. This is the second half of your lesson artifact. See the next section for the template.

**Step 7 — Test a hit and a miss.**
Verify the happy path manually or with an integration test:
- First request: key absent, database queried, key written to Redis.
- Second request: key present, database not queried, cached value returned.
- After TTL expires: key absent again, flow repeats.

---

## Produce the artifact

Your lesson handle is two things: the working read path code, and a short written document. Below are templates for both.

### Read path (copy and adapt)

```python
import json
import redis as redis_client
import logging

log = logging.getLogger(__name__)

# --- TTL constants (document the staleness window next to each) ---

# User profile data. Users update profiles infrequently.
# Staleness window: up to 2 minutes. Acceptable: yes.
USER_PROFILE_TTL_SECONDS = 120


# --- Redis connection ---
# In production, replace with connection pool / managed client.
redis = redis_client.Redis(host="localhost", port=6379, decode_responses=True)


# --- Serialize / deserialize ---
def serialize(obj) -> str:
    return json.dumps(obj)

def deserialize(raw: str):
    return json.loads(raw)


# --- The read path ---
def get_user(db, user_id: int):
    key = f"user:{user_id}"

    # 1. Check Redis (fail open on error)
    try:
        cached = redis.get(key)
        if cached is not None:
            return deserialize(cached)
    except Exception as e:
        log.warning("Redis GET failed, falling back to DB: %s", e)

    # 2. Cache miss — query the source of truth
    user = db.get_user_by_id(user_id)
    if user is None:
        # Do not cache a None result here without a deliberate negative TTL.
        # See Pitfalls section.
        return None

    # 3. Write back with explicit TTL
    try:
        redis.set(key, serialize(user), ex=USER_PROFILE_TTL_SECONDS)
    except Exception as e:
        log.warning("Redis SET failed, skipping cache write: %s", e)

    return user
```

### Staleness window writeup (fill this in for every TTL you introduce)

```
## Cache TTL Decision Record

### Entity: User profile (key pattern: user:{userId})

**TTL chosen:** 120 seconds

**Why this TTL:**
User profiles include display name, avatar URL, and plan tier.
Users update this information infrequently — typically at most once per session.
Product requirements do not require real-time reflection of profile changes.

**Staleness window accepted:**
Up to 120 seconds. During this window a user who updates their display name
may see their old name reflected in parts of the UI that read from the cache.
This is acceptable; the profile settings page reads directly from the DB (no cache).

**What could go wrong:**
If a user updates their plan tier (e.g., upgrades from free to pro) and the
cache still returns the old tier, they may briefly see a "free" UI state.
Mitigation: the billing flow explicitly invalidates this key on plan change
(see write path in billing service).

**Review trigger:**
Revisit if user-visible profile inconsistencies generate support tickets.
```

---

## Pitfalls

**Pitfall 1: No TTL on the key**

The tell: You call `SET key value` without `EX` (or `PX`, `EXAT`). The key persists in Redis indefinitely. If the underlying database record changes, the cache will serve the stale version forever. Memory also grows without bound because nothing is ever automatically removed.

Fix: Every `SET` that caches a database value must have an explicit TTL. Make it a lint rule or a wrapper function that requires a TTL argument and refuses to compile or run without one.

---

**Pitfall 2: Caching errors or empty results accidentally**

The tell: Your database query throws an exception, or returns an empty result for a legitimate "not found" case. Without a guard, your code serializes the error object or an empty value and stores it in Redis. Every subsequent request for the next N seconds gets the cached error or empty result — the database never gets a chance to return the real data.

Fix: Inspect the database result before writing to Redis. Only cache a successful, non-empty response (unless you are deliberately implementing negative caching — see Rung 8). A minimal guard:

```python
if user is not None and "error" not in user:
    redis.set(key, serialize(user), ex=TTL)
```

---

**Pitfall 3: Inconsistent serialization**

The tell: One part of your code serializes values with `json.dumps` and another reads them expecting a different format (a Python object, a binary blob, a different JSON schema). The deserialization step raises an exception or silently returns wrong data.

Fix: Pick one serialization format and enforce it with a thin wrapper. The wrapper for writing and the wrapper for reading must be paired. If you change the schema of what you cache (adding or removing fields), either bump the key version (`user:v2:{id}`) or flush the affected keys during the deploy.

---

**Pitfall 4: No fallback when Redis is unavailable**

The tell: A Redis connection error propagates up and returns a 500 to the user, even though the database is fine and could have served the request.

Fix: Wrap Redis calls in try/except and treat errors as a miss (fail open). Log and alert on Redis errors — elevated error rates mean your database is absorbing traffic it should not be — but never let Redis unavailability take down the application.

---

**Pitfall 5: One global TTL for all data**

The tell: Every entity your application caches uses the same TTL constant, copied from the first place someone wrote it. Product catalog pages, user sessions, configuration flags, and search results all expire at the same interval despite having wildly different change frequencies and staleness tolerances.

Fix: Define a TTL constant per data class and document the staleness window alongside each. Review the TTLs as part of any change that affects how frequently data is updated. The TTL Decision Record template above is the lightweight form of this discipline.

---

**Pitfall 6: Forgetting that the key scheme is a contract**

The tell: You rename the key pattern (e.g., from `user:{id}` to `users:{id}`) in a new deploy. The old keys in Redis are never read (they are orphaned under the old names) and eventually expire. In the meantime, every request misses the cache and hits the database — a soft cache flush you did not intend. Or worse, two different code paths use different key patterns for the same data and never share a warm cache.

Fix: Treat the key scheme as a versioned contract. Document it centrally. If you change it intentionally (e.g., to invalidate a whole class of cached data after a schema migration), do so deliberately and document the flush.

---

## Terms used

- **Redis**: An in-memory data store that holds data in RAM and is accessed over a network. Keys expire automatically based on a configured TTL. Used as a cache, message broker, and lightweight datastore.

- **Key/value store**: A storage model where each piece of data is identified by a unique string key and retrieved by that key. No query language — you either know the key or you don't. Redis is a key/value store (with some more complex data structures on top).

- **TTL (time-to-live)**: A duration attached to a cache key. After the TTL elapses, the key is automatically deleted. Measured in seconds or milliseconds. Setting a TTL is how you bound staleness.

- **Cache hit**: A cache lookup that finds a valid (non-expired) value for the requested key. The database is not queried. Fast path.

- **Cache miss**: A cache lookup that finds no value (key absent or expired). The application must fall back to the source of truth. Slower path.

- **Source of truth**: The authoritative store for a piece of data — typically the primary database. When a cache and the database disagree, the database is right. The cache is always a copy.

- **Read path**: The sequence of operations an application performs to satisfy a read request: check cache → hit or miss → if miss, query database → write back to cache → return result.

- **Write back (populate)**: The step where, after a cache miss and a successful database query, the application stores the result in the cache so future requests can hit. Sometimes called "populate on miss."

- **Out-of-process cache**: A cache that runs as a separate process (e.g., Redis), accessible over a network. Survives application restarts and is shared across multiple application instances. Contrast with in-process cache.

- **In-process cache**: A cache held in the memory of the application process itself (e.g., a dictionary or memoization map). Fast, but lost on restart and not shared across instances.

- **Eviction**: The removal of a cache entry to free memory, triggered by the cache reaching its memory limit. Distinct from TTL expiry — eviction can remove a key that has not yet expired.

- **Eviction policy**: The rule a cache uses to decide which key to evict when memory is full. Common policies: LRU (least-recently-used), LFU (least-frequently-used), random.

- **LRU (least-recently-used)**: An eviction policy that removes the key that was accessed least recently when memory runs out. Based on the heuristic that recently accessed data is more likely to be accessed again soon.

- **Staleness**: The condition of a cached value that no longer matches the current value in the source of truth. All TTL-based caches are stale for some window between an update and the next expiry.

- **Freshness-vs-speed trade-off**: The fundamental tension in TTL-based caching: longer TTLs mean faster average responses (more hits, fewer database queries) at the cost of potentially serving older data; shorter TTLs mean fresher data at the cost of more misses and database load.

- **Cache-aside**: The pattern where the application is responsible for reading from and writing to both the cache and the database. The cache is "to the side" — the application checks it first and populates it on miss. The pattern implemented in this lesson.

- **Serialization**: Converting a data structure (a Python dict, a Java object) into a format suitable for storage as a string or byte array in Redis. Common formats: JSON, MessagePack. Deserialization is the reverse step.

---

## Going deeper

**Read:** The concept of cache-aside you practiced here is one of four main caching strategies. The other three — read-through, write-through, and write-behind — shift responsibility for cache-database synchronization away from the application. Rung 3 covers all four and explains why, in the cache-aside pattern, invalidating a key on write is usually safer than updating it.

**Practice:** Extend your read path with a write path. When `update_user(user_id, data)` is called, update the database — then what? Try updating the cache too and observe the race condition that emerges when two writes overlap. Then try deleting the key instead. Notice which behavior is more predictable.

**Bridge to Rung 3:** The moment you start writing data you will feel the tension that pure TTL-based caching leaves unresolved: a user updates their profile, and for up to two minutes every other request serves the old version. Rung 3 introduces the write strategies that address this — and explains why "delete the key on write" is almost always the right first move in a cache-aside system.
