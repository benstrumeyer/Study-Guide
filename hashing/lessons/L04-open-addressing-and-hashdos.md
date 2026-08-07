# Open Addressing and HashDoS
> When the hooks fill up you either probe to the next free slot or build a bigger coatroom — and you keep the hook formula secret so an attacker can't stampede every key onto one slot.

**Tier:** 4/10 - The Full Table | **Lesson handle:** `open-addressing-and-hashdos`

## Intuition

The previous rung solved collisions by hanging a second coat on the same hook: each bucket holds a linked list, and two keys that hash to the same bucket just share it. That's *separate chaining*, and it's what most textbooks draw first because it's easy to reason about.

But look at what chaining actually costs. Every element lives in a separately allocated node somewhere else in memory. Walking a chain means chasing pointers — each hop is a cache miss, a trip out to RAM while the CPU twiddles its thumbs. On modern hardware a cache miss can cost as much as a hundred arithmetic instructions. A hash table that's theoretically O(1) can crawl because it spends all its time waiting for memory.

*Open addressing* is the other way to resolve collisions, and its whole pitch is: keep everything inside one flat array, no side allocations, no pointer chasing. When two keys want the same slot, the second one doesn't hang off the first — it walks forward to the next open slot and sits there. The array *is* the table. This is why the fastest hash tables in the world — the ones inside Rust's standard library, inside Google's Abseil, inside high-performance databases — are open-addressed. They stay in cache.

The catch is that open addressing is a more delicate machine. Deletion is genuinely tricky (you can't just blank a slot). Performance falls off a cliff as the table fills, so resizing discipline matters more. And both chaining and open addressing share a darker vulnerability: if an *attacker* gets to choose your keys, they can force every key onto the same slot on purpose, collapsing your O(1) table into an O(n) linked list and taking your server down with a few kilobytes of crafted input. That attack is called **HashDoS**, and defending against it is why every modern language now secretly randomizes its hashing. This lesson is the full table: how open addressing works, how resizing keeps it fast, and how to stop an adversary from weaponizing the whole structure.

## What's actually happening

### Probing: the walk to the next free hook

In open addressing, `hash(key)` gives you a starting slot. If it's occupied by a different key, you follow a **probe sequence** — a deterministic recipe for which slot to try next, and next, until you find either your key (on lookup) or an empty slot (on insert). The recipe is the whole design. Three classic ones:

**Linear probing.** Try slot `h`, then `h+1`, `h+2`, `h+3`, wrapping around the end. Dead simple, and the friendliest possible pattern for the CPU cache because you're reading consecutive memory. Its weakness is **primary clustering**: occupied slots clump into long contiguous runs, and every new key that lands anywhere in a run has to walk to the end of it. Worse, a key landing in a run makes the run longer, which makes future collisions more likely — clusters grow clusters. One long run poisons a whole neighborhood.

**Quadratic probing.** Try `h`, then `h+1`, `h+4`, `h+9` — offsets going up by squares (`h + i²`). This scatters the probe sequence so keys that start at the same slot don't march in lockstep, which kills primary clustering. It introduces milder **secondary clustering** (keys with the *same* starting slot still follow the identical jump pattern) and is less cache-friendly because you're jumping around. It also needs care with table sizing so the sequence actually visits enough slots.

**Double hashing.** Compute a *second* hash of the key and use it as the step size: try `h`, `h + g(key)`, `h + 2·g(key)`, and so on. Now two keys that collide at the start almost certainly have different step sizes, so they diverge immediately. This gives the best distribution — closest to the theoretical ideal of "uniform hashing" — at the cost of an extra hash computation and poor cache behavior.

```mermaid
flowchart TD
    Start["hash(key) -> slot h"] --> Check{"slot occupied by\na DIFFERENT key?"}
    Check -->|no| Done["stop: found key\nor found empty slot"]
    Check -->|yes| Probe["advance by probe rule"]
    Probe --> Linear["linear: h+1, h+2, h+3\n(cache-friendly, clusters)"]
    Probe --> Quad["quadratic: h+1, h+4, h+9\n(less clustering)"]
    Probe --> Double["double hash: h + i*g(key)\n(best spread, extra hash)"]
    Linear --> Check
    Quad --> Check
    Double --> Check
```
**Every open-addressing scheme is the same loop — "occupied? advance and retry" — and the probe rule is the only thing that changes.**

### Robin Hood hashing: steal from the rich

There's a clever variant worth knowing because real libraries use it. In plain linear probing, some keys sit exactly where they hashed (probe distance 0, "rich") while others got pushed far down a cluster (probe distance 8, "poor"). **Robin Hood hashing** evens this out: during insertion, if the key you're carrying has traveled farther from its home slot than the key already sitting in the current slot, you swap — the poor key takes the slot, and you keep carrying the now-displaced rich key forward. The effect is that probe distances stay tightly bunched around the average instead of having a few unlucky keys with enormous ones. This dramatically shrinks worst-case lookup time and is why Robin Hood linear probing shows up in production hash tables.

### The tombstone problem: why you can't just delete

Deletion is where open addressing bites. Suppose keys A, B, C all hashed to slot 5, so linear probing placed them at 5, 6, 7. Now you delete B by blanking slot 6. Later you look up C: you start at slot 5 (occupied by A, not C), probe to slot 6 — *empty* — and conclude C isn't in the table. But it is, sitting right there at slot 7. Blanking the slot **broke the probe chain** that lookups depend on.

The fix is a **tombstone**: a special marker meaning "something was deleted here, keep probing past me." A lookup treats a tombstone as "occupied, not your key, keep going." An insert may reuse a tombstone slot. Tombstones solve correctness but accumulate as dead weight — a table full of tombstones probes as slowly as a full table even if it's logically half-empty. So implementations count tombstones toward the load factor and periodically rehash to sweep them out.

```mermaid
stateDiagram-v2
    [*] --> Empty
    Empty --> Occupied: insert key
    Occupied --> Tombstone: delete key
    Tombstone --> Occupied: insert reuses slot
    Occupied --> Occupied: lookup / update
    Tombstone --> Tombstone: lookup probes PAST
    note right of Tombstone
        Never revert Tombstone to Empty
        on delete -- that would break
        the probe chain for later keys.
    end note
```
**A slot has three states, not two; the tombstone exists purely to keep probe chains intact after a deletion.**

### Load factor and resizing: why insert is still O(1)

**Load factor** α = (number of entries) / (number of slots). It's the single most important health number for an open-addressed table, because probe length explodes as α approaches 1. The math is stark: for linear probing the expected probes on an unsuccessful search scale roughly with 1/(1−α)². At α = 0.5 that's about 2 probes; at α = 0.9 it's about 50. An open-addressed table cannot even *reach* α = 1 usefully — the last few inserts would probe nearly the entire array. So these tables keep α well below 1, commonly resizing at a threshold like 0.7–0.9 (chaining tables tolerate higher, sometimes α > 1, because a chain can always grow).

**Resizing** is the escape valve. When α crosses the threshold, you allocate a new, larger backing array (typically double the size, kept a power of two so `hash % size` becomes a fast bit-mask), then **rehash**: re-insert every live entry into the new array, because a key's slot depends on the array size and every slot address just changed. Tombstones are dropped during this sweep — that's the free cleanup.

Rehashing the whole table is O(n), which sounds like it ruins the O(1) promise. It doesn't, because of **amortized analysis**: doubling means you rehash after 1, 2, 4, 8, 16... inserts, and the total rehashing work across n inserts sums to about 2n — a constant amount of extra work *per insert on average*. Any single insert might trigger an expensive resize, but averaged over the table's life, insertion stays **amortized O(1)**. (The word "amortized" matters: latency-sensitive systems sometimes dislike the occasional resize spike and use incremental rehashing to smear the cost across many operations.)

| | Separate chaining | Open addressing |
|---|---|---|
| Where entries live | side-allocated nodes | inside the array |
| Cache behavior | pointer chasing, misses | contiguous, cache-friendly |
| Load factor tolerated | can exceed 1 | must stay below 1 (resize ~0.7–0.9) |
| Deletion | remove list node, simple | needs tombstones |
| Memory overhead | per-node pointer(s) | empty-slot slack |
| Worst case under attack | long linked list, O(n) | long probe cluster, O(n) |

**Chaining is forgiving and simple; open addressing is faster in the common case but demands resize discipline and tombstones — pick based on whether cache performance or deletion simplicity matters more.**

### HashDoS: turning your own table against you

Now the security half. Everything above assumes keys spread out. The **expected** O(1) depends on `hash(key)` scattering keys uniformly. But what if an attacker gets to *choose* the keys? Web servers do this constantly: HTTP headers, JSON object fields, POST form parameters, URL query strings — all get parsed into hash maps, and all are attacker-controlled strings.

If the attacker knows your hash function (and for a fixed, public, unseeded hash function they do), they can compute thousands of distinct strings that **all hash to the same bucket**. Send those as, say, 10,000 JSON keys in one request. Every insert collides with every prior one. Your O(1) map degrades to an O(n) list (chaining) or one giant probe cluster (open addressing), and inserting n colliding keys costs O(n²) total. A single small request pins a CPU core at 100% for seconds. A handful of such requests takes the service down. This is **HashDoS** (hash-flooding), and it was demonstrated against essentially every major web language and framework around 2011–2012 — the disclosure that made the whole industry change how hashing works.

```mermaid
sequenceDiagram
    participant A as Attacker
    participant P as Parser
    participant M as Hash map
    A->>P: POST with 10,000 keys<br/>all crafted to one bucket
    P->>M: insert key 1
    P->>M: insert key 2 (collides, probe/chain grows)
    P->>M: insert key N (walks entire cluster)
    Note over M: O(n^2) total work<br/>CPU pinned at 100%
    M-->>A: server unresponsive
```
**HashDoS weaponizes the worst case: attacker-chosen keys that all collide turn an O(1) structure into an O(n²) tarpit from a few kilobytes of input.**

### The defense: seeded, keyed hashing (SipHash)

The fix is to make the hash function **unpredictable to the attacker**. At process startup, the program generates a random secret **seed** (a key) and mixes it into every hash computation. Now `hash(key)` is really `hash(seed, key)` — the attacker doesn't know the seed, so they can't precompute a set of colliding keys. Each process, each restart, distributes keys differently. The precomputation attack collapses.

But not just any seeded hash works — you need one where knowing many (input, output) pairs still doesn't let the attacker recover the seed or find collisions. That's a stronger property than uniformity; it's a **keyed pseudorandom function**. **SipHash**, designed by Aumasson and Bernstein specifically for this problem, is the standard answer: fast enough to hash short keys on the hot path, but cryptographically strong enough that observing outputs doesn't leak the seed. This is why Python (since 3.4), Rust's default `HashMap`, Ruby, and others hash with SipHash-family functions seeded per process. It's the direct reason two runs of the same Python program iterate a `dict`'s string keys in different orders — the seed changed. (SipHash and the crypto-vs-non-crypto distinction get their full treatment in L02 and L05; here the point is *why a keyed hash is the HashDoS antidote*.)

> **Common misconception:** "Randomized hashing means my hash table is now secure." It only defends against the *precomputed-collisions* attack, and only if the seed truly stays secret. If your program leaks the seed (some do, through timing side channels or by exposing iteration order), or if you use a fast *non-keyed* hash like a bare FNV or xxHash for untrusted input, you're still exposed. Seeding is necessary, not sufficient — and it's specifically for *untrusted* keys. For internal keys you control, an unseeded fast hash is perfectly fine and faster.

## The workflow (copy this)

When you're choosing or debugging a hash table under these concerns:

1. **Ask who controls the keys.** Internal, trusted keys (enum values, your own IDs)? A fast unseeded hash is fine. Untrusted keys from the network (headers, JSON, query params)? You need a seeded/keyed hash — verify your language's default map already does this, or reach for one that does.
2. **Pick a collision strategy for your access pattern.** Cache-bound, read-heavy, deletions rare? Open addressing (ideally Robin Hood linear probing). Deletions frequent and simplicity matters, or entries are large? Chaining is more forgiving.
3. **Set and watch the load factor.** Know your resize threshold. If you can size the table up front (you know roughly how many entries), pre-size it to avoid resize churn.
4. **Handle deletion honestly.** In open addressing, delete via tombstone, count tombstones toward load, and rehash to reclaim. Never blank a slot to `empty`.
5. **Confirm resizing is amortized, not pathological.** Grow by a multiplicative factor (usually 2×), not a fixed increment — additive growth makes insertion O(n) amortized and quietly destroys performance.
6. **Threat-model the worst case, not the average.** For any map touching untrusted input, write down what happens if every key collides. If the answer is "the request thread hangs," you have a HashDoS exposure regardless of average-case speed.

## Produce the artifact

Write a one-page "hash table decision card" for a specific map in a system you know (or a hypothetical web request parser). Fill in:

- **Key source:** trusted / untrusted (and why)
- **Collision strategy:** chaining / open addressing + probe rule, with the reason
- **Load factor threshold & resize policy:** e.g. "resize at 0.75, double, power-of-two sizing"
- **Deletion policy:** tombstones? how often rehashed to sweep them?
- **HashDoS posture:** is the hash seeded? what's the worst case if all keys collide?
- **One sentence** naming the single assumption that, if wrong, breaks this table's performance.

If you can fill all six honestly, you understand this rung. The last line is the real test — it forces you to name the load-bearing assumption (usually "keys are uniformly distributed" or "keys are trusted").

## Pitfalls

- **Blanking a deleted slot to empty.** Breaks the probe chain; later lookups of keys past the hole return "not found." Always tombstone.
- **Letting tombstones pile up.** A logically half-empty table that probes like a full one. Count tombstones in the load factor and rehash to reclaim.
- **Additive resizing.** Growing by "+100 slots" instead of "×2" turns amortized-O(1) insertion into amortized-O(n). Always grow multiplicatively.
- **Running open addressing too full.** Probe length explodes near α = 1. If you see the table above ~0.9 and slowing, it's not "add a few more slots," it's "resize now."
- **Using a fast non-keyed hash on untrusted input.** xxHash/FNV are excellent for internal keys and a HashDoS liability for network-facing keys. Match the hash to the threat.
- **Assuming randomized hashing is a silver bullet.** It defends one specific attack under the assumption the seed stays secret. Don't expose iteration order or leak the seed.
- **Quadratic probing on a badly sized table.** With the wrong table size the quadratic sequence can fail to visit free slots and loop forever on insert. Follow the sizing rule your scheme requires (often power-of-two with a specific probe formula, or prime sizes).

## Terms used

- **Open addressing:** collision resolution that stores all entries directly in the array, probing for the next slot rather than chaining off-array.
- **Probe sequence:** the deterministic order of slots a key tries when its home slot is taken.
- **Linear / quadratic probing, double hashing:** the three classic probe recipes — consecutive slots, square-spaced offsets, and second-hash step sizes respectively.
- **Primary / secondary clustering:** contiguous runs of occupied slots (linear); keys sharing a start slot following identical jumps (quadratic).
- **Robin Hood hashing:** an insertion policy that swaps to equalize probe distances, shrinking the worst case.
- **Tombstone:** a "deleted, keep probing" marker that preserves probe-chain integrity.
- **Load factor (α):** entries divided by slots; the table's fullness and primary performance predictor.
- **Rehash / resize:** allocating a larger array and re-inserting all live entries because slot addresses depend on array size.
- **Amortized O(1):** an individual operation may be costly, but the average over a long run is constant.
- **HashDoS (hash flooding):** a denial-of-service attack sending keys crafted to all collide, forcing worst-case behavior.
- **Seed / keyed hash / SipHash:** a per-process secret mixed into hashing; SipHash is the keyed pseudorandom function that makes crafted collisions infeasible.

## Going deeper

- **Knuth, *TAOCP* Volume 3, §6.4** — the original rigorous treatment of open addressing, linear probing, and the load-factor probe-length analysis. This is the canon for the algorithmic half of this lesson.
- **Aumasson & Bernstein, "SipHash: a fast short-input PRF"** — the paper behind the HashDoS defense every modern language now ships.
- The 2011 "Efficient Denial of Service Attacks on Web Application Platforms" disclosure (Klink & Wälde) — the public demonstration that forced the industry to seed its hashes.
- Production reading: the source of a Robin Hood or SwissTable-style map (Rust's `hashbrown`, Google Abseil's `flat_hash_map`) to see probing, resizing, and SIMD-accelerated lookup in real code.

## Check yourself

1. Why can't you delete an entry in an open-addressed table by simply setting its slot to empty, and what do you do instead?
2. A linear-probing table is at load factor 0.95 and lookups have gotten slow. Is the fix to add a handful more slots? Why or why not?
3. Explain, in one sentence each, how HashDoS works and why a seeded SipHash defeats it.
4. Resizing rehashes the entire table in O(n). Why doesn't this make insertion O(n)?
5. You control every key that goes into a particular map (they're internal enum IDs). Should you pay for a seeded keyed hash? Why or why not?

<details><summary>Answers</summary>

1. Blanking a slot to `empty` breaks the probe chain — a later lookup for a key that probed *past* the deleted slot will hit the empty slot and wrongly conclude the key is absent. Instead, write a **tombstone** ("deleted, keep probing"), which lookups skip over and inserts may reuse; sweep tombstones during periodic rehashing.

2. No. Near α = 1 the expected probe length grows explosively (roughly 1/(1−α)² for linear probing), so at 0.95 you're paying dozens of probes per operation. The fix is to **resize** — allocate a larger array and rehash — bringing the load factor back down, not to nudge in a few slots that leave you still near-full.

3. HashDoS: an attacker who knows your (unseeded) hash function crafts many distinct keys that all hash to the same bucket, so inserting n of them collides every time and costs O(n²), pinning the CPU. Seeded SipHash: a per-process secret seed is mixed into every hash, so the attacker can't predict outputs and therefore can't precompute a colliding set — and SipHash is keyed strongly enough that observing outputs doesn't leak the seed.

4. Because of **amortized analysis**: doubling the array means resizes happen after 1, 2, 4, 8... inserts, and the total rehashing work over n inserts sums to about 2n — a constant per insert on average. Any single insert may be O(n), but the average across the table's life is O(1).

5. No. Seeding defends specifically against *attacker-chosen* keys. Internal enum IDs are trusted and can't be crafted by an adversary, so a fast unseeded (non-keyed) hash is both correct and faster. Match the hash to the threat model, not by default.

</details>

## TL;DR

- **Open addressing** stores entries inside one flat array and resolves collisions by **probing** to the next slot — cache-friendly and fast, versus chaining's pointer-chasing.
- Probe recipes: **linear** (fast, clusters), **quadratic** (less clustering), **double hashing** (best spread, extra hash); **Robin Hood** evens out probe distances to shrink the worst case.
- **Deletion needs tombstones** — never blank a slot to empty, or you break the probe chains later lookups depend on.
- **Load factor α** = entries/slots is the health metric; probe length explodes as α → 1, so open-addressed tables resize around 0.7–0.9.
- **Resizing** allocates a bigger array (double, power-of-two) and rehashes everything; multiplicative growth keeps insertion **amortized O(1)**.
- **HashDoS**: attacker-chosen keys that all collide turn O(1) into O(n²) and DoS the server from a few kilobytes of input.
- The defense is a **per-process seeded keyed hash (SipHash)** so collisions can't be precomputed — why modern Python/Rust/Ruby randomize hashing and iteration order.
- Seeding is necessary but not sufficient: it only guards *untrusted* keys and only while the seed stays secret. Match the hash to who controls the input.
