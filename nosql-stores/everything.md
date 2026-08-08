Nosql Stores. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/high-level-lesson.md)
5. [Store Picker](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/lessons/L01-store-picker.md)
6. [Redis Ttl Cache](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/lessons/L02-redis-ttl-cache.md)
7. [Document Plus Redis](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/lessons/L03-document-plus-redis.md)
8. [Single Table Design](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/lessons/L04-single-table-design.md)
9. [Opensearch Typeahead](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/lessons/L05-opensearch-typeahead.md)
10. [Columnar Olap](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/lessons/L06-columnar-olap.md)
11. [Eventual Consistency](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/lessons/L07-eventual-consistency.md)
12. [Outbox Dual Write](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/lessons/L08-outbox-dual-write.md)
13. [Store Per Context](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/lessons/L09-store-per-context.md)
14. [Unified Read Model](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/lessons/L10-unified-read-model.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/nosql-stores/dictionary.md)


Part 1. Index.

NoSQL Stores.

The ladder.
Pick the store, The five NoSQL families and the relational guarantee each abandons, ranked by primary access pattern with conflicts penalised harder than gaps.
Redis as a Cache (GET/SET/TTL), An in memory key/value store in front of a slow source: GET/SET EX/DEL/TTL, hit vs miss, TTL as a freshness contract, and graceful degradation when Redis is down.
Document stores & Redis structures, Embedding vs referencing in a document store, plus Redis sorted sets for always ranked leaderboards and lists used as FIFO queues.
Single table design, DynamoDB partition/sort keys, overloaded key attributes and prefix conditions so every enumerated access pattern becomes one query instead of a scan.
OpenSearch typeahead, Inverted index and analyzer pipeline, BM25 relevance with field boosting, filter vs scoring clauses, edge ngram prefix subfields and zero hit facet aggregations.
Columnar / OLAP, Row vs columnar storage and the scan cost gap, MergeTree sort order as a sparse index, LowCardinality encoding, and the same aggregation timed against both layouts.
Per store consistency models, Eventual, strong/linearizable, session and causal consistency as four points on a spectrum, made tangible with two diverging replicas and read repair.
Outbox pattern & dual write hazards, Why sequential writes to two stores diverge permanently, the outbox transaction plus relay worker that fixes it, and DynamoDB hot partitions solved by write sharding.
Store per bounded context, Routing each domain to the store matching its access pattern, Postgres for users, Redis for sessions, MongoDB for activities, with a routing table and independent graceful degradation.
Unified read model pipeline, Authoritative source plus a durable queue and a worker that joins and materializes one denormalized document into a search index, with an explicit lag contract and rebuild property.

Reference.
Rubric, rate yourself
Concepts, the route up
Dictionary, every term


Part 2. Rubric.

NoSQL Stores, Rubric.

Ten levels, one per lesson in this guide. Each level says what you can actually do at that rung, and then names the honest signal that you are stuck between it and the next one. Rate yourself where your understanding is reliable without looking things up, not where you have read the lesson once.

The through line of the whole ladder: NoSQL is not one thing. It is a handful of families that each abandoned a relational guarantee to buy a specific access pattern, plus the operational consequences of having chosen more than one of them.
Factual note: this guide stays qualitative about anything that drifts, client APIs, engine internals, capacity limits, exact command flags. Verify specifics against the current vendor docs before you ship.

Where to go next.
The route up, with the reasoning for the order: concepts.md
The lessons themselves: L01 becomes L10


Part 3. Concepts.

NoSQL Stores, Concepts.

This is the route up. Ten rungs, one per lesson, each with a Cluster (the ideas that rung owns) and a Handle (the smallest thing you can build that proves you hold it), plus, at every step, why this rung comes after the last one.

The ladder has a shape worth naming before you climb it. Rungs 1, 6 are about single stores: what each family gave up, what it bought, and how to use it well on its own. Rungs 7, 10 are about the consequences of owning more than one: the promise each store makes about freshness, the hazard of writing to two of them, the discipline of assigning one per domain, and finally the pipeline that makes the whole polyglot layer queryable again.

That break in the middle is deliberate. Every problem in the second half only exists because you succeeded at the first half.

Rung 1, Pick the store.

Cluster: the five families and the guarantee each one abandoned, key value (drops query language and relationships, buys O(1) hash lookup and built in expiry); document (drops fixed schema and multi table joins, buys self contained JSON trees); wide column (drops ad hoc queries, buys partition routed and clustering sorted range scans); search engine (drops fast single row writes and guaranteed freshness, buys an inverted index with relevance scoring); columnar/OLAP (drops point lookups and single row writes, buys column grouped, compressible scans). The one question that ranks them: what is your primary access pattern? And the case where the answer is still relational, genuine ad hoc many to many joins.

This rung is first because every later decision is downstream of it. "NoSQL" names a category by what it is not, which is useless for choosing; what you actually need is a map from workload shape to storage shape. The move that makes the map usable is to think in penalties rather than rewards. A store that merely lacks a feature you don't use costs you nothing; a store that actively conflicts with your dominant pattern costs you constantly. So you do not pick the store with the most things it is good at, you pick the one whose weaknesses are for patterns you don't have.

The kitchen framing carries the whole rung: the chef's knife is the right default and stays the right default, until the job is specific enough at enough volume that a specialised tool wins by a margin that stops being optional.

Handle: a scoring exercise over a set of access pattern statements where every store re ranks as you check patterns on and off, rewarding a store that favours a checked pattern and penalising, more heavily, one that conflicts with it, so the asymmetry between "not great at" and "actively wrong for" is visible rather than asserted.

Rung 2, Redis as a cache.

Cluster: the in memory key value store as short term memory in front of something slow; the four operations (GET, DEL, TTL); hit versus miss and the hit rate; why RAM changes the economics; TTL as a freshness contract whose worst case is exactly the TTL; explicit eviction as invalidation; degrading gracefully when the cache is unreachable.

Rung 1 told you key value wins when you always know the key. Rung 2 is the first place that actually pays off, and it is the smallest possible payoff, one store, one key, one value, no schema, no relationships. Starting here means you meet the two ideas that recur for the rest of the ladder in their simplest form: staleness and a second copy of the truth.

The mechanism is small enough to hold entirely. The first request misses, pays the slow path, writes the answer back with an expiry, and returns. Every subsequent request for that key hits and never touches the slow source, until the expiry fires and the cycle restarts. The TTL is the judgment call: it is a bet that the underlying value will not change for that many seconds, and an acceptance of being wrong for up to that long if it does. Everything about consistency later in this ladder is a more elaborate version of that sentence.

Two things worth building the habit for now, because they scale unchanged: namespace your keys so you can share an instance without collisions, and connect lazily with a liveness flag so a dead cache produces an actionable error instead of a crashed process.

Handle: a route that reports HIT or MISS, elapsed milliseconds, and remaining TTL for each request, plus a manual evict path, driven until you can watch the sequence flip miss, hit, hit, miss on its own and quote the measured speedup between the two paths.

Rung 3, Document model & Redis structures.

Cluster: embedding versus referencing and the update cost that separates them; the collection as a table without a fixed schema; querying within a document rather than across many; Redis beyond flat keys, the sorted set as an always ranked leaderboard with logarithmic inserts, and the list used push one end/pop the other as a FIFO queue; independent degradation when one of two stores is absent.

This rung comes third because it widens rung 2 in two directions at once. On the document side you graduate from "the value is an opaque blob" to "the value has structure you can query," which forces the first real modelling decision in the guide: staple the line items to the order, or keep them in a separate cabinet and reference them. Embedding means one read returns everything and no join exists to be slow, and it means a price change must be applied to every embedded copy. That is exactly right for a placed order, which captures the price at point of sale, and exactly wrong for data genuinely shared across parents.

On the Redis side you learn that the key value store from rung 2 was being used at a fraction of its capability. A sorted set holds members with scores and keeps them ordered at all times, so an atomic score increment on write makes the top N read a single round trip rather than a sort. A list pushed at one end and popped at the other is a queue. The point is not the specific commands, it is that reaching for the native structure beats rebuilding ranking or queueing in application code, and this instinct is what makes rung 10's pipeline feel obvious later.

Handle: an order write that lands an embedded document in the document store while atomically incrementing a customer's score in a sorted set and pushing a job onto a list, with each store's panel still functional when the other is down, so you can see that the two writes are genuinely independent.

Rung 4, Single table design.

Cluster: the composite key, a partition key that routes to a physical node, a sort key that orders items within it; overloading the key attributes so one partition holds several entity types; prefix conditions on the sort key to pull one type back out; modelling questions before entities; what the technique does not cover, ad hoc queries, analytics, and unanticipated patterns.

Rung 3 let you shape a record. Rung 4 makes you shape the keys, and that is a genuine inversion of habit: in relational design you model entities and derive queries; here you enumerate every screen and query first, then design keys that make each one a single lookup. The discipline of writing all the access patterns down before touching the schema is the practice, the key syntax is trivia by comparison.

The mechanism is the filing cabinet with one drawer and very careful labels. The partition key says which drawer; the sort key decides the order within it, so items of the same type cluster together and a prefix condition sweeps exactly that range. Because every read stays inside one partition, it is a logarithmic seek in a sorted structure rather than a scan, and that is the entire reason joins are neither available nor needed. The relationship was pushed into the keys at write time.

This rung earns its position because it is the first one where a wrong design cannot be patched at query time. Rungs 2 and 3 tolerate rethinking; here, an access pattern you failed to anticipate needs a secondary index or a separate path, not a different query. That lesson, some decisions are made at write time and are expensive to revisit, is the setup for the outbox and read model rungs later.

Handle: one table serving three named access patterns, a profile fetch, all posts for a user, all comments on a post, each as a single query with an explicit key condition, plus a raw dump of the table so you can see why the layout looks chaotic until you read the keys.

Rung 5, Search index & relevance.

Cluster: the inverted index as a different data structure, not a denormalized database; the analyzer pipeline applied identically at index time and query time; relevance scoring built on term frequency saturation and field length normalization; boosting one field over another; filter clauses (binary, non analyzed, cheap, cacheable) versus scoring clauses; a prefix analyzed subfield so typeahead hits the index on every keystroke; zero hit aggregations for facet counts.

Every store so far answers "give me the thing at this key." Rung 5 is the first one that answers a fundamentally different question, "which documents contain this word, and which of them is best?", and it needs a different structure to do it. That is why it sits here: you have now seen enough exact key stores to feel the gap that a substring scan over rows cannot close, both because it reads everything and because it has no notion of better.

Two ideas do the work. The analyzer turns text into tokens by the same pipeline on both sides, so the query and the stored document meet in the same normalized vocabulary, which is why a lookup replaces a scan. The scorer decides ranking with two intuitions: repetition helps but saturates, and a match in a short field counts for more than the same match buried in a long one. Deliberate boosting layers your domain knowledge on top, so a title match outranks a coincidental author match.

The design discipline of this rung is separating the two clause types. Structured criteria, tags, dates, identifiers, belong in filters: binary, run against non analyzed fields, cheap and cacheable, outside the scoring path. Free text belongs in scoring clauses. Combining them gets you "relevant and in this category" without paying to score the part that was never a matter of degree. The same index also serves facet counts through an aggregation that returns no documents at all, a foretaste of rung 6's insight that counting and scanning want a columnar layout.

Handle: a typeahead that runs the same query in two modes, one scored and boosted with typo tolerance and prefix matching, one plain prefix matching with equal scores, displayed side by side with the raw score for each hit, alongside a facet sidebar built from a zero hit aggregation.

Rung 6, Columnar / OLAP.

Cluster: row layout (one record's fields packed together) versus columnar layout (one field's values packed together); why an aggregation over two of twenty columns reads a fraction of the data; compression from similar neighbouring values; sort order as a sparse index that skips whole chunks; dictionary encoding for low cardinality strings; the rule, "give me one record" wants rows, "aggregate millions" wants columns; running both, with the analytical copy fed from the transactional one.

This is the last single store rung, and it completes the set from rung 1 by making the fifth family concrete. It belongs after search because both are read optimized structures you build alongside your system of record, and because rung 5's aggregation already showed you that counting wants a different physical layout than matching.

The mechanism is entirely about what gets read off disk. A row store must load a record's other nineteen columns to reach the one you are summing, because they share a page and the engine has no choice, which is exactly the property that makes it good at fetching or updating a whole record. A columnar store packs each column separately, so the aggregation touches only the files it needs, and neighbouring similar values compress well enough that the footprint shrinks too. On top of that, sorting the data by its common filter dimensions turns the sort order into a sparse index: filtered queries skip entire chunks without examining them.

The honest conclusion is not "columnar is faster." It is that the two layouts are optimal for opposite access patterns, which is why serious systems run both and feed one from the other. That sentence is also the bridge to the rest of the ladder, the moment you keep the same facts in two engines, you own a replication lag, and rung 7 is about naming exactly what that lag promises.

Handle: the same grouped aggregation run against a row shaped path and a columnar engine seeded from identical data, reported side by side, matching results proving correctness, differing elapsed times exposing the scan cost, and a row count control so you can watch the gap widen with volume.

Rung 7, Consistency models.

Cluster: the four promises, eventual (acknowledged at the primary, replicas catch up asynchronously, lagging reads return stale data); strong/linearizable (acknowledged only after a quorum confirms, reads through quorum, paying the slowest member on every operation); session (you always read your own writes, other sessions may lag); causal (an operation issued after observing another is seen in that order by everyone). Read repair as a convergence mechanism that runs on the read path itself.

The ladder pivots here. Everything before this rung was "use the right store well"; from here on it is "live with having chosen several." The first consequence of replication, and of rung 6's second copy, is that freshness stops being free, and the models above are the four prices on the menu.

Putting this before the outbox rung is deliberate. You cannot reason about the dual write hazard until you can say precisely what "the other store is behind" means and how far behind it is allowed to be. And you cannot evaluate a store's marketing claim until you notice that the model is a property of a deployment configuration, not of a product name: the same engine can offer stale reads by default and consistent reads on request, and quorum settings move a store along the spectrum without changing its logo.

Read repair is the concrete detail that keeps this rung from being abstract. When a read finds replicas disagreeing, the coordinator picks the newest value and writes it back to the stale ones right there in the read path, convergence without a background job. Seeing divergence and then watching a repair collapse it is what turns "eventually consistent" from a slogan into a mechanism with a visible timeline.

Handle: two replicas where writes land on the primary and the secondary visibly stays behind, with per key stale/in sync state, a manual read repair that pulls the current primary value across, and an event log recording each write and repair with before and after values so the propagation timeline is legible.

Rung 8, Outbox & dual write hazards.

Cluster: the dual write trap, two sequential writes to independent stores with a crash window between them, no compensating transaction and no coordinator; why blind retry duplicates and no retry leaves a permanent gap; the outbox fix, business record and event row committed in one transaction, with a separate relay draining un relayed events and retrying safely because the downstream write is idempotent on the same item; the tradeoff (durability bought with lag plus an extra table); hot partitions and write sharding.

Rung 7 gave you the vocabulary for lag. Rung 8 gives you the failure that lag hides: a system where one store is permanently missing writes looks, from the outside, exactly like one that is merely behind. That is what makes the dual write pattern so dangerous, the broken case and the healthy case are indistinguishable without an audit, so the divergence accumulates silently.

The fix is a reframe rather than a technique: convert a cross store problem into a single store problem. If the intent to replicate is written in the same transaction as the business record, then atomicity you already have covers both, and the second store never appears in the request path at all. A relay reads what has not yet been relayed and pushes it onward; a crash mid relay is harmless because un marked rows are simply re read, and repeating the downstream write of the same item changes nothing. What you have bought is durability; what you have paid is an explicit lag and one more table.

The rung closes with a second, physical hazard from the same family: a partition key with no spread routes every write to one physical partition, and that partition's throughput ceiling binds no matter how much capacity you provision globally. Sharding the key spreads the writes and turns reads into scatter gather, which is why high traffic tables are designed around synthetic keys rather than natural ones, a decision made back at rung 4's write time.

Handle: the same product write available two ways, an outbox path where the record and the event commit together and a relay later drains the queue, and a deliberately broken dual write path with an injectable failure, displayed against live counts from both stores so the divergence in the broken path is undeniable and unrecoverable without intervention.

Rung 9, Store per bounded context.

Cluster: a bounded context as a subsystem with its own model and language, and data routing that follows those boundaries; three concrete mappings, relational for entities with uniqueness constraints, references, and infrequent intentional schema change; key value with TTL for session state where eviction replaces cleanup and a loss costs a re login; a document store for an append only log whose payload shape varies per event type, so new types ship without migrations; the routing decision as policy that lives next to the code; graceful degradation as a hard requirement because the stores start and fail independently.

By rung 9 you can pick a store, use each family well, and reason about what it costs to keep the same facts in two places. This rung makes the picking architectural: the unit of choice is the domain, not the query, and owning that choice at a domain boundary is what lets each context evolve on its own schedule.

The failure mode being avoided is worth stating as sharply as the pattern. One instance serving every entity works right up until the append only table is enormous and the session reads are marginally too slow, and now you are adding indexes, partitions, and read replicas to a store that was never shaped for either pattern. The fix is not tuning; it is admitting that the three access patterns were always different and giving each one an instrument.

The operational half is not optional decoration. Once three stores start and fail independently, any one of them being down has to be a survivable, clearly reported condition rather than a crash, otherwise the architecture is only safe to operate when everything is already up, which is the same as not being safe to operate. And because the routing rationale is the most easily lost part of the design, it belongs where the code is, not in a document that drifts.

Handle: three entities routed to three different stores, each independently exercisable, with a live health view of all three, a routing endpoint that returns each entity's store and the reason for the assignment, and every response tagged with the store that served it.

Rung 10, Unified read model.

Cluster: why a schema normalized for write integrity makes every read pay a join, and why the source store cannot itself offer text ranking or analysis; the read model as a separate, pre joined, denormalized projection shaped for one query and living in the store with the right features; the three components, authoritative source, a durable queue that decouples the write path from materialization, and a worker that joins and indexes one enriched document; why this beats a full refresh materialized view (incremental, near real time, cross engine); the consistency contract, the projection lags by the worker's processing time; the rebuild property, since nothing lives only in the projection.

This is the top rung because it is the only one that requires all the others. It needs rung 1's sense of which store fits which read, rung 3's comfort with a denormalized document, rung 5's search index as the projection target, rung 7's vocabulary for the lag it introduces, rung 8's queue and worker instinct for never doing the second write inline, and rung 9's split of the data layer into contexts that now need to be queried together.

The pattern resolves the tension rung 9 created. Splitting by domain is right for writes and wrong for reads, the answers a user wants span contexts. The read model restores a single queryable surface without collapsing the split: the source stays authoritative and knows nothing about query optimization, the queue lets the write path return immediately, and the worker does the join once at materialization time so that read time pays nothing. The document it indexes contains everything a read needs, so serving a query makes no further calls to the source.

The two properties to hold onto are the contract and the safety net. The contract is that the projection is behind by however long the worker takes, which is fine for search and browsing and not fine for a question like whether a payment went through, that query still goes to the authoritative store. The safety net is that because the projection is derived, losing it entirely costs you a rebuild, not data. That asymmetry is what makes the whole polyglot architecture defensible: the copies can be wrong, briefly or catastrophically, and the truth survives.

Handle: an end to end pipeline where creating a record inserts into the authoritative store and enqueues a job, a worker joins across tables and indexes one enriched document, and the query path searches only the projection, with live status for all three services, and each service's absence producing a clear partial functionality state rather than a failure.

Where to go next.
Rate yourself rung by rung: rubric.md
The lessons: L01, L02, L03, L04, L05, L06, L07, L08, L09, L10
The big picture in one pass: high level lesson.md
Tooling across every rung: tools.md, and when it breaks: debug.md


Part 4. High Level Lesson.

NoSQL Stores: A Ten Level Mini Course.

NoSQL isn't one database technology, it's five distinct data structure families, plus the architecture patterns you need once you're running more than one of them at once. This lesson takes you from "which store do I even pick" all the way to "how do I run five stores in one system without them going out of sync or falling over." By the end you'll be able to: read an access pattern and name the right store family for it; design a DynamoDB single table schema; stand up a full text search index with relevance ranking; explain why columnar storage wins at analytics; reason precisely about consistency models; avoid the dual write data loss trap; assign the right store per bounded context; and build a real time denormalized read model pipeline that fuses multiple stores into one queryable view.

How to use this lesson. Read it top to bottom once, each level builds on the previous one's vocabulary. Then use it as a spoken Q&A reference: ask "explain read repair again" or "why does BM25 saturate term frequency" and use the relevant section to check your own explanation out loud.

The 10 Level Map.

Level 1, Pick the store.

Concepts in this level's cluster: the five NoSQL families (key value, document, wide column, search engine, columnar/OLAP); the "abandon a guarantee, gain a capability" tradeoff framing; access pattern first thinking as the deciding question.

Teaching.

Relational databases are the generalist tool, the chef's knife. They're capable at almost everything and are the correct default. But at a certain scale or shape of data, one of five specialized NoSQL families outperforms a relational database so dramatically that picking it stops being optional. The question that decides which one is never "what's trendy", it's always what is your primary access pattern?

Each family makes a deliberate trade: it gives up something relational databases guarantee, in exchange for a narrow superpower.
Key Value (Redis, Memcached, DynamoDB KV mode). Abandons query language, relationships, and schema entirely. Gains O(1) hash map lookup, in memory speed, and built in TTL/expiry. Under the hood it's a giant hash table: key in, blob of bytes out. It wins whenever you always know the exact key you want, a user ID, a session token, a cache key, and any "join" would happen in application code, not the store.
Document (MongoDB, Firestore, CouchDB). Abandons a fixed schema and multi table joins. Gains self contained JSON tree records where schema can differ document to document, and nested arrays/objects that avoid join overhead. Storage is BSON/JSON blobs indexed on an id plus optional secondary indexes. It wins when your "row" is naturally a hierarchical object, a product with variant sub arrays, a blog post with embedded comments, and you query within a document rather than across many.
Wide Column (Cassandra, ScyllaDB, HBase). Abandons flexible ad hoc queries, joins, and aggregates. Gains a partition key that routes data to the right node and a clustering key that keeps data sorted for range scans, built for billion row append only workloads. Storage is sorted rows inside a partition, think. It wins for IoT time series, event logs, and metrics: data that arrives in partition sorted order and is read back as a range.
Search Engine (Elasticsearch, OpenSearch, Typesense, Meilisearch). Abandons fast single row writes and guaranteed freshness. Gains an inverted index mapping every word to every document containing it, with relevance scoring, fuzzy matching, faceted filtering, and highlighting as first class features. Storage is segments of an inverted index (term becomes doc list) merged in the background. It wins whenever users type words into a box, a relational is a full table scan with no concept of relevance at all.
Columnar / OLAP (ClickHouse, BigQuery, Redshift, DuckDB). Abandons fast single row writes (columns are laid down in append only batches) and low latency point lookups. Gains the fact that values from the same column sit together on disk and compress together, so summing a field across 50 million rows reads only that one column, skipping the rest. It wins for dashboards, aggregation reports, and funnels, queries that scan many rows but touch few columns.

The decision method is checklist driven, not vibes driven: enumerate your actual access pattern statements (single key lookup? TTL expiry? free text search? wide analytical scans? complex many to many joins?) and score each store against them. A store that actively conflicts with one of your real patterns is worse than a merely suboptimal one, penalties should outweigh rewards in your own mental scoring. A few worked intuitions: "single key lookup + TTL + sub ms latency" points hard at Redis. "Free text queries" points hard at a search engine, and every other store looks weak by comparison. "Analytics + wide rows" points at columnar and wide column, with key value tanking. And critically: if you need real ad hoc many to many joins, every NoSQL family takes a penalty, that's the signal that the relational model is still the right tool.

Prove it: Build a checklist driven recommendation UI, eight access pattern checkboxes, five store cards that re rank live as you check boxes, each showing green "matched" and red "conflicting" pattern tags so the tradeoff is visible, not just the final verdict.

Level 2, Redis as a cache (GET/SET/TTL).

Concepts in this level's cluster: Redis as an in memory key value store; GET/SET/TTL/DEL as the four core operations; cache hit vs. miss and hit rate; the freshness contract that TTL enforces; graceful degradation when Redis is unavailable.

Teaching.

Redis sits in front of a slower data source as short term memory. The first request for a piece of data pays the full cost of computing or fetching it; every subsequent request for the same key gets the same answer back in milliseconds, until the TTL expires and the cycle resets. Picture a reference librarian who writes the answer on a sticky note the first time she's asked, everyone after that gets the sticky note instantly, until it falls off after its expiry date and the next asker triggers a fresh lookup.

Mechanically, Redis is a key/value store living entirely in RAM. GET on an existing key returns its value in under a millisecond. stores the value and tells Redis to delete the key itself after N seconds, no manual cleanup required. Once the key is gone (expired or evicted), the next GET returns nil, telling the application to fall back to the real data source. The four operations you reach for constantly: (return value or nil), (store with auto expiry), (manual eviction), (seconds remaining before expiry).

Why RAM matters: disk backed relational queries commonly run 100, 800 ms under load; Redis answers in 0.1, 2 ms. That gap between "hit the disk" and "hit RAM" is exactly where caching earns its keep, a real measured example shows roughly a 400 no speedup between a cache miss (an 800 ms simulated DB call) and a cache hit ( 2 ms).

Hit vs. miss is the vocabulary for whether the key was present. A miss means the app fell through to the slow path, computed the result, and wrote it into Redis for next time. A hit means the cached value came back immediately, and the slow source was never touched. Hit rate, hits over total requests, is the health metric for a cache: a high hit rate means the cache is doing its job.

TTL (Time To Live) is what keeps a cache from silently going stale forever. Without it, once something is cached it stays cached even after the underlying truth changes. With TTL, Redis enforces an explicit freshness contract: the worst case staleness a reader can ever see is exactly the TTL you chose. You tune TTL by weighing how often the underlying data actually changes against how much staleness your users can tolerate, a stock price and a user's display name deserve very different TTLs.

Two production shaped details worth internalizing: a cache key namespace prefix (e.g. ) avoids collisions when multiple apps share one Redis instance. And graceful degradation, checking a connectivity flag before every Redis call and returning a clear error (rather than crashing or hanging) when Redis is down, is the difference between "the cache is temporarily useless" and "the whole app is down because a nonessential dependency hiccuped." A known related failure mode worth naming even though it's solved at a later level: parallel requests during a miss, if ten concurrent requests all miss at once, naively they all fall through to the slow path simultaneously. That's the cache stampede problem.

Prove it: Build a endpoint that checks Redis first (returning HIT + elapsed time + remaining TTL) and on a miss simulates a slow call, computes a value, writes it with an EX TTL, and returns MISS + elapsed time, then watch the hit/miss pattern and the 400 no timing gap live as the TTL counts down and expires.

Level 3, Document stores & Redis structures.

Concepts in this level's cluster: embedding vs. referencing (normalization tradeoff) in document models; MongoDB's document/collection model; Redis sorted sets (ZSET) for ranked data; Redis lists as FIFO queues; independent store degradation.

Teaching.

Two stores here, each doing exactly what it's built for. MongoDB holds a whole order as one self contained JSON document, so reading it back is a single fetch with no join. Redis tracks a spending leaderboard and a job queue using data structures, sorted sets and lists, that are native to Redis itself, not bolted on abstractions.

Embedding vs. referencing is the core document modeling decision. Picture a paper order form: you can staple every line item directly to the order sheet (embedding, one document, one read, everything visible at a glance), or you can keep a separate filing cabinet of items and put a reference number on the order (referencing/normalization, good when items are shared across many orders and you don't want to duplicate them). MongoDB stores the order as one document with customer, total, status, placedAt, and an inline items array, no JOIN is ever needed, one findOne returns everything. The tradeoff surfaces the moment shared data changes: if an item's price changes, every embedded copy needs updating separately. For a placed order that's actually correct behavior, you want to capture the price at the point of sale, not have it silently drift.

Redis is not just a key value store, it's a toolbox of specialized structures, each suited to a different shape of problem:
Sorted set (ZSET). Every member has a numeric score, and the set is always kept ranked. atomically increments an existing score or creates a new entry, perfect for a live leaderboard where every new order should bump a customer's cumulative spend. returns the top 10 in descending order in one round trip. Under the hood this is backed by a skip list, giving O(log N) inserts and O(log N + result size) range reads, the set stays sorted continuously, not re sorted on each query.
List as a queue. LPUSH pushes onto one end, RPOP pops from the other, last in at the head, first out at the tail, which gives you FIFO ordering (first order in, first job popped by a worker). This PoC uses it directly; a production system would reach for BLPOP (blocking pop) or a dedicated queue library like BullMQ for reliable at least once delivery with retries, but the underlying data structure concept is identical.

A structural point that recurs throughout this whole course: when a route needs to write to two independent stores (Mongo + Redis here), each write should be attempted independently, so that if one store is down the other still succeeds, a route shouldn't fail entirely just because a secondary store is unavailable. That's graceful degradation applied at the multi store level, and it foreshadows Level 8's much harder problem: what happens when those two independent writes need to be atomic together, not just independently attempted.

Prove it: Place orders that insert an embedded MongoDB document, ZADD increment a Redis leaderboard, and LPUSH a queue job all from one write path; watch the leaderboard re rank live and pop queue jobs one by one while confirming each store keeps working even if the other is offline.

Level 4, Single table design (DynamoDB).

Concepts in this level's cluster: partition key (PK) and sort key (SK) as a hierarchical key; single table design as pushing relationships into keys at write time; overloading PK/SK across entity types; begins with sort key range queries; the limits of single table design (GSIs for unanticipated access patterns).

Teaching.

Single table design's guiding principle: design your table around your access patterns, not around your entities, and every query becomes a fast key lookup instead of a scan. Picture a filing cabinet with exactly one drawer. Instead of separate folders for customers, orders, and line items, everything goes in that one drawer, and what makes retrieval fast is the label on each sheet. A customer sheet is labeled; an order for that customer is labeled. Because labels sort alphabetically, all of one customer's orders sit next to each other, pulling them is a single grab from to.

DynamoDB is fundamentally a key value store, but the value is addressed by a hierarchical key: a mandatory partition key (PK) determines which physical node stores the item, and an optional sort key (SK) determines the item's position within a sorted B tree inside that partition. Every query that stays within one partition is O(log n), never a full scan.

Why single table? In a relational database you'd normalize into separate tables (users, posts, comments) and JOIN at query time. DynamoDB has no JOIN, so the trick is to push the "relationship" into the keys at write time so that reads become pure key lookups. Three canonical access patterns and their key shapes:

Each row maps to a single Query call, no secondary indexes, no scans, no joins.

The key design rules, in the order you actually apply them:
Start with access patterns, not entities. Enumerate every screen/query the application needs before touching the schema. This is a deliberate inversion of relational design, where you model entities first and derive queries later.
Overload PK/SK. The same PK/SK attribute names hold different entity types depending on the prefix, as a partition holds both (the profile) and (that user's posts). One item shape, many meanings, disambiguated by the prefix convention.
Hierarchical sort keys. exploits the sorted B tree to pull every item of a given type within a partition in one range query.
One table per application. Mixing entity types in one table reduces round trips, a post plus its comments is two queries (one per PK partition) rather than a cross table join that doesn't exist in DynamoDB anyway.

A concrete schema for a mini blog looks like this in one table:

What single table design does not solve is worth stating plainly: ad hoc queries, analytics, or any access pattern you didn't anticipate at design time. If you later need "all posts across all users," you add a Global Secondary Index (GSI) or a dedicated scan table, you don't redesign the primary key scheme. The whole discipline is front loading the list of access patterns; get that list wrong and the schema won't serve queries you didn't plan for.

Prove it: Seed one DynamoDB table with users/posts/comments under the PK/SK scheme above, then run three distinct Query calls, user profile (exact SK match), posts by user (begins with), comments on post (begins with), and show each returns in single digit milliseconds because it's a key lookup, not a scan.

Level 5, OpenSearch typeahead.

Concepts in this level's cluster: the inverted index; the analyzer pipeline (tokenize, lowercase, fold, stem); BM25 relevance scoring (term frequency saturation, field length normalization); filter clauses vs. query clauses; edge ngram analysis for prefix matching; aggregations for faceting.

Teaching.

A search index is not "a database you forgot to normalize", it's a fundamentally different data structure built to answer "which documents contain this word?" in milliseconds, ranked by how well each one matches. The mental model is a textbook's back of book index: instead of reading every page to find "B tree," you flip to the B section and see "B tree: pp. 42, 117, 203", direct lookup, no scanning. That's an inverted index: for every token, it stores the list of documents containing it (with position info so multi word phrases still work). A SQL has to scan every row sequentially with zero concept of ranking; an inverted index does neither of those things, lookup is O(1) into a token list, and every hit carries a relevance score.

The analyzer pipeline is what turns raw text into indexed tokens. Indexing a document runs it through: tokenize (split on whitespace/punctuation), lowercase, fold accents (ASCII folding), and optionally stem. "Designing Data Intensive Applications" becomes. Critically, the same analysis is applied to your search term at query time, so the comparison is apples to apples.

BM25 (Best Match 25) is the default relevance scorer, a probabilistic ranking function built on two key ideas. Term frequency saturation: ten occurrences of "data" in a document is a good signal, but not literally ten times as good as one occurrence, the scoring curve flattens out. Field length normalization: a matched word in a short title carries more significance than the same word buried in a long body, because it's a larger fraction of that field's content. Boosting title matches over author matches (commonly 3, 5 no ) lets a book titled "Introduction to Algorithms" outrank a book whose author happens to be named "Algorithm Smith", the match location matters, not just the match itself.

Filtering vs. scoring is the key design split for combining structured and free text conditions. A filter clause is binary, match or not, runs on a keyword field (unanalyzed), gets cached, and costs almost nothing. A query clause does matching and computes a relevance score. The rule of thumb: use filters for structured data (tags, dates, IDs) and query clauses for free text relevance. Combining must (scored) with filter (unscored, cached) inside a bool query gives you "relevant and in this category" efficiently, the filter narrows the candidate set cheaply, and only that narrowed set gets the more expensive scoring work.

Edge ngram analysis solves prefix search. Standard analysis tokenizes "applications" as one whole token, useless for typeahead, where the user has typed "appl" and expects a match. An edge ngram filter generates a family of prefixes from that token (ap, app, appl.) at index time, so each keystroke hits the inverted index directly rather than triggering an expensive wildcard scan. The practical pattern is to keep two representations of the same field, a standard analyzed title for scored relevance search, and a title.prefix subfield built with edge ngram, each serving a different query need from the same underlying data.

Aggregations answer a different kind of question: not "which documents match" but "how many documents have each value of this field." A terms aggregation with (meaning "return zero documents") tells the engine to skip returning any hits and just count buckets by value, reading that from a doc value column (a separate sorted, columnar structure from the inverted index). This is exactly how faceted navigation, "15 results in 'distributed systems'", works at search scale, without ever materializing the matching documents themselves.

Prove it: Build a typeahead search box (debounced) against a books index with a relevance mode (fuzzy multi match + phrase prefix boosting + BM25 scores displayed) and a filter mode (phrase prefix only, all scores equal) toggle side by side, plus a tag facet sidebar populated by a zero hit terms aggregation.

Level 6, Columnar / OLAP.

Concepts in this level's cluster: row oriented vs. column oriented physical storage; why columnar layout minimizes scan cost for aggregation; ClickHouse's MergeTree engine (parts, background merges, ORDER BY as a sparse index, granule skipping); vectorized execution; low cardinality dictionary encoding; the OLTP vs OLAP split as an architecture decision.

Teaching.

A columnar store groups all the values for each column together on disk, so an analytics query that only touches 2 of 20 columns reads roughly a tenth of the data, that's the whole scan cost gap in one sentence. Picture a spreadsheet printed as a bound book (row storage): to total the "Amount" column you must flip every page, glancing at every other column along the way, because a row is a physical unit on the page. Now picture a filing cabinet with one drawer per column (columnar storage): to total "Amount" you open exactly one drawer and ignore the other nineteen. At a thousand rows the difference is a few extra page flips. At a billion rows it's the gap between a three second dashboard and one that times out.

Row storage (PostgreSQL, MySQL, most OLTP engines) packs together on a disk page, one row at a time. A query that sums 10 million amount values still loads every other column into memory too, because the storage engine physically has no choice, they share the same page. This is exactly right for OLTP workloads: fetching or updating one full record (a user, an order) is the common case, and packing a full row together is efficient for that.

Columnar storage (ClickHouse, DuckDB, Parquet/BigQuery) instead packs one column at a time, all amount values contiguous, all product values contiguous, and so on. touches only those two column files; nothing else is read. A useful side effect: similar values sitting side by side compress far better, so the on disk footprint shrinks too.

ClickHouse's MergeTree engine is the canonical OLAP mechanism worth understanding concretely. Data is ingested in parts, and background merges coalesce those parts over time. The table's clause acts as a sparse index, queries filtered on those leading dimensions can skip entire granules (8,192 row chunks by default) without reading them at all, because the sparse index knows which granules could possibly contain matching values. On top of that, aggregation queries use vectorized execution, SIMD operations applied over whole column arrays at once, instead of interpreting the query row by row, which is a second, independent speed multiplier layered on top of "read fewer bytes."

A concrete storage optimization worth naming: dictionary encodes a string column that has fewer than roughly 10,000 distinct values (like product or region), storing small integer codes instead of repeated strings, cutting both I/O and compression ratio simultaneously.

The fundamental rule this level exists to teach: if your access pattern is "give me one record," use a row store; if it's "aggregate millions of records," use a columnar store. These aren't competitors, many production systems run both, a Postgres OLTP database feeding a ClickHouse replica via change data capture, so each query type lands on the engine actually built for it. That pairing is a preview of the store per context thinking that Levels 9 and 10 formalize.

Prove it: Seed identical rows into both a plain JS array (simulating row storage, iterate every field including unused ones) and a ClickHouse MergeTree table, then run the same against both and compare elapsed time, the gap should widen visibly as row count grows.

Level 7, Per store consistency models.

Concepts in this level's cluster: eventual consistency; strong/linearizable consistency; session consistency; causal consistency; read repair as a convergence mechanism.

Teaching.

Every distributed store makes a specific promise about how fresh your reads are, and that promise differs sharply between systems like Redis Cluster, Cassandra, DynamoDB, and Postgres. Knowing precisely which model a given store gives you, and why, is what separates an engineer who merely uses distributed systems from one who designs them.

Picture a shared whiteboard in two conference rooms connected by a one way pneumatic tube. You write on board A; sometime later, seconds, minutes, no fixed bound, it appears on board B. Anyone reading board B before the tube delivers sees stale data. That's eventual consistency: both boards will agree eventually, with no guarantee of exactly when. Now picture an alternative: before your write on A is even confirmed, an attendant physically walks to room B and copies it there. Now any read from B is always fresh, but that attendant's walk makes every single write slower. That's strong (linearizable) consistency.

The four models sit at four points on that spectrum:
Eventual consistency. A write is ACKed as soon as the primary records it; replicas catch up asynchronously in the background. Redis Cluster, Cassandra at W=1/R=1, and DynamoDB standard reads all work this way. A read from a lagging replica returns stale data, openly, the store doesn't hide the gap, it just doesn't close it synchronously.
Strong / linearizable consistency. A write is only ACKed after a quorum of replicas confirms it, and reads also go through quorum. Postgres with synchronous replication, etcd, ZooKeeper, and DynamoDB's strongly consistent reads  all work this way. Every read reflects the latest globally completed write, the cost is that every operation waits for the slowest quorum member.
Session consistency. A pragmatic middle ground: the store tracks your session (or pins you to the same replica), so you always see your own writes, even though other sessions may still be lagging behind. DynamoDB global tables default to this behavior; Redis Sentinel achieves it by pinning reads to the same primary within one client connection.
Causal consistency. If write B was issued after the client observed write A, every other reader is guaranteed to see A before B, even if they haven't seen everything else. This requires mechanisms like vector clocks to track "happened before" relationships. MongoDB's causal sessions (4.0+) and some Cassandra deployments implement this.

Read repair is the concrete mechanism eventually consistent stores like Cassandra and Riak use to converge replicas without a separate background job. When a coordinator node reads from multiple replicas and finds they disagree, it picks the newest value (by timestamp or version vector) and writes that value back to the stale replicas, during the read path itself, opportunistically, rather than on a schedule. This makes the divergence and convergence cycle observable directly: write a value to a primary replica, watch a second, lagging replica hold the old value (visibly "dirty"/stale), then trigger a repair and watch the second replica converge to the primary's current value. Repeated writes before a repair simply leave the lagging replica further behind, a repair always pulls whatever the primary's current value is, so it converges to the latest state, never to an intermediate one.

Prove it: Simulate a primary (Redis backed) and a lagging replica (in memory), write different values in sequence to the primary while the replica visibly holds stale data tagged "stale," then trigger read repair per key or in bulk and watch replicas flip to "in sync", building a live event log of the whole divergence then convergence timeline.

Level 8, Outbox pattern & dual write hazards.

Concepts in this level's cluster: the dual write problem; the outbox pattern (atomic write + relay); idempotent replay; DynamoDB hot partitions and write sharding.

Teaching.

When two stores must stay in sync, writing to both sequentially inside one request is a trap: crash between the two writes and you get permanent, silent data loss with no compensating transaction and no coordinator to fix it. Picture a post office clerk asked to (1) log a letter in the ledger and (2) stamp it for delivery. Done as two separate steps, a fire alarm between them leaves an unstamped letter with no record that it even needs stamping. Done the outbox way, log the letter and drop a note in an outbox tray in one motion, even a mid process interruption leaves the tray always consistent with the ledger, because they were written together.

The dual write problem, concretely: succeeds; then crashes, times out, or gets throttled. After step 1, Postgres has the row; after the crash, DynamoDB doesn't, and there's no distributed transaction spanning both stores to roll back or complete the pair. Retrying the second write blindly risks duplicates; not retrying leaves the gap open permanently. This is not a rare edge case, mobile clients drop connections, serverless functions time out, and provisioned throughput exceptions really happen, the dual write pattern fails continuously at any real scale.

The outbox pattern converts a cross store problem into a single store problem. The business record and the intent to replicate are written together in one atomic transaction against the first store:

Either both rows land, or neither does, that's the atomicity guarantee a single database transaction already gives you for free. The second store (DynamoDB) is never touched inside the request path at all. A separate relay process reads, writes each pending event to DynamoDB, and marks it done. If the relay itself crashes mid flight, it simply re reads the unmarked rows on restart and retries them, and because DynamoDB's PutItem on the same item is idempotent, duplicate delivery from a retry is harmless, not a correctness bug.

The explicit tradeoff you're accepting: the two stores are now eventually consistent, DynamoDB lags Postgres by however fast the relay runs. In exchange you get durability: no write is ever silently lost, only briefly delayed. That's a much better failure mode than permanent, undetectable divergence.

DynamoDB hot partitions is a separate but related throughput hazard. DynamoDB splits items across physical partitions by hashing the partition key, and each partition can serve roughly a fixed write capacity ceiling (around 1,000 write capacity units per second) regardless of how much total capacity you've provisioned globally. If every write shares the same partition key, say, all of that traffic lands on one physical partition and you hit the ceiling immediately no matter how generously you've provisioned the table overall. The fix is write sharding: append a shard suffix derived from a low cardinality counter or modulo, e.g., spreading writes across several physical shards. The cost is that reads now become scatter gather, query every shard and merge results, but write throughput now scales with the number of shards instead of being capped by one partition. This is why high traffic DynamoDB tables are deliberately designed with synthetic, spread out keys rather than natural ones.

Prove it: Implement three modes side by side, an outbox write (atomic Postgres transaction inserting both the business row and an outbox event, plus a separate relay button that drains the queue into DynamoDB), a deliberately broken dual write (toggle a forced DynamoDB failure and watch Postgres and DynamoDB counts diverge with no recovery path), and a hot partition demo (write a batch with sharding off, all landing on one key, versus sharding on, spread across four).

Level 9, Store per bounded context.

Concepts in this level's cluster: bounded context (from Domain Driven Design) applied to data storage; polyglot persistence, assigning each entity to the store whose model fits its access pattern; graceful degradation across independently failing stores; documenting routing rationale as policy, not just code.

Teaching.

Each domain in a system should own exactly one store chosen for its access pattern, not the store the team happens to know best, and not one giant database forced to serve every kind of read. Picture a kitchen's tools: a chef doesn't cook pasta, chop vegetables, and whip cream all with the same knife. Each task gets an instrument chosen for it. A polyglot data layer applies the same idea to storage: the tool fits the job, and owning that choice at the domain boundary lets each bounded context evolve independently of the others. The failure mode this avoids is the opposite extreme, one Postgres instance (or one Mongo cluster) serving every entity, which works fine until, say, an 800 million row activity log is degrading session read latency in the same database, and now you're bolting on indexes, partitions, and read replicas to a store that was never shaped for that access pattern in the first place.

A bounded context (the Domain Driven Design term) is a subsystem with its own model and its own language. Applying that to data means: each entity's CRUD lives in the store whose data model, consistency guarantee, and performance profile actually matches how that entity is accessed. A concrete three way mapping:

Making this mapping explicit and queryable, a endpoint that returns each entity's store assignment with its rationale, means the documentation for why a store was chosen lives next to the code that enforces it, not off in a wiki that drifts out of date.

Graceful degradation is a hard requirement in a polyglot architecture, not a nice to have, because these stores genuinely fail independently, they're separate services with separate uptime. If Postgres is down, the user routes should return a clear with an actionable hint (e.g., which Docker profile to start) rather than crashing the whole process; Redis and MongoDB routes should follow the identical pattern. This is what makes a polyglot architecture safe to operate incrementally, you can bring services up one at a time during development, or lose one in production, without the whole system going dark.

Prove it: Wire three independent panels, a Postgres users panel with upsert on email semantics, a Redis sessions panel showing live TTL countdown and 404 on expiry, and a MongoDB activities panel where different event types carry visibly different payload shapes, plus a health bar pinging all three in parallel and a routing table endpoint that surfaces the rationale table above as data.

Level 10, Unified read model pipeline.

Concepts in this level's cluster: the read model / projection / materialized view concept; source of truth vs. query optimized copy; the bus as a decoupling mechanism between write path and materialization; a worker as the join and index component; why this beats a native materialized view; the resulting eventual consistency tradeoff.

Teaching.

This is the capstone: a streaming pipeline that takes writes from source stores, joins them through a worker, and materializes one denormalized read model into a search index, so query paths never touch the authoritative stores directly. Picture a restaurant kitchen: orders are written on slips pinned to a wheel (Postgres, the authoritative record). A runner pulls each slip off the wheel, walks to the counter to check the customer's dietary notes (the join), and types the full order onto a display screen in the dining room (OpenSearch, the read model). Every table reads off that screen, nobody calls back to the kitchen for every question. The key insight: the wheel is the truth, but the screen is optimized for reading. They hold the same underlying facts, shaped differently for different jobs. If the screen goes dark, no data is lost, it can always be rebuilt from the wheel.

The problem this solves. A relational schema is normalized for write efficiency and integrity, one fact lives in one place, tied together by foreign keys, but every read then pays a join cost. At scale those joins get slow, and a normalized relational table can't easily sit behind a full text search index that understands relevance and text analysis. A read model (also called a projection or materialized view) is a separate, deliberately denormalized copy of the data, pre joined and shaped for one specific query need. Because it's already joined, reads against it are cheap; because it lives in the right store (OpenSearch here), it inherits capabilities the source store never had, relevance ranking, text analysis, aggregations.

The pipeline pattern has three cooperating pieces:
Source stores stay authoritative. Postgres remains the system of record, it enforces referential integrity, transactions, and constraints. No query optimization concern is allowed to leak backward into it; its only job is to be correct.
A bus decouples writes from materialization. When an order is created, the write path enqueues a lightweight job (just ) and returns to the client immediately, without waiting for the read model to catch up. A Redis backed job queue (BullMQ in this PoC) persists that job across restarts and retries it on failure, the write path's latency is never coupled to the read model's update latency.
A worker consumes the bus, joins, and writes the projection. The worker pulls the job, runs a JOIN against Postgres to resolve related data (e.g., customer name and email onto an order), and indexes one fully enriched document into OpenSearch. That document already contains everything a search UI needs, no further database calls required at read time.

Why not just use a database materialized view? A native in Postgres is refreshed in full, on demand, it can't update incrementally in near real time, and it can't live in a different storage engine than its source. The bus plus worker model is incremental (one document updated per order, not a full rebuild), effectively real time (the worker processes jobs on the order of milliseconds to about a second), and cross store (Postgres feeding OpenSearch). The price paid for that flexibility is a small amount of operational complexity, an extra queue and an extra worker process to run and monitor.

The consistency model this produces is, again, eventual consistency: after a write lands in Postgres, the read model lags by however long the worker takes to process that job, commonly well under a second, but never zero. That lag is entirely acceptable for a search UI, but it is not acceptable for a question like "did my payment actually go through?", that kind of query must still hit the authoritative store directly. The architectural discipline this level exists to teach is exactly that: use the right store for the right query, even within a single feature, and be explicit about which queries are allowed to read from the eventually consistent projection versus which must hit the source of truth.

Prove it: Wire a full pipeline, order creation writes to Postgres and enqueues a job; a worker dequeues it, joins against Postgres for customer details, and indexes an enriched document into OpenSearch with; a search panel then runs multi match queries against OpenSearch only, never touching Postgres, while a status bar shows each of the three services' live health independently.

Glossary.

Access pattern, a concrete description of how data will be read or written (e.g., "look up by exact key," "range scan sorted by time," "free text search") that should drive store and schema choice, rather than being an afterthought.

Aggregation (search), a query that returns counts/buckets grouped by field value instead of matching documents; powers faceted navigation (e.g., "15 results in this tag").

BM25, the default probabilistic relevance scoring function used by search engines like OpenSearch/Elasticsearch; incorporates term frequency saturation and field length normalization.

Bounded context, a Domain Driven Design term for a subsystem with its own model and language; applied to data, it means each domain owns the store best suited to its access pattern.

Cache hit / miss, a hit means the requested key was present in the cache and returned immediately; a miss means it was absent, forcing a fallback to the slow source.

Causal consistency, a consistency model guaranteeing that if operation B causally follows operation A, every reader sees A before B, even without seeing every other operation.

Columnar storage, a physical layout that stores all values of one column contiguously, minimizing I/O for aggregation queries that touch few columns across many rows.

Dual write problem, the data loss hazard created by writing to two independent stores sequentially in one request, with no atomicity spanning both.

Edge ngram, an analyzer technique that indexes every prefix of a token (e.g., "ap", "app", "appl") to support fast typeahead/prefix matching.

Eventual consistency, a model where a write is acknowledged once the primary records it, and replicas catch up asynchronously with no fixed time bound.

Filter clause (search), a binary, unscored, cached match condition, best used on structured/keyword fields.

Granule, in ClickHouse's MergeTree, a chunk of rows (default 8,192) that can be skipped entirely if a query's filter, combined with the table's sparse ORDER BY index, proves it can't contain matches.

Hit rate, the fraction of requests served from cache versus falling through to the slow source; the primary health metric of a cache.

Hot partition, a DynamoDB throughput problem where all writes share one partition key, capping throughput at that single partition's ceiling regardless of provisioned capacity.

Inverted index, a data structure mapping each token to the list of documents containing it, enabling near instant full text lookup instead of a linear scan.

Linearizable / strong consistency, a model where writes are only acknowledged after quorum confirmation and reads also go through quorum, guaranteeing every read reflects the latest completed write.

Outbox pattern, writing a business record and an "intent to replicate" event together in one atomic transaction against a single store, then relaying that event to a second store asynchronously and idempotently.

Partition key (PK) / Sort key (SK), DynamoDB's composite key: PK determines which physical partition stores an item; SK determines its sorted position within that partition, enabling range queries via begins with.

Polyglot persistence, using multiple different store technologies within one system, each chosen for the entity/access pattern it serves best.

Read model / projection, a denormalized, query optimized copy of data derived from an authoritative source, kept updated asynchronously.

Read repair, a mechanism where a coordinator, upon detecting replica disagreement during a read, writes the newest value back to stale replicas on the spot, converging them without a separate background job.

Session consistency, a model where a client is guaranteed to see its own writes (via session pinning) even though other clients may still observe stale data.

Single table design, a DynamoDB modeling discipline that pushes relationships into the PK/SK key structure at write time so that every access pattern becomes a single, fast key based query.

TTL (Time To Live), a duration after which a store automatically expires/deletes a key, enforcing a bounded staleness contract.

Vectorized execution, processing whole arrays of column values at once (e.g., via SIMD) rather than interpreting a query row by row; a core reason columnar engines are fast at aggregation.

Write sharding, appending a synthetic suffix to a hot partition key (e.g., a modulo counter) to spread writes across multiple physical partitions, trading read simplicity for write throughput.


Part 5. Store Picker.

Pick the store.
NoSQL isn't one thing, it's five very different families, each built around a specific access pattern that relational databases handle poorly at scale.

Intuition.

Think of storage as tools in a kitchen. A chef's knife works for almost everything, but if you're slicing 10,000 carrots a day you buy a mandoline, not because the knife is wrong, but because the job is specific enough to deserve a specialised tool.

Relational databases are the chef's knife: capable, well understood, and the right default. But at a certain scale or shape of data, one of five specialised families outperforms them so dramatically that the right choice stops being optional.

The problem is that "just use Postgres" and "just use MongoDB" are both popular knee jerk answers. The correct answer is always: what is your primary access pattern?

What's actually happening.

Each NoSQL family abandons a relational guarantee in exchange for something specific:

Key Value (Redis, Memcached, DynamoDB KV mode)
Abandons: query language, relationships, schema.
Gains: O(1) hash map lookup, in memory speed, built in TTL/expiry.
How it stores: a giant hash table, key becomes blob of bytes. That's it.
When it wins: you always know the exact key (user ID, session token, cache key). Any join would be done in application code.

Document (MongoDB, Firestore, CouchDB)
Abandons: fixed schema, multi table joins.
Gains: each record is a self contained JSON tree; schema can differ between records; nested arrays/objects avoid join overhead.
How it stores: BSON or JSON blobs indexed on id plus optional secondary indexes.
When it wins: your "row" is naturally a hierarchical object (a product with variant sub arrays, a blog post with embedded comments). You query within a document, not across many.

Wide Column (Cassandra, ScyllaDB, HBase)
Abandons: flexible queries, joins, ad hoc aggregates.
Gains: a partition key routes data to the right node; a clustering key keeps data sorted for range scans. Designed for billion row, append only workloads.
How it stores: sorted rows inside a partition. Think.
When it wins: IoT time series, event logs, metrics, data that arrives in partition sorted order and is read as a range.

Search Engine (Elasticsearch, OpenSearch, Typesense, Meilisearch)
Abandons: fast single row writes, guaranteed freshness.
Gains: an inverted index maps every word to every document that contains it; relevance scoring, fuzzy matching, faceted filtering, highlighting, all first class.
How it stores: segments of an inverted index (term becomes doc list), eventually merged in the background.
When it wins: users type words into a box. Relational is a full table scan and has no relevance concept.

Columnar / OLAP (ClickHouse, BigQuery, Redshift, DuckDB)
Abandons: fast single row writes (column layout is append only batches), low latency point lookups.
Gains: rows in the same column are stored together and compressed together. Summing ad spend across 50M rows reads only one column off disk, skipping 99% of the data.
How it stores: column files on disk. Reading the revenue column for a billion events means reading one narrow file.
When it wins: dashboards, aggregation reports, funnels, any query that scans many rows but touches few columns.

Walkthrough.

The PoC is a checklist driven recommendation engine. On the left are eight access pattern statements, check every one that describes your workload. On the right, all five store families re rank in real time.

Scoring rules: each checked pattern gives +2 to every store that favours it and −3 to every store that is hurt by it. The penalty is heavier than the reward because a store that actively mismatches your workload is worse than a weaker but not broken alternative.

Verdict badges:
"great fit" (green), score ≥ 2: this store was purpose built for your patterns.
"possible" (amber), score ≥ 0: neutral; workable but not optimal.
"poor fit" (red), score 0: at least one of your patterns conflicts with what this store does well.

Matched pattern tags appear on each card, green tags show which checked patterns the store handles well, red tags show where friction lies. This mirrors how a real architecture review works: you don't pick the store with the most green tags, you pick the one whose red tags are for patterns you don't actually have.

Try these scenarios to build intuition:
Check only "single key lookup" + "TTL expiry" + "sub ms latency" becomes Redis wins by a wide margin.
Check only "free text queries" becomes a search engine wins; every other store gets a poor rating.
Check only "analytics" + "wide rows" becomes Columnar and Wide Column lead; KV tanks.
Check "relations" (complex many to many joins needed) becomes every NoSQL family takes a penalty, surfacing the point that if you need real ad hoc joins, the relational model is still king.

Tools.
React useState, drives the set of selected patterns; the entire ranking is derived from that one piece of state with no extra state needed, demonstrating how to keep derived data as computed values rather than synced state.
(AnimatePresence + layout), animates the store cards as they re order; the layout prop tells Framer to interpolate position changes automatically, use this any time you re sort a list and want smooth visual feedback instead of a jump.
Redis CLI, the real key value store; use to set with TTL, to check remaining time, MONITOR to watch live commands, reach for it when debugging cache hits/misses in production.
MongoDB Compass, GUI for browsing document collections; use it to inspect schema drift (documents with different shapes) and to build/explain index plans.
/ nodetool, Cassandra's built in load tester and admin tool; use to see partition key distribution and catch hot partitions.
Kibana / OpenSearch Dashboards, visualisation layer over Elasticsearch; use the Dev Tools console  to hand craft queries and understand scoring before writing application code.
ClickHouse EXPLAIN +, run to see which columns a query reads; use the benchmark tool to verify that column pruning actually reduces scan time.
Chrome DevTools becomes Network panel, when any of these stores is called from a frontend, the Network panel shows raw request/response time; use it to confirm a cache hit is actually faster than a DB call.


Part 6. Redis Ttl Cache.

Redis as a Cache (GET/SET/TTL).
Redis sits in front of your database as a lightning fast short term memory: the first call pays the slow DB cost, every subsequent call gets the same answer back in milliseconds, until the TTL expires and the cycle starts again.

Intuition.

Think of a reference librarian who memorizes answers. The first time you ask "What's the capital of France?", they walk to the shelves, find the atlas, and read you "Paris." Then they write it on a sticky note on their desk. The next ten people who ask get "Paris" instantly, the librarian never touches the shelves again. But the sticky note has an expiry date: after a set time it falls off, and the next person triggers another trip to the shelves. That sticky note is your Redis.

What's actually happening.

Redis is a key/value store that lives entirely in RAM. A GET on a key that exists returns its value in under a millisecond. A stores the value and schedules Redis itself to delete the key after N seconds, you never have to clean it up manually. When the key is gone (expired or manually evicted), the next GET returns nil and your application knows to go back to the real data source.

The three operations you reach for constantly:

Why RAM? Disk I/O is measured in milliseconds; RAM access in nanoseconds. A relational DB query that does even a simple index scan is 100, 800 ms in a loaded system. Redis answers in 0.1, 2 ms. That gap is where caching lives.

Cache hit vs miss. A miss means the key was absent, the app fell through to the slow source, computed the result, and wrote it to Redis. A hit means the key was present, the app returned the cached value immediately, never touching the slow source. The ratio of hits to total requests is your hit rate; a high hit rate means the cache is doing its job.

TTL (Time To Live). Without TTL, stale data lives forever. With TTL, Redis enforces a freshness contract: the worst case staleness is exactly the TTL. You tune TTL based on how often the underlying data changes and how much staleness your users can tolerate.

Walkthrough.

A Fastify backend (server.ts) and a React client (Demo.tsx) together make the hit/miss cycle visible in real time.

Connecting to Redis. server.ts creates an ioredis client with so the server starts without crashing even if Redis isn't running. It listens for ready (sets ) and error (sets ). Every route checks redisOk before touching Redis; if Redis is down it returns a 503 with a plain English hint to run the docker profile, the same degrade gracefully pattern you'd use in production. This is the main route:
Build the cache key: (the namespace prefix avoids collisions with other apps sharing the same Redis instance)., if the result is not null, return it immediately as a HIT with elapsedMs and the remaining TTL from.
On a nil (miss): wait 800 ms (setTimeout) to simulate an expensive DB call, compute a deterministic hash of the key, write it with, and return a MISS response. Calls. This is how you simulate TTL expiry on demand, or how you'd implement explicit cache invalidation when the underlying data changes. Returns so the client can show the "Redis is not reachable" banner before the first real request.

Client. The React demo has two controls, cache key text and TTL number, and two buttons:
Fetch value calls and appends the result to the log. Watch source flip as the TTL expires.
Evict key calls and inserts a marker in the log. The very next "Fetch value" will be a MISS.

A setInterval in the client ticks every second and decrements ttlRemaining on every log entry in local state, so you can watch the countdown live without re fetching from the server.

The sidebar panel tracks average MISS timing vs average HIT timing and shows the speedup multiplier. A typical run shows 800 ms for MISSes and 2 ms for HITs, roughly a 400 no speedup, which is the whole point.

Edge cases the PoC exercises:
Parallel requests during a miss (both go to the slow path here, fixing that is the cache stampede problem, L05).
TTL = 1 s: watch the key expire in real time.
Manual eviction mid TTL: forces an out of band MISS.
Redis unavailable: the server returns 503 and the client shows the docker hint banner, no crash, no unhandled rejection.

Tools.
Redis, the in memory key/value store; use it wherever you need sub millisecond reads and can tolerate data that is seconds (or minutes) stale.
ioredis, the Node.js Redis client; use + connect in a try/catch for graceful startup; use, for the four operations shown here.
Fastify, the HTTP layer; handles the, and routes with typed querystring generics., the Redis command line shell; run to watch every GET/SET/DEL the server issues in real time. Run to inspect remaining TTL directly. Invaluable for debugging cache behavior., list all live cache keys in the namespace; useful to verify eviction actually happened.
Chrome DevTools becomes Network, inspect the response JSON for source, elapsedMs, and ttlRemaining; compare two consecutive requests to the same key to see the timing gap.
Chrome DevTools becomes Console, log around a fetch call to measure round trip latency from the browser's perspective.
curl / HTTPie, fire requests from the terminal: twice in quick succession to see HIT/MISS without the UI.
Docker Compose, spins up the Redis container the server connects to; the canonical way to get Redis running locally in this repo.


Part 7. Document Plus Redis.

Document stores & Redis structures.
Two stores, each doing what it does best: MongoDB holds a whole order as a single JSON document so you fetch it in one read; Redis tracks spending ranks and queues jobs using its native sorted set and list structures in microseconds.

Intuition.

Embedding vs referencing. Imagine a paper order form. You could staple every line item directly onto the order sheet, one staple, all the data, one glance. That is embedding. Or you could keep a separate filing cabinet of items and put a reference number on the order. That is referencing (normalisation). Embedding is great when you always read the order and its items together. Referencing is great when items are shared across many orders and you hate duplicating them.

Redis structures. Redis is not just a key value store. Think of it like a whiteboard with specialised sections: a list where you pin sticky notes in a queue (LPUSH left, RPOP right = FIFO); a sorted set where every person has a numeric score and the board always shows them ranked, update Alice's score by 49 and she moves up automatically. O(log N) inserts, O(log N + result) range reads.

What's actually happening.

MongoDB document model. MongoDB stores JSON like BSON documents in a collection (roughly a table without a fixed schema). This PoC stores an order as one document: the top level holds customer, total, status, placedAt, and an items array holding every line item inline. No JOIN is ever needed, one findOne returns everything. The tradeoff: if an item's price changes, every embedded copy must be updated. For orders, that is fine, a placed order captures the price at point of sale.

Redis sorted set (ZSET). The leaderboard key holds. Each new order calls, atomically incrementing the existing score or creating a new entry. returns the top 10 in descending order in a single round trip. The underlying skip list keeps members sorted at all times with O(log N) insertions.

Redis list as a queue. Each new order also pushes a lightweight job object onto a Redis list with LPUSH. A "worker" (simulated by the pop endpoint) dequeues with RPOP, last in is tail, so LPUSH + RPOP = FIFO. In production you would use BLPOP or BullMQ for reliable at least once delivery with retries, but the data structure is identical.

Walkthrough.

The PoC has a Fastify backend (server.ts) and a React client (Demo.tsx) with three live panels., validates the body (Zod: customer + items array). Computes total. Inserts an embedded order document into MongoDB (insertOne). In the same request, LPUSHes a job summary and s the customer's score. Both stores are attempted independently; if one is down the other still works and the route degrades gracefully., returns the 20 most recent embedded documents. The client renders each order with its inline items visible, the whole point of embedding is visible here: no second request needed to see the line items., returns top 10 customers. Every order write increments the score atomically, so this is always current.

/, LRANGE peeks the head of the list (left side = newest pushes). Pop dequeues from the tail (RPOP = FIFO), optionally updating the order's status to processed in MongoDB.

Demo flow to try: Place several random orders. Watch the leaderboard re rank as totals accumulate. Pop jobs one by one and watch order status flip to processed. Hit Reset to start over. If MongoDB is down, the leaderboard and queue still work. If Redis is down, the orders still persist.

The concept callout in the UI restates the tradeoff in one sentence so it sticks.

Tools.
MongoDB Node.js driver (mongodb), the official driver; use MongoClient, collection.insertOne, collection.find with projection/sort/limit, and createIndex on startup. Where to use: any time you need a document store; it is the reference client for MongoDB.
ioredis, the most widely used production Redis client for Node; supports lazyConnect, pipelines, and Lua scripting. Use it anywhere you talk to Redis; use for atomic score increments and LRANGE/RPOP for queues.
Zod, validates and narrows untrusted request bodies in one call; the form never throws and returns a typed result or a rich error. Use at every route boundary.
Fastify, the HTTP layer; low overhead, schema first, works well with async/await. Routes return plain objects; Fastify serialises to JSON automatically.
MongoDB Compass, GUI for inspecting collections, documents, and indexes. Open it and browse the orders collection to see the embedded structure live; use the Explain Plan tab to see index hits.
Redis CLI /, run and directly to see raw data without the UI. Fastest way to verify commands work as expected.
curl / HTTPie, to test the route in isolation.
Chrome DevTools becomes Network, watch the three parallel GET requests on load; confirm response shapes match what the server returns, especially the embedded items array inside each order.
Docker compose (profiles doc + cache), starts MongoDB, starts Redis. Both must be running for the full demo; each panel degrades to a red banner if its service is absent.


Part 8. Single Table Design.

Single table design.
Design your table around your access patterns, not around your entities, and every query becomes a fast key lookup instead of a slow scan.

Intuition.

Imagine a filing cabinet with one drawer. Instead of separate folders for "customers," "orders," and "line items," every piece of paper goes in that one drawer. What makes it work is the label you put on each sheet. A customer sheet is labeled. An order for that customer is labeled. All orders for that customer sit next to each other alphabetically, so pulling them is a single grab, flip from to and you have them all.

DynamoDB's single table design is exactly that filing cabinet. The "label" is a composite key: a partition key (PK) tells DynamoDB which drawer the data lives in, and a sort key (SK) determines the order within that drawer. Because every query runs within one partition, it's always O(log n) on a B tree, never a full table scan.

What's actually happening.

DynamoDB is a key value store at heart, but one where the value can be queried by a hierarchical key. Each item has a mandatory PK (the partition, determines which physical node stores the item) and an optional SK (the sort, determines the item's position in a sorted B tree within that partition).

Why single table? In a relational database you'd normalize into three tables (users, posts, comments) and JOIN them at query time. JOINs are expensive and DynamoDB doesn't have them. The trick is to push the "relationship" into the keys at write time, so reads are pure key lookups:

Each pattern maps to a single Query call. No secondary indexes, no scans, no joins.

The key design rules:
Start with access patterns, enumerate every screen/query before touching the schema. In relational design you model entities first; here you model questions.
Overload PK/SK, the same PK and SK attributes store different entity types. A partition holds both the profile  and that user's posts.
Hierarchical sort keys, exploits the sorted B tree to retrieve all items of a given type within a partition.
One table per application, mixing entity types reduces round trips and lets you fetch related data in one API call (e.g., a post + its comments = two queries, one per PK partition).

What single table doesn't solve: ad hoc queries, analytics, or access patterns you didn't anticipate at design time. If you need "all posts across all users" you'd add a GSI (Global Secondary Index) or a dedicated scan table. The discipline of writing down every access pattern first is the whole practice.

Walkthrough.

The PoC models a mini blogging app: users, posts, and comments, all in one DynamoDB table called poc single table.

Table structure. Every item shares two attributes: PK and SK. The pattern looks like this:

Server (server.ts). Five routes built with Fastify and the AWS SDK v3, creates the table (if absent) via CreateTableCommand then PutItemCommands all 13 seed items., drops + recreates the empty table., queries for a single profile item., queries to return all posts owned by that user., queries for every comment on a post., a full ScanCommand used only as a teaching aid so the UI can show the raw table.

Every route wraps its DynamoDB call in try/catch; on ECONNREFUSED (DynamoDB Local not running) it returns with, exactly like the be db reference pattern.

Client (Demo.tsx). Four tabs, one per access pattern:
Raw table, seeds data then renders every item with colour coded PK and SK badges. This is the "see the whole filing cabinet" view, the fastest way to understand why single table looks chaotic until you read the keys.
User profile, pick Alice / Bob / Carol, click Run. One query, one item. The key condition shown is.
Posts by user, same user picker. Returns all items in that user's partition, no knowledge of post IDs required.
Comments on post, pick a post by title. Returns all items in that post's partition. The comment items carry authorId rather than denormalizing the full user name, a deliberate tradeoff (you'd add a batch get or a GSI if you needed to show author names inline).

Edge cases handled:
DynamoDB not running becomes 503 with a hint banner in the UI.
Empty table before seeding becomes "Seed data" button shown; Run query is hidden.
User with no posts (Carol, u3, has no post items) becomes returns empty array, displayed as "no posts."

Tools., the official AWS SDK v3 DynamoDB client; use DynamoDBClient + command objects (QueryCommand, PutItemCommand, ScanCommand, etc.) for all table operations., marshall converts a plain JS object to DynamoDB's attribute map; unmarshall reverses it. Use them at every read/write boundary so your code stays clean.
DynamoDB Local ( Docker image), a full DynamoDB emulator that runs offline; pointed at by. Use for all local development; the PoC's starts it.
AWS CLI / NoSQL Workbench, dumps the raw table from the terminal; NoSQL Workbench is the GUI equivalent, both are indispensable for inspecting what's actually stored.
Chrome DevTools becomes Network, watch the Fetch requests to vs; both return in 5 ms because they're pure key queries, not scans.
begins with in KeyConditionExpression, the sort key operator that turns a prefix into a range scan on the B tree. It's how one partition serves multiple entity types without a GSI.
Fastify, the HTTP layer; registers one router per access pattern, gracefully degrades to 503 if DynamoDB is unreachable.


Part 9. Opensearch Typeahead.

OpenSearch typeahead.
A search index isn't a database you forgot to normalize, it's an entirely different data structure built from the ground up to answer "which documents contain this word?" in milliseconds, ranked by how well they match.

Intuition.

Imagine a book index at the back of a textbook. Instead of reading every page to find "B tree," you flip to the B section, find "B tree: pp. 42, 117, 203," and go straight there. That's an inverted index: for every token (word), it stores the list of documents that contain it, along with position information so multi word phrases still work.

Now imagine the index also sorts results by how useful each page is for your query. A page where "B tree" appears in the title and ten times in the body ranks higher than a page that mentions it once in a footnote. That ranking is relevance scoring. OpenSearch does both, the index structure and the ranking, while a SQL has to scan every row sequentially with no ranking at all.

What's actually happening.

Inverted index. When you index a document, OpenSearch runs it through an analyzer pipeline: tokenize (split on whitespace/punctuation), lowercase, remove accents (ASCII folding), and optionally stem. "Designing Data Intensive Applications" becomes tokens. Each token gets an entry in the inverted index pointing to this document. At query time, your search term gets the same analysis applied, then OpenSearch looks up the token list, O(1) lookup, not a table scan.

BM25 relevance scoring. The default scorer is BM25 (Best Match 25), a probabilistic ranking function. Its two key ideas: term frequency saturation (ten occurrences of "data" is good, but not ten times as good as one) and field length normalization (a word in a short title is more significant than the same word buried in a long body). In this PoC, title matches are boosted 3, 5 no over author matches, so "Introduction to Algorithms" beats a book whose author happens to be named "Algorithm Smith."

Filtering vs. scoring. A filter clause is binary: does the document match or not? Filters run on a keyword field (not analyzed), are cached by OpenSearch, and cost almost nothing. A query clause does the same matching but also computes a score. The key design choice: use filters for structured data (tags, dates, IDs), use query clauses for free text relevance. Mixing them, must + filter in a bool query, gives you "relevant and in this category" efficiently.

Edge ngram analyzer. Standard analysis tokenizes "applications" as one token. An edge ngram filter additionally generates. This makes prefix matching fast without a full text wildcard scan, each prefix keystroke hits the inverted index directly. The title.prefix subfield uses this analyzer; title uses standard analysis for search. Two representations of the same data serving two different query patterns.

Aggregations. The endpoint runs a terms aggregation, OpenSearch counts documents per distinct tag value without returning any documents at all. It reads the doc value column for tags (a sorted, columnar structure separate from the inverted index), counts by value, and returns the buckets. This is how faceted navigation ("15 results in 'distributed systems'") works at search scale.

Walkthrough.

A Fastify backend connects to OpenSearch and manages a poc books index. A React client shows live typeahead with a mode toggle and tag facet filtering.

Index setup (server.ts). On startup, ensureIndex checks whether poc books exists. If not, it creates it with a custom analyzer (typeahead analyzer: standard + lowercase + asciifolding) and an edge ngram subfield on title.prefix. Then it bulk indexes 15 programming books in one round trip ( forces the segment to be visible immediately, safe for a small seed, expensive in production). The index mapping declares tags as keyword (not analyzed), making it filterable and aggregatable.

accepts q, mode (relevance filter), and optional tag.
In relevance mode, the query is a bool with three should clauses: a multi match with (typo tolerance), a match phrase prefix on title (exact prefix, highest boost), and a match phrase prefix on title.prefix. If a tag is provided it goes in a filter clause, outside the scoring path, cached.
In filter mode, the query uses phrase prefix matching with no fuzziness and no field boosting. All matching documents get score 1.0. This lets you see the ranking difference directly.

runs a zero hit aggregation: tells OpenSearch not to return any documents, just the terms bucket aggregation over the tags field. The result is every distinct tag with its document count, exactly what you need for facet navigation.

Demo.tsx, the UI has three interactive layers:
Search input (debounced 180 ms) fires on every keystroke. Each result card shows title, author, tag pills, and, in relevance mode, the raw BM25 score and a bar showing it relative to the top hit. Click a tag pill to add a tag filter without losing your text query.
Mode toggle (relevance / filter) re runs the current query in the other mode. Try typing "dist" in both modes: relevance floats "Distributed Systems" and "Designing Data Intensive Applications" to the top based on score; filter mode returns phrase prefix matches in index order with equal scores.
Tag facets sidebar (right panel) shows every tag with doc counts. Click a tag to apply it as a filter. The count updates based on what's in the index, not what's currently in your result set.

Edge cases handled:
OpenSearch not running becomes on boot becomes the UI renders an amber warning with the exact command to run. No crash, no infinite spinner.
Empty query with an active tag becomes query defaults to so the filter still returns results.
Score bar: maxScore is taken from the first hit (highest score by definition in a sorted result); all other bars are normalized to that. If all scores are equal (filter mode), bars are all 100%.

Tools.
OpenSearch, the search engine; the JS client wraps the OpenSearch REST API. Use its, and methods. Check the OpenSearch docs for mapping reference.
Fastify, HTTP server; routes are registered with following the platform contract. is the right place to connect to OpenSearch, the server is already listening, so a failed connection degrades gracefully without crashing boot.
Zod, validates query parameters (q, mode, tag) at the route boundary; bad inputs return a 400 before hitting OpenSearch.
OpenSearch DevTools (Kibana/OpenSearch Dashboards ), list indexes, check document counts, verify analyzer output. Run with to see exactly what tokens are stored.
via curl, send raw Elasticsearch/OpenSearch query JSON directly to verify your bool query before wiring it to the route. Faster feedback than the UI during development.
Chrome DevTools becomes Network, watch the debounced requests fire; inspect the JSON response to see and took (OpenSearch's internal timing, not round trip).
parameter, add to the OpenSearch search body to get a full breakdown of how BM25 computed each document's score (tf, idf, field norms). Invaluable for debugging unexpected ranking., inspect the live mapping to confirm your analyzer and edge ngram subfield landed correctly. Any mapping mismatch (e.g., analyzed vs keyword) will silently produce wrong results.


Part 10. Columnar Olap.

Columnar / OLAP.
A columnar store groups all the values for each column together on disk, so an analytics query that only touches two out of twenty columns reads one tenth the data, that's the scan cost gap.

Intuition.

Picture a spreadsheet printed on paper. A row store is bound like a book: every row is a page, so to tally just the "Amount" column you must flip through every page and glance at every other column on the way. A columnar store is like a filing cabinet with one drawer per column: to total "Amount" you open only that drawer, ignoring the other nineteen completely. At a thousand rows the difference is a few flips; at a billion rows it's the difference between a three second dashboard and one that times out.

What's actually happening.

Row storage (PostgreSQL, MySQL, most OLTP databases) stores one row at a time: packed together on a disk page. A query reading 10 million rows to SUM one column still loads all the other columns into memory because the storage engine has no choice, they share the same page. This is perfect for OLTP: you frequently need all the columns of one row (fetch a user, update an order), and pages cover full records efficiently.

Columnar storage (ClickHouse, DuckDB, Parquet/BigQuery) stores one column at a time: all 10 million amount values are packed together, all product values together, and so on. An analytics query touches only those two column files. The other columns are not read at all. This also makes each column file trivially compressible (similar values side by side), so the on disk footprint is much smaller.

ClickHouse MergeTree is the canonical OLAP engine: data is ingested in parts, which background merges coalesce. The primary key acts as a sparse index, queries filtered on those dimensions skip entire granules (8,192 row chunks by default). For aggregation queries, ClickHouse further uses vectorised execution (SIMD operations over the column arrays) instead of row at a time interpretation.

The fundamental rule: if your access pattern is "give me one record", use a row store. If it is "aggregate millions of records", use a columnar store. Many production systems run both, a Postgres OLTP database and a ClickHouse replica fed by CDC, so each query type hits its optimal engine.

Walkthrough.

This PoC runs the same aggregation, against two stores and shows the elapsed time side by side.

Server (server.ts) exposes five routes, all mounted under, generates N random SaleRow objects (product, region, amount, ts) and writes them to both stores simultaneously: pushed into a module level JS array (the row store) and inserted into ClickHouse via. If ClickHouse isn't available, the route returns with a Docker hint., iterates the JS array with a for loop, deliberately touching every field (including id and ts, the unused columns), accumulates, and returns elapsed milliseconds. This faithfully simulates a row store's "read everything" cost at the JavaScript layer., fires at ClickHouse. ClickHouse reads only the two column files that matter. The route also queries count so the client can display how many rows were scanned., tells the client whether ClickHouse bootstrapped successfully, so the UI can show a meaningful banner instead of an opaque error., clears the JS array and TRUNCATEs the ClickHouse table.

The ClickHouse table uses with and for the two string columns (fewer than 10,000 distinct values, ClickHouse stores them as a dictionary, cutting both I/O and compression ratio).

If ClickHouse is unreachable at startup, chReady stays false and every route that needs it returns with an actionable hint, the row store path still works so the concept is partially explorable offline.

Client (Demo.tsx) has three steps:
Seed, choose a row count (100, 5,000) and push data into both stores. The status line confirms how many rows each store holds.
Run aggregation, fires and concurrently via Promise.all, then displays three numbers: row store elapsed, ClickHouse elapsed, and the speedup ratio. At 500 rows on a local machine the difference is visible but modest; at 5,000 it's pronounced. In production the same query at 100 M rows would be seconds vs milliseconds.
Side by side bar charts, both stores return identical results (same products, same totals) because they were seeded from the same data. The bars confirm correctness; the timing badges reveal the cost.

The UI degrades gracefully: if ClickHouse is down, a banner explains what to run and the "Run" button is disabled so the user isn't shown a confusing error.

Tools.
ClickHouse, the official Node.js driver; use it to insert rows and query with JSONEachRow format. The driver handles HTTP chunked streaming for large result sets.
ClickHouse HTTP interface, ClickHouse exposes its query API over plain HTTP on port 8123; you can to verify connectivity without any SDK.
ClickHouse EXPLAIN /, run in the ClickHouse client to see which columns are actually read and whether granule skipping fired.
CLI, the interactive terminal client; use it to inspect table state, run manual queries, and verify TRUNCATE worked.
MergeTree system.parts table, shows how many on disk parts exist, their compressed sizes, and row counts; useful to see compression ratios vs a row store., ClickHouse type that dictionary encodes low cardinality strings; check system.columns to see the codec actually applied.
Chrome DevTools becomes Network, compare the payload sizes of vs responses; also confirm both return identical result arrays, which proves the two stores agree.
(server side), how elapsed time is measured here; accurate to sub millisecond in Node.js. For production profiling, wrap with OpenTelemetry spans instead.
Docker Compose, the ClickHouse container is gated behind the olap profile so it doesn't start for unrelated PoCs; run to bring it up.


Part 11. Eventual Consistency.

Per store consistency models.
Every distributed data store makes a promise about how fresh your reads are, and that promise differs wildly between Redis, Cassandra, DynamoDB, and Postgres. Knowing which model a store gives you (and why) is what separates an engineer who uses distributed systems from one who designs them.

Intuition.

Imagine a shared whiteboard in two conference rooms connected by a one way pneumatic tube. You write something on board A. Sometime later, seconds, minutes, it shows up on board B. If someone in room B reads before the tube delivers, they see stale data. That's eventual consistency: both boards will agree eventually, but there's no guarantee of when.

Now imagine a different setup: before your write is confirmed, an attendant physically walks to room B and copies it. Now any read from B is always fresh. That's strong consistency, but the attendant trip makes every write slower.

The four models are four points on that spectrum. Eventual is the fastest and most available. Strong (linearizable) is the slowest but always correct. Session is a middle ground: you always see your own writes, but another person in room B might still be behind. Causal adds ordering: if write Y causally follows write X (you only wrote Y because you saw X), every reader sees X before Y, even if they haven't seen everything.

What's actually happening.

A distributed store replicates writes to multiple nodes so that one node dying doesn't lose data. The question is: when does the write count as "done"?
Eventual consistency: the write is ACKed as soon as the primary records it. Replicas catch up asynchronously. Redis Cluster, Cassandra (at W=1, R=1), and DynamoDB (standard reads) all work this way. Reads from a lagging replica return stale data, the store doesn't hide that gap from you.
Strong / linearizable: the write is only ACKed after a quorum of replicas confirms it. Reads also go through quorum. Postgres (synchronous replication), etcd, ZooKeeper, and DynamoDB strongly consistent reads  work this way. Every read reflects the latest completed write globally. The cost is latency: you wait for the slowest quorum member on every op.
Session consistency: a weaker, practical guarantee used by many systems. The store tracks your session token (or routes you to the same replica). You always read your own writes. Other sessions may still lag. DynamoDB's global tables default to this; Redis Sentinel uses it by pinning reads to the same primary within a client connection.
Causal consistency: if operation B was issued after the client observed operation A, every other reader sees A before B. This requires vector clocks or similar mechanisms. MongoDB's causal sessions (4.0+) and some Cassandra deployments implement this.

Read repair is a concrete mechanism used by Cassandra and Riak to converge eventually consistent replicas. When a coordinator reads from multiple replicas and finds they disagree, it picks the newest value (by timestamp or version vector) and writes it back to the stale replicas, during the read path. No background job required.

Walkthrough.

The server (server.ts) simulates two replicas using a Fastify backend with ioredis backing replica A and an in process Map for replica B.

Replica A is the primary. Writes go here first. If Redis is available, it is persisted there; if not, it falls back to an in process Map and surfaces a warning in the UI, the consistency demo works either way. The route records the value on A and marks the key as dirty (i.e., B has not received it yet).

Replica B is the lagging replica. It is always in process. After a write to A, B still holds its previous value (or null). This gap, replica A at, replica B at, is eventual consistency made tangible. The route returns all keys with both values side by side so the demo can render the divergence.

is the read repair: it reads the latest value from A, writes it back to B, and removes the key from the dirty set. The UI shows the before/after inline. does this in bulk, one click to converge everything.

The demo flow:
Type a key (username) and a value (alice). Click Write. Replica A shows alice; replica B shows the old value or. The row turns amber and is tagged stale.
Write a second time with a new value (bob). Replica B is now two versions behind.
Click read repair becomes on any stale row. B converges to A's value. The row turns emerald and is tagged in sync.
Click Repair all to converge everything at once.
The event log records each write and repair with before/after values, making the propagation timeline visible.

The right side panel explains all four consistency models and clarifies what "read repair" means in this context, so the demo functions as a reference card for interviews.

Edge cases handled:
Redis unavailable: amber banner, in proc fallback, demo still fully interactive.
Key not on replica A: returns 404, can't repair what was never written.
Multiple writes to the same key before repair: B stays stale at its last value; A advances. Repair always pulls the current A value, so you always converge to the latest.

Tools.
ioredis, the Redis client for Node.js; use it to back replica A with GET/SET commands. The option lets you initialize the client without blocking startup, enabling the graceful degrade pattern.
Fastify, the HTTP server; provides the, and routes. Fast schema first JSON handling.
Zod, validates write payloads  at the edge so handlers only see clean data.
Redis CLI, connect directly  to inspect what's in replica A: and. Use this to verify server side state independently of the UI.
Chrome DevTools becomes Network tab, watch each and call; inspect the JSON payloads to see replicaA vs replicaB values diverging and then converging.
curl / HTTPie, fire writes and repairs from the terminal. Good for scripting a series of writes to set up a stale state before demoing repair.
Docker Compose (cache profile), spins up Redis on port 6379. Check to confirm the container is running.
React DevTools, inspect the component tree to see state, log, and animKey updating in real time as writes and repairs arrive.


Part 12. Outbox Dual Write.

Outbox pattern & dual write hazards.
When two stores must stay in sync, writing to both in the same request is a trap, crash between the two writes and you have permanent data loss. The outbox pattern makes that impossible by hiding the second write inside the first store's transaction.

Intuition.

Imagine you're a post office clerk. A customer asks you to (1) log their letter in your ledger and (2) stamp it for delivery. The broken way: log it first, stamp it second, a fire alarm between steps leaves an unstamped letter with no record that it needs stamping. The outbox way: log the letter and drop a sticky note in your outbox tray in one motion. Even if you get called away, the tray is always consistent with the ledger. Your colleague's only job is to read the tray and go stamp everything in it.

The "sticky note" is an event row. The colleague is the relay worker.

What's actually happening.

The dual write problem.

Any time you write to two independent stores sequentially, you have a window where the process can die mid flight:

After step 1 Postgres is updated. After the crash DynamoDB is not. There is no compensating transaction, no distributed coordinator. The stores are permanently inconsistent. Retrying the second write blindly can cause duplicates; not retrying leaves the gap open.

This is not a theoretical edge case. Mobile clients drop connections. Lambda functions time out. DynamoDB provisioned throughput exceptions are real. The dual write pattern fails continuously at scale.

The outbox pattern.

The fix is to convert the cross store problem into a single store problem. Both the business record and the intent to replicate are written in one atomic database transaction:

Either both rows land or neither does. The second store (DynamoDB here) is never touched in the request path. A separate relay process reads, writes each to DynamoDB, and marks the row done. If the relay crashes mid flight it simply re reads and retries the un marked rows, DynamoDB's PutItem is idempotent on the same item, so duplicate delivery is harmless.

The stores are eventually consistent, DynamoDB lags behind Postgres by however fast the relay runs. That's the explicit tradeoff: you get durability (no lost writes) at the cost of a short lag and an extra table.

DynamoDB hot partitions.

DynamoDB splits items across physical partitions by hashing the partition key. Every partition can serve roughly 1 000 write capacity units per second. If all traffic shares the same pk, say, every write lands on the same partition, and you hit that ceiling immediately no matter how much capacity you provision globally.

The fix is write sharding: append a shard suffix computed from a low cardinality counter or modulo:

Reads become a scatter gather (query each shard and merge), but write throughput scales with the number of shards. This is why high traffic DynamoDB tables are designed with synthetic keys, not natural ones.

Walkthrough.

The PoC has three interactive modes.

Outbox pattern. Enter a product name and price, hit Write (outbox). The server opens a Postgres transaction, inserts the product row and an outbox events row, then commits, one atomic operation. The right panel shows the Postgres products table and the outbox queue; DynamoDB is still empty. Hit Relay becomes DynamoDB: the relay reads every pending event, calls PutItem for each, then stamps relayed at. DynamoDB fills in. Hit Write several times without relaying to see the outbox queue grow, all those events are safe even if DynamoDB were completely down.

Broken dual write. The same product write but split into two sequential calls. Toggle Force DynamoDB failure and hit the button, the server inserts into Postgres successfully then immediately returns without writing DynamoDB (simulating a crash). The right panel shows Postgres count DynamoDB count with a red "stores diverged" warning. There is no recovery without manual intervention. Toggle the fault off and write again to see both succeed, but you cannot tell from the outside which case you're in.

Hot partition. Write a batch to DynamoDB. With sharding off, every item gets, all land on one partition. Toggle Use write sharding on and the keys become through, spreading the load. The activity log shows the actual keys written in both cases.

Reset wipes both Postgres tables and recreates the DynamoDB table to start fresh.

Tools.
Fastify, the HTTP server; each mode maps to a dedicated route (, ).
pg (Pool), the Postgres driver; gives a PoolClient you hold across for transaction isolation.
+, the AWS DynamoDB v3 SDK; marshall/unmarshall convert plain JS objects to/from DynamoDB's typed attribute map format., the official AWS Docker image that runs DynamoDB on; use it for integration tests without touching real AWS or incurring cost; started with.
Zod, validates request bodies at the route boundary so handlers work with typed, trusted data.
psql, inspect the outbox queue live.
AWS CLI, list the DynamoDB table directly.
curl, trigger the relay from the terminal to test it independently of the UI.
Chrome DevTools becomes Network, inspect request/response bodies for each mode; compare the diverged flag in the broken path vs the outboxQueued flag in the safe path.
Fastify logger (pino), the server emits structured JSON logs; watch them to confirm exactly when each Postgres transaction commits and when the relay marks events done.


Part 13. Store Per Context.

Store per bounded context.
Each domain in your system owns exactly one store chosen for its access pattern, not the store your team happens to know best, and not one giant database that must serve every read.

Intuition.

Think of the tools in a kitchen. A chef doesn't cook pasta, chop vegetables, and whip cream with the same knife. Each task has an instrument chosen for it, the cleaver, the chef's knife, the whisk. A polyglot data layer is the same idea: the tool fits the job, and owning the choice at the domain boundary means each bounded context can evolve independently.

The failure mode to avoid is the opposite: one Postgres instance (or one MongoDB cluster) serving every entity. That works until your activity log table has 800 M rows and your session reads take 4 ms too long, and now you're adding indexes, partitions, and read replicas to a store that was never shaped for these access patterns.

What's actually happening.

A bounded context (the term comes from Domain Driven Design) is a subsystem with its own model and its own language. The routing layer here implements that principle for data: each entity's CRUD is handled by the store whose data model, consistency guarantee, and performance profile matches the access pattern.

Three concrete mappings in this PoC:

The routing layer exposes a endpoint that returns each entity's store assignment with its rationale, the documentation lives next to the code, not in a wiki.

Graceful degradation is a hard requirement because these three stores run in separate Docker profiles. If Postgres is down, replies with instead of crashing. Redis and MongoDB follow the same pattern. This is what makes the architecture safe to operate incrementally.

Walkthrough.

Server (server.ts), a Fastify instance with five route groups, pings all three stores in parallel (Promise.all) and returns each. Used by the UI's health bar., returns the static routing decision table with rationale, access pattern, and cost model for each entity. No DB hit needed; this is policy, not data.
Postgres routes, connects via pg.Pool to. The table is created with on first use (idempotent, no migration tool needed for a PoC). The upsert means repeated inserts are safe.
Redis routes, connects via ioredis compatible createClient from redis. stores the session; GET + TTL on lookup shows remaining lifetime. A 404 reply means the key has expired.
MongoDB routes, connects via the native mongodb driver. insertOne appends a document with a typed payload that varies per type. uses a filter; without userId it returns the 20 most recent globally.

Each store connection is lazy (connects on first use) and cached in module level variables. A try/catch around the connect call emits the 503 + hint instead of propagating an unhandled error.

Client (Demo.tsx), three color coded panels (sky = Postgres, red = Redis, emerald = MongoDB), each independently operable:
Postgres panel: type a name + email, click "Upsert user becomes Postgres". The response comes back tagged with the row. Errors (offline, duplicate handled by upsert) surface in the operation log.
Redis panel: set a userId + TTL in seconds, click "Create session becomes Redis". The returned sessionId populates an input; clicking "Lookup TTL" shows how many seconds remain. Wait until the TTL expires and re lookup to see the 404.
MongoDB panel: pick a userId + event type (page view / button click / purchase), click "Append event becomes MongoDB". The payload is pre canned per type to show schema variation. Recent events list below.
Operation log at the bottom tags every write/read with its store chip and success/failure.
Health bar shows live store status with the exact Docker command to start a missing profile.

Edge cases covered:
All three stores offline at boot becomes health bar shows all red; panels show italic "offline" messages; no crashes.
Repeated with the same email becomes upsert, not a 409; safe to spam.
Session lookup after TTL expiry becomes 404 with "Session not found or expired".
MongoDB activities with different type values becomes each carries a different payload shape, demonstrating schema flexibility.

Tools.
Fastify, the HTTP server; registerRoutes mounts all five route groups under the PoC prefix. Fast JSON serialization, built in schema validation hooks, plugin model.
pg (node postgres), the PostgreSQL driver. Pool manages connection pooling; raw SQL keeps the PoC transparent. Use with $1/$2 placeholders for parameterized queries (SQL injection protection).
redis (node redis v4), the Redis client. +. Commands are and, fully typed. Use to inspect remaining lifetime.
mongodb (MongoDB Node.js driver), becomes. insertOne. No ORM; the driver is the right level of abstraction for a PoC.
Zod, validates every request body at the boundary. catches bad inputs before the store layer ever runs.
Docker Compose profiles, starts Postgres, starts Redis, starts MongoDB. Each profile is independent so you can test one store at a time.
psql / pgAdmin, connect to to inspect the users table directly. Use EXPLAIN on any query to see the query plan., lists live sessions; shows remaining seconds; warms the connection. Essential for verifying TTL behavior.
MongoDB Compass, GUI for the poc.activities collection; use the filter to see per user events and the type field variation.
Chrome DevTools becomes Network, watch each panel button fire a request to its own route prefix (, ); the response body always carries store and reason fields explaining the routing decision.
curl / HTTPie, fire to inspect the decision table without the UI; useful during backend only development.


Part 14. Unified Read Model.

Unified read model pipeline.
A streaming pipeline that takes writes from two source stores, joins them through a worker, and materializes one denormalized read model into a search index, so query paths never touch the authoritative stores.

Intuition.

Think of a restaurant kitchen. Orders are written on slips and pinned to the wheel (Postgres, the authoritative record). A runner picks each slip off the wheel (the bus), walks to the counter to check the customer's dietary notes (the join), and then types the full order onto the display screen in the dining room (OpenSearch, the read model). Every table reads off the screen; no one calls back to the kitchen for every question.

The key insight: the wheel is the truth, but the screen is optimized for reading. They contain the same data, shaped differently. If the screen goes dark, you haven't lost any data, you rebuild it from the wheel.

What's actually happening.

The problem read models solve.

A relational schema is normalized for write efficiency and data integrity, one fact in one place, foreign keys linking everything. But every query pays the join cost. At scale, those joins are slow, and you can't easily put orders behind a search index that understands full text queries.

A read model (also called a projection or materialized view) is a separate, denormalized copy shaped for a specific query. Because it's pre joined, queries are cheap. Because it lives in the right store (here, OpenSearch), you get features the source store doesn't have (relevance ranking, text analysis, aggregations).

The pipeline pattern.

Three components work together:
Source stores stay authoritative. Postgres is the system of record; it enforces referential integrity, transactions, and constraints. Nothing about "query optimization" leaks into it.
The bus decouples writes from materialization. When an order is created, the API enqueues a lightweight job. The write path returns to the client immediately, it doesn't wait for the read model to update. BullMQ (backed by Redis) is the queue; it persists the job across restarts and retries on failure.
A worker consumes the bus, joins, and writes. The worker pulls an job, queries Postgres with a JOIN to resolve the customer name and email, and indexes a single enriched document into OpenSearch. That document contains everything a search UI needs, no further database calls.

Why not a Postgres materialized view?.

A Postgres is refreshed in full on demand, it doesn't support real time updates, and it can't live in a different engine. The bus+worker model is incremental (one doc per order), real time (worker processes jobs in milliseconds), and cross store (Postgres becomes OpenSearch). You pay a little operational complexity for a lot of flexibility.

Consistency model.

This is eventual consistency: after an order is written, the read model lags by the worker's processing time (typically 1 s). That's acceptable for search UIs but not for "did my payment go through?", that query should still hit Postgres. The architecture is: use the right store for the right query.

Walkthrough.

The PoC wires three real services together behind a Fastify server and a React demo.

Server (server.ts). On startup it connects to Postgres (creates customers and orders tables if absent), initializes a BullMQ Queue against Redis, and pings OpenSearch (creating the index with typed mappings if absent). Each connection is wrapped in a try/catch; a pgOk/busOk/searchOk flag tracks liveness. Every route that needs a service returns with a hint if the flag is false.

inserts a row into Postgres and returns the new ID. inserts an order row, then calls to publish the pipeline event. runs an OpenSearch multi match query across product, customerName, and customerEmail, it never touches Postgres.

Worker. A BullMQ Worker runs in the same process for isolation. On each job it executes, then calls with so the doc is immediately searchable. In production this runs as a separate Docker service.

Demo (Demo.tsx). Three service badges (Postgres / Redis / OpenSearch) show live status via. The "Place order becomes run pipeline" button drives the full three step flow, animating each pipeline stage as it completes. After the worker finishes (1.8 s poll), refreshes the table, you see the new denormalized doc with customer data already joined in. The search input runs a live multi match query against OpenSearch.

Edge cases. If only Postgres is up, orders save but the read model stays empty, the UI notes "Bus unavailable." If OpenSearch is down, the read model panel shows a 503 notice but order creation still works. wipes all three stores atomically for repeat experiments.

Tools.
Fastify, the HTTP server; use it to declare all routes and handle graceful degradation when services are unavailable.
pg (node postgres), the Postgres driver; use pool.query for parameterized SQL. When you need joins across tables, this is the right layer, not the ORM.
BullMQ, a Redis backed job queue; use Queue.add to publish and Worker to consume. Use it whenever you need reliable, retryable, async task processing, here it decouples the write path from materialization.
@opensearch project/opensearch, the OpenSearch client; use client.index to write docs and client.search with multi match for full text queries. blocks until the doc is visible, only use in demos; use false in production for throughput.
Zod, validates request bodies at the API boundary, giving you typed, safe data in handlers.
OpenSearch Dashboards (Dev Tools console), run to inspect the raw indexed documents; use to verify field types.
BullMQ Board / Bull Board, a UI for inspecting job queues; shows pending, active, completed, and failed jobs so you can verify the worker is processing events.
psql, connect with to verify source rows in orders and customers independently from the read model.
Chrome DevTools becomes Network panel, watch the request after placing an order; confirm the response contains denormalized customerName and customerEmail without a Postgres roundtrip.
curl, to check service health; to probe the search index from the terminal.


Part 15. Debug.

NoSQL Stores: Debugging at Staff Level.
Debugging polyglot persistence is mostly one skill: deciding which store, at which layer, is lying to you, the cache serving stale bytes, the replica that hasn't caught up, the projection two hops behind the source of truth, and cornering it before you've burned an hour blaming the wrong box.

When you run five data structure families at once, a bug almost never announces which store it lives in. "The data is wrong" could be a TTL eviction, an eventually consistent replica read, a dual write casualty, a hot partition dropping writes, or a wedged read model worker, and the symptom looks identical from the frontend. The staff level move is not knowing more store internals than everyone else. It's having an ordered method for cutting the search space so you spend your minutes on the store that's actually broken.

How this layer fails, a taxonomy.

These are the characteristic failure modes of multi store systems specifically. Learn to recognize their signatures:
Stale reads from an eventually consistent replica. You wrote to the primary; a read hit a replica that hasn't received it yet. The data isn't lost, the two nodes simply disagree for a window (replica A at alice, replica B still at bob). Signature: the value is correct if you read again a moment later, and wrong only from certain nodes/sessions. This is not a bug in your code; it's the consistency model working as designed and your expectations not matching it. (See per store consistency models.)
Cross store divergence from a dual write. You wrote to store A, then to store B, and the process died between the two. A is updated, B is not, and there is no coordinator to reconcile them. Signature: permanent inconsistency that never self heals, one store's count exceeding the other's, and, crucially, you cannot tell from the outside whether you're in the safe case or the broken one. (See outbox & dual write hazards.)
Read model / projection lag. The source store is correct, but the denormalized copy the query path reads is behind because the bus is backed up or the worker wedged. Signature: writes "succeed," the authoritative store has the data, but search/dashboard shows nothing, and the gap grows over time rather than staying constant.
Hot partition / hot key. A partition key (wide column) or cache key (Redis) with too little cardinality routes disproportionate traffic to one physical node. Signature: one node's latency spikes while the rest of the cluster idles; global capacity looks fine but writes throttle anyway. Throwing hardware at it changes nothing.
Cache coherence bugs. The cache and the source disagree because the write key differs from the read key, an invalidation was missed, or a TTL expired something you assumed was durable. Signature: stale reads that a cache flush "fixes" (temporarily), and a hit rate that doesn't match reality.
Schema drift landmines (document stores). A field your code assumes exists is absent or wrong typed in a minority of records. Signature: an error that fires on specific documents only, usually older ones, and cannot be reproduced with a freshly created record.
Write pattern punishment (columnar). Row at a time inserts into a columnar store trigger merge storms; queries slow because the engine is busy compacting small parts. Signature: read latency degrades under write pressure, which feels paradoxical if you're only looking at the read path.

The triage sequence, the first 15 minutes.

Order matters because each step is cheaper than the last and rules out a whole class of causes. Do them in this order and resist the urge to jump ahead to the interesting hypothesis.
Read the authoritative store directly, first. Before anything, go to the system of record (psql, or the primary node) and confirm the true value with your own eyes, bypassing every cache and projection. This one query splits the entire problem in half: if the source is wrong, your bug is upstream in the write path; if the source is right, your bug is in a cache, replica, or projection downstream. Everything after this depends on knowing which half you're in. Skipping this step is the single most common reason engineers waste an hour, they debug the projection when the source itself was never written.
Ask "does it fix itself on re read?" Read the same key/document a second time, a moment later, ideally from a different node or session. If the value converges, wrong then right, you're looking at eventual consistency lag or replication delay, not corruption. If it stays wrong, you have a durable divergence (dual write casualty, missed write, or schema issue). This binary, transient vs. permanent, determines which taxonomy branch you're on and is nearly free to check.
Locate the store, then the layer. Now that you know source vs downstream and transient vs permanent, name the specific store and the specific seam. Cache miss? becomes on the key. Divergence between two stores? becomes count both directly and check the outbox queue. Search empty? becomes is it lag (queue/worker) or query (mapping/relevance)? You are narrowing to one hop, commit, relay, replica, or query, not the whole system.

Why this order. Source first is the highest information, lowest cost probe you have; it halves the space. Transient vs permanent halves it again and tells you whether to even look at the consistency model. Only then do you spend a tool specific probe, because by now you know which panel to walk up to. Reversing the order, reaching for the fancy store specific tool first, means you often diagnose a real but irrelevant condition (a hot partition that exists but isn't causing this ticket).

Localizing the fault, bisection strategies.

The whole game is cutting the search space in half. In a multi store system the natural cut points are the seams between stores and the stages of the pipeline:
Bisect along the write becomes read path by store, not by code. The canonical cut is source store vs. everything downstream (step 1 above). If the source is correct, walk the pipeline stage by stage: source becomes bus becomes worker becomes projection. Query each stage's state directly (psql for source, Bull Board for the queue, the search index for the projection) and find the first stage where the data is missing. The bug is in the hop into that stage. This turns "the data is wrong somewhere" into "the worker isn't consuming," which is a fixable statement.
Bisect the outbox queue to isolate commit vs. relay. When two stores diverge, the outbox table is your bisection point: if the event row exists but is un relayed, the commit worked and the relay is behind or dead, look downstream at the worker. If the event row is absent, the write never captured the intent, look upstream at the transaction. One query splits "replication problem" from "write problem."
Bisect nodes to isolate consistency from corruption. Read the same key from multiple replicas/nodes. If they disagree, it's replication lag (a convergence problem, wait or trigger read repair). If they all agree on the wrong value, it's not a consistency problem at all, the wrong value was durably written, and you're hunting a write path bug. This cut separates "the store is catching up" from "the store faithfully stored garbage."
Bisect the document set to isolate schema drift. When only some records error, bisect by age or shape: does a freshly created record reproduce it? If new records are fine and old ones break, it's drift, narrow with Compass's schema view to the field and the percentage of records missing it. The cut is new vs. old data, which points straight at a past migration or a prior app version.
Bisect the query to isolate pruning/relevance. For a slow OLAP query, EXPLAIN bisects "my query is wide" from "my cluster is slow", if it reads columns you never named, the query is the problem. For a mis ranked search, the scoring breakdown bisects "wrong mapping" from "wrong query", read whether the field was even analyzed the way you assumed.

The hard bugs.

The nightmares of this domain, and how a staff engineer corners each.
The read your own writes heisenbug. A user saves a setting, the page reloads, and it's the old value, but only sometimes, and never when you're watching in staging. This is a session consistency gap: the write hit the primary, the reload read a lagging replica. It's a heisenbug because retrying "fixes" it (the replica caught up) and because low traffic staging has near zero lag. Cornering it: stop trying to reproduce it by luck. Reason about it structurally, confirm the read path can hit a different node than the write path, then check whether the store offers a session/consistent read guarantee you're not using. The fix is architectural (pin the read to the primary for read after write paths, or use a consistent read), not a retry. The bug is real even when you can't make it happen on command.
The silent dual write casualty. Everything looks healthy, writes return 200, no errors, but the two stores have been slowly diverging for weeks because a small fraction of second writes fail after the first succeeds. It's a nightmare because there's no error to grep for and no compensating transaction; the gap is invisible until someone reconciles counts. Cornering it: you cannot debug this reactively per incident, you instrument it. A standing divergence gauge (count in A vs. count in B, or outbox queue depth) makes the invisible visible. Then the real fix is to eliminate the dual write entirely with the outbox pattern so the second write can't be lost. You're not fixing an instance; you're removing the failure mode. (See L08.)
The hot partition that hardware won't fix. Writes start throttling. You add nodes / raise provisioned capacity. Nothing improves. This is maddening because every capacity metric says you have headroom, globally you do, but all traffic is hashing to one partition. Cornering it: (or the store's partition metrics) to see the size skew, one partition dwarfing the median is the tell. The fix is key design: shard the key with a synthetic suffix to spread writes across partitions, accepting scatter gather reads. The instinct to scale out is exactly wrong; the problem is cardinality, not capacity.
The cache stampede. A popular key expires; hundreds of concurrent requests all miss simultaneously, all recompute the same expensive value, and all slam the source store at once, a self inflicted thundering herd triggered by a single TTL expiry. It's prod only because it needs concurrency staging can't produce. Cornering it: during the event shows the signature directly, a burst of identical misses on one key. The fix is coordination (a single recompute behind a lock, or staggered/jittered TTLs), not a bigger source store. The store isn't slow; you're asking it the same question a thousand times in one instant.
The lagging projection that looks like data loss. A user creates an order; search shows nothing; they file a "you lost my data" ticket. The data is safe in the source store, the read model worker wedged and the projection is stale. Cornering it: resist reindexing (it treats the symptom). Go to Bull Board's failed jobs tab; a cluster of identical failures is your root cause, usually a bad join query or a downstream store rejecting a document. Fix the worker, let the backlog drain, and the "lost" data reappears, because it was never lost. (See L10.)

False trails, symptoms that point at the wrong cause.
"A cache flush fixed it" ≠ the cache was the bug. Flushing forces a re read from source, which papers over any downstream staleness, including a real replication or projection problem that will simply come back. Flushing that "works" is evidence you have a coherence problem somewhere, not proof the cache logic is wrong. Don't close the ticket.
"Retrying fixed it" ≠ transient blip. In an eventually consistent system, a retry succeeding is the expected behavior of a stale replica catching up. It's not noise to shrug off, it's a signal that a read after write path is reading the wrong node. Treat a retry fixes it as a consistency model mismatch to design away, not a flake to ignore.
Slow OLAP query becomes "we need a bigger cluster." Nine times out of ten the query is reading columns it shouldn't (a, a filter that defeats the sort key) or ingestion merge storms are stealing IO. EXPLAIN before you upsize; the cluster is usually innocent.
Throttled writes becomes "provision more capacity." If it's a hot partition, more global capacity does nothing, the ceiling is per partition. The metric that looks fine (global utilization) is the one lying to you; look at per partition skew instead.
Empty search results becomes "reindex everything." Reindexing is slow, disruptive, and treats a projection lag symptom as a corruption problem. Check the worker/queue first; the index is usually fine and just waiting for a stuck worker.
An error on "the data" becomes assume the store. In document stores it's often drift, the store is fine, but a minority of records don't match your code's assumed shape. The tell is that new records work and only old ones break; that's a code vs data history problem, not a database fault.

When to stop debugging, mitigate first, preserve evidence.

Root causing is a luxury you spend when the system is stable. When it isn't, a staff engineer stabilizes first and investigates after. Stop root causing and mitigate when:
A dual write has already diverged and is actively serving wrong data. Don't keep tracing why mid incident, reconcile or fail over the affected reads to the authoritative store, then root cause the relay from evidence afterward. Users seeing correct but slower data beats users seeing fast but wrong data.
A hot partition or stampede is degrading a shared node. Shed or reroute the offending traffic (rate limit the hot key, fail the expensive recompute over to a cached stale value) to protect everything else sharing that node, before you perfect the key redesign. The blast radius is the emergency; the key model is the follow up.
A wedged worker is growing an unbounded backlog. Restart the worker to stop the projection falling further behind, but capture the failed job payloads first. Don't let the urge to root cause hold the projection hostage, but don't discard the evidence in the restart either.

How to stabilize without destroying the evidence. The tension is real: the fastest mitigation (flush the cache, restart the worker, reset the store) is often the thing that erases the proof of what went wrong. So preserve before you mitigate. Snapshot the diverged counts from both stores (psql and the AWS CLI) and the un relayed outbox rows before you reconcile. Copy the failed job payloads out of Bull Board before you restart the worker. Grab a short capture or the relevant log window before you flush. The discipline is a two beat rhythm: capture the crime scene, then clear the road. An incident you mitigated but can't explain is an incident that will page you again next week, the ten seconds you spend preserving evidence is what buys the permanent fix.

See also./tools.md, the instrument panel these moves reach for./high level lesson.md, the ten level overview and shared vocabulary (this guide has no separate concepts.md)./L07 eventual consistency.md, the consistency models behind stale read bugs./L08 outbox dual write.md, eliminating cross store data loss./L10 unified read model.md, the read model pipeline and its lag failures
Distributed systems, the theory under replication, consistency, and partitioning
Incident response, the mitigate first / preserve evidence discipline in general


Part 16. Tools.

NoSQL Stores: Tools.
The staff engineer's instrument panel for running five different data structure families at once, the tools that answer "is the store lying to me, is it lagging, or is my key wrong?" before the incident makes you guess.

Running polyglot persistence means you never debug "the database." You debug a specific store, at a specific layer, with a tool built for that store's failure grammar. A tells you nothing about a DynamoDB hot partition; is useless when OpenSearch relevance ranking looks wrong. The staff move is knowing which panel to walk up to first, and having wired the gauges in before the pager goes off. This page is that panel.

The toolbox at a glance.

Core tools, deeply., the truth serum for the cache layer.

What it is. A direct line into the key value store, bypassing your application entirely. writes with a 60 second TTL; reads; tells you the seconds remaining; MONITOR streams every command the server is receiving in real time; enumerates matching keys.

How a staff engineer actually uses it. Not to poke values, to arbitrate. When the app says "cache miss" and the dashboard says "hit rate 94%," someone is wrong, and the app's own logs can't referee because they're the thing under suspicion. You open on the real server, GET the exact key the app claims it wrote, and check TTL. Nine times out of ten you discover the app is composing a slightly different key than it reads (a trailing tenant ID, a serialized differently timestamp), or the TTL is far shorter than the freshness contract promised. Then you run MONITOR for ten seconds during live traffic and watch the real keys stream by, this instantly reveals key shape drift that no amount of code reading will, because you see the literal bytes the app sends.

One power move. Run MONITOR on a canary node during a suspected thundering herd and watch for a burst of identical GETs on the same key followed by identical SETs, that visual signature is a cache stampede (many requests missing simultaneously, all recomputing, all writing back). You don't infer it from latency graphs; you see it happen.

Blind spot. MONITOR shows you commands, not causes. It cannot tell you why the key expired, whether TTL elapsed, maxmemory eviction kicked it out under pressure, or the app deleted it. And running against a large production instance is itself a hazard: it's O(N) and blocks the single threaded server. shows you the present; it has no memory of what the key held five minutes ago.

MongoDB Compass, the schema drift microscope.

What it is. A GUI over document collections that lets you browse records, sample schemas, and inspect/explain index usage.

How a staff engineer actually uses it. Document stores let every record have a different shape, that's the feature and the trap. The tutorial uses Compass to browse pretty JSON. The staff engineer uses its schema sampling view to catch schema drift: a field that's a string in 98% of documents and a number in the other 2%, or an embedded array that some older records simply don't have. That 2% is what throws the null pointer in production at 3 a.m. The other real use is the explain plan view, confirming that a query you think hits a secondary index is actually hitting it, not silently doing a collection scan because the index doesn't cover the sort.

One power move. Before a migration that assumes a field exists, use the schema view to get the actual presence percentage of that field across the live collection. If it's not 100%, your migration needs a backfill or a default, you've just turned a future incident into a code review comment.

Blind spot. Compass samples. On a huge collection it does not read every document, so a rare malformed shape can hide below the sampling threshold. It shows you what the documents are, never why they diverged, whether an old app version wrote them, a partial migration stopped halfway, or two services disagree on the schema.

nodetool, the wide column node health stethoscope.

What it is. Cassandra's cluster admin CLI. reports per table storage and, critically, signals of how data is distributed across partitions.

How a staff engineer actually uses it. The characteristic wide column failure is the hot partition: a partition key with too little cardinality routes a disproportionate share of reads/writes to one node while the rest of the cluster idles. You reach for tablestats to see partition size distribution, a partition orders of magnitude larger than the median is your smoking gun. This is a design bug (bad key choice) surfacing as an operational one (one node's latency spiking), and nodetool is where you connect the two.

One power move. When one node's latency is an outlier, check partition size stats on that node's tables rather than assuming hardware. A skewed max partition size next to a small mean tells you the problem is your key model, not the box, and no amount of adding nodes will fix a key that hashes everything to one place.

Blind spot. nodetool sees the cluster's physical reality, not your query intent. It'll show you a hot partition but won't tell you which application code path created the key. And it's node local in flavor, you often need to look across several nodes to see the whole skew.

OpenSearch Dashboards Dev Tools, the relevance debugger.

What it is. An in browser console for hand issuing queries against the search index: to run a query and see scored hits, to see how each field is typed and analyzed.

How a staff engineer actually uses it. Search bugs are rarely "no results", they're "the wrong results ranked first," and that's a relevance problem, not a plumbing one. You reproduce the exact user query in Dev Tools and read the returned score values, then check mapping to confirm the field is analyzed the way you assumed (a keyword field is exact match only; a text field is tokenized and scored). Half of all "search is broken" tickets resolve the moment you see the mapping and realize the field was never analyzed for full text at all.

One power move. Ask the engine to explain itself: an OpenSearch search request can return a per document scoring breakdown showing how term frequency and field weighting combined into the final score. Turn that on for the one document that's ranking wrong and you stop guessing about relevance, the engine hands you the arithmetic. (If you're unsure of the exact request flag, start from the search request in Dev Tools and add the explain option there rather than guessing at syntax in application code.)

Blind spot. Dev Tools shows you this index's current state and scoring. It cannot tell you that the index is stale, that the document you're searching for was written to the source store 30 seconds ago and the pipeline hasn't projected it yet. A "missing" result in search is often a lag problem living in the worker, not a query problem living in the index. (See the read model pipeline lesson.)

ClickHouse +, the column pruning verifier.

What it is. shows how a query executes and which columns it reads; measures actual query timing under repetition.

How a staff engineer actually uses it. The entire value proposition of columnar storage is that a query touching three columns reads only three columns off disk. The failure mode is a query that looks narrow but forces a wide read, a, an unindexed filter, a function that defeats the sort key. You use EXPLAIN to confirm the query reads only the columns you intended, then to prove the pruning translates into real wall clock savings. Reasoning about it on paper is not enough; you verify the disk actually skipped the data.

One power move. When an OLAP query is slow, EXPLAIN it before touching indexes or hardware. If it's reading columns your SELECT never names, the fix is your query, not the cluster, and it costs nothing.

Blind spot. These tools reason about a single query's execution. They won't tell you the query is slow because of write side pressure, a merge storm from too many small inserted batches, which is an operational condition, not a query plan property. Columnar stores punish row at a time writes; the benchmark of one read won't reveal that your ingestion pattern is the real problem.

psql + AWS CLI, the two source arbiters.

What they are. Direct clients into the two stores that most often disagree: psql into the Postgres system of record, (against real AWS or DynamoDB Local) into the projected/replicated store.

How a staff engineer actually uses them. When two stores are supposed to hold the same data and a user reports "I saved it but it's gone," you do not debug the app, you query both stores directly and compare counts. psql confirms the authoritative row committed (and whether its outbox event row committed alongside it, in the same transaction); the AWS CLI confirms whether the second store received it. The gap between those two answers is the entire diagnosis: if Postgres has it and DynamoDB doesn't, you have a relay problem or a dual write casualty, not a data loss in Postgres problem. (This is the machinery of the outbox lesson.)

One power move. Query the outbox table directly for rows where the relayed marker is still null and ordered newest first, that queue length is your replication lag gauge, readable in one line without any dashboard. A growing count means the relay is behind or dead.

Blind spot. A scan is a point in time snapshot and, on a large table, an expensive one. Neither tool tells you ordering across the two stores, whether Postgres committed before or after the crash, only the current end state. For "when did what happen," you need the logs, not the row counts.

BullMQ Board / Bull Board + structured logs (pino), the pipeline's flight recorder.

What they are. Bull Board is a UI over the Redis backed job queue showing pending / active / completed / failed jobs. Pino emits structured JSON server logs you can grep and correlate.

How a staff engineer actually uses them. The read model pipeline (source store becomes bus becomes worker becomes projection) fails silently: writes still succeed, but the projection stops updating because the worker wedged or jobs are piling up failed. Bull Board is where you see that, a rising pending count or a stack of failed jobs is the lag made visible. The structured logs are where you reconstruct ordering: the exact millisecond a Postgres transaction committed versus when the relay processed it, which is the only way to reason about a race between two stores.

One power move. When the projection is stale, check the failed jobs tab first, before touching the search index. A cluster of failures with the same error is the root cause; the empty search result is just the symptom two hops downstream.

Blind spot. The queue UI shows job state, not job correctness, a job can complete successfully while writing a wrong document because the join query returned stale data. "Completed" is not "correct." And logs only record what you chose to log; an un instrumented commit is invisible no matter how carefully you read.

Choosing under pressure, which tool first.
"The cache is serving stale / missing data." Start at: GET the exact key and check TTL. Confirm the key shape with a short MONITOR before you suspect logic. Cross check with DevTools Network only to confirm the app is even calling the cache. Most of these are key composition or TTL bugs, visible in seconds directly in the store.
"One store has data the other doesn't" (cross store divergence). Two clients, side by side: psql on the source, AWS CLI scan on the target, compare counts. Then check the outbox queue length and Bull Board's failed tab. You are localizing to one hop, commit, relay, or projection, not debugging the whole app. (Grounded in outbox/dual write and the read model pipeline.)
"Search results are wrong or missing." Split the question first: missing usually means lag (check the worker/queue), wrong order means relevance (open Dev Tools, read score and mapping). Reaching for the search console when the real problem is a wedged worker is the classic wasted hour.
"One node / one partition is on fire in the wide column store." on the hot node, look at partition size skew. This is a key design diagnosis wearing an ops costume; the tool that reveals it is the cluster admin CLI, not your APM.

Setup that pays rent.

The incident is not the time to add logging. Wire these before you need them:
Emit the composed cache key in your logs on every miss. The single most common cache bug is read key ≠ write key, and it's trivial to catch if the key is in the log and agonizing if it isn't. Log the key, the TTL you set, and hit/miss, cheaply, structured.
Make replication lag a standing gauge, not an investigation. The count of un relayed outbox rows (relayed marker null) is your lag, readable with one psql query. Put it on a dashboard now so "is the pipeline behind?" is a glance, not a forensic dig. Same for queue depth in Bull Board.
Log commit and relay timestamps in a correlatable form. Give each business write an ID that flows into the outbox event and into the worker's logs (pino makes this natural). When two stores disagree, you'll reconstruct the timeline in minutes instead of guessing at ordering.
Pin service liveness flags into your health endpoint. The lesson demos model this well: a pgOk / busOk / searchOk flag per dependency, surfaced on a status route. When a store is down, you want the app to say so (with the fix hint) rather than fail deep in a handler with a stack trace that blames the wrong layer.
Stand up local emulators (DynamoDB Local, Docker Compose Redis/Postgres/OpenSearch) as first class dev infra. Being able to reproduce a hot partition or a forced dual write failure locally, the way the PoCs do with a fault toggle, means you debug the pattern on your laptop instead of in prod. The staff move is that the failure is reproducible on demand, not only when AWS throttles you.
Verify column pruning at build time for hot OLAP queries. Bake an check into review for any dashboard query expected to scan large tables. Catching a that defeats columnar storage in review costs a comment; catching it in prod costs a query cost spike.

The through line: every one of these turns a future guessing game into a present tense fact. That's the whole discipline, instrument the seams between stores before the seams are what's on fire.

See also./debug.md, the debugging playbook that puts these instruments to work./high level lesson.md, the ten level overview and shared vocabulary for this guide
Caching, deeper on cache freshness, invalidation, and stampede control
Distributed systems, the consistency and replication theory under these stores
Message queues, the bus layer behind the read model pipeline


Part 17. Dictionary.

NoSQL Stores, Dictionary.

Every term this guide uses, defined plainly, grouped by the lesson that introduces it. See concepts.md for how the terms connect, or rubric.md to self rate.

Store Families & Access Patterns (L01).
access pattern, the shape of a read or write your system actually performs (single key lookup, range scan, free text search, aggregation). It's the one question that should drive store selection, rather than picking a store by reputation.
columnar / OLAP store, a store family (ClickHouse, BigQuery, Redshift, DuckDB) that abandons fast single row writes and point lookups in exchange for column grouped, compressible storage that makes aggregation queries read a fraction of the data. See also L06.
document store, a store family (MongoDB, Firestore, CouchDB) that abandons fixed schema and multi table joins in exchange for storing each record as a self contained JSON/BSON tree you can query within, not across.
key value store, a store family (Redis, Memcached, DynamoDB KV mode) that abandons query language, relationships, and schema in exchange for O(1) hash map lookup, in memory speed, and built in expiry. Wins when you always know the exact key.
search engine index, a store family (Elasticsearch, OpenSearch, Typesense, Meilisearch) that abandons fast single row writes and guaranteed freshness in exchange for an inverted index with relevance scoring, fuzzy matching, and faceted filtering.
wide column store, a store family (Cassandra, ScyllaDB, HBase) that abandons flexible ad hoc queries and joins in exchange for a partition key that routes data to a node and a clustering key that keeps it sorted for range scans, built for billion row, append only workloads.

Caching (L02).
cache eviction, removing a key from the cache before its TTL would naturally expire it, done explicitly (e.g. DEL) when the underlying data changes and the cached copy is now known stale.
cache hit, a request where the key was already present in the cache, so the app returns the cached value immediately without ever touching the slow source.
cache miss, a request where the key was absent from the cache, so the app falls through to the slow source, computes the result, and writes it back before returning.
hit rate, the ratio of hits to total requests against a cache; a high hit rate means the cache is doing its job of keeping requests off the slow path.
TTL (time to live), the number of seconds a cache entry lives before the store deletes it automatically; it enforces a freshness contract where the worst case staleness is exactly the TTL you set.

Document Stores & Redis Structures (L03).
embedding vs referencing, the modelling choice between stapling related data directly onto a record (embedding, one read returns everything, but every copy must be updated on change) versus keeping it separate and linking to it (referencing, no duplication, but a second lookup is needed). Embedding fits data that's read together and doesn't change after the fact, like a placed order's line items.
FIFO queue via list, using a Redis list as a first in first out queue by pushing new items onto one end (LPUSH) and popping from the other (RPOP), so the oldest pushed item is always the next one out.
sorted set (ZSET), a Redis data structure holding members with numeric scores that stays sorted at all times via a skip list, giving O(log N) inserts and instant ranked range reads (e.g. a leaderboard updated atomically with ).

DynamoDB Single Table Design (L04).
begins with prefix condition, a sort key operator in a DynamoDB query  that turns a prefix into a range scan over the sorted B tree within one partition, pulling back every item of a given type without a secondary index.
Global Secondary Index (GSI), an additional index DynamoDB maintains for an access pattern the base table's partition/sort key can't serve, used when you need to query across partitions in a way the single table design didn't anticipate.
hierarchical sort key, a sort key whose value encodes an entity type and identifier  so that a prefix condition can retrieve exactly one entity type out of a partition that holds several.
key overloading, reusing the same PK/SK attributes to hold different entity types (a user's profile and that user's posts share but differ by SK), which is what makes single table design work.
partition key (PK), the attribute that determines which physical node stores a DynamoDB item; every query scoped to one partition key runs against a single partition instead of scanning the whole table.
single table design, the DynamoDB practice of putting every entity type in one table and shaping the partition/sort keys around enumerated access patterns, so each read is a direct key lookup instead of a scan or join.
sort key (SK), the attribute that orders items within a DynamoDB partition, kept in a sorted B tree so range and prefix queries within that partition are fast.

Search & Relevance (L05).
analyzer pipeline, the sequence of transformations (tokenize, lowercase, ASCII fold, optionally stem) a search engine applies to text at index time and, identically, to the query at search time, so both sides land in the same normalized vocabulary.
BM25 relevance scoring, the default probabilistic ranking function search engines use to score how well a document matches a query, combining term frequency saturation and field length normalization.
edge ngram, an analyzer filter that generates every prefix of a token (app, appl, appli.) at index time, so each keystroke of a typeahead search hits the inverted index directly instead of running a full text wildcard scan.
faceted navigation, search UI that shows counts per category value (e.g. "15 results in distributed systems") so users can filter by clicking; powered by a terms aggregation over an unanalyzed field.
field boosting, deliberately weighting matches in one field higher than another (e.g. a title match scored 3, 5 no an author match) so domain knowledge about which field matters most shapes the ranking.
field length normalization, the BM25 principle that a term match in a short field (like a title) counts for more than the same match buried in a long field (like a body), because it's a larger fraction of that field's content.
filter clause vs query clause, a filter is binary (match or not), runs on non analyzed fields, is cached, and costs almost nothing; a query clause does the same matching but also computes a relevance score. Structured criteria belong in filters, free text in query clauses.
inverted index, the core data structure of a search engine: for every token, a list of the documents that contain it, so "which documents contain this word" is a direct lookup instead of a table scan.
term frequency saturation, the BM25 principle that repeated occurrences of a term help a document's score, but with diminishing returns, ten occurrences isn't ten times as relevant as one.
terms aggregation, a query that counts documents grouped by a field's distinct values and returns zero documents, reading the columnar doc value structure rather than the inverted index, the mechanism behind facet counts.
tokenization, splitting text into individual tokens (words) on whitespace and punctuation as the first step of the analyzer pipeline, e.g. "Data Intensive" becomes.

Columnar / OLAP (L06).
columnar storage, a storage layout (ClickHouse, DuckDB, Parquet/BigQuery) that packs all values of one column together on disk, so a query touching two of twenty columns reads only those two column files and the rest are never touched.
LowCardinality encoding, a ClickHouse column type that dictionary encodes a string column with few distinct values, cutting both I/O and storage size for fields like product or region.
MergeTree, ClickHouse's canonical OLAP table engine: data is ingested in parts that background merges coalesce, with an primary key acting as a sparse index over those parts.
OLTP vs OLAP, OLTP (row storage, e.g. Postgres) is shaped for fetching or updating one full record at a time; OLAP (columnar storage, e.g. ClickHouse) is shaped for aggregating millions of records across a few columns. The two layouts are optimal for opposite access patterns.
row storage, a storage layout (PostgreSQL, MySQL, most OLTP databases) that packs one record's fields together on a disk page, so fetching or updating a whole row is cheap but an aggregation over one column still loads every other column along with it.
sparse index / granule skipping, the mechanism by which a MergeTree's key lets a filtered query skip entire granules (8,192 row chunks by default) without reading them, because the sort order guarantees which chunks can't contain a match.
vectorised execution, running an aggregation as SIMD operations over whole column arrays at once, instead of interpreting the query row at a time, part of why columnar engines are fast on top of reading less data.

Consistency Models (L07).
causal consistency, a consistency model where if one write was issued after the client observed another, every reader is guaranteed to see them in that same order, a middle ground stronger than session consistency but weaker than strong consistency.
eventual consistency, a consistency model where a write is acknowledged as soon as the primary records it, and replicas catch up asynchronously; a read from a lagging replica can return stale data, and the store doesn't hide that gap.
quorum, the minimum number of replicas that must confirm a write (or agree on a read) before the operation completes; strong/linearizable consistency requires quorum on both writes and reads, at the cost of waiting for the slowest member.
read repair, a convergence mechanism where, during a read, if a coordinator finds replicas disagreeing it picks the newest value and writes it back to the stale replicas right there in the read path, no background job required.
replica lag, how far behind a secondary replica is from the primary at a given moment; it's the concrete, measurable form that "eventually consistent" takes.
session consistency, a consistency model where a client always reads its own writes (via a session token or pinned replica), even though other sessions reading the same data may still see a stale value.
strong / linearizable consistency, a consistency model where a write is only acknowledged after a quorum of replicas confirms it and reads also go through quorum, guaranteeing every read reflects the latest completed write globally, at the cost of waiting for that quorum on every operation.

Outbox & Dual Write (L08).
dual write problem, the hazard of writing to two independent stores sequentially in one request: if the process dies between the two writes, the first store is updated and the second isn't, with no compensating transaction to undo it.
hot partition, a partition that receives disproportionate write traffic because every item shares the same partition key, so it hits that partition's throughput ceiling regardless of how much capacity the table has overall.
idempotent write, a write that produces the same result no matter how many times it's applied (like PutItem on the same item), which is what makes it safe for a relay worker to retry after a crash without risking duplicates.
outbox pattern, writing a business record and an "intent to replicate" event row in the same atomic transaction against one store, so a separate relay can later deliver the event to a second store without ever risking a dual write gap.
relay worker, the separate process that reads un relayed rows from an outbox table, writes each to the downstream store, and marks it relayed; if it crashes mid flight it simply re reads and retries the unmarked rows.
scatter gather read, a read that must query multiple shards (or partitions) and merge the results, the cost paid in exchange for write sharding spreading writes across more capacity.
write sharding, appending a shard suffix (e.g. a modulo of a counter) to a partition key so writes spread across multiple physical partitions instead of piling onto one hot partition.

Store per Context & Read Models (L09, L10).
bounded context, a subsystem with its own model and its own language (a Domain Driven Design term); in this guide, the unit at which a data store is chosen, so each domain owns the store that fits its own access pattern rather than sharing one store for everything.
denormalization, deliberately duplicating or pre joining data so a read doesn't have to compute a join at query time; it's what a read model trades write time efficiency for.
graceful degradation, a store's failure being reported as a clear, survivable condition (e.g. a 503 with a hint) rather than crashing the whole system, required whenever multiple stores are wired together and can fail independently.
materialized view, a stored, precomputed query result; contrasted here with the bus plus worker read model pipeline, which updates incrementally and in near real time instead of doing a full refresh on demand.
message bus / job queue, the durable, persistent queue (e.g. Redis backed BullMQ) that decouples a write from its downstream materialization: the write path enqueues a lightweight job and returns immediately, without waiting for the projection to update.
polyglot persistence, running more than one kind of data store in the same system, each chosen for the domain it serves, rather than forcing every entity into one store.
read model / projection, a separate, denormalized copy of data shaped for one specific query, kept in the store with the right features for that query (e.g. a search index), while the source store stays authoritative.
routing table, the explicit mapping (with rationale) of which entity goes to which store, exposed as policy that lives next to the code rather than in a wiki that can drift out of sync.
system of record, the store that holds the authoritative version of a fact and enforces its integrity (constraints, transactions); every other copy, a cache, a projection, an index, is derived from it and can be rebuilt from it if lost.
