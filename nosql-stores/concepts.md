---
title: "NoSQL Stores — Concepts"
tags: [nosql, redis, mongodb, dynamodb, opensearch, clickhouse, study-guide, concepts]
---

# NoSQL Stores — Concepts

This is the route up. Ten rungs, one per lesson, each with a **Cluster** (the ideas that rung owns) and a **Handle** (the smallest thing you can build that proves you hold it) — plus, at every step, *why this rung comes after the last one*.

The ladder has a shape worth naming before you climb it. Rungs 1–6 are about **single stores**: what each family gave up, what it bought, and how to use it well on its own. Rungs 7–10 are about **the consequences of owning more than one**: the promise each store makes about freshness, the hazard of writing to two of them, the discipline of assigning one per domain, and finally the pipeline that makes the whole polyglot layer queryable again.

That break in the middle is deliberate. Every problem in the second half only exists because you succeeded at the first half.

```mermaid
flowchart TD
    subgraph SINGLE["Rungs 1-6 — one store at a time"]
        R1["1. Pick the store<br/>five families, five tradeoffs"]
        R2["2. Redis cache<br/>GET / SET / TTL"]
        R3["3. Document model<br/>+ Redis structures"]
        R4["4. Single-table design<br/>keys as access patterns"]
        R5["5. Search index<br/>inverted index + relevance"]
        R6["6. Columnar / OLAP<br/>scan-cost economics"]
    end
    subgraph MANY["Rungs 7-10 — many stores at once"]
        R7["7. Consistency models<br/>what freshness is promised"]
        R8["8. Outbox<br/>the dual-write trap"]
        R9["9. Store per context<br/>one store per domain"]
        R10["10. Unified read model<br/>bus, worker, projection"]
    end
    R1 --> R2 --> R3 --> R4 --> R5 --> R6 --> R7 --> R8 --> R9 --> R10
```

---

## Rung 1 — Pick the store

**Cluster:** the five families and the guarantee each one abandoned — key-value (drops query language and relationships, buys O(1) hash lookup and built-in expiry); document (drops fixed schema and multi-table joins, buys self-contained JSON trees); wide-column (drops ad-hoc queries, buys partition-routed and clustering-sorted range scans); search engine (drops fast single-row writes and guaranteed freshness, buys an inverted index with relevance scoring); columnar/OLAP (drops point lookups and single-row writes, buys column-grouped, compressible scans). The one question that ranks them: *what is your primary access pattern?* And the case where the answer is still relational — genuine ad-hoc many-to-many joins.

This rung is first because every later decision is downstream of it. "NoSQL" names a category by what it is not, which is useless for choosing; what you actually need is a map from workload shape to storage shape. The move that makes the map usable is to think in *penalties* rather than *rewards*. A store that merely lacks a feature you don't use costs you nothing; a store that actively conflicts with your dominant pattern costs you constantly. So you do not pick the store with the most things it is good at — you pick the one whose weaknesses are for patterns you don't have.

The kitchen framing carries the whole rung: the chef's knife is the right default and stays the right default, until the job is specific enough at enough volume that a specialised tool wins by a margin that stops being optional.

```mermaid
flowchart TD
    Q0["What is the dominant<br/>access pattern?"]
    Q0 --> A["Always know<br/>the exact key"]
    Q0 --> B["Record is a<br/>hierarchical object"]
    Q0 --> C["Append-heavy,<br/>read as a range"]
    Q0 --> D["Users type words<br/>into a box"]
    Q0 --> E["Scan many rows,<br/>touch few columns"]
    Q0 --> F["Ad-hoc<br/>many-to-many joins"]
    A --> KV["Key-value"]
    B --> DOC["Document"]
    C --> WC["Wide-column"]
    D --> SE["Search engine"]
    E --> COL["Columnar / OLAP"]
    F --> REL["Relational is<br/>still the answer"]
```

**Handle:** a scoring exercise over a set of access-pattern statements where every store re-ranks as you check patterns on and off — rewarding a store that favours a checked pattern and penalising, more heavily, one that conflicts with it — so the asymmetry between "not great at" and "actively wrong for" is visible rather than asserted.

---

## Rung 2 — Redis as a cache

**Cluster:** the in-memory key-value store as short-term memory in front of something slow; the four operations (`GET`, `SET … EX`, `DEL`, `TTL`); hit versus miss and the hit rate; why RAM changes the economics; TTL as a freshness contract whose worst case is exactly the TTL; explicit eviction as invalidation; degrading gracefully when the cache is unreachable.

Rung 1 told you key-value wins when you always know the key. Rung 2 is the first place that actually pays off, and it is the smallest possible payoff — one store, one key, one value, no schema, no relationships. Starting here means you meet the two ideas that recur for the rest of the ladder in their simplest form: **staleness** and **a second copy of the truth**.

The mechanism is small enough to hold entirely. The first request misses, pays the slow path, writes the answer back with an expiry, and returns. Every subsequent request for that key hits and never touches the slow source, until the expiry fires and the cycle restarts. The TTL is the judgment call: it is a bet that the underlying value will not change for that many seconds, and an acceptance of being wrong for up to that long if it does. Everything about consistency later in this ladder is a more elaborate version of that sentence.

Two things worth building the habit for now, because they scale unchanged: namespace your keys so you can share an instance without collisions, and connect lazily with a liveness flag so a dead cache produces an actionable error instead of a crashed process.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App
    participant R as Redis
    participant DB as Slow source
    C->>A: request key k
    A->>R: GET k
    R-->>A: nil (miss)
    A->>DB: expensive lookup
    DB-->>A: value
    A->>R: SET k value EX ttl
    A-->>C: value, source MISS
    C->>A: request key k again
    A->>R: GET k
    R-->>A: value (hit)
    A-->>C: value, source HIT
    Note over R: after ttl seconds Redis<br/>deletes k on its own,<br/>and the next GET misses
```

**Handle:** a route that reports `HIT` or `MISS`, elapsed milliseconds, and remaining TTL for each request, plus a manual evict path — driven until you can watch the sequence flip miss, hit, hit, miss on its own and quote the measured speedup between the two paths.

---

## Rung 3 — Document model & Redis structures

**Cluster:** embedding versus referencing and the update cost that separates them; the collection as a table without a fixed schema; querying *within* a document rather than across many; Redis beyond flat keys — the sorted set as an always-ranked leaderboard with logarithmic inserts, and the list used push-one-end/pop-the-other as a FIFO queue; independent degradation when one of two stores is absent.

This rung comes third because it widens rung 2 in two directions at once. On the document side you graduate from "the value is an opaque blob" to "the value has structure you can query," which forces the first real modelling decision in the guide: staple the line-items to the order, or keep them in a separate cabinet and reference them. Embedding means one read returns everything and no join exists to be slow — and it means a price change must be applied to every embedded copy. That is exactly right for a placed order, which captures the price at point of sale, and exactly wrong for data genuinely shared across parents.

On the Redis side you learn that the key-value store from rung 2 was being used at a fraction of its capability. A sorted set holds members with scores and keeps them ordered at all times, so an atomic score increment on write makes the top-N read a single round-trip rather than a sort. A list pushed at one end and popped at the other is a queue. The point is not the specific commands — it is that reaching for the native structure beats rebuilding ranking or queueing in application code, and this instinct is what makes rung 10's pipeline feel obvious later.

**Handle:** an order write that lands an embedded document in the document store while atomically incrementing a customer's score in a sorted set and pushing a job onto a list — with each store's panel still functional when the other is down, so you can see that the two writes are genuinely independent.

---

## Rung 4 — Single-table design

**Cluster:** the composite key — a partition key that routes to a physical node, a sort key that orders items within it; overloading the key attributes so one partition holds several entity types; prefix conditions on the sort key to pull one type back out; modelling *questions* before entities; what the technique does not cover — ad-hoc queries, analytics, and unanticipated patterns.

Rung 3 let you shape a record. Rung 4 makes you shape the *keys*, and that is a genuine inversion of habit: in relational design you model entities and derive queries; here you enumerate every screen and query first, then design keys that make each one a single lookup. The discipline of writing all the access patterns down before touching the schema is the practice — the key syntax is trivia by comparison.

The mechanism is the filing cabinet with one drawer and very careful labels. The partition key says which drawer; the sort key decides the order within it, so items of the same type cluster together and a prefix condition sweeps exactly that range. Because every read stays inside one partition, it is a logarithmic seek in a sorted structure rather than a scan — and that is the entire reason joins are neither available nor needed. The relationship was pushed into the keys at write time.

This rung earns its position because it is the first one where a *wrong* design cannot be patched at query time. Rungs 2 and 3 tolerate rethinking; here, an access pattern you failed to anticipate needs a secondary index or a separate path, not a different query. That lesson — some decisions are made at write time and are expensive to revisit — is the setup for the outbox and read-model rungs later.

```mermaid
flowchart LR
    subgraph P1["Partition: USER#u1"]
        I1["SK = PROFILE"]
        I2["SK = POST#p1"]
        I3["SK = POST#p2"]
    end
    subgraph P2["Partition: POST#p1"]
        I4["SK = META"]
        I5["SK = COMMENT#c1"]
        I6["SK = COMMENT#c2"]
    end
    QA["Query: user profile"] --> I1
    QB["Query: posts by user<br/>sort key prefix POST#"] --> I2
    QB --> I3
    QC["Query: comments on post<br/>sort key prefix COMMENT#"] --> I5
    QC --> I6
```

**Handle:** one table serving three named access patterns — a profile fetch, all posts for a user, all comments on a post — each as a single query with an explicit key condition, plus a raw dump of the table so you can see why the layout looks chaotic until you read the keys.

---

## Rung 5 — Search index & relevance

**Cluster:** the inverted index as a different data structure, not a denormalized database; the analyzer pipeline applied identically at index time and query time; relevance scoring built on term-frequency saturation and field-length normalization; boosting one field over another; filter clauses (binary, non-analyzed, cheap, cacheable) versus scoring clauses; a prefix-analyzed subfield so typeahead hits the index on every keystroke; zero-hit aggregations for facet counts.

Every store so far answers "give me the thing at this key." Rung 5 is the first one that answers a fundamentally different question — "which documents contain this word, and which of them is best?" — and it needs a different structure to do it. That is why it sits here: you have now seen enough exact-key stores to feel the gap that a substring scan over rows cannot close, both because it reads everything and because it has no notion of *better*.

Two ideas do the work. The **analyzer** turns text into tokens by the same pipeline on both sides, so the query and the stored document meet in the same normalized vocabulary — which is why a lookup replaces a scan. The **scorer** decides ranking with two intuitions: repetition helps but saturates, and a match in a short field counts for more than the same match buried in a long one. Deliberate boosting layers your domain knowledge on top, so a title match outranks a coincidental author match.

The design discipline of this rung is separating the two clause types. Structured criteria — tags, dates, identifiers — belong in filters: binary, run against non-analyzed fields, cheap and cacheable, outside the scoring path. Free text belongs in scoring clauses. Combining them gets you "relevant *and* in this category" without paying to score the part that was never a matter of degree. The same index also serves facet counts through an aggregation that returns no documents at all — a foretaste of rung 6's insight that counting and scanning want a columnar layout.

**Handle:** a typeahead that runs the same query in two modes — one scored and boosted with typo tolerance and prefix matching, one plain prefix matching with equal scores — displayed side by side with the raw score for each hit, alongside a facet sidebar built from a zero-hit aggregation.

---

## Rung 6 — Columnar / OLAP

**Cluster:** row layout (one record's fields packed together) versus columnar layout (one field's values packed together); why an aggregation over two of twenty columns reads a fraction of the data; compression from similar neighbouring values; sort order as a sparse index that skips whole chunks; dictionary encoding for low-cardinality strings; the rule — "give me one record" wants rows, "aggregate millions" wants columns; running both, with the analytical copy fed from the transactional one.

This is the last single-store rung, and it completes the set from rung 1 by making the fifth family concrete. It belongs after search because both are read-optimized structures you build *alongside* your system of record, and because rung 5's aggregation already showed you that counting wants a different physical layout than matching.

The mechanism is entirely about what gets read off disk. A row store must load a record's other nineteen columns to reach the one you are summing, because they share a page and the engine has no choice — which is exactly the property that makes it good at fetching or updating a whole record. A columnar store packs each column separately, so the aggregation touches only the files it needs, and neighbouring similar values compress well enough that the footprint shrinks too. On top of that, sorting the data by its common filter dimensions turns the sort order into a sparse index: filtered queries skip entire chunks without examining them.

The honest conclusion is not "columnar is faster." It is that the two layouts are optimal for opposite access patterns, which is why serious systems run both and feed one from the other. That sentence is also the bridge to the rest of the ladder — the moment you keep the same facts in two engines, you own a replication lag, and rung 7 is about naming exactly what that lag promises.

```mermaid
flowchart TB
    subgraph ROW["Row layout — SUM over one column"]
        RP1["page 1: id, product, region, amount, ts"]
        RP2["page 2: id, product, region, amount, ts"]
        RP3["page 3: id, product, region, amount, ts"]
        RREAD["every page read in full<br/>unused columns come along"]
        RP1 --> RREAD
        RP2 --> RREAD
        RP3 --> RREAD
    end
    subgraph COLN["Columnar layout — same query"]
        C1["id column"]
        C2["product column"]
        C3["region column"]
        C4["amount column"]
        C5["ts column"]
        CREAD["only product + amount read<br/>other files untouched"]
        C2 --> CREAD
        C4 --> CREAD
    end
```

**Handle:** the same grouped aggregation run against a row-shaped path and a columnar engine seeded from identical data, reported side by side — matching results proving correctness, differing elapsed times exposing the scan cost, and a row-count control so you can watch the gap widen with volume.

---

## Rung 7 — Consistency models

**Cluster:** the four promises — eventual (acknowledged at the primary, replicas catch up asynchronously, lagging reads return stale data); strong/linearizable (acknowledged only after a quorum confirms, reads through quorum, paying the slowest member on every operation); session (you always read your own writes, other sessions may lag); causal (an operation issued after observing another is seen in that order by everyone). Read-repair as a convergence mechanism that runs on the read path itself.

The ladder pivots here. Everything before this rung was "use the right store well"; from here on it is "live with having chosen several." The first consequence of replication — and of rung 6's second copy — is that *freshness stops being free*, and the models above are the four prices on the menu.

Putting this before the outbox rung is deliberate. You cannot reason about the dual-write hazard until you can say precisely what "the other store is behind" means and how far behind it is allowed to be. And you cannot evaluate a store's marketing claim until you notice that the model is a property of a *deployment configuration*, not of a product name: the same engine can offer stale reads by default and consistent reads on request, and quorum settings move a store along the spectrum without changing its logo.

Read-repair is the concrete detail that keeps this rung from being abstract. When a read finds replicas disagreeing, the coordinator picks the newest value and writes it back to the stale ones right there in the read path — convergence without a background job. Seeing divergence and then watching a repair collapse it is what turns "eventually consistent" from a slogan into a mechanism with a visible timeline.

**Handle:** two replicas where writes land on the primary and the secondary visibly stays behind, with per-key stale/in-sync state, a manual read-repair that pulls the current primary value across, and an event log recording each write and repair with before-and-after values so the propagation timeline is legible.

---

## Rung 8 — Outbox & dual-write hazards

**Cluster:** the dual-write trap — two sequential writes to independent stores with a crash window between them, no compensating transaction and no coordinator; why blind retry duplicates and no retry leaves a permanent gap; the outbox fix — business record and event row committed in one transaction, with a separate relay draining un-relayed events and retrying safely because the downstream write is idempotent on the same item; the tradeoff (durability bought with lag plus an extra table); hot partitions and write-sharding.

Rung 7 gave you the vocabulary for lag. Rung 8 gives you the failure that lag *hides*: a system where one store is permanently missing writes looks, from the outside, exactly like one that is merely behind. That is what makes the dual-write pattern so dangerous — the broken case and the healthy case are indistinguishable without an audit, so the divergence accumulates silently.

The fix is a reframe rather than a technique: convert a cross-store problem into a single-store problem. If the intent to replicate is written in the same transaction as the business record, then atomicity you already have covers both, and the second store never appears in the request path at all. A relay reads what has not yet been relayed and pushes it onward; a crash mid-relay is harmless because un-marked rows are simply re-read, and repeating the downstream write of the same item changes nothing. What you have bought is durability; what you have paid is an explicit lag and one more table.

The rung closes with a second, physical hazard from the same family: a partition key with no spread routes every write to one physical partition, and that partition's throughput ceiling binds no matter how much capacity you provision globally. Sharding the key spreads the writes and turns reads into scatter-gather — which is why high-traffic tables are designed around synthetic keys rather than natural ones, a decision made back at rung 4's write time.

```mermaid
sequenceDiagram
    participant API
    participant PG as Source store
    participant OB as Outbox table
    participant RL as Relay worker
    participant DDB as Second store
    Note over API,OB: one transaction, both rows or neither
    API->>PG: INSERT business record
    API->>OB: INSERT event row
    API-->>API: COMMIT
    Note over API,DDB: the second store is never<br/>touched in the request path
    RL->>OB: read un-relayed events
    OB-->>RL: pending events
    RL->>DDB: write each item (idempotent)
    RL->>OB: mark relayed
    Note over RL,DDB: a crash here re-reads the<br/>un-marked rows and retries safely
```

**Handle:** the same product write available two ways — an outbox path where the record and the event commit together and a relay later drains the queue, and a deliberately broken dual-write path with an injectable failure — displayed against live counts from both stores so the divergence in the broken path is undeniable and unrecoverable without intervention.

---

## Rung 9 — Store per bounded context

**Cluster:** a bounded context as a subsystem with its own model and language, and data routing that follows those boundaries; three concrete mappings — relational for entities with uniqueness constraints, references, and infrequent intentional schema change; key-value with TTL for session state where eviction replaces cleanup and a loss costs a re-login; a document store for an append-only log whose payload shape varies per event type, so new types ship without migrations; the routing decision as policy that lives next to the code; graceful degradation as a hard requirement because the stores start and fail independently.

By rung 9 you can pick a store, use each family well, and reason about what it costs to keep the same facts in two places. This rung makes the picking *architectural*: the unit of choice is the domain, not the query, and owning that choice at a domain boundary is what lets each context evolve on its own schedule.

The failure mode being avoided is worth stating as sharply as the pattern. One instance serving every entity works right up until the append-only table is enormous and the session reads are marginally too slow, and now you are adding indexes, partitions, and read replicas to a store that was never shaped for either pattern. The fix is not tuning; it is admitting that the three access patterns were always different and giving each one an instrument.

The operational half is not optional decoration. Once three stores start and fail independently, any one of them being down has to be a survivable, clearly-reported condition rather than a crash — otherwise the architecture is only safe to operate when everything is already up, which is the same as not being safe to operate. And because the routing rationale is the most easily-lost part of the design, it belongs where the code is, not in a document that drifts.

**Handle:** three entities routed to three different stores, each independently exercisable, with a live health view of all three, a routing endpoint that returns each entity's store and the reason for the assignment, and every response tagged with the store that served it.

---

## Rung 10 — Unified read model

**Cluster:** why a schema normalized for write integrity makes every read pay a join, and why the source store cannot itself offer text ranking or analysis; the read model as a separate, pre-joined, denormalized projection shaped for one query and living in the store with the right features; the three components — authoritative source, a durable queue that decouples the write path from materialization, and a worker that joins and indexes one enriched document; why this beats a full-refresh materialized view (incremental, near-real-time, cross-engine); the consistency contract — the projection lags by the worker's processing time; the rebuild property, since nothing lives only in the projection.

This is the top rung because it is the only one that requires all the others. It needs rung 1's sense of which store fits which read, rung 3's comfort with a denormalized document, rung 5's search index as the projection target, rung 7's vocabulary for the lag it introduces, rung 8's queue-and-worker instinct for never doing the second write inline, and rung 9's split of the data layer into contexts that now need to be queried together.

The pattern resolves the tension rung 9 created. Splitting by domain is right for writes and wrong for reads — the answers a user wants span contexts. The read model restores a single queryable surface without collapsing the split: the source stays authoritative and knows nothing about query optimization, the queue lets the write path return immediately, and the worker does the join once at materialization time so that read time pays nothing. The document it indexes contains everything a read needs, so serving a query makes no further calls to the source.

The two properties to hold onto are the contract and the safety net. The contract is that the projection is behind by however long the worker takes, which is fine for search and browsing and *not* fine for a question like whether a payment went through — that query still goes to the authoritative store. The safety net is that because the projection is derived, losing it entirely costs you a rebuild, not data. That asymmetry is what makes the whole polyglot architecture defensible: the copies can be wrong, briefly or catastrophically, and the truth survives.

```mermaid
flowchart LR
    W["Write path"] --> SRC["Source store<br/>authoritative, normalized"]
    SRC --> ACK["API returns immediately"]
    SRC --> Q["Durable queue<br/>one lightweight job per event"]
    Q --> WK["Worker"]
    WK --> SRC
    WK --> IDX["Search index<br/>one denormalized document"]
    RQ["Read / search queries"] --> IDX
    CQ["Authoritative questions<br/>e.g. did the write commit"] --> SRC
    IDX -. "rebuildable from source" .-> SRC
```

**Handle:** an end-to-end pipeline where creating a record inserts into the authoritative store and enqueues a job, a worker joins across tables and indexes one enriched document, and the query path searches only the projection — with live status for all three services, and each service's absence producing a clear partial-functionality state rather than a failure.

---

## Where to go next

- Rate yourself rung by rung: [rubric.md](./rubric.md)
- The lessons: [L01](./lessons/L01-store-picker.md), [L02](./lessons/L02-redis-ttl-cache.md), [L03](./lessons/L03-document-plus-redis.md), [L04](./lessons/L04-single-table-design.md), [L05](./lessons/L05-opensearch-typeahead.md), [L06](./lessons/L06-columnar-olap.md), [L07](./lessons/L07-eventual-consistency.md), [L08](./lessons/L08-outbox-dual-write.md), [L09](./lessons/L09-store-per-context.md), [L10](./lessons/L10-unified-read-model.md)
- The big picture in one pass: [high-level-lesson.md](./high-level-lesson.md)
- Tooling across every rung: [tools.md](./tools.md) — and when it breaks: [debug.md](./debug.md)
