---
title: B-Tree and B+ Tree Internals
type: note
status: canonical
created: 2026-06-14
tags:
  - type/note
  - topic/data-structures
  - topic/databases
---

# B-Tree and B+ Tree Internals

## Why B-Trees, Not Binary Trees

A binary search tree has a branching factor of 2 — each node holds one key and has two children. On a 4 KB page, a binary node wastes most of the page. A B-Tree instead packs hundreds of keys into a single node (a single page), making the tree much shallower. A balanced B-Tree over a billion rows might be only 4–5 levels deep, meaning any point lookup touches at most 4–5 pages. That is the foundational insight: wide, shallow trees minimize disk I/O.

A **B+ Tree** (what nearly all databases actually implement) refines the original B-Tree in one important way: internal nodes store only keys and child pointers — no data values. All data lives in the **leaf nodes**, and leaf nodes are linked in a doubly-linked list. This means range scans are trivially efficient: find the first key, then follow next-leaf pointers without ever going back up the tree.

## Node Anatomy

Every node is stored as a page. The page header contains the node type (internal or leaf), the number of keys currently stored (`size`), the maximum capacity (`max_size`), a pointer to the parent page, and — for leaves — pointers to the previous and next leaf pages.

An **internal node** stores N keys and N+1 child page IDs. The invariant is: all keys in the subtree rooted at child[i] are ≥ key[i] and < key[i+1].

A **leaf node** stores up to max_size key-value pairs, where the value is a Record ID (page_id, slot_number) pointing to the actual row in the table heap. The leaf also stores `prev_page_id` and `next_page_id` for the doubly-linked chain.

## The Read Path: Point Lookup

A point lookup follows this sequence of function calls:

`BPlusTree::GetValue(search_key, result)` is the public entry point. It calls `FindLeafPage(search_key, operation=SEARCH)` which starts at the root page. It fetches the root via `BufferPoolManager::FetchPage(root_page_id)` and casts the raw bytes to `InternalPage*`. It then calls `InternalPage::Lookup(search_key)` which performs a binary search over the node's keys to find the correct child page ID. The page is unpinned (`UnpinPage`), and the process repeats with the child page until `Page::IsLeafPage()` returns true.

At the leaf, `LeafPage::Lookup(search_key, value)` does a binary search over the leaf's keys. If found, it writes the corresponding RID into `value` and returns true. Back in `GetValue`, the caller uses that RID to fetch the actual tuple from the table heap.

The key property: every page is fetched, read, and immediately unpinned. No pages are held across the tree traversal during reads.

## The Write Path: Insertion

Insertion is more complex because it may trigger **splits**.

`BPlusTree::Insert(key, value)` first calls `FindLeafPage(key, operation=INSERT)` to reach the correct leaf. Unlike the read path, this traversal uses **latch crabbing** (covered in concurrency.md) to safely hold latches across multiple pages.

Once at the leaf, `LeafPage::Insert(key, value)` is called, which shifts keys to maintain sorted order and increments the size counter. If the new size is less than max_size, the operation is done — unpin the page with `is_dirty=true`, write to WAL via `LogManager::AppendLogRecord`, done.

If the leaf is full (size == max_size), `BPlusTree::Split(leaf_page)` is invoked:

1. A new leaf page is allocated via `BufferPoolManager::NewPage(new_page_id)` and cast to `LeafPage*`.
2. `LeafPage::MoveHalfTo(new_leaf)` copies the upper half of the keys from the full leaf into the new leaf. It also sets `new_leaf->next_page_id = old_leaf->next_page_id` and `old_leaf->next_page_id = new_page_id`, maintaining the doubly-linked chain.
3. The first key of the new leaf (the **split key**) must now be inserted into the parent internal node. This is done via `InsertIntoParent(old_leaf, split_key, new_leaf)`.

`InsertIntoParent` fetches the parent page. If the parent has room, `InternalPage::InsertNodeAfter(old_page_id, split_key, new_page_id)` does the insert in-place. If the parent is also full, `Split` is called recursively on the parent, propagating upward. If the root splits, `BPlusTree::CreateNewRoot(old_root, split_key, new_root)` allocates a fresh root page, inserts the two children, and updates `root_page_id` in the index header page.

A full insert therefore calls: `FindLeafPage` → `LeafPage::Insert` → (if split) `LeafPage::MoveHalfTo` → `InsertIntoParent` → (if parent split) `InternalPage::MoveHalfTo` → (if root split) `CreateNewRoot`.

## The Write Path: Deletion

Deletion is the mirror image of insertion and introduces **merging** and **redistribution**.

`BPlusTree::Remove(key)` calls `FindLeafPage(key, operation=DELETE)` and then `LeafPage::RemoveAndDeleteRecord(key)` which shifts keys left and decrements size. If the resulting size is still at or above the minimum occupancy (max_size / 2), the operation is complete.

If the leaf is now underflowing, `BPlusTree::CoalesceOrRedistribute(leaf_page)` is called:

1. The sibling is located by asking the parent for the adjacent child pointer via `InternalPage::ValueIndex(page_id)` and checking left and right neighbors.
2. **Redistribute** is preferred if the sibling has more than the minimum number of keys. `LeafPage::MoveFirstToEndOf(sibling)` or `LeafPage::MoveLastToFrontOf(sibling)` shifts one key across, and the corresponding separator key in the parent is updated via `InternalPage::SetKeyAt(index, new_key)`.
3. **Coalesce** (merge) is used if the sibling is at minimum occupancy. `LeafPage::MoveAllTo(sibling)` copies all keys from the underflowing page into the sibling. The now-empty page is freed via `BufferPoolManager::DeletePage(page_id)`. The separator key in the parent must be deleted via `InternalPage::Remove(index)`, which may itself trigger underflow, causing `CoalesceOrRedistribute` to be called recursively on the parent, all the way up to the root.

## On-Disk Persistence

Every modification to a page is preceded by writing a WAL record via `LogManager::AppendLogRecord(log_record)`. The log record captures the before-image and after-image of the page change. This enables ARIES-style recovery: on crash, the REDO pass replays log records in LSN order to restore all committed changes, and the UNDO pass rolls back uncommitted transactions using the before-images.

Pages are not flushed to disk immediately on modification. The buffer pool's `FlushPage(page_id)` or `FlushAllPages()` methods are what actually call `DiskManager::WritePage(page_id, page_data)`. The WAL's **force-before-steal** and **no-force** rules govern the ordering between log flushes and page flushes.
