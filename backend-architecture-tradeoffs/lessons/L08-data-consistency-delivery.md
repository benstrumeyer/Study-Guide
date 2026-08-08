# L08 — Data, Consistency, and Delivery Guarantees
> **The hardest-to-undo layer**: Choose consistency per data class, build failure modes into every storage and caching decision, and keep even the data model as reversible as possible.

**Tier:** Advanced  ·  **Lesson handle:** Design the data and consistency plan for a feature: storage choice with justification, the consistency model per data class, a partition/shard key with its hot-spot and re-shard risk, a cache + invalidation strategy, and an idempotency scheme for a critical write — each with a ship-faster cut and a hardened version.

---

## Intuition

Imagine you are renovating a building while people are living in it. The plumbing — the pipes hidden behind the walls — is the hardest thing to change. You can repaint the walls, swap the light fixtures, and even knock down non-load-bearing partitions without evacuating anyone. But the moment you need to reroute the drain stack, you have to drain the building, open the walls, and hope you measured correctly before you poured the concrete back. Get the pipe diameter wrong and you are re-opening everything.

Data is your plumbing. The access patterns baked into your schema, the consistency guarantees your clients have learned to depend on, the shard keys that determined how your data is physically distributed — these are behind the walls. Every other architectural decision is a light fixture by comparison. You can swap a monolith for microservices in two years of careful strangler-fig work. Re-sharding a 10 TB table that your clients treat as strongly consistent, while taking zero downtime, is a multi-quarter project with real probability of data loss or incorrect reads along the way.

This is why data decisions deserve the most deliberate application of the method from rungs 5 and 6: the reversibility audit before you commit, and the ship-vs-harden dial set explicitly, with the debt written down.

The second intuition this rung builds: there is no single consistency model for an entire system. Different data classes have different needs, and conflating them is where most teams go wrong. The message that triggers a payment needs different guarantees than the user's display name. The shopping cart that must survive a network partition needs different guarantees than the inventory count that must be exact. The moment you apply one consistency policy globally — either "everything is eventually consistent" or "everything goes through a serializable transaction" — you are over-engineering half your system and under-engineering the other half simultaneously.

---

## What's actually happening

### The CAP theorem and its more honest sibling, PACELC

CAP theorem says: during a network **P**artition, a distributed system must choose between **C**onsistency (every read sees the latest write) and **A**vailability (every request gets a response). This is real and not negotiable during an actual split-brain event.

But most of the time you are not experiencing a partition. PACELC adds the clause that matters for day-to-day performance: Even in the **E**lse case (no partition), there is a tradeoff between **L**atency and **C**onsistency. To serve a strongly consistent read, a distributed database must coordinate — it must contact a quorum of replicas to confirm the latest write before returning. That coordination costs latency. Every millisecond you spend coordinating is a millisecond your client is waiting. Cassandra's "tunable consistency" dial — `ONE`, `QUORUM`, `ALL` — is directly this tradeoff made explicit and per-query. DynamoDB's strongly consistent read option costs twice the read capacity units of an eventually consistent read and adds ~5ms of latency because it must contact the leader replica.

The practical implication: **strong consistency is not free even when the network is healthy**, and the cost is latency, not availability. This is why the right move is to classify your data and pay the consistency tax only where correctness requires it.

### Consistency models, named precisely

From weakest to strongest:

**Eventual consistency**: Given no new writes, all replicas will converge to the same value — eventually. Reads may return stale data. Suitable for: user profile caches, recommendation results, counters where approximate is fine, social media like counts.

**Read-your-writes consistency** (also called "session consistency"): A client that writes a value will always see that write in subsequent reads, even if other clients might see stale data. Achieved in practice by routing a session's reads to the replica it last wrote to, or by tagging writes with a version and having reads wait for that version. Suitable for: user settings, profile edits, anything where the person who just changed something must see their change reflected.

**Monotonic read consistency**: Once a client reads a value, subsequent reads will never return an older version. Protects against the confusing experience of data appearing to go backward in time. Often bundled with read-your-writes.

**Causal consistency**: Writes that are causally related are seen in order by all clients. If Alice posts a reply and Bob sees the reply, Bob will also see the original message. Harder to implement; relevant for collaborative editing, comment threads.

**Linearizability** (strong consistency): Every operation appears to take effect at a single instant in time, and all reads reflect the most recent completed write globally. This is what you get from a single-leader relational database behind a serializable transaction. This is what you pay coordination cost for. Suitable for: financial balances, inventory levels where overselling is unacceptable, seat reservations, any "there can be only one" resource allocation.

**Serializability**: Transactions execute as if they ran one after another in some sequential order, even when they ran concurrently. Slightly weaker than linearizability (the sequential order doesn't have to match real-time order) but still very strong. Postgres's `SERIALIZABLE` isolation level.

### SQL vs NoSQL vs polyglot persistence

The framing "SQL vs NoSQL" is 2012 marketing. The real question is: what access patterns does your data have, and which storage engine is designed for those patterns?

**Relational (PostgreSQL, MySQL)**: Optimized for arbitrary ad-hoc queries, enforced schema, joins, transactions with ACID guarantees. The schema is the contract; the engine enforces it. Excellent fit when: your access patterns are not fully known at design time (you will want to query it in ways you haven't thought of yet), correctness requires cross-entity transactions, your team already knows SQL. The performance cliff: joins across very large tables, or write throughput into a single leader beyond ~10k writes/second.

**Document stores (MongoDB, DynamoDB in document mode, Firestore)**: Optimized for reading and writing a complete entity — a user, an order, a product — as a single atomic blob. No joins; denormalize by embedding. Excellent fit when: access patterns are known and stable (you always fetch the whole document by its ID or a small number of access paths), you need horizontal write scaling, the entity's sub-structure varies significantly between instances. The cliff: ad-hoc queries that weren't anticipated at schema design time require full-collection scans or expensive secondary indexes.

**Wide-column (Cassandra, HBase, ScyllaDB)**: Optimized for write-heavy workloads at massive scale with partition-key-based access. Schema is query-first: you design your tables around the specific queries you need to run, not around the entities. Excellent fit when: write throughput requirements exceed what a single-leader RDBMS can serve, data is naturally time-series or event-log shaped, you need linear horizontal scalability. The cliff: any query that requires scanning across partition keys is very expensive; cross-partition transactions are not supported; the operational complexity is significant.

**Key-value (Redis, DynamoDB in KV mode)**: Optimized for point reads and writes by a single key with microsecond latency. Excellent fit when: the access pattern is literally "give me X" with no filtering or joining. Used almost universally as a caching layer in front of slower stores.

**Time-series (InfluxDB, TimescaleDB, Prometheus)**: Optimized for append-heavy writes of timestamped measurements and range queries over time. Excellent fit when: the data is metrics, events, sensor readings. Terrible fit for anything else.

**Search (Elasticsearch, OpenSearch, Typesense)**: Optimized for full-text search, faceted filtering, relevance ranking. An index built over your primary store, not a replacement for it. Fit: search boxes, log analytics.

**Polyglot persistence** is the practice of using multiple storage engines in the same system, each for the data class it is best suited for. An e-commerce platform might use PostgreSQL for orders and inventory (ACID required), Redis for cart sessions and rate limiting (ephemeral, low-latency), Elasticsearch for product search (full-text + facets), and S3 for product images (blob storage). The cost is operational complexity and the need to keep stores in sync. The benefit is that each data class is served optimally.

### Partitioning, sharding, and replication

**Replication** is copying the same data to multiple nodes. Its purpose is fault tolerance and read throughput (reads can fan out to replicas). It does not help write throughput beyond what one leader can handle, and it introduces the consistency lag between leader and followers.

**Partitioning (sharding)** is splitting data across multiple nodes so that each node owns a subset. It increases write throughput and allows datasets larger than one machine's disk. The hard part is choosing the partition key.

A good partition key:
- Distributes writes evenly across partitions (avoids hot spots)
- Is present in all or most queries (avoids scatter-gather)
- Does not need to change (changing it requires re-sharding)

The pathological failure mode is a **hot-spot partition**: a key that concentrates writes or reads onto a single node. Classic examples:
- Sharding a social media feed by `user_id` for a celebrity with 50 million followers — all reads for their feed hit one partition
- Sharding an event log by `timestamp` prefix — all new writes go to the "today" partition
- Sharding by `status` for a job queue — all active jobs are `status=PENDING`, which maps to one shard

The fix for timestamp hot spots is to add a random suffix or bucket the time into multiple shard keys. The fix for celebrity read hot spots is application-level fan-out caching. The fix for low-cardinality keys is to never use them as shard keys.

Re-sharding — splitting a partition into two when it grows too large, or rebalancing data across more nodes — is expensive. In Cassandra, you change the replication factor and run `nodetool repair`. In a manually sharded relational database, you are moving rows between databases while keeping the application running. This is a multi-week operation for large datasets. **The shard key is a one-way door.** Choose it with the end state in mind.

### Caching strategies and the invalidation problem

"There are only two hard problems in computer science: cache invalidation and naming things." The joke is old because the problem is real.

The four main caching patterns:

**Cache-aside (lazy loading)**: The application checks the cache first. On a miss, it reads from the database, writes to the cache, and returns the result. The cache holds only data that has been read at least once. Invalidation: on write, the application explicitly deletes the cache entry (delete, not update — more on why below). This is the most common pattern and works well for read-heavy data that changes infrequently.

**Write-through**: On every write, the application writes to both the cache and the database synchronously. The cache always has fresh data. The cost: every write pays cache latency, including writes to data that is never subsequently read (cold keys pollute the cache). Invalidation is a non-problem: the write updates both stores simultaneously.

**Write-behind (write-back)**: The application writes to the cache only; the cache asynchronously flushes to the database. Very low write latency. Dangerous: a cache crash before the flush loses writes. Only acceptable for data where loss is tolerable (counters that can be approximated, view counts).

**Read-through**: The cache sits in front of the database; the application only ever talks to the cache. On a miss, the cache fetches from the database itself. The cache is the single interface. This is what Redis in "Redis as the primary store" mode looks like, or a CDN in front of an API.

**The invalidation problem in detail**: Why delete rather than update on a write? Because of race conditions. Scenario: two concurrent requests both write to the database. Request A writes first, then request B writes, then request A tries to update the cache with its (now-stale) value, then request B updates the cache with its value. Result: the cache ends up with A's stale value, not B's. Deleting the key on any write forces the next reader to fetch the authoritative value from the database. This is the correct default.

**TTL (time-to-live)** is the escape hatch: even if invalidation logic has a bug, the entry will expire. Set a TTL on almost every cache entry. The TTL is a backstop, not a substitute for correct invalidation.

**Cache stampede** (also called thundering herd): a popular cache entry expires, and simultaneously hundreds of requests miss and all try to regenerate the value from the database at the same time. Fix: probabilistic early expiration (recompute the entry slightly before it expires, with increasing probability as expiration approaches), or mutex/lock on regeneration (first miss acquires a lock, regenerates, others wait).

### Idempotency and delivery guarantees

A distributed system cannot guarantee that a message is delivered exactly once. Networks fail after the receiver has processed the message but before the acknowledgment is sent back. The sender retries. The receiver processes the message twice.

The three delivery semantics:

**At-most-once**: The sender fires and forgets, or retries zero times. The message may be lost. Acceptable for: metrics, low-stakes notifications, UDP-style fire-and-forget telemetry.

**At-least-once**: The sender retries until it receives an acknowledgment. The message will be delivered, but may be delivered multiple times. This is the default for almost every durable message queue (SQS, Kafka, RabbitMQ). The receiver must be able to handle duplicates safely. This is the baseline to design for.

**Exactly-once**: The semantic that every distributed systems marketing team claims and almost no system actually delivers end-to-end. Kafka's exactly-once semantics work within the Kafka broker itself (for a producer writing to a topic and a consumer reading from it, with the consumer committing offsets atomically with the write to its output topic). The moment you cross a Kafka boundary to write to a database or call an external API, you are back to at-least-once.

The practical solution to at-least-once delivery is **idempotency**: design your receiver so that processing the same message twice produces the same result as processing it once.

**Idempotency key**: A unique identifier for a logical operation, sent by the caller and stored by the receiver. On receipt of a request, the receiver checks whether it has already processed this idempotency key. If yes, return the stored result. If no, process and store the result atomically. This is how Stripe's API works: the client generates a UUID for each charge attempt; if the network times out and the client retries, Stripe returns the result of the original charge rather than charging again.

Implementation requirements:
1. The idempotency key must be stored durably alongside the operation's result, in the same transaction as the operation itself (or using the outbox pattern — see below).
2. The check-and-set must be atomic. A read-then-write with no transaction between them has a race condition.
3. The key should have a TTL — you do not need to store idempotency state forever, only long enough that retries are plausible (24 hours to 7 days is typical).

**The outbox pattern**: How do you guarantee that a database write and a message publication happen atomically, without a distributed transaction? You don't publish from the application directly. Instead:
1. In the same database transaction that mutates the business data, write an event to an `outbox` table (same database, same transaction).
2. A separate process — a CDC (change data capture) listener like Debezium, or a polling poller — reads from the outbox table and publishes to the message queue.
3. On successful publish and acknowledgment, mark the outbox entry as processed.

This gives you guaranteed at-least-once delivery without a two-phase commit: either the business write and the outbox entry both commit, or neither does. The outbox poller will retry until the message is acknowledged. Combined with idempotency on the consumer, the system achieves end-to-end exactly-once semantics in practice.

```sql
-- same transaction as the business write, so both commit or neither does
INSERT INTO outbox (id, aggregate_id, event_type, payload, created_at)
VALUES (gen_random_uuid(), 'order_123', 'order.confirmed',
        '{"order_id": "order_123", "total_cents": 4599}', now());
```

```mermaid
sequenceDiagram
    participant App
    participant Database
    participant OutboxPoller
    participant Kafka
    participant Consumer
    App->>Database: write business row and outbox row, one transaction
    Database-->>App: commit confirmed
    OutboxPoller->>Database: poll unprocessed outbox rows
    Database-->>OutboxPoller: outbox row returned
    OutboxPoller->>Kafka: publish event
    Kafka-->>OutboxPoller: ack
    OutboxPoller->>Database: mark outbox row processed
    Kafka->>Consumer: deliver event, at least once
    Consumer->>Consumer: check idempotency key before processing
```
*The publish step is decoupled from the write, so a crashed poller only delays delivery — it never loses the event or the business row.*

---

## The workflow (copy this)

Run this for every new feature that touches persistent data. Budget 30–90 minutes. The output is a data and consistency plan that lives in the ADR from rung 5.

**Step 1 — Enumerate your data classes.**
List every distinct entity or event your feature reads or writes. Do not lump them together. A "user" and a "user_session" are different classes with different consistency needs.

For each class, answer:
- What is the write frequency? (per second, per hour, per day)
- What is the read frequency and pattern? (by ID, by range, full-text, aggregated)
- What is the acceptable staleness window? (zero, <1s, <1min, minutes/hours)
- What is the cost of a wrong read? (user sees stale data = cosmetic; user gets wrong balance = financial)
- What is the cost of a lost write? (lost like = cosmetic; lost payment = unacceptable)

**Step 2 — Assign a consistency tier to each class.**
Based on step 1, place each data class into one of three tiers:

- **Tier 1 (Strong)**: Zero tolerance for stale reads or lost writes. Requires linearizability or serializability. Examples: financial balances, inventory counts, seat reservations, auth tokens.
- **Tier 2 (Session)**: The user who made a change must see it reflected; other users can see stale data briefly. Requires read-your-writes. Examples: profile updates, settings, content drafts.
- **Tier 3 (Eventual)**: Staleness is acceptable. Approximate is fine. Examples: view counts, recommendation feeds, social like counts, cached search results.

**Step 3 — Choose storage per class.**
Match each class to a storage engine based on access patterns and consistency tier:

- Tier 1 + relational access patterns → PostgreSQL (default choice for most backend systems at startup/scale-up stage)
- Tier 1 + high write throughput → consider CockroachDB, Spanner, or sharded Postgres
- Tier 2 + document-shaped, schema varies → MongoDB or DynamoDB
- Tier 3 + ephemeral/low-latency → Redis
- Any class with full-text search requirements → Elasticsearch as a secondary index over the primary store
- Time-series/metrics data → TimescaleDB or a dedicated TSDB

Write down why for each choice. "PostgreSQL because it handles our consistency requirements and our access patterns include ad-hoc reporting queries we haven't anticipated yet" is a reason. "PostgreSQL because it's what we know" is also a legitimate reason when team familiarity is the binding constraint — write that down too.

**Step 4 — Design the partition/shard key.**
For each data class that will grow beyond single-node capacity, choose a partition key:

- List the top 3 query patterns for this class. The partition key must appear in each of them (or you accept scatter-gather cost).
- Check for hot-spot risk: will a small number of key values receive the majority of writes? If yes, add a random bucket suffix or choose a different key.
- Check for re-shard risk: will this key need to change as the product evolves? If yes, choose a more stable surrogate key.

If the data class is below 100 GB and below 5,000 writes/second, you do not need to shard yet. Note this explicitly. "Not sharded; will revisit at 50 GB or 2,000 writes/sec" is a valid answer. Do not pre-shard speculatively.

**Step 5 — Design the cache layer.**
For each Tier 2 and Tier 3 data class:

- What is the cache key? (must include enough context to be unique: `user:{id}:profile`, not `user`)
- What is the TTL? (start shorter than you think — 60s for something you'd accept stale, 5s for something borderline Tier 1/2)
- What triggers invalidation? (list every write path that makes this cache entry stale)
- On invalidation: delete the key, do not update it in-place (avoids the race condition above)
- What happens on a stampede? (add jitter to TTL, or a per-key lock for expensive regeneration)

For Tier 1 data: do not cache at the application layer without explicit coordination. Read from the primary store. The latency cost of coordination is acceptable; serving stale financial data is not.

**Step 6 — Design the idempotency scheme for each critical write.**
A "critical write" is any write whose double-processing has a non-cosmetic consequence: charges, reservation holds, inventory decrements, email sends, SMS sends, external API calls.

For each critical write:
- Who generates the idempotency key? (the caller — the key must be created before the first attempt, not after)
- Where is it stored? (the same database that stores the operation result, in the same transaction)
- What is the key format? (`{entity_type}:{operation}:{caller_supplied_uuid}` — e.g., `payment:charge:a3f9b2c1-...`)
- What is the TTL? (24 hours minimum; 7 days for payments)
- Does this write produce a downstream event? If yes, use the outbox pattern.

**Step 7 — Set the dial for each decision.**
For each decision in steps 3–6, state the ship-faster cut and the hardened version:

| Decision | Ship-faster cut | Hardened version | Dial position chosen | Why |
|---|---|---|---|---|
| Storage for orders | Single Postgres instance | Citus sharded Postgres | Ship-faster | Under 50 GB for 18 months by best estimate |
| Cart consistency | Read-your-writes via sticky session | Fencing tokens + version checks | Ship-faster | Cart staleness is a UX issue, not a correctness issue |
| Idempotency for charges | Idempotency key + Postgres upsert | Distributed lock + outbox | Hardened | Payment double-charge is a P0 incident |

---

## Produce the artifact

Below is a filled-in example of the data and consistency plan for a hypothetical **event ticketing feature** being added to an existing marketplace product. Use this as the skeleton and replace the content with your actual feature.

---

### Data and Consistency Plan — Event Ticketing Feature

**Date:** 2026-06-13  
**Author:** Staff Engineer, Platform  
**Feature:** Users can browse events, select seats, reserve them for a 10-minute hold, and complete purchase.

---

#### Data Classes

| Class | Write freq | Read pattern | Staleness tolerance | Cost of wrong read | Cost of lost write |
|---|---|---|---|---|---|
| `event` | Low (ops team, <10/day) | By ID, by city+date range | Minutes | User sees wrong time — cosmetic | Lose event config — recoverable |
| `seat_inventory` | High (1000s during on-sale) | By event_id, by section | Zero | Oversell — P0 financial/legal | Lost reservation — P0 |
| `reservation` | Medium (per user action) | By user_id, by event_id | Zero | Double-reserve — P0 | Lost hold — P1 |
| `order` | Medium | By user_id, by order_id | Zero | Wrong balance displayed — P1 | Lost payment record — P0 |
| `user_session` | High | By session token | Read-your-writes | User sees logged out — P1 | Lost session — P1 |
| `event_view_count` | Very high | By event_id | Minutes | Wrong view count — cosmetic | Single lost increment — cosmetic |

---

#### Consistency Tiers

- **Tier 1 (Strong):** `seat_inventory`, `reservation`, `order`
- **Tier 2 (Session):** `user_session`
- **Tier 3 (Eventual):** `event`, `event_view_count`

---

#### Storage Choices

| Class | Storage | Justification |
|---|---|---|
| `seat_inventory` | PostgreSQL, `SELECT FOR UPDATE` row locking on reservation | Serializable isolation required to prevent oversell. Known access patterns: by event_id + seat_id. Team owns Postgres. |
| `reservation` | PostgreSQL, same instance as inventory (shared transaction) | Reservation and inventory decrement must be atomic. Same DB makes this a local transaction — no 2PC. |
| `order` | PostgreSQL | Financial record; ACID required; joins to `reservation` needed for reporting. |
| `event` | PostgreSQL + Redis read cache (TTL 60s) | Reads far outnumber writes; 60s staleness acceptable. Cache key: `event:{id}`. Invalidate on any ops write. |
| `user_session` | Redis (with Postgres as durable backup for audit) | Microsecond latency required; sessions are ephemeral; session store is stateless and horizontally scaled. |
| `event_view_count` | Redis (approximate counter, flush to Postgres every 5 min) | Exact count not required; Redis INCR is atomic and fast; Postgres stores the durable aggregate for dashboards. |

---

#### Partition / Shard Key Analysis

`seat_inventory` is the only class with near-term sharding risk.

- **Current size estimate:** 500 events x 5,000 seats = 2.5M rows. Well within single Postgres instance.
- **On-sale write volume estimate:** 500 concurrent users, each attempting 1 reservation/second during peak on-sale = 500 writes/second. Within single Postgres with connection pooling (PgBouncer).
- **Decision:** Not sharded. Revisit at 10,000 concurrent users or 50M rows.
- **Future shard key if needed:** `(event_id, section_id)` — distributes by event, which is the natural unit of independent load. Hot-spot risk: single blockbuster event could concentrate load. Mitigate with section-level queueing in the application layer before that.

---

#### Cache Layer

| Cache entry | Key pattern | TTL | Invalidation trigger |
|---|---|---|---|
| Event details | `event:{event_id}` | 60s | Any write to `event` table by ops tool; explicit delete, not update |
| Event search results | `event_search:{city}:{date_bucket}:{page}` | 30s | New event created or modified in that city/date range |
| User session | `session:{token}` | 30 min sliding | Logout; password change; explicit revocation |
| View count | `event_views:{event_id}` | No TTL (persistent counter) | Flushed to Postgres every 5 min by background job |

Stampede protection: search results key uses TTL jitter (±20% of base TTL) to prevent coordinated expiration during traffic spikes.

---

#### Idempotency Scheme — Reservation Create

The reservation write is the critical path. Double-processing creates a double-hold (two seats reserved for one user) and a double inventory decrement.

- **Idempotency key:** `reservation:create:{user_id}:{event_id}:{caller_uuid}` — caller_uuid is generated client-side before the first attempt.
- **Storage:** `reservations` table has a unique index on `idempotency_key`. The upsert is `INSERT ... ON CONFLICT (idempotency_key) DO NOTHING RETURNING *`.
- **Atomicity:** The inventory decrement and the reservation insert happen in a single Postgres transaction. The idempotency key insert is part of the same transaction.
- **TTL:** Idempotency keys are soft-deleted after 7 days via a nightly cleanup job (keep 7 days because holds can be retried for up to 24h; 7 days provides margin).
- **Downstream event:** On successful reservation, an `outbox` table row is inserted (same transaction) with event type `reservation.created`. A Debezium CDC connector picks this up and publishes to the `reservations` Kafka topic. Email confirmation and analytics consumers subscribe to this topic and handle their own deduplication via the reservation's `idempotency_key` field in the event payload.

---

#### Ship-vs-Harden Dial

| Decision | Ship-faster | Hardened | Dial chosen | Rationale |
|---|---|---|---|---|
| Seat inventory storage | Single Postgres, `SELECT FOR UPDATE` | Sharded Postgres with application-layer queue per event | **Ship-faster** | Peak load estimate is 500 writes/sec; single Postgres handles 5,000+. Re-evaluate at 10x growth. |
| Reservation idempotency | Postgres unique index + `ON CONFLICT DO NOTHING` | Distributed lock service (Redlock) + outbox | **Hardened** | Double-hold is a P0 incident with financial and legal consequences. Cost of hardening is 2 days of engineering. |
| Event cache invalidation | Simple TTL-based expiry (60s) | Event-driven invalidation via CDC + pub/sub | **Ship-faster** | 60s staleness on event details is acceptable. Event-driven invalidation is a 2-week build. Track as debt: `ARCH-114`. |
| Outbox + CDC | Debezium on Postgres | Hand-rolled poller | **Hardened** | Debezium is battle-tested. Hand-rolled poller is a maintenance liability. Debezium adds 1 day of infra setup. |

---

## Pitfalls

**Pitfall 1: One consistency model for everything.**
The most common mistake. Teams building their first distributed system pick "eventually consistent" everywhere to maximize write throughput, then discover they have oversold 200 tickets. Or they pick serializable transactions everywhere to stay safe, then discover they can't handle the on-sale traffic spike. Fix: classify each data class independently before choosing consistency level. The classification table in the workflow is the tool.

**Pitfall 2: Caching update instead of delete on write.**
When a write happens, updating the cache entry in-place seems more efficient than deleting it — why force a round-trip? The problem is the race condition: two concurrent writes to the same entity can result in the stale write winning the cache. Fix: always delete (invalidate) the cache key on any write to the underlying data. Let the next read repopulate it.

**Pitfall 3: Choosing the partition key for the current access patterns, not the future ones.**
A startup shards its `users` table by `signup_date` because today's queries filter by cohort. Two years later, the product feature that generates 90% of queries filters by `plan_type`. Every query is now a full-shard scan. Fix: identify the one or two access patterns that will dominate at scale (usually: fetch by ID, and one secondary axis). Prefer a shard key that is present in the primary key access pattern. Use secondary indexes sparingly; they do not change the partition key but they allow some non-key access patterns to be served from a single shard.

**Pitfall 4: Exactly-once as an architecture axiom.**
Marketing for message queues and streaming platforms says "exactly-once delivery." Engineers hear this and stop thinking about duplicates. The guarantee exists only within the bounds of the specific system (within Kafka, for example), and breaks the moment you write to an external sink without idempotency. Fix: assume at-least-once delivery everywhere and build idempotent receivers. Exactly-once is a performance optimization you layer on top of a correct at-least-once design, not a substitute for idempotency.

**Pitfall 5: The outbox table without a TTL or archival plan.**
The outbox pattern is correct, but the outbox table grows without bound unless you clean it up. Teams discover this at 3 AM when the outbox table fills the disk and stops accepting inserts, which means no writes to the business tables either (same transaction). Fix: processed outbox rows should be deleted or archived on a schedule — typically by the CDC connector on successful acknowledgment, or by a nightly job with a `WHERE processed_at < NOW() - INTERVAL '7 days'` delete.

**Pitfall 6: Re-sharding as a fire drill.**
Teams decide their shard key was wrong only when performance is already degraded. Re-sharding under load requires: dual-write to old and new shard layout, a backfill of historical data, a cutover window, and a rollback plan. Each of these is a multi-day operation. Fix: set an explicit re-shard trigger in the ADR ("we will revisit the shard key when we reach X GB or Y writes/sec") so the decision is made in advance, not under pressure.

**Pitfall 7: Hot-spot on a monotonically increasing key.**
Using an auto-incrementing integer or a timestamp as the shard key means all current writes go to the highest-value partition. This is not an edge case — it is the default behavior of naive sharding. Fix: for time-series data, append a random bucket suffix to distribute writes (`{timestamp_hour}:{random_0_to_N}`). For entity IDs, use UUIDs or ULIDs rather than sequential integers when partitioning by ID.

**Pitfall 8: Treating the data model as provisional when it isn't.**
"We'll refactor the schema later." Later never comes. Schema changes on a live production database are among the most operationally expensive tasks in backend engineering: they require migrations that are backward-compatible (so old code can still run), they require online schema change tools (pt-online-schema-change, `pg_reorg`) for large tables to avoid table locks, and they require careful coordination across multiple deploy steps. Fix: design the schema as carefully as you design the public API. Use the reversibility audit from rung 5. The schema is the one-way door.

---

## Terms used

- **PACELC**: Extension of CAP theorem: in the absence of a Partition, there is still a tradeoff between Latency and Consistency.
- **Linearizability**: The strongest consistency guarantee; every operation appears instantaneous and reads always reflect the latest write globally.
- **Serializability**: Transactions execute as if run sequentially, even if concurrent; slightly weaker than linearizability in wall-clock ordering guarantees.
- **Read-your-writes consistency**: A client that writes a value will always see that value in its own subsequent reads.
- **Polyglot persistence**: Using multiple different storage engines within the same system, each optimized for a specific data class or access pattern.
- **Partition key (shard key)**: The field whose value determines which physical node stores a given row or document.
- **Hot-spot**: A partition or shard receiving a disproportionate share of reads or writes, causing it to become a bottleneck.
- **Re-sharding**: Redistributing data across a new set of partitions, typically because the original shard key caused hot spots or the data volume outgrew the partition layout.
- **Cache-aside**: A caching pattern where the application reads from cache first, falls back to the database on a miss, and writes to cache manually.
- **Write-through**: A caching pattern where every write goes to both cache and database synchronously.
- **Write-behind (write-back)**: A caching pattern where writes go to cache first and are asynchronously flushed to the database.
- **Cache stampede (thundering herd)**: A situation where many concurrent requests miss the cache simultaneously and all attempt to regenerate the value from the database.
- **TTL (time-to-live)**: A maximum age after which a cache entry is considered expired and will be evicted.
- **At-most-once delivery**: A message delivery guarantee where a message may be lost but will never be delivered more than once.
- **At-least-once delivery**: A message delivery guarantee where a message will be delivered, but may be delivered more than once. The default for durable message queues.
- **Exactly-once delivery**: A message delivery guarantee where a message is delivered exactly one time. Achievable only within specific system boundaries; requires idempotency outside them.
- **Idempotency key**: A unique identifier for a logical operation that allows a receiver to detect and discard duplicate requests.
- **Outbox pattern**: A pattern for atomic publication of events by writing them to a local `outbox` table in the same database transaction as the business write, and relying on a separate process to publish them to a message broker.
- **CDC (change data capture)**: A mechanism for capturing row-level changes in a database (inserts, updates, deletes) and streaming them to other systems. Debezium is the most common CDC tool for Postgres and MySQL.
- **Scatter-gather**: A query pattern where the database must contact multiple partitions to answer a single query, because the query predicate does not include the partition key. Expensive at scale.

---

## Going deeper

**On consistency models**: Kyle Kingsbury's Jepsen reports (jepsen.io) are the most rigorous public documentation of how real databases behave under partition and failure conditions. The Jepsen report on your chosen database is required reading before relying on its consistency guarantees in production.

**On the outbox pattern**: "Transactional outbox" in the microservices.io pattern catalog. Debezium documentation for the specific CDC implementation. Chris Richardson's "Microservices Patterns" book covers this in Chapter 3.

**On sharding**: Martin Kleppmann's "Designing Data-Intensive Applications" Chapters 5 and 6 are the canonical text on replication and partitioning, with detailed treatment of the tradeoffs this rung only surfaces.

**On idempotency**: Stripe's engineering blog posts on idempotency keys are the most practical treatment of production implementation, including TTL management and the edge cases that appear at scale.

**Practice**: Take one existing feature you own. Run the workflow from this rung against it. Find one data class whose consistency tier is wrong — either over-engineered (paying serializable cost for an eventually-consistent use case) or under-engineered (accepting staleness for data that should be fresh). Write the ADR entry for what you would change.

**Bridge to rung 9**: You now know how to choose the right storage, consistency model, and delivery guarantees for a new feature. Rung 9 tackles the adjacent problem: what do you do when the storage choice was already made and it was wrong, or when you need to adopt a new vendor service versus building it yourself? The build-vs-buy decision and the mechanics of safe, staged migration — the tools for changing the plumbing while people are still living in the building.
