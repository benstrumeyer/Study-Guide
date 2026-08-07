# NoSQL Stores: A Ten-Level Mini-Course

NoSQL isn't one database technology — it's five distinct data-structure families, plus the architecture patterns you need once you're running more than one of them at once. This lesson takes you from "which store do I even pick" all the way to "how do I run five stores in one system without them going out of sync or falling over." By the end you'll be able to: read an access pattern and name the right store family for it; design a DynamoDB single-table schema; stand up a full-text search index with relevance ranking; explain why columnar storage wins at analytics; reason precisely about consistency models; avoid the dual-write data-loss trap; assign the right store per bounded context; and build a real-time denormalized read-model pipeline that fuses multiple stores into one queryable view.

**How to use this lesson.** Read it top to bottom once — each level builds on the previous one's vocabulary. Then use it as a spoken-Q&A reference: ask "explain read-repair again" or "why does BM25 saturate term frequency" and use the relevant section to check your own explanation out loud.

## The 10-Level Map

| Level | Topic | Capability you gain |
|---|---|---|
| 1 | Pick the store | Match an access pattern to one of five NoSQL families (or admit relational is still right) |
| 2 | Redis as a cache | Explain and operate GET/SET/TTL caching, hit/miss, and the freshness contract |
| 3 | Document stores & Redis structures | Choose embedding vs referencing; use Redis ZSET and list as native data structures |
| 4 | Single-table design | Design a DynamoDB schema around access patterns using composite PK/SK keys |
| 5 | OpenSearch typeahead | Build an inverted-index search feature with relevance scoring, filters, and facets |
| 6 | Columnar / OLAP | Explain why column-oriented storage wins at aggregation and how MergeTree works |
| 7 | Per-store consistency models | Distinguish eventual, strong, session, and causal consistency and diagnose read-repair |
| 8 | Outbox pattern & dual-write hazards | Eliminate cross-store data loss with the outbox pattern; avoid DynamoDB hot partitions |
| 9 | Store-per-bounded-context | Assign each domain entity to the store whose model fits its access pattern |
| 10 | Unified read-model pipeline | Build a bus+worker pipeline that materializes a denormalized, cross-store read-model |

---

## Level 1 — Pick the store

**Concepts in this level's cluster:** the five NoSQL families (key-value, document, wide-column, search engine, columnar/OLAP); the "abandon a guarantee, gain a capability" tradeoff framing; access-pattern-first thinking as the deciding question.

### Teaching

Relational databases are the generalist tool — the chef's knife. They're capable at almost everything and are the correct default. But at a certain scale or shape of data, one of five specialized NoSQL families outperforms a relational database so dramatically that picking it stops being optional. The question that decides which one is never "what's trendy" — it's always **what is your primary access pattern?**

Each family makes a deliberate trade: it gives up something relational databases guarantee, in exchange for a narrow superpower.

- **Key-Value** (Redis, Memcached, DynamoDB KV mode). Abandons query language, relationships, and schema entirely. Gains O(1) hash-map lookup, in-memory speed, and built-in TTL/expiry. Under the hood it's a giant hash table: key in, blob of bytes out. It wins whenever you always know the exact key you want — a user ID, a session token, a cache key — and any "join" would happen in application code, not the store.

- **Document** (MongoDB, Firestore, CouchDB). Abandons a fixed schema and multi-table joins. Gains self-contained JSON-tree records where schema can differ document to document, and nested arrays/objects that avoid join overhead. Storage is BSON/JSON blobs indexed on an `_id` plus optional secondary indexes. It wins when your "row" is naturally a hierarchical object — a product with variant sub-arrays, a blog post with embedded comments — and you query *within* a document rather than across many.

- **Wide-Column** (Cassandra, ScyllaDB, HBase). Abandons flexible ad-hoc queries, joins, and aggregates. Gains a partition key that routes data to the right node and a clustering key that keeps data sorted for range scans, built for billion-row append-only workloads. Storage is sorted rows inside a partition — think `(userId, timestamp) → sensor reading`. It wins for IoT time-series, event logs, and metrics: data that arrives in partition-sorted order and is read back as a range.

- **Search Engine** (Elasticsearch, OpenSearch, Typesense, Meilisearch). Abandons fast single-row writes and guaranteed freshness. Gains an inverted index mapping every word to every document containing it, with relevance scoring, fuzzy matching, faceted filtering, and highlighting as first-class features. Storage is segments of an inverted index (term → doc list) merged in the background. It wins whenever users type words into a box — a relational `LIKE '%query%'` is a full table scan with no concept of relevance at all.

- **Columnar / OLAP** (ClickHouse, BigQuery, Redshift, DuckDB). Abandons fast single-row writes (columns are laid down in append-only batches) and low-latency point lookups. Gains the fact that values from the same column sit together on disk and compress together, so summing a field across 50 million rows reads only *that one column*, skipping the rest. It wins for dashboards, aggregation reports, and funnels — queries that scan many rows but touch few columns.

The decision method is checklist-driven, not vibes-driven: enumerate your actual access-pattern statements (single key lookup? TTL expiry? free-text search? wide analytical scans? complex many-to-many joins?) and score each store against them. A store that actively conflicts with one of your real patterns is worse than a merely-suboptimal one — penalties should outweigh rewards in your own mental scoring. A few worked intuitions: "single key lookup + TTL + sub-ms latency" points hard at Redis. "Free-text queries" points hard at a search engine, and every other store looks weak by comparison. "Analytics + wide rows" points at columnar and wide-column, with key-value tanking. And critically: if you need real ad-hoc many-to-many joins, *every* NoSQL family takes a penalty — that's the signal that the relational model is still the right tool.

**Prove it:** Build a checklist-driven recommendation UI — eight access-pattern checkboxes, five store cards that re-rank live as you check boxes, each showing green "matched" and red "conflicting" pattern tags so the tradeoff is visible, not just the final verdict.

---

## Level 2 — Redis as a cache (GET/SET/TTL)

**Concepts in this level's cluster:** Redis as an in-memory key-value store; GET/SET/TTL/DEL as the four core operations; cache hit vs. miss and hit rate; the freshness contract that TTL enforces; graceful degradation when Redis is unavailable.

### Teaching

Redis sits in front of a slower data source as short-term memory. The first request for a piece of data pays the full cost of computing or fetching it; every subsequent request for the same key gets the same answer back in milliseconds, until the TTL expires and the cycle resets. Picture a reference librarian who writes the answer on a sticky note the first time she's asked — everyone after that gets the sticky note instantly, until it falls off after its expiry date and the next asker triggers a fresh lookup.

Mechanically, Redis is a key/value store living entirely in RAM. `GET` on an existing key returns its value in under a millisecond. `SET key value EX N` stores the value *and* tells Redis to delete the key itself after N seconds — no manual cleanup required. Once the key is gone (expired or evicted), the next `GET` returns `nil`, telling the application to fall back to the real data source. The four operations you reach for constantly: `GET key` (return value or nil), `SET key value EX 10` (store with auto-expiry), `DEL key` (manual eviction), `TTL key` (seconds remaining before expiry).

Why RAM matters: disk-backed relational queries commonly run 100–800 ms under load; Redis answers in 0.1–2 ms. That gap between "hit the disk" and "hit RAM" is exactly where caching earns its keep — a real measured example shows roughly a 400× speedup between a cache miss (an 800 ms simulated DB call) and a cache hit (~2 ms).

**Hit vs. miss** is the vocabulary for whether the key was present. A miss means the app fell through to the slow path, computed the result, and wrote it into Redis for next time. A hit means the cached value came back immediately, and the slow source was never touched. Hit rate — hits over total requests — is the health metric for a cache: a high hit rate means the cache is doing its job.

**TTL (Time To Live)** is what keeps a cache from silently going stale forever. Without it, once something is cached it stays cached even after the underlying truth changes. With TTL, Redis enforces an explicit freshness contract: the worst-case staleness a reader can ever see is exactly the TTL you chose. You tune TTL by weighing how often the underlying data actually changes against how much staleness your users can tolerate — a stock price and a user's display name deserve very different TTLs.

Two production-shaped details worth internalizing: a cache-key **namespace prefix** (e.g. `nosql-l02:<key>`) avoids collisions when multiple apps share one Redis instance. And **graceful degradation** — checking a connectivity flag before every Redis call and returning a clear error (rather than crashing or hanging) when Redis is down — is the difference between "the cache is temporarily useless" and "the whole app is down because a nonessential dependency hiccuped." A known related failure mode worth naming even though it's solved at a later level: **parallel requests during a miss** — if ten concurrent requests all miss at once, naively they all fall through to the slow path simultaneously. That's the *cache stampede* problem.

**Prove it:** Build a `/compute` endpoint that checks Redis first (returning HIT + elapsed time + remaining TTL) and on a miss simulates a slow call, computes a value, writes it with an EX TTL, and returns MISS + elapsed time — then watch the hit/miss pattern and the ~400× timing gap live as the TTL counts down and expires.

---

## Level 3 — Document stores & Redis structures

**Concepts in this level's cluster:** embedding vs. referencing (normalization tradeoff) in document models; MongoDB's document/collection model; Redis sorted sets (ZSET) for ranked data; Redis lists as FIFO queues; independent-store degradation.

### Teaching

Two stores here, each doing exactly what it's built for. MongoDB holds a whole order as one self-contained JSON document, so reading it back is a single fetch with no join. Redis tracks a spending leaderboard and a job queue using data structures — sorted sets and lists — that are native to Redis itself, not bolted-on abstractions.

**Embedding vs. referencing** is the core document-modeling decision. Picture a paper order form: you can staple every line-item directly to the order sheet (embedding — one document, one read, everything visible at a glance), or you can keep a separate filing cabinet of items and put a reference number on the order (referencing/normalization — good when items are shared across many orders and you don't want to duplicate them). MongoDB stores the order as one document with `customer`, `total`, `status`, `placedAt`, and an inline `items` array — no JOIN is ever needed, one `findOne` returns everything. The tradeoff surfaces the moment shared data changes: if an item's price changes, every embedded copy needs updating separately. For a placed order that's actually correct behavior — you *want* to capture the price at the point of sale, not have it silently drift.

**Redis is not just a key-value store** — it's a toolbox of specialized structures, each suited to a different shape of problem:

- **Sorted set (ZSET).** Every member has a numeric score, and the set is always kept ranked. `ZADD key INCR <amount> <member>` atomically increments an existing score or creates a new entry — perfect for a live leaderboard where every new order should bump a customer's cumulative spend. `ZREVRANGE key 0 9 WITHSCORES` returns the top 10 in descending order in one round-trip. Under the hood this is backed by a skip-list, giving O(log N) inserts and O(log N + result-size) range reads — the set stays sorted continuously, not re-sorted on each query.

- **List as a queue.** `LPUSH` pushes onto one end, `RPOP` pops from the other — last-in at the head, first-out at the tail, which gives you FIFO ordering (first order in, first job popped by a worker). This PoC uses it directly; a production system would reach for `BLPOP` (blocking pop) or a dedicated queue library like BullMQ for reliable at-least-once delivery with retries — but the underlying data structure concept is identical.

A structural point that recurs throughout this whole course: when a route needs to write to two independent stores (Mongo + Redis here), each write should be attempted independently, so that if one store is down the other still succeeds — a route shouldn't fail entirely just because a secondary store is unavailable. That's graceful degradation applied at the multi-store level, and it foreshadows Level 8's much harder problem: what happens when those two independent writes need to be *atomic* together, not just independently attempted.

**Prove it:** Place orders that insert an embedded MongoDB document, ZADD-increment a Redis leaderboard, and LPUSH a queue job all from one write path; watch the leaderboard re-rank live and pop queue jobs one by one while confirming each store keeps working even if the other is offline.

---

## Level 4 — Single-table design (DynamoDB)

**Concepts in this level's cluster:** partition key (PK) and sort key (SK) as a hierarchical key; single-table design as pushing relationships into keys at write time; overloading PK/SK across entity types; `begins_with` sort-key range queries; the limits of single-table design (GSIs for unanticipated access patterns).

### Teaching

Single-table design's guiding principle: design your table around your access patterns, not around your entities, and every query becomes a fast key lookup instead of a scan. Picture a filing cabinet with exactly one drawer. Instead of separate folders for customers, orders, and line-items, everything goes in that one drawer — and what makes retrieval fast is the *label* on each sheet. A customer sheet is labeled `CUSTOMER#42 / PROFILE`; an order for that customer is labeled `CUSTOMER#42 / ORDER#99`. Because labels sort alphabetically, all of one customer's orders sit next to each other — pulling them is a single grab from `ORDER#` to `ORDER#~`.

DynamoDB is fundamentally a key-value store, but the value is addressed by a *hierarchical* key: a mandatory **partition key (PK)** determines which physical node stores the item, and an optional **sort key (SK)** determines the item's position within a sorted B-tree inside that partition. Every query that stays within one partition is O(log n) — never a full scan.

**Why single-table?** In a relational database you'd normalize into separate tables (users, posts, comments) and JOIN at query time. DynamoDB has no JOIN, so the trick is to push the "relationship" into the keys *at write time* so that reads become pure key lookups. Three canonical access patterns and their key shapes:

| Access pattern | PK | SK condition | Result |
|---|---|---|---|
| User profile | `USER#<id>` | `= PROFILE` | 1 item |
| Posts by user | `USER#<id>` | `begins_with(POST#)` | N items |
| Comments on post | `POST#<id>` | `begins_with(COMMENT#)` | N items |

Each row maps to a single `Query` call — no secondary indexes, no scans, no joins.

**The key design rules**, in the order you actually apply them:
1. **Start with access patterns, not entities.** Enumerate every screen/query the application needs *before* touching the schema. This is a deliberate inversion of relational design, where you model entities first and derive queries later.
2. **Overload PK/SK.** The same PK/SK attribute names hold different entity types depending on the prefix — `USER#u1` as a partition holds both `SK=PROFILE` (the profile) and `SK=POST#p1` (that user's posts). One item shape, many meanings, disambiguated by the prefix convention.
3. **Hierarchical sort keys.** `begins_with(SK, 'POST#')` exploits the sorted B-tree to pull every item of a given type within a partition in one range query.
4. **One table per application.** Mixing entity types in one table reduces round-trips — a post plus its comments is two queries (one per PK partition) rather than a cross-table join that doesn't exist in DynamoDB anyway.

A concrete schema for a mini-blog looks like this in one table:
```
USER#u1 / PROFILE          → { name, email }
USER#u1 / POST#p1          → { title, createdAt }
POST#p1  / META            → { authorId, title }
POST#p1  / COMMENT#c1      → { body, authorId }
```

**What single-table design does not solve** is worth stating plainly: ad-hoc queries, analytics, or any access pattern you didn't anticipate at design time. If you later need "all posts across all users," you add a **Global Secondary Index (GSI)** or a dedicated scan table — you don't redesign the primary key scheme. The whole discipline is front-loading the list of access patterns; get that list wrong and the schema won't serve queries you didn't plan for.

**Prove it:** Seed one DynamoDB table with users/posts/comments under the PK/SK scheme above, then run three distinct Query calls — user profile (exact SK match), posts by user (`begins_with`), comments on post (`begins_with`) — and show each returns in single-digit milliseconds because it's a key lookup, not a scan.

---

## Level 5 — OpenSearch typeahead

**Concepts in this level's cluster:** the inverted index; the analyzer pipeline (tokenize, lowercase, fold, stem); BM25 relevance scoring (term-frequency saturation, field-length normalization); filter clauses vs. query clauses; edge-ngram analysis for prefix matching; aggregations for faceting.

### Teaching

A search index is not "a database you forgot to normalize" — it's a fundamentally different data structure built to answer "which documents contain this word?" in milliseconds, ranked by how well each one matches. The mental model is a textbook's back-of-book index: instead of reading every page to find "B-tree," you flip to the B section and see "B-tree: pp. 42, 117, 203" — direct lookup, no scanning. That's an **inverted index**: for every token, it stores the list of documents containing it (with position info so multi-word phrases still work). A SQL `LIKE '%tree%'` has to scan every row sequentially with zero concept of ranking; an inverted index does neither of those things — lookup is O(1) into a token list, and every hit carries a relevance score.

**The analyzer pipeline** is what turns raw text into indexed tokens. Indexing a document runs it through: tokenize (split on whitespace/punctuation), lowercase, fold accents (ASCII folding), and optionally stem. "Designing Data-Intensive Applications" becomes `["designing", "data", "intensive", "applications"]`. Critically, the *same* analysis is applied to your search term at query time, so the comparison is apples-to-apples.

**BM25 (Best Match 25)** is the default relevance scorer — a probabilistic ranking function built on two key ideas. **Term-frequency saturation**: ten occurrences of "data" in a document is a good signal, but not literally ten times as good as one occurrence — the scoring curve flattens out. **Field-length normalization**: a matched word in a short title carries more significance than the same word buried in a long body, because it's a larger fraction of that field's content. Boosting title matches over author matches (commonly 3–5×) lets a book titled "Introduction to Algorithms" outrank a book whose *author* happens to be named "Algorithm Smith" — the match location matters, not just the match itself.

**Filtering vs. scoring** is the key design split for combining structured and free-text conditions. A **filter** clause is binary — match or not — runs on a keyword field (unanalyzed), gets cached, and costs almost nothing. A **query** clause does matching *and* computes a relevance score. The rule of thumb: use filters for structured data (tags, dates, IDs) and query clauses for free-text relevance. Combining `must` (scored) with `filter` (unscored, cached) inside a `bool` query gives you "relevant *and* in this category" efficiently — the filter narrows the candidate set cheaply, and only that narrowed set gets the more expensive scoring work.

**Edge-ngram analysis** solves prefix search. Standard analysis tokenizes "applications" as one whole token — useless for typeahead, where the user has typed "appl" and expects a match. An `edge_ngram` filter generates a family of prefixes from that token (`ap`, `app`, `appl`, …) at index time, so each keystroke hits the inverted index directly rather than triggering an expensive wildcard scan. The practical pattern is to keep two representations of the same field — a standard-analyzed `title` for scored relevance search, and a `title.prefix` subfield built with edge-ngram — each serving a different query need from the same underlying data.

**Aggregations** answer a different kind of question: not "which documents match" but "how many documents have each value of this field." A `terms` aggregation with `size: 0` (meaning "return zero documents") tells the engine to skip returning any hits and just count buckets by value, reading that from a doc-value column (a separate sorted, columnar structure from the inverted index). This is exactly how faceted navigation — "15 results in 'distributed systems'" — works at search scale, without ever materializing the matching documents themselves.

**Prove it:** Build a typeahead search box (debounced) against a books index with a relevance mode (fuzzy multi-match + phrase-prefix boosting + BM25 scores displayed) and a filter mode (phrase-prefix only, all scores equal) toggle side by side, plus a tag-facet sidebar populated by a zero-hit terms aggregation.

---

## Level 6 — Columnar / OLAP

**Concepts in this level's cluster:** row-oriented vs. column-oriented physical storage; why columnar layout minimizes scan cost for aggregation; ClickHouse's MergeTree engine (parts, background merges, ORDER BY as a sparse index, granule skipping); vectorized execution; low-cardinality dictionary encoding; the OLTP-vs-OLAP split as an architecture decision.

### Teaching

A columnar store groups all the values for each column together on disk, so an analytics query that only touches 2 of 20 columns reads roughly a tenth of the data — that's the whole scan-cost gap in one sentence. Picture a spreadsheet printed as a bound book (row storage): to total the "Amount" column you must flip every page, glancing at every *other* column along the way, because a row is a physical unit on the page. Now picture a filing cabinet with one drawer per column (columnar storage): to total "Amount" you open exactly one drawer and ignore the other nineteen. At a thousand rows the difference is a few extra page flips. At a billion rows it's the gap between a three-second dashboard and one that times out.

**Row storage** (PostgreSQL, MySQL, most OLTP engines) packs `[id, product, region, amount, ts, …]` together on a disk page, one row at a time. A query that sums 10 million `amount` values still loads every other column into memory too, because the storage engine physically has no choice — they share the same page. This is exactly right for OLTP workloads: fetching or updating one full record (a user, an order) is the common case, and packing a full row together is efficient for that.

**Columnar storage** (ClickHouse, DuckDB, Parquet/BigQuery) instead packs one *column* at a time — all `amount` values contiguous, all `product` values contiguous, and so on. `SELECT product, SUM(amount) GROUP BY product` touches only those two column files; nothing else is read. A useful side effect: similar values sitting side-by-side compress far better, so the on-disk footprint shrinks too.

**ClickHouse's MergeTree engine** is the canonical OLAP mechanism worth understanding concretely. Data is ingested in *parts*, and background merges coalesce those parts over time. The table's `ORDER BY (product, region, ts)` clause acts as a **sparse index** — queries filtered on those leading dimensions can skip entire **granules** (8,192-row chunks by default) without reading them at all, because the sparse index knows which granules could possibly contain matching values. On top of that, aggregation queries use **vectorized execution** — SIMD operations applied over whole column arrays at once — instead of interpreting the query row by row, which is a second, independent speed multiplier layered on top of "read fewer bytes."

A concrete storage optimization worth naming: **`LowCardinality(String)`** dictionary-encodes a string column that has fewer than roughly 10,000 distinct values (like `product` or `region`), storing small integer codes instead of repeated strings — cutting both I/O and compression ratio simultaneously.

The fundamental rule this level exists to teach: if your access pattern is "give me one record," use a row store; if it's "aggregate millions of records," use a columnar store. These aren't competitors — many production systems run both, a Postgres OLTP database feeding a ClickHouse replica via change-data-capture, so each query type lands on the engine actually built for it. That pairing is a preview of the store-per-context thinking that Levels 9 and 10 formalize.

**Prove it:** Seed identical rows into both a plain JS array (simulating row storage — iterate every field including unused ones) and a ClickHouse MergeTree table, then run the same `SUM(amount) GROUP BY product` against both and compare elapsed time — the gap should widen visibly as row count grows.

---

## Level 7 — Per-store consistency models

**Concepts in this level's cluster:** eventual consistency; strong/linearizable consistency; session consistency; causal consistency; read-repair as a convergence mechanism.

### Teaching

Every distributed store makes a specific promise about how fresh your reads are, and that promise differs sharply between systems like Redis Cluster, Cassandra, DynamoDB, and Postgres. Knowing precisely which model a given store gives you — and why — is what separates an engineer who merely *uses* distributed systems from one who *designs* them.

Picture a shared whiteboard in two conference rooms connected by a one-way pneumatic tube. You write on board A; sometime later — seconds, minutes, no fixed bound — it appears on board B. Anyone reading board B before the tube delivers sees stale data. That's **eventual consistency**: both boards *will* agree eventually, with no guarantee of exactly when. Now picture an alternative: before your write on A is even confirmed, an attendant physically walks to room B and copies it there. Now any read from B is always fresh — but that attendant's walk makes every single write slower. That's **strong (linearizable) consistency**.

The four models sit at four points on that spectrum:

- **Eventual consistency.** A write is ACKed as soon as the primary records it; replicas catch up asynchronously in the background. Redis Cluster, Cassandra at W=1/R=1, and DynamoDB standard reads all work this way. A read from a lagging replica returns stale data, openly — the store doesn't hide the gap, it just doesn't close it synchronously.

- **Strong / linearizable consistency.** A write is only ACKed after a *quorum* of replicas confirms it, and reads also go through quorum. Postgres with synchronous replication, etcd, ZooKeeper, and DynamoDB's strongly-consistent reads (`ConsistentRead: true`) all work this way. Every read reflects the latest globally-completed write — the cost is that every operation waits for the slowest quorum member.

- **Session consistency.** A pragmatic middle ground: the store tracks your session (or pins you to the same replica), so *you* always see your own writes, even though other sessions may still be lagging behind. DynamoDB global tables default to this behavior; Redis Sentinel achieves it by pinning reads to the same primary within one client connection.

- **Causal consistency.** If write B was issued *after* the client observed write A, every other reader is guaranteed to see A before B — even if they haven't seen everything else. This requires mechanisms like vector clocks to track "happened-before" relationships. MongoDB's causal sessions (4.0+) and some Cassandra deployments implement this.

**Read-repair** is the concrete mechanism eventually-consistent stores like Cassandra and Riak use to converge replicas without a separate background job. When a coordinator node reads from multiple replicas and finds they disagree, it picks the newest value (by timestamp or version vector) and writes that value back to the stale replicas — during the read path itself, opportunistically, rather than on a schedule. This makes the divergence-and-convergence cycle observable directly: write a value to a primary replica, watch a second, lagging replica hold the old value (visibly "dirty"/stale), then trigger a repair and watch the second replica converge to the primary's current value. Repeated writes before a repair simply leave the lagging replica further behind — a repair always pulls whatever the primary's *current* value is, so it converges to the latest state, never to an intermediate one.

**Prove it:** Simulate a primary (Redis-backed) and a lagging replica (in-memory), write different values in sequence to the primary while the replica visibly holds stale data tagged "stale," then trigger read-repair per-key or in bulk and watch replicas flip to "in sync" — building a live event log of the whole divergence-then-convergence timeline.

---

## Level 8 — Outbox pattern & dual-write hazards

**Concepts in this level's cluster:** the dual-write problem; the outbox pattern (atomic write + relay); idempotent replay; DynamoDB hot partitions and write-sharding.

### Teaching

When two stores must stay in sync, writing to both sequentially inside one request is a trap: crash between the two writes and you get permanent, silent data loss with no compensating transaction and no coordinator to fix it. Picture a post-office clerk asked to (1) log a letter in the ledger and (2) stamp it for delivery. Done as two separate steps, a fire alarm between them leaves an unstamped letter with no record that it even needs stamping. Done the outbox way — log the letter *and* drop a note in an outbox tray in one motion — even a mid-process interruption leaves the tray always consistent with the ledger, because they were written together.

**The dual-write problem**, concretely: `INSERT product into Postgres` succeeds; then `PutItem into DynamoDB` crashes, times out, or gets throttled. After step 1, Postgres has the row; after the crash, DynamoDB doesn't — and there's no distributed transaction spanning both stores to roll back or complete the pair. Retrying the second write blindly risks duplicates; not retrying leaves the gap open permanently. This is not a rare edge case — mobile clients drop connections, serverless functions time out, and provisioned-throughput exceptions really happen — the dual-write pattern fails *continuously* at any real scale.

**The outbox pattern** converts a cross-store problem into a single-store problem. The business record and the intent-to-replicate are written together in one atomic transaction against the *first* store:
```sql
BEGIN;
  INSERT INTO products (id, name, price) VALUES (...);
  INSERT INTO outbox_events (payload) VALUES ('{"id":...}');
COMMIT;
```
Either both rows land, or neither does — that's the atomicity guarantee a single database transaction already gives you for free. The second store (DynamoDB) is never touched inside the request path at all. A separate **relay** process reads `outbox_events WHERE relayed_at IS NULL`, writes each pending event to DynamoDB, and marks it done. If the relay itself crashes mid-flight, it simply re-reads the unmarked rows on restart and retries them — and because DynamoDB's `PutItem` on the same item is idempotent, duplicate delivery from a retry is harmless, not a correctness bug.

The explicit tradeoff you're accepting: the two stores are now **eventually consistent** — DynamoDB lags Postgres by however fast the relay runs. In exchange you get durability: no write is ever silently lost, only briefly delayed. That's a much better failure mode than permanent, undetectable divergence.

**DynamoDB hot partitions** is a separate but related throughput hazard. DynamoDB splits items across physical partitions by hashing the partition key, and each partition can serve roughly a fixed write-capacity ceiling (around 1,000 write-capacity units per second) regardless of how much total capacity you've provisioned globally. If every write shares the same partition key — say `PRODUCT#HOT` — all of that traffic lands on one physical partition and you hit the ceiling immediately no matter how generously you've provisioned the table overall. The fix is **write-sharding**: append a shard suffix derived from a low-cardinality counter or modulo, e.g. `pk = "PRODUCT#SHARD" + (seq % 4)`, spreading writes across several physical shards. The cost is that reads now become scatter-gather — query every shard and merge results — but write throughput now scales with the number of shards instead of being capped by one partition. This is why high-traffic DynamoDB tables are deliberately designed with synthetic, spread-out keys rather than natural ones.

**Prove it:** Implement three modes side by side — an outbox write (atomic Postgres transaction inserting both the business row and an outbox event, plus a separate relay button that drains the queue into DynamoDB), a deliberately-broken dual-write (toggle a forced DynamoDB failure and watch Postgres and DynamoDB counts diverge with no recovery path), and a hot-partition demo (write a batch with sharding off, all landing on one key, versus sharding on, spread across four).

---

## Level 9 — Store-per-bounded-context

**Concepts in this level's cluster:** bounded context (from Domain-Driven Design) applied to data storage; polyglot persistence — assigning each entity to the store whose model fits its access pattern; graceful degradation across independently-failing stores; documenting routing rationale as policy, not just code.

### Teaching

Each domain in a system should own exactly one store chosen for its access pattern — not the store the team happens to know best, and not one giant database forced to serve every kind of read. Picture a kitchen's tools: a chef doesn't cook pasta, chop vegetables, and whip cream all with the same knife. Each task gets an instrument chosen for it. A polyglot data layer applies the same idea to storage: the tool fits the job, and owning that choice at the domain boundary lets each bounded context evolve independently of the others. The failure mode this avoids is the opposite extreme — one Postgres instance (or one Mongo cluster) serving every entity, which works fine until, say, an 800-million-row activity log is degrading session-read latency in the same database, and now you're bolting on indexes, partitions, and read replicas to a store that was never shaped for that access pattern in the first place.

A **bounded context** (the Domain-Driven Design term) is a subsystem with its own model and its own language. Applying that to data means: each entity's CRUD lives in the store whose data model, consistency guarantee, and performance profile actually matches how that entity is accessed. A concrete three-way mapping:

| Entity | Store | Why it fits |
|---|---|---|
| User | PostgreSQL | Relational needs (email uniqueness, foreign-key references from sessions/activities), strong ACID guarantees, schema changes are rare and intentional |
| Session | Redis | Pure key/value access, TTL-based eviction replaces manual garbage collection, sub-millisecond reads on every authenticated request, and durability isn't needed — losing a session just costs a re-login, not real data |
| Activity | MongoDB | An append-only event log where each event type has a genuinely different payload shape (`page_view` carries a `url`, `purchase` carries `itemId` + `amount`) — forcing this into Postgres means either nullable columns for every possible field or a JSONB blob; in Mongo the document *is* the schema, so new event types ship without a migration |

Making this mapping explicit and queryable — a `/routing-table` endpoint that returns each entity's store assignment with its rationale — means the documentation for *why* a store was chosen lives next to the code that enforces it, not off in a wiki that drifts out of date.

**Graceful degradation** is a hard requirement in a polyglot architecture, not a nice-to-have, because these stores genuinely fail independently — they're separate services with separate uptime. If Postgres is down, the user routes should return a clear `503` with an actionable hint (e.g., which Docker profile to start) rather than crashing the whole process; Redis and MongoDB routes should follow the identical pattern. This is what makes a polyglot architecture safe to operate *incrementally* — you can bring services up one at a time during development, or lose one in production, without the whole system going dark.

**Prove it:** Wire three independent panels — a Postgres users panel with upsert-on-email semantics, a Redis sessions panel showing live TTL countdown and 404-on-expiry, and a MongoDB activities panel where different event types carry visibly different payload shapes — plus a health bar pinging all three in parallel and a routing-table endpoint that surfaces the rationale table above as data.

---

## Level 10 — Unified read-model pipeline

**Concepts in this level's cluster:** the read-model / projection / materialized view concept; source-of-truth vs. query-optimized copy; the bus as a decoupling mechanism between write path and materialization; a worker as the join-and-index component; why this beats a native materialized view; the resulting eventual-consistency tradeoff.

### Teaching

This is the capstone: a streaming pipeline that takes writes from source stores, joins them through a worker, and materializes one denormalized read-model into a search index — so query paths never touch the authoritative stores directly. Picture a restaurant kitchen: orders are written on slips pinned to a wheel (Postgres, the authoritative record). A runner pulls each slip off the wheel, walks to the counter to check the customer's dietary notes (the join), and types the full order onto a display screen in the dining room (OpenSearch, the read-model). Every table reads off that screen — nobody calls back to the kitchen for every question. The key insight: the wheel is the truth, but the screen is optimized for reading. They hold the same underlying facts, shaped differently for different jobs. If the screen goes dark, no data is lost — it can always be rebuilt from the wheel.

**The problem this solves.** A relational schema is normalized for write efficiency and integrity — one fact lives in one place, tied together by foreign keys — but every read then pays a join cost (`orders JOIN customers JOIN products`). At scale those joins get slow, and a normalized relational table can't easily sit behind a full-text search index that understands relevance and text analysis. A **read-model** (also called a projection or materialized view) is a separate, deliberately denormalized copy of the data, pre-joined and shaped for one specific query need. Because it's already joined, reads against it are cheap; because it lives in the right store (OpenSearch here), it inherits capabilities the source store never had — relevance ranking, text analysis, aggregations.

**The pipeline pattern** has three cooperating pieces:

1. **Source stores stay authoritative.** Postgres remains the system of record — it enforces referential integrity, transactions, and constraints. No query-optimization concern is allowed to leak backward into it; its only job is to be correct.
2. **A bus decouples writes from materialization.** When an order is created, the write path enqueues a lightweight job (just `{ orderId }`) and returns to the client immediately, without waiting for the read-model to catch up. A Redis-backed job queue (BullMQ in this PoC) persists that job across restarts and retries it on failure — the write path's latency is never coupled to the read-model's update latency.
3. **A worker consumes the bus, joins, and writes the projection.** The worker pulls the job, runs a JOIN against Postgres to resolve related data (e.g., customer name and email onto an order), and indexes one fully-enriched document into OpenSearch. That document already contains everything a search UI needs — no further database calls required at read time.

**Why not just use a database materialized view?** A native `MATERIALIZED VIEW` in Postgres is refreshed in full, on demand — it can't update incrementally in near-real-time, and it can't live in a different storage engine than its source. The bus-plus-worker model is incremental (one document updated per order, not a full rebuild), effectively real-time (the worker processes jobs on the order of milliseconds to about a second), and cross-store (Postgres feeding OpenSearch). The price paid for that flexibility is a small amount of operational complexity — an extra queue and an extra worker process to run and monitor.

**The consistency model this produces** is, again, eventual consistency: after a write lands in Postgres, the read-model lags by however long the worker takes to process that job — commonly well under a second, but never zero. That lag is entirely acceptable for a search UI, but it is *not* acceptable for a question like "did my payment actually go through?" — that kind of query must still hit the authoritative store directly. The architectural discipline this level exists to teach is exactly that: **use the right store for the right query**, even within a single feature, and be explicit about which queries are allowed to read from the eventually-consistent projection versus which must hit the source of truth.

**Prove it:** Wire a full pipeline — order creation writes to Postgres and enqueues a job; a worker dequeues it, joins against Postgres for customer details, and indexes an enriched document into OpenSearch with `refresh: wait_for`; a search panel then runs `multi_match` queries against OpenSearch only, never touching Postgres, while a status bar shows each of the three services' live health independently.

---

## Glossary

**Access pattern** — a concrete description of how data will be read or written (e.g., "look up by exact key," "range scan sorted by time," "free-text search") that should drive store and schema choice, rather than being an afterthought.

**Aggregation (search)** — a query that returns counts/buckets grouped by field value instead of matching documents; powers faceted navigation (e.g., "15 results in this tag").

**BM25** — the default probabilistic relevance-scoring function used by search engines like OpenSearch/Elasticsearch; incorporates term-frequency saturation and field-length normalization.

**Bounded context** — a Domain-Driven Design term for a subsystem with its own model and language; applied to data, it means each domain owns the store best suited to its access pattern.

**Cache hit / miss** — a hit means the requested key was present in the cache and returned immediately; a miss means it was absent, forcing a fallback to the slow source.

**Causal consistency** — a consistency model guaranteeing that if operation B causally follows operation A, every reader sees A before B, even without seeing every other operation.

**Columnar storage** — a physical layout that stores all values of one column contiguously, minimizing I/O for aggregation queries that touch few columns across many rows.

**Dual-write problem** — the data-loss hazard created by writing to two independent stores sequentially in one request, with no atomicity spanning both.

**Edge-ngram** — an analyzer technique that indexes every prefix of a token (e.g., "ap", "app", "appl") to support fast typeahead/prefix matching.

**Eventual consistency** — a model where a write is acknowledged once the primary records it, and replicas catch up asynchronously with no fixed time bound.

**Filter clause (search)** — a binary, unscored, cached match condition, best used on structured/keyword fields.

**Granule** — in ClickHouse's MergeTree, a chunk of rows (default 8,192) that can be skipped entirely if a query's filter, combined with the table's sparse ORDER BY index, proves it can't contain matches.

**Hit rate** — the fraction of requests served from cache versus falling through to the slow source; the primary health metric of a cache.

**Hot partition** — a DynamoDB throughput problem where all writes share one partition key, capping throughput at that single partition's ceiling regardless of provisioned capacity.

**Inverted index** — a data structure mapping each token to the list of documents containing it, enabling near-instant full-text lookup instead of a linear scan.

**Linearizable / strong consistency** — a model where writes are only acknowledged after quorum confirmation and reads also go through quorum, guaranteeing every read reflects the latest completed write.

**Outbox pattern** — writing a business record and an "intent to replicate" event together in one atomic transaction against a single store, then relaying that event to a second store asynchronously and idempotently.

**Partition key (PK) / Sort key (SK)** — DynamoDB's composite key: PK determines which physical partition stores an item; SK determines its sorted position within that partition, enabling range queries via `begins_with`.

**Polyglot persistence** — using multiple different store technologies within one system, each chosen for the entity/access pattern it serves best.

**Read-model / projection** — a denormalized, query-optimized copy of data derived from an authoritative source, kept updated asynchronously.

**Read-repair** — a mechanism where a coordinator, upon detecting replica disagreement during a read, writes the newest value back to stale replicas on the spot, converging them without a separate background job.

**Session consistency** — a model where a client is guaranteed to see its own writes (via session pinning) even though other clients may still observe stale data.

**Single-table design** — a DynamoDB modeling discipline that pushes relationships into the PK/SK key structure at write time so that every access pattern becomes a single, fast key-based query.

**TTL (Time To Live)** — a duration after which a store automatically expires/deletes a key, enforcing a bounded staleness contract.

**Vectorized execution** — processing whole arrays of column values at once (e.g., via SIMD) rather than interpreting a query row by row; a core reason columnar engines are fast at aggregation.

**Write-sharding** — appending a synthetic suffix to a hot partition key (e.g., a modulo counter) to spread writes across multiple physical partitions, trading read simplicity for write throughput.
