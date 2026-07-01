---
title: LSM Tree Internals
type: note
status: canonical
created: 2026-06-14
tags:
  - type/note
  - topic/data-structures
  - topic/databases
---

# Log-Structured Merge Tree (LSM Tree)

## The Core Insight

B-Trees are read-optimized. Every write must navigate to the correct leaf and modify a page in-place. Under a high write workload this causes random I/O — different writes land on different pages scattered across disk. An LSM Tree inverts this: **all writes are sequential appends**. The penalty is deferred to background compaction, and reads pay a cost proportional to the number of sorted run files on disk.

LSM Trees power RocksDB, LevelDB, Cassandra, HBase, and InfluxDB.

## The Component Layers

An LSM Tree has three moving parts: the **MemTable**, the **WAL**, and the **SSTable files** on disk.

The **MemTable** is an in-memory sorted structure — almost always a skip list or a red-black tree — that holds the most recent writes. It exposes `MemTable::Put(key, value)`, `MemTable::Get(key)`, and `MemTable::Delete(key)` (which inserts a **tombstone** marker rather than removing a key, because the key may still exist in older SSTables on disk).

The **Write-Ahead Log (WAL)** is a sequential append-only file on disk. Before any write lands in the MemTable, it is written to the WAL via `WALWriter::Append(WriteBatch)`. This guarantees that even if the process crashes before the MemTable is flushed, the WAL can be replayed to reconstruct the MemTable.

**SSTables (Sorted String Tables)** are immutable, sorted files on disk. Once a MemTable fills up, it is frozen and flushed as a new SSTable. SSTables are never modified in place — only created and, later, garbage-collected after compaction.

## The Write Path in Detail

`DB::Put(key, value, write_options)` is the top-level entry point.

First it acquires the write mutex if `write_options.sync` requires it. It calls `WriteBatch::Put(key, value)` to stage the operation, then `DBImpl::Write(write_batch)`. This function calls `log_writer_->AddRecord(write_batch.Contents())`, which encodes the batch as a WAL record and calls `WritableFile::Append(encoded_record)` on the underlying file descriptor. If `write_options.sync` is true, `WritableFile::Sync()` is called immediately to flush the kernel buffer; otherwise the OS may hold the bytes in its page cache briefly.

With the WAL written, `WriteBatch::Iterate(MemTableInserter*)` is called. The `MemTableInserter` visits each operation in the batch and calls `MemTable::Add(sequence_number, kTypeValue, key, value)` or `MemTable::Add(sequence_number, kTypeDeletion, key, "")` for tombstones. Internally MemTable stores an entry as a concatenation of `(internal_key_size | internal_key | value_size | value)` in the skip list, where `internal_key` is `(user_key | sequence_number | value_type)` packed together.

The write returns to the caller. The data is now durable in the WAL and visible in-memory. No disk page was randomly updated.

## MemTable Flush: MemTable → Level 0 SSTable

When `MemTable::ApproximateMemoryUsage()` exceeds `write_buffer_size` (a config parameter), the MemTable is **switched**: `DBImpl::SwitchMemTable()` is called, which atomically replaces the active MemTable with a fresh empty one and pushes the full MemTable onto the immutable MemTable queue. A background thread calls `DBImpl::CompactMemTable()` on the immutable MemTable.

`CompactMemTable` calls `BuildTable(db_name, env, options, table_cache, iter, &meta)`. This iterates over all entries in the MemTable via its sorted iterator and calls `TableBuilder::Add(key, value)` for each. `TableBuilder` writes key-value pairs sequentially to the new SSTable file. Periodically it calls `TableBuilder::Flush()`, which calls `BlockBuilder::Finish()` to serialize the current in-memory data block and write it via `WritableFile::Append`. When iteration is complete, `TableBuilder::Finish()` writes the filter block (Bloom filter), the index block (one entry per data block, pointing to the last key and the block's offset), and the footer (offsets of index and filter blocks). The result is a self-contained SSTable file at Level 0.

After the file is written and synced, the WAL records corresponding to the flushed MemTable are eligible for deletion. `DBImpl::DeleteObsoleteFiles()` removes WAL segments whose sequence numbers are fully covered by flushed SSTables.

## SSTable Internal Structure

An SSTable is divided into sections, written sequentially:

First come **data blocks** — each is a sorted sequence of key-value pairs. Within a block, key compression is used: keys share prefixes, so only the delta from the previous key is stored. `BlockBuilder::Add(key, value)` computes the shared prefix length with the last key via `key.compare(last_key)`, emits `(shared_len | non_shared_len | value_len | non_shared_key_bytes | value_bytes)`, and appends restart points at every N keys (configurable) that store the full key to allow binary search within the block.

Next is the **filter block**, which stores one or more Bloom filters. `FilterBlockBuilder::AddKey(key)` hashes the key into the Bloom filter via `BloomFilterPolicy::CreateFilter(keys, n, &dst)`, which runs the key through multiple hash functions (`Hash(key, seed_i)` for i in 0..k) and sets the corresponding bits. At read time `FilterBlockReader::KeyMayMatch(block_offset, key)` checks the filter before fetching the data block, avoiding a disk read for keys that definitely don't exist.

Next is the **index block** — one entry per data block, where the key is the largest key in that data block and the value is a `BlockHandle` (offset + size). This allows binary search over the index to find which data block might contain a target key.

Finally the **footer** (a fixed 48 bytes at the file end) stores the `BlockHandle` of the index block and the `BlockHandle` of the filter/meta block, plus a magic number for validation.

## The Read Path

`DB::Get(key, value, read_options)` starts by constructing a **snapshot sequence number** from the current `versions_->LastSequence()`. All reads are snapshot-consistent: they ignore writes with sequence numbers higher than the snapshot.

The read checks layers in order from newest to oldest:

1. `MemTable::Get(LookupKey(key, snapshot_seq), value, &s)` — searches the active MemTable's skip list. If found (either a value or a tombstone), return immediately.
2. For each immutable MemTable (if any): same call.
3. For each SSTable level from Level 0 upward: `Version::Get(options, lookup_key, value, &stats)` is called. At Level 0, all SSTable files may overlap, so every Level 0 file whose key range includes the target key is checked. At Level 1 and above files are non-overlapping, so `FindFile(icmp, files, key)` binary-searches the sorted file list to find at most one candidate file.
4. For each candidate SSTable file: `TableCache::Get(options, file_number, file_size, lookup_key, &saver, SaveValue)` is called. This checks whether the file's `Table` object is in the LRU table cache. If not, it calls `Table::Open(options, file, file_size, &table)` which reads the SSTable footer, loads the index block and filter block into memory, and stores the `Table*` in the cache.
5. With the `Table` open, `Table::InternalGet(options, key, arg, callback)` consults the filter block first via `FilterBlockReader::KeyMayMatch`. If the Bloom filter says the key is absent, the function returns immediately with no disk I/O. If the filter says "maybe present", it binary-searches the index block to find the relevant data block's `BlockHandle`, calls `Table::BlockReader(file, options, handle)` to fetch and decompress that block, then calls `Block::Iter::Seek(target)` to binary-search within the block for the key.

## Compaction

Without compaction, the number of Level 0 SSTable files grows without bound and reads must check every file. Compaction merges files to reduce read amplification and reclaim space from tombstones and overwritten values.

`DBImpl::MaybeScheduleCompaction()` checks whether a compaction is needed — Level 0 file count exceeds threshold, or a level's total size exceeds its size limit — and if so enqueues `DBImpl::BGWork(db)` on the background thread pool.

`DBImpl::BackgroundCompaction()` picks the compaction target. For a Level N → Level N+1 compaction, it calls `VersionSet::PickCompaction()`, which selects a file from Level N (using a round-robin cursor to avoid always compacting the same file range) and finds all overlapping files in Level N+1 via `VersionSet::GetOverlappingInputs(level+1, smallest_key, largest_key, &inputs)`.

The actual merge is done by `DBImpl::DoCompactionWork(compaction)`. It constructs a **MergingIterator** via `NewMergingIterator(comparator, iterators, n)`, which wraps one iterator per input SSTable and implements a priority-queue-based `Next()` that always yields the globally smallest next key across all iterators. The function then calls `TableBuilder::Add` for each non-obsolete key-value pair. A key is obsolete if (a) there is a newer version of it in a higher-priority level, or (b) it is a tombstone and there are no older SSTables at lower levels that could contain the key.

When the output file hits the target size (`options.max_file_size`), `TableBuilder::Finish()` closes it and a new output file is opened. Once the compaction finishes, `VersionEdit` records are produced describing which files were added and which were deleted, and these are committed via `VersionSet::LogAndApply(edit)`, which atomically updates the MANIFEST file and advances to a new `Version`.

## Bloom Filter Deep Dive

The Bloom filter in each SSTable answers one question: "Is this key definitely absent from this file?" It is a bit array of length `m` and uses `k` independent hash functions.

`BloomFilterPolicy::CreateFilter(keys, n, &dst)` computes `m = bits_per_key * n` (rounded up to a byte boundary) and `k = (bits_per_key * 0.693)` (the optimal number of hash functions). For each key it calls `Hash(key, 0xbc9f1d34)` to get a base hash, then generates k bit positions using the double-hashing trick: `bitpos_i = (base_hash + i * delta) % m`, where `delta = (base_hash >> 17) | (base_hash << 15)` (a rotation). It sets those bits in the byte array.

`BloomFilterPolicy::KeyMayMatch(key, bloom_filter)` runs the same hash functions and checks whether all k bits are set. If any bit is 0, the key is definitely absent (no false negatives). If all bits are 1, the key is probably present (false positive rate ≈ (1 - e^(-kn/m))^k).

With 10 bits per key and k=7, the false positive rate is approximately 1%.
