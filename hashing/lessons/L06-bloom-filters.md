# Bloom Filters
> A bit array plus k hash functions that answers "definitely not here" or "maybe here" in constant space — the first superpower where you trade certainty for memory and win big.

**Tier:** 6/10 - The Maybe Set | **Lesson handle:** `L06-bloom-filters`

## Intuition

Picture a nightclub with a bouncer who has a fuzzy memory. He can't remember faces, but he remembers *impressions* — "guy with a red jacket," "someone tall," "a beard." When a person on the guest list walks in for the first time, he files away a few impressions of them. Later, when someone shows up claiming to be on the list, he checks his impressions. If even one impression doesn't match anyone he's filed — "I have never seen anyone with that jacket" — he can say with total confidence: **you are not on the list**. But if all the impressions match, he can only say: **you might be on the list** — because maybe three different guests each contributed one of those impressions, and this stranger just happens to combine them.

That's a bloom filter. The impressions are bits set by hash functions. The bouncer's fuzzy memory is a bit array. The two possible answers are:

- **"Definitely not in the set."** This answer is *always correct*. No false negatives, ever.
- **"Maybe in the set."** This answer is *usually* correct, but sometimes wrong — a **false positive**. When it matters, someone goes and checks the real list.

Why would you want a data structure that's allowed to be wrong? Because of what it costs. A hash table storing a billion URLs must store the URLs — gigabytes. A bloom filter answering membership questions about those same billion URLs, tolerating a 1% false-positive rate, fits in roughly a gigabyte of *bits* — about 1.2 bytes per element, **no matter how long the URLs are**. The filter never stores the elements at all. It stores only the impressions.

This rung is where the guide's theme shifts. Rungs 3 and 4 used hashing to find things *exactly*. From here on (this rung and the count-min sketch in rung 7), hashing buys you something stranger: **bounded wrongness in exchange for constant space**. Learning to reason about that trade — when 1% wrong is free money and when it's a lawsuit — is the actual skill.

## What's actually happening

A bloom filter is two ingredients:

1. **A bit array** of m bits, all initialized to 0.
2. **k independent hash functions**, each mapping any input to a position in `[0, m)`.

There are only two operations (note what's missing — no delete, no iterate, no "list the members"):

**Insert(x):** compute `h1(x), h2(x), ..., hk(x)` — k positions — and set each of those bits to 1. That's it. If a bit was already 1 (set by some earlier element), it stays 1. Information about *which* element set it is deliberately thrown away.

**Query(x):** compute the same k positions and check them.
- If **any** bit is 0 → x was **definitely never inserted**. Because if it had been, Insert would have set that exact bit to 1, and bits are never cleared.
- If **all** k bits are 1 → x was **maybe** inserted. Either it really was, or — and this is the false positive — other elements happened to collectively set all k of x's bits.

```mermaid
flowchart TD
    Q[Query x] --> H[Compute h1..hk positions]
    H --> C{All k bits set to 1?}
    C -- "No - at least one bit is 0" --> N[DEFINITELY NOT in set<br/>guaranteed correct, stop here]
    C -- "Yes - all k bits are 1" --> M[MAYBE in set]
    M --> V[Fall through to the real,<br/>expensive source of truth]
    V --> T{Actually there?}
    T -- Yes --> TP[True positive - filter helped route you]
    T -- No --> FP[False positive - you paid the<br/>expensive check for nothing]
```

**A zero bit is a proof of absence; all-ones is only a rumor of presence — the expensive check runs only on rumors.**

### Where the asymmetry comes from

The one-way guarantee falls straight out of the mechanics. Bits only ever go 0 → 1. Insertion of x sets *all* of x's k bits. So after insertion, no query on x can ever find a 0 among them — false negatives are structurally impossible. But nothing prevents *other* elements from setting x's bits as a side effect. As the array fills with 1s, the probability that a never-inserted element finds all k of its bits already set — purely by coincidence — climbs. That coincidence probability *is* the false-positive rate.

Push it to the extreme and you see the failure mode: keep inserting until every bit is 1, and the filter answers "maybe" to *everything*. It never lies about absence; it just stops having anything useful to say. An overfull bloom filter doesn't crash — it silently degrades into a very compact way of saying "yes" to all queries.

### The math you actually need

Three quantities define a filter: **m** (bits), **n** (elements you'll insert), **k** (hash functions). One derived quantity judges it: **p**, the false-positive probability.

The standard analysis (assuming the hashes behave uniformly and independently — which good non-crypto hashes from rung 2 approximate well): after inserting n elements, the probability a given bit is still 0 is about `e^(-kn/m)`. A false positive requires k specific bits all set, giving:

```
p ≈ (1 - e^(-kn/m))^k
```

You don't need to re-derive this; you need its three consequences:

**1. There's an optimal k, and it's not "more is better."** Each extra hash function gives a query more chances to find a 0 (good) but also sets more bits per insert, filling the array faster (bad). The sweet spot:

```
k_optimal = (m/n) · ln 2
```

At optimal k, roughly half the bits end up set — the filter is at maximum entropy, which is a satisfying way to remember it: a well-tuned bloom filter looks like random noise, about 50% ones.

**2. Bits-per-element is the honest price tag.** At optimal k, the space required is:

```
m/n ≈ 1.44 · log2(1/p)   bits per element
```

Memorize two anchor points instead of the formula:
- **1% false positives ≈ 9.6 bits (~1.2 bytes) per element, k ≈ 7.**
- **0.1% false positives ≈ 14.4 bits (~1.8 bytes) per element, k ≈ 10.**

Every factor-of-10 improvement in p costs about 4.8 more bits per element — *linear* cost for *exponential* accuracy gains. That's the miracle. Also notice what the formula does **not** contain: the size of the elements. A bloom filter of 64-byte URLs and a bloom filter of 10 KB documents cost exactly the same, because the elements are hashed, never stored.

**3. n is a commitment, not a suggestion.** The filter is sized for a planned n. Insert 2n elements into it and p doesn't double — it blows up much faster than linearly, because p depends exponentially on the fill ratio. Undersizing a bloom filter is the number-one production mistake with them.

| You want | Bits per element | k (hashes) | Notes |
|---|---|---|---|
| p ≈ 10% | ~4.8 | 3 | Coarse pre-filter; cheap |
| p ≈ 1% | ~9.6 | 7 | The everyday default |
| p ≈ 0.1% | ~14.4 | 10 | When the fallback check is very expensive |
| p ≈ 0.01% | ~19.2 | 13 | Diminishing returns territory |

**The whole design space is one row of this table: pick the false-positive rate you can tolerate, and the memory bill follows mechanically.**

### Which hash functions — and the k-from-2 trick

You need k hashes, but running k full hash computations per operation is wasteful. Standard practice, justified by Kirsch and Mitzenmacher's analysis, is **double hashing**: compute just two independent hashes and derive all k as

```
g_i(x) = h1(x) + i · h2(x)   (mod m),  for i = 0..k-1
```

This preserves the false-positive guarantees to a very good approximation and makes k nearly free. The base hashes should be fast non-cryptographic ones from rung 2 — xxHash, MurmurHash, or similar. You do *not* need SHA-256 here; a bloom filter needs uniformity, not preimage resistance. (One caveat previewed below in Pitfalls: if *attackers* choose your inputs, the rung-4 lesson applies here too — reach for a keyed hash like SipHash.)

### Why you can't delete — and the counting variant

Deletion is structurally forbidden. To delete x you'd clear its k bits — but any of those bits might also belong to *other* elements' fingerprints. Clearing a shared bit creates something far worse than a false positive: a **false negative** on some other element, breaking the one guarantee the structure exists to provide. The filter can't tell which bits are shared, because it deliberately forgot.

The fix is the **counting bloom filter**: replace each bit with a small counter (4 bits each is the classic choice). Insert increments k counters; delete decrements them; query checks that all k are nonzero. Now deletion is safe as long as counters never overflow or underflow — a deleted-but-never-inserted element *can* corrupt it, so you must only delete what you know you inserted. The price is 4× the memory. That price is why, in practice, many systems skip deletion support entirely and instead **rebuild the filter periodically** from the source of truth, or age filters in generations (keep filters for "this hour" and "last hour," rotate). If your elements have a natural lifecycle, rotation is usually simpler and cheaper than counting.

A newer relative worth knowing by name: the **cuckoo filter**, which stores small fingerprints in a cuckoo-hashing table and supports deletion natively with space competitive with (often better than) bloom filters at low false-positive rates. If you find yourself genuinely needing deletes, evaluate cuckoo filters before paying the counting-filter tax.

### Where they earn their keep in real systems

The deployment pattern is always the same shape: **a cheap in-memory "definitely not" gate in front of an expensive lookup.** The filter's false positives cost you an occasional wasted expensive lookup; its true negatives save you the expensive lookup almost every time the answer is "no." Bloom filters pay off exactly when **misses are common and the miss path is expensive.**

- **LSM-tree storage engines (LevelDB, RocksDB, Cassandra, HBase).** Data lives in many immutable sorted files (SSTables) on disk; a key might be in any of them. Each SSTable carries a bloom filter of its keys, held in memory. A point read consults the filters first and only touches disk for files that say "maybe." For a key that doesn't exist at all — an extremely common case — the read can skip *every* file without a single disk seek. This is the canonical bloom filter deployment; if you remember one, remember this one.
- **Web caches and CDNs.** A classic problem: most URLs are requested exactly once ("one-hit wonders"), so caching everything on first sight wastes cache space on objects never seen again. Fix: track requested URLs in a bloom filter and only cache an object the *second* time it's seen. Also, cache peers can exchange compact filter summaries of their contents instead of full key lists.
- **Malware / malicious-URL checking.** A browser can hold a compact local filter of known-bad URL prefixes. Most URLs are clean and get a local, private, instant "definitely not on the blocklist." Only "maybe" hits trigger a query to the full server-side list. (Chrome's Safe Browsing used exactly this architecture in its early versions before moving to other compact structures — the pattern outlived the specific implementation.)
- **Databases avoiding pointless work.** Distributed joins ship a bloom filter of one side's join keys to the other side, which drops non-matching rows before sending them over the network. Same trick, different expensive operation being gated.
- **"Have I seen this before?" at scale.** Crawlers deduplicating URLs, recommendation systems suppressing already-shown items, event pipelines dropping duplicate IDs — anywhere the set is huge, the question is membership, and a rare false positive merely means one skipped item.

```mermaid
sequenceDiagram
    participant C as Read for key K
    participant B as Bloom filter (RAM, per file)
    participant D as SSTable on disk

    Note over C,D: Case 1 - key absent (the common case)
    C->>B: contains(K)?
    B-->>C: definitely not
    Note over C: 0 disk reads - filter paid for itself

    Note over C,D: Case 2 - key present
    C->>B: contains(K)?
    B-->>C: maybe
    C->>D: seek + read
    D-->>C: value found (true positive)

    Note over C,D: Case 3 - false positive (~1%)
    C->>B: contains(K)?
    B-->>C: maybe
    C->>D: seek + read
    D-->>C: not found - wasted one read
```

**The filter converts the dominant case — absent key — from a disk seek into a few RAM bit-checks, and the rare false positive costs only one wasted seek.**

> **Common misconception:** "A bloom filter is a compressed hash table — a smaller way to store my set." No. A bloom filter stores *nothing*. You cannot retrieve elements, enumerate members, or resize it by rehashing (there's nothing to rehash — the elements are gone). It answers exactly one question — "might x be a member?" — and can't even answer that with certainty in the positive direction. If you need values, enumeration, or exact membership, you need an actual table. The filter is a *gate in front of* your set, never a replacement for it.

## The workflow (copy this)

When you suspect a bloom filter fits, run this checklist in order:

1. **Confirm the question is pure membership.** You need "is x possibly in S?" — not x's value, not the members of S, not a count. If you need counts, that's rung 7 (count-min sketch); if you need cardinality, that's HyperLogLog; if you need values, that's a real table.
2. **Confirm the error polarity is acceptable.** A bloom filter's errors are *only* false positives. Ask: "what happens when the filter says maybe and the truth is no?" If the answer is "we do one wasted expensive check," you're fine. If the answer is "we irreversibly drop / block / delete something," stop — you'd need false-positive consequences to be recoverable. And never place a filter where a false *negative* interpretation could creep in through deletion or mutation.
3. **Confirm the economics.** The filter wins when: (a) the negative case is common, (b) the fallback check is much more expensive than a few memory probes, and (c) the set is too big to just keep in an in-memory exact structure. If the whole set fits comfortably in a hash set in RAM, use the hash set — exactness is free.
4. **Fix p from the fallback cost.** Wasted fallback checks happen at rate p on negative queries. If a wasted check is a disk seek, p = 1% is usually great. If it's a cross-datacenter RPC, maybe you want 0.1%. Work backward from cost, not forward from "1% sounds nice."
5. **Fix n honestly, with headroom.** n is the *maximum* elements you'll insert before the filter is rebuilt or retired. Add growth headroom (say, size for 1.5–2× today's n). Decide *now* what happens at capacity: rebuild bigger, rotate generations, or use a scalable-bloom-filter scheme that chains progressively larger filters.
6. **Derive m and k mechanically.** `m = -n·ln(p)/(ln 2)²`, `k = (m/n)·ln 2`, round k to the nearest integer. Or just use the anchor points: 1% → 9.6 bits/element, k=7. Every serious library does this arithmetic for you from (n, p).
7. **Pick the hash setup.** A fast non-crypto hash (xxHash/Murmur), the k-from-2 double hashing trick. If untrusted parties choose inputs and can observe your behavior, use SipHash with a secret key — rung 4's HashDoS logic applies to filters too.
8. **Decide the deletion story before shipping.** Options in order of preference: (a) never delete — rebuild or rotate on a schedule; (b) generational rotation for time-windowed data; (c) cuckoo filter if genuine deletes are required; (d) counting bloom filter if you must stay bloom-shaped. "We'll just clear the bits" is not an option — say why in the design doc so nobody adds it later.
9. **Instrument the observed false-positive rate.** You can measure it directly: count queries where the filter said "maybe" but the fallback said "no," divided by all fallback-confirmed negatives. If observed p drifts above design p, your n estimate was wrong or someone forgot the rebuild job. This one metric catches nearly every bloom filter production failure.

## Produce the artifact

Build a working bloom filter and *watch the math come true*. No libraries for the filter itself — the whole point is that it's ~40 lines.

**Step 1 — implement it.** In Python (or your language of choice): a `Bloom` class taking `(n, p)`, computing `m` and `k` with the formulas from the workflow, backed by a `bytearray` (bit-addressed). Use two hashes derived from something convenient — e.g., `xxhash` or two different seeds of a built-in — and the `h1 + i*h2` trick for the k positions. Methods: `add(item)`, `might_contain(item)`, and a `fill_ratio()` helper that reports the fraction of set bits.

**Step 2 — verify the guarantee.** Insert 100,000 random strings sized for p = 1%. Query all 100,000 back: assert **every single one** returns "maybe" (zero false negatives — this must be exact, not approximate). Then query 100,000 *different* random strings and count the "maybe" answers. You should observe a false-positive rate close to 1% — typically within measurement noise of it. Also check `fill_ratio()`: it should sit near 0.5, the maximum-entropy signature of a correctly tuned filter.

**Step 3 — break it on purpose.** Now insert 200,000, then 400,000 elements into the *same* filter sized for 100,000, re-measuring the false-positive rate at each stage. Watch p rocket past 1% into tens of percent. Plot or tabulate fill ratio vs observed p. This is the lesson's payload made visceral: **a bloom filter fails silently and nonlinearly when overfilled**, which is why step 5 of the workflow exists.

**Step 4 — write the one-pager.** Close with a short design note (this is the interview-ready artifact): for a system you actually know — say, a crawler deduplicating a billion URLs — state the chosen (n, p, m, k), the memory bill in MB, what a false positive costs there, and the rebuild/rotation plan. If you can produce that paragraph fluently, you own this rung.

## Pitfalls

- **Undersizing n, the silent killer.** The filter doesn't error at capacity; it just gets steadily more wrong. Six months later "the cache is slow" and nobody suspects the filter answering "maybe" to 40% of absent keys. Defense: size with headroom, monitor fill ratio (alarm above ~55–60% of bits set) and observed false-positive rate.
- **Interpreting "maybe" as "yes."** Code paths that treat a filter hit as confirmed membership — skipping the authoritative check — convert a 1% approximation into 1% *wrong behavior*. The filter's positive answer is a routing hint, never a fact.
- **Deleting by clearing bits.** Covered above, worth repeating as the classic bug: clearing shared bits manufactures false negatives, destroying the only hard guarantee. If you inherit code that does this, it's broken even if tests pass.
- **Using one filter forever for unbounded streams.** Streams don't have an n. A single filter over an endless stream is guaranteed to saturate. Use rotating generations or a scalable-filter scheme with an explicit story for what "seen before" means across generations.
- **Cryptographic overkill — or non-crypto underkill.** SHA-256 as your filter hash burns CPU for properties you don't need. But the mirror error is real too: with attacker-chosen inputs, an unkeyed fast hash lets an adversary craft inputs that either all collide into a saturated region (inflating false positives) or deliberately trigger your expensive fallback path — a small-scale HashDoS. Trusted inputs → xxHash-class; untrusted inputs → SipHash with a secret key.
- **Assuming independence you don't have.** The math assumes k independent uniform hashes. Deriving all k from two *correlated* values, or using a weak hash with poor avalanche (rung 2), quietly worsens p beyond what the formula promises. Measure observed p; don't trust the formula alone.
- **Reaching for a bloom filter when a hash set fits in RAM.** A few million short keys is tens of MB exact. The filter's complexity — tuning, monitoring, no deletion — is only worth paying when exactness genuinely doesn't fit or the filter must be shipped somewhere small (to a browser, to another datacenter, into a block header).

## Terms used

- **Bloom filter** — probabilistic set-membership structure: m-bit array + k hash functions; answers "definitely not" or "maybe."
- **False positive** — filter says "maybe" for an element never inserted; occurs with tunable probability p.
- **False negative** — filter says "no" for an inserted element; structurally impossible in a correct bloom filter.
- **Bits per element (m/n)** — the real cost metric; ≈ 1.44·log2(1/p) at optimal tuning.
- **Optimal k** — number of hash functions minimizing p for given m/n: `(m/n)·ln 2`; yields a half-full array.
- **Fill ratio** — fraction of bits set; ~0.5 is healthy at design capacity, higher means degradation.
- **Double hashing (k-from-2)** — deriving k index functions as `h1 + i·h2 mod m` from two base hashes.
- **Counting bloom filter** — counters instead of bits; supports deletion at ~4× memory.
- **Cuckoo filter** — fingerprints in a cuckoo-hash table; deletion support with competitive space.
- **SSTable** — immutable sorted file in LSM-tree storage engines; the canonical thing bloom filters guard.
- **One-hit wonder** — object requested exactly once; CDNs use bloom filters to avoid caching them.
- **Scalable bloom filter** — chained sequence of progressively larger filters, for unknown n.

## Going deeper

- Burton Bloom's original 1970 paper, "Space/Time Trade-offs in Hash Coding with Allowable Errors" — short, readable, and the false-positive trade is framed exactly as engineers still frame it.
- Broder and Mitzenmacher, "Network Applications of Bloom Filters: A Survey" — the classic tour of deployment patterns; most real-world uses you'll meet are in it.
- Kirsch and Mitzenmacher, "Less Hashing, Same Performance" — the paper behind the k-from-2 double hashing trick.
- Fan et al., "Cuckoo Filter: Practically Better Than Bloom" — the modern deletion-capable alternative; read after you've built the plain version.
- The RocksDB wiki's bloom filter pages — a production engine's actual tuning knobs (bits per key, whole-key vs prefix filters) mapped onto the theory from this lesson.
- Rung 7 next: the count-min sketch takes this rung's exact trade — bounded one-sided error for constant space — and applies it to *frequencies* instead of membership. The sketching mindset generalizes.

## Check yourself

1. A bloom filter returns "maybe" for a key. Your colleague wants to skip the database lookup "since the filter already checked." What exactly is wrong, and what is the *only* filter answer that lets you skip work?
2. Why can't you delete from a standard bloom filter by clearing the element's k bits? Name the guarantee that breaks and two structures/strategies that restore deletion safely.
3. You sized a filter for 1M elements at 1% false positives, but the service grew and it now holds 3M. What happens to (a) false negatives, (b) false positives, and (c) the fill ratio? How would monitoring have caught this?
4. Roughly how much memory does a 1%-false-positive filter need for 100 million 2 KB documents, and why doesn't the 2 KB figure appear anywhere in your calculation?
5. In an LSM engine like RocksDB, why do bloom filters help point reads for *absent* keys far more than reads for *present* keys?

<details><summary>Answers</summary>

1. "Maybe" means either the key was inserted *or* other keys coincidentally set all its bits — at design tuning, about 1 in 100 "maybe"s for absent keys are lies. Skipping the lookup converts that into wrong behavior. Only **"definitely not"** (some bit is 0) is a guarantee, and it licenses skipping the expensive check.
2. Any of the element's k bits may be shared with other elements' fingerprints; clearing a shared bit makes queries for those *other* elements find a 0 — a false negative, breaking the structure's one hard guarantee (no false negatives). Safe alternatives: a counting bloom filter (increment/decrement small counters, ~4× memory), a cuckoo filter (native deletes via stored fingerprints), or sidestepping deletion entirely with generational rotation/rebuilds.
3. (a) False negatives: still zero — that guarantee survives overfilling. (b) False positives: blow up far worse than 3× — p grows superlinearly with fill, so it can go from 1% into the tens of percent. (c) Fill ratio climbs well past the healthy ~50% toward saturation. Monitoring either fill ratio (alarm above ~55–60%) or the measured rate of "maybe → fallback says no" would have flagged it long before users felt it.
4. About 9.6 bits per element × 100M ≈ 960 Mbits ≈ 120 MB. Document size never enters because the filter stores hash-derived bit positions, not content — cost depends only on element *count* and the target false-positive rate.
5. For an absent key, a filter "definitely not" lets the read skip a file with zero disk I/O — and absent keys would otherwise pay seeks across many SSTables for nothing. For a present key, the disk read must happen anyway; the filter only trims reads of the *other* files. The filter's value concentrates where the expensive path would have been pure waste.

</details>

## TL;DR

- A bloom filter = m-bit array + k hashes; insert sets k bits, query checks them. It stores impressions, never elements.
- Two answers only: **"definitely not"** (always true — the load-bearing guarantee) and **"maybe"** (verify against the source of truth).
- Errors are one-sided: false positives at tunable rate p; false negatives structurally impossible — unless someone "deletes" by clearing bits.
- Price list: 1% FP ≈ 9.6 bits/element with k=7; 0.1% ≈ 14.4 bits with k=10. Element size is irrelevant; only count and p matter.
- Optimal tuning leaves the array ~half full; k comes from `(m/n)·ln 2`, and two real hashes fake all k via `h1 + i·h2`.
- n is a commitment: overfill the filter and p degrades silently and nonlinearly. Size with headroom; monitor fill ratio and observed p.
- Deletion: rotate/rebuild by preference, cuckoo filter if you truly need deletes, counting filter as the bloom-shaped fallback.
- Deploy it as a cheap "definitely not" gate before an expensive lookup where misses are common — SSTable reads, CDN one-hit wonders, blocklist checks, join pruning.
- Trusted inputs → fast non-crypto hash; attacker-chosen inputs → keyed SipHash (rung 4's lesson applies here too).
- This is the sketching mindset's debut: bounded, one-sided error bought with constant space — rung 7 applies it to counting.
