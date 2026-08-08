# Hash Maps and the O(1) Lookup

> **The single highest-leverage refactor in everyday software**: replace a linear search inside a loop with a map-backed constant-time check, collapsing O(n²) down to O(n).

**Tier:** Novice  ·  **Lesson handle:** A nested-loop search rewritten to build a map/set once then look up in O(1) inside the loop, with before/after complexity stated and one named property given up by switching to a hash structure.

---

## Intuition

Picture a coat check at a busy restaurant. You walk in, hand your coat to the attendant, and she gives you a small numbered ticket — say, ticket 47. Two hours later you come back. You hand over ticket 47 and she walks directly to hook 47, grabs your coat, and hands it to you. The whole transaction takes the same amount of time whether there are ten coats or ten thousand.

Now imagine the same restaurant without a coat check system. You say "I had a grey wool coat with silver buttons." The attendant sighs, starts at hook 1, and works her way down the row. With ten coats that's a shrug. With a thousand coats on a Friday night, your Uber is leaving without you.

That is the hash map. The key — "grey wool coat with silver buttons" — goes through a process that assigns it a number (the ticket). The number is an index into a table of slots (the hooks). Lookup, insert, and delete all jump directly to that slot. They don't scan. They don't compare their way through the collection. They compute a destination and go there.

The magic and the limitation are the same thing: the ticket number is derived from the key itself, not from the key's meaning. The coat check doesn't sort by color or owner name. It doesn't let you ask "give me all the grey coats." It only answers one question brilliantly: "do you have the thing with this exact label, and if so, what is it?"

Everything in this lesson flows from that one trade. You gain an almost-free answer to exact-match questions. You give up order, range queries, and an absolute guarantee about that cost.

---

## What's actually happening

### The hash function turns a key into a bucket index

A hash function takes a key — a string, an integer, a tuple, whatever your language allows — and produces a number. That number, reduced modulo the table size, becomes a bucket index.

The details of how this works inside your standard library vary, and you don't need to implement one from scratch to use hash maps well. What matters is the contract: the same key always produces the same bucket index, and the function tries to spread different keys across different buckets as evenly as possible. An ideal hash function is deterministic, fast to compute, and uniform in its distribution.

When you write `table["alice"] = 42` in Python or `map.put("alice", 42)` in Java, the runtime calls a hash function on the string `"alice"`, gets some number, takes it modulo the current table capacity, and stores the value at that position. When you later ask for `table["alice"]`, it hashes `"alice"` again, lands on the same slot, and returns what's there. The number of other entries in the table is irrelevant to this process.

### Average O(1) for lookup, insert, and delete

Because every operation reduces to "compute a slot, go there directly," the cost is dominated by the hash function itself rather than by the number of stored elements. The hash function runs in time proportional to the size of the key (a very long string takes longer to hash than a short one) but not to the number of entries in the table. For practical key sizes this is effectively constant. That gives you the three core operations — lookup, insert, delete — at average O(1).

"Average" is doing real work in that sentence. We'll come back to the worst case.

### Collisions: when two keys land in the same bucket

No hash function is perfect. For any table of finite size, multiple keys will sometimes hash to the same bucket. This is a collision. The runtime handles it with one of a few strategies — chaining (each bucket holds a small list of entries) or open addressing (probe neighboring slots) are the two dominant families — but from your perspective as a user, the behavior is the same: under normal conditions collisions are rare and the list-per-bucket stays very short, so lookup still costs roughly constant time.

The cost climbs when many keys collide into the same bucket, because at that point the lookup degrades to a linear scan through the collision chain. In the absolute worst case — every key hashing to the same bucket — a hash map with n entries costs O(n) per lookup, identical to a plain array scan. That worst case is rare in practice but not impossible, and it becomes more likely with adversarially chosen keys.

```mermaid
flowchart TD
    K["key: \"alice\""] --> H["hash function"]
    H --> M["hash(key) mod table_size"]
    M --> B2["bucket 2 (collision chain)"]
    B2 --> E1["alice -> 42"]
    B2 --> E2["bob -> 17"]
```
*A key hashes to a bucket index; two keys landing in the same bucket form a chain instead of overwriting each other.*

### Resizing and the load factor

A hash table has a load factor: roughly the ratio of stored entries to available buckets. As you insert entries and the load factor climbs, collisions become more frequent and performance degrades. Standard library implementations monitor this and automatically resize the table — typically doubling the bucket count and rehashing all existing entries — when the load factor crosses a threshold. The rehash itself costs O(n), but it happens infrequently enough that inserting n items into a growing table costs O(n) total. Spread over n inserts, that's O(1) amortized per insert.

Amortized means you're paying a running average. Any individual insert is O(1) except occasionally when a resize fires, which is O(n). The average over all operations works out to O(1). This is the same analysis as a dynamic array's append. You need to know this word because "amortized O(1)" and "guaranteed O(1)" are different promises, and that difference matters in latency-sensitive code.

### Set vs map: two flavors of the same mechanism

A set is a hash map that stores only keys, throwing away the value. Its job is membership: "is this item in the collection?" and "deduplicate this collection." If you want to know whether a username is taken, whether a URL has been visited, or whether an integer appears in a list, a set is your tool.

A map (also called a dictionary, hash map, or associative array depending on the language) stores key-value pairs. Its job is association: "what is the value corresponding to this key?" Counting word frequencies, indexing rows by ID, caching computed results keyed by input — these are all map jobs.

The underlying machinery is identical. Choosing between them is a question of whether you need to retrieve a value or merely confirm presence. If you find yourself storing `True` as the value in every map entry just to use `.contains()`, you want a set.

---

## The signature refactor

This is the most important practical skill this rung teaches. Recognize the pattern in the wild, name it, and know exactly how to fix it.

### The smell: a search inside a loop

```
# Before — O(n²)
def has_duplicate(items):
    for i in range(len(items)):
        for j in range(i + 1, len(items)):
            if items[i] == items[j]:
                return True
    return False
```

Two nested loops, each growing with n. For a list of 10,000 items, this does on the order of 50 million comparisons. For 100,000 items, 5 billion. This is the quadratic wall.

The structural cause is that for each item in the outer loop, you're doing a linear scan to answer "have I seen this before?" You're building no memory between iterations. Each outer step forgets everything the previous outer step discovered.

### The fix: build a lookup table once, check in O(1)

```
# After — O(n)
def has_duplicate(items):
    seen = set()
    for item in items:
        if item in seen:
            return True
        seen.add(item)
    return False
```

One loop. For each item you ask the set one constant-time question: "have I seen this?" Then you add it. The set accumulates memory across iterations. You never scan the collection again. For 10,000 items: roughly 10,000 operations. For 100,000 items: roughly 100,000 operations. Linear, not quadratic.

The general shape of this refactor:

1. You have an outer loop over n items.
2. Inside that loop, you search a list or array to answer a question about a specific value.
3. That inner search is O(n).
4. Total: O(n) outer × O(n) inner = O(n²).

The fix: build a set or map from the searchable data before the outer loop (O(n) one time). Then inside the outer loop, replace the inner search with a hash lookup (O(1)). Total: O(n) to build + O(n) × O(1) to query = O(n).

### The key vs value decision inside the refactor

When you reach for a set, you're only tracking presence. When you reach for a map, you're tracking presence and attaching data to each seen item.

```
# Map version — O(n), returns the two indices too
def two_sum(nums, target):
    seen = {}          # value -> index where we saw it
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

Same structural pattern: one pass, O(1) lookup per step. The map stores not just "we saw this number" but also "we saw it at this index," which is the extra information the problem requires.

### What you surrender

Switching from a sorted list or an array to a hash structure is not free. You give up:

**Ordering.** A hash map iterates in an arbitrary, implementation-defined order. In many languages this order is not even stable between program runs (some runtimes deliberately randomize hash seeds as a security measure against adversarial input). If you need to iterate keys in sorted order, or answer "give me all keys between A and B," a hash map is the wrong tool.

This is the property you must name explicitly whenever you make the refactor. Not just "before: O(n²), after: O(n)" but also "property surrendered: ordering — iteration order is arbitrary and we no longer support range queries." If the calling code never needs order or range, you lose nothing that mattered. If it does, you need a different structure or a complementary one.

---

## The workflow (copy this)

**Step 1 — Spot the smell.**
Look for a loop whose body contains a linear search: `if x in list`, `list.index(x)`, `array.find(x)`, a manual for-loop scan, or a database query executed once per row. Any time you search a collection of size m inside a loop of size n, suspect O(n × m).

**Step 2 — Ask: do I need the value, or just presence?**
"Is this item in the collection?" → set.
"What data is associated with this item?" → map.
If you're storing dummy values (like booleans) in a map just to check membership, you want a set.

**Step 3 — Build once, outside the loop.**
Construct the set or map from the data you were searching. This is O(n) or O(m) and happens exactly once. If the data is static (doesn't change during the loop), build it entirely before the loop starts.

**Step 4 — Replace the inner search with a hash lookup.**
`if x in seen` costs O(1). `seen[x]` costs O(1). The inner loop disappears.

**Step 5 — State the before/after complexity and name the surrendered property.**
"Before: O(n²). After: O(n). Property surrendered: ordering — keys no longer iterate in insertion or sorted order."

**Step 6 — Check: is ordering or range querying needed anywhere downstream?**
Scan the code that uses this structure. If any caller iterates expecting a sorted sequence or asks for keys in a range, you have introduced a bug. Either use a sorted map / ordered dict, add a sort step after, or reconsider the refactor.

---

## Produce the artifact

Fill this template when you apply the refactor. It's what you hand to a reviewer or write in a code comment.

```
## Hash-map refactor record

### Before
Code shape:  [outer loop over N] × [inner scan of M]
Complexity:  O(N × M)   (quadratic when N ≈ M)
Structure:   [list / array / unindexed collection being scanned]

### After
Code shape:  [build map/set from M in O(M)] + [outer loop over N with O(1) lookup]
Complexity:  O(N + M)   (linear)
Structure:   [set / map keyed by ___]
Key stored:  [what the key is]
Value stored (if map): [what the value is, or "N/A — using set"]

### Property surrendered
[Choose one or more that apply:]
- Ordering: iteration order is now arbitrary; range queries not supported.
- Memory: table uses more memory than the raw list (~2–4× overhead typical).
- Worst-case guarantee: average O(1), but degenerate inputs can hit O(n).
- Mutability constraint: keys must be immutable/hashable (no lists, dicts as keys).

### Downstream check
[Confirm that no caller relies on the surrendered property, or document how it's handled.]
```

Example filled out for the duplicate-detection refactor:

```
## Hash-map refactor record

### Before
Code shape:  nested loop — outer i over items, inner j over items[i+1:]
Complexity:  O(n²)
Structure:   plain list scanned linearly per outer iteration

### After
Code shape:  one pass — build set incrementally, O(1) membership check per item
Complexity:  O(n)
Structure:   set keyed by item value
Key stored:  the item itself
Value stored: N/A — using set

### Property surrendered
- Ordering: set does not preserve insertion order; range queries not supported.
- Memory: set allocates a hash table larger than the raw list.

### Downstream check
Callers only need True/False (has_duplicate). No caller iterates the set or queries a range. Refactor is clean.
```

---

## Pitfalls

**Pitfall 1: Using a map when you need order or range — "The wrong tool, confidently applied."**
The tell: you refactor a slow search to a map, then a bug report arrives — "the results come back in a random order" or "the range filter stopped working." You traded O(n²) for a broken feature.
Fix: before reaching for a hash structure, ask whether the caller ever (a) iterates expecting a consistent order, or (b) queries a range like "all keys between 'alice' and 'zelda'." If yes, you need a sorted map (backed by a balanced tree) or a sorted list. The hash refactor is only safe when the workload is purely exact-match lookups.

**Pitfall 2: Using an unhashable or mutable type as a key.**
The tell: a runtime error at the hash-lookup line — "TypeError: unhashable type: 'list'" in Python, or subtler undefined behavior in other languages. Or worse: no error, but the lookup silently fails because the key object was mutated after insertion, changing its hash.
Fix: keys must be immutable and have a stable hash. Strings, integers, tuples of immutables — fine. Lists, dicts, plain objects without a custom hash — not fine. If your natural key is a list (say, a coordinate pair), convert it to a tuple first. Never mutate an object that is currently living as a key in a hash structure.

**Pitfall 3: Assuming O(1) is a guarantee, not an average.**
The tell: your code runs fine in testing with random data, but under load with certain inputs performance craters. Or a profiler shows hash-lookup lines consuming far more time than expected.
Fix: understand that O(1) for hash maps is an average-case claim. Worst-case is O(n). This happens when many keys collide — either because the hash function is poor for your key type, or because an adversary is crafting inputs to collide. In production systems that receive untrusted key data (web servers, parsers), prefer hash functions or map implementations that use randomized seeds to prevent adversarial collision attacks. Most modern standard libraries do this by default, but it's worth confirming.

**Pitfall 4: Rebuilding the map inside the loop — defeating the entire point.**
The tell: the code looks like a refactor but is still slow. On inspection, the map is constructed freshly on every outer iteration.
```
# Still O(n²) — map rebuilt each time
for item in items:
    lookup = {x: True for x in other_items}  # O(n) inside the loop!
    if item in lookup:
        ...
```
Fix: build the lookup structure once, before the outer loop starts, and reuse it across all iterations. The single build cost is O(n). Spreading that cost inside the loop buys you nothing and often adds constant-factor overhead on top.

**Pitfall 5: Ignoring memory cost on large key sets.**
The tell: a refactor that works perfectly on a laptop with a thousand items causes memory pressure in production with tens of millions of items. A hash table stores not just the keys and values but also empty bucket slots, load-factor headroom, and per-entry metadata. The overhead is real.
Fix: estimate the memory footprint before deploying. If the key set is enormous and memory is constrained, consider whether a Bloom filter (probabilistic set with tiny memory footprint), a sorted array with binary search (O(log n) but compact), or chunked processing better fits the budget. Don't default to "hash map = always fine" at scale without a measurement.

**Pitfall 6: Confusing "not found" with "value is falsy."**
The tell: a subtle correctness bug where keys that map to zero, empty string, `None`, or `False` are treated as absent.
```
# Bug: 0 and "" are valid values but evaluate as falsy
if map.get("key"):
    use(map["key"])
```
Fix: check for absence explicitly. Use `"key" in map` (membership test) or `map.get("key", SENTINEL) is not SENTINEL`. The membership test and a sentinel value are both correct; falsy checks are not.

---

## Terms used

- **Hash map** — a structure that uses hashing to give near-constant lookup, insert, and delete by key, at the cost of ordering. Also called a dictionary, associative array, or hash table depending on the language.

- **Dictionary** — see hash map; the name Python uses for its built-in hash map.

- **Hash function** — a function that turns a key into a bucket index. It must be deterministic (same key always yields same index) and ideally distributes keys uniformly across buckets.

- **Bucket** — a slot a hash function maps a key into. Collisions occur when multiple keys land in the same bucket.

- **Collision** — when two keys hash to the same bucket. Handled by chaining (a list per bucket) or open addressing (probing nearby slots). Too many collisions degrade a hash map toward O(n).

- **Set** — a structure storing unique items for fast membership testing and deduplication. Internally a hash map whose values are discarded.

- **Membership** — answering "is this item present?" — the core job of a set.

- **Deduplication** — removing duplicate items. A natural job for a set: insert all items; duplicates are silently ignored.

- **Key** — the lookup value in a map. Must be immutable and hashable.

- **Value** — the data associated with a key in a map.

- **Amortized** — an average cost spread over many operations, where occasional expensive steps (like a hash table resize) are averaged into cheap ones. Amortized O(1) insert is not the same as guaranteed O(1) insert.

- **Average case** — the expected cost over typical inputs, as opposed to the best or worst case. Hash map operations are O(1) average case.

- **Worst case** — the most expensive input scenario. For a hash map, worst case is O(n) per lookup when all keys collide into one bucket.

- **Load factor** — the ratio of stored entries to available buckets. High load factors cause more collisions. Standard libraries resize the table when this crosses a threshold.

- **Quadratic** — O(n²); cost grows with the square of input, the signature of a nested loop. The pattern this lesson teaches you to eliminate.

---

## Going deeper

**Read:**
Look at how your primary language implements its hash map or dictionary. Python's documentation on `dict` discusses hash-based implementation at a conceptual level. Java's `HashMap` documentation describes load factor and resize behavior. Understanding the load factor threshold and what triggers a rehash will make the "amortized O(1)" claim concrete rather than abstract.

**Practice:**
Pick one problem you've already solved (or a classic you know) where the naive solution has a nested loop — two-sum, contains-duplicate, first-non-repeating-character, group-anagrams. Write the O(n²) version first, state its complexity, then rewrite it with a hash map, state the new complexity, and name the property surrendered. Do this three times until the pattern is automatic.

**Bridge to Rung 4 — when order actually matters:**
The hash map's great weakness is that it throws away order. Rung 4 confronts this directly. It covers the structures that respect the sequence things arrive in — dynamic arrays, linked lists, stacks, and queues — and the family of problems where insertion order, LIFO behavior, or FIFO behavior is the entire point. Once you know both tools (hash map for instant lookup, ordered structures for sequencing), you'll see that many real problems require a combination of the two: a queue to determine processing order, and a set to detect whether something is already in the queue. That pairing appears constantly. Rung 4 builds the second half.
