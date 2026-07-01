---
title: Hash Index Internals
type: note
status: canonical
created: 2026-06-14
tags:
  - type/note
  - topic/data-structures
  - topic/databases
---

# Hash Indexes

## Linear Probing Hash Table (In-Memory)

The simplest hash index is a flat array of slots. `HashTable::Insert(key, value)` hashes the key via `Hash(key)` to get a slot index, then probes forward (wrapping around) until it finds an empty slot or a slot holding a tombstone (a deleted entry's ghost). The key-value pair is written there.

`HashTable::GetValue(key, results)` hashes the key, then probes forward comparing keys at each slot via `KeyComparator::operator()(slot_key, search_key)` until it finds a match (return true), an empty slot (key absent, return false), or wraps all the way around (table full, return false).

Deletion uses **tombstoning**: `HashTable::Remove(key)` marks the slot with a sentinel DELETED value rather than clearing it. If slots were simply cleared, a subsequent `GetValue` would stop at the gap and incorrectly report a key as absent when it was inserted past that position.

A **load factor** (occupied slots / total slots) above ~0.7 causes severe probe chain lengthening. `HashTable::Resize()` is triggered, which allocates a new array of double the size and calls `Insert` for each live entry — O(N) amortized over all inserts.

## Extendible Hashing (Disk-Based)

For disk-based hash indexes, linear probing is impractical because resizing requires rewriting every page. **Extendible hashing** grows incrementally.

The structure has a **directory** (an in-memory array of 2^`global_depth` bucket page pointers) and **bucket pages** on disk. The directory is typically small enough to keep in memory.

`ExtendibleHashTable::Insert(key, value)` calls `Hash(key)` and takes the low `global_depth` bits as the directory index to find the target bucket page ID. It fetches the bucket via `BufferPoolManager::FetchPage(bucket_page_id)` and calls `HashTableBucketPage::Insert(key, value)` which finds the first available slot in the bucket's arrays and sets `readable[slot] = 1` and `occupied[slot] = 1`.

If the bucket is full (`HashTableBucketPage::IsFull()`), `ExtendibleHashTable::SplitInsert(transaction, key, value)` is called:

1. The bucket's `local_depth` is compared to `global_depth`. If they are equal, the directory must first be doubled: `ExtendibleHashTable::IncrementGlobalDepth()` allocates a new directory array of twice the size, copies existing pointers such that entries i and i + 2^(old_depth) point to the same buckets, and increments `global_depth`.
2. The full bucket is split: a new bucket page is allocated, the full bucket's `local_depth` is incremented, and entries are redistributed between the old and new buckets based on the additional hash bit revealed by the new local depth. This calls `HashTableBucketPage::GetArrayCopy()` to enumerate the bucket's entries, then re-inserts each.
3. The directory entries that should now point to the new bucket are updated.
4. The original `Insert` is retried.

`GetValue(key, results)` and `Remove(key)` follow the same directory lookup and then call `HashTableBucketPage::GetValue` or `HashTableBucketPage::Remove` which scan the bucket's slot array sequentially (bucket pages are small, typically 512 bytes, so sequential scan is fine).

## WAL Coupling

Disk-based hash indexes must log their page modifications for crash recovery, just like B-Trees. `HashTableHeaderPage` and `HashTableBucketPage` modifications are preceded by writing log records via `LogManager::AppendLogRecord`. The header page (which holds global_depth and the directory) is treated as a specially pinned page and flushed conservatively.
