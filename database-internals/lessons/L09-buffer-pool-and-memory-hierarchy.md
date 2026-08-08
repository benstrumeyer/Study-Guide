# The Buffer Pool and Memory Hierarchy

> **The database's entire performance story is a RAM story**: every query, every index, every join is ultimately a race to keep the hot pages in memory so the disk stays quiet.

**Tier:** Expert  ·  **Lesson handle:** A read of cache-hit and I/O statistics for a workload, a verdict on memory-bound vs I/O-bound with reasoning, one operation that spills (or would spill) to disk identified, and two sentences on how the WAL ordering rule constrains dirty-page flushing.

---

## Intuition

Picture a professional chef in a busy kitchen. She has a countertop — finite, maybe six square feet — and behind her stretches a walk-in pantry stocked floor to ceiling with every ingredient she could ever need. The countertop is her working surface. When she reaches for an onion it is already there, within arm's length, because she pulled the whole bag out at the start of the prep shift. When a customer orders the lamb, she does not walk to the pantry for every single herb. The herbs are on the counter. She is fast.

Now imagine the counter shrinks to the size of a cutting board. Now she is jogging to the pantry every ninety seconds. The customers notice. The food is the same quality, the recipes are unchanged, the stove works fine — but every dish is late because she cannot stop making pantry trips.

That is your database without a healthy buffer pool.

The buffer pool (also called the page cache) is the countertop. It is a region of RAM the database engine controls directly, and it holds the pages — those fixed-size blocks from rung 1 — that have been recently read from disk. When a query touches a row, the engine first checks: is this page already on the counter? If yes, it reads it in nanoseconds. If no, it makes a pantry trip: it issues a disk read, which even on a fast NVMe drive is thousands of times slower than a RAM access, loads the page into the pool, and then hands the data to the query.

The single number that summarizes whether your countertop is big enough is the hit ratio: the fraction of page requests that were served from the pool without a disk read. A hit ratio in the high nineties means nearly everything the workload needs is already in RAM. A hit ratio in the seventies or eighties means the engine is making constant pantry trips and your bottleneck is not slow queries, not bad indexes, not the network — it is the I/O subsystem being overwhelmed. No single query fix will save you. You need a bigger counter.

The rest of this lesson is about understanding exactly what fills that counter, what forces pages off it, what the operating rules are for writing modified pages back to disk, and how to read the signals your engine emits when things go wrong.

---

## What's actually happening

### The buffer pool as a managed cache

When the database engine starts, it carves out a configured region of RAM — call it `shared_buffers` in PostgreSQL, `innodb_buffer_pool_size` in MySQL/InnoDB, or the buffer pool in SQL Server — and treats this region as its own territory, independent of the operating system's general file cache. Every page the engine reads from a data file lands in this pool. Every page a query modifies is modified in the pool first, in memory, not on disk. The on-disk version of a modified page lags behind until the engine decides to flush it.

This is the fundamental contract: the buffer pool is the authoritative version of any page that has been recently touched. Disk is the slow, durable backup.

Pages are identified by a combination of file identifier and block number. The pool maintains a table that maps those identifiers to the slot in RAM where the page currently lives. When a query needs a page, the engine does a lookup in this table in microseconds. Hit: return a pointer to the in-memory copy. Miss: find a free slot (or evict an existing page to make one), read from disk, register the mapping, return the pointer.

### Eviction and the LRU family

The pool has a finite number of slots. When every slot is occupied and a new page needs to be loaded, the engine must evict something — pick an existing page to throw out, or flush it back to disk if it has been modified, then reuse that slot.

The simplest eviction policy is pure LRU: least recently used. Track a timestamp for every page access and always evict the page with the oldest access time. This works well for workloads where recent access predicts future access — which is most OLTP workloads. Frequently accessed "hot" pages keep getting touched, keep refreshing their timestamp, and never fall to the bottom of the eviction queue.

Real engines complicate this in useful ways. PostgreSQL's clock-sweep algorithm is a lightweight approximation of LRU that avoids the cost of a strict sorted structure. InnoDB splits the pool into a "young" sublist and an "old" sublist, moving a page to young only after it has been accessed twice within a short window — this prevents a single large scan from flushing all hot pages out of the pool in one sweep (the "scan pollution" problem). SQL Server uses a clock-based algorithm with second-chance bits.

The specific policy matters less than the intuition: the engine is making probabilistic bets about which pages will be needed again. Workloads with strong temporal locality (the same rows queried repeatedly over time) reward a warm pool heavily. Workloads that scan different data constantly — large analytics queries touching millions of rows — warm the pool for that scan but do little for the next query.

### The hit ratio and the memory-bound / I/O-bound divide

Hit ratio = (page requests served from pool) / (total page requests). This is the most diagnostic single number in buffer pool analysis.

When hit ratio is very high — say 99% — the workload is memory-bound. This sounds bad but it is actually the desirable regime. Memory-bound means CPU and RAM are the limiting resource, and both are fast and cheap to scale. Queries execute quickly because they do not wait for disk.

When hit ratio drops — say to 85% or 70% — the workload is I/O-bound. Every percent drop in hit ratio represents an increasing flood of disk reads. At 85% hit ratio, one in six page requests goes to disk. At 70%, nearly one in three. Disk I/O latency is orders of magnitude higher than RAM latency. The queries slow down. The connection wait queues grow. The application responds sluggishly. And crucially, adding an index or rewriting a query may not help at all if the real problem is that the pool is too small to hold the working set for the current load.

The working set is the set of pages a workload actually touches over its natural cycle. If your working set is 40 GB and your buffer pool is 8 GB, you will have constant eviction churn: pages loaded for one query pushed out before a subsequent query can reuse them, triggering yet more disk reads. No query optimization changes this arithmetic.

This is why reading the hit ratio before tuning anything else is so important. It tells you whether you are in a regime where query and index work pays off (I/O-bound with a fixable cause — maybe a missing index that inflates pages touched) or whether the entire workload is bottlenecked on raw memory capacity (I/O-bound due to working-set overflow — and the fix is RAM or a smaller working set, not index tweaks).

### Convergence: the whole ladder lives here

The buffer pool is where every rung of this ladder intersects.

Rung 1 established that databases read pages, not rows. The buffer pool caches pages. Every claim made since rung 1 about I/O cost is ultimately a claim about whether the needed pages are in the pool or not.

Rungs 2–4 built indexes — B-trees and LSM-trees — as structures that reduce how many pages a query must touch. An index scan on a narrow B-tree might touch five pages to answer a query; a full scan might touch fifty thousand. Those five pages fit easily in the pool and stay hot. Fifty thousand pages loaded for a scan push warm pages out, degrading hit ratio for subsequent queries. Good indexes do not just make individual queries faster; they protect the buffer pool from being overwhelmed.

Rungs 5–6 covered the query planner. The planner's cost estimates are partly estimates of I/O cost, which is partly an estimate of which pages will already be in the pool (though most planners simplify this). When the planner picks a hash join over a nested loop, or a sequential scan over an index scan, it is making a prediction about how many pages need to be read. A wrong prediction — caused by stale statistics, correlated columns, or data skew — means more pages get touched than expected, which means more eviction pressure.

Rung 7 introduced the WAL. The WAL interacts with the buffer pool through a rule so important it has its own name.

### The WAL ordering rule

When a transaction modifies a page — inserting a row, updating a field, deleting a record — the modification happens in memory, in the buffer pool. The page is now dirty: its in-memory content differs from its on-disk content. At some point that page must be written to the data file. The question is: when can that write happen?

The WAL ordering rule states: a dirty page cannot be written to its data file until the log record describing that modification is already durable on disk.

Write the log record first. Always. Without exception.

The reason is crash recovery. If the engine flushes a dirty page to disk before flushing its log record, and then crashes, the on-disk data file contains a change that has no corresponding log entry. Recovery cannot undo or redo this change — it does not know it happened. The database is now in an inconsistent state that no log replay can fix.

When the log record is written first and durably, crash recovery works cleanly: replay the log forward from the last checkpoint, re-applying any changes whose dirty pages had not yet been flushed to disk. The data file may lag behind; the log never does.

This rule creates a coupling between the buffer pool and the WAL. The buffer pool cannot freely evict dirty pages whenever it wants. It must first confirm, for each dirty page it wants to flush, that the corresponding log record is already on durable storage. In practice, the engine tracks for each dirty page the log sequence number (LSN) of the most recent change to that page — the "page LSN." When the pool needs to evict that page, it checks whether the WAL has been flushed at least to that LSN. If not, it must flush the WAL first, then flush the page.

This is why a sudden memory crunch — the pool needing to evict many dirty pages quickly — can cause WAL write spikes that look unrelated to any single query. They are caused by the buffer pool's eviction logic forcing WAL flushes ahead of dirty page writes.

### Checkpoints: forcing dirty pages out on a schedule

If the engine only wrote dirty pages to disk when forced by eviction, crash recovery after a power failure might have to replay the entire WAL history from the beginning of time. That is impractical. The solution is the checkpoint.

A checkpoint is a periodic operation in which the engine systematically flushes all currently dirty pages to their data files, then writes a checkpoint record to the WAL saying "as of this point, all dirty pages are clean." After a checkpoint completes, crash recovery only needs to replay the WAL from that checkpoint forward — not from the beginning.

Checkpoints interact with the buffer pool in a specific way: during a checkpoint, a background process iterates over dirty pages in the pool and writes them to disk, subject to the WAL ordering rule. This is I/O-intensive. On a busy system with a large buffer pool and a high write rate, checkpoints generate significant disk write activity that has nothing to do with the current queries. The write I/O the application sees spikes, latency increases, and the cause is invisible to any single query's EXPLAIN output.

This is one of the most commonly misdiagnosed performance problems. A developer runs EXPLAIN ANALYZE on a slow query, sees it looks efficient, and is baffled by the latency. The latency is checkpoint I/O washing over the disk subsystem. The fix is not a query fix; it is checkpoint tuning: spreading checkpoint I/O over a longer window (checkpoint_completion_target in PostgreSQL, for instance), tuning checkpoint frequency, or upgrading I/O capacity.

Checkpoints also explain a phenomenon on busy write-heavy systems: the buffer pool's dirty page count oscillates. It climbs as transactions modify pages, then drops sharply as a checkpoint flushes them. This oscillation is normal and expected. An abnormal pattern is when dirty pages accumulate faster than checkpoints can drain them, which signals that write throughput is exceeding the I/O subsystem's capacity.

### The other memory pool: working memory for sorts and hash joins

The buffer pool is not the only memory pool the engine manages. Every query that performs a sort or a hash join needs a scratch-pad region of RAM to build its intermediate data structures. This is working memory — called work_mem in PostgreSQL, sort_buffer_size / join_buffer_size in MySQL, and various analogues elsewhere.

When a sort or hash operation fits within its working memory budget, it executes entirely in RAM: the engine builds the sorted run or hash table, returns the result, frees the memory. Fast.

When the operation exceeds its working memory budget, it spills to disk. The engine writes sorted runs of rows to temporary files on disk, then merges those runs using disk I/O to produce the final sorted output. This is an order of magnitude slower than an in-memory sort. A plan that looks like it does a simple sort suddenly involves substantial disk I/O that does not appear in the plan's cost estimate at the page level — it shows up as temp file writes in PostgreSQL's EXPLAIN (ANALYZE, BUFFERS) output, or equivalent signals in other engines.

Spills are important for two reasons. First, they turn operations that should be memory-bound into operations that are I/O-bound, unexpectedly. A hash join on two large tables with insufficient work_mem can spill gigabytes to disk and run ten times slower than expected. Second, spills interact with the buffer pool because the temporary files written during a spill contend for the same disk I/O bandwidth that the buffer pool needs for eviction and checkpoint writes. Heavy spill activity under load can degrade hit ratio indirectly by saturating I/O.

Reading spill activity is therefore part of diagnosing a workload's memory posture. A query with good hit ratio overall but heavy spill-to-disk is still I/O-bound — just in a different layer.

### Connection memory and pool sizing pressure

This is a preview of rung 10, but it deserves mention here because it creates a sizing constraint.

Each database connection (a live server process or thread) occupies memory beyond just its share of working memory: stack space, per-connection caches, authentication state, and the overhead of the connection structure itself. On PostgreSQL, each connection is a separate OS process, and the per-process overhead is non-trivial. On MySQL, connections are threads, lighter but still significant in aggregate.

If you have three hundred active connections and each requires some baseline memory plus potentially work_mem during active queries, the total memory consumed by connections alone can crowd out the buffer pool. The buffer pool's configured size becomes its ceiling only if there is enough physical RAM left after connections, working memory, the OS, and other processes have taken their share. In practice, many systems are RAM-constrained not by workload data volume but by connection count. This is why connection pooling is not just a concurrency convenience — it is a memory management tool, and it is the subject of rung 10.

### Diagnosing a thrashing pool

A thrashing pool is one where eviction is so frequent that pages loaded for one query are evicted before the next query can reuse them, producing a self-defeating cycle of disk reads.

The signals:

**Collapsing hit ratio.** The most direct signal. If hit ratio was 99% during normal load and drops to 88% when load increases, the pool is too small for the larger working set.

**Eviction storms.** Some engines expose eviction rate as a metric — pages evicted per second. A spike in eviction rate under load, coinciding with increased disk read I/O, is a thrashing signature.

**Checkpoint I/O spikes.** If dirty-page write throughput spikes periodically and correlates with latency increases across all queries, you are seeing checkpoint pressure. The fix is not query-level; it is checkpoint or I/O configuration.

**Elevated temp file writes.** PostgreSQL's pg_stat_statements and session-level EXPLAIN (ANALYZE, BUFFERS) expose temp_blks_written. A non-zero and growing value means spill-to-disk is occurring. In MySQL, Created_tmp_disk_tables and Sort_merge_passes are analogous signals.

**High read I/O at the OS level.** Cross-reference database-level hit ratio with OS-level disk utilization (iostat, or equivalent). If the database reports poor hit ratio and the OS shows a disk near saturation on reads, the diagnosis is confirmed: the workload is I/O-bound due to buffer pool pressure.

Identifying the root cause requires distinguishing among several scenarios:

- **Working set simply exceeds pool size.** The fix is more RAM or reducing the working set (better indexes that touch fewer pages, archiving old data, partitioning).
- **Scan pollution.** A large full-table scan evicts hot pages. The fix may be a smarter eviction policy (InnoDB's old/young split already handles this), a covering index that avoids the scan, or query scheduling to run large scans off-peak.
- **Checkpoint-driven write pressure.** Not a hit-ratio problem but a write I/O problem. The fix is checkpoint tuning or I/O upgrade.
- **Spill-to-disk from work_mem exhaustion.** The fix is increasing work_mem (carefully — it multiplies by active queries and can crowd out the buffer pool), or rewriting queries to reduce sort/hash working set size.
- **Connection count crowding out pool.** Reduce connections via pooling. Covered in rung 10.

```mermaid
flowchart TD
    A["Hit ratio below ~95% and falling under load"] --> B{"Elevated buffers_checkpoint /<br/>checkpoint I/O spikes?"}
    B -- Yes --> C["Checkpoint-driven write pressure.<br/>Tune checkpoint spread or upgrade I/O."]
    B -- No --> D{"Sort/hash nodes show<br/>temp_blks_written > 0?"}
    D -- Yes --> E["Spill-to-disk from work_mem exhaustion.<br/>Raise work_mem or shrink the operation."]
    D -- No --> F{"Recent full-table scan or<br/>large sequential scan?"}
    F -- Yes --> G["Scan pollution.<br/>Add a covering index or schedule off-peak."]
    F -- No --> H{"Connections × per-connection memory<br/>crowding out the pool?"}
    H -- Yes --> I["Connection count crowding.<br/>Add or tighten connection pooling."]
    H -- No --> J["Working set exceeds pool size.<br/>Add RAM or shrink the working set."]
```

*A decision path through the five thrashing causes described above — each branch points at a different lever, and only one of them is "add more RAM."*

---

## The workflow (copy this)

Follow these steps in order when diagnosing a workload's memory and I/O posture.

1. **Pull the hit ratio.** Query your engine's system statistics for buffer pool hit ratio. In PostgreSQL: `SELECT blks_hit / NULLIF(blks_hit + blks_read, 0)::float AS hit_ratio FROM pg_stat_database WHERE datname = current_database();`. In MySQL/InnoDB: use the Innodb_buffer_pool_read_requests and Innodb_buffer_pool_reads status variables (hit ratio = 1 - reads / read_requests). Establish a baseline and note whether it has changed recently.

2. **Classify the regime.** If hit ratio is consistently above 99%, the workload is memory-bound and query/index work is the appropriate lever. If hit ratio is below 95% and falling under load, the workload is I/O-bound. Note the number and the trend.

3. **Check for spill-to-disk.** Run a representative slow query with full explain output (EXPLAIN (ANALYZE, BUFFERS) in PostgreSQL; EXPLAIN FORMAT=JSON in MySQL). Look for temp_blks_written, Sort, or Hash nodes with actual memory exceeded. If present, you have identified an operation that spills, and you have your artifact.

4. **Read checkpoint and eviction metrics.** In PostgreSQL, pg_stat_bgwriter exposes checkpoints_timed, checkpoints_req, buffers_checkpoint, and buffers_clean. A high buffers_checkpoint value means checkpoints are doing heavy I/O. buffers_backend (pages written directly by a backend because the cleaner could not keep up) is a red-flag metric indicating the pool is under severe pressure.

5. **Cross-reference with OS I/O stats.** Pull disk utilization over the same window. Confirm whether a database-side hit ratio problem corresponds to real disk saturation.

6. **Identify the root cause category** from the list above (working-set overflow, scan pollution, checkpoint pressure, spill, connection crowding).

7. **Choose the lever.** Increase RAM and raise buffer pool size if working-set overflow is confirmed. Add or fix an index if scan pollution is the cause. Tune checkpoint spread (checkpoint_completion_target) if checkpoint I/O is the cause. Increase or manage work_mem if spill is the cause. Introduce connection pooling if connections are crowding the pool.

8. **Re-measure.** After any change, re-pull step 1 and step 3 under equivalent load. Verify the hit ratio moved in the right direction.

---

## Produce the artifact

Below is the template for your lesson artifact. Fill in real numbers from your engine's statistics view. If you do not have a live system, construct a hypothetical workload based on a system you know well and fill in plausible values with explicit reasoning.

```
=== Buffer Pool / Memory Hierarchy Artifact ===

Workload description:
  System / engine: [PostgreSQL 16 / MySQL 8 / SQL Server / etc.]
  Workload type: [OLTP / analytics / mixed]
  Active connections: [N]
  Configured buffer pool size: [X GB]
  Physical RAM: [Y GB]

--- Hit Ratio ---
  Page requests served from pool (blks_hit or equivalent): [N]
  Page requests requiring disk read (blks_read or equivalent): [N]
  Computed hit ratio: [N / (N + N)] = [X.XX%]

--- Regime Verdict ---
  Classification: [memory-bound / I/O-bound]
  Reasoning: [2-4 sentences explaining what the hit ratio and trend mean
              for this workload, referencing working-set size if known]

--- Spill to Disk ---
  Operation identified: [e.g., "Hash Join on orders × line_items in
                          Q_daily_report.sql, line 47"]
  Evidence: [temp_blks_written = N / Sort_merge_passes = N / etc.]
  Why it spills: [e.g., "hash table for 8M order rows exceeds work_mem
                  setting of 4MB; intermediate results written to temp files"]
  Fix candidate: [e.g., "increase work_mem for this session, or add index
                  to reduce join input size"]

--- WAL Ordering Rule ---
  Sentence 1: A dirty page modified by [describe operation] cannot be
  flushed to the data file until the WAL record for that modification
  is confirmed durable on disk, because [explain crash-recovery reason].

  Sentence 2: This means that when the buffer pool evicts dirty pages under
  memory pressure, it must first trigger a WAL flush to at least the page's
  LSN, which is why [describe the observable effect you saw or would expect
  — e.g., "eviction pressure caused WAL write spikes visible in iostat"].

--- Checkpoint Observations ---
  buffers_checkpoint (or equivalent): [N]
  buffers_backend: [N — if nonzero, flag as red alert]
  Interpretation: [one sentence]
```

---

## Pitfalls

**Pitfall 1: Sizing the buffer pool to nearly all available RAM**
The tell: after raising shared_buffers or innodb_buffer_pool_size to, say, 90% of physical RAM, the system starts swapping, queries involving large sorts become dramatically slower, or the OS reports sustained memory pressure.
Fix: The buffer pool is not the only consumer of RAM. Leave headroom for working memory (work_mem × max concurrent queries is the rough budget), connection overhead, the OS kernel, file system metadata, and any in-process caches. A common starting heuristic for PostgreSQL is 25–40% of RAM for shared_buffers, with the OS page cache handling the rest; InnoDB is typically sized more aggressively because it bypasses the OS cache deliberately.

**Pitfall 2: Ignoring spill-to-disk in query plans**
The tell: EXPLAIN ANALYZE shows a sort or hash node that ran, the query is slow, but the plan "looks fine" — low cost, uses indexes. The developer concludes the query is optimally tuned. Meanwhile, temp_blks_written is in the hundreds of thousands.
Fix: Always include BUFFERS in EXPLAIN output. Sort and hash nodes that spill are a category of I/O overhead completely separate from buffer pool hit ratio, and they are invisible without it. A query with perfect hit ratio can still be I/O-bound through its working memory spill.

**Pitfall 3: Assuming more RAM fixes a bad-index problem**
The tell: hit ratio is 92%, so the decision is made to add 64 GB of RAM and resize the buffer pool. Hit ratio improves to 96% but the slowest queries are still slow, and I/O is still a bottleneck during peak load.
Fix: If poor hit ratio is caused by a missing index that forces full scans touching orders-of-magnitude more pages than necessary, adding RAM expands the pool but does not shrink the working set. A full scan of a 200 GB table will always evict hot pages regardless of pool size, until the scan itself is eliminated. Diagnose whether the problem is working-set-too-large (fix: add memory) or working-set-unnecessarily-large (fix: add the index).

**Pitfall 4: Reading hit ratio during warmup**
The tell: a system was just restarted, the buffer pool is cold (empty), hit ratio is 40%, and the conclusion is that the pool is inadequate. Alarms are raised. Configuration changes are proposed.
Fix: Hit ratio during warmup is meaningless. Every page miss during warmup is a cold-start miss, not a working-set overflow. Wait until the system has been running under representative load long enough that the most-frequently-accessed pages have cycled through the pool at least once — typically minutes to tens of minutes for OLTP, longer for mixed workloads. Measure hit ratio at steady state.

**Pitfall 5: Blaming queries for checkpoint-driven I/O spikes**
The tell: every few minutes, query latency spikes for all queries simultaneously, regardless of their type. EXPLAIN output for individual queries looks fine. Developers chase query-level explanations.
Fix: Periodic cross-all-query latency spikes that do not correlate with a specific query type are almost always checkpoints or log archiving events. Check pg_stat_bgwriter (PostgreSQL) or InnoDB checkpoint metrics. If checkpoints_req is high (meaning checkpoints are being triggered by WAL volume rather than time), tune max_wal_size or the checkpoint completion target to spread I/O. If the I/O subsystem simply cannot keep up with write throughput, that is a capacity problem.

**Pitfall 6: Double-caching with the OS page cache**
The tell: a Linux system running PostgreSQL is configured with a large shared_buffers. Total memory in use (as reported by the OS) is far higher than shared_buffers alone would explain. Or: a database on Windows or macOS is using a file-backed storage engine and you realize you have no idea whether the OS is also caching those data files.
Fix: Many database engines already bypass the OS page cache for their data files using O_DIRECT (InnoDB does this) or platform equivalents. PostgreSQL does not use O_DIRECT by default on most platforms — it relies on the OS cache as a second-level cache for data files that are not in shared_buffers. This double-caching is not always wrong (it provides a second layer for data that fits in the combined RAM), but it means the effective memory available to the database is the total of both caches, and the configured shared_buffers alone does not tell the full story. Understand which caching path your engine uses before blindly sizing the buffer pool.

---

## Terms used

- **Buffer pool / page cache** — the database engine's in-memory region holding recently accessed pages; the authoritative copy of any page currently being modified.

- **Hit ratio** — the fraction of page requests served from the buffer pool without a disk read. Formula: blks_hit / (blks_hit + blks_read). The primary signal distinguishing memory-bound from I/O-bound workloads.

- **Eviction** — the act of removing a page from the buffer pool under memory pressure to free a slot for a new page. If the page being evicted is dirty, it must be written to the data file first (subject to the WAL ordering rule).

- **LRU** — least-recently-used; an eviction policy that tracks recency of access and prefers to evict the page that was accessed longest ago. Real engines use approximations (clock-sweep, generational lists) to avoid the cost of strict LRU.

- **Dirty page** — a page in the buffer pool whose in-memory content has been modified by a transaction but whose corresponding on-disk data file has not yet been updated. Dirty pages must eventually be flushed to disk.

- **WAL ordering rule** — the invariant that a dirty page cannot be written to its data file until the log record describing its modification is already on durable storage. Violation would create an unrecoverable inconsistency after a crash.

- **Checkpoint** — a periodic operation that flushes all currently dirty pages to their data files and writes a record to the WAL marking the flush point. Bounds crash recovery to replaying only the WAL from the checkpoint forward.

- **Working memory (sort/hash memory)** — a per-operation RAM budget allocated for sorts, hash joins, and hash aggregates. Called work_mem in PostgreSQL. If an operation's data exceeds this budget, it spills intermediate results to disk.

- **Spill to disk** — the condition where an in-memory operation (sort, hash join, hash aggregate) overflows its working memory budget and writes intermediate data to temporary files on disk, making the operation I/O-bound.

- **Memory-bound vs I/O-bound** — memory-bound: the workload's limiting resource is CPU and RAM, because nearly all page accesses hit the buffer pool. I/O-bound: the limiting resource is disk throughput or latency, because many page accesses miss the pool and require disk reads (or writes, due to checkpoint or spill activity).

- **Page (block)** — the fixed-size unit of storage and I/O; the database reads and writes pages, not individual rows. All buffer pool operations are in units of pages.

- **Warmup** — the period after a database restart during which the buffer pool fills from cold. Hit ratio during warmup is not representative of steady-state performance.

- **Log sequence number (LSN)** — a monotonically increasing identifier for a position in the WAL. Each dirty page tracks the LSN of its most recent modification; the WAL ordering rule requires the WAL to be flushed to at least this LSN before the page can be evicted.

- **Scan pollution** — the degradation of buffer pool hit ratio caused by a large sequential scan loading many pages into the pool, evicting the hot pages that other queries depend on.

- **Working set** — the set of pages a workload actually accesses over its natural operating cycle. If the working set exceeds buffer pool size, the pool will thrash.

---

## Going deeper

**Read next — to observe this in your engine:**

- PostgreSQL: query `pg_stat_database` for blks_hit and blks_read per database; query `pg_stat_bgwriter` for checkpoint metrics and buffers_backend (a non-zero buffers_backend is a red flag for severe pool pressure). Run `EXPLAIN (ANALYZE, BUFFERS)` on a slow query and look at the Buffers line for actual hit and miss counts at the node level.
- MySQL/InnoDB: `SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool%'` exposes reads, read_requests, pages_dirty, and pages_flushed. `SHOW GLOBAL STATUS LIKE 'Sort_merge_passes'` and `Created_tmp_disk_tables` capture spill signals.
- SQL Server: sys.dm_os_buffer_descriptors and sys.dm_exec_query_stats capture buffer pool and spill telemetry respectively.

**Practice:**

Pull your engine's hit ratio under three conditions: during startup (cold), after 15 minutes of typical load (warming), and under peak load. Compare the three numbers and state what each tells you about the working set relative to pool size. Then run your slowest query with BUFFERS output and identify whether it reads from the pool, from disk, or spills — produce the artifact from this lesson with real numbers.

**Bridge to rung 10:**

Rung 9 has shown that the buffer pool does not live in isolation. It competes for RAM with working memory and connections. A buffer pool sized correctly for data volume can still be starved when hundreds of connections each hold their own memory, or when concurrent hash joins each claim large work_mem allocations. Rung 10 — Connection Pooling and Production Data-Tier Architecture — picks up exactly here: it shows how connection count is itself a memory problem, how pooling modes (session vs transaction) reclaim that memory while introducing their own tradeoffs, and how to synthesize the complete stack — pages, indexes, the planner, the WAL, MVCC, buffer pool, and connections — into a coherent model for designing and diagnosing a production data tier.
