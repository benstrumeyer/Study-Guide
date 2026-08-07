# Database Indexes

## The ladder

1. [What an Index Is](./overview.md) — An index maps keys to physical locations (page ID, offset, RID); it reaches disk only through the buffer pool's FetchPage/UnpinPage, splits into ordered vs hash families, and sits beneath the executor and above the buffer pool.
2. [B-Tree and B+ Tree Internals](./btree.md) — Wide, shallow trees minimize disk I/O; B+ Trees keep values in doubly-linked leaves, and the lesson walks node anatomy plus the full read, insert-with-split, and delete-with-coalesce-or-redistribute call chains, ending at WAL and page flushing.
3. [Log-Structured Merge Tree (LSM Tree)](./lsm.md) — Turns every write into a sequential append via MemTable, WAL, and immutable SSTables, then details the flush pipeline, SSTable block layout, layered read path, compaction with its k-way MergingIterator, and Bloom filter sizing.
4. [Hash Indexes](./hash-indexes.md) — Linear probing with tombstones and load-factor-driven resize in memory, then extendible hashing on disk — directory of 2^global_depth pointers, local_depth-driven bucket splits, and WAL coupling.
5. [Inverted Index Internals](./inverted-index.md) — Full-text search as term-to-posting-list: the analysis chain, delta-varint and Frame Of Reference compression, the buffer-then-flush-to-segment indexing path, the term-seek query path with BM25 scoring, and segment merging as a k-way merge.
6. [Query Planner and Index Selection](./query-planner.md) — How an access path is chosen: sampled statistics and selectivity estimation for equality and range predicates, cost formulas for sequential, index, and bitmap heap scans, path pruning, ORDER BY matching, and index-only scans.
7. [Index Concurrency](./concurrency.md) — Latches versus transaction locks, latch crabbing with its safety condition across read, optimistic, and pessimistic descents, phantom prevention via gap locks or commit-time conflict checking, and MVCC's consequence that index entries carry no version information.

## Reference

- [Rubric](./rubric.md) — rate yourself
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
