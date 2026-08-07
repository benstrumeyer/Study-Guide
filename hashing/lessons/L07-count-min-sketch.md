# Count-Min Sketch
> Count how often everything occurs in an unbounded stream using a fixed grid of counters — answers are never undercounts, and the error is a knob you set at construction time.

**Tier:** 7/10 - The Frequency Sketch | **Lesson handle:** `count-min-sketch`

## Intuition

Rung 6 gave you a bouncer with fuzzy memory: the bloom filter answers *"have I seen this?"* in constant space by accepting a controlled rate of false positives. This rung upgrades the question. You no longer want a yes/no — you want a number: *"how many times have I seen this?"*

Picture the naive answer first. You're a load balancer watching requests fly past, and you want per-IP request counts so you can spot abusers. The obvious tool is the hash table from rungs 3 and 4: `counts[ip] += 1`. It works beautifully — until the stream contains tens of millions of distinct IPs, each one costing you a key, a counter, and bucket overhead. The hash table's memory grows with the number of *distinct things you've seen*, and on an adversarial internet-facing stream, that's a number the attacker controls. Exact counting of an unbounded stream needs unbounded memory. Full stop — no algorithm dodges that, because to be exact you must be able to distinguish every possible history of the stream.

The count-min sketch (CMS) is what you get when you refuse to pay that price and negotiate instead. The deal it offers: give me a fixed grid of counters — kilobytes, chosen up front, never growing — and I will estimate any item's count with two guarantees. First, **I will never undercount**. My answer is always ≥ the truth. Second, **my overcount is bounded**: with probability you choose, the error is at most a fraction (also chosen by you) of the total stream size.

Here's the trick, and it's pure rung-2 material. One counter shared by many items via `hash(item) % width` would obviously overcount — every item colliding into that counter pollutes it. So don't use one row of counters; use several, each indexed by a *different, independent* hash function. Every item increments one counter per row. When you ask for an item's count, you read its counter in every row and take the **minimum**. Each row overestimates (its counter includes collision noise), but for the minimum to be badly wrong, the item would have to be unlucky in *every single row simultaneously* — colliding with heavy items under several independent hashes at once. Independence makes that probability multiply toward zero.

The rung's handle says it exactly: a sketch is a caricature of your data. The stroke count is wrong, the proportions of small features are off, but the shape — who's big, who's small, where the mass is — is unmistakably right, and it fits on a napkin.

## What's actually happening

### The structure

A count-min sketch is a `d × w` grid of non-negative integer counters, all starting at zero, plus `d` pairwise-independent hash functions `h₁ … h_d`, each mapping items into `[0, w)`. Two operations:

**Update(x, c)** — item `x` arrived `c` more times (usually c = 1):

```
for i in 1..d:
    grid[i][h_i(x)] += c
```

**Estimate(x)** — how many times has `x` arrived?

```
return min over i in 1..d of grid[i][h_i(x)]
```

That's the whole data structure. No keys are stored anywhere — the sketch never knows *what* it has counted, only how much weight landed where. This is why it's constant-size: memory is `d × w` counters regardless of whether the stream contains ten distinct items or ten billion.

```mermaid
graph TD
    X["item x = '203.0.113.7'"] --> H1["h1(x) = 4"]
    X --> H2["h2(x) = 1"]
    X --> H3["h3(x) = 6"]
    subgraph Row3 ["row 3 (hash h3)"]
        R3["[ 2 | 9 | 0 | 3 | 1 | 5 | 7 | 2 ]"]
    end
    subgraph Row2 ["row 2 (hash h2)"]
        R2["[ 1 | 6 | 4 | 0 | 8 | 2 | 3 | 1 ]"]
    end
    subgraph Row1 ["row 1 (hash h1)"]
        R1["[ 5 | 2 | 0 | 1 | 8 | 3 | 2 | 4 ]"]
    end
    H1 -->|"read/increment index 4 → 8"| R1
    H2 -->|"read/increment index 1 → 6"| R2
    H3 -->|"read/increment index 6 → 7"| R3
    R1 --> MIN["estimate = min(8, 6, 7) = 6"]
    R2 --> MIN
    R3 --> MIN
```

**Each row hashes the item independently; every row's counter is an overestimate, so the minimum across rows is the least-polluted answer.**

### Why the answer is never too small

Every arrival of `x` increments `grid[i][h_i(x)]` in every row — nothing ever decrements it (assuming updates are non-negative, which is the standard setting). So each of the `d` counters you read holds *at least* the true count of `x`, plus whatever other items happened to hash into the same cell. Overestimate in every row ⇒ the minimum is also an overestimate or exact. One-sided error is a *structural* property, not a probabilistic one. The probability only enters when you ask *how big* the overestimate is.

Contrast this with the bloom filter's guarantee shape: bloom says "no" with certainty and "yes" with doubt; CMS says "at least this much" with certainty and "not much more than this" with high probability. Both are one-sided, and one-sidedness is what makes them composable into real systems — you always know which direction to distrust.

### The error bound, and what width and depth each buy

Let `N` be the total count of everything in the stream so far (the sum of all updates, not the number of distinct items). The classic analysis by Cormode and Muthukrishnan, who introduced the count-min sketch in the early 2000s, gives this guarantee: pick an error fraction `ε` and a failure probability `δ`, set

- **width** `w = ⌈e / ε⌉` (e ≈ 2.718), and
- **depth** `d = ⌈ln(1 / δ)⌉`,

and then for any item `x`:

> estimate(x) ≤ true_count(x) + ε·N, with probability at least 1 − δ.

Unpack what each dimension is doing, because they are *not* interchangeable:

- **Width fights the size of the error.** Within one row, the expected collision noise landing on `x`'s counter is roughly `N / w` — the rest of the stream's mass spread across `w` cells. Double the width, halve the expected noise. Width is the *accuracy* knob.
- **Depth fights the probability of bad luck.** Each row gives an independent chance for `x`'s cell to be relatively clean. Markov's inequality bounds the chance one row's noise exceeds `ε·N` at `1/e`; with `d` independent rows the chance *all* of them exceed it is `(1/e)^d = δ`. Depth is the *confidence* knob. Note how cheap confidence is: each extra row multiplies your failure probability by ~1/e, so `d = 5` already gives δ under 1%. This is the same "independent trials multiply" magic that made the bloom filter's k hash functions work.

Notice what's *not* in the bound: the number of distinct items. Only `N`, the total mass. This cuts both ways. It means the sketch doesn't care how wild the key space is — but it also means the error is relative to the *whole stream*, so an item that is a tiny fraction of the stream can have an estimate dominated by noise. CMS is precise about elephants and blurry about mice. That is exactly the caricature property, and it's why the canonical CMS application is finding **heavy hitters** — the items whose counts are a meaningful fraction of `N` — where the ε·N error term is small relative to the answer.

### Where the hash rungs pay off

Everything from rungs 1–4 is load-bearing here:

- The rows need hashes that are *uniform* (rung 2), or one hot cell ruins a row's math.
- The rows need to be *independent* of each other — using one hash function with different seeds of a well-mixed non-cryptographic hash (xxHash-style, or the cheap pairwise-independent `(a·x + b) mod p` family the original analysis assumes) is standard practice. If two rows are correlated, an item unlucky in one is unlucky in both, and the minimum stops helping.
- And the HashDoS lesson (rung 4) applies verbatim: if an adversary knows your hash functions, they can craft items that all pile onto a victim item's cells in every row, inflating its estimate at will. A CMS exposed to attacker-chosen keys — rate limiting is exactly that — should use seeded/keyed hashing with per-process random seeds, same defense, same reasoning.

### The sketching mindset, and the third sibling

Step back and see the pattern that unifies rungs 6 and 7:

| | Bloom filter | Count-min sketch | HyperLogLog |
|---|---|---|---|
| Question answered | "Is x in the set?" | "How many times did x occur?" | "How many *distinct* items so far?" |
| State | bit array + k hashes | d×w counter grid + d hashes | array of "max leading-zeros seen" registers |
| Error direction | false positives only (never false negatives) | overestimates only (never under) | two-sided, small relative error |
| Memory | fixed at construction | fixed at construction | fixed at construction (kilobytes for billions of distinct items) |
| Can enumerate contents? | no | no | no |
| Mergeable across machines? | yes — OR the bit arrays | yes — add the grids cell-wise | yes — take per-register max |

**Three different questions, one deal: constant memory, single pass, bounded and direction-known error — and all three merge trivially, which is why they thrive in distributed systems.**

HyperLogLog deserves its one paragraph because it completes the family: it estimates *cardinality* (distinct count), a question neither sibling answers. Its trick is different — hash each item and track the maximum number of leading zero bits ever observed per register; seeing a hash with many leading zeros is evidence you've seen many distinct values, roughly the way "someone in this room flipped 20 heads in a row" is evidence the room holds a lot of coin-flippers — but the *contract* is the same sketching contract. Its standard error shrinks with the square root of the number of registers, so a few kilobytes estimates billions of distinct elements within a couple of percent. Redis exposes it directly (the `PFADD`/`PFCOUNT` commands), and analytics databases use it for approximate `COUNT(DISTINCT …)`.

The mergeability row of that table is worth dwelling on. Two count-min sketches with the same dimensions and the same hash functions, built on two different machines from two halves of a stream, can be combined by adding them cell by cell — and the result is *exactly* the sketch you'd have built from the whole stream. No coordination during ingestion, cheap aggregation after. Exact hash tables merge too, but at a cost proportional to their (unbounded) size; sketches merge at a cost proportional to their (fixed) size.

> **Common misconception:** "The count-min sketch stores approximate counts for the items in it, so I can iterate it to get my top-k." No. The sketch stores *no items at all* — only anonymous counters. You can ask it about an item you name, but you cannot ask it what it has seen. Top-k over a stream therefore needs a second structure: as each item arrives, update the sketch, query it, and maintain a small heap (or similar) of the k items with the highest *estimated* counts. The sketch supplies the counts; the heap remembers the names. Forgetting this leads people to design systems around an enumeration operation that does not exist.

### Variants you should recognize

Two refinements come up in practice, both worth knowing by name:

- **Conservative update.** On an increment, instead of bumping all `d` counters, bump *only* the counters that currently equal the row-minimum (raise them to `min + c`). Every counter still stays ≥ the truth, so the never-undercount guarantee survives, but the grid absorbs far less collision pollution and overestimates shrink noticeably in practice. The cost: updates now require reading before writing, and you lose the ability to handle some update patterns (it assumes point queries of this simple form).
- **Count sketch** (the older cousin, distinct name, distinct math). Each cell can be incremented *or decremented* according to a second sign hash, and you read the *median* across rows instead of the minimum. Errors become two-sided but scale with the stream's L2 norm rather than N, which is much tighter on skewed data. If you ever see "median, not min" in a sketch, it's this one.

Real deployments to anchor the concept: network monitoring gear tracking per-flow byte counts across millions of flows; rate limiters and abuse detection keeping per-key counts where the key space is attacker-controlled; databases and stream processors estimating frequencies for query planning; and cache admission policies — the TinyLFU admission scheme used by the popular Caffeine cache library for Java keeps an approximate frequency sketch of recent accesses to decide whether a new entry is likely to out-earn the entry it would evict.

## The workflow (copy this)

When a "count things in a stream" problem lands on your desk:

1. **Ask whether exact is required.** Billing, quotas with legal meaning, anything user-visible as a precise number → exact structure (hash table, database counter), and you must budget for its growth. Detection, ranking, admission, alerting → approximate is almost always fine, because the decision downstream is thresholded anyway. → verify: you can name the downstream decision and state whether a small overcount changes it.
2. **Confirm the error direction is safe.** CMS only overestimates. Overestimates cause false *alarms* (an innocent IP flagged as hot), never false *misses* (a truly hot IP escaping). If your use case punishes false alarms harshly, plan a second-stage exact check for the few items the sketch flags — the sketch as cheap prefilter, exact counting only for candidates, precisely the bloom-filter deployment pattern from rung 6.
3. **Choose ε and δ from the problem, not from folklore.** ε: "an overcount of what fraction of total traffic would change my decision?" δ: "how often can I tolerate an item exceeding that error?" Then `w = ⌈e/ε⌉`, `d = ⌈ln(1/δ)⌉`.
4. **Do the memory arithmetic before writing code.** `d × w × counter_size`. If it's megabytes and that bothers you, revisit ε — width is where the memory goes.
5. **Pick hashes like it's rung 4.** Fast non-cryptographic hashes, independent per row, and **seeded with process-local randomness if the keys can be adversarial**.
6. **If you need top-k, pair the sketch with a heap** of (item, estimated count), updated on every arrival. The heap holds names; the sketch holds counts.
7. **If counts should age out** (last-hour hotness, not all-time), plan for it up front: rotating sketches (keep the current window's sketch and the previous one, swap on the hour) is the simple, honest scheme. A raw CMS never forgets.

```mermaid
flowchart TD
    Q["Stream question"] --> A{"Need exact numbers?"}
    A -->|"yes (billing, quotas, user-visible counts)"| EX["Exact: hash table / DB counters — budget for unbounded growth"]
    A -->|"no — thresholded decision downstream"| B{"Which question?"}
    B -->|"membership: seen before?"| BF["Bloom filter (rung 6)"]
    B -->|"frequency: how many times?"| C{"Overcounts tolerable, possibly with a 2nd-stage exact check?"}
    B -->|"cardinality: how many distinct?"| HLL["HyperLogLog"]
    C -->|"yes"| CMS["Count-min sketch — size with w = e/eps, d = ln(1/delta)"]
    C -->|"data very skewed, two-sided error OK"| CS["Count sketch (median rule)"]
    CMS --> K{"Need the names of the top items?"}
    K -->|"yes"| HEAP["Pair with a small top-k heap"]
    K -->|"no, point queries only"| DONE["Sketch alone"]
```

**Pick the structure by the question asked and the error direction you can afford — exactness is a requirement you must justify, not a default.**

## Produce the artifact

Size and validate a real sketch, end to end. Scenario: an edge rate limiter tracking request counts per client IP over a rolling window that will see on the order of **N = 100 million requests**, with an unbounded, attacker-influenced key space. We flag any IP whose estimated count exceeds 50,000 for a second-stage exact check.

**Step 1 — choose ε.** The threshold is 50,000 out of 100M, i.e. 0.05% of the stream. For the sketch's noise to be small relative to that threshold, pick the error budget an order of magnitude under it: ε = 0.00005 would give ε·N = 5,000 — a worst-case overcount of 10% of the threshold. Acceptable: an innocent IP needs a true count above ~45,000 before noise alone could possibly push it over the line, and such an IP is nearly hot anyway; the second-stage exact check absorbs the rest.

**Step 2 — choose δ.** These are per-query failure odds, and a false alarm costs only one cheap exact check. δ = 1% is plenty.

**Step 3 — dimensions.**
- `w = ⌈e / 0.00005⌉ = ⌈54,366⌉ = 54,366` columns
- `d = ⌈ln(1 / 0.01)⌉ = ⌈4.61⌉ = 5` rows

**Step 4 — memory.** Counters must hold up to N = 10⁸, so 32-bit counters (max ~4.3 billion) are comfortable:

```
5 rows × 54,366 columns × 4 bytes ≈ 1.09 MB
```

One megabyte, fixed forever, versus a hash table whose size is a function of how many distinct IPs an adversary decides to send. Cut ε in half and you pay ~2.2 MB; loosen it 10× and you pay ~110 KB. That is the whole negotiation, visible in one line of arithmetic.

**Step 5 — the reference implementation** (the logic fits in a screenful; this is Python for clarity):

```python
import math, random

class CountMinSketch:
    def __init__(self, epsilon, delta):
        self.w = math.ceil(math.e / epsilon)
        self.d = math.ceil(math.log(1 / delta))
        self.grid = [[0] * self.w for _ in range(self.d)]
        # Per-process random seeds: the rung-4 HashDoS defense.
        self.seeds = [random.getrandbits(64) for _ in range(self.d)]
        self.total = 0  # N, for interpreting error bounds

    def _index(self, row, item):
        return hash((self.seeds[row], item)) % self.w

    def update(self, item, count=1):
        self.total += count
        for i in range(self.d):
            self.grid[i][self._index(i, item)] += count

    def estimate(self, item):
        return min(self.grid[i][self._index(i, item)]
                   for i in range(self.d))
```

(For production, replace Python's `hash` with an explicit seeded hash such as SipHash or xxHash with per-row seeds — you want hashing you control, stable across processes if sketches will be merged.)

**Step 6 — validate the guarantee empirically.** Feed it a skewed synthetic stream — say a few heavy keys carrying most of the mass and a long tail of singletons — then check two things: (a) `estimate(x) >= true_count(x)` for *every* key, with zero exceptions (the structural guarantee — if this ever fails you have a bug, not bad luck), and (b) the fraction of keys whose overcount exceeds `epsilon * total` is below δ. Watching (a) hold exactly while (b) holds statistically is the moment the two different kinds of guarantee become concrete.

## Pitfalls

- **Querying items that never occurred and trusting the answer.** The sketch happily returns a nonzero estimate for an item it has never seen — that's pure collision noise. If "was it seen at all?" matters, put a bloom filter in front, or accept that rare-item queries return noise on the order of ε·N.
- **Interpreting ε as relative error on the item.** The bound is `ε·N` — a fraction of the *whole stream's* mass, not of the item's own count. For heavy hitters this is a small relative error; for a mouse-sized item the estimate can be many multiples of the truth. If someone reports "the sketch was 40× off," they almost certainly measured a mouse.
- **Correlated or unseeded hash rows.** Rows derived from one another (e.g., `h2 = h1 + 1`) destroy the independence the minimum relies on; unseeded public hashes hand adversaries the HashDoS-style attack of inflating a victim's cells in every row at once. Independent, seeded hashes per row, per process.
- **Counter overflow.** Size the counter type against N, not against per-item expectations — cells accumulate mass from many items. A 16-bit counter under a hundred-million-event stream is a silent corruption machine.
- **Expecting deletion or decay.** Standard CMS supports non-negative updates only; deletions break the never-undercount proof, and nothing ages out. For sliding windows, rotate paired sketches; for deletions, you're in count-sketch (median) territory with two-sided error.
- **Merging sketches with different dimensions or seeds.** Cell-wise addition is only meaningful when both sketches share `w`, `d`, and the exact hash functions. Fix these as deployment-wide constants (and then note the tension: shared seeds across the fleet is exactly what per-process seeding forbids — resolve it by treating the shared seeds as a secret, not by going unseeded).
- **Using a sketch where exactness is a requirement.** An overcounting rate limiter throttles some innocents; an overcounting billing system is an incident. The error direction being *known* doesn't make it *acceptable* everywhere.

## Terms used

- **Sketch** — a small, fixed-size summary of a data stream supporting approximate queries with provable error bounds.
- **Count-min sketch (CMS)** — a d×w grid of counters with one hash per row; estimates item frequency as the minimum of the item's d counters; overestimates only.
- **Width (w)** — columns per row; controls the magnitude of collision noise (accuracy knob), `w = ⌈e/ε⌉`.
- **Depth (d)** — number of rows/hashes; controls the probability the error bound fails (confidence knob), `d = ⌈ln(1/δ)⌉`.
- **ε (epsilon)** — error fraction: estimates exceed truth by at most ε·N with high probability.
- **δ (delta)** — per-query probability that the ε·N bound is exceeded.
- **N** — total mass of the stream (sum of all counts), the quantity error scales against.
- **Heavy hitter** — an item whose count is at least a given fraction of N; the natural CMS prey.
- **Top-k** — the k most frequent items; requires pairing the sketch with a structure that remembers names (e.g., a heap).
- **Conservative update** — CMS variant incrementing only the current-minimum cells; less pollution, same one-sided guarantee.
- **Count sketch** — signed-update cousin using the median across rows; two-sided error scaling with the stream's L2 norm.
- **HyperLogLog (HLL)** — sketch estimating the number of *distinct* items via maximum leading-zero counts of hashes.
- **Mergeability** — combining sketches of substreams into the sketch of the union (CMS: cell-wise add; bloom: OR; HLL: per-register max).
- **Pairwise-independent hash family** — the modest independence assumption the CMS analysis needs; cheap families like `(a·x + b) mod p` suffice.

## Going deeper

- Cormode & Muthukrishnan, *An Improved Data Stream Summary: The Count-Min Sketch and its Applications* — the original paper; the proofs are short and genuinely readable, a rarity.
- Cormode's survey material on sketching (his "Count-Min Sketch" encyclopedia entry and site) — the applications catalogue: quantiles, inner products, range queries.
- Flajolet, Fusy, Gandouet, Meunier, *HyperLogLog: the analysis of a near-optimal cardinality estimation algorithm* — the third sibling's source.
- Charikar, Chen, Farach-Colton, *Finding Frequent Items in Data Streams* — the count sketch (median rule) and the L2 story.
- The TinyLFU paper (Einziger, Friedman, Manes) — frequency sketches as cache admission policy; how Caffeine decides what deserves memory.
- Knuth, *TAOCP* vol. 3 — for the through-line: hashing as the primitive under search, tables, and now summaries.
- Next rung: [L08 — Consistent and Rendezvous Hashing](./L08-consistent-and-rendezvous-hashing.md) — hashing stops summarizing data and starts placing it across machines.

## Check yourself

1. Why can a count-min sketch estimate never be *below* the true count (with non-negative updates)?
2. You double the width of a sketch. You double the depth instead. What does each change improve, and by roughly how much?
3. The error bound is ε·N. Explain why this makes CMS well-suited to finding heavy hitters and poorly suited to estimating the counts of rare items.
4. A colleague plans to "iterate the sketch" to list the 10 most frequent URLs. What's wrong, and what's the standard fix?
5. Two servers each build a CMS over their half of the traffic. What conditions must hold for the sketches to be merged, and what is the merge operation?

<details><summary>Answers</summary>

1. Every arrival of item x increments x's designated counter in every row, and nothing ever decrements any counter. So each of the d counters read at query time equals x's true count plus non-negative collision noise from other items. All d values are ≥ truth, so their minimum is too — a structural guarantee, not a probabilistic one.
2. Doubling width halves the expected collision noise per row (≈ N/w), i.e., it improves *accuracy* — the size of the overestimate. Doubling depth squares-down the failure probability: each extra row independently multiplies the chance of exceeding the ε·N bound by ~1/e, so depth buys *confidence* that the bound holds, not a smaller bound.
3. The noise added to any estimate is bounded by a fraction of the *total stream mass*, independent of the item. For a heavy hitter (count a meaningful fraction of N), ε·N is small relative to the answer, so relative error is small. For a rare item, ε·N can dwarf the true count entirely — the estimate may be mostly noise, possibly nonzero even for items never seen.
4. The sketch stores only anonymous counters — no items — so there is nothing to iterate. The standard fix: while consuming the stream, after each update query the arriving item's estimate and maintain a small top-k heap of (item, estimate); the heap remembers names, the sketch supplies counts.
5. Both sketches need identical dimensions (same w and d) and identical hash functions/seeds. Then merging is cell-wise addition of the two grids, and the result is exactly the sketch that a single pass over the combined stream would have produced.

</details>

## TL;DR

- Exact counting of an unbounded stream needs unbounded memory; the count-min sketch trades bounded, one-directional error for fixed memory.
- Structure: d rows × w counters, one independent hash per row; update increments one cell per row, query returns the **minimum** across rows.
- Estimates are **never under** the truth (structural), and over by at most ε·N with probability ≥ 1−δ (probabilistic), where N is total stream mass.
- Size it from the problem: `w = ⌈e/ε⌉` (width = accuracy), `d = ⌈ln(1/δ)⌉` (depth = confidence); memory = d·w·counter_size, computed before coding.
- Error scales with the whole stream's mass, so CMS is sharp on heavy hitters and blurry on rare items — a caricature, right in the shape.
- The sketch stores no keys: point queries only. Top-k needs a companion heap that remembers names.
- Adversarial keys ⇒ seeded, independent per-row hashes — the rung-4 HashDoS defense applies verbatim.
- Same-shaped sketches merge by cell-wise addition, making CMS a natural fit for distributed aggregation.
- Family portrait: bloom filter = membership, count-min = frequency, HyperLogLog = distinct count — one contract (constant memory, single pass, known error direction), three questions.
- Use exact structures when a number is a promise (billing, quotas); use sketches when a number is a signal feeding a thresholded decision, ideally with a cheap exact second stage.
