# L05: Persistence II — NoSQL, Caching, and the Data Layer

By the end of L4 you could design a normalized relational schema, write real SQL, read a query plan, and reason about transactions and isolation. That is a genuine skill, and also a trap: once you're fluent in the relational model, everything looks like a table with foreign keys. This level is the corrective. L4 asked "how do I model this domain so facts are stored once and never contradict themselves?" This level asks "how do I store this data so the specific way I'm going to read it is fast, at the scale I actually need?" Those are not the same question, and sometimes the answers point in opposite directions. The second half of the level, caching, is the same shift applied one layer up: instead of asking "where is the true value of this data," you ask "where does the *reader* need a copy of it to be fast enough," and you accept everything that comes with keeping a copy — when it goes stale, and what breaks when it does.

This level sets up L6 for a specific reason: your data now lives in several places — a primary store, maybe a document store, almost certainly a cache — and before you can reason about who's allowed to touch it, you need to know where "it" actually lives and how fresh each copy is. You can't design an authorization boundary around data whose location and staleness you can't describe.

## Why not always relational: access-pattern-driven storage

The relational model earns its keep by making illegal states unrepresentable and by giving you a general-purpose query language that can answer questions you didn't anticipate at design time. That generality has a cost: a relational engine keeps multiple access paths viable — indexes, query planning, join machinery, a lock manager arbitrating it all under concurrent writes. If you know in advance, with high confidence, that 95% of your traffic against a piece of data is one specific shape of read — "give me this session by its token," "give me this user's timeline," "give me the current price of this SKU" — you can often build a much simpler, much faster store that does *only* that one thing extremely well.

This is the core reframe of the level: **stop asking "what is the correct normalized shape of this data" and start asking "what does the code that reads this data actually ask for, and how often."** An engineer who has internalized this doesn't reach for a NoSQL store because it's fashionable or because "it scales" (a phrase that means nothing without a specific bottleneck named); they reach for it because a concrete access pattern — very high read volume against a single key, no cross-entity joins, a write rate that would create lock contention on a hot row, a document with a genuinely variable shape — matches that engine's internal design. The skill is diagnostic, not doctrinal. Most systems still want a relational core; the point is knowing precisely when and why to route around it.

## The NoSQL families

"NoSQL" is not one thing. It's an umbrella over at least four distinct engineering approaches that share only the property of relaxing some part of the relational model. The family names matter less than what internal design each one optimizes for — that's what tells you when to reach for it.

**Key-value stores** (Redis, DynamoDB in its simplest usage, Memcached) are the simplest possible database: a giant hash map on a server (or sharded across many) — set a value at a key, get it back. No query language, no schema, no joins: you either know the key or you don't. In exchange you get extreme speed, because there is almost nothing for the engine to do besides a hash lookup — no planner, no range locking, often no disk I/O at all if it's in-memory. Reach for one when your access pattern really is "give me the value at this key," full stop. Sessions, feature flags, rate-limiter counters, and — as you'll see below — caches are the canonical uses. The pitfall is making a key-value store do relational things: querying by a value instead of a key, or modeling relationships between keys, forces you to either scan everything (destroying the whole point) or build your own secondary indexing scheme, badly.

**Document stores** (MongoDB, DynamoDB used richly, Couchbase) store self-contained, semi-structured documents — usually JSON-like — addressed by a key but queryable on their internal fields, with no requirement that every document in a collection share a shape. Reach for one when your data naturally nests (an order with embedded line items, a profile with variable optional fields, a CMS record whose fields differ by content type) and you almost always read the whole nested object together. Embedding line items inside the order means one read gets everything, instead of an order query plus an N+1 fan-out into a line-items table. The tradeoff is real: documents duplicate data across records (the same product name embedded in a hundred orders), so an update that would be one row relationally becomes an update-many across documents — you've traded write-side complexity and storage for read-side speed. The common pitfall is using a document store the way people learn a relational one — normalizing into many small documents and joining them in application code — which throws away the store's advantage while keeping its disadvantages (weaker cross-document transactions, a less mature query optimizer).

**Wide-column stores** (Cassandra, HBase, Bigtable) are built for one problem: enormous write and data volume spread across many machines, with querying limited to the ways you explicitly planned for. Rows are grouped by a partition key that determines which node owns them; within a partition, columns are stored sorted by a clustering key. "Give me this partition, in this order" is blazing fast; "filter by some arbitrary other column" usually isn't possible without a full scan or a separately maintained index table. Reach for one when a write-heavy workload would flatten a single relational primary (time-series sensor data, event logs, messaging history), you know your access patterns in advance, and you're willing to design a physical table per query. The classic pitfall: discovering, after the schema is full of data, that the query you actually need in production wasn't the one you designed the partition key around — and there's no ad hoc join or index to bail you out.

**Graph stores** (Neo4j, Amazon Neptune) store data as nodes and typed, directed edges, built so that traversing relationships — "friends of friends of friends," "which suppliers, three hops out, touch this shipment" — is a constant-cost hop per edge instead of a join whose cost explodes with depth. A relational database can express a graph (an edges table with two foreign keys), but a multi-hop traversal in SQL means a self-join per hop, which gets ugly and slow fast. Reach for one when the business question is about relationship depth or shape — recommendation engines, fraud rings, permission-inheritance graphs. The pitfall is reaching for one when the real query is a one- or two-level lookup that a foreign key and an index answer just fine; graph stores earn their keep at traversal depth, not at simple relationships.

The senior habit across all four families: name the actual query first, in plain English, before naming the technology. "I need the current inventory count for this SKU, read ten thousand times a second, updated far less often" points somewhere specific. If you can't state the dominant access pattern in one sentence, you're not ready to pick a store.

```mermaid
flowchart TD
    A[Name the dominant access pattern] --> B{Always look up<br/>by a known key?}
    B -- Yes --> KV[Key-value store<br/>sessions, flags, counters, caches]
    B -- No --> C{Read one nested object<br/>whole, variable shape?}
    C -- Yes --> DOC[Document store<br/>orders + line items, CMS records]
    C -- No --> D{Massive write volume,<br/>queries known in advance?}
    D -- Yes --> WC[Wide-column store<br/>time-series, event logs]
    D -- No --> E{Question is about<br/>multi-hop relationships?}
    E -- Yes --> G[Graph store<br/>fraud rings, recommendations]
    E -- No --> R[Stay relational]
```

**Pick the store whose internal design matches the one access pattern you can name — and default to relational when you can't.**

> **Common misconception:** "NoSQL is the scalable choice, relational is the legacy choice." Neither is true. Each NoSQL family trades away generality for one specific strength, and a relational database with read replicas and good indexes scales further than most systems ever need. You choose a family because a named access pattern demands it, not because of scale in the abstract.

## Modeling around queries vs. modeling entities — single-table design

This is the conceptual heart of the NoSQL mindset, because it inverts the L4 habit directly. In the relational world, you model your *entities* — a User, an Order, a Product — as normalized tables, and let SQL's join engine assemble whatever view a query needs at read time. The entity model is primary; the query is secondary and can change freely, because the join engine will always figure out how to answer it (perhaps slowly, but correctly).

In most NoSQL systems — most explicit in DynamoDB's "single-table design" philosophy, but the same instinct runs through document and wide-column modeling — you flip that priority. You start by listing every access pattern the application needs ("get user by id," "get all orders for a user, most recent first," "get an order with its line items in one read") and design the storage shape, including denormalized copies and precomputed aggregates, so each pattern is a single direct lookup with no join. Single-table design takes this to its logical extreme: every entity type goes in one physical table, with composite partition/sort keys arranged so related items — a user and all their orders — land next to each other and can be fetched in one range query, at the cost of a schema that looks bewildering to a relational eye.

The honest tradeoff: query-first modeling gives you predictable, fast performance at scale because joins and scatter-gather are gone from the hot path, but it costs flexibility. An access pattern you didn't anticipate is often expensive or impossible to bolt on later without reshaping and rewriting stored data, whereas a relational schema with reasonable indexes can usually answer a brand-new question with a brand-new query. This is why query-first design should follow from a genuinely stable, well-understood set of access patterns — a system whose read shapes are still being discovered is a bad candidate for single-table design and a good candidate for staying relational a while longer.

## CAP theorem and PACELC

The CAP theorem states a fact that's easy to state and easy to misuse: when a network partition happens — some nodes can't talk to others — a distributed store has to choose between **Consistency** (every node that answers a read returns the latest write) and **Availability** (every request gets *some* response, even if stale). You cannot have both during a partition: guaranteeing every read sees the latest write means refusing to answer on any node that might be behind, and guaranteeing every request an answer means letting some nodes answer with what they currently have.

> **Common misconception:** CAP is not a permanent three-way identity you pick once ("we're an AP system"). It describes behavior *specifically during a partition* — for most systems a rare, short-lived event. The tradeoff you live with every day is the other one, which is why PACELC exists.

**PACELC** is the more useful everyday framing: during a **P**artition, choose **A**vailability or **C**onsistency (the CAP tradeoff) — **E**lse, in normal operation, choose between **L**atency and **C**onsistency. The second half is where you actually live: even with no partition at all, a strongly consistent read (guaranteed to reflect the very latest write, possibly requiring a leader far away or a majority-quorum round trip) costs latency, and the lowest-latency read accepts possibly-stale replica data. Every distributed system makes this latency/consistency call constantly, not just during outages, and naming which side a given read path is on is a real, testable skill.

Practically: know, for any given read, whether it's allowed to be stale, and by how much. A "show my order confirmation" read right after the write cannot tolerate staleness — the user will see their own action vanish. A "show trending posts" read can be seconds or minutes stale without anyone caring. Conflating the two is how you either over-engineer a stats dashboard to be strongly consistent (paying latency and cost nobody needed) or under-engineer a payment confirmation to be eventually consistent (showing a user a contradictory state right after they acted).

## Consistency models

"Consistency" is not binary; it's a spectrum of specific, nameable guarantees, and you should be able to place any read path on it.

**Strong consistency** means every read, from any node, reflects the most recent completed write — the guarantee a single-node relational database gives you for free, and the one distributed systems pay real latency and availability cost to preserve.

**Eventual consistency** means that if writes stop, all replicas will *eventually* converge, but there is a window — sometimes milliseconds, sometimes much longer under load — during which different reads can return different, stale answers. This is not a defect to apologize for; it's a deliberate trade for availability and lower latency, and the discipline is designing for the visible window rather than pretending it doesn't exist (a spinner, an optimistic local update, a "your comment may take a moment to appear" note).

**Read-your-writes consistency** is a narrower, very practical guarantee: a specific client always sees its own writes in its own subsequent reads, even if other clients might still see stale data. Usually implemented by routing a client's reads to the primary (or a caught-up replica) for a window after that client writes, it solves the most visible failure of eventual consistency: a user updates their profile picture, refreshes, and sees the old one because the read landed on a lagging replica.

**Monotonic reads** guarantees that once a client has seen a value, it will never see an *older* value on a subsequent read — reads only move forward in time from that client's perspective, even across inconsistently-lagged replicas. Without it you get the genuinely disorienting bug where a user's new comment appears, then vanishes on refresh, because the second read landed on a more-behind replica than the first.

These names matter because they're the vocabulary for specifying a requirement precisely. "This read path needs read-your-writes, but the public activity feed only needs eventual consistency" is a design decision you can implement and test; "this needs to be consistent" is not.

## BASE vs. ACID

L4 taught you ACID: Atomicity, Consistency, Isolation, Durability — all-or-nothing correctness under concurrent access and crashes. **BASE** is the intentionally looser counterpart describing how many NoSQL systems behave: **B**asically **A**vailable (the system prioritizes responding over always being perfectly correct), **S**oft state (stored state may change over time even without new input, as replicas converge), **E**ventually consistent (the model above).

BASE is not "ACID but worse" — it's a different, equally legitimate design point for a different problem shape. A banking ledger wants ACID because an inconsistent intermediate state is a correctness catastrophe. A "likes" counter can be BASE, because a count briefly off by a few is invisible to everyone, and the availability and horizontal write throughput bought in exchange is worth far more than perfect real-time accuracy. The staff-level judgment is matching the guarantee to the actual cost of being wrong — not defaulting to the strongest guarantee everywhere, which quietly taxes the whole system's latency and availability for correctness nobody needed.

## Caching as an architectural tool

Caching is arguably the single highest-leverage performance technique available to a backend engineer, and it deserves to be understood as an architectural decision, not a bolt-on you sprinkle in when something's slow. The idea is simple: keep a copy of data somewhere closer to (or cheaper to reach from) the reader than its source of truth, so most reads never pay the cost of the real store. The entire difficulty, without exception, is knowing when that copy has gone stale and what to do about it — which is why "there are only two hard things in computer science: cache invalidation and naming things" is funny because it's true.

**Where a cache lives** determines its tradeoffs. An **in-process cache** (a hash map in your application's own memory) is the fastest option — no network hop — but it's local to one instance: with multiple instances behind a load balancer, each has its own copy that can disagree, and the cache vanishes on every restart. A **distributed cache** (Redis, Memcached) is its own shared service, so all instances see the same value and it survives app restarts — at the cost of a network round trip per lookup, still vastly cheaper than a database round trip but not free. A **CDN edge cache** pushes content (typically static assets, increasingly full API responses) to servers physically near the end user, cutting network latency itself — the right tool when the audience is geographically distributed and the content is public, not personalized, and safe to serve slightly stale.

## Caching strategies

The strategy is *how* the cache gets populated and kept in sync with the source of truth.

**Cache-aside (lazy loading)** is the most common pattern by far: on a read, the application checks the cache; on a hit, return the cached value; on a miss, read the database, write the result into the cache, return it. The application owns the caching logic explicitly. Its weakness: the first request after a miss (or after each TTL expiry) pays full database latency, and — more dangerously at scale — if a popular key expires and many concurrent requests miss at once, they can all hit the database simultaneously. That's the cache stampede described below.

```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant DB
    App->>Cache: GET key
    alt Hit
        Cache-->>App: value
    else Miss
        Cache-->>App: (nothing)
        App->>DB: SELECT ...
        DB-->>App: value
        App->>Cache: SET key value (TTL)
        App->>App: return value
    end
```

**Cache-aside in one picture: the app owns both the miss path and the population step — which is also why a mass expiry sends every concurrent miss straight to the database.**

**Read-through** moves that same logic behind the cache itself: the application only talks to the cache, and the cache — via a configured loader — goes to the database on a miss and populates itself, transparently. The behavior is similar to cache-aside, but the miss path lives in the caching layer instead of scattered through application code, which is cleaner when your caching library supports it well.

**Write-through** writes to the cache and the database together, synchronously, as one operation, so the cache is never stale immediately after a write. You buy strong cache freshness at the cost of write latency (every write is now two writes) plus complexity around what happens if one write succeeds and the other fails.

**Write-behind (write-back)** writes to the cache and returns immediately, then asynchronously flushes to the database later, often batched. Very fast writes, and coalescing many changes into fewer database round trips can cut write load significantly — but it introduces genuine durability risk: if the cache crashes before the flush, that write is gone. It's chosen deliberately for high-write-volume scenarios that can tolerate the risk (analytics counters, non-critical activity logs) — never as a default.

| Strategy | Who handles misses/writes | Buys you | Costs you |
|---|---|---|---|
| Cache-aside | App code, on read miss | Simplicity, ubiquity | Miss latency; stampede risk |
| Read-through | Cache's loader, on read miss | Miss logic centralized | Needs library support |
| Write-through | App writes both, synchronously | Cache never stale after write | Every write pays double |
| Write-behind | Cache flushes async | Fast writes, batched DB load | Lost writes if cache dies first |

## TTL and eviction

A **TTL (time to live)** is the simplest invalidation mechanism: every cached entry gets an expiry duration, after which it's considered stale and is evicted or refreshed on next access. It's blunt — it doesn't know whether the underlying data actually changed, it just guesses by time — but it's simple, requires no coordination with writers, and bounds worst-case staleness to a window you can name and reason about, which is often good enough.

Separately from expiry, a cache with finite memory needs an **eviction policy** for when it's full. **LRU (Least Recently Used)** evicts whatever hasn't been accessed longest, on the intuition that recent access predicts near-future access — a good general-purpose default. **LFU (Least Frequently Used)** evicts whatever has the fewest total accesses, which can beat LRU when a stable set of genuinely hot keys should never be evicted even if untouched for a few seconds — but which can get stuck favoring old popular items that are no longer relevant ("frequency inertia"). The practical takeaway is knowing this choice exists and that your caching layer's default might not match your access pattern; the tuning is usually a config knob, not something you implement.

## The invalidation problem, and cache failure modes

Every strategy above eventually hits the same question: when the source of truth changes, how does the cache find out? TTL-based expiry is invalidation by not really solving the problem — you wait it out and accept staleness up to the TTL window. Explicit invalidation — deleting or updating the cache entry as part of the write path — gives tighter freshness but means two places must be kept in sync on every write, and missing one (a write path that forgets to invalidate, a secondary system writing to the database directly) produces a cache that's silently, indefinitely wrong until the TTL saves you or nobody notices. No invalidation strategy is free; the choice is which cost you'd rather pay: staleness up to a bounded window, or the engineering discipline of never missing an invalidation call.

> **Common misconception:** "We invalidate on write, so the cache is always correct." Explicit invalidation is only as good as its worst code path. Any writer that bypasses it — a migration script, an admin tool, a second service writing to the same database — leaves the cache wrong with no expiry to save you. This is why explicit invalidation is almost always paired with a TTL as a backstop.

At scale, caching introduces its own named failure modes, and you should recognize each on sight:

**Stale reads** are the base case: an entry hasn't been invalidated or expired yet, and a reader gets an answer that's no longer true. Sometimes harmless, sometimes a real bug, depending on the consistency requirement of that specific read.

**Thundering herd / cache stampede**: a single popular key expires (or the cache restarts empty) and a large number of concurrent requests miss at the same moment — under naive cache-aside, every one independently hits the database to recompute the same value, which can be enough concurrent load to take the database down even though load was fine a moment before. Standard mitigations: a lock (or "single-flight" pattern) so one request recomputes while the rest wait and share the result; randomized TTL jitter so many keys don't expire in the same instant; or proactively recomputing a popular key slightly before expiry so it never goes cold.

**Cache penetration** is related but distinct: requests for keys that genuinely don't exist in the database (typos, a scraper probing IDs, an attacker) always miss the cache — there's nothing valid to cache — and hit the database every time, a repeatable way to generate load with zero caching benefit. The fix: cache the *negative* result ("this key does not exist") for a short TTL, or front the lookup with a bloom filter that can cheaply say "definitely not present" without touching the database at all.

**Hot key**: one key is so disproportionately popular that even a working, correctly-invalidated cache is overwhelmed, because most distributed caches partition keys across nodes and can't spread the load for one key. The fix: add local in-process caching of that specific hot value, or deliberately replicate the key across multiple cache nodes and load-balance reads across the copies.

The unifying instinct: caching failure modes look like database failure modes (spikes, timeouts, overload) but the cause is upstream, in the cache layer — so debugging a caching incident means asking "what just happened to the cache" (a mass expiry, a restart, a deploy that changed key names) before hunting for a database-side explanation.

## Read replicas and the read/write split

A **read replica** is a read-only copy of a primary database, kept in sync via the database's own replication, that you route read traffic to in order to take load off the primary — which remains the only place writes go. This is usually the *first* scaling move for a database under read pressure, well before anything as costly as sharding, because it's comparatively simple and directly multiplies read capacity.

The cost is **replication lag**: the delay between a write committing on the primary and becoming visible on a given replica. It's never zero, and under load it can widen unpredictably. This is the read-your-writes problem from the consistency-models section made concrete: a user updates something, the write lands on the primary, and if their next read routes to a replica that hasn't caught up, they see the old value — a bug users report as "your app doesn't save my changes" even though it saved correctly. Mitigations: route reads that must reflect very recent writes back to the primary (or a confirmed-caught-up replica) for a short window, or have the client hold and trust its own optimistic view of a value it just wrote rather than immediately re-reading from a possibly-lagging source.

## Polyglot persistence and keeping the source of truth coherent

Put it all together and the honest shape of a real backend's data layer is **polyglot**: a relational database as the durable source of truth for the data whose integrity matters most, a distributed cache in front of the hottest read paths, and — where a specific access pattern genuinely demands it — a specialized store alongside (a document store for a flexible content type, a search index like Elasticsearch for full-text queries, a key-value store for session state). No single store is "the database" anymore; there's a constellation of stores, each earning its place by a specific access pattern it serves better than the alternative.

The discipline this demands — and the reason this level sets up L6 — is naming one single source of truth for every piece of data and treating everything else (every cache, replica, and derived index) as a copy that can, in principle, be wrong or behind, with write paths that update or invalidate copies as a deliberate, visible step rather than an afterthought. When someone asks "what's the actual value of X right now," there must be one unambiguous answer, and every other store holding a version of X is downstream of it, not a peer. Lose that discipline and you get systems where different code paths get different answers to the same question depending on which store they read from, and nobody can tell you why — the data-layer equivalent of the architecture level's "big ball of mud," and just as expensive to untangle.

## Where this level's topics go deeper elsewhere

This ladder gives you working command of NoSQL modeling and caching — enough to choose correctly, build a cache-aside layer, and reason about the failure modes above in a design review. A dedicated relational-databases track goes deeper into query optimization, replication internals, and engine specifics (Postgres MVCC, index types beyond B-tree); a backend-performance track goes deeper into cache benchmarking and tuning eviction under real production load; a distributed-systems track goes deeper into the formal side of CAP and the consensus protocols (Raft, Paxos) replicated stores use to agree on state. What you carry forward is the judgment layer: which family to reach for, the consistency guarantee a read path actually needs, and where a caching layer will fail before it fails in production.

## Prove it

Take the relational schema you designed for L4 and add a caching layer in front of its hottest read path, using cache-aside with a TTL: check the cache on read, fall through to the database and populate on a miss, expire entries after a chosen TTL. Then write up three things. First, identify one query from your L4 schema you would move to a different store family entirely — name the family (key-value, document, wide-column, or graph) and justify it by the actual access pattern, not general appeal. Second, describe exactly how you invalidate the cache on write — what code path deletes or updates the entry, and what happens if that path is skipped. Third, walk through one concrete scenario where a cache stampede or a replication-lag stale read becomes visible to a real user in your system, and the specific mitigation you'd put in place (single-flight lock, jittered TTLs, routing a post-write read to the primary, or equivalent). Completing this demonstrates that you can choose a store by access pattern rather than by default, and reason about caching as a designed system with named failure modes rather than a black box you bolt on and hope holds.

## Check yourself

1. A teammate proposes MongoDB for a new feature "because it scales better." What question do you ask first, and what answer would actually justify a document store?
2. State the PACELC tradeoff in your own words. Which half of it does your system experience on a normal, partition-free day?
3. A user changes their display name, refreshes, and sees the old name; a second refresh shows the new one; a third shows the old one again. Name the two consistency guarantees whose absence explains this, and one mitigation for each.
4. A popular cache key expires at peak traffic and the database falls over for thirty seconds. Name this failure mode and two distinct mitigations.
5. Why is explicit cache invalidation almost always paired with a TTL anyway?

<details><summary>Answers</summary>

1. "What is the dominant access pattern, in one sentence?" A document store is justified when the data naturally nests and is almost always read as one whole object (order + line items in a single read), not by scale in the abstract — relational cores with replicas scale far beyond most needs.
2. During a Partition, choose Availability or Consistency; Else (normal operation), choose Latency or Consistency. On a partition-free day you live in the Else half: strongly consistent reads cost latency (quorum/leader round trips), low-latency reads risk staleness.
3. Missing read-your-writes (the first stale read after their own write — fix by routing post-write reads to the primary or a caught-up replica for a window) and missing monotonic reads (seeing the new value, then an older one — fix by pinning the client to a replica at least as fresh as what it last saw, or to the same replica).
4. Thundering herd / cache stampede. Mitigations: single-flight lock so one request recomputes while others wait and share; randomized TTL jitter; proactive refresh of hot keys before expiry.
5. Because explicit invalidation is only as reliable as its worst write path — any writer that bypasses it (migration script, admin tool, second service) leaves the cache silently wrong forever. The TTL bounds that worst case to a known staleness window.

</details>

## TL;DR

- L4 asked "what's the correct normalized shape?" — this level asks "what does the reader actually ask for, how often, and at what scale?" Name the dominant access pattern in one sentence before naming any technology.
- Four NoSQL families, four internal designs: key-value (hash lookup by known key), document (read one nested object whole), wide-column (huge write volume, queries designed in advance), graph (multi-hop relationship traversal). Most systems still want a relational core.
- Query-first modeling (DynamoDB single-table at the extreme) buys predictable speed by eliminating joins, and costs flexibility: unanticipated access patterns are expensive to add. Only commit when read shapes are stable.
- CAP applies only during a partition; PACELC's Else half — latency vs. consistency in normal operation — is the tradeoff you live with daily.
- Consistency is a spectrum with names: strong, eventual, read-your-writes, monotonic reads. Specify which one a read path needs; "it must be consistent" is not a requirement.
- BASE isn't broken ACID — match the guarantee to the actual cost of being wrong (ledger: ACID; likes counter: BASE).
- Cache placement: in-process (fastest, per-instance, dies on restart) vs. distributed (shared, one network hop) vs. CDN edge (cuts geographic latency, public content only).
- Strategies: cache-aside (app owns misses), read-through (cache owns misses), write-through (never stale, double write cost), write-behind (fast writes, can lose data).
- Failure modes to recognize on sight: stampede (single-flight, TTL jitter, proactive refresh), penetration (cache negatives, bloom filter), hot key (local cache or replicate the key), replication lag (route post-write reads to primary).
- One source of truth per piece of data; every cache, replica, and index is a downstream copy that can be wrong — and your write paths must treat updating them as a deliberate step.
