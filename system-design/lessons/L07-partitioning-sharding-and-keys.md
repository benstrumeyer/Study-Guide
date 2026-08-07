# Rung 7 — Partitioning, Sharding, and the Keys That Decide Everything

> **The single most consequential choice in a sharded design**: the partition key determines where every row lives, how every query routes, and whether your system grows gracefully or collapses under one celebrity's traffic spike.

**Tier:** Advanced  ·  **Lesson handle:** A shard scheme for the growing product — partition key and strategy justified, hot-key/celebrity risk and a concrete mitigation, one query or transaction sharding makes hard plus your coping plan, and a resharding runbook for when a shard runs hot.

---

## Intuition

Picture a fulfillment company that started as a single warehouse. For years it worked fine. Then the product took off: the warehouse maxed out its floor space, forklifts queued three deep at the single loading dock, and the inventory system — one server, one database — began returning errors at 2 a.m. on Black Friday.

So management opens regional warehouses: Philadelphia for the Northeast, Dallas for the South, Phoenix for the West. They need exactly one thing before the first pallet moves: **a rule for which region holds which SKU**. That rule is the partition key.

Pick the rule carelessly and you get disaster. Partition by "product category" when 70 percent of sales are electronics, and Philadelphia overflows while Phoenix shelves gather dust. The split helped in theory but made things worse in practice because the rule created uneven load.

Pick it well and you get near-linear growth: add a warehouse, move a bounded slice of inventory, serve the same traffic across more hardware. And since moving inventory between warehouses is expensive and error-prone, you'd better get the rule right the first time — or be very deliberate about when and how you change it.

That is sharding. Warehouses are your database nodes, SKUs are your rows, the partitioning rule is the key you choose. The rest of this lesson is how to choose it, what happens when you choose wrong, and how to survive the resharding you will eventually need.

---

## What's actually happening

### Why sharding becomes necessary

Before sharding, you scale a single database vertically: bigger machine, more RAM, faster disks. Vertical scaling is easy at first and eventually hits a wall — and well before the biggest available machine's ceiling, the write throughput of a single leader becomes the constraint.

Replication (Rung 6) extends read capacity, but writes still funnel to one leader. A single leader in a well-tuned relational database handles on the order of tens of thousands of writes per second; if growth demands hundreds of thousands, replication alone can't fix it.

Data volume is the other forcing function. Even at modest write rates, a table can grow until indexes no longer fit in memory, B-tree traversals hit disk, and query latency climbs regardless of replica count. When one machine can't hold the data you need to query quickly, you must split the data.

Sharding answers both problems: partition the dataset across independent nodes — each owning a subset — so writes distribute across leaders and no single machine holds the entire table.

> **Common misconception:** Sharding and replication solve the same problem. They don't. Replication copies the *same* data to more nodes (more read capacity, more durability); sharding puts *different* data on each node (more write capacity, more total storage). Real systems usually do both: each shard is itself a replicated leader-follower group.

### The partition key is the most consequential design choice

Every row lives on exactly one shard — whichever one the partition key says. On a write, the routing layer reads the key, applies the partitioning strategy, and sends the write to the target shard. On a read, the same logic routes it — or, if the read doesn't include the partition key, the system must fan out to all shards and merge results.

So the partition key controls:

- **Write distribution.** If many writes share the same key value — or values that hash to the same shard — one shard does all the work while others idle.
- **Read locality.** Queries filtering on the partition key go to exactly one shard. Queries that don't must scatter-gather.
- **Join and transaction feasibility.** If rows in the same join or transaction live on different shards, executing it requires slow, complex cross-machine coordination — or gets pushed into application logic.
- **Resharding cost.** Some strategies make adding a shard cheap; others require moving nearly every row.

There is no universally correct partition key — only the key that fits your dominant access patterns, distributes load evenly given your expected data distribution, and doesn't make your most critical transactions impossible.

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Routing layer
    participant S1 as Shard 1
    participant S2 as Shard 2
    participant S3 as Shard 3
    Note over C,S3: Query WITH partition key
    C->>R: get user 42
    R->>S2: hash(42) → shard 2
    S2-->>C: result (1 round-trip)
    Note over C,S3: Query WITHOUT partition key
    C->>R: find by email
    R->>S1: scan
    R->>S2: scan
    R->>S3: scan
    S1-->>R: partial
    S2-->>R: partial
    S3-->>R: partial
    R-->>C: merged result (N round-trips)
```

**A query that includes the partition key hits one shard; one that doesn't fans out to every shard and pays for all of them.**

### Range partitioning: good scans, bad hot spots

Range partitioning divides the key space into contiguous ranges, one per shard: user IDs 1–25 million on shard A, 25–50 million on shard B; or January's events on shard A, February's on shard B.

Its major virtue: **range queries are efficient**. All events from the last 24 hours live on the shard holding recent timestamps — one sequential scan, no shard-boundary crossings.

The danger is **hot spots**. If your key correlates with activity, you get skew. Partitioning by timestamp is the classic trap: every current write goes to the shard holding "now," which becomes the bottleneck while shards holding old data sit nearly idle — plenty of spare capacity, all of it in the wrong place.

Range partitioning fits when you have genuine range-query requirements and a key that doesn't correlate with write activity.

### Hash partitioning: even spread, painful resharding

Hash partitioning applies a hash function to the key and takes the result modulo the shard count: `hash(1234) % 4 = 2` sends row 1234 to shard 2.

A good hash distributes values uniformly — even if the keys themselves are skewed toward some ID range, the hash flattens that skew. That's the big advantage.

The problem is **naive resharding**. Change from 4 shards to 5 and the formula changes from `% 4` to `% 5`: almost every row now hashes to a different shard. Migrating means moving nearly the entire dataset — a massive, risky, traffic-interrupting operation. Mitigations exist (below), but naive modulo hashing makes resharding genuinely painful.

### Consistent hashing: bounded resharding, more complexity

Consistent hashing exists specifically to bound resharding cost. Arrange all possible hash values on a ring; nodes own arcs of the ring; a key belongs to the node owning the arc where the key falls (walking clockwise to the next node).

Add a node and it takes over part of one existing arc — only that arc's rows move, roughly `1/N` of the data for N prior nodes. Remove a node and its arc is absorbed by a neighbor; only that data moves. Everything else stays put.

The tradeoff is complexity: you implement the ring, handle arc assignments, use multiple **virtual nodes** per physical node to smooth out the stochastic arc sizes, and reason about node failure mid-migration.

Consistent hashing is not always necessary. Many well-designed systems instead use a large fixed number of **logical shards** (say, 1024) distributed across physical nodes, and rebalance by moving whole logical shards rather than rehashing rows — at the cost of committing to a large-enough shard count upfront.

| Strategy | Load spread | Range scans | Cost to add a node | Complexity |
|---|---|---|---|---|
| Range | Skew-prone (temporal/activity clustering) | Excellent — single shard | Split a range; moderate | Low |
| Hash (modulo) | Even (per key value) | Scatter-gather | Nearly all rows move | Low |
| Hash + many logical shards | Even | Scatter-gather | Move whole logical shards | Medium |
| Consistent hashing | Even (with virtual nodes) | Scatter-gather | ~1/N of rows move | High |

```mermaid
flowchart TD
    A[Choosing a strategy] --> B{Dominant queries are<br/>range scans on the key?}
    B -- Yes --> C{Does the key correlate<br/>with write activity?}
    C -- No --> D[Range partitioning]
    C -- Yes --> E[Pick a different key<br/>or hash-based strategy]
    B -- No --> F{Expect frequent<br/>incremental growth?}
    F -- No --> G[Hash with many fixed<br/>logical shards]
    F -- Yes --> H{Can you absorb ring +<br/>virtual-node complexity?}
    H -- Yes --> I[Consistent hashing]
    H -- No --> G
```

**Decision rule: range only for real range scans on a non-hot key; otherwise hash — with logical shards by default, consistent hashing when growth is frequent and you can afford the machinery.**

### Hot keys and the celebrity problem

Hash partitioning distributes key *values* evenly, but it distributes *load* evenly only if each value maps to a bounded number of rows and requests. When one key holds enormous data or receives a disproportionate share of traffic, the shard holding it becomes a hot spot regardless of strategy.

> **Common misconception:** "We hash-partition, so we can't have hot spots." Hashing spreads *different* keys evenly, but every request for the *same* key lands on the same shard. A perfect hash function does nothing for one key that's 100x hotter than the rest.

The celebrity problem is the textbook case. You shard a social network by `user_id`; 99.9 percent of users generate modest traffic. Then a user with 50 million followers joins. Every post triggers a massive fan-out of reads and writes against the one shard holding their data — a point load a single shard can't absorb, no matter how uniform the hash.

Common mitigations:

**Split the hot key.** Append a suffix — instead of `user:celebrity_id`, scatter across `user:celebrity_id:0` … `user:celebrity_id:N`. Writes spread across N shards; reads fan out and aggregate. More application complexity, but genuinely distributed load.

**Cache the hot partition.** Put a cache (Rung 5) in front of the affected shard so it sees only misses. Often sufficient for read-heavy celebrity data; doesn't help write-heavy hot keys, but many celebrity access patterns are read-dominated after the initial fan-out write.

**Replicate the hot shard.** Add read replicas for just the affected shard — Rung 6 applied surgically to the hot partition.

**Detect and route at the application layer.** Maintain a short list of known hot keys and route them through special handling — dedicated nodes, purpose-built caches. Operational overhead, but effective for predictable cases (a handful of celebrities or trending items).

Hot keys are not hypothetical — nearly every sharded system at scale hits them. Planning for them before the 3 a.m. page is part of the sharding design, not premature optimization.

### The cost: cross-shard queries, distributed transactions, and the joins that become app work

Sharding distributes data to buy scale. The bill comes due when queries and transactions need data that doesn't live on one shard.

**Cross-shard queries.** A query filtering on the partition key routes to one shard. A query without it goes to all shards — scatter-gather: every shard processes in parallel, the routing layer merges results. It works, but it's slower (round-trips to every shard) and it multiplies internal load: 16 shards and a 100 QPS scatter-gather query is 1,600 internal queries per second. Plan for this.

**Joins across shards.** When joined rows live on different shards, the database engine — which sees only its own shard — can't execute the join. Your options: join in application code (fetch from both shards, merge in memory) or denormalize so joined data is co-located. Neither is free: app-side joins add network traffic and are easy to get wrong; denormalization bloats storage and complicates writes.

**Distributed transactions.** A transaction touching two shards needs a coordination protocol — two-phase commit or a variant. 2PC works but is slow (multiple coordination round-trips), brittle (a coordinator failure can strand participants in an uncertain state), and scales poorly. Most sharded systems avoid it by designing the data model so atomic operations land on one shard; when that's impossible, they use sagas, compensating transactions, or accept eventual consistency.

The honest framing: sharding is not a drop-in upgrade. You're trading cross-shard flexibility for single-shard throughput and capacity. Make the trade consciously — identify the queries and transactions sharding breaks, decide how you'll cope, and document it.

### Resharding: plan for it now

You will eventually pick the wrong shard count or key. Traffic shifts, distributions drift, celebrities emerge, a launch moves the hottest partition. Resharding is expensive and risky, and the systems that handle it smoothly planned for it from day one.

**Logical shards vs physical nodes.** Create more logical shards than physical nodes and distribute them. Growth then means moving logical shards to a new node — no change to partitioning logic. This decouples the key from the hardware layout and makes incremental growth cheap.

**Double-write migration.** To change the key or strategy, write to both old and new layouts simultaneously while a background job migrates existing data; once complete and verified, cut reads over and stop writing to the old layout. Requires careful bookkeeping of what's migrated, but avoids a maintenance window.

**Monitoring shard hotness.** Instrument each shard's write rate, read rate, storage, and latency. Alert when any shard deviates significantly from the average — that deviation is your early warning. The worst time to discover a hot shard is during an incident.

**Test the resharding procedure.** Resharding should be a documented, rehearsed runbook. Run a drill on staging. Know the duration, the traffic impact, and the rollback.

---

## The workflow (copy this)

**Step 1 — Confirm sharding is forced by the numbers.**
Revisit your back-of-envelope from Rung 2: peak write QPS, projected dataset size at one and three years. If a single well-tuned machine with replication handles both, sharding is premature complexity. Be specific: "We project 80,000 writes/second at peak year-two load, and a single leader saturates around 20,000" is a reason to shard. "We might get big" is not.

**Step 2 — Enumerate candidate partition keys.**
List three to five candidates. For each: Is it present in my most frequent queries (if not, every query is scatter-gather)? Does it distribute load evenly given expected data distribution? Are there known skew cases (celebrities, trending items, temporal clustering)? Is it stable, so rows won't move because the key changed? Write the candidates down with brief annotations.

**Step 3 — Pick the key and strategy.**
Choose the candidate that satisfies the dominant query pattern and distributes load most evenly. Pair it with a strategy: range for genuine range-scan needs without temporal hot spots; hash for maximum uniformity; consistent hashing for frequent incremental growth if you can absorb the implementation overhead. Document why you chose it *and* why you rejected the alternatives.

**Step 4 — Check load distribution and hot keys.**
Model the expected key distribution — analyze existing data or reason from the product: will 0.1 percent of users drive 50 percent of traffic? Will writes cluster in time? For each known or predictable hot key, name a mitigation (splitting, caching, dedicated replicas) and state whether it's in the initial design or deferred with a stated revisit condition.

**Step 5 — Name the query sharding breaks and the coping plan.**
Identify the one or two queries or transactions your choice makes hard, and write the plan explicitly. "Queries by email (not the partition key) become scatter-gather — we'll maintain a secondary email→user-ID lookup table and accept one extra hop." Or: "Transfers between two users' accounts are cross-shard — we'll use an outbox pattern with eventual consistency and an 'in progress' UI state instead of two-phase commit." Hiding the hard cases is how designs become incidents.

**Step 6 — Write the resharding runbook (sketch).**
Even a sketch beats nothing. Initial logical shard count? Trigger for adding physical nodes (e.g., any shard over 70 percent disk or 80 percent write capacity)? Migration procedure — double-write, background copy, cut-over? Owner, duration, rollback? The goal: resharding is a boring, rehearsed operation, not a heroic incident.

---

## Produce the artifact

```
SHARD SCHEME — [Product Name]
==============================

FORCING FUNCTION
  Peak write QPS (projected):     ___________
  Single-node write ceiling:      ___________
  Projected dataset size (3yr):   ___________
  Sharding justified because:     ___________

PARTITION KEY
  Chosen key:                     ___________
  Strategy (range/hash/c.hash):   ___________
  Justification:
    - Present in dominant query:  yes / no — [explain]
    - Load distribution:          [even / skewed — explain]
    - Rejected alternatives:
        Candidate: ___ — rejected because ___
        Candidate: ___ — rejected because ___

HOT-KEY / CELEBRITY RISK
  Known or predictable hot keys:  ___________
  Mitigation:                     ___________  (split / cache / replicate / detect+route)
  Revisit condition:              ___________  (e.g., "if any shard exceeds 2x avg write rate")

QUERY / TRANSACTION SHARDING BREAKS
  Hard query / txn:               ___________
  Coping plan:                    ___________  (scatter-gather / lookup table / outbox / denorm)
  Acceptable cost:                ___________  (latency, consistency model, extra hops)

RESHARDING RUNBOOK (sketch)
  Logical shard count (initial):  ___________
  Physical node count (initial):  ___________
  Trigger for adding nodes:       ___________  (e.g., "> 70% disk or > 80% write cap")
  Migration approach:             ___________  (double-write + background copy / logical shard move)
  Estimated migration time:       ___________
  Rollback plan:                  ___________
  Owner:                          ___________
```

Fill every field. Leave nothing as "TBD" unless you explicitly annotate it as a deferred decision with a named revisit condition. A shard scheme with three honest "we don't know yet, revisit at X" fields is more useful than one with seven optimistic assumptions.

---

## Pitfalls

**Pitfall 1: Choosing the key for today's data, not tomorrow's traffic.**
The tell: a hot shard appears within weeks of launch, carrying several times its neighbors' write load. The root cause is a key that looked uniform on the whiteboard but correlates with actual usage. Fix: before finalizing, model the distribution using product insight, not just data uniformity — "what do the top 0.1 percent of users do?" and "will writes cluster temporally or geographically?" If you can't answer, say so and set a revisit condition.

**Pitfall 2: Naive modulo hashing forces a full reshuffle on growth.**
The tell: adding one shard means a migration script that touches every row, takes days, needs a maintenance window, and has "restore from backup" as its rollback plan. Fix: over-provision logical shards at design time (e.g., 256 logical shards across 4 physical nodes) so adding a fifth node means moving logical shards, not recomputing every key assignment. Or adopt consistent hashing if you have the complexity budget.

**Pitfall 3: Ignoring celebrity keys until they cause an incident.**
The tell: a known-popular entity suddenly drives 10x traffic and its shard maxes out while the rest of the cluster idles. Fix: make celebrity identification part of the design. Ask "which entities will be wildly disproportionate?" and name a mitigation — even "monitor and apply key splitting when any key exceeds N percent of a shard's traffic." A named-but-unbuilt mitigation beats a gap you haven't thought about.

**Pitfall 4: Assuming cross-shard joins still work.**
The tell: a feature works perfectly against a single development database and breaks or silently returns incomplete results against the sharded cluster, because a join spans shards the engine can't see. Fix: after choosing the key, walk your five most critical queries and check each can be served from a single shard. For any that can't, decide the coping plan before launch, not during the outage.

**Pitfall 5: No resharding plan, so resharding never gets done.**
The tell: a shard has run hot for three months; everyone agrees something must change; but with no runbook and unknown risk, every attempt stalls and the system slowly degrades. Fix: write the runbook at design time and run one drill on staging before you're under pressure. The barrier to resharding falls dramatically once the team has done it in a low-stakes environment.

**Pitfall 6: Treating distributed transactions as a solved problem.**
The tell: the design says "we'll use distributed transactions to keep both shards consistent" without acknowledging the latency, coordination overhead, and failure modes. Fix: treat them as a last resort. First try redesigning the data model to co-locate transactional rows. If you can't, consider the outbox pattern, sagas, or explicit eventual consistency with compensating operations — and document which path you chose and why.

---

## Terms used

- **Partitioning:** Dividing a dataset into disjoint subsets (partitions) that are stored and managed independently, often on different machines. Sharding is partitioning for horizontal scale.
- **Sharding:** Horizontal partitioning of a database across multiple independent nodes, each holding a subset of the data. Each node (shard) acts as the primary for its subset.
- **Partition key (shard key):** The field or combination of fields used to determine which shard a given row belongs to. Every routing decision — for reads and writes — starts by reading the partition key.
- **Range partitioning:** A partitioning strategy where the key space is divided into contiguous ranges. Rows whose key falls within a range are co-located on one shard. Good for range scans; vulnerable to hot spots when writes concentrate at one end of the range.
- **Hash partitioning:** A partitioning strategy where a hash function is applied to the partition key and the result (often modulo the shard count) determines the target shard. Good for even distribution; resharding under naive modulo hashing requires moving almost all data.
- **Consistent hashing:** A hash-based partitioning strategy that arranges hash values on a ring and assigns nodes to arcs of that ring, so that adding or removing a node requires moving only a bounded fraction of data (roughly 1/N).
- **Hot key:** A partition key value that receives a disproportionately large share of reads or writes, causing the shard that holds it to become a bottleneck while other shards run lightly loaded.
- **Celebrity problem:** A specific instance of the hot-key problem where a single entity (a famous user, a trending item) generates traffic many orders of magnitude above the typical entity, overwhelming the shard that holds their data.
- **Cross-shard query:** A query that requires data from more than one shard, typically because the filter does not include the partition key. Executed as a scatter-gather: the query is sent to all shards in parallel and results are merged by the routing layer.
- **Distributed transaction:** A transaction that modifies data on more than one shard (or more than one independent database node). Requires a coordination protocol such as two-phase commit. Correct but slower and more fragile than single-shard transactions.
- **Rebalancing:** Moving data between shards to restore an even load distribution after skew develops. Can be triggered by adding or removing a physical node, or by detecting that one shard is significantly hotter than others.
- **Resharding:** Changing the sharding topology — the partition key, the strategy, or the shard count — requiring data to be migrated from one assignment to another. The most disruptive form of rebalancing.
- **Hot spot:** A shard (or a region of the key space in range partitioning) that receives a disproportionate share of traffic, leading to latency degradation or resource saturation on that node while the rest of the cluster is underutilized.

---

## Going deeper

**Read:**
- Chapter 6 of *Designing Data-Intensive Applications* (Kleppmann) is the canonical deep-dive on partitioning strategies, rebalancing algorithms, and the interaction between partitioning and secondary indexes. The treatment of consistent hashing and partition-aware secondary indexes is particularly valuable.
- The DynamoDB paper ("Dynamo: Amazon's Highly Available Key-Value Store") describes consistent hashing with virtual nodes in a production context, with the engineering rationale for virtual nodes explained clearly enough to inform your own designs.
- The Cassandra documentation on partition keys and clustering keys illustrates how range partitioning within a shard (via clustering columns) can coexist with hash-based sharding across nodes — even distribution *and* local range scans.

**Practice:**
- Take the social-feed system you've been designing across previous rungs and shard it by `user_id`. Write out the full shard-scheme block. Then introduce a celebrity with 10 million followers and walk through: where does their data live? What happens to that shard during a post event? Which mitigation would you apply?
- Model the resharding cost: with 8 shards on modulo-8 hashing growing to 16 shards, estimate the fraction of rows that must move. Then model the same growth with 256 logical shards across 8 physical nodes. The difference is instructive.
- Pick any query your sharded feed system needs — "get all posts by users I follow, sorted by time" — and trace it through the shard topology. Count the round-trips. Is it single-shard, scatter-gather, or something needing a secondary lookup service? This exercise builds the instinct for partition-key selection.

**Bridge to Rung 8:**
Sharding solves the data-scale problem but creates a new one: sharded writes often need side effects. When a user posts on shard 3, the post must fan out to followers on shards 1, 5, 7, and 11. Doing those writes synchronously in the request path is slow and fragile — one unavailable shard fails the whole post. The natural answer is to decouple the fan-out via a message queue: the write completes on shard 3, an event goes on a queue, and idempotent consumers fan out asynchronously. That decoupling — queues and idempotent consumers — is exactly what Rung 8 covers. The routing layer that directs traffic to the correct shard is also critical infrastructure in its own right: highly available, fast, topology-aware. It's a load-balancer-like component, and Rung 8's treatment of load balancers and the stateless app tier completes the picture of how sharded traffic is handled end to end.

---

## Check yourself

1. Your team proposes partitioning an events table by timestamp "because our dashboards query by date range." What goes wrong, and what would you ask before agreeing?
2. Why does going from 4 to 5 shards under naive modulo hashing move almost every row, while consistent hashing moves roughly 1/N of the data?
3. You shard by `user_id` with a perfectly uniform hash. A celebrity joins. Why does the hash not save you, and name two mitigations with the traffic pattern each suits.
4. A query filters on a column that is not the partition key. What does the system do, and what happens to internal query load as shard count grows?
5. What are the two main alternatives to a cross-shard join, and what does each one cost?

<details><summary>Answers</summary>

1. All current writes land on the shard holding "now" — a temporal hot spot — while cold shards idle. Ask whether range scans are truly the dominant access pattern and whether the key correlates with write activity; consider hashing on another key, or a compound scheme (hash across nodes, range within a shard).
2. Modulo hashing ties every row's placement to the shard count: changing `% 4` to `% 5` changes almost every row's assignment. Consistent hashing places keys on a ring; a new node takes over only part of one arc, so only that arc's rows (~1/N) move.
3. Hashing spreads *different* keys evenly, but all traffic for one key lands on one shard — one wildly hot key is a point load. Mitigations: split the key with suffixes (helps write-heavy fan-out), cache the hot partition or add replicas for that shard (helps read-heavy), detect-and-route for a known short list.
4. Scatter-gather: the query fans out to every shard in parallel and the routing layer merges results. Internal load multiplies by shard count — 16 shards at 100 QPS is 1,600 internal queries/second.
5. Application-side join (fetch from each shard, merge in memory — more network traffic, easy to get wrong) or denormalization (co-locate the joined data — more storage, more complex writes to keep copies in sync).

</details>

---

## TL;DR

- Shard only when the numbers force it: single-leader write ceiling or dataset size, not "we might get big."
- The partition key decides write distribution, read locality, join/transaction feasibility, and resharding cost — it's the most consequential choice in the design.
- Range partitioning: great range scans, hot-spot-prone (timestamp keys are the classic trap). Hash: even spread, but naive modulo makes resharding move nearly everything. Consistent hashing: ~1/N moves per node change, at higher complexity.
- Default trick: many fixed logical shards over few physical nodes — grow by moving whole logical shards.
- Uniform hashing does not prevent hot keys: one celebrity key still lands on one shard. Mitigate by splitting, caching, surgical replication, or detect-and-route — and plan it up front.
- Queries missing the partition key become scatter-gather; internal load multiplies by shard count.
- Cross-shard joins become app-side joins or denormalization; cross-shard transactions mean 2PC (slow, brittle) — prefer co-locating atomic operations, or use outbox/sagas.
- Name the query sharding breaks and your coping plan in writing, before launch.
- Write the resharding runbook at design time and drill it on staging; monitor per-shard hotness for early warning.
