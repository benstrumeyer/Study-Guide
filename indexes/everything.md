Indexes. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/high-level-lesson.md)
5. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/debug.md)
6. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/tools.md)
7. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/dictionary.md)
8. [Btree](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/btree.md)
9. [Concurrency](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/concurrency.md)
10. [Hash Indexes](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/hash-indexes.md)
11. [Inverted Index](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/inverted-index.md)
12. [Lsm](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/lsm.md)
13. [Overview](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/overview.md)
14. [Query Planner](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/query-planner.md)
15. [README](https://github.com/benstrumeyer/Study-Guide/blob/main/indexes/README.md)


Part 1. Index.

Database Indexes.

The ladder.
What an Index Is, An index maps keys to physical locations (page ID, offset, RID); it reaches disk only through the buffer pool's FetchPage/UnpinPage, splits into ordered vs hash families, and sits beneath the executor and above the buffer pool.
B Tree and B+ Tree Internals, Wide, shallow trees minimize disk I/O; B+ Trees keep values in doubly linked leaves, and the lesson walks node anatomy plus the full read, insert with split, and delete with coalesce or redistribute call chains, ending at WAL and page flushing.
Log Structured Merge Tree (LSM Tree), Turns every write into a sequential append via MemTable, WAL, and immutable SSTables, then details the flush pipeline, SSTable block layout, layered read path, compaction with its k way MergingIterator, and Bloom filter sizing.
Hash Indexes, Linear probing with tombstones and load factor driven resize in memory, then extendible hashing on disk, directory of 2 global depth pointers, local depth driven bucket splits, and WAL coupling.
Inverted Index Internals, Full text search as term to posting list: the analysis chain, delta varint and Frame Of Reference compression, the buffer then flush to segment indexing path, the term seek query path with BM25 scoring, and segment merging as a k way merge.
Query Planner and Index Selection, How an access path is chosen: sampled statistics and selectivity estimation for equality and range predicates, cost formulas for sequential, index, and bitmap heap scans, path pruning, ORDER BY matching, and index only scans.
Index Concurrency, Latches versus transaction locks, latch crabbing with its safety condition across read, optimistic, and pessimistic descents, phantom prevention via gap locks or commit time conflict checking, and MVCC's consequence that index entries carry no version information.

Reference.
Rubric, rate yourself
Concepts, the route up
Dictionary, every term


Part 2. Rubric.

Database Indexes, Rubric.

Seven levels, one per lesson in this guide. Each level says what you can actually do, closed book, on a normal working day, and gives an honest signal that you are stuck between that level and the next. Find the highest level where every "can do" is true. If the stuck signal reads like a description of you, you are not at that level yet.

The whole guide is written at function call granularity, so the levels are too: knowing that a B+ Tree splits is level 2 trivia, being able to say that runs before InsertIntoParent and why is level 2 competence.

Level 1, The Layer Beneath the Executor.

Lesson: overview.md

You can:
Say what an index actually stores: keys mapped to a physical location, a page ID, a byte offset, or a Record ID, not the row itself.
Trace a SQL statement down through parser becomes analyzer/binder becomes planner becomes plan tree becomes executor becomes becomes, and say which layer knows about SQL types and which does not.
Explain why index code never issues a raw read syscall: it goes through / and the buffer pool owns the page cache.
Sort any index you meet into the two families, ordered (range scans, ORDER BY, prefix search) or hash (equality only), and justify the sort.
Define page, slot, page ID, RID, LSN, and dirty page without hedging.

Stuck signal: You can recite "indexes make queries faster" but cannot say what a Record ID is made of, or you assume an index scan returns rows rather than RIDs that still have to be resolved against the table heap.

Level 2, The Wide, Shallow Tree.

Lesson: btree.md

You can:
Explain why the branching factor, not the algorithm, is the point: hundreds of keys per page makes a billion row tree 4, 5 levels deep, so a point lookup touches 4, 5 pages.
State the B+ Tree refinement precisely, internal nodes hold keys and child pointers only, all values live in leaves, leaves are doubly linked, and derive why range scans never walk back up the tree.
Draw a node's anatomy: node type, size, max size, parent pointer, and for leaves prev page id / next page id; state the internal node invariant over key i and child i.
Walk the read path as a call chain: GetValue becomes becomes (binary search) becomes repeat until IsLeafPage becomes, unpinning each page as you leave it.
Walk insertion including the split cascade: becomes Split becomes MoveHalfTo (fixing the sibling chain) becomes InsertIntoParent becomes recursive parent split becomes CreateNewRoot.
Walk deletion as its mirror: RemoveAndDeleteRecord becomes CoalesceOrRedistribute, and say when redistribution (MoveFirstToEndOf / MoveLastToFrontOf plus SetKeyAt on the parent separator) is chosen over coalescing (MoveAllTo plus DeletePage plus ).
Explain why the WAL record is appended before the page change, and why pages are not flushed at modification time.

Stuck signal: You can say "the node splits" but cannot name what gets pushed into the parent, or you forget that a split can propagate all the way to a new root, or you think deletion is just insertion with a minus sign and cannot say what underflow triggers.

Level 3, Sequential Writes, Deferred Cost.

Lesson: lsm.md

You can:
State the inversion in one sentence: a B Tree pays random I/O at write time; an LSM Tree makes every write a sequential append and pays later, in compaction and in read amplification proportional to the number of sorted runs.
Name the three moving parts, MemTable (skip list or red black tree), WAL, immutable SSTables, and explain why writes a tombstone instead of removing the key.
Walk the write path: becomes becomes becomes becomes (and Sync when asked) becomes becomes.
Walk the flush: SwitchMemTable becomes immutable queue becomes CompactMemTable becomes BuildTable becomes / Flush / Finish, and say which WAL segments become deletable afterward.
Lay out an SSTable from front to back, data blocks with prefix compressed keys and restart points, filter block, index block (one entry per data block), 48 byte footer, and say what each section is used for at read time.
Walk the read path through the layers newest to oldest, including why Level 0 files must all be checked while Level 1+ allows a FindFile binary search, and where KeyMayMatch cuts off the disk I/O.
Explain compaction: what MaybeScheduleCompaction watches, how PickCompaction plus GetOverlappingInputs choose inputs, how the MergingIterator does the k way merge, when a key is obsolete, and how makes the swap atomic.
Explain a Bloom filter from both ends, the double hashing trick for k positions, and why it has false positives but never false negatives.

Stuck signal: You can name MemTable and SSTable but cannot say why a delete has to write something rather than erase something, or you treat compaction as "cleanup" without being able to say which two costs it is trading against each other.

Level 4, Buckets Without Order.

Lesson: hash indexes.md

You can:
Implement and explain linear probing: Insert probes forward for an empty slot or a tombstone; GetValue probes forward until match, empty slot, or full wrap.
Explain tombstoning as a correctness requirement, not an optimization, clearing a slot outright makes a later GetValue stop at the gap and wrongly report a live key absent.
Say what a load factor above 0.7 does to probe chains and what Resize costs (new array of double size, re Insert every live entry, O(N) amortized).
Explain why linear probing does not survive the move to disk, and how extendible hashing avoids rewriting every page: a directory of 2 global depth pointers plus on disk bucket pages.
Walk SplitInsert: compare local depth to global depth, double the directory via IncrementGlobalDepth when they are equal (entries i and i + 2 old depth aliasing the same bucket), split the bucket on the newly revealed hash bit, repoint directory entries, retry the insert.
Say why a bucket page can be scanned sequentially rather than searched, and why the header page holding global depth and the directory is pinned and flushed conservatively.

Stuck signal: You can hash a key into a bucket but cannot explain what local depth is for, or you cannot say why doubling the directory does not require touching every bucket page.

Level 5, Terms to Documents.

Lesson: inverted index.md

You can:
Flip the mapping consciously: an inverted index goes term becomes posting list of doc IDs (with optional term frequency, positions, payload), and say which query features each optional part unlocks.
Walk the analysis chain in order: becomes becomes a tokenizer (standard, whitespace, edge n gram, each with a different splitting rule) becomes token filters in sequence (lowercase, stopword, stemmer) becomes tuples.
Explain posting list compression: delta encoded doc IDs written as varints, positions delta encoded within a document, and Frame Of Reference packing a 128 integer block into the minimum bit width.
Walk the indexing path: AddDocument becomes becomes TermsHash of BytesRefHash buckets with PostingsArray slices out of a ByteBlockPool becomes RAM budget triggered Flush becomes sort terms becomes BlockTreeTermsWriter builds the terms dictionary becomes an immutable segment.
Walk the query path: Search becomes Rewrite (wildcards expand into boolean term alternatives) becomes createWeight becomes in the terms dictionary becomes PostingsEnum over the compressed list becomes nextDoc decoding deltas; and for phrases, position iterators advancing in lockstep.
State the BM25 shape and where its inputs come from: IDF from docFreq and maxDoc, the frequency saturation term with k1, the length normalization with b.
Point at the structural echo: segment merging via MultiTermsEnum is the same k way merge as LSM compaction, over terms instead of keys.

Stuck signal: You can describe tokenization but cannot say why the same analysis chain must run at query time as at index time, or you cannot explain what positions buy you over a plain doc ID list.

Level 6, Choosing Between Them.

Lesson: query planner.md

You can:
Frame the planner's real job: turn a logical query into a physical plan, where the decisive single table choice is the access method.
Explain where selectivity estimates come from, sampled statistics, null fraction, distinct count, an MCV list with frequencies, a histogram, and how eqsel uses the MCV list with a fallback formula when the value is not in it, while a range predicate binary searches the histogram.
Say why multiplying two predicates' selectivities is a simplification and what breaks it (column correlation), and name the escape hatch.
Compute and compare costs: sequential scan as page count times seq page cost plus rows times cpu tuple cost; index scan as tree height at startup plus index pages and heap pages times random page cost; and explain why the default 4.0 ratio is a spinning disk assumption that is often wrong on SSDs.
Explain what the correlation statistic measures and why it moves the heap fetch estimate, and when a bitmap heap scan beats both alternatives.
Explain path pruning: dominated paths dropped by add path, then cheapest total path and cheapest startup path chosen; why an index matching ORDER BY gets a cost advantage by zeroing the sort.
Explain an index only scan and what still has to be checked (visibility) before the heap fetch can actually be skipped.

Stuck signal: You can read a plan output but cannot say which statistic would have to be wrong to produce a bad plan, or you believe "it should have used the index" without being able to name the cost term that made the scan look cheaper.

Level 7, Correct Under Concurrent Writers.

Lesson: concurrency.md

You can:
Separate latches from locks along every axis: duration (microseconds vs the transaction), mechanism (read write mutex on a page vs the lock manager's table and waiter queues), deadlock handling (none vs cycle detection), and rollback semantics, and say why traversal uses latches.
State the safety condition that makes crabbing work: a node is safe if the operation cannot propagate upward, not full for insert, above minimum occupancy for delete, and therefore ancestors' latches can be released.
Walk all three descents: read crabbing (latch child, release parent, only the leaf held at the end), the optimistic write (read latch descent, W latch the leaf, proceed if safe), and the pessimistic fallback (W latch from the root, releasing the whole ancestor set the moment a safe node is reached).
Describe the latch set concretely as a stack/deque of held pages that is drained front to back when a safe node is found.
Define a phantom with a concrete two transaction interleaving, and contrast the two defenses: gap locks over the span between index entries, versus commit time conflict graph checking with read locks under serializable snapshot isolation.
Explain the MVCC split: one engine stores xmin/xmax on the heap tuple, keeps no version information in the index at all, and therefore checks visibility on the heap fetch while a vacuum process lazily reaps dead index entries down the leaf chain; another chains old row versions into an undo log that readers walk backward until they reach a version their read view can see.

Stuck signal: You can define MVCC but cannot say what it implies about what an index entry does not contain, or you can name latch crabbing but cannot state the safety test that lets a latch be released early.

Where to go next.
concepts.md, the route up: why the lessons are in this order.
high level lesson.md, the long form pass over the whole subject.
tools.md and debug.md, the practical side.


Part 3. Concepts.

Database Indexes, Concepts.

The route up. One section per lesson, each with a Cluster (what that rung actually contains) and a Handle (the one image that makes it stick), plus the reason that rung sits where it does.

The organizing claim of this guide is that an index is not a trick for making queries fast, it is a layer with a fixed position in the stack, sitting beneath the executor and above the buffer pool, speaking in pages and Record IDs. Every later lesson is a variation on one question: given that you must find keys inside pages you fetch through a buffer pool, what shape do you give the pages?

So the ladder goes: establish the layer, then the ordered structure that dominates it, then the write optimized inversion of that structure, then the unordered alternative, then the same idea pointed at text, then the component that chooses between all of them, and finally the correctness constraints that apply to all of them at once.

Two edges in that picture are the ones worth arguing about, and both are deliberate. lsm comes before because it is the other ordered structure, you learn the ordered family completely before dropping order. And concurrency comes last not because it is hardest but because it is the only lesson that needs the split/merge machinery of btree already loaded in memory; the safety condition it turns on is stated in terms of "will this node split."

1, overview.md.

Cluster: What an index stores (keys to a physical location: page ID, byte offset, Record ID) and what it does not store. The buffer pool as the only door to disk, returns a pinned pointer, gives it back, and no index code ever calls a raw syscall. The two families, split on one property: does the structure preserve order? The full path from a SQL string down to a page read. The working vocabulary: page, slot, page ID, RID, LSN, dirty page.

Handle: An index is a card catalog, not a copy of the books, it hands you a shelf number, and someone else still has to walk to the shelf.

This is first because everything after it is expressed in these terms. You cannot read the B+ Tree call chains without knowing that "fetch the root and cast the bytes to " means going through the buffer pool, and you cannot read the planner lesson without knowing that an index scan produces RIDs that still cost a heap fetch to resolve.

The one distinction to carry forward is the order/no order split, because it is what makes the whole rest of the guide branch:

Lesson: overview.md

2, btree.md.

Cluster: Why branching factor beats cleverness, hundreds of keys per page makes a billion row tree 4, 5 levels deep. The B+ refinement: internal nodes carry keys and child pointers only, all values sit in doubly linked leaves, so a range scan never climbs back up. Node anatomy as a page layout. The read path as a descent that unpins as it goes. The write path and its split cascade, Split, MoveHalfTo, InsertIntoParent, recursion upward, CreateNewRoot. The mirror image on delete: underflow, then redistribute if the sibling can spare a key, coalesce if it cannot, recursing upward the same way. WAL before the page change, flush whenever the buffer pool feels like it.

Handle: A B+ Tree is a filing cabinet with a very wide index card at the front of each drawer, you read four cards to reach any file in the building, and the files themselves are chained so you can read a whole range by walking sideways.

It comes second because it is the default. Almost every index anyone will ever touch is this structure, and the two mechanisms it introduces, the recursive split and the recursive merge, are the ones every later lesson either avoids (LSM), replaces (extendible hashing), prices (the planner), or protects (concurrency).

The split cascade is the specific thing to hold, because it is what makes writes expensive and what latching later has to guard:

Lesson: btree.md

3, lsm.md.

Cluster: The inversion, every write becomes a sequential append, and the cost moves to background compaction and to reads that must consult many sorted runs. Three parts: MemTable, WAL, immutable SSTables. Tombstones, because you cannot erase a key that still exists in an older file. The write path down to. The flush that turns a frozen MemTable into a Level 0 SSTable through TableBuilder. The SSTable's internal layout, front to back: data blocks with prefix compression and restart points, filter block, index block, footer. The read path checking layers newest to oldest, with Bloom filters short circuiting disk I/O. Compaction: what triggers it, how inputs are picked, the MergingIterator's k way merge, what makes a key obsolete, and the atomic version swap. Bloom filter sizing and the double hashing trick.

Handle: An LSM Tree is an inbox you never file into, you drop everything on top, and a background clerk periodically merges the piles so that finding things does not get slower forever.

It comes third, directly after B+ Trees, because it only makes sense as a response to them. The opening move of the lesson is a criticism of in place page updates, and you can only feel that criticism if you have just walked the split path and seen how much work a write costs. Learning LSM first would leave "write amplification" as a phrase rather than a consequence.

It also plants two things the ladder collects later: the Bloom filter (a probabilistic pre check before a fetch) and the k way merge over sorted runs, which reappears almost verbatim in the search lesson.

Lesson: lsm.md

4, hash indexes.md.

Cluster: Linear probing in memory: probe forward on insert, probe forward on lookup, and tombstone on delete, because a cleared slot silently breaks every probe chain that ran through it. Load factor around 0.7 as the point where probe chains blow up, and resize as a full O(N) rehash. Then the disk version of the problem: you cannot rewrite every page to grow, so extendible hashing grows incrementally through a directory of 2 global depth pointers over bucket pages, with local depth per bucket deciding whether a split needs the directory doubled or just repointed. Bucket pages small enough to scan rather than search. The header page as a specially pinned, conservatively flushed structure. WAL coupling, same as everywhere else.

Handle: A hash index is a coat check with numbered hooks and no order at all, instant if you have the ticket, useless if you want "all the coats between 40 and 60."

It comes fourth because it is the contrast rung. Having seen two ordered structures back to back, dropping order is now a visible trade rather than an arbitrary design: you gain O(1) point lookups and you lose range scans, ORDER BY acceleration, and prefix search, all of which you just spent two lessons learning to value.

Extendible hashing specifically needs btree behind it too, because it is the same lesson, a structure that must grow without rewriting the world, solved a completely different way. The B+ Tree splits a node and pushes a separator up; extendible hashing splits a bucket and doubles a directory. Seeing both is what makes "incremental growth" a design space rather than a fact.

Lesson: hash indexes.md

5, inverted index.md.

Cluster: The inversion of the mapping: term to posting list, where a posting is a doc ID plus optionally term frequency, positions, and payload. The analysis chain as a pipeline, character filters, then a tokenizer, then token filters in sequence, producing. Compression as a first class concern: delta encoded varints for doc IDs and positions, Frame Of Reference bit packing over 128 integer blocks. The indexing path: an in memory buffer of per term posting slices, flushed on a RAM budget into an immutable segment with a terms dictionary. The query path: rewrite, seek the term in the dictionary, iterate the posting list, advance position iterators in lockstep for phrases. BM25 and where its inputs come from. Segment merging as a k way merge over terms.

Handle: An inverted index is the index at the back of a textbook, you do not scan the book for a word, you look the word up and it tells you every page it lives on.

It comes fifth because it is the payoff for having learned LSM. The lesson's own text points at the resemblance twice: the in memory buffer is "similar to an LSM MemTable," and posting list merging is "exactly like LSM compaction's MergingIterator." Read in this order, the whole indexing side of full text search costs almost nothing new, the genuinely new material is the analysis chain, the compression, and the scoring.

The three structures now stand side by side, and that comparison is the actual content of this rung:

Lesson: inverted index.md

6, query planner.md.

Cluster: The planner as the component that turns a logical query into a physical plan, whose decisive single table choice is the access method. Statistics as the substitute for knowing: null fraction, distinct count, most common value list with frequencies, histogram bounds, all from a sample. Selectivity estimation for equality (MCV hit, else a fallback fraction) and for ranges (binary search over histogram bounds). Independence as a convenient lie, and correlated columns as its failure mode. Cost formulas: sequential scan priced in seq page cost and cpu tuple cost; index scan priced in tree height, index pages, and heap pages at random page cost; correlation shifting the heap fetch estimate; bitmap heap scan as the middle option for moderate selectivity. Path pruning to a cheapest total and a cheapest startup path. ORDER BY matching an index sort order as a free sort. Index only scans and the visibility check that gates them.

Handle: The planner is a shopper with an outdated price list, it never actually knows what a query will cost, it estimates from last week's sample, and the entire quality of your database's behavior depends on how stale that sample is.

It comes sixth because it is the only lesson that requires all four structures to already be real to you. Its whole subject is choosing, and a choice you cannot evaluate is not a choice. The cost model prices exactly the things the earlier lessons described physically: index pages, heap pages, tree height, and the difference between sequential and random access.

It also closes the loop back to overview. That lesson said the planner examines available indexes and emits a plan node; this one says how the emission is actually decided.

Lesson: query planner.md

7, concurrency.md.

Cluster: Two mechanisms that get confused constantly: latches (a read write mutex on a page, microseconds, no deadlock detection, no rollback) and transaction locks (the lock manager, a lock table keyed by resource, waiter queues, cycle detection deadlock handling, held to commit). Why traversal uses the former. Latch crabbing, and the safety condition that powers it: a node is safe if the operation cannot propagate upward. The three descents, read crabbing, the optimistic write that read descends and only W latches the leaf, and the pessimistic fallback that W latches from the root and drains its ancestor latch set the moment it finds a safe node. Phantoms, and the two defenses: gap locking over the span between index entries, versus commit time conflict graph checking. MVCC, and the structural consequence that matters here, index entries carrying no version information at all, so visibility is decided at the heap fetch and dead entries are reaped lazily; against the alternative design where old versions chain into an undo log the reader walks backward.

Handle: Latch crabbing is climbing down a ladder hand over hand, you never let go of the rung above until you have a grip on the one below, and you let go of everything above you the moment you reach a rung that cannot shake.

It comes last for a specific reason, not a vague "it's advanced" one. The safety condition is defined in terms of splits and merges: safe means "this insert will not split" or "this delete will not underflow." Those are exactly the cascades from btree. Teach crabbing before the split cascade and the rule is arbitrary; teach it after and it is obvious.

The MVCC half lands last for a parallel reason: its punchline is a statement about what an index entry does not contain, which only means something once you know precisely what a leaf entry does contain, a key and a Record ID, from lesson 1 and lesson 2.

Related guides./hashing/ index.md, hash functions and Bloom filters as a subject in their own right./database internals/ index.md, the surrounding engine: storage, transactions, recovery./query optimization/ index.md, the planner's decisions from the outside, as tuning work.

Sibling core files./rubric.md, what each level can actually do, and how to tell you are stuck between two./high level lesson.md, the long form pass over the whole subject./tools.md, the practical tooling./debug.md, what goes wrong and how it is found.


Part 4. High Level Lesson.

Index Architecture, Standalone Mini Course.

This is a deep, code level walkthrough of how database and search indexes work internally, from on disk structures to the exact function call chains that power reads and writes. After this lesson you should be able to reason about query planners, write amplification, and compaction strategies without reading source code, and explain why a database chooses one index structure over another for a given workload.

This corpus (7 docs) covers: what an index fundamentally is and where it sits in the stack (overview), B Trees/B+ Trees (the read optimized ordered index), LSM Trees (the write optimized ordered index), hash indexes (point lookup only), inverted indexes (full text search), the query planner (how the engine picks among all of these), and concurrency (how any of this stays correct under concurrent access).

How to use this lesson: Read top to bottom once, overview and B Tree/LSM sections first, since later sections (inverted index, query planner, concurrency) build on their vocabulary (pages, buffer pool, WAL, compaction, latches). Then use it as a reference during voice Q&A, ask "why does X work that way" or "what would break if we skipped Y."

The Topic Map.
Overview: What an Index Is and Where It Lives.

The core idea. An index is a secondary data structure mapping keys to the physical location of data, a page ID, byte offset, or row pointer. Without one, finding a row means scanning every page sequentially (O(N) I/O). With one, a lookup touches O(log N) pages (ordered indexes) or O(1) hash buckets (hash indexes).

The buffer pool manager. The database engine never touches raw disk directly from index code. It goes through a buffer pool manager, an in memory page cache. returns a pinned pointer to a page; when done, the caller calls. Every index implementation in this lesson, B Tree, hash, LSM's SSTable reader, operates entirely through this interface. This matters because it's the seam where caching, eviction, and I/O batching all happen invisibly to the index logic itself.

The two families of indexes. Every index structure is either:
Ordered, keeps keys sorted, supports range scans, acceleration, prefix search. B Trees/B+ Trees are the canonical example; LSM Trees are a write optimized variant that maintains sorted order inside immutable file segments.
Hash based, maps a key to a bucket via a hash function. Supports only point lookups (equality). Collapses O(log N) traversal to O(1) but is useless for ranges. PostgreSQL's hash index and InnoDB's adaptive hash index are examples.

This ordered vs hash split is the single most important classification in the whole topic, it determines what query shapes an index can even serve, before cost or implementation details matter at all.

Where indexes sit in the stack (the full call path). A SQL query flows: parser (produces an AST) becomes analyzer/binder (resolves names to catalog entries) becomes query planner/optimizer (examines available indexes via, picks an access path, emits a plan tree of nodes like IndexScanPlanNode or SeqScanPlanNode) becomes executor (walks the plan tree; on hitting IndexScanExecutor, calls, which dispatches into the B Tree or hash implementation, which calls to traverse and returns record IDs) becomes the executor resolves each record ID into a full tuple via the table heap.

The key insight from this chain: indexes are a layer beneath the executor and above the buffer pool. They know about pages and page IDs, but nothing about SQL types or transaction semantics, those concerns live above (executor) and are handled via a separate coupling (transaction locks, covered in Concurrency) rather than baked into the index itself.

Key vocabulary used throughout every other section:
Page, fixed size block of bytes (4 KB or 16 KB typical). The unit of I/O.
Slot, a position in a page header recording a record's offset and length.
Page ID, logical identifier for a page within a file/tablespace.
Record ID (RID), a pair uniquely identifying a row.
LSN (Log Sequence Number), monotonically increasing integer stamped on every WAL record; pages track the LSN of their last write, used for crash recovery.
Dirty page, a page modified in the buffer pool but not yet flushed to disk.

Prove it: Draw the full call chain from down to a physical page fetch, naming every layer (parser becomes binder becomes planner becomes executor becomes index becomes buffer pool becomes table heap) and the specific function call at each hop.
B Tree and B+ Tree Internals.

Why not a binary tree. A binary search tree has branching factor 2, one key per node, two children. On a 4 KB page that wastes nearly the whole page. A B Tree packs hundreds of keys into a single node (= one page), making the tree much shallower: over a billion rows, a balanced B Tree might be only 4, 5 levels deep, so a point lookup touches at most 4, 5 pages. The foundational insight: wide, shallow trees minimize disk I/O, because I/O (not comparisons) is the expensive operation.

B+ Tree refinement. Nearly every real database implements a B+ Tree, not a raw B Tree: internal nodes store only keys and child pointers, no data values. All data lives in leaf nodes, and leaves are linked in a doubly linked list. Consequence: range scans are trivial, find the first key via one descent, then walk next page id pointers without ever climbing back up the tree.

Node anatomy. Every node is a page. The page header holds: node type (internal/leaf), current key count (size), max capacity (max size), parent pointer, and, for leaves only, prev page id/next page id. An internal node stores N keys and N+1 child page IDs with the invariant: all keys in the subtree rooted at child i are ≥ key i and key i+1. A leaf node stores up to max size key value pairs where the value is a Record ID pointing into the table heap, plus the linked list pointers.

Read path, point lookup. calls, which starts at the root, cast to, call (binary search over keys becomes child page ID), UnpinPage, repeat with the child until. At the leaf, binary searches the leaf; if found, writes the RID into value. The caller then uses that RID against the table heap. Key property: every page is fetched, read, and immediately unpinned, no pages held across the traversal on reads. This is what makes concurrent reads cheap (see Concurrency §7).

Write path, insertion, with splits. calls, this traversal uses latch crabbing (§7) to safely hold latches across pages, unlike the read path. At the leaf, shifts keys to keep sort order and bumps size. If, done, unpin dirty, write WAL via.

If the leaf is full, runs: (1) allocate a new leaf via; (2) copies the upper half of keys into the new leaf and relinks next page id pointers so the doubly linked chain stays intact; (3) the new leaf's first key (the split key) is inserted into the parent via. If the parent has room, does it in place. If the parent is also full, Split recurses upward. If the root itself splits, allocates a fresh root, inserts both children, updates root page id in the header page. So a full insert is: FindLeafPage becomes becomes (maybe) MoveHalfTo becomes InsertIntoParent becomes (maybe, recursively) CreateNewRoot. The recursive split propagation pattern is the thing to internalize, it's why tree height only ever grows from the root, keeping the tree balanced by construction.

Write path, deletion, with merges. becomes becomes shifts keys left, decrements size. If size stays ≥ minimum occupancy, done. If it underflows, runs: locate the sibling via the parent; prefer redistribute if the sibling has more than the minimum, MoveFirstToEndOf/MoveLastToFrontOf shifts one key across and the parent's separator key is updated; otherwise coalesce (merge), copies everything into the sibling, the emptied page is freed, and the parent's separator key is removed, which can itself underflow the parent and recurse CoalesceOrRedistribute all the way to the root. Symmetry with insertion: splits propagate up on overflow, merges propagate up on underflow.

On disk persistence. Every page modification is preceded by a WAL record  capturing before/after images, this is what enables ARIES style recovery: REDO replays committed changes in LSN order, UNDO rolls back uncommitted ones using before images. Pages are not flushed immediately on modification; FlushPage/FlushAllPages are what actually call. The ordering rules between log flush and page flush are the force before steal and no force WAL rules, i.e., the log record for a change must reach disk before (or as) the dirty page itself does, so recovery always has enough information to redo or undo.

Prove it: Trace, function by function, what happens when an insert causes a leaf split that propagates all the way to a root split, name every function called at each level.
LSM Tree Internals.

The core insight. B Trees are read optimized: every write navigates to a leaf and modifies a page in place, which under heavy write load means random I/O scattered across disk. An LSM Tree inverts this, all writes are sequential appends, and the cost is deferred to background compaction. Reads instead pay a cost proportional to the number of sorted run files on disk. LSM Trees power RocksDB, LevelDB, Cassandra, HBase, InfluxDB.

The three components. The MemTable is an in memory sorted structure (skip list or red black tree) holding the most recent writes. Delete inserts a tombstone marker rather than removing the key, because the key may still exist in an older SSTable on disk, you can't know it's truly gone until compaction confirms no lower level has it. The WAL is a sequential append only file: before any write lands in the MemTable, it's written via, guaranteeing that a crash before MemTable flush can still be recovered by replaying the WAL. SSTables (Sorted String Tables) are immutable sorted files on disk, once a MemTable fills, it's frozen and flushed as a new SSTable; SSTables are never modified in place, only created and later garbage collected via compaction.

The write path in detail. becomes stages via becomes becomes encodes the batch and calls on the WAL file descriptor (if sync is requested, flushes the kernel buffer immediately; otherwise the OS may briefly hold the bytes in page cache). Then visits each op and calls (or kTypeDeletion for tombstones). Internally an entry is stored as where. The write returns once durable in the WAL and visible in memory, no disk page was randomly updated. This is the entire point of the design.

MemTable flush becomes Level 0 SSTable. When exceeds write buffer size, atomically swaps in a fresh empty MemTable and pushes the full one onto an immutable MemTable queue; a background thread calls CompactMemTable. That calls, iterating the MemTable's sorted iterator and calling per entry, periodically flushing data blocks ( becomes becomes ). On completion, writes the filter block (Bloom filter), the index block (one entry per data block: last key + offset), and the footer (offsets of index/filter blocks), producing a self contained SSTable at Level 0. Once synced, WAL segments fully covered by the flush are deleted (DeleteObsoleteFiles).

SSTable internal structure, in write order. (1) Data blocks, sorted key value pairs with prefix compression: computes the shared prefix length with the previous key and emits, with periodic restart points storing a full key so binary search within a block is still possible despite the delta compression. (2) Filter block, one or more Bloom filters; hashes each key into the filter via. At read time, checks the filter before touching the data block, skipping disk reads for keys guaranteed absent. (3) Index block, one entry per data block: largest key in that block + a BlockHandle (offset+size); binary searchable to find candidate blocks. (4) Footer, fixed 48 bytes: the index block's handle, the filter block's handle, and a magic number for validation.

The read path. first snapshots the current sequence number, all reads are snapshot consistent, ignoring writes with a higher sequence number. Then it checks layers newest to oldest: (1) active MemTable via; (2) any immutable MemTables, same call; (3) SSTable levels from Level 0 upward, at Level 0 files can overlap so every file whose range includes the key must be checked, but Level 1+ files are non overlapping so FindFile binary searches to at most one candidate; (4) for each candidate file, checks an LRU cache for an already open Table object, opening it via (reads footer, loads index+filter blocks into memory) if not cached; (5) consults the Bloom filter first, if it says "absent," return immediately with zero disk I/O; if "maybe present," binary search the index block for the right data block, fetch/decompress it, then binary searches inside the block.

Compaction. Without it, Level 0 file count grows unbounded and every read must check every file (read amplification). checks thresholds (Level 0 file count, or a level's total size) and enqueues background work. BackgroundCompaction becomes selects a Level N file (round robin cursor, to avoid always compacting the same range) and finds overlapping Level N+1 files via GetOverlappingInputs. The merge itself, DoCompactionWork, builds a MergingIterator wrapping one iterator per input file, using a priority queue to always yield the globally smallest next key, exactly the same shape of algorithm used later for inverted index segment merging (§5). It calls for every non obsolete pair, obsolete meaning either a newer version exists at a higher priority level, or it's a tombstone with no older SSTable at a lower level that could still hold the key. When an output file hits max file size, it's closed and a new one opened. On completion, VersionEdit records (files added/removed) are committed via, atomically updating the MANIFEST and advancing to a new Version.

Bloom filter, mechanically. Answers one question: "is this key definitely absent from this file?" It's a bit array of length m with k independent hash functions. CreateFilter computes and (the optimal hash function count). For each key, gives a base hash, then k bit positions are derived via double hashing. KeyMayMatch re runs the same hashes and checks all k bits: if any bit is 0, the key is definitely absent (no false negatives ever); if all are 1, it's probably present (false positive rate ≈ ). With 10 bits/key and k=7, false positive rate is 1%. This asymmetry, no false negatives, occasional false positives, is exactly why it's safe to skip a disk read on a filter "miss" but not on a filter "hit."

Prove it: Walk through what happens end to end when a misses in the MemTable, misses the Bloom filter in the first candidate SSTable, but hits in a second candidate, name every function in that chain.
Hash Indexes.

Linear probing (in memory). The simplest hash index is a flat slot array. hashes the key to a slot index, then probes forward (wrapping around) until it hits an empty slot or a tombstoned (deleted) one, and writes there. hashes and probes forward comparing keys  until: a match (return true), an empty slot (key absent, return false), or a full wrap (table full, return false). Deletion uses tombstoning, marks the slot DELETED rather than clearing it, because clearing would break the probe chain: a later GetValue would stop at the gap and wrongly report a key as absent even though it was inserted further along the chain. A load factor (occupied/total) above 0.7 causes severe probe chain lengthening, triggering, allocate double the size, reinsert every live entry (O(N), amortized across all inserts).

Extendible hashing (disk based). Linear probing is impractical on disk because resizing means rewriting every page. Extendible hashing grows incrementally instead. Structure: a directory (in memory array of bucket page pointers, small enough to stay resident) plus bucket pages on disk. hashes the key, takes the low global depth bits as the directory index to find the target bucket, fetches it (FetchPage), and calls which finds an open slot and sets.

If the bucket is full, SplitInsert runs: (1) compare the bucket's local depth to global depth, if equal, the directory must double first (IncrementGlobalDepth: new array of 2x size, entries i and point to the same buckets, ); (2) split the full bucket, allocate a new bucket, increment the old bucket's local depth, redistribute entries between old/new buckets based on the newly revealed hash bit (GetArrayCopy enumerates, then each entry is re inserted); (3) update directory entries that should now point to the new bucket; (4) retry the original insert. GetValue/Remove do the same directory lookup, then scan the (small, 512 byte) bucket sequentially, sequential scan is fine at that size. The directory doubling only when needed (rather than a full rehash) is the key efficiency win over linear probing's resize.

WAL coupling. Disk based hash indexes log page modifications for crash recovery exactly like B Trees. The header page (holding global depth and the directory) is treated as specially pinned and flushed conservatively, since losing it would strand every bucket.

Prove it: Given a hash index at with a full bucket at, walk through the exact sequence of directory/bucket operations SplitInsert performs.
Inverted Index Internals (Full Text Search).

What it maps. A full text index maps terms (words/tokens) to posting lists (sorted lists of document IDs, optionally with positions). This is the backbone of Elasticsearch, Lucene, Solr, and Postgres full text search.

Tokenization pipeline. Before a term enters the index, raw text passes through an analysis chain: first calls to normalize characters (strip HTML, expand ligatures, normalize smart quotes). The result goes to, which splits into raw tokens, a StandardTokenizer splits on Unicode whitespace/punctuation boundaries, a WhitespaceTokenizer splits only on whitespace, an EdgeNGramTokenizer emits token prefixes (for autocomplete). The token stream then passes through zero or more TokenFilters in sequence: LowercaseFilter, StopFilter (drops tokens in a stopword set), SnowballStemmer (language specific suffix stripping to reduce words to stems). Final output: a stream of tuples.

Posting lists. For term T, a sorted array of postings, each holding at minimum a doc ID, and optionally: term frequency (occurrence count), a position list (enabling phrase queries), and a payload (arbitrary attached bytes). Posting lists are compressed: doc IDs are delta encoded varints, instead of storing raw IDs, store deltas, each as a variable length integer. Positions within a document are likewise delta encoded relative to the previous position. Lucene adds Frame Of Reference (FOR) encoding: pack a block of 128 delta encoded ints into the minimum bits needed for the block's largest value, accelerated by SIMD bit packing on modern CPUs.

Building the index. In Lucene, documents accumulate in an in memory IndexWriter buffer, structurally similar to an LSM MemTable. becomes runs the analysis chain per field, producing a map stored in TermsHash (an in memory hash of BytesRefHash buckets, one per term, each holding a growing PostingsArray). appends to per term byte slices backed by a ByteBlockPool (allocates large chunks, hands out sub slices per term). When the buffer exceeds its RAM budget (setRAMBufferSizeMB), runs: sorts all terms, and for each term in order writes the finalized, compressed posting list to disk via BlockTreeTermsWriter, which builds a B Tree like terms dictionary mapping each term to its posting list's file offset/length. The output is a Lucene segment, an immutable set of files: terms dictionary (/), posting lists (//), stored fields (/), norms (/). Note the parallel to LSM: in memory buffer becomes sort becomes immutable on disk segment, same shape as MemTable becomes SSTable.

The query path. first calls to expand query time constructs (e.g. a WildcardQuery becomes a BooleanQuery of TermQuery alternatives found by iterating the terms dictionary). For a TermQuery, createWeight produces a TermWeight; per segment, calls, a B Tree style lookup in the file, then opens an iterator over the compressed posting list. decodes the next delta varint via and adds it to a running doc ID. For phrase queries, ExactPhraseScorer calls nextPosition on each term's posting list in lockstep, advancing all of them together to find positions satisfying the phrase constraint. Scoring uses BM25, with IDF precomputed from docFreq/maxDoc.

Segment merging. Just as LSM Trees compact SSTables, Lucene merges segments. (typically TieredMergePolicy) groups segments by size tier and returns merge candidates. opens reader iterators per segment, iterates all live doc IDs (consulting a deletion bitset, ) and writes merged fields/norms/posting lists into a new segment. Posting list merging specifically  opens a MultiTermsEnum across segments and does a k way merge across sorted term sequences, the identical algorithmic shape as LSM's MergingIterator compaction (§3). Recognizing this repeated pattern (sorted immutable segments + background k way merge compaction) is one of the biggest transferable insights across this whole lesson.

Prove it: Explain, step by step, what happens when a phrase query like is evaluated against a single segment, from query rewrite through nextPosition lockstep advancement.
Query Planner and Index Selection.

The planner's job. The planner sits between parser and executor. Given a logical query, "rows in T where A=5 AND B 10", it must emit a physical plan: a tree of operators with concrete implementations chosen. The single most consequential choice for single table queries: which access method to use? In PostgreSQL: make one rel becomes set base rel pathlists becomes create index paths. In SQL Server: access path selection. In MySQL/InnoDB: feeding the cost model. Different names, isomorphic logic.

Statistics and selectivity. The planner can't know exact predicate row counts without executing the query, so it estimates via statistics. ANALYZE (Postgres) populates pg statistic by calling std typanalyze per column, sampling rows (acquire sample rows) and computing: stanullfrac (NULL fraction), stadistinct (estimated distinct count), stavalues1/stafreqs1 (most common values list + their frequencies), stabounds (a histogram for range queries). For an equality predicate, checks the MCV list: if 5 is in it, its stored frequency is the selectivity estimate; if not, the estimate is. For a range predicate, scalargtsel becomes ineq histogram selectivity binary searches the histogram bounds to estimate the fraction above 10. Combined selectivity of two independent predicates is, a simplification that breaks down under correlated columns (motivating for extended stats).

Cost estimation. Given selectivity, the planner computes estimated cost per candidate path. Sequential scan: cost seqscan sets, (seq page cost defaults 1.0, cpu tuple cost defaults 0.01). Index scan: cost index sets; run cost = + (random page cost defaults 4.0, 4x sequential cost, reflecting spinning disk seek latency; on SSDs this is often tuned down to 1.1, 2.0). Index pages fetched ≈; heap pages fetched depends on the correlation statistic (pg stats.correlation), high correlation between index order and physical heap order means clustered heap fetches, low correlation means effectively random I/O. A third option, bitmap heap scan (cost bitmap heap scan), fetches all matching TIDs into a bitmap sorted by page, then reads heap pages in page order, amortizing random I/O when selectivity is moderate (roughly 1, 10%).

Choosing a plan. make one rel assembles all candidate paths, add path prunes dominated ones (P1 dominates P2 if P1 is cheaper on every cost dimension), set cheapest picks cheapest total path/cheapest startup path. For multi predicate queries, index intersection is considered, GenerateBitmapOrPaths/create bitmap and path AND together bitmaps from two separate index scans, cheaper than a seq scan if combined selectivity is low enough. If matches an index's sort order, pathkeys contained in detects this and the index path gets a cost advantage because cost sort is zeroed out, the plan gets the sort "for free."

Index only scans. If every column the query references (SELECT/WHERE/ORDER BY) is present in the index itself, the executor never needs to touch the heap at all (check index only verifies this). Cost then drops to near pure index page cost, heap pages fetched approaches zero, modulo visibility checks. Postgres's visibility map (visibilitymap get status) marks pages where every tuple is known visible to all transactions, letting an index only scan skip heap fetches entirely for those pages.

Prove it: For a query with, walk through how the planner estimates selectivity for each predicate, computes cost for a seq scan vs. an index scan vs. a bitmap scan, and decides.
Index Concurrency: Latching, Crabbing, MVCC.

Latches vs. locks, the fundamental distinction. A latch is a short lived mutual exclusion primitive (essentially a read write mutex) held only for a single page operation (microseconds), with no deadlock detection and no rollback semantics: /RUnlatch for shared reads, WLatch/WUnlatch for exclusive writes. A lock is a transaction level construct held for the duration of a transaction (seconds to minutes), acquired through the Lock Manager (, LockRow), which maintains a lock table (hash map resource becomes waiter queue) and detects deadlocks via cycle detection in the waiter graph. Index traversal uses latches, not locks, holding a transaction lock on every node touched during a B Tree descent would be catastrophically expensive.

Latch crabbing (lock coupling). Naively W latching the root for every write would serialize all index operations. Latch crabbing is the standard algorithm for safe concurrent traversal. Core insight: a page P is safe if an operation on it won't propagate upward (no split/merge required), an insert is safe if the node isn't full; a delete is safe if the node stays above minimum occupancy. If P is safe, latches on its ancestors can be released.

Read path (shared latches): FindLeafPage in read mode R latches the root, then R latches the child, then releases the root's R latch, "crabbing" down one step at a time. By the leaf, only the leaf is latched.

Write path (optimistic): First do a full read mode descent (R latches only) to the leaf, then acquire a W latch on the leaf and check safety. If safe, proceed holding only that leaf's W latch. If unsafe (full/underflowing), fall back to pessimistic.

Write path (pessimistic): Restart, acquiring W latches from the root down. At each node check safety; if safe, release all ancestor W latches (freeing them for other threads), held latches live in a latch set, a stack/deque of pages. Concretely: releases ancestors once a node proves safe; the new node is pushed before descending further. By the leaf, only latches on potentially affected ancestors remain, preventing any other thread from modifying an ancestor that might be involved in split/merge propagation, while still releasing everything else as early as possible.

Phantom prevention. Transaction T1 reads all rows; T2 inserts a row with. If T1 repeats the same scan later in the same transaction, it may now see the new row, a phantom. Preventing this needs predicate or gap locks. InnoDB: locks the gap between two index entries, blocking any insert into that range until commit (represented internally as a lock on the index entry immediately after the gap). PostgreSQL with Serializable Snapshot Isolation instead detects phantoms at commit time via SIReadLocks and conflict graph checking (CheckForSerializationFailure), rather than proactive gap locking.

MVCC and index consistency. Most production databases use Multi Version Concurrency Control: readers never block writers and vice versa, because each transaction sees a consistent snapshot as of its start time. In PostgreSQL, every heap tuple carries xmin (creating transaction) and xmax (deleting transaction); a tuple is visible to transaction T if xmin is committed and less than T's snapshot xmax, and either xmax is invalid or not yet committed when T started. Crucially, PostgreSQL indexes do not store MVCC information, index entries aren't versioned. Instead, an index scan returns a tuple pointer, and the heap fetch calls to check visibility against the snapshot; invisible tuples are simply skipped. Dead index entries (pointing to deleted heap tuples) are cleaned up lazily by VACUUM (index bulk delete becomes btbulkdelete becomes bt leafbuf reap, walking the B Tree leaf chain removing entries for fully dead tuples). InnoDB does MVCC differently: old row versions live in an undo log (trx undo t); an update writes the new row into the clustered index and chains the old version into the undo log; a reader needing an older version calls row vers build for consistent read, which walks the undo chain (trx undo get undo rec) until it finds a version visible to its read view.

Prove it: Explain why PostgreSQL doesn't need to version index entries themselves, but InnoDB's clustered index design does need the undo log chained off the row, connect this back to how each engine stores actual row data (heap vs. clustered index).

Glossary.
Page, fixed size disk/memory block (4, 16 KB), the unit of I/O; every index node is one page.
Buffer pool manager, in memory page cache sitting between all index code and raw disk; FetchPage/UnpinPage.
Record ID (RID), uniquely identifying a row in the table heap.
LSN, Log Sequence Number; monotonic write order stamp used for crash recovery.
Dirty page, modified in the buffer pool, not yet flushed to disk.
B+ Tree, ordered index; internal nodes hold only keys/pointers, all data lives in linked leaf nodes.
Split / merge (coalesce), B Tree structural operations that propagate upward on overflow/underflow.
Latch crabbing (lock coupling), algorithm for safely descending a B Tree concurrently by releasing ancestor latches once a node is proven "safe."
MemTable, in memory sorted structure holding an LSM Tree's most recent writes.
WAL (Write Ahead Log), sequential append only durability log; written before any in memory structure is updated.
SSTable, immutable, sorted, on disk file produced by flushing a MemTable; never modified in place.
Compaction, background merge of SSTables (or Lucene segments) to bound file count and reclaim tombstoned/overwritten space.
Tombstone, a marker recording a deletion, needed because the deleted key may still physically exist in an older, unmerged file.
Bloom filter, probabilistic "definitely absent / maybe present" structure; no false negatives, tunable false positive rate.
Extendible hashing, disk based hash index that grows its directory incrementally (doubling only when needed) instead of full rehashing.
Posting list, sorted list of document IDs (+ optional positions) for one term in an inverted index.
BM25, the standard relevance scoring formula for full text search, based on term frequency, inverse document frequency, and field length normalization.
Selectivity, the estimated fraction of rows a predicate will match; the input to cost estimation.
Cost model, the planner's formulas (cost seqscan, cost index, cost bitmap heap scan) for comparing access path costs before execution.
Index only scan, a scan answered entirely from the index, never touching the table heap.
Latch, short lived physical mutex on a page; no deadlock detection.
Lock, transaction level logical mutex managed by the Lock Manager; deadlock detected.
Phantom, a row that appears in a repeated scan within the same transaction because another transaction inserted it in between.
MVCC, Multi Version Concurrency Control; readers see a consistent snapshot without blocking writers.
xmin / xmax, PostgreSQL's per tuple creating/deleting transaction IDs used for MVCC visibility checks.
Undo log, InnoDB's mechanism for chaining old row versions off the clustered index for MVCC reads.


Part 5. Debug.

Index Architecture: Debugging at Staff Level.
How to diagnose index pathologies when the symptom is "the database is slow" and the cause is buried three layers down in the buffer pool, the planner's cost model, or a compaction backlog you can't see from SQL.

Index bugs are rarely wrong answers, the index almost always returns the correct rows. They are performance bugs and availability bugs: a query that was instant yesterday now scans a table, a write path that stalls under load, a lookup whose latency doubled because a background merge fell behind. Because the mechanism is invisible from the query text, the failure looks like magic. This playbook is about refusing the magic, turning "it's slow" into a specific, located, mechanical fault in the structures described in overview.md, btree.md, and lsm.md.

How this layer fails.

The characteristic failure modes here are specific and worth naming, because each one has a different fingerprint and a different fix:
Plan flip. The planner silently stops using an index and switches to a sequential scan (or a worse index). Nothing changed in your code; the statistics changed underneath it. The symptom is a step function latency regression with no deploy to blame. This is the single most common index incident.
The index that can't be used. The index exists and is perfect, but a query shape mistake defeats it, a function wrapped around the column ( with no matching expression index), an implicit type cast, a leading wildcard LIKE, or a predicate that doesn't touch the index's leading column. The planner isn't wrong; the query is un indexable as written.
Write amplification. Every additional index taxes every insert, update, and delete. Ten indexes on a hot table means one logical write becomes eleven physical B Tree maintenance operations plus WAL for each. The symptom is degrading write throughput that no read side tuning touches.
Bloat and fragmentation. Churn heavy tables leave B+Tree leaves half empty and full of dead index entries pointing at vacuumed heap tuples (see the VACUUM path in concurrency.md). The index grows, cache efficiency drops, and scans that touch more pages get slower for no visible reason.
LSM read/space/write amplification. The three way tradeoff of lsm.md turns pathological: too many overlapping L0 SSTables means a point read checks a dozen files; compaction falling behind means write stalls; too aggressive compaction means write amplification burns your disk. Reads and writes degrade in opposite directions depending on which knob slipped.
Latch and lock contention. Under high concurrency, the crabbing protocol serializes on hot pages, the root, or a monotonically increasing key's rightmost leaf (the "right edge insert" hotspot). The symptom is throughput that flatlines as you add writers, with CPU idle and threads parked on latches.
Phantoms and visibility mismatches. An index scan returns entries pointing at heap tuples invisible to your snapshot (MVCC, per concurrency.md), or a gap lock/predicate lock interaction causes surprising blocking or serialization failures.

The triage sequence: the first 15 minutes.

Order matters because each step either localizes the fault or rules out an entire class, cheaply, before you spend expensive attention.

First, pull the plan, not the code. on the slow query (see tools.md). You are asking one question: is the planner even choosing the index? If it's doing a you expected to be an index scan, you are in a plan flip or un indexable query situation and the next steps diverge immediately. If it is using the index and still slow, you're in a cost/cache/bloat situation. This one look bisects the entire problem space in half.

Second, read estimated vs actual rows. Still in that plan output. A huge gap between the planner's estimated rows and the actual rows is the tell for stale statistics, and stale statistics cause plan flips. You look here second because if the estimates are wrong, everything downstream is reasoning from fiction and there's no point analyzing cost until you fix the planner's model. If the estimate is off by orders of magnitude, your next move is ANALYZE, then re plan, often the whole incident evaporates.

Third, check what changed. Now, and only now, correlate against time. Did a bulk load, a large delete, a partition swap, or an autovacuum off window precede the regression? Plan flips are almost always downstream of a data event, not a code event. You do this third because the plan output tells you which statistic to suspect, so you know what kind of data event to look for.

Fourth, separate cache from structure. If the index is being used and estimates are right but it's still slow, split logical from physical: check the cache hit counters  and the index's physical health (pgstatindex for bloat, or the LSM level layout). Either the working set fell out of RAM, or the index is bloated and touching too many pages. These are different fixes (more RAM / cluster friendly ordering vs REINDEX / compaction) and the counters tell you which.

The logic of the order: plan becomes estimates becomes data event becomes physical. You move from the cheapest, highest information observation (the plan) toward the more expensive structural investigations, and each step tells you whether the next one is even relevant.

Localizing the fault: cutting the search space in half.

The whole game is bisection, every probe should eliminate roughly half of what's left.
Read path vs write path. The first and biggest cut. Is the symptom on SELECT latency or on INSERT/UPDATE/DELETE throughput? They fail through entirely different machinery (the read path and write path of btree.md and lsm.md) and share almost no fixes. Ask this first and you've halved the domain.
Planner vs executor. Within a slow read: is the planner choosing wrong (plan flip, un indexable query) or choosing right but executing slow (cache miss, bloat, correlation)? EXPLAIN alone answers the first; with buffers answers the second. This cut separates "fix the statistics/query" from "fix the physical layout."
Logical vs physical I/O. Within slow execution: are the pages coming from RAM (idx blks hit) or disk (idx blks read)? A plan that touches the right number of pages but reads them all from disk is a caching problem; a plan that touches far too many pages is a structure problem. The hit/read split bisects these cleanly.
Binary search the predicate. For a multi condition query that won't use an index, strip predicates one at a time and re plan. The predicate whose removal makes the index "come back" is the un indexable one, the function wrap, the cast, the leading wildcard. You've localized the exact clause without reading a line of application code.
Bisect by data volume. For "it got slow as we grew," find the threshold. Plan the query against a small slice and the full table. If the plan is identical but slower, it's a scaling of a good plan problem (working set vs RAM). If the plan changes at some size, you've found the exact row count where the cost model crosses over, usually the point where a bulk load left statistics stale.
LSM: bisect by level. For a slow LSM read, the per level file layout tells you where the key lives. If reads are checking many L0 files, the fault is compaction lag at the top; if they're descending cleanly to one file per level, the structure is healthy and the problem is elsewhere.

The hard bugs.

The overnight plan flip (the statistics heisenbug). The query was fast for months, then at 2am it started seq scanning. Nothing deployed. The killer is that by the time you look, the trigger, a nightly bulk load that skewed n distinct, or an autovacuum that didn't run, may have been papered over by a later ANALYZE, so you can't reproduce it. A staff engineer corners it by capturing the plan at the moment of slowness (auto explain logging, set up in advance per tools.md) rather than re running by hand later against different statistics. With the logged plan you see the estimate that was wrong, and you trace it to the data event that produced it. The fix is rarely the index; it's making statistics refresh reliably after the data event.

The parameter sensitive plan. The same query text is fast for one parameter value and catastrophic for another, because one value hits a common value in the MCV list (planner expects many rows, picks a scan) and the other hits a rare value (expects few, picks the index), and a cached/prepared plan locks in the wrong choice for the value it's now getting. This is a genuine heisenbug: it disappears when you EXPLAIN by hand with a "normal" value. You corner it by testing with the actual pathological parameter from the logs, and by recognizing the fingerprint, bimodal latency correlated with input value. Fixes involve plan cache mode changes or restructuring so the planner re plans per value.

The right edge insert hotspot (the contention bug). A table keyed on a monotonically increasing value (timestamp, serial ID) sends every insert to the same rightmost leaf page. Under concurrency the crabbing protocol of concurrency.md serializes every writer on that one page's latch. It looks like a mystery throughput ceiling: CPU idle, disk idle, threads parked. You corner it by looking at where the latch waits concentrate (engine status dump), they'll cluster on one page. The fix is to break the monotonicity (hash partition the key space, or use a non sequential key), spreading inserts across many leaves.

The invisible bloat slowdown. A high churn table's index quietly fragments, leaves half full of dead entries pointing at vacuumed tuples. Every scan touches more pages than the live row count justifies, so latency creeps up with no plan change and no obvious cause. It's insidious because the plan looks identical to the fast version; only the page counts grew. You corner it with pgstatindex (leaf density / dead tuple ratio) and confirm with the buffers count in, same plan, far more buffers than rows. The fix is and healthier vacuum settings.

The compaction lag write stall (the prod only bug). On an LSM store, everything is fine in staging and fine at low load, but under production write pressure the p99 write latency periodically spikes to seconds. Flushes are outrunning compaction; L0 files pile up; the engine throttles or stalls writers to let compaction catch up (the mechanism in lsm.md). It's prod only because it needs sustained real write volume to trigger. You corner it by plotting L0 file count and compaction debt over time from the RocksDB LOG, the write latency spikes line up exactly with L0 touching its stall threshold. The fix is compaction thread and trigger tuning, never a query or index change.

False trails.

These symptoms reliably send people at the wrong cause, recognizing them saves hours:
"Add an index." The reflexive fix that's often wrong. If the planner is mis estimating rows, a new index just gives it another option to mis cost. If the query is un indexable as written (function wrap, cast, leading wildcard), a plain index on the column cannot help. Always confirm the planner would use a new index before building it, the estimate gap, not the missing index, is usually the real bug.
Blaming the index for a heap problem. A slow "index scan" is frequently slow because of the heap fetches it triggers, not the index traversal. Low correlation between index order and heap order means every leaf pointer is a random heap page (see query planner.md). People tune the index; the real lever is heap clustering or a covering/index only scan.
The warm cache benchmark. A change "fixes" the slow query in testing because the second run served everything from RAM. It'll be just as slow in production on a cold cache. Any index benchmark that doesn't control for cache residency is measuring the cache, not the index.
Correlation with a deploy. The regression started around a deploy, so the deploy gets blamed, but the real trigger was a coincidental bulk load or an autovacuum window that shifted statistics. Timing correlation is not causation here; check the data events, not just the code events.
"The database is slow" = needs a bigger box. Vertical scaling papers over a bloated index or a stale statistics plan flip for a while, then the problem returns at the new scale. Rule out the cheap structural fixes before signing off on hardware.
Locks when it's latches (or vice versa). People see "blocking" and reach for transaction lock tools when the contention is actually short term latch serialization on a hot page, a physical, not logical, problem (the distinction is drawn sharply in concurrency.md). The two look similar in symptom and have completely different fixes.

When to stop debugging.

The staff move is knowing that root causing and stabilizing are different jobs, and production stability comes first. You stop root causing and mitigate when the bleeding is ongoing and the mitigation is cheap and reversible:
A plan flip is actively burning production. Do not spend an hour understanding why the statistics drifted while every query seq scans. Mitigate first: run ANALYZE on the affected table to refresh statistics (often an instant fix), or if that doesn't take, use the engine's plan stabilization mechanism to pin the known good plan. Then root cause the drift at leisure.
A new index or migration made things worse. Roll back. / drop the change and restore the previous behavior before you investigate. A reversible change that regressed production is a rollback, not a debugging session.
An LSM write stall is throttling users. Relieve the immediate pressure (throttle the write source, or adjust compaction concurrency to drain the backlog) before you dig into why compaction fell behind. Availability now beats understanding now.

Preserve evidence while you stabilize. This is what separates a staff engineer from someone who just makes the pager stop. Before you run the fixing ANALYZE or the REINDEX, capture the state that will otherwise be destroyed: save the bad plan (EXPLAIN output), snapshot the current pg stats for the affected columns, record the index bloat numbers, grab the relevant slice of the storage engine LOG. The fix erases the crime scene, the stale statistics get overwritten, the bloat gets compacted away. If you mitigate without capturing, you've traded a recurring incident for a one time reprieve, because you'll have no way to build the prevention. Capture, then stabilize, then root cause from the captured evidence.

See also.
tools.md, the instruments that power every step of this playbook
overview.md, the domain's concepts and vocabulary (this guide has no concepts.md; overview.md is its terminology anchor)
btree.md, the read/write/split machinery behind bloat, hotspots, and contention
lsm.md, the compaction and amplification behavior behind LSM write stalls
concurrency.md, latches vs locks, crabbing, and MVCC visibility./database internals/ index.md, the storage engine layer these failures live inside./caching/ index.md, the buffer pool and working set behavior behind cold cache regressions


Part 6. Tools.

Index Architecture: Tools.
The staff engineer's instrument panel for reasoning about what an index is actually doing on disk, which structure got chosen, how many pages it touched, how bloated it is, and why the planner ignored the index you built.

You cannot fix what you cannot see. The single hardest thing about index work is that the interesting behavior, page fetches, splits, compaction, Bloom filter rejection, happens two or three layers below the SQL you typed, inside the buffer pool and the storage engine (see overview.md for where those layers sit). The instruments below are how you make that invisible machinery legible. A staff engineer does not "look at the query and think hard." They pull the plan, read the counters, and let the numbers tell them which of the two families, ordered or hash, the engine actually used and what it cost.

The toolbox at a glance.

Core tools, deeply.

EXPLAIN and EXPLAIN ANALYZE, the plan is the ground truth.

What it is. EXPLAIN prints the physical plan the optimizer chose without running it; runs the query and annotates each node with actual row counts and timings. In PostgreSQL, adding the BUFFERS option layers in the number of shared/local buffer pages hit, read, and dirtied per node. MySQL exposes the same idea through EXPLAIN and, on recent versions, and.

How a staff engineer actually uses it. The tutorial reads the top line cost. You do not. You read three things in order. First, the node type, or the dreaded, because that tells you which family the planner reached for and whether it decided to touch the heap at all (the distinction that query planner.md is built around). Second, the estimated vs actual row gap: if the planner expected 12 rows and got 1.2 million, this is not an index problem, it is a statistics problem, and no index you add will rescue a planner estimating blind. Third, with BUFFERS, the shared read count, the number of pages fetched from disk. A "fast looking" index scan that reads 40,000 buffers is telling you the index is uncorrelated with heap order and every leaf pointer became a random heap page fetch.

One power move. Run and compare actual rows at the index node against actual rows at the node above it. A large drop means the index returned far more candidate rows than survived the filter, your index leads on the wrong column, and you are paying to fetch then discard. That single ratio tells you to reorder a composite index long before you touch DDL.

Its blind spot. EXPLAIN without ANALYZE is the planner's opinion, not reality, it will confidently show an index scan whose cost estimate rests on stale statistics. And even ANALYZE measures this execution: it cannot tell you the plan flips under a different bound parameter (parameter sensitive plans), or that the numbers came entirely from a warm cache and will collapse on a cold one.

Index usage & selectivity counters.

What it is. Cumulative per index counters the engine maintains for free. In PostgreSQL, pg stat user indexes gives you idx scan (how many times the index was chosen), idx tup read (leaf entries returned), and idx tup fetch (heap rows fetched through it). MySQL surfaces equivalents through performance schema and the sys schema (unused index and redundant index helper views).

How a staff engineer actually uses it. You treat on a long lived database as a firing offense: that index is pure write amplification and bloat, updated on every insert and never read. But the subtler read is idx tup read vs idx tup fetch, a large gap means the index is selective at the leaf but the heap fetches are being wasted (rows filtered after fetch, or an index that should be covering but isn't). You use these counters to build a real index audit: rank by scans per write, kill the freeloaders, and promote near covering indexes to index only scans by adding the one missing column.

One power move. Snapshot idx scan for every index, wait a full business cycle (a week that includes the month end report job), snapshot again, and diff. Indexes with zero delta across a complete workload cycle are safe to drop; the point in time zero you'd get from one glance is a trap because the quarterly job hasn't run yet.

Its blind spot. These counters cannot tell you why an index is unused, whether it's genuinely redundant, or whether the planner is avoiding it because of bad statistics or a type mismatch that defeats it. Zero scans is a question, not a verdict.

Cache hit and buffer instrumentation.

What it is. The counters that separate "logical" page access from "physical" disk I/O. pg statio user indexes splits index block access into idx blks hit (served from the buffer pool) and idx blks read (fetched from disk). The pg buffercache extension lets you see, page by page, what is actually resident in the buffer pool right now.

How a staff engineer actually uses it. When a plan looks perfect but latency is bad, this is where you go. A B+Tree over a billion rows is only 4, 5 levels deep (see btree.md), so the upper levels should live permanently in RAM, if idx blks read is climbing on a hot index, your working set no longer fits the buffer pool and you are paying disk latency on tree descents that should be free. You correlate this against effective cache size: if the planner thinks there is more cache than there is, it under costs random I/O and over picks index scans that thrash.

One power move. Use pg buffercache to check what fraction of a specific index's pages are resident before drawing conclusions from a benchmark. A "fast" index test that ran entirely warm is lying to you about production, where the first query of the morning hits cold storage.

Its blind spot. The buffer pool hit ratio says nothing about the OS page cache underneath it, a PostgreSQL "disk read" may still be a RAM hit at the kernel layer, so idx blks read overstates true physical I/O. For device level truth you drop to OS tools.

Planner statistics inspection.

What it is. The catalog the optimizer reads to estimate selectivity: in PostgreSQL, the pg stats view exposes null frac, n distinct, most common vals/most common freqs (the MCV list), histogram bounds, and, critically for index choice, correlation, the measure of how closely physical heap order matches the indexed column's order.

How a staff engineer actually uses it. This is the first place you look when the planner refuses a "correct" index. The mechanics live in query planner.md: a low correlation value makes the planner expect random heap I/O and inflate the index scan cost until a seq scan wins. A wrong n distinct (common on skewed or freshly bulk loaded tables) makes it mis estimate how many rows a predicate returns. You read these fields and ask: does the planner believe the truth? If not, the fix is ANALYZE to refresh, or extended statistics  when two columns are correlated and the planner's independence assumption  is wildly wrong.

One power move. When a two column predicate estimates absurdly low, check whether the columns are correlated (e.g. city and zip). The planner multiplies their selectivities assuming independence; correlated columns break that, and multi column extended statistics is the targeted fix, far better than the blunt instrument of forcing a plan.

Its blind spot. Statistics are a sample, refreshed only by ANALYZE/autovacuum. Right after a bulk load, a partition swap, or a big delete they can be arbitrarily stale, and nothing in the plan warns you, the planner presents a confident cost built on a snapshot of a table that no longer exists.

Physical structure inspectors.

What it is. Tools that crack open the index file itself. PostgreSQL's pageinspect extension reads raw B Tree pages (page level stats, per item tuples, page headers); pgstattuple/pgstatindex report bloat and leaf density. For LSM stores, RocksDB/LevelDB ship sst dump and ldb to inspect SSTable contents, key ranges, and per level layout. For inverted indexes, Lucene's Luke inspects segments, terms, and posting lists (the machinery in inverted index.md).

How a staff engineer actually uses it. You reach here for a named suspect, not a fishing trip. When an index that should be tiny is huge, pgstatindex tells you the leaf density, a B+Tree that is 40% dead space after a churn heavy workload needs a REINDEX, not a new index. When an LSM read is slow, sst dump and the per level file counts tell you whether one key range is spread across dozens of overlapping L0 files (a read amplification problem, per lsm.md) that compaction has not caught up on.

One power move. Before blaming query logic for slow point lookups on an LSM store, check the Bloom filter effectiveness counters (RocksDB exposes filter useful vs filter checked metrics). A filter that is rarely rejecting means your point lookups are paying full data block reads per SSTable, the fix is bits per key tuning, not query rewriting.

Its blind spot. These tools show a static snapshot of structure. They cannot show the dynamic behavior, the split storm, the latch wait, the compaction that ran at 3am, that produced that structure. For that you need the engine's time series logs.

Storage engine logs and live counters.

What it is. The engine's own running commentary. RocksDB writes a LOG file with periodic compaction stats tables (files per level, read/write GB, seconds in compaction) and exposes a statistics object queryable via properties. InnoDB's dumps buffer pool state, row operation rates, and latch/semaphore waits; pg locks shows lock contention and, joined with activity views, who is waiting on whom.

How a staff engineer actually uses it. This is the instrument for write path and concurrency pathologies that no single query plan reveals. An LSM write stall shows up as growing compaction debt in the RocksDB LOG long before it shows up as user visible latency. Latch contention on the B+Tree root (the crabbing machinery in concurrency.md) shows up as semaphore waits in the InnoDB status dump. You read these as rates and trends, not snapshots.

One power move. When write latency is spiky rather than steadily bad, plot Level 0 file count over time from the RocksDB LOG. Sawtooth spikes that touch the write stall threshold explain the p99 tail exactly, the flushes are outrunning compaction, and the fix is compaction thread or trigger tuning, never index redesign.

Its blind spot. These logs are engine internal and coarse. They tell you the storage layer is unhappy but rarely which query or tenant caused it, you join them back to the slow query log to attribute the load.

Choosing under pressure.

"A specific query is slow." first, every time. Read node type, then estimated vs actual rows, then buffers read. This one command resolves the majority of index incidents before you touch anything else.

"The planner won't use the index I built." Skip the plan forcing reflex. Go straight to pg stats for that column, check n distinct and correlation, then run ANALYZE and re plan. Nine times in ten the statistics are stale or the column is uncorrelated with heap order, and the "fix" of forcing the plan just hides a broken cost model.

"Everything is slow, not one query." This is a systemic resource problem, not a plan problem. Go to cache hit stats (, buffer pool residency) and the engine status dump. You are looking for a working set that outgrew RAM, a compaction backlog, or latch contention, none of which live in an individual EXPLAIN.

"Writes are slow or spiky." Ignore the read path entirely. On a B Tree engine, look for split/latch contention in the engine status; on an LSM engine, look at compaction debt and L0 file counts in the LOG. The write path (see btree.md and lsm.md) fails differently from the read path and its instruments live in different places.

Setup that pays rent.

The staff move is that the incident is not the time to start instrumenting. You wire these up before you need them, so that when the page fires you are reading data instead of installing extensions on a hot production box.
Turn on slow query capture with plans. Enable the slow query log (and in PostgreSQL, auto explain to log the actual plan of slow statements, plus logging of queries that used no index). This is the difference between "we noticed the seq scan when a customer complained" and "the seq scan logged itself the first time it ran." You want the plan captured at the moment of slowness, not reconstructed later against different statistics.
Install the inspection extensions on day one. pageinspect, pgstattuple, pg buffercache, pg stat statements, get them into the base image now. During an incident you do not want to be asking whether you can on the primary under load.
Keep autovacuum and statistics healthy and monitored. Most "the planner went insane overnight" incidents are stale statistics after a bulk change. Alert on autovacuum falling behind and on tables with a high dead tuple ratio, so the planner is always reasoning about a table that resembles reality.
Baseline the index audit counters. Periodically snapshot pg stat user indexes (or the MySQL equivalents) into a history table. Without a baseline you cannot tell a genuinely unused index from one whose quarterly workload has not run yet, and you cannot prove a regression when scan counts shift after a deploy.
Instrument the storage engine's time series. Ship the RocksDB LOG compaction stats or InnoDB status counters into your metrics system so L0 file count, compaction debt, and buffer pool hit ratio are graphed continuously. Write path pathologies are trend problems; a single snapshot during the incident tells you almost nothing.

See also.
debug.md, the staff level debugging playbook for this domain; the instruments here feed the triage sequence there
overview.md, the domain's concepts and vocabulary (this guide has no concepts.md; overview.md is its terminology anchor)
query planner.md, how selectivity, cost, and statistics drive the access path choice you read off EXPLAIN./database internals/ index.md, the broader storage engine context these indexes live inside./query optimization/ index.md, turning plan reading into query rewrites./data structures algorithms/ index.md, the trees, hashes, and skip lists underneath all of it


Part 7. Dictionary.

Database Indexes, Dictionary.

Every term a reader meets in this guide, defined plainly, grouped by the lesson that introduces it and alphabetical within each group. If a definition feels thin, the lesson linked at the end of each heading has the full call chain version.

Foundations: the layer and its vocabulary.

Introduced in overview.md.
access path, the specific method the executor uses to retrieve rows for a table in a query (e.g. a sequential scan or an index scan). The planner picks one per table and encodes the choice into the plan tree.
branching factor, the number of children a tree node can have. A B+ Tree pushes this into the hundreds by packing many keys per page, which is what keeps the tree only a few levels deep.
buffer pool manager, the in memory page cache that sits between all index code and raw disk. Index code never reads disk directly; it calls to get a page and to release it.
dirty page, a page in the buffer pool that has been modified in memory but not yet flushed to disk.
hash index, an index that maps a key to a bucket through a hash function. It supports only equality lookups, but does so in roughly O(1) instead of O(log N).
LSN (Log Sequence Number), a monotonically increasing integer stamped on every write ahead log record. Pages track the LSN of the last write that touched them, which is what crash recovery uses to know what has and hasn't been applied.
ordered index, an index that keeps keys sorted, so it can serve range scans, ORDER BY acceleration, and prefix searches in addition to equality lookups. B+ Trees and LSM Trees are both ordered indexes.
page, a fixed size block of bytes (typically 4 KB or 16 KB) and the unit of I/O. Every index node is stored as one page.
page ID, a logical identifier for a page within a file or tablespace, used to look the page up through the buffer pool.
pin and unpin, the buffer pool's protocol for tracking who is using a page in memory. FetchPage returns a pinned page so it can't be evicted while in use; the caller calls UnpinPage when done, and only unpinned pages are eligible for eviction.
plan tree, the tree of physical plan nodes (like IndexScanPlanNode or SeqScanPlanNode) that the query planner emits and the executor walks to run a query.
record ID (RID), a pair that uniquely identifies a row's physical location in the table heap. This is what an index leaf actually stores as its value.
slot, a position within a page's header that records the offset and length of one record stored in that page.
table heap, the on disk storage structure holding the actual rows of a table. An index scan returns RIDs; resolving a RID into a full row means fetching it from the table heap via something like.

B+ Trees: splits, merges, and recovery.

Introduced in btree.md.
ARIES recovery, the crash recovery scheme built on write ahead logging, where a REDO pass restores all committed changes and an UNDO pass rolls back uncommitted ones using the log's before images.
B+ Tree, the ordered index nearly every real database uses. Internal nodes hold only keys and child pointers; all data values live in the leaf nodes, and the leaves are chained together for fast range scans.
coalesce, the merge operation used when an underflowing node's sibling is itself already at minimum occupancy: all entries move into the sibling, the emptied page is freed, and the separator key is removed from the parent (which can itself underflow and recurse).
internal node, a B+ Tree node that stores N keys and N+1 child page IDs but no data values, used purely to route a search down to the right child.
leaf chain, the doubly linked list connecting a B+ Tree's leaf nodes via prev page id/next page id, which lets a range scan walk sideways through leaves without climbing back up the tree.
leaf node, a B+ Tree node that stores the actual key value pairs (the value being a Record ID), plus pointers to the previous and next leaf in the chain.
minimum occupancy, the lowest number of keys a node is allowed to hold (typically ) before it's considered underflowing and must be redistributed or coalesced.
node split, what happens when an insert lands in a full node: the node's upper half moves into a new sibling node, and the split key gets inserted into the parent, potentially cascading the split upward to the root.
REDO and UNDO passes, the two passes of ARIES recovery after a crash. REDO replays log records in LSN order to restore committed changes; UNDO uses before images to roll back changes from transactions that never committed.
redistribute, the operation used when an underflowing node's sibling has more than the minimum number of keys: one key shifts across to the underflowing node, and the parent's separator key is updated to match.
split key, the key promoted into the parent node when a child splits; it's the first key of the newly created sibling, and it becomes the separator between old and new children.
underflow, the state of a node whose key count has dropped below minimum occupancy after a deletion, which triggers either a redistribute or a coalesce.
write ahead log (WAL), the append only log that records a change before the corresponding page modification is allowed to reach disk, guaranteeing recovery always has enough information to redo or undo it.

LSM Trees: append, flush, compact.

Introduced in lsm.md.
Bloom filter, a probabilistic structure attached to each SSTable that answers "is this key definitely absent?" It has no false negatives but a tunable false positive rate, which lets reads skip a disk fetch whenever the filter reports absence.
compaction, the background process that merges SSTable files together, discarding obsolete and tombstoned entries, to keep the number of files (and therefore read amplification) bounded.
data block, the section of an SSTable holding sorted key value pairs, written with prefix compression and periodic restart points.
double hashing, the technique a Bloom filter uses to derive its k bit positions from a single base hash, instead of computing k independent hashes.
false positive rate, the probability that a Bloom filter reports a key as "maybe present" when it's actually absent. It is never a false negative, an "absent" answer from the filter is always correct.
filter block, the section of an SSTable holding its Bloom filter(s), checked before the data block is read so absent keys never cost a disk fetch.
footer, the fixed size section at the end of an SSTable file that stores the offsets of the index block and filter block, plus a magic number for validation.
index block, the section of an SSTable with one entry per data block (its largest key plus a block offset/size), letting a read binary search to the right data block.
k way merge, the algorithm compaction uses to merge multiple sorted SSTable files into one: a priority queue over one iterator per input file always yields the globally smallest next key.
MemTable, the in memory sorted structure (typically a skip list) holding an LSM Tree's most recent writes before they're flushed to disk as an SSTable.
MergingIterator, the iterator compaction constructs to perform the k way merge, wrapping one iterator per input SSTable file.
prefix compression, the technique used within an SSTable data block where each key stores only the length of its shared prefix with the previous key plus the differing suffix, instead of the full key.
read amplification, the extra disk I/O a read pays because a key's value might exist in any of several sorted files, forcing multiple files to be checked instead of one.
restart point, a periodically inserted full key within a prefix compressed data block, allowing binary search inside the block even though most keys are stored as deltas.
sequence number, a number stamped on every write that lets the read path stay snapshot consistent by ignoring writes with a higher sequence number than the read's snapshot.
SSTable (Sorted String Table), an immutable, sorted file on disk produced by flushing a MemTable. SSTables are never modified in place, only created and later removed by compaction.
tombstone, a marker written for a deleted key instead of physically removing it, because the key may still exist in an older SSTable that hasn't been compacted away yet.
write amplification, the extra disk I/O caused by rewriting data multiple times as it moves through compaction levels, the cost an LSM Tree trades against its cheap sequential writes.

Hash Indexes: probing and directories.

Introduced in hash indexes.md.
bucket page, a small, disk resident page in extendible hashing that holds a handful of key value entries and is scanned sequentially rather than searched, since it's small enough that a scan is cheap.
directory, the in memory array of pointers to bucket pages in extendible hashing, small enough to stay resident and used to route a hashed key to its bucket.
extendible hashing, a disk based hashing scheme that grows incrementally by doubling a directory of bucket pointers rather than rehashing the whole table, avoiding the cost of rewriting every page.
global depth, the number of low order hash bits the directory currently uses to route keys to buckets; doubling the directory increments it.
header page, the specially pinned, conservatively flushed page holding the global depth and the directory itself, since losing it would strand every bucket.
linear probing, an in memory hashing scheme where a full slot causes the search to move forward through the array until it finds a match, an empty slot, or wraps all the way around.
load factor, the ratio of occupied slots to total slots in a hash table; above roughly 0.7 it causes probe chains to lengthen severely and triggers a resize.
local depth, the number of hash bits a specific bucket in extendible hashing actually depends on; comparing it to the global depth determines whether a bucket split needs the directory doubled or just repointed.
rehash and resize, the operation that grows a linear probing hash table: allocate an array of double the size and reinsert every live entry, an O(N) operation amortized across all the inserts that led up to it.

Inverted Indexes: terms to documents.

Introduced in inverted index.md.
analysis chain, the pipeline text passes through before becoming indexed terms: character filters, then a tokenizer, then a sequence of token filters.
BM25, the standard relevance scoring formula for full text search, combining term frequency (with saturation), inverse document frequency, and a field length normalization term.
delta encoding, storing the difference from the previous value instead of the raw value; used for both document IDs and positions in a posting list, since consecutive IDs tend to be close together.
Frame Of Reference encoding, a compression scheme that packs a block of 128 delta encoded integers into the minimum number of bits needed to represent the block's largest value.
IDF (inverse document frequency), a BM25 input computed from how many documents in the collection contain a term versus the total document count; rarer terms score higher.
inverted index, an index structure that maps terms to the documents (and optionally positions) they appear in, the inverse of the usual key to row mapping.
payload, arbitrary bytes attached to a position in a posting list, available for application specific use beyond frequency or offset data.
position list, the list of positions within a document where a term occurs, stored alongside a posting so that phrase queries can check whether terms appear adjacent to each other.
posting list, the sorted list of postings (at minimum a document ID, optionally term frequency, positions, and a payload) stored for one term.
segment, an immutable set of files produced when an in memory indexing buffer is flushed, analogous to an SSTable: a terms dictionary, posting lists, and related files.
segment merging, the background process that merges multiple segments into one, the same k way merge shape as LSM compaction but applied to sorted terms instead of sorted keys.
stemming, a token filter step that reduces a word to its stem form (e.g. "running" to "run") via algorithmic suffix stripping, so searches match related word forms.
stopword, a common word (like "the" or "and") dropped from the token stream by a token filter because it carries little search value.
term, a single indexed word or token produced by the analysis chain; the key an inverted index maps from.
term frequency, the number of times a term appears in a given document, one of the optional fields a posting can carry and a direct input to BM25 scoring.
terms dictionary, the B Tree like structure built over all sorted terms in a segment, mapping each term to its posting list's location on disk.
token filter, a transformation applied to each token after tokenization, run in sequence (e.g. lowercasing, stopword removal, stemming).
tokenizer, the component that splits normalized text into raw tokens, with different implementations splitting on different rules (whitespace, Unicode word boundaries, n gram prefixes).
varint, a variable length integer encoding used to store delta values compactly, so small deltas take fewer bytes than large ones.

Query Planner: statistics, cost, and choice.

Introduced in query planner.md.
bitmap heap scan, a third access path option between sequential and index scan: matching row locations are collected into a bitmap sorted by page, then heap pages are read in page order, amortizing random I/O when selectivity is moderate.
correlation statistic, a per column statistic measuring how closely the index's key order matches the table's physical row order; high correlation means clustered heap fetches, low correlation means effectively random I/O.
cpu tuple cost, the planner's cost constant for processing one row in memory, used in the sequential scan cost formula.
distinct count, a sampled statistic estimating how many distinct values a column has, used as an input to selectivity estimation when a value isn't in the most common values list.
histogram, a sampled statistic recording bucket boundaries over a column's value distribution, used to estimate the selectivity of range predicates via binary search over the bounds.
index intersection, a plan shape where the planner ANDs together the row sets from two separate index scans, used for multi predicate queries when that's cheaper than a sequential scan.
index scan cost, the estimated cost of an index based access path: tree height at startup, plus index pages and heap pages fetched, each priced at random page cost.
index only scan, an access path that never touches the table heap because every column the query needs is already present in the index itself, subject to a visibility check.
most common values (MCV), a sampled list of a column's most frequent values along with their frequencies, used directly as the selectivity estimate for an equality predicate that matches one of them.
null fraction, a sampled statistic recording what fraction of a column's values are NULL.
path dominance and pruning, the rule the planner uses to discard candidate access paths: if one path is cheaper on every cost dimension than another, the dominated path is dropped before the cheapest remaining paths are chosen.
pathkeys, the representation the planner uses to track a path's output ordering, used to detect when an index scan's natural order already matches an ORDER BY clause so the sort can be skipped.
random page cost, the planner's cost constant for a random (non sequential) page fetch, defaulting to a value several times higher than a sequential fetch to reflect disk seek latency.
selectivity, the estimated fraction of a table's rows a predicate will match, the central input to every cost estimate the planner makes.
seq page cost, the planner's cost constant for reading one page sequentially, the baseline unit other costs are expressed relative to.
sequential scan cost, the estimated cost of a full table scan: page count times seq page cost plus row count times cpu tuple cost.
visibility map, a structure marking which table pages contain only rows visible to all transactions, letting an index only scan skip the heap visibility check (and the heap fetch) for those pages.

Concurrency: latches, locks, and versions.

Introduced in concurrency.md.
gap lock, a lock taken over the span between two index entries, used to prevent another transaction from inserting a new row into that range and causing a phantom.
latch, a short lived, physical read write mutex on a page, held only for the duration of one operation, with no deadlock detection and no rollback semantics.
latch crabbing, the standard algorithm for safe concurrent B Tree traversal: latch a child, then release the parent's latch once the child is held, descending one step at a time.
latch set, the collection (a stack or deque) of currently held page latches during a pessimistic descent, drained from the top once a safe node is reached.
lock, a transaction level, logical construct held for the duration of a transaction, acquired through the lock manager and subject to deadlock detection.
lock manager, the component that grants transaction locks, maintaining a lock table keyed by resource and detecting deadlocks via cycle detection over the waiter graph.
MVCC (Multi Version Concurrency Control), a concurrency scheme where readers never block writers and vice versa because each transaction sees a consistent snapshot of the database as of its start time.
optimistic descent, a write path strategy that first performs a read latch only descent to the leaf, then takes a write latch only on the leaf and checks safety, falling back to a pessimistic descent if the leaf turns out unsafe.
pessimistic descent, a write path strategy that takes write latches from the root downward, releasing the whole held ancestor set the moment it reaches a node proven safe.
phantom, a row that appears in a repeated scan within the same transaction because another transaction inserted a matching row in between the two scans.
predicate lock, a lock over a condition (rather than a specific row) intended to prevent phantoms by blocking any insert that would match the condition.
read view, the set of transactions a reader treats as already committed when walking an undo chain, used to find the version of a row visible to that reader.
safe node, a node where an operation is guaranteed not to propagate upward, not full, for an insert; above minimum occupancy, for a delete, which is the condition that lets ancestor latches be released early.
serializable snapshot isolation, a concurrency scheme that detects phantoms at commit time via conflict graph checking over read locks, instead of taking gap locks proactively during the transaction.
snapshot, the consistent view of the database, as of a transaction's start time, that MVCC guarantees a reader sees regardless of concurrent writes.
undo log, a structure chaining old row versions off the current row, walked backward by a reader that needs a version older than its snapshot.
vacuum, the background process that lazily removes dead index entries (pointing to deleted heap tuples) by walking the leaf chain, since deletes don't clean up the index synchronously.
xmin and xmax, the creating and deleting transaction IDs stamped on a row version, used to decide whether that version is visible to a given transaction's snapshot.

Where to go next.
concepts.md, the route up: why the lessons are in this order.
rubric.md, what each level can actually do, and how to tell you are stuck between two.
high level lesson.md, the long form pass over the whole subject.
tools.md and debug.md, the practical side.


Part 8. Btree.

B Tree and B+ Tree Internals.

Why B Trees, Not Binary Trees.

A binary search tree has a branching factor of 2, each node holds one key and has two children. On a 4 KB page, a binary node wastes most of the page. A B Tree instead packs hundreds of keys into a single node (a single page), making the tree much shallower. A balanced B Tree over a billion rows might be only 4, 5 levels deep, meaning any point lookup touches at most 4, 5 pages. That is the foundational insight: wide, shallow trees minimize disk I/O.

A B+ Tree (what nearly all databases actually implement) refines the original B Tree in one important way: internal nodes store only keys and child pointers, no data values. All data lives in the leaf nodes, and leaf nodes are linked in a doubly linked list. This means range scans are trivially efficient: find the first key, then follow next leaf pointers without ever going back up the tree.

Node Anatomy.

Every node is stored as a page. The page header contains the node type (internal or leaf), the number of keys currently stored (size), the maximum capacity (max size), a pointer to the parent page, and, for leaves, pointers to the previous and next leaf pages.

An internal node stores N keys and N+1 child page IDs. The invariant is: all keys in the subtree rooted at child i are ≥ key i and key i+1.

A leaf node stores up to max size key value pairs, where the value is a Record ID (page id, slot number) pointing to the actual row in the table heap. The leaf also stores prev page id and next page id for the doubly linked chain.

The Read Path: Point Lookup.

A point lookup follows this sequence of function calls:

is the public entry point. It calls which starts at the root page. It fetches the root via and casts the raw bytes to. It then calls which performs a binary search over the node's keys to find the correct child page ID. The page is unpinned (UnpinPage), and the process repeats with the child page until returns true.

At the leaf, does a binary search over the leaf's keys. If found, it writes the corresponding RID into value and returns true. Back in GetValue, the caller uses that RID to fetch the actual tuple from the table heap.

The key property: every page is fetched, read, and immediately unpinned. No pages are held across the tree traversal during reads.

The Write Path: Insertion.

Insertion is more complex because it may trigger splits.

first calls to reach the correct leaf. Unlike the read path, this traversal uses latch crabbing (covered in concurrency.md) to safely hold latches across multiple pages.

Once at the leaf, is called, which shifts keys to maintain sorted order and increments the size counter. If the new size is less than max size, the operation is done, unpin the page with, write to WAL via, done.

If the leaf is full (size == max size), is invoked:
A new leaf page is allocated via and cast to.
copies the upper half of the keys from the full leaf into the new leaf. It also sets and, maintaining the doubly linked chain.
The first key of the new leaf (the split key) must now be inserted into the parent internal node. This is done via.

InsertIntoParent fetches the parent page. If the parent has room, does the insert in place. If the parent is also full, Split is called recursively on the parent, propagating upward. If the root splits, allocates a fresh root page, inserts the two children, and updates root page id in the index header page.

A full insert therefore calls: FindLeafPage becomes becomes (if split) becomes InsertIntoParent becomes (if parent split) becomes (if root split) CreateNewRoot.

The Write Path: Deletion.

Deletion is the mirror image of insertion and introduces merging and redistribution.

calls and then which shifts keys left and decrements size. If the resulting size is still at or above the minimum occupancy (max size / 2), the operation is complete.

If the leaf is now underflowing, is called:
The sibling is located by asking the parent for the adjacent child pointer via and checking left and right neighbors.
Redistribute is preferred if the sibling has more than the minimum number of keys. or shifts one key across, and the corresponding separator key in the parent is updated via.
Coalesce (merge) is used if the sibling is at minimum occupancy. copies all keys from the underflowing page into the sibling. The now empty page is freed via. The separator key in the parent must be deleted via, which may itself trigger underflow, causing CoalesceOrRedistribute to be called recursively on the parent, all the way up to the root.

On Disk Persistence.

Every modification to a page is preceded by writing a WAL record via. The log record captures the before image and after image of the page change. This enables ARIES style recovery: on crash, the REDO pass replays log records in LSN order to restore all committed changes, and the UNDO pass rolls back uncommitted transactions using the before images.

Pages are not flushed to disk immediately on modification. The buffer pool's or FlushAllPages methods are what actually call. The WAL's force before steal and no force rules govern the ordering between log flushes and page flushes.


Part 9. Concurrency.

Index Concurrency.

Indexes must remain consistent when multiple threads read and write simultaneously. This requires two distinct mechanisms: latches (short term physical locks protecting in memory page access) and transaction locks (logical locks protecting the semantic consistency of the index across transactions).

Latches vs Locks.

A latch is a mutual exclusion primitive, essentially a read write mutex, held only for the duration of a single operation on a page (a few microseconds). It has no deadlock detection and no rollback semantics. In code: / for shared reads, / for exclusive writes.

A lock is a transaction level construct held for the duration of a transaction (possibly seconds or minutes). Lock acquisition goes through the Lock Manager via and. The lock manager maintains a lock table (a hash map from resource to waiter queue) and detects deadlocks via cycle detection in the waiter graph.

Index traversal uses latches, not locks, because holding a lock on every node traversed during a B Tree descent would be catastrophically expensive.

Latch Crabbing (Latch Coupling).

Naively latching the root exclusively for every write would serialize all index operations. Latch crabbing (also called lock coupling) is the standard algorithm for safe concurrent B Tree traversal.

The core insight: a page P is safe if an operation on it will not propagate changes upward (no split/merge required). An insert is safe if the node is not full. A delete is safe if the node is above the minimum occupancy threshold. If P is safe, the latch on its ancestors can be released.

Read path (shared latches): FindLeafPage in read mode acquires an R latch on the root, then an R latch on the child, then releases the root R latch ("crabbing" down). At each step: latch child, release parent. By the time the leaf is reached, only the leaf is latched.

Write path (exclusive latches, optimistic): An optimistic crabbing strategy first does a full read mode descent (R latches only) to the leaf. It acquires a W latch on the leaf and checks if the leaf is safe. If safe, the write proceeds and only the leaf W latch is needed. If the leaf is unsafe (full for insert or underflowing for delete), the thread falls back to a pessimistic descent.

Write path (pessimistic): The thread restarts, acquiring W latches from the root down. At each node, it checks safety: if the node is safe, it releases all ancestor W latches (freeing them for other threads). Latches are held in a latch set (a stack). By the time the leaf is reached, only the latches on potentially affected ancestors remain held. This prevents any other thread from concurrently modifying any ancestor that might be involved in a split/merge propagation.

Concretely, the latch set is managed as a in the thread's local state. When a node is deemed safe, releases ancestors. The new node is pushed onto the queue before descending.

Phantom Prevention.

Consider transaction T1 reading all rows where, while transaction T2 inserts a row with. If T1 completes its scan before T2 inserts, T1 never sees the new row, but if T1 repeats the scan within the same transaction (e.g., in a check), it may now see it. This is the phantom problem.

Preventing phantoms requires predicate locks or gap locks. In InnoDB, locks the gap between two index entries, preventing any insertion of a key in that range until the transaction commits. This is represented internally as a lock on the index entry immediately following the gap.

In PostgreSQL with Serializable Snapshot Isolation (SSI), CheckForSerializationFailure uses Serializable Read Locks (SIReadLocks), phantom detection is done at commit time via conflict graph checking rather than gap locking.

MVCC and Index Consistency.

Most production databases use Multi Version Concurrency Control (MVCC) for reader writer isolation. Readers never block writers and writers never block readers, because each transaction sees a consistent snapshot of the database as of its start time.

In PostgreSQL, every heap tuple carries xmin (the transaction ID that created it) and xmax (the transaction ID that deleted it). A tuple is visible to a transaction T if xmin is committed and, and either xmax is invalid or (not yet committed when T started).

Indexes in PostgreSQL do not store MVCC information, index entries are not versioned. Instead, when an index scan returns a tuple, the heap fetch calls which checks the tuple header's xmin/xmax against the snapshot. Invisible tuples are simply skipped. This means dead index entries (pointing to deleted heap tuples) are cleaned up lazily by VACUUM, which calls becomes btbulkdelete becomes bt leafbuf reap to traverse the B Tree leaf chain and remove index entries whose heap tuples are fully dead.

In InnoDB, MVCC is implemented differently: old versions of a row are stored in an undo log (trx undo t). When a row is updated, row upd clust rec writes the new row to the clustered index and chains the old version into the undo log. A reader needing the old version calls which traverses the undo chain via until it finds a version whose trx id is visible to the read view.


Part 10. Hash Indexes.

Hash Indexes.

Linear Probing Hash Table (In Memory).

The simplest hash index is a flat array of slots. hashes the key via to get a slot index, then probes forward (wrapping around) until it finds an empty slot or a slot holding a tombstone (a deleted entry's ghost). The key value pair is written there.

hashes the key, then probes forward comparing keys at each slot via until it finds a match (return true), an empty slot (key absent, return false), or wraps all the way around (table full, return false).

Deletion uses tombstoning: marks the slot with a sentinel DELETED value rather than clearing it. If slots were simply cleared, a subsequent GetValue would stop at the gap and incorrectly report a key as absent when it was inserted past that position.

A load factor (occupied slots / total slots) above 0.7 causes severe probe chain lengthening. is triggered, which allocates a new array of double the size and calls Insert for each live entry, O(N) amortized over all inserts.

Extendible Hashing (Disk Based).

For disk based hash indexes, linear probing is impractical because resizing requires rewriting every page. Extendible hashing grows incrementally.

The structure has a directory (an in memory array of 2 global depth bucket page pointers) and bucket pages on disk. The directory is typically small enough to keep in memory.

calls and takes the low global depth bits as the directory index to find the target bucket page ID. It fetches the bucket via and calls which finds the first available slot in the bucket's arrays and sets and.

If the bucket is full, is called:
The bucket's local depth is compared to global depth. If they are equal, the directory must first be doubled: allocates a new directory array of twice the size, copies existing pointers such that entries i and i + 2 (old depth) point to the same buckets, and increments global depth.
The full bucket is split: a new bucket page is allocated, the full bucket's local depth is incremented, and entries are redistributed between the old and new buckets based on the additional hash bit revealed by the new local depth. This calls to enumerate the bucket's entries, then re inserts each.
The directory entries that should now point to the new bucket are updated.
The original Insert is retried.

and follow the same directory lookup and then call or which scan the bucket's slot array sequentially (bucket pages are small, typically 512 bytes, so sequential scan is fine).

WAL Coupling.

Disk based hash indexes must log their page modifications for crash recovery, just like B Trees. HashTableHeaderPage and HashTableBucketPage modifications are preceded by writing log records via. The header page (which holds global depth and the directory) is treated as a specially pinned page and flushed conservatively.


Part 11. Inverted Index.

Inverted Index Internals.

A full text search index maps from terms (words or tokens) to posting lists (sorted lists of document IDs, and optionally positions within documents). This structure is the backbone of Elasticsearch, Lucene, Solr, and Postgres full text search.

Tokenization Pipeline.

Before any term enters the index, raw text passes through an analysis chain. The chain is a pipeline of functions:

is the entry point. It first calls which normalizes characters, stripping HTML tags, expanding ligatures, mapping smart quotes to ASCII quotes. The output goes to, which splits the text into raw tokens. A StandardTokenizer splits on Unicode whitespace and punctuation boundaries using rules derived from the Unicode standard's. A WhitespaceTokenizer splits only on. An EdgeNGramTokenizer emits prefixes of each token (for prefix autocomplete).

The token stream then passes through zero or more TokenFilters in sequence: calls on each token. calls and drops matching tokens. calls the language specific which applies algorithmic suffix stripping rules to reduce words to their stem forms.

The final output is a stream of tuples.

Posting Lists.

A posting list for term T is a sorted array of postings, where each posting is at minimum a document ID and may also include:
Term frequency, how many times T appears in the document
Position list, the list of positions within the document where T appears, enabling phrase queries
Payload, arbitrary bytes attached to each position

Posting lists are stored compressed. The document IDs are stored as delta encoded varints: instead of storing raw doc IDs 7, 42, 100, the deltas 7, 35, 58 are stored, and each delta is encoded as a variable length integer via. Positions within a document are also delta encoded relative to the previous position.

Lucene uses additional compression: Frame Of Reference (FOR) encoding packs a block of 128 delta encoded integers into the minimum number of bits required to represent the largest value in the block, via. SIMD BitPacking accelerates this on modern CPUs.

Building the Index (Indexing Path).

In Lucene, documents are first accumulated in an in memory IndexWriter buffer, similar to an LSM MemTable.

calls. This calls the analysis chain described above for each indexed field, producing a map stored in TermsHash, an in memory hash of BytesRefHash buckets, one per term, each containing a growing PostingsArray.

appends to per term byte slices backed by a ByteBlockPool, which allocates large chunks  and hands out sub slices to each term's posting data stream.

When the in memory buffer exceeds its RAM budget, is called. This calls for each field, which sorts all terms in the hash via and iterates them in order. For each term, the postings data is finalized: and write the compressed posting list to disk via BlockTreeTermsWriter, which builds a B Tree like structure over the sorted terms (the terms dictionary) mapping each term to its posting list's file offset and length.

The result is a Lucene segment, an immutable set of files including the terms dictionary (/), the posting lists file (, ), stored fields (/), and norms (/).

The Query Path.

is the entry point. The query is first passed to which expands query time constructs (e.g., a WildcardQuery is rewritten into a BooleanQuery of TermQuery alternatives found by iterating the terms dictionary).

For a simple, is called, producing a TermWeight. When is called for each segment, it calls on the segment's terms dictionary reader. This does a B Tree lookup in the file to find the term's metadata, then opens an iterator over the compressed posting list.

The function reads the next document ID by decoding the next delta varint pair from the posting list file via and adding it to the running doc ID. For phrase queries, ExactPhraseScorer additionally calls on each term's posting list simultaneously, advancing them in lockstep to find positions that satisfy the phrase constraint.

Scoring is computed via and. BM25 computes score = IDF (freq (k1+1)) / (freq + k1 (1 b + b fieldLength / avgFieldLength)). IDF is precomputed from and via.

Segment Merging.

Just as LSM Trees compact SSTables, Lucene merges segments., typically, groups segments by size tier and returns a set of OneMerge candidates. opens MergeReader iterators over each segment's documents, calls which iterates all live doc IDs (consulting the deletion bitset ) and writes merged fields, norms, and posting lists into a new segment.

Posting list merging is done by, which opens a MultiTermsEnum across all segments' terms dictionaries and does a k way merge (exactly like LSM compaction's MergingIterator) to produce a single sorted term sequence with merged, re compressed posting lists.


Part 12. Lsm.

Log Structured Merge Tree (LSM Tree).

The Core Insight.

B Trees are read optimized. Every write must navigate to the correct leaf and modify a page in place. Under a high write workload this causes random I/O, different writes land on different pages scattered across disk. An LSM Tree inverts this: all writes are sequential appends. The penalty is deferred to background compaction, and reads pay a cost proportional to the number of sorted run files on disk.

LSM Trees power RocksDB, LevelDB, Cassandra, HBase, and InfluxDB.

The Component Layers.

An LSM Tree has three moving parts: the MemTable, the WAL, and the SSTable files on disk.

The MemTable is an in memory sorted structure, almost always a skip list or a red black tree, that holds the most recent writes. It exposes, and (which inserts a tombstone marker rather than removing a key, because the key may still exist in older SSTables on disk).

The Write Ahead Log (WAL) is a sequential append only file on disk. Before any write lands in the MemTable, it is written to the WAL via. This guarantees that even if the process crashes before the MemTable is flushed, the WAL can be replayed to reconstruct the MemTable.

SSTables (Sorted String Tables) are immutable, sorted files on disk. Once a MemTable fills up, it is frozen and flushed as a new SSTable. SSTables are never modified in place, only created and, later, garbage collected after compaction.

The Write Path in Detail.

is the top level entry point.

First it acquires the write mutex if write options.sync requires it. It calls to stage the operation, then. This function calls, which encodes the batch as a WAL record and calls on the underlying file descriptor. If write options.sync is true, is called immediately to flush the kernel buffer; otherwise the OS may hold the bytes in its page cache briefly.

With the WAL written, is called. The MemTableInserter visits each operation in the batch and calls or for tombstones. Internally MemTable stores an entry as a concatenation of in the skip list, where internal key is packed together.

The write returns to the caller. The data is now durable in the WAL and visible in memory. No disk page was randomly updated.

MemTable Flush: MemTable becomes Level 0 SSTable.

When exceeds write buffer size (a config parameter), the MemTable is switched: is called, which atomically replaces the active MemTable with a fresh empty one and pushes the full MemTable onto the immutable MemTable queue. A background thread calls on the immutable MemTable.

CompactMemTable calls. This iterates over all entries in the MemTable via its sorted iterator and calls for each. TableBuilder writes key value pairs sequentially to the new SSTable file. Periodically it calls, which calls to serialize the current in memory data block and write it via. When iteration is complete, writes the filter block (Bloom filter), the index block (one entry per data block, pointing to the last key and the block's offset), and the footer (offsets of index and filter blocks). The result is a self contained SSTable file at Level 0.

After the file is written and synced, the WAL records corresponding to the flushed MemTable are eligible for deletion. removes WAL segments whose sequence numbers are fully covered by flushed SSTables.

SSTable Internal Structure.

An SSTable is divided into sections, written sequentially:

First come data blocks, each is a sorted sequence of key value pairs. Within a block, key compression is used: keys share prefixes, so only the delta from the previous key is stored. computes the shared prefix length with the last key via, emits, and appends restart points at every N keys (configurable) that store the full key to allow binary search within the block.

Next is the filter block, which stores one or more Bloom filters. hashes the key into the Bloom filter via, which runs the key through multiple hash functions ( for i in 0.k) and sets the corresponding bits. At read time checks the filter before fetching the data block, avoiding a disk read for keys that definitely don't exist.

Next is the index block, one entry per data block, where the key is the largest key in that data block and the value is a BlockHandle (offset + size). This allows binary search over the index to find which data block might contain a target key.

Finally the footer (a fixed 48 bytes at the file end) stores the BlockHandle of the index block and the BlockHandle of the filter/meta block, plus a magic number for validation.

The Read Path.

starts by constructing a snapshot sequence number from the current. All reads are snapshot consistent: they ignore writes with sequence numbers higher than the snapshot.

The read checks layers in order from newest to oldest, searches the active MemTable's skip list. If found (either a value or a tombstone), return immediately.
For each immutable MemTable (if any): same call.
For each SSTable level from Level 0 upward: is called. At Level 0, all SSTable files may overlap, so every Level 0 file whose key range includes the target key is checked. At Level 1 and above files are non overlapping, so binary searches the sorted file list to find at most one candidate file.
For each candidate SSTable file: is called. This checks whether the file's Table object is in the LRU table cache. If not, it calls which reads the SSTable footer, loads the index block and filter block into memory, and stores the in the cache.
With the Table open, consults the filter block first via. If the Bloom filter says the key is absent, the function returns immediately with no disk I/O. If the filter says "maybe present", it binary searches the index block to find the relevant data block's BlockHandle, calls to fetch and decompress that block, then calls to binary search within the block for the key.

Compaction.

Without compaction, the number of Level 0 SSTable files grows without bound and reads must check every file. Compaction merges files to reduce read amplification and reclaim space from tombstones and overwritten values.

checks whether a compaction is needed, Level 0 file count exceeds threshold, or a level's total size exceeds its size limit, and if so enqueues on the background thread pool.

picks the compaction target. For a Level N becomes Level N+1 compaction, it calls, which selects a file from Level N (using a round robin cursor to avoid always compacting the same file range) and finds all overlapping files in Level N+1 via.

The actual merge is done by. It constructs a MergingIterator via, which wraps one iterator per input SSTable and implements a priority queue based Next that always yields the globally smallest next key across all iterators. The function then calls for each non obsolete key value pair. A key is obsolete if (a) there is a newer version of it in a higher priority level, or (b) it is a tombstone and there are no older SSTables at lower levels that could contain the key.

When the output file hits the target size (options.max file size), closes it and a new output file is opened. Once the compaction finishes, VersionEdit records are produced describing which files were added and which were deleted, and these are committed via, which atomically updates the MANIFEST file and advances to a new Version.

Bloom Filter Deep Dive.

The Bloom filter in each SSTable answers one question: "Is this key definitely absent from this file?" It is a bit array of length m and uses k independent hash functions.

computes (rounded up to a byte boundary) and (the optimal number of hash functions). For each key it calls to get a base hash, then generates k bit positions using the double hashing trick, where (a rotation). It sets those bits in the byte array.

runs the same hash functions and checks whether all k bits are set. If any bit is 0, the key is definitely absent (no false negatives). If all bits are 1, the key is probably present (false positive rate ≈ (1 e ( kn/m)) k).

With 10 bits per key and k=7, the false positive rate is approximately 1%.


Part 13. Overview.

What an Index Is.

At the lowest level an index is a secondary data structure that maps keys to the physical location of data, a page ID, a byte offset, or a row pointer. Without it, finding a row means scanning every page on disk sequentially. With it, a lookup touches O(log N) pages or O(1) hash buckets instead.

The database engine does not interact with raw disk directly. It goes through a buffer pool manager, which maintains an in memory page cache. When a page is needed, the buffer pool exposes a function like that returns a pinned pointer. When the caller is done, it calls. The index code operates entirely through this interface, it never calls a raw read syscall itself.

The Two Families.

Every index structure falls into one of two families based on whether it preserves order.

Ordered indexes keep keys sorted. They support range scans, ORDER BY acceleration, and prefix searches. B Trees and B+ Trees are the canonical example. LSM Trees are a write optimized variant that maintains sorted order inside immutable file segments.

Hash indexes map a key to a bucket via a hash function. They support only point lookups, equality predicates. They are faster than B Trees for pure point lookups because the hash function collapses the O(log N) traversal to O(1), but they are useless for range queries. PostgreSQL's hash index, InnoDB's adaptive hash index, and most in memory key value stores fall here.

Where Indexes Live in the Stack.

The call path from a SQL query to a physical page read looks like this, described as layers:

The query enters the parser, which produces an AST. The analyzer/binder resolves table and column names to catalog entries. The query planner/optimizer examines available indexes via and picks an access path. It emits a plan tree, a tree of plan nodes like IndexScanPlanNode or SeqScanPlanNode. The executor walks this tree; when it hits an IndexScanExecutor, it calls, which dispatches into the B Tree or hash index implementation. That implementation calls to get pages, traverses the structure, and returns record IDs. The executor then resolves each record ID into a full tuple via the table heap.

Indexes are therefore a layer beneath the executor and above the buffer pool. They know about pages and page IDs but not about SQL types or transaction semantics directly, those concerns are pushed up and down respectively.

Key Terms Used Throughout.
Page, fixed size block of bytes (typically 4 KB or 16 KB). The unit of I/O.
Slot, a position within a page header that records the offset and length of a record.
Page ID, a logical identifier for a page within a file or tablespace.
Record ID (RID), a (page id, slot number) pair that uniquely identifies a row.
LSN (Log Sequence Number), a monotonically increasing integer stamped on every write ahead log record. Pages track the LSN of the last write that modified them, used for crash recovery.
Dirty page, a page in the buffer pool that has been modified but not yet flushed to disk.


Part 14. Query Planner.

Query Planner and Index Selection.

The Planner's Job.

The query planner sits between the SQL parser and the executor. Given a logical query, "find all rows in table T where column A = 5 and column B 10", it must produce a physical plan: a tree of operators (scan, join, sort, aggregate) with concrete implementations chosen. The most consequential choice for single table queries is: which access method to use?

In PostgreSQL this is handled by becomes becomes. In SQL Server it's the access path selection phase. In MySQL InnoDB it's driving the optimizer cost model. The names differ but the logic is isomorphic.

Statistics and Selectivity.

The planner cannot know at planning time exactly how many rows a predicate will return, that would require executing the query. Instead it estimates using statistics.

ANALYZE (PostgreSQL) / (SQL Server) populates the pg statistic catalog table by calling for each column, which samples the table with. For each sampled column it computes:
stanullfrac, fraction of NULLs
stadistinct, estimated number of distinct values (negative means it's a fraction of total rows)
stavalues1, a sorted array of the most common values (MCVList)
stafreqs1, frequencies of those most common values
stabounds, a histogram of value distribution for range queries

Given a predicate, is called. It calls and get attstatsslot to retrieve the MCV list. If 5 appears in the MCV list, its stored frequency is the selectivity. If not, the fraction is used as an estimate.

For a range predicate, scalargtsel calls ineq histogram selectivity which binary searches the column's histogram bounds array to find what fraction of the histogram lies above 10.

The combined selectivity of two independent predicates is (a simplification that breaks down with correlated columns, motivating extended statistics via ).

Cost Estimation.

Once selectivity is known, the planner computes the estimated cost of each access path.

For a sequential scan: sets and. seq page cost defaults to 1.0 (the baseline unit). cpu tuple cost defaults to 0.01.

For an index scan: sets. The run cost has two components: for the index page accesses, plus for the table page accesses. random page cost defaults to 4.0, four times the cost of a sequential page, reflecting seek latency on spinning disks. (On SSDs this ratio is often reduced to 1.1, 2.0 via ).

The number of index pages fetched is estimated as. The number of heap pages fetched uses index pages fetched correlated with the heap's physical layout, the correlation statistic (stored in pg stats.correlation) measures whether the index order and heap order match. High correlation means the heap fetches are clustered; low correlation means random I/O.

cost bitmap heap scan is a third option: fetch all matching TIDs from the index into a bitmap (sorted by page), then fetch heap pages in page order. This amortizes random I/O when selectivity is moderate (say, 1%, 10%).

Choosing a Plan.

make one rel assembles all candidate paths for the base relation, passes them to which prunes dominated paths (a path P1 dominates P2 if P1 has lower cost at every startup/run cost dimension), and returns the cheapest paths. selects cheapest total path and cheapest startup path.

For multi predicate queries, index intersection is considered: GenerateBitmapOrPaths and create bitmap and path construct plans that AND together bitmaps from two separate index scans. This is cheaper than a sequential scan if the combined selectivity is low enough.

For queries with matching an index's sort order, an index scan avoids an explicit sort. checks this, and if true the index path gets a significant cost advantage because cost sort is zeroed out.

Index Only Scans.

If all columns referenced by the query (in SELECT, WHERE, and ORDER BY) are present in the index, the executor never needs to fetch the heap row at all. verifies this. The cost is then purely the index page cost, heap pages fetched drops to near zero (modulo visibility checks via the visibility map). PostgreSQL's visibility map  marks pages where all tuples are known visible to all transactions; an index only scan can skip heap fetches for those pages entirely.


Part 15. README.

Index Architecture, Study Guide.

This folder contains a deep, code level walkthrough of how database and search indexes work internally, from on disk structures to the exact function call chains that power reads and writes. The goal is to build a mental model precise enough to reason about query planners, write amplification, and compaction strategies without having to read source code.

Files.
overview.md, What an index is, the two families (ordered vs hash), and where they live in the stack
btree.md, B Tree and B+ Tree internals: node anatomy, the split/merge lifecycle, and the full read/write call chains
lsm.md, Log Structured Merge Tree: MemTable becomes SSTable pipeline, compaction strategies, Bloom filters, and the full function level write path
hash indexes.md, In memory hash maps, extendible hashing, and the write ahead log coupling
inverted index.md, Full text search: tokenization pipeline, posting lists, scoring functions, and segment merging
query planner.md, How a query planner decides which index to use: cost estimation, selectivity, and index intersection
concurrency.md, Latching, lock coupling (crabbing), MVCC snapshots, and how indexes stay consistent under concurrent writers

How to read this.

Each file alternates between concept paragraphs and function name call chains written in pseudocode prose form (no runnable snippets, functions are named precisely but described in English). Read linearly through btree.md and lsm.md first; the other files reference those concepts.
