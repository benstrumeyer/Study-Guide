# Rung 3 — Cache-aside & Write Strategies

> **A cache is only useful if it says the right thing**: the write strategy is the promise you make about when it stops lying.

**Tier:** Novice  ·  **Lesson handle:** A demonstration implementing cache-aside reads plus both update-on-write and invalidate-on-write paths, with a written explanation of the race that makes invalidate-on-write safer, and a paragraph comparing write-through vs write-behind durability.

---

## Intuition

Imagine a small detective agency. The lead detective keeps a whiteboard beside her desk. Every time she needs to know a suspect's last known address, she glances at the whiteboard first. If the address is up there, she reads it and keeps working — no interruption. If it isn't, she opens the filing cabinet, digs out the physical folder, finds the address, writes it on the whiteboard so next time is faster, and continues.

That whiteboard is your cache. The filing cabinet is your database.

Now the interesting question: what happens when a suspect moves? Somebody goes to the filing cabinet and updates the paper record. But nobody told the detective. The whiteboard still shows the old address. Every inquiry that hits the whiteboard gets wrong information — possibly for days.

The write strategy is the policy that answers: "when the filing cabinet changes, what do we do to the whiteboard?" There are four main policies, and they differ in who does the updating, how synchronous the work is, and which failure mode you're accepting. Choosing among them is not about finding the "correct" answer — it's about deciding consciously which risk you're willing to live with.

---

## What's actually happening

### The read path (a quick recap)

Before the write strategies make sense, let's lock in the read path they all share or modify.

The simplest picture: the application asks for a value. It checks the cache. If the value is there (a **cache hit**), it returns immediately. If the value is absent (a **cache miss**), it fetches from the database, optionally stores the result in the cache for next time, and returns the value. The TTL attached to the cached entry determines how long the copy is trusted before it is either expired or re-fetched.

Everything else in this lesson is about what happens when a write arrives — a create, update, or delete against the underlying data.

---

### Pattern 1: Cache-aside (lazy population)

Cache-aside is the most common pattern in the wild and the one most developers land on by default. Its defining characteristic is that **the application code is in charge of everything**: reading from the cache on hit, fetching from the database on miss and populating the cache, and managing invalidation or update when data changes.

The cache is literally set "to the side" — it is not in the mandatory read path. The app can choose to go straight to the database any time it wants. The cache only participates because the code explicitly asks it to.

**Read path:**

1. Check cache for the key.
2. On hit: return the cached value.
3. On miss: fetch from the database.
4. Write the fetched value into the cache with a TTL.
5. Return the value.

**Write path (two options — we'll dissect both below):**

- Option A (update-on-write): write to the database, then overwrite the cache entry with the new value.
- Option B (invalidate-on-write): write to the database, then **delete** the cache entry.

Cache-aside is popular because it is flexible and debuggable. The application knows exactly what is cached and why. If the cache goes down entirely, the application degrades gracefully — every request simply goes to the database. There is no mandatory coupling. The cost is that the application code becomes responsible for cache correctness, which is where most caching bugs originate.

One nuance: because population happens lazily (on the first miss after data arrives), a brand new deployment starts with a completely cold cache. The first wave of traffic hammers the database before the cache warms up. This is called a **cold-start** and will be covered thoroughly at Rung 8. For now, just be aware it exists.

---

### Pattern 2: Read-through

Read-through moves the responsibility for cache population out of the application and into a **cache layer** that sits between the application and the database. The application always asks the cache. When the cache has the data, it returns it. When the cache does not have the data, instead of telling the application "I don't have it — go fetch," the cache layer fetches the data itself, stores it, and returns it.

From the application's perspective, the cache is the source of truth. The application never directly queries the database for reads. It just asks the cache and always gets an answer.

This simplifies application code considerably — no explicit cache-miss handling scattered across every repository method. The complexity moves into the cache abstraction layer, which can be a library, a proxy, or a managed service.

The trade-off is that you lose some transparency. Debugging a miss is harder when the fetch logic lives in infrastructure you may not control. And the cold-start problem is identical to cache-aside — the first request for any key still has to go to the database.

Read-through pairs naturally with write-through (next).

---

### Pattern 3: Write-through

In write-through, **every write goes to the cache and the database together, synchronously**. The application writes to the cache layer. The cache layer writes to the database. Only when both writes have succeeded does the application get a success response.

The result is that the cache is always in sync with the database. A cache hit is guaranteed to reflect the current database state (modulo any TTLs, which in write-through setups are often very long or effectively infinite because the cache is kept fresh by writes, not by expiry).

The obvious advantage is consistency. You never serve stale data because the cache was always updated atomically with the underlying store.

The obvious cost is write latency. Every write now pays for two round trips — one to the cache, one to the database — sequentially, both of which must succeed. For write-heavy workloads this is expensive. For read-heavy workloads with occasional writes, it is often a fine trade.

There is also a subtler cost: the cache can fill up with infrequently-read data. If a value is written a thousand times but only ever read once, you paid cache space and double-write overhead for very little benefit. Write-through is not "free consistency" — it is consistency paid for in write latency and cache capacity.

---

### Pattern 4: Write-behind (write-back)

Write-behind inverts the write-through safety model. The application writes to the cache and immediately gets a success response. The write to the database happens **asynchronously**, after the fact — possibly batched with other pending writes, possibly delayed by seconds or minutes.

This is how many database buffer pools actually work internally, and it is sometimes called "write-back" in that context. The cache absorbs the write pressure; the database receives a smoothed, batched stream of updates.

The performance characteristics are excellent. Write latency is low because you're only paying for a cache write. Read-after-write within the same session looks great because the cache already has the new value. Burst write loads are absorbed.

The durability characteristics are frightening if you haven't thought them through. If the cache node crashes before flushing its pending writes to the database, those writes are **gone**. The data existed in RAM, was acknowledged to the client, and then vanished. How much data you can lose depends on the flush interval and your failure model. For some data classes — analytics counts, ad impression tallies — that loss is tolerable. For financial transactions, user profile changes, or anything the user believes was "saved," it is catastrophic.

Write-behind is a deliberate acceptance of durability risk in exchange for write speed. It should be chosen explicitly, not fallen into.

---

### The trade-off framing: where do you put the risk?

Every caching pattern is just a different answer to "which failure mode are you betting against?"

| Pattern | Read latency | Write latency | Durability risk | Consistency risk |
|---|---|---|---|---|
| Cache-aside | Fast on hit | Normal (one DB write) | None (DB is source of truth) | Staleness window = TTL |
| Read-through | Fast on hit | Normal | None | Staleness window = TTL |
| Write-through | Fast | Slower (two writes) | None | Very low |
| Write-behind | Fast | Very fast | High (crash = lost writes) | Medium (async lag) |

None of these is universally correct. A product page that changes weekly? Cache-aside with a long TTL is fine. A user's account balance? Either write-through (tolerate slower writes) or cache-aside with careful invalidation. A real-time leaderboard that can tolerate slight inaccuracy? Write-behind batching might be exactly right. The job is to match the pattern to the data's tolerance for risk.

---

### The cache-aside write race: why update-on-write is dangerous

Here is where many developers get burned. Cache-aside gives you two options when a write arrives:

**Option A — Update-on-write:** Write the new value to the database, then write the new value to the cache.

**Option B — Invalidate-on-write:** Write the new value to the database, then **delete** the cache entry.

Intuition suggests Option A is better — after the write, the cache has the fresh value immediately, and the next read gets a hit. Option B forces the next read to be a miss that re-fetches from the database. Why take a miss when you could just set the right value?

The answer is a concurrency race condition. Walk through it carefully.

Suppose two operations overlap in time:

- **Thread W** is a write. It is about to update the record for user 42.
- **Thread R** is a read. It found that user 42's cache entry had just expired (or was deleted), so it is fetching from the database and is about to write back to the cache.

Here is how the interleaving can go wrong with update-on-write:

```
Time →

Thread W:   [1] Write new value to DB           [3] Write new value to cache
Thread R:        [2] Read OLD value from DB (replication lag or timing)    [4] Write OLD value to cache
```

Step 1: Thread W writes the new value to the database.
Step 2: Thread R reads the database — but reads the old value (perhaps from a replica that hasn't caught up, or simply because the read started before the write committed).
Step 3: Thread W writes the new value to the cache. Cache now has the correct value.
Step 4: Thread R writes the old value to the cache, overwriting Thread W's correct update. **Cache now has the stale value and will continue serving it until the TTL expires** — which might be hours.

This isn't a theoretical edge case. Under moderate concurrency on any reasonably busy service, this race happens. The lower your TTL, the more often it happens. The longer your TTL, the longer you serve stale data when it does happen.

```mermaid
sequenceDiagram
    participant W as Writer
    participant DB as Database
    participant C as Cache
    participant R as Reader

    W->>DB: write new value, version 2
    R->>DB: read, returns old value version 1
    W->>C: set cache to version 2
    R->>C: set cache to version 1, overwrites
    Note over C: Cache now serves version 1<br/>until TTL expires
```

*Update-on-write: the reader's stale write lands after the writer's correct one and sticks until expiry.*

Now trace the same scenario with invalidate-on-write:

```
Time →

Thread W:   [1] Write new value to DB           [3] Delete cache entry
Thread R:        [2] Read OLD value from DB      [4] Write OLD value to cache
Thread R2:                                              [5] Read — miss — fetches fresh value from DB
```

Steps 1-4 can still happen in the same order. But when step 3 deletes the cache entry, the old value that Thread R wrote in step 4 is immediately gone (or it was written into a slot Thread W already deleted and may not be served). The next read — Thread R2 at step 5 — gets a miss, fetches from the database, gets the new value, and populates the cache correctly.

The invalidate-on-write approach does not eliminate all races — if Thread R writes the old value after Thread W deletes, Thread R's stale value is briefly in the cache. But the window is tiny: Thread W's delete happens after its database write, so Thread R's old value lives in the cache only until the next read request fires. That next request will get a miss, hit the database, and write the correct fresh value. The worst case is serving stale for a very brief interval rather than for the entire TTL duration.

More precisely: delete is **idempotent in the right direction**. If you delete after write, even if a stale value sneaks back in, another delete or the next read clears it quickly. If you update after write and a stale value sneaks in after your update, there is nothing left to self-correct the cache — it just sits there stale until the TTL fires.

This is why **invalidate-on-write is the safe default for cache-aside**. You trade the optimization (warm cache after write) for correctness (stale value can't persist past the next read).

---

### The delete-on-delete problem

One pitfall that follows directly from invalidate-on-write: **when you delete a record from the database, you must also delete it from the cache**. This sounds obvious but is frequently forgotten.

A user deletes their account. The database row is removed. The cache entry sits there for another four hours serving a profile that no longer exists. Any code path that checks the cache first — which is all of them — will happily return data for a user who has been deleted.

Every write operation — create, update, delete — needs to be represented in your invalidation strategy.

---

## The workflow (copy this)

This workflow builds cache-aside incrementally so you can see and reason about each step before adding the next.

**Step 1 — Implement the read path.**

Write a function that checks the cache first, falls back to the database on miss, and populates the cache before returning.

```python
def get_user(user_id: str) -> dict:
    cache_key = f"user:{user_id}"

    # Check cache
    cached = cache.get(cache_key)
    if cached is not None:
        return cached

    # Miss — fetch from DB
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    if user is None:
        return None

    # Populate cache with TTL
    cache.set(cache_key, user, ttl=300)  # 5-minute TTL
    return user
```

Verify: call `get_user` twice with the same ID. The second call should be served from the cache (no DB query fired).

**Step 2 — Add update-on-write (and observe the race).**

```python
def update_user(user_id: str, updates: dict) -> dict:
    cache_key = f"user:{user_id}"

    # Write to DB first
    updated_user = db.execute(
        "UPDATE users SET ... WHERE id = ?", user_id, updates
    )

    # Update cache (UNSAFE — see race analysis below)
    cache.set(cache_key, updated_user, ttl=300)
    return updated_user
```

At this point, write a brief explanation of when this can serve stale data. (Use the race walkthrough from "What's actually happening" as your reference.) That explanation is part of the lesson artifact.

**Step 3 — Replace update-on-write with invalidate-on-write.**

```python
def update_user(user_id: str, updates: dict) -> dict:
    cache_key = f"user:{user_id}"

    # Write to DB first
    updated_user = db.execute(
        "UPDATE users SET ... WHERE id = ?", user_id, updates
    )

    # Invalidate cache — SAFE
    cache.delete(cache_key)
    return updated_user
```

Verify: after calling `update_user`, the next `get_user` for the same ID should be a miss — it goes to the database and returns the fresh record.

**Step 4 — Handle deletes.**

```python
def delete_user(user_id: str) -> None:
    cache_key = f"user:{user_id}"

    # Delete from DB
    db.execute("DELETE FROM users WHERE id = ?", user_id)

    # Invalidate cache
    cache.delete(cache_key)
```

Verify: after `delete_user`, `get_user` for that ID should return `None` — not a stale cached profile.

**Step 5 — Write the durability comparison paragraph.**

Look at write-through vs write-behind side by side:

- Write-through: you have written both the cache and the database before you return success to the caller. If the process crashes at any point, the database has the write. Durability is strong because the database — your actual source of truth — was updated synchronously.
- Write-behind: you have written only the cache before you return success. The database will receive the write eventually, but "eventually" is contingent on the process staying alive long enough to flush. A crash between the client ack and the flush loses the write permanently. You have told the user their data was saved when it wasn't — yet.

Draft a paragraph in plain English articulating this trade-off for your specific data class. That paragraph is part of the artifact.

---

## Produce the artifact

Your completed artifact has three parts in one document:

```markdown
# Cache-aside Strategy Demonstration

## Part 1: Cache-aside read + invalidate-on-write (production-safe)

### Read path
[paste your get_user implementation]

### Write path (invalidate-on-write)
[paste your update_user implementation]

### Delete path
[paste your delete_user implementation]

---

## Part 2: The update-on-write race — why it fails

### Setup
[paste your update-on-write version of update_user]

### The race

Thread W (writer) and Thread R (concurrent reader on expired key) can interleave like this:

1. Thread W writes new value to DB.
2. Thread R reads *old* value from DB (read started before W's commit was visible).
3. Thread W writes new value to cache. Cache is now correct.
4. Thread R writes old value to cache. Cache is now stale — indefinitely until TTL fires.

Invalidate-on-write avoids this because a delete in step 3 means Thread R's write in
step 4 is either lost (key re-deleted on next write) or survived only until the next read
fires a miss, fetches fresh data, and re-populates the cache correctly. The stale window
collapses from "full TTL duration" to "milliseconds until next read."

---

## Part 3: Write-through vs write-behind durability

[Your paragraph here. Example scaffold:]

Write-through guarantees that every successful write response means both the cache and the
database hold the new value. The durability story is identical to operating without a cache —
the database, which is the source of truth, is always current. The cost is write latency:
every write pays for two synchronous round trips.

Write-behind improves write latency by acknowledging the write after updating only the cache.
The database is updated asynchronously. This means: if the cache node crashes before flushing,
the acknowledged write is permanently lost. For [your data class — e.g. "user preferences that
the user considers saved"], this is [acceptable / unacceptable] because [your reasoning].
```

---

## Pitfalls

**Pitfall 1: The update-on-write race**
The tell: after a high-traffic period, some users report seeing data that looks like an earlier version of a record — a profile photo that was changed, an address that was updated — despite the change being confirmed. The stale value persists for minutes to hours.
Fix: replace all `cache.set(key, new_value)` calls in write paths with `cache.delete(key)`. Accept the next-request miss as the cost of correctness.

**Pitfall 2: Double-write inconsistency**
The tell: you write to the cache and the database in the same transaction-like block, but the database write fails after the cache has already been updated. The cache now has data that was never actually persisted.
Fix: always write to the database first. Only touch the cache (whether to set or to delete) after the database write has succeeded. The cache is a derivative copy; the database is the source of truth.

**Pitfall 3: Forgetting to invalidate on delete**
The tell: a user reports that deleted content — a post, a comment, a profile — is still visible to other users or in their own dashboard after deletion. The database row is gone; the cache entry is not.
Fix: every code path that deletes a database record must also delete the corresponding cache key (or keys — consider every key that might contain a representation of that record: individual key, list keys, aggregate keys).

**Pitfall 4: Write-behind data loss on crash**
The tell: after a cache node failure or a restart, a small percentage of the most recent writes are missing. Users report that changes they made and confirmed are gone.
Fix: either use write-through for this data class (accept the write latency cost), or implement a durable write-ahead log before the async flush so that pending writes survive a crash and can be replayed. Write-behind is only safe with explicit crash-recovery infrastructure.

**Pitfall 5: Treating write-through as latency-free**
The tell: a team adopts write-through for consistency and immediately sees P99 write latencies spike. They assumed "the cache is faster so double-writes can't be slower."
Fix: profile your actual write path. Write-through is two synchronous network round trips — to the cache and to the database — before the response is sent. For write-heavy workloads or high-percentile latency budgets, this is significant. Accept the trade-off consciously or consider whether invalidate-on-write with cache-aside is a better fit.

**Pitfall 6: Not accounting for the cold-start window**
The tell: after a deployment or cache restart, the database CPU spikes for several minutes as every cache-aside read misses and falls through. In severe cases this causes cascading failures.
Fix: this is a preview of Rung 8's topic. For now, know that cache-aside's lazy population means every cache restart leaves you temporarily without a cache. Design your database to tolerate this traffic, or pre-warm the cache before cutting over traffic.

---

## Terms used

- **Cache-aside**: A caching pattern where the application code is responsible for checking the cache, populating it on miss, and invalidating or updating it on write. The cache is "to the side" of the main read/write path, not in it.

- **Read-through**: A caching pattern where the cache layer itself fetches from the database on a miss, so the application always reads from the cache and never directly from the database for read operations.

- **Write-through**: A caching pattern where every write goes to both the cache and the database synchronously before the write is acknowledged as successful. Guarantees the cache is always consistent with the database.

- **Write-behind / write-back**: A caching pattern where writes are acknowledged after updating the cache only; the database is updated asynchronously. Offers lower write latency at the cost of durability — a crash before the flush loses acknowledged writes.

- **Invalidation**: The act of removing a cache entry so that the next read is forced to fetch fresh data from the source of truth. Distinct from updating — invalidation removes, update overwrites.

- **Invalidate-on-write**: A write strategy for cache-aside where the write path deletes the cache entry rather than updating it with the new value. Safer than update-on-write because it avoids the concurrency race where a stale value overwrites a fresh one.

- **Update-on-write**: A write strategy for cache-aside where the write path updates the cache entry with the new value immediately after writing to the database. Faster warm cache after writes, but vulnerable to a concurrency race that can leave stale values persisting until TTL expiry.

- **Durability**: The guarantee that an acknowledged write will survive a system failure. A write is durable if it reaches persistent storage (typically disk, in a database) before being confirmed to the caller.

- **Source of truth**: The system that holds the authoritative version of a piece of data. In a cache-plus-database architecture, the database is the source of truth. The cache is a derivative copy that must stay consistent with it.

- **Cache miss**: A read operation that finds no valid entry in the cache for the requested key, requiring a fetch from the underlying data source.

- **Cache hit**: A read operation that finds a valid, unexpired entry in the cache for the requested key, returning it without querying the underlying data source.

- **TTL (time-to-live)**: The duration for which a cache entry is considered valid. After the TTL elapses, the entry is expired and the next read will be a miss.

- **Consistency**: In caching contexts, the property that the cache and the database hold the same value for a given record. A cache is "consistent" when it never serves a value that contradicts the current database state.

- **Read path**: The sequence of operations a system takes to fulfill a read request — check cache, on miss fetch from DB, optionally populate cache.

- **Write back (populate)**: The step in a cache-miss read path where the freshly fetched data is stored in the cache before being returned to the caller, so future reads can be served from the cache.

---

## Going deeper

**Read:** At this rung you can implement all four patterns and reason about the write race. The next question is: once you choose invalidate-on-write and TTL-based expiry, how do you decide how long the TTL should be? And what happens when you have both a browser cache and a Redis cache in the same request path — do the TTLs coordinate?

**Practice:** Take a real endpoint in a project you own and trace every write path to that entity. For each write, ask: "Is there a cache entry for this? What happens to it?" Audit whether each write path correctly invalidates all affected keys — including list keys, aggregate keys, and any other representation of the underlying record.

**Experiment with the race:** Add a deliberate artificial delay (a `time.sleep(0.1)`) between the database write and the cache operation in your update-on-write implementation. Run a concurrent read that also introduces a small delay between its DB fetch and its cache write. Verify that you can reproduce the stale-value scenario in a test, then confirm that invalidate-on-write eliminates it.

**Bridge to Rung 4:** You have been making decisions about TTLs ("5-minute window," "long TTL for write-through") without a framework for choosing the right value. Rung 4 moves this question into HTTP: how do browsers and CDNs interpret `Cache-Control` headers, and how does `stale-while-revalidate` let you serve stale content while a fresh fetch runs in the background? The instincts you built here — staleness windows, event-based vs time-based invalidation — will map directly onto HTTP caching directives.
