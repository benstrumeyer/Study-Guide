---
tags: [mongodb, database, glossary, reference]
---

# MongoDB — Document Database: Exhaustive Dictionary

Alphabetically sorted glossary of every major term of art in MongoDB. Each entry is defined plainly in 1–3 sentences with a brief example where it helps clarity. Version-specific limits and pricing are kept qualitative — always verify exact figures against the current MongoDB documentation.

---

## A

**Accumulator**
An operator used inside `$group` (and some other pipeline stages) to compute a running value across documents in a group. Common accumulators include `$sum`, `$avg`, `$min`, `$max`, `$push`, and `$addToSet`. Example: `{ $group: { _id: "$status", total: { $sum: "$amount" } } }`.

**Aggregation**
The general mechanism for transforming and computing over collections of documents. MongoDB's aggregation framework processes documents through an ordered pipeline of stages, each stage feeding its output to the next.

**Aggregation pipeline**
An ordered array of stages that transforms a stream of documents step by step. Each stage receives the documents emitted by the previous stage, applies its transformation, and passes results forward. Replaces the legacy map-reduce approach for nearly all analytics use cases.

**Atlas**
MongoDB's fully managed cloud database service, available on AWS, Azure, and Google Cloud. It provides automated provisioning, backups, monitoring, and access to additional features such as Atlas Search, Atlas Vector Search, and Atlas Data Lake. (Pricing and tier details change frequently — see MongoDB's website.)

**Atlas Search**
A full-text search capability built on Apache Lucene and integrated into MongoDB Atlas. It allows queries like relevance ranking, fuzzy matching, and faceting without a separate search cluster.

**Atomic operation**
An operation that either completes entirely or has no effect — there is no partial intermediate state visible to other clients. In MongoDB, all writes to a single document are atomic by default.

---

## B

**Balancer**
A background process that runs on the `mongos` router and monitors chunk distribution across shards. When chunks become unevenly distributed, the balancer migrates chunks between shards to achieve balance. It runs during a configurable maintenance window to minimize impact on production traffic.

**BSON**
Binary JSON — the binary-encoded serialization format MongoDB uses to store and transfer documents. BSON extends JSON with additional types such as `Date`, `ObjectId`, `Decimal128`, `BinData`, and `Int64`, while also being designed for fast traversal. On disk and over the wire, MongoDB speaks BSON; drivers serialize/deserialize transparently.

**BSON type**
Any of the data types native to BSON, including String, Int32, Int64, Double, Decimal128, Boolean, Date, ObjectId, Array, Object (sub-document), Null, Regular Expression, and Binary. Each type has a numeric type code used in `$type` queries.

**Bulk write**
A batch of mixed write operations (inserts, updates, deletes) sent to the server in a single round-trip. Bulk writes can be ordered (stop on first error) or unordered (attempt all, collect errors). They dramatically reduce network overhead for high-throughput ingestion.

---

## C

**Capped collection**
A fixed-size collection that maintains insertion order and automatically overwrites the oldest documents once its size limit is reached — like a circular buffer. Useful for logs or event streams where only recent data matters. Capped collections do not support deletion of arbitrary documents.

**Cardinality**
The number of distinct values a field has relative to the total number of documents. High cardinality (e.g., email addresses) means many unique values; low cardinality (e.g., a boolean `isActive`) means few. Choosing a shard key or index with appropriate cardinality is critical: low-cardinality shard keys create hotspots and cannot be split into more chunks.

**Change stream**
A real-time feed of database change events (inserts, updates, deletes, collection drops, etc.) that applications subscribe to via the driver. Change streams are built on the oplog and survive brief replica set failovers by resuming from a stored resume token.

**Chunk**
A contiguous range of shard key values that MongoDB uses as the unit of data distribution in a sharded cluster. The balancer migrates chunks between shards to keep data evenly spread. Chunk size has a default target (verify current docs for the exact MB threshold) and MongoDB splits chunks automatically when they grow too large.

**Collation**
A set of rules that govern string comparison for sorting and querying — covering locale, case sensitivity, accent sensitivity, and more. Example: a collation with `locale: "en", strength: 2` makes queries case-insensitive. Indexes must be created with the same collation used in queries to take full effect.

**Collection**
The MongoDB equivalent of a relational table — a named grouping of documents within a database. Collections do not enforce a fixed schema; documents in the same collection can have different fields and value types. Collections are created implicitly on first write.

**COLLSCAN**
A collection scan — the query execution plan where MongoDB reads every document in a collection to satisfy a query. Shown in `explain()` output under `winningPlan.stage`. Usually indicates a missing or unusable index and should be avoided on large collections in production.

**Compound index**
An index built on two or more fields in a specified order. The order of fields matters: the index can support queries on a leading prefix of the indexed fields but not on arbitrary subsets. Compound indexes follow the ESR rule for optimal field ordering.

**Config server**
A replica set (in modern MongoDB) that stores the cluster metadata for a sharded deployment — specifically the mapping of chunk ranges to shards and the list of shards. `mongos` routers consult the config server to route queries. Config servers must be highly available; losing them makes the cluster unable to perform chunk migrations or accept certain metadata operations.

**Connection pool**
A set of pre-established TCP connections that a driver maintains between application and MongoDB. Reusing connections avoids the overhead of TLS negotiation and authentication on every request. Pool size is configurable via the connection string or driver options.

**Covered query**
A query where all fields in the filter and projection are present in a single index, allowing MongoDB to satisfy the query entirely from index data without reading any documents. Covered queries are extremely fast. Use `explain()` to confirm `totalDocsExamined: 0`.

**Cursor**
An object returned by a `find()` call that represents a pointer to the result set on the server. The driver fetches documents from the cursor in batches (via `getMore` commands) rather than all at once. Cursors expire on the server after a period of inactivity (check current docs for the default timeout).

---

## D

**Database**
A named namespace that groups related collections. A single `mongod` or cluster can host many databases. Each database has its own set of files on disk (in the WiredTiger storage engine) and its own access-control privileges.

**Database profiler**
A built-in MongoDB tool that records slow operations (or all operations) to the `system.profile` capped collection within each database. Profile levels: `0` = off, `1` = slow ops only, `2` = all ops. The `slowms` threshold is configurable. Useful for diagnosing production performance problems.

**Denormalization**
Deliberately storing redundant data across documents to avoid joins at query time. Example: embedding a user's name directly in every order document instead of referencing the user collection. Denormalization trades storage and update complexity for faster reads — a common MongoDB optimization pattern.

**Document**
The fundamental unit of data in MongoDB — an ordered set of key-value pairs stored in BSON. Conceptually similar to a JSON object or a row in a relational table, but schema-flexible and capable of containing nested sub-documents and arrays. Each document in a collection must have a unique `_id` field.

**Dot notation**
The syntax for accessing fields inside embedded sub-documents and arrays in queries, projections, and updates. Example: `"address.city"` accesses the `city` field of the nested `address` object; `"scores.0"` accesses the first element of the `scores` array. Dot notation is essential for working with deeply nested data.

**Driver**
A language-specific client library that handles the low-level wire protocol, connection pooling, BSON serialization, authentication, and retryable writes/reads between an application and MongoDB. Official drivers exist for Node.js, Python, Java, Go, C#, Ruby, Rust, and others — all maintained by MongoDB, Inc.

---

## E

**Election**
The process by which replica set members vote to choose a new primary when the current primary becomes unavailable. Any member can call an election; the member with the most up-to-date oplog and a majority of votes wins. Elections typically complete in seconds but cause a brief write unavailability window.

**Embedding**
Storing related data as a nested sub-document or array inside a parent document rather than in a separate collection. Example: storing an order's line items as an array within the order document. Embedding is preferred when related data is always accessed together and the nested data is bounded in size.

**ESR rule**
A guideline for ordering fields in a compound index: **E**quality fields first, then **S**ort fields, then **R**ange fields. This ordering maximizes the selectivity gained from equality predicates and ensures the index can support the sort without an in-memory sort step.

**explain()**
A method that returns the query plan MongoDB chose (and optionally execution statistics) for a given query or aggregation. Run in `"queryPlanner"` mode for the plan only, or `"executionStats"` mode for actual counts (documents examined, index keys scanned, execution time). Indispensable for diagnosing slow queries.

---

## F

**Failover**
The automatic process of electing a new primary in a replica set after the existing primary becomes unreachable. Drivers with retryable writes enabled will transparently retry the failed operation once on the new primary. Failover time depends on heartbeat intervals and election timeouts (see current docs for defaults).

**Field**
A key-value pair within a document, analogous to a column in a relational database. Fields can hold any BSON type, including nested documents and arrays. Unlike columns, fields are optional — a document can omit any field not required by application logic.

**Filter**
See **Query filter**.

**Findable index**
Informal term for an index that the query planner can actually use for a given query — i.e., the query's predicates match a prefix of the index's fields. An index that exists but doesn't match the query's shape offers no benefit for that query.

---

## G

**Geospatial index**
An index type that enables location-based queries. `2dsphere` indexes support queries on GeoJSON objects (points, polygons, etc.) on an Earth-like sphere; `2d` indexes support flat-plane geometry for legacy coordinates. Required for `$near`, `$geoWithin`, and similar operators.

**GridFS**
A MongoDB convention for storing files larger than the 16 MB BSON document size limit. GridFS splits a file into chunks (stored in `fs.chunks`) and stores metadata (filename, upload date, etc.) in `fs.files`. Most drivers implement GridFS transparently via a bucket API.

---

## H

**Hashed sharding**
A sharding strategy where MongoDB applies a hash function to the shard key value and distributes documents by hash range. Hashed sharding provides even initial distribution regardless of key value patterns, eliminating write hotspots. The tradeoff is that range queries on the shard key become scatter-gather operations.

**Heartbeat**
A periodic ping that each replica set member sends to every other member to detect failures. If a primary misses heartbeats from a majority of the set, it steps down and an election begins. Heartbeat frequency and election timeout are configurable (verify current defaults in the docs).

**Hotspot**
A shard (or a single server) that receives a disproportionate share of reads or writes, becoming a bottleneck. Hotspots commonly arise from monotonically increasing shard keys (e.g., ObjectId or timestamp) with ranged sharding, because all new inserts land on the same shard. Hashed sharding or a composite shard key mitigates this.

---

## I

**Index**
A separate data structure (default: B-tree) that maps field values to document locations, enabling the query planner to find matching documents without scanning the entire collection. Indexes speed up reads but add write overhead and consume memory. MongoDB supports single-field, compound, multikey, text, geospatial, hashed, TTL, and partial indexes.

**Index key**
The field or fields (and their sort order) that define an index. For a compound index `{ lastName: 1, firstName: 1 }`, the index keys are `lastName` ascending and `firstName` ascending. The planner uses index keys to seek directly to matching entries.

**IXSCAN**
An index scan — the query execution plan stage where MongoDB traverses an index to find matching document references. Shown in `explain()` output. Contrast with COLLSCAN; IXSCAN is generally far more efficient on large collections.

---

## J

**Journal**
A write-ahead log maintained by the WiredTiger storage engine that records all data modifications before they are applied to data files. On crash recovery, MongoDB replays the journal to restore the database to a consistent state. Journaling is enabled by default and should not be disabled in production.

**$jsonSchema**
A query operator that validates documents against a JSON Schema definition — usable in schema validation rules or as a query filter. Example use: `db.createCollection("users", { validator: { $jsonSchema: { ... } } })` to enforce required fields and type constraints at the collection level.

---

## L

**Latency**
The time elapsed between sending a request to MongoDB and receiving a response. Drivers expose latency metrics per operation. High latency often indicates missing indexes, large working sets that exceed RAM, or network distance between application and database.

**$lookup**
An aggregation pipeline stage that performs a left outer join between the current collection and another collection in the same database (or, with certain syntax, across pipelines). Example: joining an `orders` collection to a `products` collection to enrich each order line with product details. `$lookup` is the primary way to "join" in MongoDB — use it sparingly, as it can be expensive; consider embedding instead.

---

## M

**$match**
An aggregation pipeline stage that filters documents by a query condition, identical in syntax to a `find()` filter. Placing `$match` as early in the pipeline as possible reduces the number of documents subsequent stages must process and allows the planner to use an index.

**Majority**
In replica set contexts, a majority is more than half of all voting members. Write concern `majority` ensures a write is acknowledged only after it has been replicated to a majority of voting members, making it durable even if the current primary fails. Read concern `majority` ensures reads see only data confirmed by a majority.

**mongod**
The primary MongoDB server daemon process. A `mongod` instance manages data files, handles client connections, executes queries, and maintains the oplog if it is a replica set member. In a sharded cluster, each shard is one or more `mongod` instances.

**mongos**
The query router process in a sharded MongoDB cluster. Applications connect to `mongos` rather than individual shards; `mongos` inspects the shard key to route each query to the correct shard(s). Multiple `mongos` instances can run simultaneously for load balancing and high availability.

**mongosh**
The official MongoDB interactive shell (replaced the legacy `mongo` shell). Written in JavaScript/Node.js, `mongosh` provides a REPL for running queries, administrative commands, and scripts against a MongoDB instance. It supports modern JavaScript syntax and has tab completion.

**Multi-document transaction**
An operation that groups reads and writes across multiple documents (and optionally multiple collections or databases) into an all-or-nothing unit. If any step fails, all changes are rolled back. Multi-document transactions carry higher overhead than single-document operations and should be used only when atomicity across documents is genuinely required.

**Multikey index**
An index on a field whose value is an array. MongoDB creates a separate index entry for each element of the array, allowing queries on array contents to use the index. A compound index can have at most one multikey field. Multikey indexes have some restrictions (e.g., they cannot be used as shard keys).

---

## N

**Namespace**
The fully qualified identifier for a collection, written as `databaseName.collectionName` (e.g., `myapp.users`). Internal MongoDB commands and the oplog reference collections by namespace.

**$nor**
A logical query operator that matches documents that fail to match any of the given conditions. Useful for expressing "none of the following" predicates. Analogous to `NOT (A OR B OR ...)`.

---

## O

**ObjectId**
A 12-byte BSON type used as the default value for `_id`. Its structure encodes a timestamp (4 bytes), a machine/process identifier (5 bytes), and a random incrementing counter (3 bytes), making ObjectIds globally unique and roughly time-ordered. The timestamp component means ObjectIds can be used to approximate insertion order.

**Oplog**
The operations log — a special capped collection (`local.oplog.rs`) on every replica set member that records all write operations in the order they were applied. Secondaries tail the primary's oplog to replicate data. The oplog is also the source for change streams. Oplog retention is configurable by size and/or time window (see current docs).

---

## P

**Partial index**
An index that only indexes documents satisfying a specified filter expression. Example: `{ status: 1 }` with the partial filter `{ status: { $exists: true } }` indexes only documents that have a `status` field. Partial indexes are smaller and faster than indexing the full collection when only a subset of documents is ever queried.

**Pipeline stage**
A single transformation step in an aggregation pipeline, expressed as an object with one operator key (e.g., `$match`, `$group`, `$sort`). Stages are composable: the output of one stage is the input to the next. Each stage has its own memory budget (check current docs for the default limit and the `allowDiskUse` option).

**Primary**
The single replica set member that accepts all write operations at any given moment. The primary records writes to its oplog; secondaries replicate from it. If the primary becomes unavailable, an election promotes a secondary to primary.

**Projection**
A specification of which fields to include or exclude in query results. Example: `{ name: 1, email: 1, _id: 0 }` returns only `name` and `email`. Projections reduce network bandwidth and client memory. For a query to be a covered query, all projected fields must be in the index.

---

## Q

**Query filter**
A BSON document passed to `find()`, `updateOne()`, `deleteMany()`, and similar operations that specifies which documents to match. Example: `{ age: { $gte: 18 }, status: "active" }`. Multiple fields in a filter are implicitly ANDed together.

**Query operator**
A special keyword prefixed with `$` used within a query filter to express conditions more complex than simple equality. Categories include comparison (`$eq`, `$gt`, `$lt`, `$in`), logical (`$and`, `$or`, `$not`), element (`$exists`, `$type`), and array (`$elemMatch`, `$all`, `$size`).

**Query planner**
The internal MongoDB component that evaluates candidate index plans, estimates their cost, chooses the best plan, and caches that plan for reuse. Plan cache entries are invalidated when the collection's data distribution changes significantly (e.g., after index rebuilds or large write batches).

---

## R

**Ranged sharding**
A sharding strategy where documents are distributed across shards by contiguous ranges of shard key values. Range queries on the shard key can be routed to a single shard (targeted queries). The risk is monotonically increasing keys (like timestamps) concentrating all new writes on one shard — a hotspot.

**Read concern**
A setting that controls the consistency and isolation level of read operations. `local` returns the most recent data on the node (may be rolled back); `majority` returns data acknowledged by a majority of the replica set (durable); `linearizable` provides the strongest guarantee but has higher latency. Choose based on your consistency requirements.

**Read preference**
A driver-level setting that controls which replica set member(s) a client sends read operations to. Options: `primary` (default, always read from primary), `primaryPreferred`, `secondary`, `secondaryPreferred`, `nearest`. Distributing reads to secondaries can reduce primary load but may return slightly stale data.

**Referencing**
Storing a relationship between documents by saving the `_id` of one document inside another, rather than embedding the related data. Example: an order document stores `userId: ObjectId("...")` instead of duplicating user data. Applications must issue a second query (or `$lookup`) to resolve the reference. Preferred when related data is large, frequently updated, or accessed independently.

**Replica set**
A group of `mongod` instances that maintain the same dataset through replication. A replica set has one primary and one or more secondaries (and optionally arbiters). It provides high availability, automatic failover, and read scaling. All production deployments should use at least a three-member replica set.

**replaceOne()**
A write operation that replaces an entire matched document with a new document (preserving `_id`). Unlike `updateOne()` with update operators, `replaceOne()` overwrites all fields except `_id`. Useful when the application holds the complete new state of a document.

**Retryable writes**
A driver feature (enabled by default in modern drivers) that automatically retries certain write operations once if a transient network error or primary failover is detected. The server uses a unique operation ID to deduplicate retried operations, ensuring they are applied exactly once.

---

## S

**Scatter-gather query**
A query in a sharded cluster that cannot be routed to a single shard because the query filter does not include the shard key (or uses a range on a hashed shard key). The `mongos` sends the query to all shards and merges the results. Scatter-gather queries scale poorly as shard count grows; targeted queries are preferred.

**Schema validation**
A MongoDB feature that enforces document structure rules at the collection level. Rules are expressed using JSON Schema (`$jsonSchema`) or query operators and configured via `db.createCollection()` or `collMod`. Validation can be set to `strict` (reject invalid documents) or `moderate` (only validate existing documents that already match).

**Schemaless**
The property of MongoDB collections whereby no fixed column schema is enforced by the database engine itself — documents in the same collection can have different fields and value types. "Schemaless" does not mean "schema-free in practice"; applications and teams define and evolve schemas, but enforcement is the application's or schema-validation's responsibility rather than the database engine's.

**Secondary**
A replica set member that replicates data from the primary by continuously applying entries from the primary's oplog. Secondaries can serve reads (depending on read preference) and participate in elections. A secondary that falls too far behind the primary is said to be in replication lag.

**Session**
A server-side context that groups one or more operations to enable causal consistency and multi-document transactions. Drivers start sessions explicitly; sessions carry a logical session ID and, in transactions, a transaction number. Sessions also enable retryable writes and causal consistency guarantees.

**Shard**
A single node or replica set in a sharded cluster that holds a subset of the total data. Each shard is responsible for a set of chunks. Adding shards increases both storage capacity and throughput.

**Shard key**
A field (or compound set of fields) whose value MongoDB uses to determine which shard stores a given document. Choosing the right shard key is one of the most consequential design decisions in a sharded deployment — it affects write distribution, query targeting, and the ability to split chunks. The shard key is immutable once set (though MongoDB introduced limited shard key refinement in newer versions — verify current docs).

**Sharding**
The horizontal scaling strategy where data is partitioned across multiple shards based on a shard key. Sharding allows a MongoDB deployment to exceed the storage and throughput limits of a single server. It adds architectural complexity and should be adopted only when vertical scaling or replica-set read scaling is insufficient.

**Single-document atomicity**
The guarantee that all read-modify-write operations on a single document are atomic — no other operation can observe a partial update. This is MongoDB's strongest built-in atomicity guarantee and requires no transaction overhead. Embedding related data in one document maximizes the benefit of single-document atomicity.

**Snapshot isolation**
A concurrency control guarantee where a transaction reads from a consistent snapshot of the database as of its start time, unaffected by concurrent writes. MongoDB multi-document transactions provide snapshot isolation, ensuring the transaction sees a stable view of the data throughout its duration.

**Sparse index**
An index that only includes documents where the indexed field exists (i.e., is not absent). Sparse indexes are smaller than full indexes on optional fields. Note: in most cases, partial indexes are more flexible and preferred over sparse indexes.

**$sort**
An aggregation stage (or a `find()` cursor method) that orders documents by one or more fields. `1` for ascending, `-1` for descending. When placed after `$match` and `$limit` in a pipeline, and backed by an index, `$sort` can avoid an in-memory sort.

---

## T

**Text index**
A special index type that tokenizes and stems string fields to support full-text search via the `$text` query operator. A collection can have at most one text index (which can cover multiple fields). Text indexes are language-aware but less powerful than Atlas Search for advanced relevance ranking.

**TTL index**
A Time-To-Live index on a `Date` field that instructs MongoDB to automatically delete documents after a specified number of seconds. Example: indexing `createdAt` with `expireAfterSeconds: 3600` deletes documents one hour after their `createdAt` timestamp. The TTL background thread runs approximately once per minute (verify current docs for exact behavior).

**Transaction**
See **Multi-document transaction**.

---

## U

**Unbounded array antipattern**
A schema design mistake where an array field inside a document is allowed to grow without limit over time. Because MongoDB enforces a maximum document size (check current docs for the exact limit), an ever-growing array will eventually cause write failures. It also degrades index performance (multikey indexes) and increases document size. The fix is to move array elements to a separate collection or to cap/prune the array.

**$unwind**
An aggregation pipeline stage that deconstructs an array field, outputting one document per array element. Example: a document with `tags: ["mongodb", "nosql"]` becomes two documents, each with a single `tags` string. Typically used before `$group` to aggregate on array contents. Be aware that `$unwind` can dramatically increase the number of documents in the pipeline.

**Update operator**
A `$`-prefixed keyword used in update operations to modify specific fields without replacing the entire document. Common operators: `$set` (set a field value), `$unset` (remove a field), `$inc` (increment a number), `$push` / `$pull` (add/remove array elements), `$rename` (rename a field). Using update operators is more efficient than `replaceOne()` for partial updates.

**Upsert**
An update option (`{ upsert: true }`) that inserts a new document if no document matches the filter, or updates the matching document if one exists. The name is a portmanteau of "update" and "insert." Useful for idempotent write patterns.

---

## V

**Validation**
See **Schema validation**.

**View**
A read-only, named aggregation pipeline stored on the server. Clients query a view like a collection but the pipeline executes on the fly against the underlying collection(s). Views do not store data; they are a convenience layer for encapsulating complex transformations.

---

## W

**Wire protocol**
The binary message format MongoDB clients and servers use to communicate over TCP. The protocol defines opcodes for queries, inserts, updates, deletes, and administrative commands. Drivers implement the wire protocol; application developers interact only with driver APIs.

**Working set**
The subset of data and indexes that MongoDB accesses most frequently. When the working set fits in RAM (in the WiredTiger cache), queries are served from memory, which is extremely fast. When the working set exceeds available RAM, MongoDB must read from disk, dramatically increasing latency. Sizing RAM to fit the working set is the most impactful performance tuning action.

**Write concern**
A setting that controls how many replica set members must acknowledge a write before MongoDB reports success to the client. `w: 1` (default) requires only primary acknowledgment; `w: "majority"` waits for a majority of voting members; `w: 0` is fire-and-forget (no acknowledgment). Higher write concern = stronger durability, higher latency.

**WiredTiger**
The default storage engine for MongoDB (since MongoDB 3.2). WiredTiger uses MVCC (Multi-Version Concurrency Control) for document-level locking, a write-ahead journal, snappy/zlib/zstd compression, and a configurable in-memory cache. It replaced the older MMAPv1 engine and provides significantly better concurrency and compression.

---

## Z

**Zstd**
One of the compression algorithms available in WiredTiger (alongside snappy and zlib). Zstd generally achieves the best compression ratios at the cost of slightly higher CPU usage. Compression is configured per-collection at creation time and is transparent to application code.

---

*Verify all version-specific limits, default values, and pricing against the [MongoDB official documentation](https://www.mongodb.com/docs/).*
