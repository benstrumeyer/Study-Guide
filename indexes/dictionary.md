---
tags: [databases, data-structures, indexes, dictionary]
---

# Database Indexes — Dictionary

Every term a reader meets in this guide, defined plainly, grouped by the lesson that introduces it and alphabetical within each group. If a definition feels thin, the lesson linked at the end of each heading has the full call-chain version.

---

## Foundations: the layer and its vocabulary

Introduced in [overview.md](./overview.md).

- **access path** — the specific method the executor uses to retrieve rows for a table in a query (e.g. a sequential scan or an index scan). The planner picks one per table and encodes the choice into the plan tree.
- **branching factor** — the number of children a tree node can have. A B+ Tree pushes this into the hundreds by packing many keys per page, which is what keeps the tree only a few levels deep.
- **buffer pool manager** — the in-memory page cache that sits between all index code and raw disk. Index code never reads disk directly; it calls `FetchPage(page_id)` to get a page and `UnpinPage(page_id, is_dirty)` to release it.
- **dirty page** — a page in the buffer pool that has been modified in memory but not yet flushed to disk.
- **hash index** — an index that maps a key to a bucket through a hash function. It supports only equality lookups, but does so in roughly O(1) instead of O(log N).
- **LSN (Log Sequence Number)** — a monotonically increasing integer stamped on every write-ahead log record. Pages track the LSN of the last write that touched them, which is what crash recovery uses to know what has and hasn't been applied.
- **ordered index** — an index that keeps keys sorted, so it can serve range scans, ORDER BY acceleration, and prefix searches in addition to equality lookups. B+ Trees and LSM Trees are both ordered indexes.
- **page** — a fixed-size block of bytes (typically 4 KB or 16 KB) and the unit of I/O. Every index node is stored as one page.
- **page ID** — a logical identifier for a page within a file or tablespace, used to look the page up through the buffer pool.
- **pin and unpin** — the buffer pool's protocol for tracking who is using a page in memory. `FetchPage` returns a pinned page so it can't be evicted while in use; the caller calls `UnpinPage` when done, and only unpinned pages are eligible for eviction.
- **plan tree** — the tree of physical plan nodes (like `IndexScanPlanNode` or `SeqScanPlanNode`) that the query planner emits and the executor walks to run a query.
- **record ID (RID)** — a `(page_id, slot_number)` pair that uniquely identifies a row's physical location in the table heap. This is what an index leaf actually stores as its value.
- **slot** — a position within a page's header that records the offset and length of one record stored in that page.
- **table heap** — the on-disk storage structure holding the actual rows of a table. An index scan returns RIDs; resolving a RID into a full row means fetching it from the table heap via something like `TableHeap::GetTuple(rid, txn)`.

---

## B+ Trees: splits, merges, and recovery

Introduced in [btree.md](./btree.md).

- **ARIES recovery** — the crash-recovery scheme built on write-ahead logging, where a REDO pass restores all committed changes and an UNDO pass rolls back uncommitted ones using the log's before-images.
- **B+ Tree** — the ordered index nearly every real database uses. Internal nodes hold only keys and child pointers; all data values live in the leaf nodes, and the leaves are chained together for fast range scans.
- **coalesce** — the merge operation used when an underflowing node's sibling is itself already at minimum occupancy: all entries move into the sibling, the emptied page is freed, and the separator key is removed from the parent (which can itself underflow and recurse).
- **internal node** — a B+ Tree node that stores N keys and N+1 child page IDs but no data values, used purely to route a search down to the right child.
- **leaf chain** — the doubly-linked list connecting a B+ Tree's leaf nodes via `prev_page_id`/`next_page_id`, which lets a range scan walk sideways through leaves without climbing back up the tree.
- **leaf node** — a B+ Tree node that stores the actual key-value pairs (the value being a Record ID), plus pointers to the previous and next leaf in the chain.
- **minimum occupancy** — the lowest number of keys a node is allowed to hold (typically `max_size / 2`) before it's considered underflowing and must be redistributed or coalesced.
- **node split** — what happens when an insert lands in a full node: the node's upper half moves into a new sibling node, and the split key gets inserted into the parent, potentially cascading the split upward to the root.
- **REDO and UNDO passes** — the two passes of ARIES recovery after a crash. REDO replays log records in LSN order to restore committed changes; UNDO uses before-images to roll back changes from transactions that never committed.
- **redistribute** — the operation used when an underflowing node's sibling has more than the minimum number of keys: one key shifts across to the underflowing node, and the parent's separator key is updated to match.
- **split key** — the key promoted into the parent node when a child splits; it's the first key of the newly created sibling, and it becomes the separator between old and new children.
- **underflow** — the state of a node whose key count has dropped below minimum occupancy after a deletion, which triggers either a redistribute or a coalesce.
- **write-ahead log (WAL)** — the append-only log that records a change before the corresponding page modification is allowed to reach disk, guaranteeing recovery always has enough information to redo or undo it.

---

## LSM Trees: append, flush, compact

Introduced in [lsm.md](./lsm.md).

- **Bloom filter** — a probabilistic structure attached to each SSTable that answers "is this key definitely absent?" It has no false negatives but a tunable false positive rate, which lets reads skip a disk fetch whenever the filter reports absence.
- **compaction** — the background process that merges SSTable files together, discarding obsolete and tombstoned entries, to keep the number of files (and therefore read amplification) bounded.
- **data block** — the section of an SSTable holding sorted key-value pairs, written with prefix compression and periodic restart points.
- **double hashing** — the technique a Bloom filter uses to derive its k bit positions from a single base hash, instead of computing k independent hashes: `bitpos_i = (base_hash + i*delta) % m`.
- **false positive rate** — the probability that a Bloom filter reports a key as "maybe present" when it's actually absent. It is never a false negative — an "absent" answer from the filter is always correct.
- **filter block** — the section of an SSTable holding its Bloom filter(s), checked before the data block is read so absent keys never cost a disk fetch.
- **footer** — the fixed-size section at the end of an SSTable file that stores the offsets of the index block and filter block, plus a magic number for validation.
- **index block** — the section of an SSTable with one entry per data block (its largest key plus a block offset/size), letting a read binary-search to the right data block.
- **k-way merge** — the algorithm compaction uses to merge multiple sorted SSTable files into one: a priority queue over one iterator per input file always yields the globally smallest next key.
- **MemTable** — the in-memory sorted structure (typically a skip list) holding an LSM Tree's most recent writes before they're flushed to disk as an SSTable.
- **MergingIterator** — the iterator compaction constructs to perform the k-way merge, wrapping one iterator per input SSTable file.
- **prefix compression** — the technique used within an SSTable data block where each key stores only the length of its shared prefix with the previous key plus the differing suffix, instead of the full key.
- **read amplification** — the extra disk I/O a read pays because a key's value might exist in any of several sorted files, forcing multiple files to be checked instead of one.
- **restart point** — a periodically inserted full key within a prefix-compressed data block, allowing binary search inside the block even though most keys are stored as deltas.
- **sequence number** — a number stamped on every write that lets the read path stay snapshot-consistent by ignoring writes with a higher sequence number than the read's snapshot.
- **SSTable (Sorted String Table)** — an immutable, sorted file on disk produced by flushing a MemTable. SSTables are never modified in place, only created and later removed by compaction.
- **tombstone** — a marker written for a deleted key instead of physically removing it, because the key may still exist in an older SSTable that hasn't been compacted away yet.
- **write amplification** — the extra disk I/O caused by rewriting data multiple times as it moves through compaction levels, the cost an LSM Tree trades against its cheap sequential writes.

---

## Hash Indexes: probing and directories

Introduced in [hash-indexes.md](./hash-indexes.md).

- **bucket page** — a small, disk-resident page in extendible hashing that holds a handful of key-value entries and is scanned sequentially rather than searched, since it's small enough that a scan is cheap.
- **directory** — the in-memory array of `2^global_depth` pointers to bucket pages in extendible hashing, small enough to stay resident and used to route a hashed key to its bucket.
- **extendible hashing** — a disk-based hashing scheme that grows incrementally by doubling a directory of bucket pointers rather than rehashing the whole table, avoiding the cost of rewriting every page.
- **global depth** — the number of low-order hash bits the directory currently uses to route keys to buckets; doubling the directory increments it.
- **header page** — the specially pinned, conservatively flushed page holding the global depth and the directory itself, since losing it would strand every bucket.
- **linear probing** — an in-memory hashing scheme where a full slot causes the search to move forward through the array until it finds a match, an empty slot, or wraps all the way around.
- **load factor** — the ratio of occupied slots to total slots in a hash table; above roughly 0.7 it causes probe chains to lengthen severely and triggers a resize.
- **local depth** — the number of hash bits a specific bucket in extendible hashing actually depends on; comparing it to the global depth determines whether a bucket split needs the directory doubled or just repointed.
- **rehash and resize** — the operation that grows a linear-probing hash table: allocate an array of double the size and reinsert every live entry, an O(N) operation amortized across all the inserts that led up to it.

---

## Inverted Indexes: terms to documents

Introduced in [inverted-index.md](./inverted-index.md).

- **analysis chain** — the pipeline text passes through before becoming indexed terms: character filters, then a tokenizer, then a sequence of token filters.
- **BM25** — the standard relevance-scoring formula for full-text search, combining term frequency (with saturation), inverse document frequency, and a field-length normalization term.
- **delta encoding** — storing the difference from the previous value instead of the raw value; used for both document IDs and positions in a posting list, since consecutive IDs tend to be close together.
- **Frame Of Reference encoding** — a compression scheme that packs a block of 128 delta-encoded integers into the minimum number of bits needed to represent the block's largest value.
- **IDF (inverse document frequency)** — a BM25 input computed from how many documents in the collection contain a term versus the total document count; rarer terms score higher.
- **inverted index** — an index structure that maps terms to the documents (and optionally positions) they appear in, the inverse of the usual key-to-row mapping.
- **payload** — arbitrary bytes attached to a position in a posting list, available for application-specific use beyond frequency or offset data.
- **position list** — the list of positions within a document where a term occurs, stored alongside a posting so that phrase queries can check whether terms appear adjacent to each other.
- **posting list** — the sorted list of postings (at minimum a document ID, optionally term frequency, positions, and a payload) stored for one term.
- **segment** — an immutable set of files produced when an in-memory indexing buffer is flushed, analogous to an SSTable: a terms dictionary, posting lists, and related files.
- **segment merging** — the background process that merges multiple segments into one, the same k-way-merge shape as LSM compaction but applied to sorted terms instead of sorted keys.
- **stemming** — a token filter step that reduces a word to its stem form (e.g. "running" to "run") via algorithmic suffix-stripping, so searches match related word forms.
- **stopword** — a common word (like "the" or "and") dropped from the token stream by a token filter because it carries little search value.
- **term** — a single indexed word or token produced by the analysis chain; the key an inverted index maps from.
- **term frequency** — the number of times a term appears in a given document, one of the optional fields a posting can carry and a direct input to BM25 scoring.
- **terms dictionary** — the B-Tree-like structure built over all sorted terms in a segment, mapping each term to its posting list's location on disk.
- **token filter** — a transformation applied to each token after tokenization, run in sequence (e.g. lowercasing, stopword removal, stemming).
- **tokenizer** — the component that splits normalized text into raw tokens, with different implementations splitting on different rules (whitespace, Unicode word boundaries, n-gram prefixes).
- **varint** — a variable-length integer encoding used to store delta values compactly, so small deltas take fewer bytes than large ones.

---

## Query Planner: statistics, cost, and choice

Introduced in [query-planner.md](./query-planner.md).

- **bitmap heap scan** — a third access-path option between sequential and index scan: matching row locations are collected into a bitmap sorted by page, then heap pages are read in page order, amortizing random I/O when selectivity is moderate.
- **correlation statistic** — a per-column statistic measuring how closely the index's key order matches the table's physical row order; high correlation means clustered heap fetches, low correlation means effectively random I/O.
- **cpu_tuple_cost** — the planner's cost constant for processing one row in memory, used in the sequential scan cost formula.
- **distinct count** — a sampled statistic estimating how many distinct values a column has, used as an input to selectivity estimation when a value isn't in the most-common-values list.
- **histogram** — a sampled statistic recording bucket boundaries over a column's value distribution, used to estimate the selectivity of range predicates via binary search over the bounds.
- **index intersection** — a plan shape where the planner ANDs together the row sets from two separate index scans, used for multi-predicate queries when that's cheaper than a sequential scan.
- **index scan cost** — the estimated cost of an index-based access path: tree height at startup, plus index pages and heap pages fetched, each priced at `random_page_cost`.
- **index-only scan** — an access path that never touches the table heap because every column the query needs is already present in the index itself, subject to a visibility check.
- **most common values (MCV)** — a sampled list of a column's most frequent values along with their frequencies, used directly as the selectivity estimate for an equality predicate that matches one of them.
- **null fraction** — a sampled statistic recording what fraction of a column's values are NULL.
- **path dominance and pruning** — the rule the planner uses to discard candidate access paths: if one path is cheaper on every cost dimension than another, the dominated path is dropped before the cheapest remaining paths are chosen.
- **pathkeys** — the representation the planner uses to track a path's output ordering, used to detect when an index scan's natural order already matches an ORDER BY clause so the sort can be skipped.
- **random_page_cost** — the planner's cost constant for a random (non-sequential) page fetch, defaulting to a value several times higher than a sequential fetch to reflect disk seek latency.
- **selectivity** — the estimated fraction of a table's rows a predicate will match, the central input to every cost estimate the planner makes.
- **seq_page_cost** — the planner's cost constant for reading one page sequentially, the baseline unit other costs are expressed relative to.
- **sequential scan cost** — the estimated cost of a full-table scan: page count times `seq_page_cost` plus row count times `cpu_tuple_cost`.
- **visibility map** — a structure marking which table pages contain only rows visible to all transactions, letting an index-only scan skip the heap-visibility check (and the heap fetch) for those pages.

---

## Concurrency: latches, locks, and versions

Introduced in [concurrency.md](./concurrency.md).

- **gap lock** — a lock taken over the span between two index entries, used to prevent another transaction from inserting a new row into that range and causing a phantom.
- **latch** — a short-lived, physical read-write mutex on a page, held only for the duration of one operation, with no deadlock detection and no rollback semantics.
- **latch crabbing** — the standard algorithm for safe concurrent B-Tree traversal: latch a child, then release the parent's latch once the child is held, descending one step at a time.
- **latch set** — the collection (a stack or deque) of currently held page latches during a pessimistic descent, drained from the top once a safe node is reached.
- **lock** — a transaction-level, logical construct held for the duration of a transaction, acquired through the lock manager and subject to deadlock detection.
- **lock manager** — the component that grants transaction locks, maintaining a lock table keyed by resource and detecting deadlocks via cycle detection over the waiter graph.
- **MVCC (Multi-Version Concurrency Control)** — a concurrency scheme where readers never block writers and vice versa because each transaction sees a consistent snapshot of the database as of its start time.
- **optimistic descent** — a write-path strategy that first performs a read-latch-only descent to the leaf, then takes a write latch only on the leaf and checks safety, falling back to a pessimistic descent if the leaf turns out unsafe.
- **pessimistic descent** — a write-path strategy that takes write latches from the root downward, releasing the whole held ancestor set the moment it reaches a node proven safe.
- **phantom** — a row that appears in a repeated scan within the same transaction because another transaction inserted a matching row in between the two scans.
- **predicate lock** — a lock over a condition (rather than a specific row) intended to prevent phantoms by blocking any insert that would match the condition.
- **read view** — the set of transactions a reader treats as already committed when walking an undo chain, used to find the version of a row visible to that reader.
- **safe node** — a node where an operation is guaranteed not to propagate upward — not full, for an insert; above minimum occupancy, for a delete — which is the condition that lets ancestor latches be released early.
- **serializable snapshot isolation** — a concurrency scheme that detects phantoms at commit time via conflict-graph checking over read locks, instead of taking gap locks proactively during the transaction.
- **snapshot** — the consistent view of the database, as of a transaction's start time, that MVCC guarantees a reader sees regardless of concurrent writes.
- **undo log** — a structure chaining old row versions off the current row, walked backward by a reader that needs a version older than its snapshot.
- **vacuum** — the background process that lazily removes dead index entries (pointing to deleted heap tuples) by walking the leaf chain, since deletes don't clean up the index synchronously.
- **xmin and xmax** — the creating and deleting transaction IDs stamped on a row version, used to decide whether that version is visible to a given transaction's snapshot.

---

## Where to go next

- [concepts.md](./concepts.md) — the route up: why the lessons are in this order.
- [rubric.md](./rubric.md) — what each level can actually do, and how to tell you are stuck between two.
- [high-level-lesson.md](./high-level-lesson.md) — the long-form pass over the whole subject.
- [tools.md](./tools.md) and [debug.md](./debug.md) — the practical side.
</content>
