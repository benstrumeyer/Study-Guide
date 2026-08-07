# Consistent and Rendezvous Hashing
> When the set of machines changes, `hash(key) % N` reshuffles nearly everything; consistent hashing and rendezvous hashing move only the keys that must move.

**Tier:** 8/10 - The Moving Ring | **Lesson handle:** `consistent-and-rendezvous-hashing`

## Intuition

Everything you've built so far in this ladder hashes into a *fixed* number of buckets. A hash table resizes occasionally, and when it does, it rehashes everything in one controlled, in-memory sweep that takes microseconds. Nobody notices.

Now stretch the bucket array across machines. Each "bucket" is a cache server, a database shard, a storage node. The array is a fleet. And the fleet *changes*: a node dies at 3 a.m., you add capacity on Black Friday, a deploy rolls one machine at a time. Every membership change is a "resize" — except now a rehash isn't a microsecond memory sweep. Every key that maps to a different node than before is a cache miss, a data migration, a cross-network copy. Rehashing "everything" means your cache hit rate falls off a cliff and your database absorbs the full read load, or terabytes crawl across the network for hours.

So the question that defines this rung: **when membership changes from N nodes to N±1, what fraction of keys change owner?**

- `hash(key) % N`: almost all of them. Catastrophe.
- Consistent hashing and rendezvous hashing: about 1/N of them. The theoretical minimum — only the keys that *had* to move (the ones owned by the dead node, or the fair share claimed by the new one).

The Handle from the concepts ladder: mod-N is musical chairs — remove one chair and everyone stands up. Consistent hashing is a round table — a departing guest hands their plate only to their neighbor, and everyone else keeps eating.

## What's actually happening

### Why mod-N fails

Suppose you have 4 cache nodes and place keys with `hash(key) % 4`. A key hashing to 137 goes to node `137 % 4 = 1`. Now node 3 dies and you switch to `% 3`. That key now goes to `137 % 3 = 2`. Different node — cache miss — even though node 1, its old home, is *still alive and still holding its data*.

That's the crime: the modulus entangles every key's placement with N itself. Change N and the mapping is scrambled globally, not locally. In expectation only 1/N of keys keep the same residue by luck; roughly (N−1)/N of all keys move. With 4 nodes, ~75% of your cache invalidates because *one* node left. With 100 nodes, ~99%. The bigger your fleet, the worse a single membership change hurts — exactly backwards from what you want.

This was the problem Karger et al. formalized in their 1997 paper on consistent hashing (motivated by distributed web caching — the work that seeded Akamai and the modern CDN). Their requirement: a placement function where each membership change relocates only ~K/N of the K keys, and no node is overloaded by much more than its fair share.

### Consistent hashing: the ring

The construction is almost embarrassingly simple once you see it:

1. Treat the hash function's output range as a **circle** — imagine the values 0 through 2³²−1 bent around so the max wraps back to 0.
2. Hash each **node** (by its name or address) onto the circle. Nodes now sit at fixed points on the ring.
3. Hash each **key** onto the same circle.
4. A key is owned by the **first node you meet walking clockwise** from the key's position.

```mermaid
graph TD
    subgraph "The ring (clockwise ownership)"
        A["Node A @ position 80"] --> B["Node B @ position 150"]
        B --> C["Node C @ position 210"]
        C --> D["Node D @ position 20 (wraps)"]
        D --> A
    end
    K1["key 'user:42' hashes to 95"] -.->|"clockwise → first node is B"| B
    K2["key 'user:7' hashes to 160"] -.->|"clockwise → first node is C"| C
    K3["key 'user:99' hashes to 230"] -.->|"clockwise, wraps past 0 → D"| D
```
**Every key belongs to the first node clockwise from it — ownership is defined by neighborhood on the ring, not by a formula involving N.**

Now watch what happens on membership change:

- **Node C dies.** Every key that was in the arc between B and C (C's territory) walks clockwise past C's now-empty position and lands on D. Keys owned by A, B, and D *don't move at all* — their nearest clockwise node is unchanged. Only C's share (~1/N of keys) relocates, and it all goes to one place: C's clockwise successor.
- **Node E joins**, hashing to position 180 (between B and C). E claims the arc from B to 180 — keys that used to belong to C. Only that sliver moves. Everyone else is untouched.

The reason this works: a node's position on the ring depends only on *its own* name, and a key's position depends only on *the key*. N never enters the formula. Membership changes are **local edits to the ring**, so their effects are local too.

**Lookup cost:** keep the node positions in a sorted structure; finding a key's owner is a binary search over node positions — O(log N) per lookup with N in the tens-to-thousands, which is negligible.

### The catch: raw rings are lumpy

Hash N node names onto a circle and the arcs between them are wildly uneven — that's just what random points on a circle look like. With a handful of nodes, one unlucky node can own an arc several times larger than another's, meaning several times the keys, traffic, and storage. Worse, when a node dies, its *entire* load dumps onto a single successor — potentially tipping that node over and causing a cascade.

The fix is **virtual nodes** (vnodes): instead of hashing each physical node onto the ring once, hash it on many times — e.g., `nodeA#0`, `nodeA#1`, … `nodeA#149` each get their own ring position. Each physical node now owns many small scattered arcs instead of one big one. Two effects:

1. **Load smooths out.** With many arcs per node, each node's total territory concentrates around the fair share 1/N — the law of large numbers working for you. More vnodes, tighter balance (at the cost of more memory for the ring and slightly slower ring rebuilds).
2. **Failure load spreads.** When a physical node dies, its many small arcs are absorbed by many different successors around the ring — the load redistributes across the whole fleet instead of body-slamming one neighbor.

Vnodes also give you **weighting** for free: a machine with twice the capacity gets twice the vnodes, hence roughly twice the keyspace.

> **Common misconception:** "Consistent hashing balances load." It does not — not by itself. The raw ring is *badly* balanced; a plain N-point ring can leave some node with a multiple of its fair share. Balance is what virtual nodes (or newer bounded-load variants) add on top. Consistent hashing's core promise is only about *stability under change*: few keys move when membership changes. If you deploy a ring with one point per node and wonder why one server is on fire, this is why.

### Rendezvous hashing: no ring at all

There's a second construction, published around the same era (Thaler and Ravishankar's highest-random-weight hashing), that achieves the same goal with even less machinery:

For a key `k`, compute a score for **every node**: `score(node_i) = hash(k, node_i)` — hash the key and the node name *together*. The key is owned by the node with the **highest score**. That's the whole algorithm.

Why it works:

- **Deterministic:** every client that knows the node list computes the same winner, with zero shared state — no ring to build, store, or synchronize.
- **Minimal disruption:** if a node dies, only the keys for which *that node was the winner* move — and each such key independently falls to its runner-up node, which scatters the failed node's load evenly across the whole fleet. Nobody else's winner changed, so nobody else moves. Adding a node moves only the keys for which the newcomer scores highest — ~1/N of them.
- **Naturally smooth:** because each key runs an independent "lottery" across all nodes, load is balanced to within normal random variation with *no vnode machinery at all*. (Weighting is possible too, with a slightly more careful score formula that skews the lottery by capacity.)
- **Free generalization to replication:** need each key on 3 nodes? Take the top-3 scorers instead of the top-1. The ring equivalent ("walk clockwise and take the next 3 *distinct physical* nodes") works but is fiddlier, especially with vnodes in the way.

The cost: **O(N) hashes per lookup** instead of O(log N). Every placement computes N scores. For N up to a few hundred nodes this is trivially cheap and the simplicity wins outright. For N in the many thousands, the per-lookup cost starts to matter, and the ring (or a hierarchical/skeleton variant of rendezvous) wins.

```mermaid
flowchart TD
    S["Need to place keys across a changing set of nodes"] --> Q1{"Does hash(key) % N ever face membership change?"}
    Q1 -->|"N is truly fixed forever (rare)"| MOD["mod-N is fine - simplest possible"]
    Q1 -->|"Nodes join/leave/fail (the real world)"| Q2{"How many nodes?"}
    Q2 -->|"Small-to-medium fleet (say, up to a few hundred)"| RDV["Rendezvous (HRW): simplest correct choice - no ring state, natural balance, top-k replication"]
    Q2 -->|"Large fleet, or lookups on an ultra-hot path"| RING["Consistent hashing ring + vnodes: O(log N) lookups, tunable balance"]
    RING --> Q3{"Heavy skew or strict per-node capacity caps?"}
    Q3 -->|Yes| BOUND["Add weighting via vnode counts, or a bounded-load variant"]
    Q3 -->|No| DONE["Ship it"]
```
**Default to rendezvous for its simplicity; reach for the ring when fleet size or lookup rate makes O(N)-per-placement too expensive.**

### The trade-off table

| | `hash(key) % N` | Consistent hashing (ring + vnodes) | Rendezvous (HRW) |
|---|---|---|---|
| Keys moved when N→N±1 | ~(N−1)/N — almost all | ~1/N — minimal | ~1/N — minimal |
| Lookup cost | O(1) | O(log N) binary search | O(N) score computations |
| State required | just N | sorted ring of node×vnode positions | just the node list |
| Load balance | uniform (hash-quality dependent) | lumpy without vnodes; good with enough vnodes | naturally even |
| Failure load lands on | everyone reshuffles | successors of the dead node's vnodes (spread if vnodes are many) | each key's runner-up — inherently spread |
| Replication (top-k) | awkward | clockwise walk, skip duplicate physical nodes | trivial: top-k scores |
| Weighted nodes | no | vnode count ∝ capacity | weighted score formula |
| Sweet spot | fixed N, ephemeral data | large fleets, hot lookup paths, storage systems | small/medium fleets, simplicity, replication |

### Where real systems land

- **Distributed caches** (the memcached ecosystem's Ketama approach is the classic) use ring-based consistent hashing so that losing one cache node costs ~1/N of the hit rate, not all of it.
- **Dynamo-style stores** (Amazon's Dynamo paper, and descendants in the Cassandra/Riak lineage) put the ring at the center of their design: vnodes for balance, and replication by placing each key on successive distinct nodes around the ring. The ring is not just placement — it's the coordination substrate for which node owns, replicates, and repairs which range.
- **CDNs** are the original motivation: map URLs to edge caches so that cache contents survive servers joining and leaving — the Karger line of work is the intellectual ancestor of Akamai.
- **Load balancers and proxies** commonly offer both: ring hashing and a rendezvous-family option (Envoy, for example, ships ring-hash and Maglev-style policies) for sticky routing of sessions or gRPC streams to backends.
- **Bounded-load consistent hashing** (a Google-published refinement) caps any node at a small factor above average load and spills overflow to the next node — worth knowing by name when plain vnodes can't tame skew from hot keys.

One nuance worth internalizing: consistent hashing bounds *how many keys move*, but real key *popularity* is skewed. A single viral key can overload its owner no matter how perfectly the keyspace is split. Placement algorithms split the *keyspace* evenly, not the *traffic*. Hot-key mitigation (replicating hot items, request coalescing) is a separate layer on top — the ring can't save you from one key that's 30% of all requests.

## The workflow (copy this)

When you need to spread keys across a changing fleet:

1. **Confirm you actually have the problem.** Is N ever going to change while the data/cache matters? If N is genuinely fixed (e.g., partitioning a one-shot batch job), `% N` is fine — don't add machinery. → verify: list the events that change N (deploys, autoscaling, failures). If the list is non-empty, proceed.
2. **Pick the algorithm by fleet size and path heat.** Few hundred nodes or fewer, and placement isn't in a nanosecond-critical loop → rendezvous. Thousands of nodes or placement on an extremely hot path → ring + vnodes. → verify: back-of-envelope the placements/sec × cost-per-placement.
3. **Use a stable node identity and a good hash.** Hash node *names/IDs* that survive restarts (not ephemeral IPs, unless you *want* a restarted node to be "new"). Use a fast non-crypto hash with good uniformity (rung 2: xxHash-class); crypto strength isn't needed unless untrusted parties choose node names. → verify: restart a node in a test; its territory must be identical after.
4. **If ring: pick a vnode count and check balance.** Start around 100–200 vnodes per node (common in practice); simulate with your real node list and a sample of keys; measure max/mean load ratio. → verify: max node load within an acceptable factor (e.g., 1.1×) of mean.
5. **Decide what "a key moved" costs, and handle it.** Cache: a miss — acceptable, do nothing. Storage: data must physically migrate — you need a transfer mechanism and a window where reads try both old and new owners. → verify: kill a node in staging; confirm only ~1/N of keys changed owner and the system absorbed it.
6. **Plan for hot keys separately.** Placement evenness ≠ traffic evenness. → verify: check the traffic distribution over keys; if the top key is a meaningful fraction of traffic, add replication/coalescing for hot items.

## Produce the artifact

Build both algorithms and *measure the disruption* — the number that justifies this whole rung. Python, no dependencies:

```python
import hashlib
from bisect import bisect_right

def h(s: str) -> int:
    return int.from_bytes(hashlib.sha256(s.encode()).digest()[:8], "big")

# --- Consistent hashing ring with virtual nodes ---
class Ring:
    def __init__(self, nodes, vnodes=150):
        self.points = sorted((h(f"{n}#{i}"), n) for n in nodes for i in range(vnodes))
        self.keys = [p for p, _ in self.points]
    def owner(self, key: str) -> str:
        i = bisect_right(self.keys, h(key)) % len(self.points)
        return self.points[i][1]

# --- Rendezvous (highest-random-weight) hashing ---
def hrw_owner(key: str, nodes) -> str:
    return max(nodes, key=lambda n: h(f"{key}|{n}"))

# --- Measure disruption when one node is removed ---
nodes = [f"node{i}" for i in range(10)]
keys = [f"key{i}" for i in range(100_000)]

for name, place in [
    ("mod-N", lambda k, ns: ns[h(k) % len(ns)]),
    ("ring", lambda k, ns, _c={}: _c.setdefault(tuple(ns), Ring(ns)).owner(k)),
    ("rendezvous", hrw_owner),
]:
    before = {k: place(k, nodes) for k in keys}
    after = {k: place(k, nodes[:-1]) for k in keys}   # node9 removed
    moved = sum(before[k] != after[k] for k in keys)
    print(f"{name:>10}: {moved/len(keys):6.1%} of keys moved (ideal ≈ {1/len(nodes):.1%})")
```

Expected shape of the output: mod-N moves roughly 90% of keys; ring and rendezvous both move roughly 10% — right at the 1/N ideal. Then extend it: check balance (count keys per node, compare max/mean with vnodes=1 vs vnodes=150 on the ring — watch the lumpiness vanish), and implement top-2 replication in rendezvous by taking the two highest scores.

Success criteria: (1) your measured disruption for ring and rendezvous is within a couple points of 1/N while mod-N is near (N−1)/N; (2) ring balance visibly improves as vnodes increase; (3) you can explain, from your own output, why removing a node scattered its keys across many survivors under rendezvous.

## Pitfalls

- **Believing the ring balances load by itself.** One ring point per node gives terrible balance. Vnodes are not an optimization — they're part of the standard construction.
- **Hashing ephemeral identities.** Put a node on the ring by its container IP and every restart makes it a "new" node, triggering a needless 1/N migration. Use stable logical names.
- **Using a weak or poorly-mixed hash.** The whole analysis assumes uniform placement (rung 2). A bad hash clusters ring points and keys, and no amount of vnodes fixes systematic clustering.
- **Forgetting the data has to actually move.** For caches, a moved key is just a miss. For storage, consistent hashing only tells you *what* should move — you still need machinery to copy it, and correctness during the transfer window (read from new owner, fall back to old) is on you.
- **Confusing keyspace balance with traffic balance.** A perfectly even ring melts under one hot key. Skew in key popularity is a separate problem with separate tools.
- **All clients must agree on the algorithm and node list.** Two clients with different views of membership will route the same key to different nodes — for a cache that's duplicate misses; for storage it's lost updates. Membership distribution (config, gossip, control plane) is part of the design, not an afterthought.
- **O(N) rendezvous in a tight loop at large N.** Fine at 50 nodes; reconsider at 5,000 on a per-request hot path.

## Terms used

- **Consistent hashing** — placement scheme mapping nodes and keys onto a circular hash space; a key belongs to the next node clockwise. Membership changes move only ~1/N of keys.
- **The ring** — the hash output range treated as a circle (max value wraps to 0), holding node and key positions.
- **Virtual node (vnode)** — one of many ring positions assigned to a single physical node, used to smooth load and spread failure impact.
- **Rendezvous / highest-random-weight (HRW) hashing** — for each key, score every node with `hash(key, node)`; the highest score wins. Stateless, naturally balanced, minimal disruption.
- **Disruption (churn)** — fraction of keys whose owner changes when membership changes; the metric this whole rung optimizes.
- **Successor** — a ring node's next clockwise neighbor; inherits its territory when it leaves (per vnode).
- **Bounded-load consistent hashing** — ring variant that caps each node's load at a factor above average and spills overflow to subsequent nodes.
- **HashDoS-relevant note (from rung 4):** placement hashes here don't usually need a secret key — unless untrusted parties can choose node names or flood chosen keys, in which case revisit who controls the inputs.

## Going deeper

- Karger et al., "Consistent Hashing and Random Trees" (STOC 1997) — the original paper; short and readable, and the load/spread analysis is worth seeing once.
- Thaler and Ravishankar's highest-random-weight (rendezvous) hashing paper — the other 1990s solution, arguably underrated for decades.
- The Amazon Dynamo paper (SOSP 2007) — the ring as the backbone of a production storage system: vnodes, preference lists, and what consistent hashing looks like when data (not just cache entries) must move.
- "Consistent Hashing with Bounded Loads" (Mirrokni, Thorup, Zadimoghaddam) — the modern fix for skew; also see Google's blog write-up of applying it in Vimeo's ecosystem.
- Rung 9 next: Merkle trees — note that Dynamo-style systems use the ring to decide *who* owns a range and Merkle trees to cheaply check *whether* replicas of that range agree. The two rungs meet in anti-entropy repair.

## Check yourself

1. With 10 nodes and mod-N placement, roughly what fraction of keys change owner when one node is removed? What's the fraction under consistent hashing, and why is that the theoretical minimum?
2. A colleague deploys a consistent-hash ring with exactly one ring position per node and observes one server taking triple the average load. What's wrong and what's the fix?
3. In rendezvous hashing, node F dies. Describe where F's keys go, and why this failure mode is gentler than a vnode-free ring's.
4. You're choosing between ring and rendezvous for routing requests to 40 backend pods. Which do you pick and what are the two main reasons?
5. Why doesn't a perfectly balanced ring guarantee balanced *traffic*?

<details><summary>Answers</summary>

1. Mod-N: about (N−1)/N = ~90% of keys move, because the modulus changing scrambles nearly every key's residue. Consistent hashing: ~1/N = ~10% — precisely the keys the dead node owned, which *must* move somewhere by definition; moving fewer is impossible, so 1/N is the floor.
2. The ring has no virtual nodes, so arc sizes are as lumpy as random points on a circle — some nodes own far more keyspace than others. Fix: give each physical node many vnodes (commonly on the order of 100+), which concentrates each node's total share near 1/N; use vnode counts proportional to capacity for heterogeneous machines.
3. Each of F's keys independently falls to its runner-up — the node with the second-highest score for that key — which is effectively random per key, so F's load scatters roughly evenly across all survivors. On a ring without vnodes, F's entire territory would dump onto its single clockwise successor, risking cascade.
4. Rendezvous. Reasons: at 40 nodes the O(N) per-placement cost is negligible, and it's operationally simpler — no ring state to build/sync, naturally even balance with no vnode tuning, and top-k selection gives replication or fallback targets trivially.
5. Balance on the ring equalizes the *keyspace*, but key popularity is skewed — one viral key sends all of its traffic to a single owner regardless of how evenly the space is divided. Hot keys need separate mitigation (replicate hot items, coalesce requests).

</details>

## TL;DR

- `hash(key) % N` couples every key's placement to N; changing N moves ~(N−1)/N of keys — catastrophic for caches and storage.
- Consistent hashing puts nodes and keys on a circle; a key belongs to the next node clockwise; membership changes move only ~1/N of keys — the minimum possible.
- A raw ring is lumpy: virtual nodes (many ring positions per physical node) are mandatory for balance, and they spread a dead node's load across many survivors.
- Rendezvous (HRW) hashing: score every node with `hash(key, node)`, highest wins — stateless, naturally balanced, trivially gives top-k replication, but costs O(N) per placement.
- Default: rendezvous for small/medium fleets (simplicity wins); ring + vnodes for large fleets or ultra-hot lookup paths.
- Both bound *how many* keys move — for storage you still need machinery to physically migrate data and to serve reads during the window.
- Keyspace balance ≠ traffic balance: hot keys need their own mitigation.
- All clients must share the same node list and algorithm, or the same key routes to different nodes.
- Canon: Karger et al. 1997 (consistent hashing), Thaler & Ravishankar (rendezvous), Dynamo paper (the ring in production).
