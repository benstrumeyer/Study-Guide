# The Core Data Structures: Hashes, Lists, Sets, Sorted Sets
> **Structure is strategy**: the data structure you choose encodes the access pattern you intend to support.

**Tier:** Beginner  ·  **Lesson handle:** Model a simple app three ways — a user profile as a hash, a recent-activity feed as a list, and a leaderboard as a sorted set — and write a short note justifying each structure choice over the others.

---

## Intuition

In the previous lesson you saw Redis as a giant key-value store where every value is a string. That framing is accurate, but it sells Redis short the same way calling a Swiss Army knife "a blade" sells it short. The blade is there, but so is the can opener, the saw, and the screwdriver — and each tool is shaped for a different job.

Redis ships with five core value types beyond the plain string: **hashes**, **lists**, **sets**, **sorted sets**, and (arriving later in the ecosystem) streams. This lesson covers the first four. Each one is not just a different container — it is a different set of operations that Redis executes atomically, at the server, in highly optimized C code. Choosing the wrong structure does not just waste memory: it forces you to pull data into application memory and do work there that Redis could have done in a single command.

Here is the analogy that carries this lesson: imagine a restaurant kitchen. Every station — grill, prep, expo — has its own tools arranged for the kind of work done there. You could technically grill a steak on the prep counter, but it would be awkward and slow. Choosing a Redis data structure is choosing which station to stand at. The station comes with the right tools already in reach.

Let us walk through the four structures one by one, then model a small application to see the choice-making in action.

---

## What's Actually Happening

### Hashes — Field/Value Maps for Objects

A **hash** in Redis is a map of string fields to string values stored under a single key. Think of it as a single row in a database table, or a JSON object, or a Python dictionary — one key holds many named sub-fields.

```
Key: user:1001
Fields:
  username  → "alice"
  email     → "alice@example.com"
  plan      → "pro"
  created   → "1718000000"
```

The critical thing hashes buy you: you can read or update **individual fields** without touching the rest of the object. Compare this to storing the same data as a serialized JSON string (a plain Redis string). To update Alice's plan in the JSON approach, you must `GET` the entire blob, deserialize it in your application, change one field, reserialize it, and `SET` the whole thing back. With a hash, you issue one command: `HSET user:1001 plan enterprise`. One round trip. One field touched on the server. No deserialization.

**Core commands:**

| Command | What it does |
|---|---|
| `HSET key field value [field value ...]` | Set one or more fields |
| `HGET key field` | Read a single field |
| `HMGET key field [field ...]` | Read several fields at once |
| `HGETALL key` | Read all fields and values |
| `HDEL key field [field ...]` | Delete fields |
| `HINCRBY key field n` | Increment a numeric field by n (atomic) |
| `HLEN key` | Count the number of fields |
| `HEXISTS key field` | Check whether a field exists |

**Complexity to remember:** `HGET` and `HSET` for a single field are O(1). `HGETALL` is O(n) where n is the number of fields — fine for small objects, something to consider if you have hashes with thousands of fields.

Redis implements hashes as a compact **listpack** (previously called ziplist) when the number of fields and the size of values are small, and upgrades to a full **hash table** when those thresholds are exceeded. This matters in practice: small hashes are extremely memory-efficient; once they graduate to hash tables they take more space. The thresholds are configurable (check `hash-max-listpack-entries` and `hash-max-listpack-value` in your config), but the defaults are sensible for typical user-profile objects.

---

### Lists — Ordered, Push/Pop from Both Ends

A **list** in Redis is a linked list of strings, ordered by insertion. You can push and pop from either end efficiently. This makes it a natural fit for:

- Queues (push to one end, pop from the other — FIFO)
- Stacks (push and pop from the same end — LIFO)
- Recent-N feeds (push new items to the head; trim the tail)
- Task queues (producer pushes, consumer pops)

The key insight is the word **ordered**. Items in a list remember the order they were inserted in. If you need "give me the last 20 activity events for this user, newest first," a list is your station.

**Core commands:**

| Command | What it does |
|---|---|
| `LPUSH key value [value ...]` | Push one or more values to the **left** (head) |
| `RPUSH key value [value ...]` | Push to the **right** (tail) |
| `LPOP key [count]` | Pop from the left |
| `RPOP key [count]` | Pop from the right |
| `LRANGE key start stop` | Read a slice by index (0-based; -1 = last element) |
| `LLEN key` | Length of the list |
| `LINDEX key index` | Read element at a specific index |
| `LTRIM key start stop` | Trim the list in-place to only the given range |
| `BLPOP key [key ...] timeout` | Blocking pop — waits until an element is available |

**Complexity to remember:** `LPUSH`, `RPUSH`, `LPOP`, `RPOP` are all O(1) — they touch only the head or tail. `LRANGE` is O(s + n) where s is the start offset and n is the number of elements returned. `LINDEX` by arbitrary index is O(n) — it has to traverse the linked list from whichever end is closer.

This is why you should always design list access patterns to work from the ends or in a short range from the head. Reaching into the middle of a long list is possible but slow.

**The trim idiom for capped feeds:**
```
LPUSH feed:user:1001 "logged in"
LTRIM feed:user:1001 0 99   # keep only the 100 most recent entries
```
You run both commands every time you add an event. The list never grows beyond 100 entries. This is one of the most common Redis patterns in production.

---

### Sets — Unique Members, Membership Tests, Set Algebra

A **set** in Redis is an unordered collection of unique strings. The word "unique" is load-bearing: Redis silently ignores duplicate additions. You never need application-side deduplication — the data structure enforces it.

Sets are the station for:

- Tracking who has seen an article (add user IDs; check membership)
- Storing tags on a post
- Finding mutual friends (intersection of two sets)
- Finding all users who are in either group A or group B (union)
- Finding users in group A but not group B (difference)

**Core commands:**

| Command | What it does |
|---|---|
| `SADD key member [member ...]` | Add one or more members |
| `SREM key member [member ...]` | Remove members |
| `SISMEMBER key member` | Check if a member exists (returns 0 or 1) |
| `SMISMEMBER key member [member ...]` | Check multiple members at once |
| `SMEMBERS key` | Return all members (use carefully on large sets) |
| `SCARD key` | Count members |
| `SINTER key [key ...]` | Intersection of multiple sets |
| `SUNION key [key ...]` | Union of multiple sets |
| `SDIFF key [key ...]` | Members in first set not in others |
| `SINTERSTORE dst key [key ...]` | Intersection, stored in a new key |
| `SRANDMEMBER key [count]` | Return random members without removing |
| `SPOP key [count]` | Remove and return random members |

**Complexity:** `SADD`, `SREM`, `SISMEMBER` are O(1). `SMEMBERS` is O(n). Set algebra (`SINTER`, `SUNION`, `SDIFF`) is O(n × m) where n is the smallest set and m is the number of elements in the remaining sets — they can be expensive on large sets, so prefer `SINTERCARD` with a LIMIT or `SINTERSTORE` for very large intersections.

Like hashes, Redis uses a compact listpack encoding for small sets and a hash table for larger ones. The threshold is configurable via `set-max-listpack-entries` and `set-max-listpack-value` (again, verify exact config key names in your version's docs).

---

### Sorted Sets — Members Ranked by Score

The sorted set is often the first thing that makes new Redis users say "oh, that's clever." It is a set (unique members), but every member carries a floating-point **score**, and the set is kept sorted by score at all times. You get uniqueness plus ordering without any application-side sort.

This makes sorted sets the natural station for:

- Leaderboards (member = username, score = points)
- Rate limiting (member = user ID, score = timestamp of last request)
- Priority queues (member = task ID, score = priority value)
- Time-series indexes (member = event ID, score = Unix timestamp)
- Autocomplete (members = terms, scores = 0, with lexicographic range queries)

**Core commands:**

| Command | What it does |
|---|---|
| `ZADD key score member [score member ...]` | Add or update members with scores |
| `ZSCORE key member` | Get the score of a member |
| `ZRANK key member` | Get the rank (0-indexed, lowest score first) |
| `ZREVRANK key member` | Rank with highest score first |
| `ZRANGE key start stop [BYSCORE] [REV] [WITHSCORES]` | Range by rank or score |
| `ZREVRANGE key start stop [WITHSCORES]` | Range from highest to lowest (older syntax) |
| `ZRANGEBYSCORE key min max [WITHSCORES] [LIMIT offset count]` | Range by score value |
| `ZINCRBY key increment member` | Increment a member's score |
| `ZREM key member [member ...]` | Remove members |
| `ZCARD key` | Count members |
| `ZCOUNT key min max` | Count members in a score range |
| `ZPOPMIN key [count]` | Pop the lowest-scoring members |
| `ZPOPMAX key [count]` | Pop the highest-scoring members |

Note: `ZRANGE` gained a major expansion in Redis 6.2 — it can now handle all the cases that previously required `ZRANGEBYSCORE`, `ZRANGEBYLEX`, `ZREVRANGE`, etc. If you are on an older version you will see those separate commands. Check your version's documentation.

**Complexity:** `ZADD`, `ZRANK`, `ZSCORE` are O(log n). Range queries are O(log n + k) where k is the number of elements returned. This is the O(log n) operation the curriculum description refers to — sorted sets do the ranking work in logarithmic time, not linear time, which matters at scale.

Internally, Redis implements sorted sets as a **skip list** combined with a hash table. The hash table gives O(1) score lookup for a known member; the skip list gives O(log n) ordered traversal and range queries. For small sorted sets, Redis uses a listpack encoding and only promotes to skip list + hash table once the structure grows past configured thresholds (`zset-max-listpack-entries`, `zset-max-listpack-value` — verify in your docs).

---

## The Workflow (Copy This)

This is the decision flow to run every time you reach for Redis to store something:

**Step 1. Name the access patterns, not the data shape.**
Before thinking about what your data looks like, think about how you will read and write it. List every query: "give me field X," "rank this user," "find the last 50 events," "check if this user already did this." These patterns drive the structure choice.

**Step 2. Match patterns to structures.**

| If you need to... | Reach for... |
|---|---|
| Store a record with named fields, update individual fields | Hash |
| Maintain an ordered sequence, push/pop ends, get recent N | List |
| Track unique membership, run set algebra (intersection, union) | Set |
| Rank things by a numeric score, do range queries by score | Sorted Set |
| Store a single scalar value, counter, or opaque blob | String |

**Step 3. Identify the dominant operation and check its complexity.**
Look up the primary command for your access pattern. Is it O(1), O(log n), or O(n)? For read-heavy hot paths, O(1) and O(log n) are your friends. O(n) is fine for small structures but dangerous as they grow.

**Step 4. Write the key name and command pair before writing code.**
Force yourself to express the access pattern as a Redis command in pseudocode before opening your editor:
```
ZADD leaderboard:weekly <score> <username>
ZREVRANGE leaderboard:weekly 0 9 WITHSCORES  # top 10
```
If you cannot write the command naturally, you may have the wrong structure.

**Step 5. Build the three-model exercise below.**
Ground the theory in a concrete app. Do not skip this.

---

## Produce the Artifact

Model a tiny social game app. It has three data needs: user profiles, activity feeds, and a leaderboard. Build all three, then write one sentence justifying each structure choice.

### Part A — User Profile as a Hash

```bash
# Create a user profile
HSET user:1001 \
  username "alice" \
  email "alice@example.com" \
  plan "pro" \
  points "0" \
  created "1718000000"

# Read the full profile
HGETALL user:1001
# 1) "username"
# 2) "alice"
# 3) "email"
# 4) "alice@example.com"
# 5) "plan"
# 6) "pro"
# 7) "points"
# 8) "0"
# 9) "created"
# 10) "1718000000"

# Update the plan without touching other fields
HSET user:1001 plan "enterprise"

# Atomically add 50 points
HINCRBY user:1001 points 50

# Check a single field — no need to fetch the whole object
HGET user:1001 plan
# "enterprise"
```

**Justification note to write:** "A hash models the user profile because the data is a named-field record and access patterns require updating individual fields (plan change, point increment) without reading or rewriting the whole object."

**Why not a string?** Storing the profile as serialized JSON means every field update requires a full GET-deserialize-modify-reserialize-SET cycle. Six round trips collapse to one, and HINCRBY replaces a read-modify-write with a single atomic increment.

**Why not a sorted set?** A sorted set requires a score; user profiles do not have a natural ranking dimension at rest. The structure adds complexity without benefit.

---

### Part B — Recent Activity Feed as a List

```bash
# Alice logs in — push event to head of her feed
LPUSH feed:user:1001 "logged_in:1718010000"

# Alice completes a level
LPUSH feed:user:1001 "level_complete:42:1718010300"

# Alice earns an achievement
LPUSH feed:user:1001 "achievement:first_win:1718010600"

# Keep only the 20 most recent events (trim on every write)
LTRIM feed:user:1001 0 19

# Display the 5 most recent events
LRANGE feed:user:1001 0 4
# 1) "achievement:first_win:1718010600"
# 2) "level_complete:42:1718010300"
# 3) "logged_in:1718010000"

# Producer/consumer pattern: another service pops work items
BRPOP task_queue:1001 30   # block up to 30 seconds waiting for a task
```

**Justification note to write:** "A list models the activity feed because the dominant access pattern is 'give me the most recent N events in the order they occurred,' which maps directly to LPUSH (newest to head) and LRANGE from index 0, with LTRIM maintaining a fixed cap."

**Why not a set?** Sets are unordered — you cannot retrieve events in insertion order. "The last 20 events" is meaningless in a set.

**Why not a sorted set?** You could use timestamps as scores, but if the only queries are "get the last N" and "trim to N," the list is simpler and insertion is O(1) versus O(log n). Reach for sorted sets when you need range-by-score queries, not just recency.

---

### Part C — Leaderboard as a Sorted Set

```bash
# Add players with scores
ZADD leaderboard:weekly 1200 "alice"
ZADD leaderboard:weekly 980 "bob"
ZADD leaderboard:weekly 1450 "carol"
ZADD leaderboard:weekly 750 "dave"

# Alice earns 150 more points — no need to know her current score
ZINCRBY leaderboard:weekly 150 "alice"

# Top 3 players, highest score first, with scores
ZREVRANGE leaderboard:weekly 0 2 WITHSCORES
# 1) "carol"
# 2) "1450"
# 3) "alice"
# 4) "1350"
# 5) "bob"
# 6) "980"

# Alice's rank (0-indexed from highest; rank 0 = first place)
ZREVRANK leaderboard:weekly "alice"
# 1   (second place, 0-indexed)

# Alice's score
ZSCORE leaderboard:weekly "alice"
# "1350"

# Players with scores between 1000 and 1500
ZRANGEBYSCORE leaderboard:weekly 1000 1500 WITHSCORES
# 1) "bob"
# 2) "980"    ← not included; 980 < 1000
# Actually: only alice (1350) and carol (1450) qualify
```

**Justification note to write:** "A sorted set models the leaderboard because the core queries — rank a specific player, list the top N, find players in a score range — are all native sorted-set operations running in O(log n) or O(log n + k), with Redis maintaining the sort order continuously rather than requiring an application-side sort on every read."

**Why not a list?** A list has no concept of score. Inserting a new player in sorted order requires finding the insertion point: O(n). Re-ranking after a score update is O(n). The list becomes a performance liability the moment scores change.

**Why not a hash?** A hash can store scores as fields (`HSET scores alice 1350`), but then "top 10 players" requires fetching all scores with `HGETALL` and sorting in application code. With 1 million players that is a catastrophic amount of data to pull across the wire for a leaderboard refresh.

---

### Part D — Bonus: Sets for Unique Tracking

Complete the picture with one set example:

```bash
# Track which users have seen article 9001 (for unread counts / read receipts)
SADD article:9001:seen_by "alice" "bob"

# Later — did carol see it?
SISMEMBER article:9001:seen_by "carol"
# 0  (no)

# Carol reads it
SADD article:9001:seen_by "carol"

# How many readers?
SCARD article:9001:seen_by
# 3

# Users who have seen article 9001 AND article 9002 (mutual readers)
SADD article:9002:seen_by "carol" "dave"
SINTER article:9001:seen_by article:9002:seen_by
# 1) "carol"
```

**Justification note:** "A set models readership because the core invariant is uniqueness (a user cannot 'read' an article twice) and the core query is membership testing (O(1)) and set algebra (intersection, union) — both of which sets handle natively and which would require expensive `DISTINCT` queries or application-side deduplication with any other structure."

---

## Pitfalls

### Pitfall 1: Storing an object as a serialized string when a hash would do

**Mistake:**
```python
# Don't do this for objects with field-level updates
redis.set("user:1001", json.dumps(user_dict))
```
Every field update requires a full read-modify-write cycle. Under concurrent traffic, two writers can clobber each other's updates (last write wins, silently losing one update).

**Fix:** Use `HSET` / `HGET` / `HINCRBY` for records with named fields. The hash operations are atomic; no race condition is possible on individual field updates.

**Exception:** Serialized strings are fine for truly atomic blobs — configuration payloads, cached API responses — where you always write and read the whole thing together.

---

### Pitfall 2: Using SMEMBERS or HGETALL on large structures in production

**Mistake:**
```
SMEMBERS user:1001:followers   # 500,000 members
```
This returns every element in a single blocking response. During that time, Redis's single-threaded event loop is occupied serving your command. Every other client waits.

**Fix:** Use `SSCAN` to iterate in pages, or redesign so you never need all members at once. `SSCAN key cursor [MATCH pattern] [COUNT hint]` returns a cursor and a batch of elements; call it repeatedly until the cursor returns 0. The same pattern applies: `HSCAN` for hashes, `ZSCAN` for sorted sets.

---

### Pitfall 3: Using a list for a leaderboard

**Mistake:** Storing scores in a list and sorting in application code on every leaderboard request.

**Fix:** Use a sorted set. `ZINCRBY` updates a score atomically, and the sort order is maintained by Redis continuously. `ZREVRANGE` with `WITHSCORES` returns the top N in one command, already sorted, with no application-side work.

---

### Pitfall 4: Using a hash for things that need ranking

**Mistake:**
```
HSET leaderboard alice 1350 bob 980 carol 1450
HGETALL leaderboard   # fetch all, sort in Python/Node
```

This works until you have thousands of players. Then every leaderboard read pulls a large hash into memory, sorts it, and takes only the top N. Network and CPU both suffer.

**Fix:** Use a sorted set. The data structure does the sort for you, and `ZREVRANGE leaderboard 0 9` is a single O(log n + 10) operation.

---

### Pitfall 5: Forgetting that sorted set members must be unique

**Mistake:** Trying to log multiple events with the same identifier as sorted set members.

```
ZADD events 1718010000 "page_view"
ZADD events 1718010300 "page_view"   # silently updates score, does not add a second entry
```

A sorted set updates the score of an existing member rather than adding a duplicate. If you need multiple events of the same type, include a unique suffix (event ID, UUID, or counter) in the member string.

**Fix:**
```
ZADD events 1718010000 "page_view:uuid-abc"
ZADD events 1718010300 "page_view:uuid-def"
```

---

### Pitfall 6: Ignoring list vs. sorted-set complexity for insertion

**Mistake:** Using a list to maintain a sorted feed by inserting into the correct position:
```
# Find insertion point, then...
LINSERT feed:trending BEFORE "item_with_lower_score" "new_item"
```

`LINSERT` is O(n) — it scans the list to find the pivot element. On a long list this is a performance disaster.

**Fix:** Any time "insert in sorted position" is a requirement, use a sorted set. Sorted insertion is `ZADD`, which is O(log n).

---

## Terms Used

**Hash** — A Redis value type that stores a map of string fields to string values under a single key. Supports field-level reads and writes without touching the full object.

**List** — A Redis value type that is a doubly linked list of strings, ordered by insertion. Supports efficient push and pop from either end and range reads.

**Set** — A Redis value type that is an unordered collection of unique strings. Supports O(1) membership testing and set algebra (intersection, union, difference).

**Sorted Set** (also called zset) — A Redis value type where each member is associated with a floating-point score; members are kept ordered by score at all times. Supports range queries by rank or score in O(log n).

**LPUSH / RPUSH** — Commands to push values to the left (head) or right (tail) of a list.

**LPOP / RPOP** — Commands to pop (remove and return) values from the left or right of a list.

**LRANGE** — Command to read a slice of a list by index range, returning elements in list order.

**LTRIM** — Command to trim a list in-place, keeping only elements within a specified index range.

**HSET / HGET / HGETALL** — Commands to set one or more hash fields, read a single field, or read all fields and values respectively.

**HINCRBY** — Atomically increments a hash field's numeric value by a given integer.

**SADD / SREM / SISMEMBER** — Commands to add members to a set, remove members, and test membership.

**SINTER / SUNION / SDIFF** — Set algebra commands: intersection (members in all sets), union (members in any set), difference (members in the first set not in others).

**ZADD** — Command to add or update sorted set members with their scores.

**ZRANK / ZREVRANK** — Commands to get a member's rank ordered from lowest or highest score respectively (0-indexed).

**ZRANGE / ZREVRANGE / ZRANGEBYSCORE** — Commands to retrieve sorted set members by rank range or score range.

**ZINCRBY** — Atomically increments a sorted set member's score.

**Skip list** — The internal data structure Redis uses for sorted sets, enabling O(log n) ordered traversal and range operations.

**Listpack** (formerly ziplist) — A compact, memory-efficient encoding Redis uses for small hashes, lists, sets, and sorted sets before promoting them to their full data structures when they exceed size thresholds.

**SCAN / SSCAN / HSCAN / ZSCAN** — Cursor-based iteration commands that page through a key space or collection without blocking the server, as a safe alternative to KEYS, SMEMBERS, HGETALL, and SMEMBERS on large structures.

**O(1) / O(log n) / O(n)** — Big-O complexity notation for time cost as the data size grows. O(1) is constant time; O(log n) grows very slowly (doubling the data adds one step); O(n) grows linearly (doubling the data doubles the work).

---

## Going Deeper

**Practice with a real Redis instance.** The concepts in this lesson only click when you have typed the commands and seen the outputs. Run Redis locally via Docker (`docker run -p 6379:6379 redis:alpine`) or use the official Redis Playground at try.redis.io to experiment without any setup.

**Read the Redis documentation command reference** for each structure. Each command page lists the time complexity, the return value shape, edge cases (what happens when the key does not exist? what if you call LPOP on an empty list?), and any version-specific behavior. These details matter in production.

**Explore HyperLogLog** if approximate set cardinality at massive scale interests you. Redis's `PFADD` / `PFCOUNT` gives you a count of unique elements in a very large set using a fraction of the memory a real set would need, at the cost of a small approximation error. It appears again in Lesson 9 (Scaling Out).

**Explore the Streams type** (not covered here) if you need a durable, ordered, consumer-group-aware log rather than a capped list. Streams are introduced in Lesson 8 (Messaging).

**Next rung — Lesson 3: Keys, TTL, and Expiration.** Now that you know how to store data in the right structure, the next question is: how long should it live? Redis treats expiration as a first-class feature, and understanding *how* Redis reclaims expired keys (lazily, probabilistically) changes how you reason about memory and data freshness. You will also learn why `KEYS *` is a production hazard and how `SCAN` replaces it safely.
