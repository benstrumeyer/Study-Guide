# L10 — Multi-Region Coherence & the Limits of Caching

> **The final frontier of caching**: two caches in different cities must agree on the same value, but they cannot talk to each other on every read — so you choose a reconciliation strategy, accept a divergence window, and know exactly which values are too dangerous to cache across regions at all.

**Tier:** Master  ·  **Lesson handle:** A two-region coherence demonstration implementing both Last-Write-Wins (showing a conflict where one write is dropped) and a CRDT G-Counter (showing convergence with no conflict), plus a written decision rule naming at least one value class that should never be cross-region cached and why, framed in CAP terms.

---

## Intuition

Picture two large whiteboards hanging in two different buildings on opposite ends of a city. A courier on a bicycle shuttles between them, copying whatever was newly written on one whiteboard onto the other. While the courier is in transit — which takes a few minutes each way — both whiteboards can be written on independently. A professor in Building A erases "stock: 5" and writes "stock: 4." Simultaneously, a professor in Building B erases "stock: 5" and writes "stock: 3." When the courier finally arrives at each building and attempts to merge, the whiteboards disagree. There is no obvious "right" answer. Someone has to decide whose write wins, or the data has to be modeled so that no conflict is ever possible.

That is the multi-region cache coherence problem in its purest form. The buildings are data centers in different cities. The whiteboard is a cache node — a Redis cluster, a CDN edge node, an in-memory store. The courier is the replication gossip channel. The professors writing simultaneously are end-user requests hitting the nearest region while the gossip channel is still in flight.

Every rung on this ladder has been about the same fundamental trade-off — freshness versus speed — but expressed at increasingly wider distances. Rung 2 was in-process vs. out-of-process inside a single server room. Rung 6 was browser versus CDN versus Redis versus DB inside a single deployment. Rung 9 was multiple edge nodes and an origin shield. Here, at the top rung, the distance is intercontinental. The speed-of-light round trip from Virginia to Singapore is roughly 170 ms at best. That latency is not a configuration problem — it is physics. You cannot coordinate on every read without paying that cost, and paying that cost erases the entire reason you had a cache in that region to begin with.

So you stop coordinating per-read. You accept that the caches can diverge. And you choose the mechanism by which they eventually agree.

---

## What's actually happening

### Why regions cannot coordinate per read

When a user in Tokyo hits a cache node in the Tokyo region, the cache's entire purpose is to answer in single-digit milliseconds without crossing the Pacific. The moment you require the Tokyo node to phone a Virginia authority before answering, you have re-introduced the latency you were hiding. The hit rate approaches zero in practical terms — every read is effectively a miss that goes to Virginia anyway.

This is why the multi-region problem has a different shape than the single-datacenter problems you solved on earlier rungs. Within one datacenter, a Redis cluster might have replication lag measured in single-digit milliseconds. The read-your-writes fix on Rung 7 (post-write primary routing) is cheap because "primary" is 2 ms away. Across regions, the primary might be 150 ms away. You cannot route every read to it. You are forced into local-first reads, which means you are forced to live with divergence for a window.

That window is bounded by gossip latency. Understanding what your gossip mechanism is and how long it takes is the first piece of information you need before designing a cross-region caching scheme.

### Replication gossip

Gossip is not a precise protocol — it is a class of protocols. The common shape is: a node receives a write, marks it with metadata (a timestamp, a version vector, a logical clock), and fans it out to one or more peers. Those peers fan it out further. Eventually every region has seen the write. The time it takes for every region to see every write is the gossip convergence time. During that window, different regions may serve different answers to the same key.

Most production systems do not run custom gossip. They rely on the replication mechanisms of the store they use: Redis replication streams, Cassandra's anti-entropy gossip, DynamoDB's internal replication, a change-data-capture stream via Kafka or Kinesis that feeds each region. The shape is the same regardless of the plumbing — a write at one point propagates outward, and there is a lag window during which a reader elsewhere might not have seen it yet.

The three strategies for reconciling divergent caches during and after this lag window are: Last-Write-Wins, CRDTs, and invalidation-by-gossip. They are not mutually exclusive — real systems often use all three on different key classes.

### Last-Write-Wins (LWW)

Last-Write-Wins is the simplest reconciliation strategy. Every write is annotated with a version marker — typically a wall-clock timestamp or a monotonically increasing logical clock. When two copies of a key disagree, the one with the higher version wins. The loser's value is discarded.

LWW is fast. The merge function is `max(version_A, version_B)` — a single comparison. It requires no knowledge of what the value represents semantically. It works on any data type.

Its weakness is exactly what the whiteboard analogy illustrated: two writes that happen simultaneously (or near-simultaneously, before gossip has carried either to the other region) can both have the same logical timestamp, or one can have a timestamp that is technically later purely due to clock drift between the two machines. In those cases, one of the writes is silently dropped. There is no error. No exception is raised. The cache just quietly serves a value that reflects only one of the two writes. For a cache holding a view count, a draft document title, or a session preference, this is often acceptable — the "wrong" value is temporary and will be overwritten next time the user interacts. For a cache holding a bank balance or a final inventory count, silent write loss is a catastrophe.

The deeper problem with LWW is clock skew. Servers in different regions do not have perfectly synchronized clocks. Network Time Protocol keeps them close, but not perfectly aligned. A write at region A with a wall-clock timestamp of T+1 might lose to a stale write at region B with a timestamp of T+2, simply because region B's clock is running slightly ahead. You can reduce this risk with logical clocks (Lamport timestamps, hybrid logical clocks) that encode causality rather than wall time, but the fundamental conflict-and-discard behavior remains.

#### Implementing LWW: forcing a visible conflict

The canonical way to demonstrate LWW's behavior is to simulate two concurrent writes — before gossip has propagated either — and then run the merge and observe the dropped write.

```python
# Two simulated region caches
region_a_cache = {}
region_b_cache = {}

def lww_write(cache, key, value, timestamp):
    existing = cache.get(key)
    if existing is None or timestamp > existing["ts"]:
        cache[key] = {"value": value, "ts": timestamp}

def lww_merge(cache_a, cache_b):
    """Return the merged view: for each key, keep the higher-timestamp entry."""
    merged = dict(cache_a)
    for key, entry_b in cache_b.items():
        entry_a = merged.get(key)
        if entry_a is None or entry_b["ts"] > entry_a["ts"]:
            merged[key] = entry_b
    return merged

# Both regions read "inventory=5" and make independent writes
# before gossip has carried either write to the other side.
# Region A writes at logical time 100 (user decrements by 1)
lww_write(region_a_cache, "inventory", 4, ts=100)
# Region B writes at logical time 101 (user decrements by 2 — different user, same base)
lww_write(region_b_cache, "inventory", 3, ts=101)

merged = lww_merge(region_a_cache, region_b_cache)
print(merged["inventory"])
# Output: {'value': 3, 'ts': 101}
# Region A's write (value=4) is SILENTLY DROPPED.
# The correct answer should reflect both decrements: 5 - 1 - 2 = 3 coincidentally,
# but only because the numbers happen to match — the LOGIC is wrong.
# If region A had decremented by 3 (value=2), the merged result would be 3,
# losing the region A decrement entirely.
```

The comment in the code says it all. The final value happened to be numerically correct in one scenario, but the correctness was coincidental. The decrement from region A was structurally lost. The inventory is lying.

### CRDT G-Counter: convergence without conflict

A CRDT (Conflict-free Replicated Data Type) is a data structure whose merge operation is mathematically guaranteed to converge to the same result regardless of the order in which replicas are merged. The key insight is that you stop sharing a single cell and instead give each region its own private slot in the data structure.

The simplest CRDT is the G-Counter (Grow-only Counter). Instead of storing `{value: 5}`, you store `{region_a: 2, region_b: 3}`. To read the current total, you sum all slots. To increment, you add only to your own region's slot — you never touch another region's slot. To merge two replicas, you take the element-wise maximum across all slots.

Because each region writes only to its own slot, there is never a write conflict. Two regions can both increment simultaneously, and the merge will correctly capture both increments. The structure always converges.

```python
# G-Counter: each region owns one slot
def g_counter_increment(counter, region):
    updated = dict(counter)
    updated[region] = updated.get(region, 0) + 1
    return updated

def g_counter_merge(counter_a, counter_b):
    """Element-wise max across all slots."""
    all_regions = set(counter_a) | set(counter_b)
    return {r: max(counter_a.get(r, 0), counter_b.get(r, 0)) for r in all_regions}

def g_counter_value(counter):
    return sum(counter.values())

# Region A increments its slot (2 times)
counter_a = {}
counter_a = g_counter_increment(counter_a, "us-east-1")
counter_a = g_counter_increment(counter_a, "us-east-1")
# counter_a = {"us-east-1": 2}

# Region B increments its slot (3 times) — simultaneously, no gossip yet
counter_b = {}
counter_b = g_counter_increment(counter_b, "ap-southeast-1")
counter_b = g_counter_increment(counter_b, "ap-southeast-1")
counter_b = g_counter_increment(counter_b, "ap-southeast-1")
# counter_b = {"ap-southeast-1": 3}

# Gossip fires — both replicas merge
merged = g_counter_merge(counter_a, counter_b)
# merged = {"us-east-1": 2, "ap-southeast-1": 3}
print(g_counter_value(merged))  # 5 — correct, both increments captured

# Now merge in the other direction (region B receives region A's gossip)
also_merged = g_counter_merge(counter_b, counter_a)
print(g_counter_value(also_merged))  # 5 — same result, convergence guaranteed
```

The G-Counter never loses an increment. No matter what order gossip arrives in, no matter how many times you re-merge, the result is always the correct total. This is convergence without coordination.

The cost of this approach is that your data model changes shape. A simple integer becomes a map from region names to integers. Every reader has to sum the map to get the value. Every writer has to know which region it belongs to. If you want to support decrements, you need a PN-Counter (two G-Counters, one for increments and one for decrements, subtract at read time).

```python
# PN-Counter: a decrement is just an increment on a separate "negative" slot
def pn_counter_decrement(counter, region):
    updated = dict(counter)
    updated[f"{region}:neg"] = updated.get(f"{region}:neg", 0) + 1
    return updated

def pn_counter_value(counter):
    pos = sum(v for k, v in counter.items() if not k.endswith(":neg"))
    neg = sum(v for k, v in counter.items() if k.endswith(":neg"))
    return pos - neg  # e.g. {"us-east-1": 5, "us-east-1:neg": 2} -> 3
``` If you want sets or maps or ordered sequences with CRDT semantics, the data structures grow in complexity. CRDTs work beautifully for additive, grow-only, or last-value-wins semantics. They become complicated or impossible for operations with semantic dependencies (for example: "decrement only if the value is greater than zero" cannot be modeled as a CRDT because the condition check and the write must be atomic).

### Invalidation-by-gossip: the third path

The third strategy is the simplest operationally but offers the weakest guarantees. Instead of trying to reconcile divergent values through LWW or CRDTs, you broadcast an eviction event. When region A processes a write, it emits an `EVICT key:inventory` event onto a gossip channel. Every region that receives this event deletes the key from its local cache. The next read in any region after eviction will miss, go to the origin store, and repopulate the cache from the authoritative value.

The divergence window here equals the gossip latency. From the moment the event is emitted to the moment every region has processed it, a stale value may be served. Once all regions have processed the eviction, the cache is consistent again (or rather, the caches are empty for that key, and consistency is achieved by all regions reading from the same authoritative origin on the next access).

Invalidation-by-gossip is ideal for data that is read-heavy, changes infrequently, and where a brief divergence window is tolerable. Product descriptions, feature flags, configuration blobs, and public content fall into this category. It is not appropriate for high-write-rate data (every write triggers a gossip broadcast, cache hits collapse to near-zero) or for data where even a brief divergence window causes user-visible harm.

### The CAP lens

CAP theorem states that a distributed system can guarantee at most two of three properties simultaneously: Consistency (every read sees the most recent write or an error), Availability (every request receives a non-error response), and Partition Tolerance (the system continues operating when network partitions occur between nodes). Network partitions between regions are not hypothetical — they are a normal operating condition for any system that spans multiple datacenters. You are always operating in the CA vs. CP corner of the triangle; partition tolerance is not optional.

Given that, the real choice is: during a replication lag window (which is the practical manifestation of a partition in multi-region caching), do you serve the local, possibly-divergent value (choosing Availability), or do you block and route to the authoritative region (choosing Consistency at the cost of latency and availability)?

Most caching systems default to availability during divergence. The whole point is low-latency local reads. You serve the stale value, accept the divergence window, and trust that gossip will reconcile eventually. This is the Eventual Consistency model.

Some data, however, cannot be served under eventual consistency. A bank balance is a classic example. If Tokyo shows the balance as 500 and Virginia shows it as 300, and a withdrawal of 400 is accepted in Tokyo, you have a serious problem. The user has withdrawn more money than they had according to the authoritative store. You cannot recover from this with an eventual-consistency merge — there is no CRDT for "balance that must never go negative." For these values, you do not cache cross-region. You route every read to the authoritative region and absorb the latency, or you use a globally synchronous data store that pays the coordination cost on your behalf.

### The boundary: what must never be cross-region cached

There is a class of values where the cost of serving a divergent answer is higher than the cost of the latency of routing to the authoritative source. Identifying this class is the most important architectural judgment in a multi-region caching design. The characteristics of values that must not be cross-region cached are:

**Monotonically constrained aggregates.** Anything that must never go below zero or must stay within a bound — inventory counts, account balances, rate-limit counters, seat reservations. Every decrement must be serialized against a single authoritative value. LWW drops decrements silently; G-Counters cannot model constraints without coordination.

**Transactionally coupled values.** Values that must change atomically with other values. An order record and its associated inventory decrement must succeed or fail together. If you cache them separately across regions, you can serve a committed order alongside an un-decremented inventory count, and the inconsistency propagates into downstream systems.

**Security and authorization decisions.** Whether a session token is valid, whether a user has been revoked, whether a permission has been granted or removed. If the revocation lives in a Virginia authoritative store but the Tokyo cache hasn't received the gossip yet, the revoked user continues to access the system from Tokyo for the duration of the lag window. Depending on the threat model, this window may be acceptable (a user preference change) or completely unacceptable (a terminated employee's access token).

**Idempotency keys and deduplication records.** If you are using a cache to prevent duplicate payment processing, the deduplication record must be visible globally and immediately. A gossip lag window means two regions can both process the same payment concurrently before either has seen the other's deduplication entry.

Framing this in CAP terms: these values require Consistency over Availability. The system must block or route-to-primary rather than serve a locally available but potentially divergent answer. They do not belong in a cross-region cache at all — they belong in a globally consistent store (a single-region primary with strongly consistent reads, a consensus-based distributed system, or a globally-synchronous database).

### The whole ladder as one model

Every rung of this ladder has been the same trade-off at a different scale:

- **Rung 1:** Memoization. Freshness vs. speed inside a single function call. The "region" is a local variable.
- **Rung 2:** Redis in front of a database. The region is a server process vs. a database process in the same rack.
- **Rung 3:** Write strategies. The region is the cache layer vs. the database, and you choose how and when they sync.
- **Rung 4:** TTL design and HTTP caching. The region is the browser's local store vs. the server.
- **Rung 5:** Stampede and coalescing. The region is the set of concurrent requests racing to the same origin.
- **Rung 6:** Multi-tier chain. The region is browser → CDN → Redis → DB, each further from the user and closer to truth.
- **Rung 7:** Read-your-writes. The region is the primary vs. the replica, and the freshness window is replication lag.
- **Rung 8:** Cold-start and tag-based invalidation. The region is a fully-warmed cache vs. a cold one, and you fill safely and evict precisely.
- **Rung 9:** Edge topology. The region is a global CDN edge network with per-layer TTLs and purge coordination.
- **Rung 10:** Multi-region coherence. The region is two or more datacenters that cannot coordinate per-read.

At every rung, the question was: how stale can this answer be, and what is the mechanism by which it eventually becomes true? The distance grew, the lag window grew, the coordination cost grew, and the set of values you could safely cache shrank. At rung 10, you have reached the outer boundary. Some values cannot be cached across regions at any TTL. Knowing which ones they are — and why — is the mark of a master.

---

## The workflow (copy this)

Follow these steps to produce the lesson handle artifact.

**Step 1: Set up the LWW simulation**

Create a Python file (or language of your choice). Implement the three functions from the LWW section above: `lww_write`, `lww_merge`, and a function that prints the result. Configure a scenario where two regions independently write to the same key at nearly the same logical timestamp. Run it and capture the output.

**Step 2: Force a visible conflict in LWW**

Modify the scenario so that both writes are semantically meaningful decrements from the same base value. For example: inventory is 10, region A decrements by 1 (writes 9, ts=100), region B decrements by 3 (writes 7, ts=101). Merge and observe: the result is 7, not 6. Region A's decrement was dropped. Print a comment in the code that explains why the result is wrong.

**Step 3: Add clock skew to LWW**

Introduce a scenario where region A has a slightly-ahead clock. Region A's write (ts=102) for the value "A was here" arrives after region B's write (ts=101) for "B was here," but region A's clock ran fast. With LWW, region A's value wins even if the write logically happened first. Confirm this in the output.

**Step 4: Implement the G-Counter**

In the same file, implement the three G-Counter functions: `g_counter_increment`, `g_counter_merge`, `g_counter_value`. Simulate two regions both incrementing their own slots simultaneously (no gossip between them). Merge in both directions — A merges B's state, and B merges A's state — and print both results. Confirm they are identical (convergence).

**Step 5: Demonstrate idempotency of G-Counter merge**

Re-merge the already-merged state with one of the original states. Confirm the result does not change. This proves the CRDT merge is idempotent (safe to apply multiple times, as gossip may deliver duplicates).

**Step 6: Write the cross-region decision rule**

In a separate markdown or comment block, write the decision rule. The rule must:
- Name at least two value classes that must never be cross-region cached
- Explain why each class fails under LWW and why a CRDT cannot fully rescue it
- State the CAP framing: these values require Consistency over Availability and must be served from an authoritative strongly-consistent store
- Name the acceptable divergence window (if any) for at least one value class that is safe to cross-region cache

**Step 7: Review the artifact for completeness**

Read back your decision rule and ask: could a new engineer on the team determine from this rule alone whether any specific value they are considering caching should or should not go into the cross-region cache? If the answer is no, add the missing specificity.

---

## Produce the artifact

The artifact is a two-part document: the code demonstration and the written decision rule. The template below shows the shape; fill in the actual outputs from your simulation.

```python
# ============================================================
# ARTIFACT: Two-Region Cache Coherence Demonstration
# ============================================================

# ---- PART 1: Last-Write-Wins (LWW) ----

region_a_cache = {}
region_b_cache = {}

def lww_write(cache, key, value, ts):
    existing = cache.get(key)
    if existing is None or ts > existing["ts"]:
        cache[key] = {"value": value, "ts": ts}

def lww_merge(cache_a, cache_b):
    merged = dict(cache_a)
    for key, entry_b in cache_b.items():
        entry_a = merged.get(key)
        if entry_a is None or entry_b["ts"] > entry_a["ts"]:
            merged[key] = entry_b
    return merged

# Scenario: inventory=10, two regions decrement independently before gossip
lww_write(region_a_cache, "inventory", 9, ts=100)   # A: 10 - 1 = 9
lww_write(region_b_cache, "inventory", 7, ts=101)   # B: 10 - 3 = 7

merged = lww_merge(region_a_cache, region_b_cache)
print(f"LWW merged inventory: {merged['inventory']['value']}")
# Expected output: 7
# CONFLICT: Region A's decrement of 1 is SILENTLY DROPPED.
# Correct answer (both decrements applied): 10 - 1 - 3 = 6


# ---- PART 2: CRDT G-Counter ----

def g_counter_increment(counter, region):
    updated = dict(counter)
    updated[region] = updated.get(region, 0) + 1
    return updated

def g_counter_merge(counter_a, counter_b):
    all_regions = set(counter_a) | set(counter_b)
    return {r: max(counter_a.get(r, 0), counter_b.get(r, 0)) for r in all_regions}

def g_counter_value(counter):
    return sum(counter.values())

# Scenario: both regions increment independently before gossip
counter_a = g_counter_increment({}, "us-east-1")    # A increments once
counter_b = g_counter_increment({}, "eu-west-1")    # B increments once
counter_b = g_counter_increment(counter_b, "eu-west-1")  # B increments again

# Merge in both directions
merged_ab = g_counter_merge(counter_a, counter_b)
merged_ba = g_counter_merge(counter_b, counter_a)

print(f"G-Counter merged A->B: {g_counter_value(merged_ab)}")  # 3
print(f"G-Counter merged B->A: {g_counter_value(merged_ba)}")  # 3
# CONVERGENCE: Both orderings produce the same result.
# No increments are dropped regardless of gossip ordering.

# Idempotency check: re-merging does not change the result
re_merged = g_counter_merge(merged_ab, counter_a)
print(f"Re-merged (idempotent): {g_counter_value(re_merged)}")  # still 3
```

---

```markdown
# ARTIFACT: Cross-Region Caching Decision Rule

## Rule

**Default: serve from the local region cache. Exception: route to authoritative store.**

Apply the exception when ALL of the following are true:
1. The value has a monotonic constraint (must not exceed a bound, must not go below zero)
2. OR the value is transactionally coupled to another write that must succeed atomically
3. OR a divergent read causes a security or compliance violation

## Value classes that must NEVER be cross-region cached

### Bank balances and financial ledger entries
- Why LWW fails: two concurrent debits both read the same base balance. LWW keeps only
  the higher-timestamp debit. The other debit is silently dropped. Funds are created from nothing.
- Why a CRDT cannot fully rescue it: a PN-Counter can track additive increments/decrements,
  but it cannot enforce the constraint "balance must remain >= 0" without coordination.
  The constraint check and the decrement must be atomic; CRDTs defer atomicity to merge time,
  which is after each region has already applied its local write.
- CAP framing: Consistency > Availability. Every read must go to a single authoritative
  strongly-consistent store. The latency cost is the price of correctness.

### Inventory counts for scarce or exclusively-allocated items
- Why LWW fails: same as financial — two concurrent decrements produce a silent drop.
  The warehouse ships one unit twice.
- Why a CRDT cannot fully rescue it: same reasoning — the "not below zero" constraint
  requires coordination.
- CAP framing: Consistency > Availability for the decrement and the constraint check.

### Session revocation and access-control decisions for high-sensitivity operations
- Why LWW fails: the revocation write may arrive at some regions later than others,
  leaving a window where the revoked credential is accepted.
- Acceptable window: for low-sensitivity preferences (theme, language), a gossip lag
  of seconds is acceptable. For security-critical tokens, zero tolerance is required.
- CAP framing: Consistency > Availability.

## Value classes that ARE safe to cross-region cache

### Public read-heavy content (product descriptions, article text, feature flags)
- Acceptable divergence window: gossip lag (typically seconds to low tens of seconds)
- Invalidation strategy: invalidation-by-gossip on write; fall back to TTL
- Why it works: a user seeing a product description that is 10 seconds out of date
  causes no irreversible harm.

### View counts and engagement metrics (non-binding aggregates)
- Model with G-Counter if you need accuracy; LWW is acceptable if approximate counts suffice
- Acceptable divergence window: minutes
- Why it works: a view count displayed as 1,042 instead of 1,048 is not a business-critical error.
```

---

## Pitfalls

**Pitfall 1: Using LWW for an additive counter**

The tell: you store a page view count or an inventory decrement as a plain integer with a timestamp, replicate it across regions, and merge with LWW. Under concurrent increments from two regions, the merged value reflects only the increment from the winning region. Counts are silently lost.

Fix: use a G-Counter for anything that is incremented from multiple regions simultaneously. The slot-per-region model captures every increment without coordination.

---

**Pitfall 2: Trusting wall-clock timestamps for LWW ordering**

The tell: two servers in different regions have slightly different wall clocks. A write that is causally later (it happened after the other, in human time) has a lower timestamp because the writer's clock was running slightly behind. LWW picks the wrong winner. You see this in symptoms like "my update got overwritten even though I saved it last."

Fix: use hybrid logical clocks (HLC) or vector clocks for causal ordering rather than raw wall-clock timestamps. HLC encodes both physical time and logical event ordering, making it robust to modest clock skew.

---

**Pitfall 3: Assuming gossip is instant or reliable without verification**

The tell: you design for a gossip convergence time of "a few seconds" based on a gut feeling or a best-case benchmark, then discover in an incident that gossip lag spikes to 45 seconds under high write throughput or network degradation. Your divergence window was much larger than your product and business stakeholders understood.

Fix: measure gossip convergence time under realistic load and under degraded network conditions. Set explicit SLOs on divergence window. Alert when measured lag exceeds the SLO. Design the product to tolerate the worst-case divergence window, not the average-case.

---

**Pitfall 4: Caching strongly-consistent values across regions because "the TTL is short"**

The tell: your bank balance is cached in the regional Redis with a TTL of 5 seconds because "five seconds of staleness is fine." Under concurrent withdrawal requests hitting two different regions, both regions serve the same pre-withdrawal balance. Both withdrawals are approved. The account is overdrawn.

Fix: strongly-consistent values do not become safe to cross-region cache by reducing the TTL. The invariant violation is not about how long the value lives in the cache — it is about whether two regions can serve the same value to two concurrent writers and both approve operations that should have been serialized. The correct fix is to not cache these values cross-region at all.

---

**Pitfall 5: Over-engineering CRDTs for problems that a single-region authority solves more simply**

The tell: your team implements a full PN-Counter CRDT with a vector clock and causal history, deploys it across three regions, and spends two weeks debugging edge cases in the merge function — for a counter that only one region ever writes to. Or for a problem where the write rate is so low that routing every write to a single primary would add 80 ms of latency to two writes per minute.

Fix: CRDTs are the right tool when multiple regions genuinely write concurrently to the same logical value and LWW's conflict-dropping is unacceptable. If only one region writes, LWW with a primary-region authority is simpler and equally correct. Measure the actual multi-writer concurrency before choosing a CRDT.

---

**Pitfall 6: Conflating the gossip lag window with eventual consistency as a permanent state**

The tell: you tell your team "this cache is eventually consistent" and leave it there, without specifying what "eventually" means in milliseconds, what the P99 convergence time is, or what happens if gossip is interrupted entirely (a partition). The term becomes a license to not think clearly about the divergence window.

Fix: always quantify "eventual." State the expected convergence time under normal conditions and the behavior under a gossip partition. Define whether you serve stale data indefinitely during a partition (availability-favoring) or stop serving the key after a timeout and fall through to the origin (consistency-favoring). The CAP trade-off must be explicit and documented, not implicit in the phrase "eventually consistent."

---

## Terms used

- **Multi-region**: a deployment architecture where services and data stores run in multiple geographically distributed datacenters, routing users to the nearest region for low latency.

- **Cache coherence**: the property that all caches in a distributed system eventually agree on the same value for a given key. Coherence does not require all caches to agree at every moment; it requires that they converge after a bounded divergence window.

- **Replication gossip**: a class of protocols by which a write made at one node propagates to other nodes through a fan-out mechanism, without requiring a central coordinator. Each node periodically shares its state with peers; the state spreads like a rumor.

- **Divergence**: the state in which two or more cache replicas hold different values for the same key. Divergence is normal and expected during the gossip lag window; the goal of coherence is to bound the window and provide a merge strategy.

- **Last-Write-Wins (LWW)**: a conflict resolution strategy in which every write is annotated with a version marker (timestamp or logical clock), and on merge the entry with the highest version is kept and the other is discarded. Simple and fast; silently drops concurrent conflicting writes.

- **CRDT (Conflict-free Replicated Data Type)**: a family of data structures whose merge operation is commutative, associative, and idempotent, guaranteeing that all replicas converge to the same state regardless of merge order or duplicate deliveries. Eliminates conflicts by construction rather than by discarding one side.

- **G-Counter (Grow-only Counter)**: the simplest CRDT. A map from region identifiers to non-negative integers. Each region increments only its own slot. The value is the sum of all slots. Merge is element-wise maximum. Guarantees all increments are captured without coordination.

- **Convergence**: the property that all replicas of a CRDT will eventually reach the same state given the same set of operations, regardless of the order in which they were applied. Convergence is the core guarantee that makes CRDTs safe for multi-region use.

- **CAP theorem**: the observation that a distributed system cannot simultaneously guarantee all three of: Consistency (every read reflects the most recent write), Availability (every request gets a non-error response), and Partition Tolerance (the system operates despite network partitions). Since partitions are unavoidable in multi-region systems, the real choice is between Consistency and Availability during a partition.

- **Availability**: in the CAP sense, the guarantee that the system returns a response (possibly stale) for every request, even if the response is not the most recent value. Multi-region caches that serve local data during gossip lag are choosing availability.

- **Consistency**: in the CAP sense, the guarantee that every read reflects the most recent write (or returns an error rather than stale data). Strongly-consistent stores achieve this through coordination — consensus protocols, single-region primaries, or synchronous replication — at the cost of latency or availability.

- **Partition tolerance**: the ability of a distributed system to continue operating when network messages between nodes are delayed or dropped for an arbitrary period. Assumed always required in multi-region deployments.

- **Divergence window**: the interval of time between a write being committed at one region and that write being visible at all other regions. During this window, different regions may serve different values for the same key.

- **Origin**: in the context of a cache chain, the authoritative data store from which all caches are ultimately populated. In multi-region systems, the origin is often a single primary region or a globally-consistent database.

- **Eventual consistency**: a consistency model in which all replicas will converge to the same value given sufficient time and no new writes. Does not bound how long "eventually" takes; requires external specification of the expected convergence window.

- **Strong consistency**: a consistency model in which every read reflects the most recent write. Requires coordination between the writer and the reader before the read is served.

- **Replication lag**: the time between a write being committed at a primary and the write being visible at a replica. In multi-region systems, replication lag is bounded below by the speed-of-light round trip between regions.

---

## Going deeper

**Read:**
- The original Dynamo paper (DeCandia et al., 2007) describes the LWW and vector-clock reconciliation strategies that underpin many multi-region data stores. It is the canonical text for availability-favoring distributed system design.
- "Designing Data-Intensive Applications" by Martin Kleppmann (Chapter 5, Replication; Chapter 9, Consistency and Consensus) gives a rigorous and readable treatment of the consistency spectrum, LWW hazards, and CRDTs.
- The CRDTs technical report by Shapiro et al. (2011) formalizes the mathematical properties (commutativity, associativity, idempotence) that make CRDTs work. Dense but authoritative.

**Practice:**
- Implement a PN-Counter (two G-Counters, one for increments and one for decrements). Try to enforce a "must not go below zero" constraint. Observe where the constraint breaks down under concurrent operations.
- Simulate a gossip partition: two regions cannot communicate for 30 seconds, both receive writes, then reconnect. Implement both LWW and G-Counter merge and compare the post-partition state. What did each strategy lose or preserve?
- Identify three caches in a system you work on or know well. For each one, write down: the gossip or replication mechanism, the expected convergence time, the worst-case divergence window, and whether the value belongs to the "must not be cross-region cached" class.

**Bridge back through the ladder — the capstone synthesis:**

You have now seen the freshness-vs-speed trade-off at every distance:

| Rung | Distance | Divergence mechanism | Reconciliation |
|------|----------|---------------------|---------------|
| 1 | In-process memory vs. function result | Stale variable | Re-compute or invalidate |
| 2 | Redis vs. database | TTL expiry | Miss-on-expire, write-back |
| 3 | Cache vs. DB on writes | Write strategy choice | invalidate-on-write |
| 4 | Browser vs. server | max-age / s-maxage | stale-while-revalidate, event invalidation |
| 5 | Hot key under concurrent load | Stampede | Coalescing, jitter |
| 6 | Browser → CDN → Redis → DB | Multi-tier TTL ladder | Push hit forward |
| 7 | Cache vs. replica vs. primary | Replication lag | Post-write routing, sync invalidation |
| 8 | Cold cache vs. warmed cache | Cold-start gap | Coalescing + negative caching + pre-fill |
| 9 | Edge network → origin | Per-layer TTL, purge cascade | Normalize key, edge-only vs. full purge |
| 10 | Region A vs. Region B | Gossip lag | LWW, CRDT, invalidation-by-gossip |

At every rung, you were answering the same three questions:
1. How stale can this answer be, and for how long?
2. What event or mechanism closes the staleness window?
3. Which values are too dangerous to serve stale at this distance?

The answer to question 3 got narrower at each rung. By rung 10, you know that the set of values safe to cache cross-region is genuinely smaller than the set of values safe to cache within a region — and that the boundary is not arbitrary but follows directly from the CAP constraints on coordination across geographic distances.

That is the complete model. Every caching decision you will ever make is a point on this ladder: a distance, a divergence mechanism, a reconciliation strategy, and a value class that defines whether the trade-off is acceptable. The master practitioner moves through these three questions quickly and instinctively, and knows when to stop caching and start coordinating.
