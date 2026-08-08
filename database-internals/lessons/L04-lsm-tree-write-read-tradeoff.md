# Rung 4 — The LSM-Tree and the Write/Read Tradeoff

> **The inverse of the B-tree**: LSM-trees buy write throughput by deferring sort-and-merge to the background — every shortcut on writes becomes a tax on reads and space until compaction collects the debt.

**Tier:** Novice  ·  **Lesson handle:** A one-page comparison tracing the same workload (heavy inserts + point lookups) through a B-tree and an LSM-tree, naming where each pays its cost and stating a justified choice.

---

## Intuition

Picture a busy warehouse receiving dock on the night shift.

Every few minutes a truck pulls up and offloads pallets — fast, no ceremony. The dock workers don't stop to reorganize the warehouse; they just stack the new pallets in a corner, labelled with what's in them, in roughly sorted order. Writing is cheap because nothing already on the floor gets touched. The pallets accumulate in neat sorted stacks. During the day, a different crew — the night stockers — wanders through, merges the new stacks with the old shelving, throws out boxes that have been superseded by newer shipments, and creates a fresh, clean arrangement. That background crew is compaction. The warehouse at any moment is a mix of perfectly organized old shelves and loosely piled recent arrivals.

Now contrast that with the B-tree librarian from rung 3. Every new index card gets filed immediately in the correct drawer. Pull open the right drawer, slide the card in, shove others aside if the drawer is full, maybe split the drawer into two. Every write is a carefully placed action. The filing cabinet is always perfectly organized. Looking up a card is a quick walk — root, branch, leaf, done. But every single write pays the cost of the filing immediately, in real time, with no deferral.

The LSM-tree is the dock. The B-tree is the librarian.

That analogy carries the whole lesson. The dock is faster to receive shipments; the filing cabinet is faster to retrieve a single card. The dock has a hidden cost — the night stockers — and until they finish, finding something might require checking several stacks instead of one drawer. Neither approach is objectively superior. They trade the same fundamental work across time: sorting, deduplication, and organization are mandatory, but you get to choose when to pay.

---

## What's actually happening

### The write path: memtable and the write-ahead log

When a write arrives at an LSM-based engine, two things happen before the acknowledgment goes back to the caller.

First, the change is appended to a **write-ahead log (WAL)** — a sequential, append-only file on disk. This is fast because sequential writes are cheap on any storage medium. The WAL's only job is crash safety: if the process dies before the next step completes, the WAL lets the engine reconstruct what was in memory.

Second, the change is inserted into the **memtable** — an in-memory sorted data structure (often a skip list or a red-black tree). "Sorted" matters: the memtable maintains key order so that when it is eventually written to disk it can be streamed out in one pass without additional sorting work.

That is the entire hot write path: one sequential disk append, one in-memory insertion. There is no reading of existing data, no page splits, no pointer updates to other structures. You can sustain extremely high write rates because the only disk operation is sequential.

```mermaid
sequenceDiagram
    participant Client
    participant WAL as WAL (disk, sequential)
    participant Memtable as Memtable (in-memory, sorted)
    participant Flusher as Background flush thread
    participant SSTable as SSTable (disk, immutable)
    participant Compactor as Compaction

    Client->>WAL: append change record
    WAL-->>Client: fsync complete
    Client->>Memtable: insert sorted entry
    Memtable-->>Client: write acknowledged

    Note over Memtable: memtable fills to threshold
    Memtable->>Flusher: mark immutable, hand off
    Flusher->>SSTable: write sorted entries in one sequential pass
    Note over Memtable: fresh memtable takes new writes immediately

    Note over SSTable: multiple SSTables accumulate over time
    Compactor->>SSTable: merge, drop superseded and tombstoned entries
    Compactor->>SSTable: write new compacted SSTable, delete old inputs
```

*The write path is fast because everything before the dotted "fresh memtable" line is either an append or an in-memory insert — compaction happens later, off this path.*

The memtable grows until it hits a configured size threshold. At that point:

1. The current memtable is marked immutable — no more writes land in it.
2. A fresh, empty memtable takes over for incoming writes (write availability is not interrupted).
3. A background thread flushes the immutable memtable to disk as a new **SSTable**.

### SSTables: immutable sorted files

An **SSTable** (Sorted String Table) is an immutable, ordered file. Every key in it is sorted. Each flush produces one new SSTable. Because the memtable was already sorted, flushing is just a sequential write — no merging, no seeking.

Immutability is the defining property. An LSM engine never edits an SSTable after it is written. This simplifies caching, checksumming, replication, and backup enormously — an immutable file is just a file; nothing is ever half-updated.

**Updates and deletes are new entries, not in-place modifications.** If you update a key, the engine writes a new entry with a newer version. If you delete a key, the engine writes a **tombstone** — a special marker that records "this key has been deleted." The old entry in an older SSTable remains. The tombstone supersedes it. Physically removing the old data only happens during compaction.

This means that at any given moment, the same logical key can appear in multiple places: the memtable, and several SSTables at different levels. The most recent version wins.

An SSTable is conceptually a sorted sequence of entries like this, where a delete is just another entry rather than a physical removal:

```json
[
  { "key": "user:1001:email", "seq": 4821, "value": "alice@example.com" },
  { "key": "user:1001:plan",  "seq": 4820, "value": "pro" },
  { "key": "user:1002:email", "seq": 4790, "tombstone": true },
  { "key": "user:1003:email", "seq": 4650, "value": "bob@example.com" }
]
```

`user:1002:email` was deleted (`tombstone: true`) — the entry stays in this file until compaction merges it away with any earlier version of that key in an older SSTable.

### Compaction: paying the deferred cost

Without compaction, SSTables would accumulate forever. The same key could appear in hundreds of files. Reads would have to scan all of them. Disk would fill with obsolete versions. Compaction is the background process that prevents this.

Compaction picks a set of SSTables, reads them all into a merge pass (like merge sort), produces one or more new SSTables with only the most recent version of each key (discarding superseded updates and physically removing tombstoned keys), and then deletes the old input SSTables.

After compaction, the key landscape is tidier: fewer files, no redundant versions, deleted entries gone. But compaction costs I/O — it reads data from disk and writes it back. That is write amplification: the same logical write gets physically written once to the WAL, once when flushed to an SSTable, and then again (possibly multiple times) during compaction merges. LSM engines on write-heavy workloads can rewrite data several times over its lifetime.

Different LSM implementations use different compaction strategies. Two broad families exist:

**Size-tiered compaction** groups SSTables of similar size and merges a group when enough of them accumulate. Writes are cheap because merges happen infrequently, but space amplification can be significant — you can have two generations of large files co-existing before one is cleaned up.

**Leveled compaction** maintains discrete levels (L0, L1, L2, ...) where each level is larger than the previous and key ranges within a level are non-overlapping. When L0 fills, files are pushed into L1, compacting against any L1 files with overlapping key ranges. This keeps reads cheaper (fewer files to check per level) but increases write amplification since a write may cascade through multiple levels.

The tradeoff is not which strategy is "better" but which amplification you are willing to pay. Size-tiered favors write throughput at the cost of space and read latency. Leveled favors read predictability at the cost of more compaction I/O.

### The three amplifications

These three concepts form a triangle. You can optimize for any two, but the third will suffer. They are the vocabulary for every LSM tuning conversation.

**Write amplification** is the ratio of physical bytes written to logical bytes the application sent. A write amplification of 10 means for every 1 byte the application wrote, the storage subsystem wrote 10 bytes total across the initial flush and subsequent compaction passes. High write amplification shortens SSD write-endurance life and consumes I/O bandwidth that could serve reads.

**Read amplification** is the number of files (or distinct I/O operations) the engine must consult to answer a single point lookup. In the best case — the key is in the memtable — read amplification is 1. In the worst case, before compaction has run, a key might need to be searched in the memtable, then every SSTable level. Without any assistance, a cold point lookup against an un-compacted LSM store could be extremely expensive. The engine checks files from newest to oldest and stops when it finds the key (or a tombstone). Range scans are worse because they cannot short-circuit: they must merge results from multiple files to produce a sorted output.

**Space amplification** is the ratio of bytes on disk to the bytes representing the current logical dataset. Every superseded version, every tombstone waiting for compaction, contributes to space amplification. A space amplification of 2 means the database is using twice the disk space that the live data alone would require. Under active compaction, this is transient. During a compaction burst, space amplification temporarily spikes higher because you have both the old input files and the new output files on disk simultaneously.

### Bloom filters: "definitely not here"

The primary defense against read amplification on point lookups is the **bloom filter**.

A bloom filter is a compact probabilistic data structure associated with each SSTable. It answers one question: "Is this key definitely NOT in this file?" If the bloom filter says "no" (the key is absent), you can skip the file entirely — guaranteed, with no false negatives. If it says "maybe yes," you open the file and look. The filter can produce false positives (it says "maybe" when the key is actually absent), but never false negatives.

In practice, bloom filters reduce the I/O cost of point lookups dramatically. For a key that does not exist in most SSTables — which is the common case for any given key in a large dataset — the filter eliminates the need to open and scan those files. The cost of a false positive is a wasted file read.

Critically, bloom filters do not help range scans. A range scan must touch every SSTable that might contain any key in the range, because the question "does this file have any key between X and Y?" cannot be answered with a standard bloom filter. This is one of the cleaner illustrations of why LSM engines suffer on range-heavy workloads.

### Why LSM suits certain workloads

LSM-trees shine under three conditions.

**Write-heavy ingest**: when your application is continuously inserting new data faster than it is reading old data, the memtable + sequential-flush model sustains high write throughput without the random-write overhead of B-tree page splits. Think IoT sensor streams, application event logs, clickstream data, message queues being drained to storage.

**Time-series and append-only patterns**: if keys are monotonically increasing (timestamps, auto-increment IDs), the newest data lands in the memtable, recent SSTables are small and hot, and older compacted levels are rarely touched. Read patterns naturally align with the freshest, smallest files.

**Write:read ratio heavily skewed toward writes**: when the throughput you care about is writes per second, and you are willing to tolerate somewhat higher latency or I/O cost on reads, LSM is the natural choice.

LSM engines tend to hurt under these conditions.

**Range-heavy reads**: scanning large key ranges requires merging results from multiple files across levels. The merge-on-read overhead adds latency that a B-tree, which physically orders rows in the index, does not pay.

**Low-latency point-lookup tail latency**: a well-tuned LSM engine with bloom filters is fast for point lookups on average. But the tail — the 99th-percentile case where compaction has not yet run, bloom filter false positives pile up, or a large SSTable needs to be traversed — can produce latency spikes that a B-tree does not.

**Read-heavy, rarely-written data**: if data is written once and read thousands of times, the constant write-amplification tax from compaction is pure waste. A B-tree organizes the data once at write time and then reads cheaply forever.

### The reframe: it is a dial, not a winner

This is the most important conceptual shift in this rung. The question "is LSM faster than B-tree?" is not well-formed. A better question is: "Which amplification can this workload afford?"

Every storage engine makes writes pay some cost and reads pay some cost. The question is timing and magnitude:

- B-tree: pay the organization cost **at write time**, in the form of page splits, node updates, and write amplification from maintaining the sorted structure. Reads are fast because the data is organized.
- LSM-tree: pay a **small write cost now** (memtable insert + WAL append), then pay a **deferred sort-and-merge cost** via compaction. Reads pay an **ongoing cost** proportional to how un-compacted the data is.

Choosing between them is a workload analysis problem, not a technology preference problem.

### Where these engines appear (qualitatively)

Many storage systems are built on one of these two paradigms, sometimes with layers of abstraction on top. Key-value stores and embedded databases frequently use LSM variants when their target workload is write-intensive. Relational databases have historically used B-tree variants for their general-purpose index structures, though several have LSM-backed storage engines as alternatives. Wide-column and time-series databases often favor LSM internals. Column-oriented analytical databases have their own write paths that borrow ideas from both.

The practical skill is: look up the storage engine your system uses, understand whether it is B-tree-backed or LSM-backed, and use that knowledge to predict its behavior under your actual workload. The documentation for any mature storage system will tell you this. Do not guess — verify.

---

## The workflow (copy this)

Use this six-step process whenever you need to choose or evaluate a storage engine for a workload.

**Step 1: Characterize the write:read ratio.**
Estimate the ratio of writes (inserts, updates, deletes) to reads (point lookups, range scans) over a typical operating window. Is it 10:1 writes to reads? 1:100? Write it down as a ratio.

**Step 2: Characterize the access pattern.**
Are reads mostly point lookups on known keys? Or are they range scans over key spans? Are writes uniformly distributed across the key space, or monotonically increasing (time-ordered)? The access pattern matters as much as the ratio.

**Step 3: Identify your amplification budget.**
Which resource is scarce? If you have limited write I/O budget (SSD endurance, bandwidth), write amplification hurts you most. If you have strict read latency SLAs, read amplification hurts you most. If disk is expensive, space amplification matters most.

**Step 4: Map the workload to the tradeoffs.**
High write:read ratio, append/time-series pattern, write I/O is plentiful, read latency is relaxed → LSM is a natural fit.
Low write:read ratio, arbitrary range scans, read latency is the SLA, writes are infrequent → B-tree is a natural fit.
Mixed workloads → investigate whether your engine allows tuning compaction aggressiveness, or whether a hybrid approach (e.g., using an LSM engine with aggressive leveled compaction for better read predictability) fits.

**Step 5: Check what your engine actually uses.**
Look at the documentation for the system you are using. Identify whether it is B-tree-backed, LSM-backed, or something else. Note which compaction strategy is the default. Note whether bloom filters are enabled by default.

**Step 6: Produce the artifact.**
Fill in the B-tree vs LSM comparison template below. Write it for your specific workload, naming concrete numbers where you have them and qualitative direction where you do not.

---

## Produce the artifact

The artifact is a one-page workload comparison. Fill in every cell. "Unknown" is not acceptable — if you genuinely do not know, state what you would measure to find out.

```
=============================================================
  WORKLOAD: <describe your application and its data pattern>
=============================================================

WRITE PROFILE
  Write:read ratio (estimate):       ____:1
  Write pattern:                     [ ] Random keys
                                     [ ] Monotonically increasing keys
                                     [ ] Bursty (batch loads followed by quiet)
  Write volume (rough):              ____ writes/sec sustained peak

READ PROFILE
  Dominant read type:                [ ] Point lookups (single key)
                                     [ ] Range scans (key span)
                                     [ ] Mixed
  Read latency SLA (if any):        ____ms at p99

-------------------------------------------------------------
  B-TREE PATH FOR THIS WORKLOAD
-------------------------------------------------------------
  Where it pays the cost:
    Write-time:   Each insert/update ________________________
                  (page splits, node writes, random I/O to
                  locate correct leaf page)
    Read-time:    ________________________ (root → leaf, fast)
  
  This workload's pain points on B-tree:
    - ___________________________________________
    - ___________________________________________

-------------------------------------------------------------
  LSM-TREE PATH FOR THIS WORKLOAD
-------------------------------------------------------------
  Where it pays the cost:
    Write-time:   WAL append + memtable insert (cheap)
                  Compaction: ____________________ (deferred)
    Read-time:    Check memtable, then ____ SSTable levels,
                  bloom filters skip ____% of files (estimate)
  
  Three amplifications for this workload:
    Write amplification:  HIGH / MEDIUM / LOW — because ____
    Read amplification:   HIGH / MEDIUM / LOW — because ____
    Space amplification:  HIGH / MEDIUM / LOW — because ____

  This workload's pain points on LSM:
    - ___________________________________________
    - ___________________________________________

-------------------------------------------------------------
  JUSTIFIED CHOICE
-------------------------------------------------------------
  Engine family chosen:   [ ] B-tree   [ ] LSM   [ ] Need more info
  
  One-sentence justification:
  ________________________________________________________________
  ________________________________________________________________

  The amplification I am accepting:
  ________________________________________________________________

  What I would monitor in production to confirm the choice was right:
  ________________________________________________________________
=============================================================
```

---

## Pitfalls

**Pitfall 1: Choosing LSM because "writes are faster" without checking the read pattern.**
The tell: the team switches to an LSM-backed engine to solve a write-bottleneck problem, only to find that the application also runs frequent range scans — and those scans become noticeably slower and more variable.
Fix: before any engine selection, characterize the full access pattern, not just the write path. Write throughput improvement does not come for free; it is borrowed from reads and compaction budget. If a significant fraction of your traffic is range-heavy, measure read latency before committing.

**Pitfall 2: Ignoring compaction I/O during capacity planning.**
The tell: the system runs fine under normal load but becomes IO-saturated when write volume spikes, or latency degrades in periodic bursts that correlate with compaction events.
Fix: compaction is not background noise — it competes directly with foreground reads and writes for disk I/O bandwidth. When planning disk throughput and IOPS for an LSM-backed system, budget explicitly for compaction. Treat compaction I/O as a first-class citizen in your capacity model, not a residual.

**Pitfall 3: Assuming bloom filters eliminate read amplification for range scans.**
The tell: someone explains that "bloom filters make LSM reads fast" in a context where the queries are range scans, not point lookups. Or a benchmark shows unexpectedly slow range query performance on a system the team assumed was "read-optimized because of bloom filters."
Fix: bloom filters answer a per-key "definitely not present" question. A range scan must touch every SSTable that might overlap the range regardless of bloom filters. For range-heavy workloads, leveled compaction (which minimizes the number of SSTable files whose key ranges overlap a given range) matters far more than bloom filters.

**Pitfall 4: Forgetting that tombstones occupy space and affect reads until compaction runs.**
The tell: a bulk-delete operation appears to "complete instantly" because the writes are fast, but disk usage does not drop. Worse, subsequent reads over the deleted key range are slower than expected because the engine still encounters tombstones.
Fix: a delete in an LSM engine is a write, not a reclamation. Disk space is only freed after compaction runs over the affected SSTables and merges away the tombstones. If you are deleting large swaths of data, explicitly account for when compaction will reclaim the space, and understand that reads over that range carry extra cost until it does.

**Pitfall 5: Treating write throughput as "free" because the hot write path is cheap.**
The tell: an application sustains excellent write throughput numbers in benchmarks, then in production the system develops intermittent latency spikes, increased disk utilization, and occasional write stalls. The team is surprised because "writes are supposed to be fast."
Fix: the cheap write path only defers cost — it does not eliminate it. Compaction runs in the background, consuming CPU and I/O. If write rates consistently outpace compaction throughput, the number of SSTables grows unboundedly, read amplification climbs, and eventually the engine may throttle or stall new writes to let compaction catch up. Write throughput has a sustainable ceiling set by compaction capacity. Know your engine's compaction throughput limits and monitor the SSTable file count and compaction backlog in production.

**Pitfall 6: Conflating "LSM-backed" with a specific engine's behavior.**
The tell: someone reads that "LSM engines are fast for writes" and expects all LSM-backed systems to behave identically, then is confused when two systems with superficially similar internals have dramatically different performance profiles under the same workload.
Fix: compaction strategy, bloom filter configuration, SSTable size, level count, and dozens of other parameters vary widely between LSM implementations and are often tunable within a single engine. "LSM-backed" tells you the broad write/read tradeoff shape; the specific amplification numbers depend on configuration and engine. Always consult the documentation of the specific system, not the abstract model.

---

## Terms used

- **LSM-tree (log-structured merge-tree)**: a write-optimized storage structure that appends writes to an in-memory sorted buffer, flushes it to immutable sorted files on disk, and uses background compaction to merge those files over time.

- **Memtable**: the in-memory, sorted data structure where writes land first. Maintained in sorted order (commonly a skip list or balanced tree) so it can be flushed to an SSTable in a single sequential pass. Backed by the WAL for crash durability.

- **SSTable (Sorted String Table)**: an immutable, sorted on-disk file produced when a memtable is flushed. Once written, never modified. Contains a sorted sequence of key-value pairs plus an index and (usually) a bloom filter for that file.

- **Compaction**: the background process that reads multiple SSTables, merges their contents, discards superseded versions and tombstoned keys, and produces new, cleaner SSTables. Compaction reclaims space and bounds read amplification at the cost of additional I/O.

- **Tombstone**: a special entry written to the memtable (and eventually an SSTable) to record a deletion. Because SSTables are immutable, you cannot remove a key from an old file — you write a tombstone that supersedes it. The tombstone and the original entry both consume space until compaction merges them away.

- **Read amplification**: the number of distinct files (or I/O operations) an engine must consult to answer a single point lookup. High read amplification means a lookup must check many SSTables; low means it typically finds the key quickly (in the memtable or the first few files).

- **Write amplification**: the ratio of physical bytes written to logical bytes written by the application. Compaction rewrites data multiple times, so the same logical write may result in 5x, 10x, or more physical writes over the data's lifetime.

- **Space amplification**: the ratio of bytes on disk to bytes of live logical data. Superseded versions, tombstones, and duplicate entries across SSTable levels all contribute to space amplification. It shrinks after compaction runs.

- **Bloom filter**: a compact, probabilistic data structure associated with each SSTable. Answers "is this key definitely NOT in this file?" — a "no" is guaranteed correct (no false negatives), allowing the file to be skipped entirely. A "yes" may be a false positive (requiring a file read that finds nothing), but false positives are rare and tunable by filter size.

- **Write-ahead log (WAL)**: a sequential append-only log written to durable storage before any change is applied to the memtable's in-memory state. Ensures that if the process crashes, writes acknowledged to the caller can be replayed from the WAL on restart.

- **B-tree**: the write-synchronous alternative: each write is filed immediately into the correct sorted position in the index structure. Reads are fast because data is always organized; writes pay the organization cost in real time. Covered in rung 3.

---

## Going deeper

**Read:**
- The documentation for any LSM-backed storage system you use will describe its compaction strategy by name (size-tiered, leveled, tiered+leveled hybrid, etc.). Look it up. Understanding which compaction strategy your engine defaults to tells you which amplification it is optimizing against.
- For a rigorous treatment of the three-amplification framework, search for "RUM conjecture" — it formalizes the idea that Read, Update (write), and Memory/space amplification form a tradeoff triangle.

**Practice:**
- Take the workload comparison artifact you filled in. Now flip it: describe a different workload for the same system where your choice would be reversed. What would the write:read ratio and access pattern need to look like for the other engine to be the correct pick?
- If you have access to an LSM-backed system (a key-value store, a time-series database, a column store), look for a command or configuration option that exposes the current compaction backlog, SSTable count by level, or bloom filter false-positive rate. Observe it under load.
- Find one system you use daily and identify whether it is B-tree-backed or LSM-backed by checking its documentation. Write one sentence stating where it pays its cost.

**Bridge to rung 5:**
You now understand two storage structures and where each pays its cost. Rung 5 moves up a layer to ask: once data is on disk in one of these structures, how does the database engine decide *which* structure (or which path through it) to use when answering a query? That decision is the query planner. Reading a query plan (EXPLAIN output) is the skill that makes your storage-layer knowledge actionable: you will be able to look at a plan and ask "is this scan justified given that this table is on an LSM-backed engine with a write-heavy pattern?" rather than reading plan costs in isolation.
