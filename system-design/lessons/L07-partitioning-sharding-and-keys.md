# Rung 7 — Partitioning, Sharding, and the Keys That Decide Everything

> **The single most consequential choice in a sharded design**: the partition key determines where every row lives, how every query routes, and whether your system grows gracefully or collapses under one celebrity's traffic spike.

**Tier:** Advanced  ·  **Lesson handle:** A shard scheme for the growing product — partition key and strategy justified, hot-key/celebrity risk and a concrete mitigation, one query or transaction sharding makes hard plus your coping plan, and a resharding runbook for when a shard runs hot.

---

## Intuition

Picture a fulfillment company that started as a single warehouse on the edge of town. For years it worked fine: trucks pulled in, shelves were stocked, orders went out. Then the product took off. The warehouse maxed out its floor space. Forklifts started queuing three deep at the single loading dock. The inventory system — one server, one database — began returning errors at 2 a.m. on Black Friday.

So management opens regional warehouses. Philadelphia handles the Northeast. Dallas handles the South. Phoenix handles the West. They need exactly one thing before the first pallet moves: **a rule for which region holds which SKU**. That rule is the partition key.

Pick the rule carelessly and you get disaster. If you partition by "product category" and 70 percent of your sales are electronics, the Philadelphia warehouse overflows while Phoenix shelves gather dust. Workers in Philadelphia can't keep up; workers in Phoenix have nothing to do. The split helped the system in theory but made it worse in practice because the rule created an uneven load.

Pick it well and you get near-linear growth: add a warehouse, move a bounded slice of inventory, serve the same traffic across more hardware. The physical inventory never moves between warehouses unnecessarily — that would be expensive and error-prone — so you better get the rule right the first time, or be very deliberate about when and how you change it.

That is sharding. The warehouses are your database nodes. The SKUs are your rows. The partitioning rule is the key you choose. The rest of this lesson is about how to choose it, what happens when you choose wrong, and how to survive the resharding you will eventually need.

---

## What's actually happening

### Why sharding becomes necessary

Before sharding, you scale a single database vertically: you buy a bigger machine, more RAM, faster disks, more CPU cores. Vertical scaling is easy, cheap at first, and eventually hits a wall. The biggest available machine has a ceiling, and well before you hit that ceiling, the write throughput of a single leader becomes the constraint.

Replication (Rung 6) extends read capacity: you add followers and send reads to them. But writes still funnel to one leader. The moment your write rate — new orders, new messages, new events — saturates that leader's ability to fsync and replicate, you are stuck. A single leader in a well-tuned relational database might handle tens of thousands of writes per second. If your product is growing and you need to sustain hundreds of thousands, you have a problem replication alone can't fix.

Data volume is the other forcing function. Even if your write rate is modest, a table can grow to a size where indexes no longer fit in memory, every B-tree traversal requires disk seeks, and query latency climbs regardless of how many replicas you have. When a single machine can no longer hold the data you need to query quickly, you must split the data.

Sharding is the answer to both problems. You partition the dataset across multiple independent nodes — each node owns a subset — so writes distribute across leaders and no single machine holds the entire table.

### The partition key is the most consequential design choice

Every row in a sharded system lives on exactly one shard. Which shard? Whatever the partition key says. When a write arrives, the routing layer inspects the partition key value in that write, applies the partitioning strategy to determine the target shard, and sends the write there. When a read arrives, the same logic routes it — or, if the read doesn't include the partition key, the system must fan out to all shards and merge the results.

This means the partition key controls:

- **Write distribution.** If many writes share the same key value — or values that hash to the same shard — one shard does all the work while others idle.
- **Read locality.** Queries that filter on the partition key go to exactly one shard. Queries that don't must scatter-gather.
- **Join and transaction feasibility.** If two rows that participate in the same join or transaction live on different shards, executing that join or transaction requires coordination across machines, which is slow and complex, or you push it into application logic.
- **Resharding cost.** Some strategies make it cheap to add a shard; others require moving nearly every row.

There is no universally correct partition key. There is only the partition key that fits your dominant access patterns, distributes load evenly given your expected data distribution, and doesn't make your most critical transactions impossible.

### Range partitioning: good scans, bad hot spots

In range partitioning, you divide the key space into contiguous ranges and assign each range to a shard. If your key is a user ID from 1 to 100 million, shard A might hold 1–25 million, shard B holds 25–50 million, and so on. If your key is a timestamp, shard A might hold all events from January, shard B from February, and so on.

Range partitioning has one major virtue: **range queries are efficient**. If you want all events from the last 24 hours, you go to the shard that holds recent timestamps and do a single sequential scan. The data you need is co-located on one node. Scans within a range never have to cross shard boundaries.

The danger is **hot spots**. If your key correlates with activity, you get skew. Partitioning by timestamp is the classic trap: all current writes go to the shard holding "now," which becomes the hot shard. Every new row is a write to that one node. The other shards, holding last month's data, get reads but few writes. The hot shard becomes the system's bottleneck even though you have plenty of spare capacity sitting on cold shards.

Range partitioning is appropriate when you have genuine range query requirements and your key doesn't correlate with write activity — or when you can choose a key that avoids temporal clustering.

### Hash partitioning: even spread, painful resharding

In hash partitioning, you apply a hash function to the partition key and take the result modulo the number of shards. Row 1234 with `hash(1234) % 4 = 2` goes to shard 2. Row 5678 with `hash(5678) % 4 = 1` goes to shard 1.

A good hash function distributes values uniformly. If your keys themselves are skewed — most users have IDs in a certain range — the hash flattens that skew and spreads load evenly. That's the big advantage.

The problem is **naive resharding**. When you change the number of shards from 4 to 5, the formula changes from `% 4` to `% 5`, and almost every row hashes to a different shard. A row that lived on shard 2 now lives on shard 3. To migrate to the new topology, you must move nearly the entire dataset — every row, every table, every index. This is a massive, risky, traffic-interrupting operation. You can mitigate it with careful planning (more on that below), but naive modulo hashing makes resharding genuinely painful.

### Consistent hashing: bounded resharding, more complexity

Consistent hashing was designed specifically to limit resharding cost. The idea: arrange all possible hash values on a circle (a ring). Nodes own arcs of the ring. A key is assigned to the node whose arc begins at or after the key's position on the ring (going clockwise, say).

When you add a new node, you insert it into the ring and it takes over part of an existing node's arc. Only the rows that were on that arc need to move — roughly `1/N` of the data, where N is the number of nodes you had before. When you remove a node, its arc is absorbed by a neighbor and only that arc's data moves. The rest of the dataset stays put.

This bounded migration property makes consistent hashing attractive for large systems that need to grow incrementally without full reshuffles. The tradeoff is complexity: you need to implement the ring, handle the arc assignments, replicate across virtual nodes to keep the load distribution even (most real implementations use multiple virtual nodes per physical node to smooth out the stochastic arc assignments), and reason about what happens when a node fails mid-migration.

Consistent hashing is not always necessary. Many well-designed systems use fixed hash partitioning with a large number of fixed shards (say, 1024 logical shards distributed across physical nodes), which lets them rebalance by moving whole logical shards rather than row by row — at the cost of choosing a large-enough fixed shard count upfront that they won't need to change it.

### Hot keys and the celebrity problem

Hash partitioning distributes key values evenly, but it distributes **rows** evenly only if each key value maps to a bounded number of rows. When one key maps to an enormous number of rows — or when one key receives a disproportionate share of requests — you get a hot key and the shard holding it becomes a hot spot regardless of your partitioning strategy.

The celebrity problem is the textbook case. Suppose you're building a social network sharded by `user_id`. Your partition key is `user_id`, and 99.9 percent of users generate modest traffic. Then a user with 50 million followers joins the platform. Every time that user posts, a massive fan-out of reads and writes hits the shard holding their data. The hash is perfectly uniform across all other users, but this one user creates a point load that a single shard can't absorb.

Common mitigations:

**Split the hot key.** Append a suffix to the key — instead of storing all data under `user:celebrity_id`, scatter it across `user:celebrity_id:0`, `user:celebrity_id:1`, ..., `user:celebrity_id:N`. Reads fan out across N shards and aggregate. Writes spread across N shards. This adds complexity at the application layer but genuinely distributes load.

**Cache the hot partition.** Put an in-process or dedicated cache (Rung 5) in front of the shard holding the hot key. Most reads are served from cache; the shard sees only cache misses. For read-heavy celebrity data this is often sufficient. It doesn't help write-heavy hot keys, but many celebrity-style access patterns are read-dominated after an initial fan-out write.

**Replicate the hot shard.** For read-heavy hot keys you can add additional read replicas specifically for the affected shard. This is just Rung 6 replication applied surgically to the hot partition rather than the whole system.

**Detect and route at the application layer.** Maintain a short list of known hot keys and route them through special handling — dedicated nodes, in-memory data structures, purpose-built caches. This is operational overhead but effective for predictable cases (a handful of celebrities, a handful of trending items).

Hot keys are not hypothetical. Nearly every sharded system at scale encounters them. Planning for them before you're paged at 3 a.m. is not premature optimization — it's a necessary part of the sharding design.

### The cost: cross-shard queries, distributed transactions, and the joins that become app work

Sharding distributes data to buy scale. The bill comes due when your queries and transactions need data that doesn't live on one shard.

**Cross-shard queries.** A query with a WHERE clause on the partition key routes to exactly one shard. A query without the partition key in the filter must go to all shards — a scatter-gather fan-out. Every shard processes the query in parallel and returns results; the routing layer merges and sorts them. This works but it is slower than a single-shard query (you pay network round-trips to every shard) and it means your query load multiplies by the shard count. A system with 16 shards and a 100 QPS scatter-gather query is really running 1600 queries per second internally. Plan for this.

**Joins across shards.** A relational join between two tables that are sharded differently — or where joined rows live on different shards — cannot be executed at the database layer. The database engine sees only the data on its own shard. You have two options: execute the join in application code (fetch from both shards, join in memory) or denormalize the data so that the joined information is co-located on the same shard as its parent. Neither option is free. Application-side joins increase network traffic and are easy to get wrong. Denormalization bloats storage and complicates writes.

**Distributed transactions.** A transaction that modifies rows on two different shards requires a distributed transaction protocol — two-phase commit or a variant. Two-phase commit works, but it is slow (multiple round-trips to coordinate lock acquisition and commit), brittle (a coordinator failure can leave participants in an uncertain state), and scales poorly. Most sharded systems avoid distributed transactions by designing the data model so that operations that need to be atomic land on the same shard. When that's impossible, they use compensating transactions, sagas, or accept that certain operations are eventually consistent.

The honest framing: sharding is not a drop-in upgrade. It changes what your system can and cannot do easily. You're trading cross-shard flexibility for single-shard throughput and capacity. Make that trade consciously. Identify the queries and transactions that sharding breaks, decide how you'll cope, and document those decisions.

### Resharding: plan for it now

You will pick the wrong shard count or the wrong partition key eventually. Traffic patterns change, data distributions shift, celebrity keys emerge, a product launch moves the hottest partition. Resharding — migrating from one shard topology to another — is expensive and risky, and the systems that handle it smoothly are the ones that planned for it from day one.

A few principles:

**Logical shards vs physical nodes.** Rather than mapping one shard directly to one machine, create more logical shards than you have physical nodes and distribute logical shards across nodes. When you need to grow, you move logical shards to a new node without touching the partitioning logic. This decouples the partitioning key from the hardware layout and makes incremental growth much cheaper.

**Double-write migration.** When you must change the partition key or strategy, a common approach is to write to both the old and new shard layouts simultaneously while a background job migrates existing data. Once migration is complete and verified, you cut reads over to the new layout and stop writing to the old. This requires careful bookkeeping about which rows have been migrated, but it lets you migrate without a maintenance window.

**Monitoring shard hotness.** Instrument each shard's write rate, read rate, storage usage, and latency. Set alerts when any shard deviates significantly from the average — that deviation is your early warning signal that resharding or hot-key mitigation is needed. The worst time to discover a hot shard is during an incident.

**Test the resharding procedure.** Resharding should be a documented, tested runbook, not something you figure out on the day you need it. Run a drill on staging. Know how long it takes. Know what the traffic impact is. Know the rollback procedure.

---

## The workflow (copy this)

**Step 1 — Confirm sharding is forced by the numbers.**
Revisit your back-of-envelope from Rung 2. What is your peak write QPS? What is your projected dataset size in one and three years? If a single well-tuned machine with replication handles both, sharding is premature. Sharding introduces complexity that isn't worth it until vertical scaling and replication are genuinely insufficient. Be specific: "We project 80,000 writes/second at peak year-two load, and a single leader saturates at roughly 20,000 writes/second" is a concrete reason to shard. "We might get big" is not.

**Step 2 — Enumerate candidate partition keys.**
List three to five candidate keys. For each, ask: Is this key present in my most frequent queries? If not, every query is a scatter-gather. Does the key distribute load evenly given my expected data distribution? Are there known skew cases (celebrity users, trending items, temporal clustering)? Does the key stay stable — rows won't need to move because the key changed? Write down your candidates with a brief annotation for each.

**Step 3 — Pick the key and strategy.**
Choose the candidate key that satisfies the dominant query pattern and distributes load most evenly. Pair it with a strategy: range if you have genuine range-scan requirements and can avoid temporal hot spots; hash if you need maximum uniformity and can live with the resharding complexity; consistent hashing if you expect frequent incremental growth and can absorb the implementation overhead. Document the rationale — not just what you chose, but why you rejected the alternatives.

**Step 4 — Check load distribution and hot keys.**
Model the expected distribution of your key values. If you have existing data, analyze it. If you don't, reason about the product: will 0.1 percent of users drive 50 percent of the traffic? Will writes cluster in time? Identify any known or predictable hot keys. For each, name a mitigation (key splitting, caching, dedicated replicas) and state whether that mitigation is in scope for the initial design or deferred to a stated revisit condition.

**Step 5 — Name the query sharding breaks and the coping plan.**
Identify the one or two queries or transactions that your partitioning choice makes hard. "Queries by email address (not the partition key) become scatter-gather — we'll maintain a secondary lookup table mapping email to user ID on a separate service, and accept a single extra hop." Or: "Transfers between two users' accounts are now cross-shard — we'll use an outbox pattern with eventual consistency and surface an 'in progress' state in the UI rather than two-phase commit." Write this down explicitly. Hiding the hard cases is how designs become incidents.

**Step 6 — Write the resharding runbook (sketch).**
Even a brief sketch is better than nothing. How many logical shards will you create initially? What is the trigger condition for adding physical nodes (e.g., any shard exceeds 70 percent disk utilization or 80 percent of write capacity)? What is the migration procedure — double-write, background copy, cut-over? Who owns this operation and how long does it take? What is the rollback plan? The goal is that resharding is a boring, rehearsed operation, not a heroic incident.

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
The tell: a hot shard appears within weeks or months of launch, carrying several times the write load of its neighbors. The symptom is real — latency spikes on one shard, CPU pinned on one node — but the root cause is a partition key that looked uniform on the whiteboard but correlates with actual usage patterns. Fix: before finalizing the key, model the expected distribution using product insight, not just data uniformity. Ask "what is the access pattern of the top 0.1 percent of our users?" and "will writes cluster temporally or geographically?" If you can't answer those questions, say so explicitly and plan a revisit condition.

**Pitfall 2: Naive modulo hashing forces a full reshuffle on growth.**
The tell: you need to add a shard because you're hitting capacity, and your migration script touches every row in the database. The migration takes days, requires a maintenance window, and has a rollback plan that amounts to "restore from backup." Fix: over-provision logical shards at design time (e.g., 256 logical shards across 4 physical nodes) so that adding a fifth physical node means moving logical shards, not recomputing key assignments for every row. Alternatively, adopt consistent hashing if your system already has the infrastructure complexity budget for it.

**Pitfall 3: Ignoring celebrity keys until they cause an incident.**
The tell: a known-popular entity (a famous user, a trending item, a high-value account) suddenly drives 10x normal traffic and the shard holding it maxes out while the rest of the cluster is idle. Fix: make celebrity-key identification part of the sharding design, not an afterthought. Explicitly ask "which entities are likely to be wildly disproportionate in traffic?" and name a mitigation — even if that mitigation is "monitor and apply key splitting when any key exceeds N percent of a shard's traffic." A named mitigation you haven't built yet is better than a gap you haven't thought about.

**Pitfall 4: Assuming cross-shard joins still work.**
The tell: a feature works perfectly in development against a single database and breaks or degrades severely in production against the sharded cluster. The root cause is a join or subquery that the database engine can no longer execute because the joined tables live on different shards — the routing layer returns an error or the application silently returns incomplete results. Fix: after choosing your partition key, walk through your five most critical queries and explicitly check whether each one can be served from a single shard. For any query that can't, decide the coping plan before launch, not during the outage.

**Pitfall 5: No resharding plan, so resharding never gets done.**
The tell: a shard has been running hot for three months. Engineers know it. Everyone agrees something has to change. But there's no runbook, no one knows how long it will take, and the risk of breaking something stops every attempt before it starts. The system slowly degrades. Fix: write the resharding runbook at design time, even if it's a sketch. Run one resharding drill on staging before the system is under pressure. The psychological and operational barrier to resharding falls dramatically when the team has done it once in a low-stakes environment.

**Pitfall 6: Treating distributed transactions as a solved problem.**
The tell: the design specifies "we'll use distributed transactions to keep both shards consistent" without acknowledging the latency, coordination overhead, and failure modes. Fix: treat distributed transactions as a last resort. Ask whether you can redesign the data model to put the transactional rows on the same shard. If you can't, consider the outbox pattern, sagas, or explicit eventual consistency with compensating operations. Document which path you've chosen and why. Distributed transactions work, but they are slower and more operationally complex than same-shard transactions, and they should be a deliberate choice, not a default.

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
- Chapter 6 of *Designing Data-Intensive Applications* (Kleppmann) is the canonical deep-dive on partitioning strategies, rebalancing algorithms, and the interaction between partitioning and secondary indexes. Read it alongside this lesson; the treatment of consistent hashing and the discussion of partition-aware secondary indexes are particularly valuable.
- The DynamoDB paper ("Dynamo: Amazon's Highly Available Key-Value Store") describes consistent hashing with virtual nodes in a production context. The engineering rationale for virtual nodes is explained clearly enough to inform your own designs.
- The Cassandra documentation on partition keys and clustering keys illustrates how range partitioning within a shard (via clustering columns) can coexist with hash-based sharding across nodes — a pattern that gives you both even distribution and local range scans.

**Practice:**
- Take the social-feed system you've been designing across previous rungs and shard it by `user_id`. Write out the full shard-scheme block for that system. Then introduce a celebrity user with 10 million followers and walk through: where does their data live? What happens to that shard during a post event? Which mitigation would you apply?
- Model the resharding cost: if you have 8 shards using modulo-8 hashing and you want to grow to 16 shards, estimate what fraction of rows must move. Then model the same growth with 256 logical shards distributed across 8 physical nodes and estimate what moves. The difference is instructive.
- Pick any query your sharded feed system needs — "get all posts by users I follow, sorted by time" — and trace it through the shard topology. Count the shard round-trips. Identify whether it's a single-shard read, a scatter-gather, or something that requires a secondary lookup service. This exercise builds the instinct for partition-key selection.

**Bridge to Rung 8:**
Sharding solves the data-scale problem, but it creates a new one: sharded writes often need side effects. When a user posts on shard 3, that post must fan out to followers who are on shards 1, 5, 7, and 11. Executing all those writes synchronously in the request path is slow and fragile — if any one shard is temporarily unavailable, the whole post fails. The natural answer is to decouple the fan-out via a message queue: the post write completes on shard 3, an event goes on a queue, and idempotent consumers fan out the notifications asynchronously. That decoupling — queues and idempotent consumers — is exactly what Rung 8 covers. Additionally, the routing layer that directs reads and writes to the correct shard is itself a critical piece of infrastructure: it must be highly available, fast, and aware of your shard topology. That routing layer is a load-balancer-like component, and Rung 8's treatment of load balancers and the stateless app tier completes the picture of how sharded traffic gets handled end to end.
