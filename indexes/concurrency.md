---
title: Index Concurrency — Latching, Crabbing, and MVCC
type: note
status: canonical
created: 2026-06-14
tags:
  - type/note
  - topic/databases
  - topic/concurrency
---

# Index Concurrency

Indexes must remain consistent when multiple threads read and write simultaneously. This requires two distinct mechanisms: **latches** (short-term physical locks protecting in-memory page access) and **transaction locks** (logical locks protecting the semantic consistency of the index across transactions).

## Latches vs Locks

A **latch** is a mutual exclusion primitive — essentially a read-write mutex — held only for the duration of a single operation on a page (a few microseconds). It has no deadlock detection and no rollback semantics. In code: `Page::RLatch()` / `Page::RUnlatch()` for shared reads, `Page::WLatch()` / `Page::WUnlatch()` for exclusive writes.

A **lock** is a transaction-level construct held for the duration of a transaction (possibly seconds or minutes). Lock acquisition goes through the **Lock Manager** via `LockManager::LockTable(txn, lock_mode, table_oid)` and `LockManager::LockRow(txn, lock_mode, table_oid, rid)`. The lock manager maintains a lock table (a hash map from resource to waiter queue) and detects deadlocks via cycle detection in the waiter graph.

Index traversal uses latches, not locks, because holding a lock on every node traversed during a B-Tree descent would be catastrophically expensive.

## Latch Crabbing (Latch Coupling)

Naively latching the root exclusively for every write would serialize all index operations. **Latch crabbing** (also called **lock coupling**) is the standard algorithm for safe concurrent B-Tree traversal.

The core insight: a page P is safe if an operation on it will not propagate changes upward (no split/merge required). An insert is safe if the node is not full. A delete is safe if the node is above the minimum occupancy threshold. If P is safe, the latch on its ancestors can be released.

**Read path (shared latches):** `FindLeafPage` in read mode acquires an R-latch on the root, then an R-latch on the child, then releases the root R-latch ("crabbing" down). At each step: latch child, release parent. By the time the leaf is reached, only the leaf is latched.

**Write path (exclusive latches, optimistic):** An optimistic crabbing strategy first does a full read-mode descent (R-latches only) to the leaf. It acquires a W-latch on the leaf and checks if the leaf is safe. If safe, the write proceeds and only the leaf W-latch is needed. If the leaf is unsafe (full for insert or underflowing for delete), the thread falls back to a **pessimistic** descent.

**Write path (pessimistic):** The thread restarts, acquiring W-latches from the root down. At each node, it checks safety: if the node is safe, it releases all ancestor W-latches (freeing them for other threads). Latches are held in a **latch set** (a stack). By the time the leaf is reached, only the latches on potentially affected ancestors remain held. This prevents any other thread from concurrently modifying any ancestor that might be involved in a split/merge propagation.

Concretely, the latch set is managed as a `deque<Page*> latched_pages` in the thread's local state. When a node is deemed safe, `while (!latched_pages.empty()) { latched_pages.front()->WUnlatch(); latched_pages.pop_front(); }` releases ancestors. The new node is pushed onto the queue before descending.

## Phantom Prevention

Consider transaction T1 reading all rows where `A BETWEEN 1 AND 10`, while transaction T2 inserts a row with `A = 5`. If T1 completes its scan before T2 inserts, T1 never sees the new row — but if T1 repeats the scan within the same transaction (e.g., in a check), it may now see it. This is the **phantom** problem.

Preventing phantoms requires **predicate locks** or **gap locks**. In InnoDB, `LockManager::LockGap(txn, table_id, index_id, lower_key, upper_key)` locks the gap between two index entries, preventing any insertion of a key in that range until the transaction commits. This is represented internally as a lock on the index entry immediately following the gap.

In PostgreSQL with Serializable Snapshot Isolation (SSI), `CheckForSerializationFailure` uses **Serializable Read Locks (SIReadLocks)** — phantom detection is done at commit time via conflict graph checking rather than gap locking.

## MVCC and Index Consistency

Most production databases use **Multi-Version Concurrency Control (MVCC)** for reader-writer isolation. Readers never block writers and writers never block readers, because each transaction sees a consistent snapshot of the database as of its start time.

In PostgreSQL, every heap tuple carries `xmin` (the transaction ID that created it) and `xmax` (the transaction ID that deleted it). A tuple is visible to a transaction T if `xmin` is committed and `xmin < T.snapshot.xmax`, and either `xmax` is invalid or `xmax > T.snapshot.xmin` (not yet committed when T started).

Indexes in PostgreSQL do **not** store MVCC information — index entries are not versioned. Instead, when an index scan returns a tuple, the heap fetch calls `HeapTupleSatisfiesMVCC(tuple, snapshot, buffer)` which checks the tuple header's `xmin`/`xmax` against the snapshot. Invisible tuples are simply skipped. This means dead index entries (pointing to deleted heap tuples) are cleaned up lazily by **VACUUM**, which calls `index_bulk_delete(info, callback, callback_state)` → `btbulkdelete` → `_bt_leafbuf_reap` to traverse the B-Tree leaf chain and remove index entries whose heap tuples are fully dead.

In InnoDB, MVCC is implemented differently: old versions of a row are stored in an **undo log** (`trx_undo_t`). When a row is updated, `row_upd_clust_rec` writes the new row to the clustered index and chains the old version into the undo log. A reader needing the old version calls `row_vers_build_for_consistent_read(rec, index, offsets, read_view, heap, old_vers)` which traverses the undo chain via `trx_undo_get_undo_rec(roll_ptr, trx_id, heap)` until it finds a version whose `trx_id` is visible to the read view.
