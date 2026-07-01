# Keys, TTL, and Expiration
> **Keys are ephemeral by design**: Redis treats time-to-live as a first-class feature, not an afterthought — and understanding *how* expiration actually fires changes how you build.

**Tier:** Novice  ·  **Lesson handle:** Build a session-token store where each session auto-expires after inactivity, refresh the TTL on each access, and write down why you must use SCAN rather than KEYS to audit live sessions.

---

## Intuition

Imagine a coat check at a busy restaurant. You hand over your coat, get a numbered ticket, and the attendant tells you: "This ticket expires in two hours. Come back before then, and we'll reset the clock. Come back after — and your coat is gone."

That is exactly what Redis does with keys and TTL.

The coat-check ticket is your key name. The coat is the value. The two-hour window is the TTL. And "reset the clock when you show up" — that is the sliding-expiration pattern you will build in this lesson for session tokens.

Now extend the analogy to understand the *audit* problem. Suppose you are the coat-check manager and you want a list of every active ticket in the building. You could stop everyone at the door, freeze the operation, and manually count every hook. That is what `KEYS` does — it halts everything else while it scans the entire keyspace. In a restaurant with ten coats, that is fine. In a restaurant with ten million coats and guests arriving every millisecond, you just caused a ten-second blackout.

`SCAN` is the alternative: you send a staff member through the racks incrementally, a section at a time, while the restaurant keeps running. Each pass might miss a coat that just arrived or include one that just left, but nothing stops. You complete the audit without bringing the house down.

---

## What's actually happening

### The key namespace

Every Redis key is a byte string. That's it — no nested folders, no schemas, no implicit grouping. Every key lives in one flat namespace. If your database has ten services writing to it, all their keys coexist in the same space unless you deliberately isolate them (via separate databases numbered 0–15, or via a naming convention, or via Redis Cluster partitioning, which is covered in L09).

The conventional solution to namespace collisions is a **colon-delimited naming scheme**:

```
service:entity:id
```

So a session token for user 4291 might be:

```
session:user:4291
```

A rate-limit counter for the same user might be:

```
ratelimit:user:4291:minute:2026-06-13T14
```

This convention is just a convention — Redis treats the colons as ordinary characters. But redis-cli, RedisInsight, and most monitoring tools use them to render a tree view, so it is worth following.

### Setting a TTL

Redis gives you several ways to attach an expiration to a key.

**At creation time** — the `SET` command accepts optional expiry arguments:

```redis
SET session:user:4291 "token-abc123" EX 1800
```

`EX` is seconds. `PX` is milliseconds. `EXAT` is a Unix timestamp in seconds. `PXAT` is a Unix timestamp in milliseconds. These options were added incrementally over Redis versions; if you are on a version old enough to lack them, the equivalent is a separate `EXPIRE` call immediately after `SET`. Verify current docs for your version.

**On an existing key:**

```redis
EXPIRE session:user:4291 1800
```

This sets a 30-minute TTL on an already-existing key. If the key does not exist, `EXPIRE` returns 0 and does nothing.

**Inspect the remaining TTL:**

```redis
TTL session:user:4291
```

This returns the remaining seconds. If the key has no expiry, it returns `-1`. If the key does not exist (or has already expired), it returns `-2`. That `-1` vs `-2` distinction matters: `-1` means "I exist but I live forever", not "I don't exist."

**Remove an expiry without deleting the key:**

```redis
PERSIST session:user:4291
```

This makes the key immortal again. You will not need this often, but it matters when you want to promote a cached value to a permanent record.

**Refresh the TTL on access (sliding expiration):**

```redis
EXPIRE session:user:4291 1800
```

Same command. Call it every time you read the session and the 30-minute clock resets from now. This is the core of "expire after inactivity" rather than "expire after creation."

### How expiration actually fires

This is where most developers have the wrong mental model.

Redis does **not** run a wall-clock timer for every key. That would require a timer object per key — expensive at scale. Instead, it uses two complementary mechanisms:

**1. Lazy expiration (on access)**

When you read a key — via `GET`, `HGET`, `EXISTS`, anything — Redis checks whether the key has a TTL and whether that TTL has elapsed. If the key is expired, Redis deletes it right then and returns a nil/not-found response, as if it never existed. No background process required; the read itself triggers the cleanup.

The implication: **an expired key is not guaranteed to be gone until something touches it.** If you `SET session:user:4291` with a 30-minute TTL and then nobody ever reads it, it will sit in memory — using RAM — potentially for hours, depending on the second mechanism.

**2. Active expiration (background sampling)**

To prevent expired-but-never-touched keys from accumulating indefinitely, Redis runs a periodic background job. At each cycle, it samples a small random subset of keys that have TTLs, checks which have expired, and deletes them. If the fraction of expired keys in the sample exceeds a threshold, it runs another cycle immediately. If not, it sleeps until the next scheduled cycle.

This sampling approach is deliberately approximate. It keeps CPU overhead bounded, but it means:

- Keys may linger after their TTL has technically passed.
- The longer a TTL has been exceeded, the more likely the background job has caught it — but there is no hard guarantee.
- Under heavy load or a huge keyspace, background expiration can fall behind.

**What this means in practice:**

- Do not write code that relies on "the key will be gone exactly at T+1800 seconds." It may be gone sooner (if accessed), or later (if the background job has not swept through yet).
- Memory usage can exceed what the sum of live keys would suggest, because dead-but-not-yet-reaped keys still occupy RAM.
- `DBSIZE` counts all keys including expired-but-not-yet-reaped ones, so it is not a reliable count of truly live keys.

### KEYS vs SCAN

`KEYS pattern` returns every key in the database matching a glob pattern:

```redis
KEYS session:user:*
```

This sounds useful. In development, it is. In production, it is a loaded gun pointed at your uptime.

Redis is single-threaded in its command processing. `KEYS` runs to completion before Redis handles any other command. On a database with millions of keys, this blocks for seconds — during which every client waits, timeouts fire, queues back up, and your on-call engineer gets a page.

`SCAN` is the safe replacement. It works via a **cursor**:

```redis
SCAN 0 MATCH session:user:* COUNT 100
```

The response is a two-element array: the next cursor, and a batch of matching keys. You repeat with the returned cursor until the cursor comes back as `0`, signaling a complete pass.

```redis
-- First call
SCAN 0 MATCH session:user:* COUNT 100
-- Returns: [cursor=4821, ["session:user:1", "session:user:7", ...]]

-- Next call
SCAN 4821 MATCH session:user:* COUNT 100
-- Returns: [cursor=9103, [...]]

-- ... keep going until cursor returns 0
```

`COUNT` is a hint — it tells Redis roughly how many internal dictionary slots to inspect per call, not how many results to return. You might get fewer or more than `COUNT` results per call. Do not rely on the count being exact.

Important: `SCAN` does not snapshot the keyspace. It iterates a live, changing dictionary. This means:

- Keys added after you start may or may not appear in the results.
- Keys deleted while you iterate may or may not appear.
- A key may appear more than once if the dictionary was rehashed mid-iteration (though in practice this is rare and Redis guarantees full coverage).

For auditing ("find all active sessions") this is fine. For operations that must touch each key exactly once atomically, SCAN is not the right tool — but those use cases are better served by explicit data structures (a Redis Set tracking active session IDs, for instance).

### Keyspace notifications

Redis can publish events to Pub/Sub channels when keys expire, are set, or are deleted. This feature — keyspace notifications — lets a subscriber react to expiry in near-real-time without polling.

You enable it via `notify-keyspace-events` in redis.conf or via `CONFIG SET`. Specific event types can be subscribed to, including `K` (keyspace events), `E` (keyevent events), and `x` (expired events specifically).

This lesson covers the concept so you know it exists. A full treatment belongs alongside Pub/Sub in L08. The key awareness point: **keyspace notifications fire after lazy expiration, not at the TTL deadline** — so the notification arrives when the key is accessed-and-found-expired, not at the moment the TTL ticks to zero.

---

## The workflow (copy this)

This is a step-by-step session-token store. Follow along in redis-cli or any Redis client.

**Step 1 — Write a session token with a TTL**

```redis
SET session:user:4291 "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9" EX 1800
```

The key expires in 1800 seconds (30 minutes) from this moment.

**Step 2 — Verify the TTL was set**

```redis
TTL session:user:4291
```

You should see something close to `1800`. Run it a few seconds later and watch the number decrease.

**Step 3 — Read the session (simulating a request hitting your server)**

```redis
GET session:user:4291
```

This is purely a read. The TTL is not reset. If 29 minutes have elapsed, the key will expire one minute from now regardless of this read.

**Step 4 — Refresh the TTL on access (sliding expiration)**

```redis
EXPIRE session:user:4291 1800
```

Now the 30-minute clock resets. Do this immediately after a successful GET in your application code. The pattern in pseudocode:

```python
value = redis.get("session:user:4291")
if value is not None:
    redis.expire("session:user:4291", 1800)
    return value
else:
    return None  # session expired or never existed
```

In L07 you will learn to make the GET + EXPIRE atomic using a Lua script or `GETEX` (a newer command that combines both). For now, the two-step version is sufficient to understand the concept.

**Step 5 — Inspect what happens at TTL=0**

```redis
SET short:key "gone soon" EX 5
TTL short:key   -- returns ~5
```

Wait 6 seconds, then:

```redis
TTL short:key   -- returns -2 (key does not exist)
GET short:key   -- returns nil
```

This confirms lazy expiration: the GET triggered the cleanup and returned nil.

**Step 6 — Remove an expiry with PERSIST**

```redis
SET session:admin "permanent-token" EX 3600
PERSIST session:admin
TTL session:admin   -- returns -1 (no expiry)
```

Now the admin session survives indefinitely until explicitly deleted.

**Step 7 — Audit live sessions with SCAN**

```redis
SCAN 0 MATCH session:user:* COUNT 50
```

Capture the cursor from the response. Keep iterating:

```redis
SCAN <cursor> MATCH session:user:* COUNT 50
```

Until the returned cursor is `0`. Collect all returned keys — this is your full (approximate, non-blocking) list of active sessions.

**Step 8 — Confirm why KEYS is dangerous**

In a dev environment with only a handful of keys, try:

```redis
KEYS session:user:*
```

It returns immediately and looks harmless. Now mentally project this to a keyspace with five million keys and a spike of ten thousand requests per second. KEYS runs for seconds; every one of those ten thousand clients is blocked. This is not hypothetical — it is a common source of production outages. The fix is always SCAN.

---

## Produce the artifact

Below is a session-store module skeleton. Fill in the marked sections using the commands from the workflow above. Implement this in whichever language you are comfortable with — the pseudocode maps directly to any Redis client library.

```python
import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

SESSION_TTL = 1800  # 30 minutes in seconds
SESSION_PREFIX = "session:user:"


def create_session(user_id: str, token: str) -> None:
    """
    Store a session token for user_id.
    The session must expire after SESSION_TTL seconds of inactivity.

    TODO: Use SET with EX option so the TTL is set atomically at creation.
    """
    key = SESSION_PREFIX + user_id
    # YOUR CODE HERE


def get_session(user_id: str) -> str | None:
    """
    Retrieve the session token for user_id.
    If the session exists, refresh its TTL (sliding expiration).
    If not, return None.

    TODO: GET the key, then EXPIRE it if found.
    """
    key = SESSION_PREFIX + user_id
    # YOUR CODE HERE


def delete_session(user_id: str) -> None:
    """
    Explicitly invalidate a session (logout).

    TODO: DEL the key.
    """
    key = SESSION_PREFIX + user_id
    # YOUR CODE HERE


def make_session_permanent(user_id: str) -> bool:
    """
    Remove expiry from an admin/service session.
    Returns True if the key existed and was made permanent, False otherwise.

    TODO: Use PERSIST and check its return value.
    """
    key = SESSION_PREFIX + user_id
    # YOUR CODE HERE


def list_active_sessions() -> list[str]:
    """
    Return all session keys currently in Redis.
    Must not block the server — use SCAN, not KEYS.

    TODO: Iterate SCAN with MATCH session:user:* until cursor returns 0.
    Collect and return the full list of keys.
    """
    active = []
    cursor = 0
    # YOUR CODE HERE
    return active


def inspect_session_ttl(user_id: str) -> int:
    """
    Return the remaining TTL in seconds.
    -1 means the key exists with no expiry.
    -2 means the key does not exist (expired or never created).
    """
    key = SESSION_PREFIX + user_id
    # YOUR CODE HERE


# --- Reference implementation (read after attempting) ---

def create_session_ref(user_id: str, token: str) -> None:
    r.set(SESSION_PREFIX + user_id, token, ex=SESSION_TTL)


def get_session_ref(user_id: str) -> str | None:
    key = SESSION_PREFIX + user_id
    value = r.get(key)
    if value is not None:
        r.expire(key, SESSION_TTL)
    return value


def delete_session_ref(user_id: str) -> None:
    r.delete(SESSION_PREFIX + user_id)


def make_session_permanent_ref(user_id: str) -> bool:
    return bool(r.persist(SESSION_PREFIX + user_id))


def list_active_sessions_ref() -> list[str]:
    active = []
    cursor = 0
    while True:
        cursor, keys = r.scan(cursor, match="session:user:*", count=50)
        active.extend(keys)
        if cursor == 0:
            break
    return active


def inspect_session_ttl_ref(user_id: str) -> int:
    return r.ttl(SESSION_PREFIX + user_id)
```

**Write-up task:** After you have the code working, write three sentences answering: Why does `get_session` call `EXPIRE` after `GET` instead of just relying on the original TTL? What would break if you forgot the `EXPIRE` call? And why does `list_active_sessions` use a `while True` loop with a cursor check instead of a single command?

---

## Pitfalls

### Pitfall 1 — Using KEYS in production

**Mistake:** `KEYS session:user:*` works in development. A junior engineer copies the pattern into a nightly audit script. It runs against production. The database has two million keys. Redis freezes for four seconds. Every API call times out. Alerts fire.

**Fix:** Never use `KEYS` in production code. The only legitimate use is interactive debugging in a dev environment with a small dataset. Replace every production occurrence with a `SCAN` cursor loop. If you want a fast listing, maintain an explicit Redis Set (`SADD active_sessions user:4291`) and read from that instead of scanning the keyspace.

### Pitfall 2 — Reading TTL and interpreting -1 as "not found"

**Mistake:**

```python
ttl = r.ttl("session:user:4291")
if ttl < 0:
    return "session not found"
```

This treats a key with no expiry (`-1`) the same as a key that does not exist (`-2`). An admin session made permanent via `PERSIST` would be incorrectly reported as missing.

**Fix:** Check the specific value:

```python
ttl = r.ttl("session:user:4291")
if ttl == -2:
    return "session does not exist"
elif ttl == -1:
    return "session exists with no expiry"
else:
    return f"session expires in {ttl} seconds"
```

### Pitfall 3 — Race condition between GET and EXPIRE

**Mistake:** In `get_session`, you GET the value, confirm it is not None, and then call EXPIRE. Between those two commands, another thread could delete the key. Your EXPIRE then runs against a non-existent key and silently does nothing. The next access finds the key missing.

This is low-probability in practice, but it is real. More importantly, it can cause a subtle double-request: the key expires naturally, two concurrent requests both see it as expired, both try to re-create it — this is the stampede problem you will study in L04.

**Fix:** In Redis versions that support it, use `GETEX` which atomically retrieves and sets the TTL in one command:

```redis
GETEX session:user:4291 EX 1800
```

For older versions, a Lua script can achieve the same atomicity. Both approaches are covered in L07. For now, be aware the two-step GET + EXPIRE has a tiny window of inconsistency.

### Pitfall 4 — Assuming an expired key is immediately gone from memory

**Mistake:** You set a TTL of 5 minutes on ten million keys. After 6 minutes, you assume memory is reclaimed and provision accordingly.

**Fix:** Memory reclamation is lazy and probabilistic. Keys past their TTL still consume RAM until accessed or swept by background expiration. If you have a large fleet of short-lived keys that nobody reads after expiry, background expiration will eventually clean them up, but not instantly. Factor in this lag when sizing memory. The eviction policies in L05 give you another lever for managing memory under pressure.

### Pitfall 5 — Forgetting that SCAN can return duplicates

**Mistake:** You use SCAN to find all active sessions and run a billing operation on each. Because SCAN returned `session:user:4291` twice (rare but possible during a dictionary resize), you bill the user twice.

**Fix:** SCAN guarantees full coverage but not uniqueness. Always deduplicate the results before performing write operations:

```python
sessions = list(set(list_active_sessions()))
```

Or better: use a Redis Set to track active sessions explicitly. Then membership is inherently deduplicated and you read it with `SMEMBERS` (or `SSCAN` for large sets) rather than scanning the keyspace.

### Pitfall 6 — Key naming collisions across services

**Mistake:** Your auth service uses the key `user:4291` for the session. Your profile service uses `user:4291` for the profile document. They share a Redis instance. One service overwrites the other's data silently.

**Fix:** Always include the service name or domain in the key prefix: `auth:session:user:4291` and `profile:user:4291`. Alternatively, use separate Redis logical databases (`SELECT 1`, `SELECT 2`) — though this comes with its own tradeoffs around connection pooling. The safest approach in a multi-service environment is a strong naming convention enforced at the client library level.

---

## Terms used

**Key namespace** — The flat, global space of all key names in a Redis database. There is no nesting; all keys coexist at the same level regardless of their names.

**TTL (Time To Live)** — The duration in seconds (or milliseconds) until a key is considered expired. Set via `EX`, `PX`, `EXPIRE`, `PEXPIRE`, `EXAT`, or `PEXAT`.

**EXPIRE** — The command that sets a key's TTL in seconds. Returns `1` if the key exists and the expiry was set, `0` if the key does not exist.

**PERSIST** — The command that removes a key's TTL, making it live indefinitely. Returns `1` if the expiry was removed, `0` if the key had no expiry or does not exist.

**TTL command** — Returns the remaining TTL in seconds. Returns `-1` if the key has no expiry, `-2` if the key does not exist.

**Lazy expiration** — The mechanism by which Redis deletes an expired key at the moment it is accessed, rather than on a timer. Means expired keys may linger in memory until touched.

**Active expiration** — The background sampling process Redis runs periodically to proactively delete expired keys that have not been accessed. Approximate and bounded in CPU use.

**Sliding expiration** — A pattern where the TTL is reset to its full value on every successful read, so the key expires after a period of *inactivity* rather than after a fixed time from creation.

**KEYS** — A command that returns all keys matching a glob pattern. Blocks the entire server for the duration of the scan. Safe only in dev environments with small datasets.

**SCAN** — An incremental, cursor-based iterator over the keyspace. Non-blocking; safe for production. Guarantees full coverage but allows duplicates and does not snapshot the keyspace.

**Cursor** — The opaque integer SCAN returns with each batch of results. Pass it into the next SCAN call to continue the iteration. A returned cursor of `0` signals the iteration is complete.

**GETEX** — A newer Redis command that atomically retrieves a key's value and sets its TTL in a single operation, closing the GET + EXPIRE race condition window.

**Keyspace notifications** — An opt-in feature that publishes events to Pub/Sub channels when keys expire, are modified, or are deleted. Fires on access (lazy expiration), not at the TTL deadline.

**Colon-delimited naming** — The conventional key naming pattern (`service:entity:id`) that groups related keys under a shared prefix, enabling SCAN filtering and readable tooling tree views.

---

## Going deeper

**Practice first:** Extend the session store. Add a `bump_if_exists` function that only refreshes the TTL if the key exists, and returns False if the session has already expired. Then add a `list_expiring_soon` function that scans all session keys, checks `TTL` on each, and returns those with fewer than 60 seconds remaining. Notice how many Redis round trips this requires — that observation sets up L04's caching patterns discussion.

**Understand the expiration internals more deeply:** The Redis source code for expiration lives in `expire.c`. The sampling algorithm and the thresholds for how aggressively the background job runs are documented in the official Redis documentation under "Expires." Reading it demystifies exactly when the background job runs more aggressively — knowing the threshold helps you reason about worst-case memory behavior.

**Next rung — L04, Caching Patterns and Stampede Control:** Now that you know a Redis key can expire and that expiry is not instantaneous, the natural question is: what happens to your application in the milliseconds between when a key expires and when the new value is written? If ten thousand requests arrive in that window, all of them hit your database simultaneously. That is a cache stampede, and it is the first hard problem of production caching. L04 shows you how to build defenses — probabilistic early recomputation, locks, and background refresh — so that TTL, the feature you just learned, does not become the thing that takes your system down under load.
