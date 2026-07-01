# Database Internals — The Layer Beneath Your ORM — Dictionary

Every term used across the ten lessons, in roughly alphabetical order — plain English, no jargon left unexplained.

---

- **Advisory lock**: An application-level lock that lives on a server session rather than on a row or table. Because it is tied to the session, transaction-mode pooling (which hands sessions back between transactions) can silently break code that relies on advisory locks.

- **Analyze (statistics gathering)**: The operation that samples a table's rows and writes fresh statistics — row counts, histograms, most-common values — back to the catalog. Without periodic analysis the query planner works from stale data and makes poor estimates.

- **B-tree**: A balanced, sorted tree index structure. Internal (routing) nodes hold separator keys that direct a search down the right branch; leaf nodes hold the actual index keys and pointers to table rows. Reads are fast because the tree stays uniformly shallow regardless of table size.

- **B+tree**: The dominant B-tree variant used in practice, where all keys and row pointers live only in the leaf nodes and every leaf is linked to the next in sorted order. The linked leaf chain makes range scans efficient: find the first matching key, then follow the chain without returning to internal nodes.

- **Balanced tree**: A tree that actively keeps every path from root to leaf the same length (or within one level). Balanced height means every lookup costs the same small number of page reads, preventing worst-case O(n) searches.

- **Bloom filter**: A compact probabilistic data structure that can answer "this key is definitely not in this file" with no false negatives (but rare false positives). LSM engines attach one to each SSTable so a point lookup can skip files that cannot contain the key, cutting read amplification.

- **Buffer pool / page cache**: The database's private in-memory region that caches hot pages from disk. Almost all reads and writes touch the buffer pool first; actual disk I/O only happens on a miss (read) or when dirty pages are flushed (write).

- **Cardinality**: The estimated number of rows flowing out of a plan node after its filter or join has been applied. The planner multiplies and chains cardinality estimates to compare the cost of candidate plans; large errors cascade into bad choices downstream.

- **Checkpoint**: A periodic operation where the database flushes all currently dirty buffer-pool pages to their data files and records the checkpoint's position in the WAL. At recovery time, the engine only needs to replay the WAL from the most recent checkpoint rather than from the beginning of time.

- **Clustered / primary index**: An index that physically orders the table's rows by its key — the table's row data is stored inside the index's leaf pages rather than separately. In MySQL InnoDB every table has exactly one clustered index; in PostgreSQL all tables are heap-organized (there is no true clustered index by default, though CLUSTER reorders a heap once).

- **Commit modes (synchronous / group / asynchronous)**: Synchronous commit flushes the WAL record to durable storage before acknowledging the transaction (zero data-loss window). Group commit amortizes one flush across several concurrent transactions. Asynchronous commit acknowledges immediately and flushes later, trading a small data-loss window for higher throughput.

- **Composite index**: An index built on two or more columns, sorted first by the leading column, then by the second within equal leading values, and so on. Range queries on the leading column are fast; queries that skip the leading column cannot use the index efficiently.

- **Connection**: A client session to the database, typically backed by a dedicated OS process or thread on the server side, each with its own memory allocation, authentication state, and cached prepared statements. Establishing a connection is expensive — typically involving a TCP handshake, authentication, and memory allocation — which is why pooling exists.

- **Connection pool**: A middleware layer (or in-process library) that keeps a set of pre-opened server connections and multiplexes many client requests onto that smaller set. Pooling amortizes connection overhead and caps the total number of server-side processes under load.

- **Cost units**: The planner's internal, dimensionless numbers representing relative work. They are not milliseconds or I/O counts — only the ratio between two nodes' costs matters. A sequential page read and a random page read have different cost-unit weights, and these weights can be tuned.

- **Cost-based optimization**: A planning strategy that assigns an estimated cost to every candidate plan (or plan fragment) and selects the cheapest. It relies entirely on the accuracy of statistics; bad statistics produce bad cost estimates and bad plan choices.

- **Covering index / index-only scan**: When an index contains every column a query needs — in its key or as an included column — the engine can answer the query entirely from the index without fetching any table rows. This is called an index-only scan and eliminates the extra random I/O for each row lookup.

- **Crash recovery**: The process of replaying the WAL forward from the last checkpoint after an unexpected shutdown. Redo records are re-applied to bring data pages to the exact state they were in at the last committed transaction, then any uncommitted transactions are rolled back.

- **Cross-layer incident**: A production failure whose root cause chains through multiple internal layers — for example: a long-running transaction holds old MVCC snapshots, preventing version garbage collection, bloating the table, reducing buffer-pool hit ratio, causing an index to look expensive to the planner, triggering a full scan that fills the connection queue. Understanding the stack is what lets you diagnose it.

- **Data skew**: Uneven value distribution in a column — some values appear far more than others. Skew makes a single global selectivity estimate wrong for specific parameter values, which can cause the planner to choose a plan that is great for common values and terrible for rare ones (or vice versa).

- **Data-loss window**: The span of recently committed work that could be lost if the database crashes under a relaxed durability mode. With asynchronous commit, any transactions acknowledged but not yet flushed to durable storage fall within the window.

- **Dirty page**: A page that has been modified in the buffer pool but whose changes have not yet been written to its permanent data file on disk. Dirty pages must be flushed eventually; the WAL ordering rule governs when they may be written.

- **Dirty read**: A concurrency anomaly where a transaction reads data written by another transaction that has not yet committed. Most isolation levels (read committed and above) prevent this.

- **Disk write cache**: A volatile buffer inside the storage device itself. If a drive acknowledges a write to the OS without actually persisting it, a power failure can corrupt data even after a successful fsync. Enterprise drives and database servers are configured to disable or flush this cache on fsync.

- **Durability**: The ACID guarantee that a committed transaction's changes survive any subsequent crash. Durability sits on a spectrum defined by how strictly the WAL is flushed: fully synchronous gives zero loss; asynchronous modes accept a small window of potential loss in exchange for throughput.

- **Estimated vs actual rows**: The planner's predicted row count for a node (from statistics) versus the count actually produced during execution. EXPLAIN ANALYZE shows both. A large gap reveals a modeling error — stale statistics, column correlation, or extreme skew — and is the starting point for diagnosing bad plans.

- **Eviction**: Removing a page from the buffer pool to make room for a newly requested page. The engine picks a victim page according to its replacement policy (typically some variant of LRU), writing it to disk first if it is dirty.

- **Extended / multi-column statistics**: Catalog entries that capture the joint distribution of two or more columns, including their correlation. With extended statistics the planner can correct the independence assumption for known correlated column pairs and produce much more accurate row estimates.

- **Fanout**: The number of child pointers stored in a single internal node of a B-tree. High fanout — a direct consequence of large page size and compact keys — means the tree needs very few levels to index millions of rows, keeping every lookup to a handful of page reads.

- **fsync**: The POSIX system call that instructs the OS to flush all buffered writes for a file descriptor through to durable storage. A commit is not truly durable until the WAL record has been fsync'd; skipping it trades durability for throughput.

- **Full scan (sequential scan)**: A plan node that reads every page of a table from first to last, examining each row to see whether it matches the query's predicates. Sequential scans have low per-page cost (purely sequential I/O) but total cost scales linearly with table size.

- **Hash join**: A join strategy that builds an in-memory hash table on one input (the smaller side), then probes that table for each row of the other input. Efficient for large unsorted inputs when neither side has a useful index; falls apart if the build side does not fit in working memory and must spill to disk.

- **Histogram**: A per-column summary stored in catalog statistics that records how values are distributed across ranges (buckets). The planner uses histograms to estimate what fraction of rows a range predicate will keep, giving much better estimates than a naive uniform-distribution assumption.

- **Hit ratio**: The fraction of page requests served from the buffer pool without going to disk. A hit ratio near 1.0 means the working set fits in memory; a falling hit ratio signals that the workload has outgrown the buffer pool and is becoming I/O-bound.

- **Independence assumption**: The default planner assumption that two column predicates are statistically independent — that knowing one predicate's selectivity says nothing about the other's. When columns are correlated (e.g., city and zip code), this assumption causes the planner to underestimate the combined selectivity, producing row-count errors that compound for each additional predicate.

- **Index**: A separate, sorted data structure maintained alongside a table that stores copies of one or more columns together with a pointer back to the full row. Indexes allow the engine to jump directly to matching rows without reading the entire table, at the ongoing cost of keeping the index updated on every write.

- **Index scan**: A plan node that traverses an index to find pointers to matching rows and then fetches those rows from the table. Faster than a sequential scan when selectivity is high (few rows match), but each random table fetch adds I/O cost, which can make it slower than a full scan for low-selectivity predicates.

- **Internal node / leaf node**: In a B-tree, internal nodes contain separator keys and pointers to child nodes — they route a search but hold no row data. Leaf nodes hold the actual index keys and row pointers (and in a B+tree they are linked together in sorted order for range scans).

- **Isolation level**: A policy setting that defines which concurrency anomalies a transaction is permitted to observe. The SQL standard defines (weakest to strongest) read uncommitted, read committed, repeatable read, and serializable. Different databases implement these with different mechanisms and occasionally different semantics.

- **Leftmost-prefix rule**: A composite index on (A, B, C) can accelerate a query only if the query constrains a leading prefix of those columns — A alone, A+B, or A+B+C — in that order. A query that filters only on B or only on C cannot use the index efficiently because the data is not sorted in a useful order for those columns without A being fixed.

- **Lookup**: A read operation that uses an index to navigate directly to the page(s) holding desired rows instead of reading the entire table. A lookup's cost is proportional to the height of the index plus the number of matching rows, not to the table size.

- **LRU**: Least-recently-used, the classic buffer-pool eviction heuristic: when space is needed, discard the page that was accessed least recently, on the theory that recently used pages are more likely to be needed again. Real engines use approximations of LRU (e.g., clock or two-queue variants) to avoid expensive exact tracking.

- **LSM-tree (log-structured merge-tree)**: A write-optimized index family that converts random writes into sequential I/O by staging writes first in a sorted in-memory buffer (memtable), flushing to sorted immutable on-disk files (SSTables), then periodically merging those files via compaction. Reads may need to check multiple files, which is the tradeoff for high write throughput.

- **Memtable**: The in-memory, sorted, mutable buffer where an LSM engine records every new write first. Once the memtable reaches its size threshold it is flushed atomically to disk as an immutable SSTable, and a new empty memtable takes its place.

- **Merge join**: A join strategy that merges two inputs that are both already sorted on the join key, advancing through each in lock-step like a zipper. Very efficient when both inputs arrive pre-sorted (e.g., from index scans or earlier sort steps), because it makes a single linear pass through each.

- **Memory-bound vs I/O-bound**: A workload is memory-bound when the buffer pool is large enough to hold the hot working set — throughput is limited by CPU and memory bandwidth, not disk. It is I/O-bound when the working set exceeds the buffer pool and many page requests result in disk reads — disk latency dominates.

- **Most-common values**: A catalog entry listing the most frequently occurring values in a column and their estimated frequencies. These entries let the planner handle skewed distributions accurately: an equality predicate on a common value gets a precise estimate rather than one derived from the histogram bucket it happens to fall in.

- **MVCC (multi-version concurrency control)**: A concurrency strategy where writes create new row versions rather than overwriting existing data in place. Readers see a snapshot of versions that were committed before their transaction began; this means readers and writers never block each other, enabling high concurrency.

- **N-distinct**: The estimated number of distinct values in a column, stored in catalog statistics. Used to estimate the selectivity of equality predicates (roughly 1 / n-distinct) and to size hash tables during join planning.

- **Nested loop join**: A join strategy that, for each row of the outer (driving) input, scans or probes the inner input for matching rows. Optimal when the inner input is small or has an index on the join key; becomes expensive for large, unindexed inner inputs because it performs one inner probe per outer row.

- **Non-repeatable read**: A concurrency anomaly where a transaction reads a row, another transaction commits a change to that row, and the first transaction re-reads the row and sees the new value — the same query returned different results within one transaction. Repeatable read and serializable isolation prevent this.

- **OS page cache**: The operating system's file-data cache, a layer of RAM between the application and the storage device. When the database writes to a file, the bytes may sit in the OS page cache — volatile memory — before reaching disk. fsync forces them through; without it, data can be lost on a crash even if the application "wrote" it.

- **Page (block)**: The fixed-size unit of storage and I/O used by a database engine — commonly 4 KB, 8 KB, or 16 KB. The engine always reads and writes whole pages, never individual rows. This is the foundational physical fact from which most performance properties (scan cost, index depth, write amplification) follow.

- **Page split**: The operation triggered when a B-tree leaf page is full and a new key must be inserted. The engine allocates a new leaf page, moves roughly half the entries into it, and inserts a new separator key into the parent internal node. Splits propagate upward if the parent is also full, occasionally reaching the root and growing the tree by one level.

- **Phantom**: A concurrency anomaly where a transaction runs a range query, another transaction inserts rows that satisfy the range, and the first transaction re-runs the same range query and sees the new rows. Serializable isolation prevents phantoms; repeatable read does not in all implementations.

- **Plan tree**: The tree of operator nodes shown by EXPLAIN. Data flows from the leaf nodes (table or index scans) upward through join and filter nodes to the root. Reading the tree bottom-up matches the execution order: each node consumes its children's output rows.

- **Pointer / row id**: The reference stored inside an index entry that locates the full row in the table. In heap-organized databases this is typically a physical (file, page, slot) address; in clustered-index designs the secondary index stores the primary key value as the pointer, requiring a second lookup.

- **Prepared statement**: A query that has been parsed, planned, and cached on the server side under a name. Re-executing it skips the planning step and reuses the cached plan. Because prepared statements are session-scoped, transaction-mode pooling (which detaches sessions between transactions) can silently invalidate them.

- **Query planner / optimizer**: The database component that takes a parsed query, enumerates candidate execution plans (different scan types, join orders, join strategies), estimates the cost of each using statistics, and selects the cheapest one to hand to the executor.

- **Read amplification**: Extra read work caused by a design that may require checking multiple locations for a single key. In LSM engines a point lookup may need to probe the memtable and every SSTable level until the key is found or all are exhausted. Bloom filters reduce but do not eliminate this cost.

- **Read committed**: An isolation level where each statement within a transaction takes a fresh snapshot of committed data. It prevents dirty reads but allows non-repeatable reads (a row re-read within the same transaction may show a newer committed value).

- **Read replica**: A copy of the database that receives a stream of changes from the primary and serves read queries, offloading the primary and allowing horizontal read scaling. The tradeoff is replication lag: the replica may be slightly behind the primary, so reads can return stale data.

- **Redo**: The recovery phase that re-applies WAL records for committed transactions to bring data file pages forward to the state they were in at the last committed transaction before the crash. Redo completes before undo runs.

- **Repeatable read / snapshot isolation**: An isolation level that holds a single consistent snapshot for the entire duration of a transaction. Re-reading the same row always returns the same committed value the transaction first saw, preventing non-repeatable reads. Whether phantoms are prevented depends on the implementation.

- **Replication lag**: The delay between when a write is committed on the primary and when it is visible on a replica. Under heavy write load or network delay, a replica can fall seconds or minutes behind. Reads from a lagging replica may miss recent writes.

- **Row / tuple**: A single logical record stored inside a table page. Under heap storage a row occupies a contiguous slot within a page. Under MVCC, one logical row may have multiple physical versions (tuples) across the same or different pages, each tagged with the transaction that created it.

- **Row version**: One physical copy of a logical row created by a write under MVCC. The version is tagged with the transaction ID that created it (xmin) and, optionally, the transaction that superseded it (xmax). Readers use these tags to determine which version was visible at their snapshot time.

- **Secondary index**: An index separate from the table's primary/clustered organization. Its entries point back to the row's location in the primary structure (by physical address or by primary key). Every secondary index incurs a maintenance cost on writes and may require a second lookup to fetch columns not in the index.

- **Selectivity**: The fraction of rows a predicate is estimated to keep after filtering. A predicate that keeps 1% of rows has 0.01 selectivity (high selectivity, meaning few rows survive). High selectivity favors an index scan; low selectivity (many rows survive) often favors a sequential scan.

- **Serializable**: The strongest standard isolation level, which guarantees that transactions execute as if they had run one at a time in some serial order, even though they may have run concurrently. Modern databases implement this with either two-phase locking or serializable snapshot isolation (detecting conflicts rather than always blocking).

- **Serialization failure**: An error returned to the client (typically error code 40001 in PostgreSQL) when the database detects that a transaction cannot be committed without violating serializability. The correct response is to retry the transaction from the beginning, not to attempt a partial fix.

- **Session pooling**: A pooling mode where each client session is assigned a dedicated server connection for the lifetime of the client's session. It is the safest mode (all session-scoped state is preserved) but provides the least concurrency multiplexing — the number of concurrent sessions is capped by the connection limit.

- **Snapshot**: A consistent view of the database representing which committed row versions were visible as of a specific instant (typically the start of the transaction or the start of a statement, depending on isolation level). All reads within the snapshot's scope see a coherent, point-in-time view regardless of concurrent writes.

- **Space amplification**: The ratio of storage actually used to the minimum storage needed for the live data. In LSM engines, superseded row versions and deleted keys remain on disk until compaction removes them; in MVCC heap tables they remain until vacuum collects them. High space amplification wastes disk and increases scan cost.

- **Spill to disk**: What happens when an operation (sort, hash join, hash aggregate) exceeds its working-memory budget. The engine writes intermediate data to temporary disk files, then reads it back — turning a memory-speed operation into an I/O-bound one. Visible as "Sort Method: external merge" or "Batches > 1" in EXPLAIN ANALYZE.

- **SSTable (Sorted String Table)**: An immutable, sorted on-disk file produced when an LSM memtable is flushed. Once written, an SSTable is never modified; new writes go to the current memtable. Multiple SSTables accumulate over time and are periodically merged and deduplicated by compaction.

- **Statistics**: Periodically gathered numeric summaries of a table's content — total row count, column value distributions, distinct-value counts, most-common values — stored in the catalog. The query planner consults statistics exclusively when estimating how many rows a plan node will produce; it does not sample the table at planning time.

- **Tombstone**: A special marker record written to an LSM SSTable to record that a key was deleted. Because SSTables are immutable, a delete cannot remove the key in place — instead a tombstone is appended. During compaction, when a tombstone meets the older version of the key in a lower-level SSTable, both are discarded together.

- **Transaction pooling**: A pooling mode where a server connection is leased to a client only for the duration of a single transaction, then returned to the pool. This allows far more concurrent clients than server connections support, but it breaks any feature that depends on session-scoped state — prepared statements, advisory locks, temporary tables, session-level variables.

- **Version garbage collection (vacuum / purge / undo cleanup)**: The background process that reclaims storage occupied by MVCC row versions that are no longer visible to any active transaction. In PostgreSQL this is VACUUM; in MySQL InnoDB it is the purge thread. Without it, dead versions accumulate, bloating tables and degrading scan performance.

- **WAL ordering rule**: The invariant that a dirty buffer-pool page must not be written to its data file until the WAL record describing that modification has already been flushed to durable storage. This ensures that after a crash, the WAL contains enough information to redo any change that reached the data file — nothing is lost and nothing is inconsistent.

- **Working memory (sort / hash memory)**: The per-operation RAM budget allocated for a sort or hash-based operation (hash join, hash aggregate). If the data to be sorted or hashed fits within this budget the operation runs entirely in memory; if it exceeds the budget the operation spills intermediate data to disk.

- **Write amplification**: The ratio of total bytes written to disk (to all structures) versus the bytes in the original user write. Every INSERT, UPDATE, or DELETE must update all relevant indexes in addition to the table, multiplying disk writes. LSM compaction further amplifies writes because data is rewritten at each level merge.

- **Write-ahead log (WAL)**: A sequential, append-only log of every change made to data pages. Before modifying a data page in the buffer pool, the engine writes a log record describing the change. On commit, the WAL record is flushed to durable storage before the transaction is acknowledged. This makes individual data-page flushes lazy and turns random writes into sequential log writes.

- **Write skew**: A concurrency anomaly unique to snapshot isolation. Two concurrent transactions each read an overlapping set of rows and then each writes to a disjoint (non-overlapping) subset of those rows based on what they read. Neither write conflicts with the other at the row level, yet the combined result violates an application invariant that the reads were checking. Only serializable isolation prevents write skew.
