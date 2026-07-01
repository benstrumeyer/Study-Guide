---
title: Index Architecture — Overview
type: note
status: canonical
created: 2026-06-14
tags:
  - type/note
  - topic/data-structures
  - topic/databases
---

# What an Index Is

At the lowest level an index is a secondary data structure that maps keys to the physical location of data — a page ID, a byte offset, or a row pointer. Without it, finding a row means scanning every page on disk sequentially. With it, a lookup touches O(log N) pages or O(1) hash buckets instead.

The database engine does not interact with raw disk directly. It goes through a **buffer pool manager**, which maintains an in-memory page cache. When a page is needed, the buffer pool exposes a function like `BufferPoolManager::FetchPage(page_id)` that returns a pinned pointer. When the caller is done, it calls `UnpinPage(page_id, is_dirty)`. The index code operates entirely through this interface — it never calls a raw `read()` syscall itself.

## The Two Families

Every index structure falls into one of two families based on whether it preserves order.

**Ordered indexes** keep keys sorted. They support range scans, ORDER BY acceleration, and prefix searches. B-Trees and B+ Trees are the canonical example. LSM Trees are a write-optimized variant that maintains sorted order inside immutable file segments.

**Hash indexes** map a key to a bucket via a hash function. They support only point lookups — equality predicates. They are faster than B-Trees for pure point lookups because the hash function collapses the O(log N) traversal to O(1), but they are useless for range queries. PostgreSQL's hash index, InnoDB's adaptive hash index, and most in-memory key-value stores fall here.

## Where Indexes Live in the Stack

The call path from a SQL query to a physical page read looks like this, described as layers:

The query enters the **parser**, which produces an AST. The **analyzer/binder** resolves table and column names to catalog entries. The **query planner/optimizer** examines available indexes via `Catalog::GetTableIndexes(table_oid)` and picks an access path. It emits a **plan tree** — a tree of plan nodes like `IndexScanPlanNode` or `SeqScanPlanNode`. The **executor** walks this tree; when it hits an `IndexScanExecutor`, it calls `Index::ScanKey(search_key, result_set)`, which dispatches into the B-Tree or hash index implementation. That implementation calls `BufferPoolManager::FetchPage` to get pages, traverses the structure, and returns record IDs. The executor then resolves each record ID into a full tuple via the **table heap** (`TableHeap::GetTuple(rid, txn)`).

Indexes are therefore a layer beneath the executor and above the buffer pool. They know about pages and page IDs but not about SQL types or transaction semantics directly — those concerns are pushed up and down respectively.

## Key Terms Used Throughout

- **Page** — fixed-size block of bytes (typically 4 KB or 16 KB). The unit of I/O.
- **Slot** — a position within a page header that records the offset and length of a record.
- **Page ID** — a logical identifier for a page within a file or tablespace.
- **Record ID (RID)** — a (page_id, slot_number) pair that uniquely identifies a row.
- **LSN (Log Sequence Number)** — a monotonically increasing integer stamped on every write-ahead log record. Pages track the LSN of the last write that modified them, used for crash recovery.
- **Dirty page** — a page in the buffer pool that has been modified but not yet flushed to disk.
