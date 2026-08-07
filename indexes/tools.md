---
title: Index Architecture — Tools
type: note
status: canonical
created: 2026-07-24
tags:
  - type/note
  - topic/data-structures
  - topic/databases
  - topic/tooling
---

# Index Architecture: Tools

> The staff engineer's instrument panel for reasoning about what an index is actually doing on disk — which structure got chosen, how many pages it touched, how bloated it is, and why the planner ignored the index you built.

You cannot fix what you cannot see. The single hardest thing about index work is that the interesting behavior — page fetches, splits, compaction, Bloom-filter rejection — happens two or three layers below the SQL you typed, inside the buffer pool and the storage engine (see [overview.md](./overview.md) for where those layers sit). The instruments below are how you make that invisible machinery legible. A staff engineer does not "look at the query and think hard." They pull the plan, read the counters, and let the numbers tell them which of the two families — ordered or hash — the engine actually used and what it cost.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `EXPLAIN` / `EXPLAIN (ANALYZE, BUFFERS)` | Which access path did the planner pick, and what did it actually cost in pages and rows? | First move on any "this query is slow" report |
| Index usage stats (`pg_stat_user_indexes`, MySQL `sys` schema) | Is this index ever used, and how selectively? | Index audits, deciding what to drop, capacity planning |
| Cache-hit stats (`pg_statio_*`, `pg_buffercache`) | Are index pages coming from RAM or from disk? | When the plan looks right but latency is still bad |
| Planner statistics (`pg_stats`: `n_distinct`, MCV list, histogram, `correlation`) | Does the planner believe the truth about your data distribution? | When the planner "should" use the index but won't |
| Structure inspectors (`pageinspect`, `pgstatindex`, Lucene Luke, `sst_dump`) | What does the index look like physically — depth, bloat, fragmentation, segment count? | Deep dives on a specific suspect index |
| Storage-engine logs & counters (RocksDB `LOG` + statistics, `SHOW ENGINE INNODB STATUS`) | What is the write/compaction/latch machinery doing over time? | LSM write stalls, latch contention, background-work problems |
| Slow-query / auto-explain capture | Which queries in production are quietly doing seq scans? | Continuous hygiene, catching regressions you never ran by hand |

## Core tools, deeply

### EXPLAIN and EXPLAIN ANALYZE — the plan is the ground truth

**What it is.** `EXPLAIN` prints the physical plan the optimizer chose without running it; `EXPLAIN ANALYZE` runs the query and annotates each node with actual row counts and timings. In PostgreSQL, adding the `BUFFERS` option layers in the number of shared/local buffer pages hit, read, and dirtied per node. MySQL exposes the same idea through `EXPLAIN` and, on recent versions, `EXPLAIN ANALYZE` and `EXPLAIN FORMAT=JSON`.

**How a staff engineer actually uses it.** The tutorial reads the top-line cost. You do not. You read three things in order. First, the **node type** — `Index Scan`, `Index Only Scan`, `Bitmap Heap Scan`, or the dreaded `Seq Scan` — because that tells you which family the planner reached for and whether it decided to touch the heap at all (the distinction that [query-planner.md](./query-planner.md) is built around). Second, the **estimated-vs-actual row gap**: if the planner expected 12 rows and got 1.2 million, this is not an index problem, it is a *statistics* problem, and no index you add will rescue a planner estimating blind. Third, with `BUFFERS`, the **shared read count** — the number of pages fetched from disk. A "fast-looking" index scan that reads 40,000 buffers is telling you the index is uncorrelated with heap order and every leaf pointer became a random heap-page fetch.

**One power move.** Run `EXPLAIN (ANALYZE, BUFFERS)` and compare *actual rows* at the index node against *actual rows* at the node above it. A large drop means the index returned far more candidate rows than survived the filter — your index leads on the wrong column, and you are paying to fetch-then-discard. That single ratio tells you to reorder a composite index long before you touch DDL.

**Its blind spot.** `EXPLAIN` without `ANALYZE` is the planner's *opinion*, not reality — it will confidently show an index scan whose cost estimate rests on stale statistics. And even `ANALYZE` measures *this* execution: it cannot tell you the plan flips under a different bound parameter (parameter-sensitive plans), or that the numbers came entirely from a warm cache and will collapse on a cold one.

### Index usage & selectivity counters

**What it is.** Cumulative per-index counters the engine maintains for free. In PostgreSQL, `pg_stat_user_indexes` gives you `idx_scan` (how many times the index was chosen), `idx_tup_read` (leaf entries returned), and `idx_tup_fetch` (heap rows fetched through it). MySQL surfaces equivalents through `performance_schema` and the `sys` schema (unused-index and redundant-index helper views).

**How a staff engineer actually uses it.** You treat `idx_scan = 0` on a long-lived database as a firing offense: that index is pure write-amplification and bloat, updated on every insert and never read. But the subtler read is `idx_tup_read` vs `idx_tup_fetch` — a large gap means the index is selective at the leaf but the heap fetches are being wasted (rows filtered after fetch, or an index that should be covering but isn't). You use these counters to build a real **index audit**: rank by scans-per-write, kill the freeloaders, and promote near-covering indexes to index-only scans by adding the one missing column.

**One power move.** Snapshot `idx_scan` for every index, wait a full business cycle (a week that includes the month-end report job), snapshot again, and diff. Indexes with zero delta across a *complete* workload cycle are safe to drop; the point-in-time zero you'd get from one glance is a trap because the quarterly job hasn't run yet.

**Its blind spot.** These counters cannot tell you *why* an index is unused — whether it's genuinely redundant, or whether the planner is avoiding it because of bad statistics or a type mismatch that defeats it. Zero scans is a question, not a verdict.

### Cache-hit and buffer instrumentation

**What it is.** The counters that separate "logical" page access from "physical" disk I/O. `pg_statio_user_indexes` splits index block access into `idx_blks_hit` (served from the buffer pool) and `idx_blks_read` (fetched from disk). The `pg_buffercache` extension lets you see, page by page, what is actually resident in the buffer pool right now.

**How a staff engineer actually uses it.** When a plan looks perfect but latency is bad, this is where you go. A B+Tree over a billion rows is only 4–5 levels deep (see [btree.md](./btree.md)), so the upper levels should live permanently in RAM — if `idx_blks_read` is climbing on a hot index, your working set no longer fits the buffer pool and you are paying disk latency on tree descents that should be free. You correlate this against `effective_cache_size`: if the planner thinks there is more cache than there is, it under-costs random I/O and over-picks index scans that thrash.

**One power move.** Use `pg_buffercache` to check what fraction of a specific index's pages are resident *before* drawing conclusions from a benchmark. A "fast" index test that ran entirely warm is lying to you about production, where the first query of the morning hits cold storage.

**Its blind spot.** The buffer-pool hit ratio says nothing about the OS page cache underneath it — a PostgreSQL "disk read" may still be a RAM hit at the kernel layer, so `idx_blks_read` overstates true physical I/O. For device-level truth you drop to OS tools.

### Planner statistics inspection

**What it is.** The catalog the optimizer reads to estimate selectivity: in PostgreSQL, the `pg_stats` view exposes `null_frac`, `n_distinct`, `most_common_vals`/`most_common_freqs` (the MCV list), `histogram_bounds`, and — critically for index choice — `correlation`, the measure of how closely physical heap order matches the indexed column's order.

**How a staff engineer actually uses it.** This is the first place you look when the planner *refuses* a "correct" index. The mechanics live in [query-planner.md](./query-planner.md): a low `correlation` value makes the planner expect random heap I/O and inflate the index-scan cost until a seq scan wins. A wrong `n_distinct` (common on skewed or freshly bulk-loaded tables) makes it mis-estimate how many rows a predicate returns. You read these fields and ask: *does the planner believe the truth?* If not, the fix is `ANALYZE` to refresh, or extended statistics (`CREATE STATISTICS`) when two columns are correlated and the planner's independence assumption (`sel_A * sel_B`) is wildly wrong.

**One power move.** When a two-column predicate estimates absurdly low, check whether the columns are correlated (e.g. `city` and `zip`). The planner multiplies their selectivities assuming independence; correlated columns break that, and multi-column extended statistics is the targeted fix — far better than the blunt instrument of forcing a plan.

**Its blind spot.** Statistics are a *sample*, refreshed only by `ANALYZE`/autovacuum. Right after a bulk load, a partition swap, or a big delete they can be arbitrarily stale, and nothing in the plan warns you — the planner presents a confident cost built on a snapshot of a table that no longer exists.

### Physical structure inspectors

**What it is.** Tools that crack open the index file itself. PostgreSQL's `pageinspect` extension reads raw B-Tree pages (page-level stats, per-item tuples, page headers); `pgstattuple`/`pgstatindex` report bloat and leaf density. For LSM stores, RocksDB/LevelDB ship `sst_dump` and `ldb` to inspect SSTable contents, key ranges, and per-level layout. For inverted indexes, Lucene's Luke inspects segments, terms, and posting lists (the machinery in [inverted-index.md](./inverted-index.md)).

**How a staff engineer actually uses it.** You reach here for a *named suspect*, not a fishing trip. When an index that should be tiny is huge, `pgstatindex` tells you the leaf density — a B+Tree that is 40% dead space after a churn-heavy workload needs a `REINDEX`, not a new index. When an LSM read is slow, `sst_dump` and the per-level file counts tell you whether one key range is spread across dozens of overlapping L0 files (a read-amplification problem, per [lsm.md](./lsm.md)) that compaction has not caught up on.

**One power move.** Before blaming query logic for slow point-lookups on an LSM store, check the Bloom-filter effectiveness counters (RocksDB exposes filter-useful vs filter-checked metrics). A filter that is rarely rejecting means your point-lookups are paying full data-block reads per SSTable — the fix is bits-per-key tuning, not query rewriting.

**Its blind spot.** These tools show a *static snapshot* of structure. They cannot show the dynamic behavior — the split storm, the latch wait, the compaction that ran at 3am — that produced that structure. For that you need the engine's time-series logs.

### Storage-engine logs and live counters

**What it is.** The engine's own running commentary. RocksDB writes a `LOG` file with periodic compaction-stats tables (files per level, read/write GB, seconds in compaction) and exposes a statistics object queryable via properties. InnoDB's `SHOW ENGINE INNODB STATUS` dumps buffer-pool state, row-operation rates, and latch/semaphore waits; `pg_locks` shows lock contention and, joined with activity views, who is waiting on whom.

**How a staff engineer actually uses it.** This is the instrument for *write-path* and *concurrency* pathologies that no single query plan reveals. An LSM write stall shows up as growing compaction debt in the RocksDB `LOG` long before it shows up as user-visible latency. Latch contention on the B+Tree root (the crabbing machinery in [concurrency.md](./concurrency.md)) shows up as semaphore waits in the InnoDB status dump. You read these as *rates and trends*, not snapshots.

**One power move.** When write latency is spiky rather than steadily bad, plot Level-0 file count over time from the RocksDB `LOG`. Sawtooth spikes that touch the write-stall threshold explain the p99 tail exactly — the flushes are outrunning compaction, and the fix is compaction-thread or trigger tuning, never index redesign.

**Its blind spot.** These logs are engine-internal and coarse. They tell you the storage layer is unhappy but rarely which *query* or *tenant* caused it — you join them back to the slow-query log to attribute the load.

## Choosing under pressure

**"A specific query is slow."** `EXPLAIN (ANALYZE, BUFFERS)` first, every time. Read node type, then estimated-vs-actual rows, then buffers read. This one command resolves the majority of index incidents before you touch anything else.

**"The planner won't use the index I built."** Skip the plan-forcing reflex. Go straight to `pg_stats` for that column — check `n_distinct` and `correlation`, then run `ANALYZE` and re-plan. Nine times in ten the statistics are stale or the column is uncorrelated with heap order, and the "fix" of forcing the plan just hides a broken cost model.

**"Everything is slow, not one query."** This is a systemic resource problem, not a plan problem. Go to cache-hit stats (`pg_statio_*`, buffer-pool residency) and the engine status dump. You are looking for a working set that outgrew RAM, a compaction backlog, or latch contention — none of which live in an individual `EXPLAIN`.

**"Writes are slow or spiky."** Ignore the read path entirely. On a B-Tree engine, look for split/latch contention in the engine status; on an LSM engine, look at compaction debt and L0 file counts in the `LOG`. The write path (see [btree.md](./btree.md) and [lsm.md](./lsm.md)) fails differently from the read path and its instruments live in different places.

## Setup that pays rent

The staff move is that the incident is not the time to start instrumenting. You wire these up *before* you need them, so that when the page fires you are reading data instead of installing extensions on a hot production box.

- **Turn on slow-query capture with plans.** Enable the slow-query log (and in PostgreSQL, `auto_explain` to log the actual plan of slow statements, plus logging of queries that used no index). This is the difference between "we noticed the seq scan when a customer complained" and "the seq scan logged itself the first time it ran." You want the plan captured at the moment of slowness, not reconstructed later against different statistics.

- **Install the inspection extensions on day one.** `pageinspect`, `pgstattuple`, `pg_buffercache`, `pg_stat_statements` — get them into the base image now. During an incident you do not want to be asking whether you can `CREATE EXTENSION` on the primary under load.

- **Keep autovacuum and statistics healthy and monitored.** Most "the planner went insane overnight" incidents are stale statistics after a bulk change. Alert on autovacuum falling behind and on tables with a high dead-tuple ratio, so the planner is always reasoning about a table that resembles reality.

- **Baseline the index-audit counters.** Periodically snapshot `pg_stat_user_indexes` (or the MySQL equivalents) into a history table. Without a baseline you cannot tell a genuinely-unused index from one whose quarterly workload has not run yet — and you cannot prove a regression when scan counts shift after a deploy.

- **Instrument the storage engine's time series.** Ship the RocksDB `LOG` compaction stats or InnoDB status counters into your metrics system so L0 file count, compaction debt, and buffer-pool hit ratio are graphed continuously. Write-path pathologies are trend problems; a single snapshot during the incident tells you almost nothing.

## See also

- [debug.md](./debug.md) — the staff-level debugging playbook for this domain; the instruments here feed the triage sequence there
- [overview.md](./overview.md) — the domain's concepts and vocabulary (this guide has no `concepts.md`; `overview.md` is its terminology anchor)
- [query-planner.md](./query-planner.md) — how selectivity, cost, and statistics drive the access-path choice you read off `EXPLAIN`
- [../database-internals/_index.md](../database-internals/_index.md) — the broader storage-engine context these indexes live inside
- [../query-optimization/_index.md](../query-optimization/_index.md) — turning plan-reading into query rewrites
- [../data-structures-algorithms/_index.md](../data-structures-algorithms/_index.md) — the trees, hashes, and skip lists underneath all of it
