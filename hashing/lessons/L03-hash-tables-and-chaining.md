# Hash Tables and Chaining
> The first hashing superpower: turn a hash into an array index and get expected O(1) lookup — with chaining as the honest answer to inevitable collisions.

**Tier:** 3/10 - The Bucket Brigade | **Lesson handle:** `hash-tables-and-chaining`

## Intuition

A hash table is a coat check. You hand over your coat (the value) with a name attached (the key), and the attendant doesn't wander the racks looking for space — they compute a hook number directly from your name and walk straight to it. When you come back, same computation, same hook, no searching. That direct "name → hook number" jump is the entire magic: the position of a thing is *calculated from the thing itself*, not remembered somewhere else.

Contrast the alternatives you already know. An unsorted array makes you check every slot until you find your key — O(n). A sorted array or balanced tree lets you halve the search space each step — O(log n). A hash table skips the search entirely: `hash(key) % buckets` names the slot in one arithmetic step, and you go there. That's why lookup, insert, and delete are all *expected* O(1).

But rung 1 taught you the pigeonhole principle: with more possible keys than buckets, collisions are mathematically guaranteed. Two coats, one hook. Separate chaining is the simplest honest response: hang both coats on the same hook. Each bucket isn't a single slot — it's the head of a small list, and colliding entries just join the list. Lookup becomes "jump to the right hook, then check the two or three coats hanging there." As long as the coats spread evenly across many hooks (rung 2's uniformity doing its job), each list stays tiny and the O(1) promise holds *in expectation*.

The health metric for all this is the **load factor**: entries divided by buckets. It's the average number of coats per hook. Keep it around 1 and chains average one entry; let it climb to 50 and every operation wades through a 50-item list. Every real hash table implementation is, at its core, a policy for keeping load factor in a healthy band.

## What's actually happening

### The three-step machine

Every operation on a chained hash table is the same three steps:

1. **Hash** the key to a large integer: `h = hash(key)`.
2. **Reduce** it to a bucket index: `i = h % num_buckets` (or a bit-mask when the bucket count is a power of two — same idea, faster).
3. **Walk the chain** at bucket `i`, comparing keys with real equality (`==`), not hash equality, until you find a match or hit the end.

Step 3 is the part newcomers forget exists. The hash gets you to the right *neighborhood*; equality comparison finds the exact *house*. Two different keys can share a bucket (collision), so every lookup must confirm the stored key actually equals the queried key. This is why languages demand that hash and equality agree: **if `a == b` then `hash(a) == hash(b)`**. Break that contract — say, by mutating a key after inserting it, or by overriding equality without overriding the hash — and an entry becomes a ghost: it's physically in the table, but lookups compute a different bucket and never find it.

```mermaid
flowchart TD
    K["key = 'alice'"] --> H["h = hash('alice')<br/>e.g. 98724531"]
    H --> M["i = h % 8 = 3"]
    M --> B3["bucket 3"]
    B3 --> N1{"node.key == 'alice'?"}
    N1 -- no --> N2{"next node.key == 'alice'?"}
    N2 -- yes --> V["return node.value"]
    N2 -- "no, end of chain" --> MISS["key not present"]
```
**The lookup pipeline: hash to a big number, reduce to a bucket index, then walk the chain comparing real keys — the hash finds the neighborhood, equality finds the house.**

### Why expected O(1) — and worst-case O(n)

Suppose the table holds `n` entries in `m` buckets and the hash function distributes keys uniformly (each key equally likely to land in any bucket — the *simple uniform hashing* assumption Knuth analyzes in TAOCP volume 3). Then the expected chain length is exactly the load factor:

```
α = n / m
```

An unsuccessful lookup examines about α nodes on average; a successful one about 1 + α/2. If your resize policy keeps α bounded by a constant (most implementations keep it near or below 1), the expected cost of every operation is a constant. That's the whole theorem, and it's worth internalizing that the O(1) is *conditional*: it depends on (a) a hash function that actually spreads keys and (b) a load factor that's actually kept bounded.

The worst case is the failure of condition (a): every key hashes to the same bucket. Then your "hash table" is a linked list wearing a costume, and every operation is O(n). This can happen two ways:

- **By accident:** a bad hash function (rung 2's filing cabinet instead of a blender). Hash only the first character of strings and every key starting with "user_" piles into one chain.
- **By malice:** an attacker who knows your hash function crafts thousands of keys that all collide, deliberately turning your web server's query-parameter dictionary into an O(n²) insert loop. That attack — HashDoS — and its defenses are rung 4's story; here just register that the worst case isn't merely theoretical.

### Load factor: the table's blood pressure

Load factor α = n/m is the single number that tells you how a chained table is doing:

| Load factor α | What it means | Chain lengths (uniform hashing) |
|---|---|---|
| 0.1 | Wasting memory; mostly empty buckets | Almost every chain is 0 or 1 |
| ~0.75–1.0 | The healthy band most implementations target | Average ~1, occasional 2–3 |
| 3.0 | Degrading; every op walks a few nodes | Average 3, tails longer |
| 50 | Pathological; effectively a bag of linked lists | Everything is a search |

One subtlety worth knowing: even at a healthy α, chains are not all the same length. Uniform random placement produces a distribution (balls into bins), so a table at α = 1 will have some empty buckets and some chains of length 3 or 4. That's normal and fine — the *expected* cost stays constant. What's not fine is the average itself drifting up, which is why implementations watch α and resize when it crosses a threshold. The mechanics of resizing — when, how, and why insert stays amortized O(1) — are rung 4 material; for now, know that a chained table stays fast only because *something* is holding α down.

### What your language actually gives you

When you type `dict` in Python, `HashMap` in Java, `Map`/plain objects in JavaScript, or `unordered_map` in C++, you're getting some variation of this machine. The details differ — some use chaining, some use open addressing (rung 4), some convert long chains into balanced trees to cap the worst case — but the interface contract is universal:

- **Expected O(1)** get/put/delete, with the same conditional fine print as above.
- **A hash/equality contract** you must honor if you use custom key types: equal objects must have equal hashes, and a key's hash must not change while it's in the table. Mutable objects as keys are a loaded gun in every language; several (like Python with lists) refuse to let you pull the trigger by making mutable built-ins unhashable.
- **No ordering promise** by default — iteration order is an implementation detail unless your language explicitly documents one (some modern languages do preserve insertion order; check yours before relying on it).

The deeper point of this rung: the dictionary you've used a thousand times is not a primitive. It's an array, a hash function, and a collision policy in a trench coat — and you're about to build one.

## The workflow (copy this)

When you need to *use* a hash table well, or *build* one from scratch, this is the checklist:

1. **Decide your key type and honor the contract.** Keys must be effectively immutable while stored, with hash and equality defined consistently. If you're tempted to key by a mutable object, key by an immutable identity extracted from it (an ID string, a tuple of its fields) instead. → verify: for any two keys you consider "the same," check that both equality and hash agree.
2. **Pick a bucket count and a reduction.** Start with a small power of two (8 or 16) and reduce with `h % m`. Power-of-two counts allow `h & (m-1)` masking, but they only keep the *low bits* of the hash — fine with a good hash (rung 2), dangerous with a weak one. Prime bucket counts are the traditional defense when you don't trust your hash's low bits.
3. **Structure each bucket as a chain head.** An array of lists (or `None`/null for empty). Each node stores `(key, value, next)`. Store the key, not just its hash — you need it for the equality check.
4. **Implement `put` as find-or-append.** Hash, reduce, walk the chain: if an equal key exists, overwrite its value (dictionaries hold one value per key); otherwise append a new node and increment the count. → verify: inserting the same key twice leaves size at 1 and returns the newer value.
5. **Implement `get` and `delete` as chain walks.** `get` returns the value at the first equal key or signals absence. `delete` unlinks the node (track the previous node as you walk) and decrements the count. → verify: deleting a key in the *middle* of a 3-node chain leaves the other two reachable — the classic off-by-one habitat.
6. **Track load factor.** Expose `size / num_buckets`. For this rung, printing a warning past a threshold is enough; actual resizing is rung 4. → verify: insert 100 keys into 8 buckets and confirm α reports 12.5 and chains have visibly grown.
7. **Test collisions deliberately.** Don't hope for collisions — force them. Use a tiny bucket count (even m = 1) so *everything* chains, and confirm all operations still return correct results, just slower. Correctness under collision is the whole point of chaining. → verify: with m = 1, insert 20 keys, get all 20, delete 5, get the remaining 15.

```mermaid
flowchart TD
    P["put(key, value)"] --> HB["i = hash(key) % m"]
    HB --> W{"walk chain at bucket i:<br/>node with equal key?"}
    W -- "found" --> OV["overwrite node.value<br/>(size unchanged)"]
    W -- "not found" --> AP["append new node<br/>size += 1"]
    AP --> LF{"α = size/m<br/>past threshold?"}
    LF -- yes --> RZ["resize — rung 4's job;<br/>for now: warn"]
    LF -- no --> DONE["done"]
    OV --> DONE
    RZ --> DONE
```
**Insert is find-or-append: overwrite on an equal key, append otherwise, then check the load factor — the fork on "equal key found" is what makes a dictionary hold one value per key.**

## Produce the artifact

Build a chained hash table from scratch, no library dict as the backing store. Python shown; any language works.

```python
class Node:
    __slots__ = ("key", "value", "next")
    def __init__(self, key, value, nxt=None):
        self.key, self.value, self.next = key, value, nxt

class ChainedHashTable:
    def __init__(self, num_buckets=8):
        self.buckets = [None] * num_buckets
        self.size = 0

    def _index(self, key):
        return hash(key) % len(self.buckets)

    def put(self, key, value):
        i = self._index(key)
        node = self.buckets[i]
        while node:                      # find...
            if node.key == key:          # real equality, not hash equality
                node.value = value       # ...or overwrite
                return
            node = node.next
        self.buckets[i] = Node(key, value, self.buckets[i])  # ...or prepend
        self.size += 1

    def get(self, key, default=None):
        node = self.buckets[self._index(key)]
        while node:
            if node.key == key:
                return node.value
            node = node.next
        return default

    def delete(self, key):
        i = self._index(key)
        prev, node = None, self.buckets[i]
        while node:
            if node.key == key:
                if prev: prev.next = node.next
                else:    self.buckets[i] = node.next
                self.size -= 1
                return True
            prev, node = node, node.next
        return False

    @property
    def load_factor(self):
        return self.size / len(self.buckets)

    def chain_lengths(self):
        out = []
        for head in self.buckets:
            n, node = 0, head
            while node:
                n, node = n + 1, node.next
            out.append(n)
        return out
```

Then run the three experiments that turn this from code into understanding:

1. **The happy path.** Insert ~6 keys into 8 buckets (α ≈ 0.75). Print `chain_lengths()` — mostly 0s and 1s, maybe one 2. This is the table your language hands you every day.
2. **The overload.** Insert 200 keys into the same 8 buckets. Print α (25.0) and the chain lengths (~25 each). Time 10,000 `get` calls here versus in a fresh table with 256 buckets holding the same keys. Watch O(1) visibly decay into O(α) — no benchmark citation needed, your own machine will show you.
3. **The adversary preview.** Subclass or wrap keys so every key hashes to the same value (e.g., a key class whose `__hash__` returns 7) while equality still distinguishes them. Insert a few hundred. Every operation now walks one giant chain — a working table reduced to a linked list *without a single incorrect answer*. Correct, and useless. Sit with that: it's the exact shape of the HashDoS attack you'll meet next rung.

Done when: all three experiments run, deleting a middle-of-chain node works, and re-inserting an existing key updates in place without growing `size`.

## Pitfalls

- **Comparing hashes instead of keys.** `hash(a) == hash(b)` does not mean `a == b` — collisions exist by pigeonhole. Skipping the equality check in the chain walk silently returns wrong values on collision, the kind of bug that survives every small test and detonates in production.
- **Mutating a key while it's in the table.** The entry was filed under its old hash's bucket; lookups now compute a new bucket and miss. The data isn't gone — it's unreachable, which is worse, because size and iteration still show it.
- **Breaking the hash/equality contract on custom types.** Overriding equality without overriding hash (or vice versa) means two "equal" keys land in different buckets and your table holds duplicates. Every language with custom key types has this trap; every language's docs beg you not to fall in.
- **Assuming O(1) is unconditional.** It's *expected* O(1) under uniform hashing with bounded load factor. Feed a chained table a degenerate hash or let α grow without bound and you're running linear searches with extra steps.
- **Forgetting the overwrite case in `put`.** A dictionary maps each key to one value. If insert always appends, duplicate keys accumulate in the chain, `get` returns whichever the walk finds first, and `delete` removes one ghost at a time.
- **Reading order out of iteration.** Bucket order is hash order, which is effectively arbitrary and can differ across runs (some languages deliberately randomize hashing per process — rung 4 explains why). If you need order, use a structure that promises it.

> **Common misconception:** "Collisions mean my hash function is bad or my table is broken." No — collisions are guaranteed by the pigeonhole principle the moment keys outnumber buckets, and a healthy table at load factor 1 has plenty of them. Chaining exists *because* collisions are normal. The failure mode isn't the existence of collisions; it's their concentration — everything piling into a few buckets while the rest sit empty. Judge a table by its load factor and chain-length distribution, not by whether two keys ever shared a bucket.

## Terms used

- **Bucket** — one slot of the table's backing array; under chaining, the head of a (possibly empty) linked list of entries.
- **Separate chaining** — collision policy where all entries hashing to the same bucket are stored in a per-bucket list.
- **Chain** — the linked list of entries within one bucket.
- **Collision** — two distinct keys mapping to the same bucket index.
- **Load factor (α)** — entries ÷ buckets; the average chain length and the table's primary health metric.
- **Expected O(1)** — constant average-case cost under the assumption of uniform hashing and bounded load factor; distinct from the O(n) worst case.
- **Simple uniform hashing** — the analytical assumption that each key is equally likely to land in any bucket, independently.
- **Hash/equality contract** — the rule that equal keys must have equal hashes, and a stored key's hash must not change.
- **Reduction** — mapping the full hash value to a bucket index, via modulo or bit-masking.
- **Tombstone-free deletion** — a chaining perk: deleting means unlinking a node, with none of the deletion bookkeeping open addressing needs (rung 4).

## Going deeper

- **Knuth, *TAOCP* Volume 3, §6.4 (Hashing)** — the canonical analysis of chaining and its expected costs; the source of the load-factor math this lesson hand-waves.
- **CLRS (*Introduction to Algorithms*), the hash tables chapter** — the standard modern textbook treatment of chaining, simple uniform hashing, and the expected-time proofs.
- **Your language's map implementation notes** — reading how your actual runtime handles collisions (chaining, probing, or chains that convert to trees past a length threshold) grounds this rung in the tool you use daily. Java's HashMap documentation and the CPython dict source are both readable and instructive.
- **Rung 4 next door** — open addressing (the other collision policy), resizing mechanics, and HashDoS pick up exactly where this lesson's warnings left off.
- **Balls-into-bins analysis** — the probabilistic model behind chain-length distributions; search "balls into bins maximum load" when you want to know how long the longest chain gets at a given α.

## Check yourself

1. A lookup hashes the key, jumps to a bucket, and finds three nodes there. Why can't it just return the first node's value — what step is mandatory and why?
2. Define load factor and explain why "expected O(1)" is conditional on it. What are the two distinct ways a chained table degrades to O(n)?
3. You insert an object as a key, then mutate one of its fields, then `get` it. It's "not found," yet the table's size is unchanged. Explain exactly what happened mechanically.
4. Your `put` implementation always appends a new node. What invariant of a dictionary does this break, and what visible symptoms follow?
5. At load factor 1 with a good hash, are all chains length 1? What does the distribution actually look like, and why is that not a problem?

<details><summary>Answers</summary>

1. Different keys can hash to the same bucket (pigeonhole), so bucket membership only proves "same neighborhood." The lookup must walk the chain comparing each stored key to the queried key with real equality; returning the first node blindly would return another key's value whenever a collision exists.
2. Load factor α = entries ÷ buckets = expected chain length under uniform hashing. Operations cost O(1 + α), so constant time requires α bounded by a constant. Degradation path one: α grows without bound (too many entries, no resizing) — every chain is long. Path two: the hash concentrates keys (bad hash by accident, or adversarial keys by design) so a few chains hold everything regardless of α.
3. The entry was placed in the bucket computed from the key's hash *at insert time*. Mutating the field changed the key's hash, so `get` now computes a different bucket index and walks the wrong (or an empty) chain. The node still exists in the original bucket — reachable by iteration, invisible to lookup — which is why size is unchanged.
4. It breaks the one-value-per-key invariant. Symptoms: `size` inflates with duplicates; `get` returns whichever duplicate the chain walk meets first (typically the most or least recent depending on prepend/append), so updates appear to work or not depending on insertion order; `delete` removes one duplicate per call, so a key can be "deleted" and still found.
5. No. Uniform random placement is a balls-into-bins process: at α = 1, a significant fraction of buckets are empty and some chains reach length 3–4 (the maximum grows slowly with table size). This is fine because expected cost depends on the *average* chain length (α), which is still 1 — the occasional longer chain is absorbed into the expectation.

</details>

## TL;DR

- A hash table computes where a key lives — `hash(key) % buckets` — instead of searching for it; that's the O(1).
- Collisions are pigeonhole-guaranteed; separate chaining answers them by making each bucket a small linked list.
- Every lookup is hash → reduce → **walk the chain with real key equality**; the hash finds the neighborhood, equality finds the house.
- Expected O(1) is conditional: uniform hash + bounded load factor. Worst case is O(n), one giant chain.
- Load factor α = n/m is the average chain length and the table's health metric; implementations resize to keep it bounded (mechanics in rung 4).
- Honor the contract: equal keys have equal hashes, and never mutate a key while it's stored — violators become unreachable ghosts.
- `put` is find-or-append: overwrite an equal key, else add a node — one value per key, always.
- Your language's dict/HashMap/Map is this machine with engineering trim (probing variants, chain-to-tree conversion, per-process hash randomization).
- Chains at healthy α are uneven (balls into bins) — that's normal; concentration, not existence, of collisions is the failure smell.
- Adversarially forced collisions turn the table into a linked list without a single wrong answer — the HashDoS preview rung 4 picks up.
