---
tags: [databases, data-structures, indexes, concepts]
---

# Database Indexes — Concepts

The route up. One section per lesson, each with a **Cluster** (what that rung actually contains) and a **Handle** (the one image that makes it stick), plus the reason that rung sits where it does.

The organizing claim of this guide is that an index is not a trick for making queries fast — it is a *layer* with a fixed position in the stack, sitting beneath the executor and above the buffer pool, speaking in pages and Record IDs. Every later lesson is a variation on one question: given that you must find keys inside pages you fetch through a buffer pool, what shape do you give the pages?

So the ladder goes: establish the layer, then the ordered structure that dominates it, then the write-optimized inversion of that structure, then the unordered alternative, then the same idea pointed at text, then the component that chooses between all of them, and finally the correctness constraints that apply to all of them at once.

```mermaid
flowchart TD
    L1["overview<br/>the layer, the two families"]
    L2["btree<br/>ordered, read-optimized"]
    L3["lsm<br/>ordered, write-optimized"]
    L4["hash-indexes<br/>unordered, point lookup only"]
    L5["inverted-index<br/>term to documents"]
    L6["query-planner<br/>which one to use"]
    L7["concurrency<br/>correct while others write"]

    L1 --> L2
    L2 --> L3
    L2 --> L4
    L3 --> L5
    L4 --> L6
    L5 --> L6
    L6 --> L7

    L2 -. "split and merge cascades<br/>are what latch crabbing protects" .-> L7
    L3 -. "the k-way merge<br/>reappears as segment merging" .-> L5
```

Two edges in that picture are the ones worth arguing about, and both are deliberate. `lsm` comes before `hash-indexes` because it is the *other ordered* structure — you learn the ordered family completely before dropping order. And `concurrency` comes last not because it is hardest but because it is the only lesson that needs the split/merge machinery of `btree` already loaded in memory; the safety condition it turns on is stated in terms of "will this node split."

---

## 1 — overview.md

**Cluster:** What an index stores (keys to a physical location: page ID, byte offset, Record ID) and what it does not store. The buffer pool as the only door to disk — `FetchPage(page_id)` returns a pinned pointer, `UnpinPage(page_id, is_dirty)` gives it back, and no index code ever calls a raw syscall. The two families, split on one property: does the structure preserve order? The full path from a SQL string down to a page read. The working vocabulary: page, slot, page ID, RID, LSN, dirty page.

**Handle:** An index is a card catalog, not a copy of the books — it hands you a shelf number, and someone else still has to walk to the shelf.

This is first because everything after it is expressed in these terms. You cannot read the B+ Tree call chains without knowing that "fetch the root and cast the bytes to `InternalPage*`" means going through the buffer pool, and you cannot read the planner lesson without knowing that an index scan produces RIDs that still cost a heap fetch to resolve.

The one distinction to carry forward is the order/no-order split, because it is what makes the whole rest of the guide branch:

```mermaid
flowchart TD
    Q{"Does the structure<br/>preserve key order?"}
    Q -->|yes| ORD["Ordered family"]
    Q -->|no| HSH["Hash family"]

    ORD --> BT["B+ Tree<br/>(in-place, read-optimized)"]
    ORD --> LSM["LSM Tree<br/>(append-only, write-optimized)"]
    ORD --> CAP1["range scans, ORDER BY,<br/>prefix search"]

    HSH --> LP["linear probing<br/>(in-memory)"]
    HSH --> EH["extendible hashing<br/>(on disk)"]
    HSH --> CAP2["equality predicates only"]
```

Lesson: [overview.md](./overview.md)

---

## 2 — btree.md

**Cluster:** Why branching factor beats cleverness — hundreds of keys per page makes a billion-row tree 4–5 levels deep. The B+ refinement: internal nodes carry keys and child pointers only, all values sit in doubly-linked leaves, so a range scan never climbs back up. Node anatomy as a page layout. The read path as a descent that unpins as it goes. The write path and its split cascade: `LeafPage::Insert`, `Split`, `MoveHalfTo`, `InsertIntoParent`, recursion upward, `CreateNewRoot`. The mirror image on delete: underflow, then redistribute if the sibling can spare a key, coalesce if it cannot, recursing upward the same way. WAL before the page change, flush whenever the buffer pool feels like it.

**Handle:** A B+ Tree is a filing cabinet with a very wide index card at the front of each drawer — you read four cards to reach any file in the building, and the files themselves are chained so you can read a whole range by walking sideways.

It comes second because it is the default. Almost every index anyone will ever touch is this structure, and the two mechanisms it introduces — the recursive split and the recursive merge — are the ones every later lesson either avoids (LSM), replaces (extendible hashing), prices (the planner), or protects (concurrency).

The split cascade is the specific thing to hold, because it is what makes writes expensive and what latching later has to guard:

```mermaid
sequenceDiagram
    participant C as Caller
    participant T as BPlusTree
    participant L as LeafPage
    participant P as Parent InternalPage

    C->>T: Insert(key, value)
    T->>T: FindLeafPage(key, INSERT)
    T->>L: Insert(key, value)
    alt leaf has room
        L-->>T: done, mark dirty
    else leaf is full
        T->>T: Split(leaf)
        T->>L: MoveHalfTo(new_leaf)
        Note over L: fix next_page_id and<br/>prev_page_id on both leaves
        T->>P: InsertIntoParent(old, split_key, new)
        alt parent has room
            P-->>T: InsertNodeAfter, done
        else parent is full too
            P->>T: Split again, one level up
            Note over T,P: recurse upward, and if the root<br/>splits, CreateNewRoot allocates a<br/>fresh root and updates root_page_id
        end
    end
```

Lesson: [btree.md](./btree.md)

---

## 3 — lsm.md

**Cluster:** The inversion — every write becomes a sequential append, and the cost moves to background compaction and to reads that must consult many sorted runs. Three parts: MemTable, WAL, immutable SSTables. Tombstones, because you cannot erase a key that still exists in an older file. The write path down to `MemTable::Add`. The flush that turns a frozen MemTable into a Level 0 SSTable through `TableBuilder`. The SSTable's internal layout, front to back: data blocks with prefix compression and restart points, filter block, index block, footer. The read path checking layers newest to oldest, with Bloom filters short-circuiting disk I/O. Compaction: what triggers it, how inputs are picked, the MergingIterator's k-way merge, what makes a key obsolete, and the atomic version swap. Bloom filter sizing and the double-hashing trick.

**Handle:** An LSM Tree is an inbox you never file into — you drop everything on top, and a background clerk periodically merges the piles so that finding things does not get slower forever.

It comes third, directly after B+ Trees, because it only makes sense as a *response* to them. The opening move of the lesson is a criticism of in-place page updates, and you can only feel that criticism if you have just walked the split path and seen how much work a write costs. Learning LSM first would leave "write amplification" as a phrase rather than a consequence.

It also plants two things the ladder collects later: the Bloom filter (a probabilistic pre-check before a fetch) and the k-way merge over sorted runs, which reappears almost verbatim in the search lesson.

Lesson: [lsm.md](./lsm.md)

---

## 4 — hash-indexes.md

**Cluster:** Linear probing in memory: probe forward on insert, probe forward on lookup, and tombstone on delete — because a cleared slot silently breaks every probe chain that ran through it. Load factor around 0.7 as the point where probe chains blow up, and resize as a full O(N) rehash. Then the disk version of the problem: you cannot rewrite every page to grow, so extendible hashing grows incrementally through a directory of 2^`global_depth` pointers over bucket pages, with `local_depth` per bucket deciding whether a split needs the directory doubled or just repointed. Bucket pages small enough to scan rather than search. The header page as a specially pinned, conservatively flushed structure. WAL coupling, same as everywhere else.

**Handle:** A hash index is a coat check with numbered hooks and no order at all — instant if you have the ticket, useless if you want "all the coats between 40 and 60."

It comes fourth because it is the *contrast* rung. Having seen two ordered structures back to back, dropping order is now a visible trade rather than an arbitrary design: you gain O(1) point lookups and you lose range scans, ORDER BY acceleration, and prefix search, all of which you just spent two lessons learning to value.

Extendible hashing specifically needs `btree` behind it too, because it is the same lesson — a structure that must grow without rewriting the world — solved a completely different way. The B+ Tree splits a node and pushes a separator up; extendible hashing splits a bucket and doubles a directory. Seeing both is what makes "incremental growth" a design space rather than a fact.

Lesson: [hash-indexes.md](./hash-indexes.md)

---

## 5 — inverted-index.md

**Cluster:** The inversion of the mapping: term to posting list, where a posting is a doc ID plus optionally term frequency, positions, and payload. The analysis chain as a pipeline — character filters, then a tokenizer, then token filters in sequence — producing `(term, position, start_offset, end_offset)`. Compression as a first-class concern: delta-encoded varints for doc IDs and positions, Frame Of Reference bit-packing over 128-integer blocks. The indexing path: an in-memory buffer of per-term posting slices, flushed on a RAM budget into an immutable segment with a terms dictionary. The query path: rewrite, seek the term in the dictionary, iterate the posting list, advance position iterators in lockstep for phrases. BM25 and where its inputs come from. Segment merging as a k-way merge over terms.

**Handle:** An inverted index is the index at the back of a textbook — you do not scan the book for a word, you look the word up and it tells you every page it lives on.

It comes fifth because it is the payoff for having learned LSM. The lesson's own text points at the resemblance twice: the in-memory buffer is "similar to an LSM MemTable," and posting-list merging is "exactly like LSM compaction's MergingIterator." Read in this order, the whole indexing side of full-text search costs almost nothing new — the genuinely new material is the analysis chain, the compression, and the scoring.

The three structures now stand side by side, and that comparison is the actual content of this rung:

```mermaid
flowchart LR
    subgraph BPT["B+ Tree"]
        A1["key -> RID"]
        A2["mutate pages in place"]
        A3["range scans via leaf chain"]
    end
    subgraph LSMT["LSM Tree"]
        B1["key -> value, versioned by sequence number"]
        B2["append only, merge later"]
        B3["Bloom filter skips absent keys"]
    end
    subgraph INV["Inverted Index"]
        C1["term -> posting list"]
        C2["immutable segments, merge later"]
        C3["k-way merge over sorted terms"]
    end

    LSMT -->|"same append-and-merge shape"| INV
    BPT -->|"terms dictionary is a tree over sorted terms"| INV
```

Lesson: [inverted-index.md](./inverted-index.md)

---

## 6 — query-planner.md

**Cluster:** The planner as the component that turns a logical query into a physical plan, whose decisive single-table choice is the access method. Statistics as the substitute for knowing: null fraction, distinct count, most-common-value list with frequencies, histogram bounds — all from a sample. Selectivity estimation for equality (MCV hit, else a fallback fraction) and for ranges (binary search over histogram bounds). Independence as a convenient lie, and correlated columns as its failure mode. Cost formulas: sequential scan priced in `seq_page_cost` and `cpu_tuple_cost`; index scan priced in tree height, index pages, and heap pages at `random_page_cost`; correlation shifting the heap-fetch estimate; bitmap heap scan as the middle option for moderate selectivity. Path pruning to a cheapest total and a cheapest startup path. ORDER BY matching an index sort order as a free sort. Index-only scans and the visibility check that gates them.

**Handle:** The planner is a shopper with an outdated price list — it never actually knows what a query will cost, it estimates from last week's sample, and the entire quality of your database's behavior depends on how stale that sample is.

It comes sixth because it is the only lesson that requires all four structures to already be real to you. Its whole subject is *choosing*, and a choice you cannot evaluate is not a choice. The cost model prices exactly the things the earlier lessons described physically: index pages, heap pages, tree height, and the difference between sequential and random access.

It also closes the loop back to `overview`. That lesson said the planner examines available indexes and emits a plan node; this one says how the emission is actually decided.

Lesson: [query-planner.md](./query-planner.md)

---

## 7 — concurrency.md

**Cluster:** Two mechanisms that get confused constantly: latches (a read-write mutex on a page, microseconds, no deadlock detection, no rollback) and transaction locks (the lock manager, a lock table keyed by resource, waiter queues, cycle-detection deadlock handling, held to commit). Why traversal uses the former. Latch crabbing, and the safety condition that powers it: a node is safe if the operation cannot propagate upward. The three descents — read crabbing, the optimistic write that read-descends and only W-latches the leaf, and the pessimistic fallback that W-latches from the root and drains its ancestor latch set the moment it finds a safe node. Phantoms, and the two defenses: gap locking over the span between index entries, versus commit-time conflict-graph checking. MVCC, and the structural consequence that matters here — index entries carrying no version information at all, so visibility is decided at the heap fetch and dead entries are reaped lazily; against the alternative design where old versions chain into an undo log the reader walks backward.

**Handle:** Latch crabbing is climbing down a ladder hand over hand — you never let go of the rung above until you have a grip on the one below, and you let go of everything above you the moment you reach a rung that cannot shake.

It comes last for a specific reason, not a vague "it's advanced" one. The safety condition is defined in terms of splits and merges: *safe* means "this insert will not split" or "this delete will not underflow." Those are exactly the cascades from `btree`. Teach crabbing before the split cascade and the rule is arbitrary; teach it after and it is obvious.

The MVCC half lands last for a parallel reason: its punchline is a statement about what an index entry does *not* contain, which only means something once you know precisely what a leaf entry does contain — a key and a Record ID, from lesson 1 and lesson 2.

---

## Related guides

- [../hashing/_index.md](../hashing/_index.md) — hash functions and Bloom filters as a subject in their own right.
- [../database-internals/_index.md](../database-internals/_index.md) — the surrounding engine: storage, transactions, recovery.
- [../query-optimization/_index.md](../query-optimization/_index.md) — the planner's decisions from the outside, as tuning work.

## Sibling core files

- [./rubric.md](./rubric.md) — what each level can actually do, and how to tell you are stuck between two.
- [./high-level-lesson.md](./high-level-lesson.md) — the long-form pass over the whole subject.
- [./tools.md](./tools.md) — the practical tooling.
- [./debug.md](./debug.md) — what goes wrong and how it is found.
