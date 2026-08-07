---
tags: [databases, data-structures, indexes, rubric]
---

# Database Indexes — Rubric

Seven levels, one per lesson in this guide. Each level says what you can actually **do** — closed-book, on a normal working day — and gives an honest signal that you are stuck between that level and the next. Find the highest level where *every* "can do" is true. If the stuck signal reads like a description of you, you are not at that level yet.

The whole guide is written at function-call granularity, so the levels are too: knowing that a B+ Tree splits is level 2 trivia, being able to say that `LeafPage::MoveHalfTo` runs before `InsertIntoParent` and why is level 2 competence.

---

## Level 1 — The Layer Beneath the Executor

**Lesson:** [overview.md](./overview.md)

**You can:**
- Say what an index actually stores: keys mapped to a physical location — a page ID, a byte offset, or a Record ID — not the row itself.
- Trace a SQL statement down through parser → analyzer/binder → planner → plan tree → executor → `Index::ScanKey` → `BufferPoolManager::FetchPage`, and say which layer knows about SQL types and which does not.
- Explain why index code never issues a raw `read()` syscall: it goes through `FetchPage(page_id)` / `UnpinPage(page_id, is_dirty)` and the buffer pool owns the page cache.
- Sort any index you meet into the two families — ordered (range scans, ORDER BY, prefix search) or hash (equality only) — and justify the sort.
- Define page, slot, page ID, RID, LSN, and dirty page without hedging.

**Stuck signal:** You can recite "indexes make queries faster" but cannot say what a Record ID is made of, or you assume an index scan returns rows rather than RIDs that still have to be resolved against the table heap.

---

## Level 2 — The Wide, Shallow Tree

**Lesson:** [btree.md](./btree.md)

**You can:**
- Explain why the branching factor, not the algorithm, is the point: hundreds of keys per page makes a billion-row tree 4–5 levels deep, so a point lookup touches 4–5 pages.
- State the B+ Tree refinement precisely — internal nodes hold keys and child pointers only, all values live in leaves, leaves are doubly linked — and derive why range scans never walk back up the tree.
- Draw a node's anatomy: node type, `size`, `max_size`, parent pointer, and for leaves `prev_page_id` / `next_page_id`; state the internal-node invariant over key[i] and child[i].
- Walk the read path as a call chain: `GetValue` → `FindLeafPage(SEARCH)` → `InternalPage::Lookup` (binary search) → repeat until `IsLeafPage()` → `LeafPage::Lookup`, unpinning each page as you leave it.
- Walk insertion including the split cascade: `LeafPage::Insert` → `Split` → `MoveHalfTo` (fixing the sibling chain) → `InsertIntoParent` → recursive parent split → `CreateNewRoot`.
- Walk deletion as its mirror: `RemoveAndDeleteRecord` → `CoalesceOrRedistribute`, and say when redistribution (`MoveFirstToEndOf` / `MoveLastToFrontOf` plus `SetKeyAt` on the parent separator) is chosen over coalescing (`MoveAllTo` plus `DeletePage` plus `InternalPage::Remove`).
- Explain why the WAL record is appended before the page change, and why pages are not flushed at modification time.

**Stuck signal:** You can say "the node splits" but cannot name what gets pushed into the parent, or you forget that a split can propagate all the way to a new root, or you think deletion is just insertion with a minus sign and cannot say what underflow triggers.

---

## Level 3 — Sequential Writes, Deferred Cost

**Lesson:** [lsm.md](./lsm.md)

**You can:**
- State the inversion in one sentence: a B-Tree pays random I/O at write time; an LSM Tree makes every write a sequential append and pays later, in compaction and in read amplification proportional to the number of sorted runs.
- Name the three moving parts — MemTable (skip list or red-black tree), WAL, immutable SSTables — and explain why `MemTable::Delete` writes a tombstone instead of removing the key.
- Walk the write path: `DB::Put` → `WriteBatch::Put` → `DBImpl::Write` → `log_writer_->AddRecord` → `WritableFile::Append` (and `Sync()` when asked) → `WriteBatch::Iterate(MemTableInserter*)` → `MemTable::Add(sequence_number, type, key, value)`.
- Walk the flush: `SwitchMemTable` → immutable queue → `CompactMemTable` → `BuildTable` → `TableBuilder::Add` / `Flush` / `Finish`, and say which WAL segments become deletable afterward.
- Lay out an SSTable from front to back — data blocks with prefix-compressed keys and restart points, filter block, index block (one entry per data block), 48-byte footer — and say what each section is used for at read time.
- Walk the read path through the layers newest-to-oldest, including why Level 0 files must all be checked while Level 1+ allows a `FindFile` binary search, and where `KeyMayMatch` cuts off the disk I/O.
- Explain compaction: what `MaybeScheduleCompaction` watches, how `PickCompaction` plus `GetOverlappingInputs` choose inputs, how the MergingIterator does the k-way merge, when a key is obsolete, and how `VersionSet::LogAndApply` makes the swap atomic.
- Explain a Bloom filter from both ends: `m = bits_per_key * n`, `k ≈ bits_per_key * 0.693`, the double-hashing trick for k positions, and why it has false positives but never false negatives.

**Stuck signal:** You can name MemTable and SSTable but cannot say why a delete has to write something rather than erase something, or you treat compaction as "cleanup" without being able to say which two costs it is trading against each other.

---

## Level 4 — Buckets Without Order

**Lesson:** [hash-indexes.md](./hash-indexes.md)

**You can:**
- Implement and explain linear probing: `Insert` probes forward for an empty slot or a tombstone; `GetValue` probes forward until match, empty slot, or full wrap.
- Explain tombstoning as a correctness requirement, not an optimization — clearing a slot outright makes a later `GetValue` stop at the gap and wrongly report a live key absent.
- Say what a load factor above ~0.7 does to probe chains and what `Resize()` costs (new array of double size, re-`Insert` every live entry, O(N) amortized).
- Explain why linear probing does not survive the move to disk, and how extendible hashing avoids rewriting every page: a directory of 2^`global_depth` pointers plus on-disk bucket pages.
- Walk `SplitInsert`: compare `local_depth` to `global_depth`, double the directory via `IncrementGlobalDepth` when they are equal (entries i and i + 2^old_depth aliasing the same bucket), split the bucket on the newly revealed hash bit, repoint directory entries, retry the insert.
- Say why a bucket page can be scanned sequentially rather than searched, and why the header page holding global depth and the directory is pinned and flushed conservatively.

**Stuck signal:** You can hash a key into a bucket but cannot explain what `local_depth` is *for*, or you cannot say why doubling the directory does not require touching every bucket page.

---

## Level 5 — Terms to Documents

**Lesson:** [inverted-index.md](./inverted-index.md)

**You can:**
- Flip the mapping consciously: an inverted index goes term → posting list of doc IDs (with optional term frequency, positions, payload), and say which query features each optional part unlocks.
- Walk the analysis chain in order: `Analyzer::Analyze` → `CharFilter::Filter` → a tokenizer (standard, whitespace, edge-n-gram, each with a different splitting rule) → token filters in sequence (lowercase, stopword, stemmer) → `(term, position, start_offset, end_offset)` tuples.
- Explain posting-list compression: delta-encoded doc IDs written as varints, positions delta-encoded within a document, and Frame Of Reference packing a 128-integer block into the minimum bit width.
- Walk the indexing path: `AddDocument` → `DocumentsWriter::UpdateDocument` → `TermsHash` of `BytesRefHash` buckets with `PostingsArray` slices out of a `ByteBlockPool` → RAM-budget-triggered `Flush` → sort terms → `BlockTreeTermsWriter` builds the terms dictionary → an immutable segment.
- Walk the query path: `Search` → `Rewrite` (wildcards expand into boolean term alternatives) → `createWeight` → `TermsEnum::SeekExact` in the terms dictionary → `PostingsEnum` over the compressed list → `nextDoc()` decoding deltas; and for phrases, position iterators advancing in lockstep.
- State the BM25 shape and where its inputs come from: IDF from `docFreq` and `maxDoc`, the frequency saturation term with k1, the length normalization with b.
- Point at the structural echo: segment merging via `MultiTermsEnum` is the same k-way merge as LSM compaction, over terms instead of keys.

**Stuck signal:** You can describe tokenization but cannot say why the same analysis chain must run at query time as at index time, or you cannot explain what positions buy you over a plain doc-ID list.

---

## Level 6 — Choosing Between Them

**Lesson:** [query-planner.md](./query-planner.md)

**You can:**
- Frame the planner's real job: turn a logical query into a physical plan, where the decisive single-table choice is the access method.
- Explain where selectivity estimates come from — sampled statistics, null fraction, distinct count, an MCV list with frequencies, a histogram — and how `eqsel` uses the MCV list with a fallback formula when the value is not in it, while a range predicate binary-searches the histogram.
- Say why multiplying two predicates' selectivities is a simplification and what breaks it (column correlation), and name the escape hatch.
- Compute and compare costs: sequential scan as page count times `seq_page_cost` plus rows times `cpu_tuple_cost`; index scan as tree height at startup plus index pages and heap pages times `random_page_cost`; and explain why the default 4.0 ratio is a spinning-disk assumption that is often wrong on SSDs.
- Explain what the correlation statistic measures and why it moves the heap-fetch estimate, and when a bitmap heap scan beats both alternatives.
- Explain path pruning: dominated paths dropped by `add_path`, then `cheapest_total_path` and `cheapest_startup_path` chosen; why an index matching ORDER BY gets a cost advantage by zeroing the sort.
- Explain an index-only scan and what still has to be checked (visibility) before the heap fetch can actually be skipped.

**Stuck signal:** You can read a plan output but cannot say which statistic would have to be wrong to produce a bad plan, or you believe "it should have used the index" without being able to name the cost term that made the scan look cheaper.

---

## Level 7 — Correct Under Concurrent Writers

**Lesson:** [concurrency.md](./concurrency.md)

**You can:**
- Separate latches from locks along every axis: duration (microseconds vs the transaction), mechanism (read-write mutex on a page vs the lock manager's table and waiter queues), deadlock handling (none vs cycle detection), and rollback semantics — and say why traversal uses latches.
- State the safety condition that makes crabbing work: a node is safe if the operation cannot propagate upward — not full for insert, above minimum occupancy for delete — and therefore ancestors' latches can be released.
- Walk all three descents: read crabbing (latch child, release parent, only the leaf held at the end), the optimistic write (read-latch descent, W-latch the leaf, proceed if safe), and the pessimistic fallback (W-latch from the root, releasing the whole ancestor set the moment a safe node is reached).
- Describe the latch set concretely as a stack/deque of held pages that is drained front-to-back when a safe node is found.
- Define a phantom with a concrete two-transaction interleaving, and contrast the two defenses: gap locks over the span between index entries, versus commit-time conflict-graph checking with read locks under serializable snapshot isolation.
- Explain the MVCC split: one engine stores `xmin`/`xmax` on the heap tuple, keeps no version information in the index at all, and therefore checks visibility on the heap fetch while a vacuum process lazily reaps dead index entries down the leaf chain; another chains old row versions into an undo log that readers walk backward until they reach a version their read view can see.

**Stuck signal:** You can define MVCC but cannot say what it implies about what an index entry does *not* contain, or you can name latch crabbing but cannot state the safety test that lets a latch be released early.

---

## Where to go next

- [concepts.md](./concepts.md) — the route up: why the lessons are in this order.
- [high-level-lesson.md](./high-level-lesson.md) — the long-form pass over the whole subject.
- [tools.md](./tools.md) and [debug.md](./debug.md) — the practical side.
