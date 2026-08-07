# Database Internals: Tools

> The staff engineer's instrument panel for the layer beneath your ORM — the tools that turn the engine from a black box into a system you can read, one page-read at a time.

Every tool below answers a question the [concepts ladder](./concepts.md) taught you to ask. The ladder gives you the mental model — pages, indexes, the planner, the WAL, MVCC, the buffer pool — and these instruments let you see which part of that model is actually biting you in production. The staff move is not knowing the tools exist; it is knowing which one to reach for when the pager goes off, and having wired the boring ones up *before* the incident.

A standing caution that the concepts guide also makes: this domain is engine-agnostic on purpose, but the *tools* are not. `EXPLAIN` exists everywhere but its output differs; the view that exposes live sessions is `pg_stat_activity` in PostgreSQL and the `performance_schema` / `SHOW PROCESSLIST` family in MySQL. Where a name below is engine-specific, treat it as an example of a *capability* and confirm the exact name and syntax in your engine's current documentation before you lean on it — defaults and view names shift between releases.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `EXPLAIN` / `EXPLAIN ANALYZE` | How does the planner *intend* to run this query, and how did it *actually* run? | Any single slow query — always your first move |
| Statement digest view (`pg_stat_statements`, MySQL `events_statements_summary`) | Which queries cost the most in aggregate across the whole workload? | "The database is slow" with no single query named |
| Live-session / activity view (`pg_stat_activity`, `SHOW PROCESSLIST`) | What is running *right now*, for how long, and what is it waiting on? | Active incident, stalls, connection storms, lock pileups |
| Slow-query log / auto-explain | Which queries crossed a latency threshold, with their plans, over time? | Intermittent slowness you can't reproduce on demand |
| Table/index stat views (`pg_stat_user_tables`, `pg_stat_user_indexes`) | Is this table getting scanned vs. indexed? Is this index ever used? Is it bloated? | Index audits, dead-tuple/bloat hunts, "why is a scan chosen" |
| Buffer-pool / cache stats (`pg_buffercache`, InnoDB buffer-pool status) | Is this workload memory-bound or I/O-bound? What's hot? | Throughput cliffs, eviction storms, checkpoint spikes |
| Wait-event / performance schema | *What* is the engine blocked on — I/O, a lock, a latch, the WAL? | Any "it's slow but CPU is idle" mystery |
| OS I/O tools (`iostat`, `vmstat`, `pidstat`) | Is the bottleneck below the database, in the disk or the page cache? | Ruling the storage layer in or out |
| Lock / blocking views (`pg_locks`, InnoDB lock waits) | Who holds the lock everyone else is queued behind? | Transactions hanging, deadlock reports, MVCC contention |

## Core tools, deeply

### `EXPLAIN` and `EXPLAIN ANALYZE`

**What it is.** The window into the cost-based planner from [rung 5](./lessons/L05-reading-the-query-plan.md). Plain `EXPLAIN` prints the plan tree with the planner's *estimates*; the `ANALYZE` variant actually runs the query and annotates each node with *actual* rows, loops, and timing.

**How a staff engineer actually uses it.** The tutorial reads the total cost off the top and stops. You do the opposite: you ignore the top number and read the tree from the leaves inward, hunting for the single node where the planner's estimated row count and the actual row count diverge by an order of magnitude. That one gap is the whole diagnosis — it means the planner's model of your data is wrong (usually stale statistics or correlated columns, per [rung 6](./lessons/L06-statistics-selectivity-cardinality.md)), and everything downstream — the join order, the join algorithm, the decision to scan instead of seek — was chosen on a lie. You also request the buffer/I/O breakdown where the engine offers it, because "actual time" hides whether a node was slow from cold cache or from genuine work, and those have opposite fixes.

**One power move.** When you suspect a query touches far more pages than it should, run the `ANALYZE` form with the I/O/buffers detail enabled and read *pages hit vs. pages read* per node. A node with huge "read" (from disk) versus "hit" (from cache) tells you the plan is fine but the working set doesn't fit the buffer pool — a completely different problem from a bad plan, and one no amount of query rewriting will fix.

**Blind spot.** `EXPLAIN` shows you *one* execution with *one* set of parameter values. It cannot tell you the query flips to a catastrophic plan for a different parameter (the classic parameter-sniffing trap), nor what happens under concurrency — lock waits, buffer contention, and spill-to-disk under memory pressure are largely invisible to a single quiet `ANALYZE` run on an idle replica.

### The statement digest view (`pg_stat_statements` and equivalents)

**What it is.** A running aggregation that normalizes queries (stripping literals so `WHERE id = 1` and `WHERE id = 2` collapse into one entry) and accumulates total time, call count, rows, and cache-hit ratios per query shape.

**How a staff engineer actually uses it.** When someone says "the database is slow," this is where you go before touching a single query, because it reframes the question from *latency* to *total cost*. You sort by total time, not mean time — the query that runs 4 milliseconds but fires two million times a minute is destroying you far more than the 8-second report nobody runs. This view is how you find it. You are looking for the top three consumers of total time and asking, for each, whether it should be running that often at all (an N+1 from the ORM) before asking whether it's individually slow.

**One power move.** Snapshot the digest, wait a fixed interval under real load, snapshot again, and diff. The *delta* over that window is a clean picture of what's hurting you *now*, uncontaminated by hours of startup and batch-job history baked into the cumulative totals.

**Blind spot.** It aggregates away the specific parameter values, so it cannot show you *which* value triggered the pathological plan, and it says nothing about queries that never completed or were killed. It also can't see time spent waiting outside statement execution — connection acquisition, pooler queueing, idle-in-transaction.

### The live-session / activity view (`pg_stat_activity`, `SHOW PROCESSLIST`)

**What it is.** A real-time list of every connection: what statement it's running, how long it's been running, its transaction state, and — critically — its current wait event.

**How a staff engineer actually uses it.** This is the first thing you open in a live incident. You are scanning for three shapes at once: a long-running transaction that has been open for minutes (which, per [rung 8](./lessons/L08-mvcc-and-isolation.md), is holding back version cleanup and bloating everything behind it), a swarm of identical queries all in the same wait state (a thundering herd or a lock convoy), and connections stuck `idle in transaction` (an app that opened a transaction and wandered off, pinning resources). You sort by transaction age descending; the oldest transaction is guilty until proven innocent.

**One power move.** Cross-reference the oldest active transaction against the lock view: the single session at the *head* of the blocking chain is almost never the one complaining. Everyone files the ticket about the query that's timing out; the fix is upstream, on the transaction they're all waiting behind.

**Blind spot.** It's a snapshot of *now*. A problem that already resolved, or one that flaps every few seconds, will slip between your polls. For that you need the slow-query log's persistent record, not this live view.

### The slow-query log and auto-explain

**What it is.** A persistent, time-stamped record of every statement that exceeded a configured duration — and, with the auto-explain capability enabled, the plan those slow statements actually used, captured at the moment they were slow.

**How a staff engineer actually uses it.** This is your answer to the most maddening class of bug: the query that's slow in production at 2 a.m. and perfectly fast when you run it by hand at 10 a.m. You can't reproduce it because the *conditions* — cache state, concurrent load, the specific parameter that sniffed a bad plan — are gone. The slow log captured the plan *in situ*, so you can see the engine chose a nested loop over a hash join for that one invocation because the statistics lied about cardinality right then.

**One power move.** Enable plan capture for slow statements *including* the actual timing, not just the estimated plan. The difference between "the plan the planner picked" and "how that plan actually behaved" is often the entire story, and you cannot recover it after the fact.

**Blind spot.** Logging has a cost, and capturing full plans for every slow statement under a storm can itself add load and flood your log pipeline — the observation perturbs the system. The threshold is a genuine tradeoff: too high and you miss the medium-slow queries that add up; too low and you drown.

### Table and index statistics views

**What it is.** Per-relation counters: sequential scans vs. index scans on each table, how many times each index has been used, live vs. dead tuple counts, and when each table was last vacuumed/analyzed.

**How a staff engineer actually uses it.** Two jobs. First, the index audit: an index with a near-zero scan count is pure write-amplification tax ([rung 2](./lessons/L02-what-an-index-actually-is.md)) — you're paying to maintain it on every insert and getting nothing. You find those and propose dropping them. Second, the bloat hunt: a table with dead tuples piled up far above live ones, and an old last-vacuum timestamp, is the MVCC garbage from [rung 8](./lessons/L08-mvcc-and-isolation.md) that never got reclaimed — the hidden cause of a table that's "the same size" but scans slower every week.

**One power move.** Track the ratio of sequential scans to index scans on your big tables *over time*, not as a single reading. A table that quietly flipped from mostly-index to mostly-seq-scan didn't change its queries — its statistics went stale or an index stopped being usable, and the trend line caught a regression the latency graphs hadn't surfaced yet.

**Blind spot.** These counters are cumulative since the last stats reset, so a rarely-used index can look "used" on the strength of one report months ago. And they tell you an index *is* scanned, not whether it's the *right* index or whether a better composite would serve more queries.

### Buffer-pool and cache statistics

**What it is.** Visibility into the working memory from [rung 9](./lessons/L09-buffer-pool-and-memory-hierarchy.md): the cache-hit ratio, what fraction of hot pages are resident, and (via extensions like `pg_buffercache` or InnoDB's buffer-pool status output) which relations are actually occupying RAM.

**How a staff engineer actually uses it.** The hit ratio is your single best read on whether a workload is memory-bound (fast) or I/O-bound (slow). But the naive reading — "hit ratio is 99%, we're fine" — is a trap: a 99% ratio still means 1% of an enormous request volume is hitting disk, and if that 1% is your hottest table falling out of cache under pressure, latency craters. The staff read is to correlate a *drop* in hit ratio with checkpoint activity and eviction pressure, which is the signature of a buffer pool thrashing because the working set outgrew RAM.

**One power move.** Inspect *what's resident* when you suspect memory pressure. Finding that a giant, rarely-queried table is squatting on buffer pages that your hot indexes need is a concrete, actionable finding — it points at a query doing a big scan and evicting everyone else's hot pages.

**Blind spot.** Hit ratio is an average; it hides the tail. It also cannot distinguish a healthy warm cache from a cache that's hot only because a runaway query keeps re-reading the same pages. And the WAL ordering rule ([rung 9](./lessons/L09-buffer-pool-and-memory-hierarchy.md)) means dirty-page flush timing is governed by the checkpoint, which this view alone won't fully explain.

### Wait-event / performance schema

**What it is.** The engine's own account of *what each session is blocked on* — reading a page from disk, waiting on a lock, waiting on a latch, waiting for the WAL to flush, waiting on a client.

**How a staff engineer actually uses it.** This is the tool that answers "CPU is idle but everything is slow." A query's wall-clock time is execution *plus* waiting, and the fixes for those are completely different. If the dominant wait is I/O, you have a caching or plan problem; if it's lock waits, you have a concurrency/transaction-scope problem; if it's WAL flush, you're durability-bound and should be reasoning about the commit-mode spectrum from [rung 7](./lessons/L07-write-ahead-log-and-durability.md). Aggregating wait events across all sessions tells you the *category* of your bottleneck before you've read a single query.

**One power move.** When throughput drops, rank wait events by total time across all active sessions and let the top category *choose your next tool for you* — I/O waits send you to the buffer-pool stats, lock waits to the blocking view, WAL waits to your commit configuration. It turns a fishing expedition into a decision tree.

**Blind spot.** Wait events tell you the *symptom class*, not the root cause: "waiting on I/O" doesn't say whether that's a bad plan, a cold cache, or a failing disk. It's the router, not the destination.

## Choosing under pressure

- **"The whole database just got slow."** Live-session view first — find the oldest transaction and the dominant wait event. If one long transaction is holding everyone hostage, you've found it in thirty seconds. If not, the wait-event ranking tells you whether you're I/O-, lock-, or WAL-bound, and *that* picks your next tool.
- **"This one endpoint is slow."** `EXPLAIN ANALYZE` on the query, read leaves-inward for the estimate-vs-actual gap. If the plan looks fine but the pages-read is huge, jump to buffer-pool stats — it's a cache problem, not a plan problem.
- **"It's slow but only sometimes, and never when I look."** Slow-query log with plan capture. You cannot debug what you can't reproduce; the log reproduces it for you after the fact. Then diff the statement digest across the bad window to confirm which query shape spiked.
- **"Throughput fell off a cliff at some load level."** Buffer-pool hit ratio and checkpoint activity together — you're likely watching the working set outgrow RAM and the pool start thrashing. Confirm with wait events dominated by I/O.

## Setup that pays rent

The staff move is that the incident is not the time to *add* observability — by then the evidence is already gone. Wire these up while it's quiet:

- **Turn on the statement digest extension and leave it running.** Without it, "which query is killing us" is unanswerable during an incident, and you can't add it retroactively to see what already happened. It costs a little memory; it saves the outage.
- **Configure the slow-query log with a sane threshold and plan capture, before you need it.** The whole value is the historical record. A slow log you enable *after* the incident starts captures nothing about the incident.
- **Baseline your normal.** Record hit ratio, wait-event mix, connection count, and top digest queries during healthy operation. During an incident, "the hit ratio is 94%" is meaningless; "the hit ratio dropped from its normal 99.4% to 94%" is a diagnosis. You cannot see a deviation you never measured.
- **Instrument connection-pool metrics** — pool saturation, wait time to acquire, connections idle-in-transaction. Per [rung 10](./lessons/L10-connection-pooling-and-data-tier-architecture.md), connection count topples databases independent of query cost, and the pooler's own queue is invisible to every in-database view above.
- **Make sure `ANALYZE`/statistics collection actually runs** and alert on tables whose last-analyze timestamp goes stale. Half the "bad plan" incidents in this domain are just statistics the autovacuum daemon fell behind on — a problem you prevent with a check, not diagnose during a page.
- **Keep a fast read replica you can `EXPLAIN ANALYZE` against** without adding load to the primary mid-incident, and know how its cache state differs from production so you don't misread a cold run.

## See also

- [Debugging at staff level](./debug.md) — the playbook that puts these instruments to work
- [Concepts ladder](./concepts.md) — the mental model every tool here reads against
- [Dictionary](./dictionary.md) — every term, defined
- [Query optimization](../query-optimization/_index.md) — the discipline of acting on what `EXPLAIN` tells you
- [PostgreSQL](../postgresql/_index.md) — engine-specific names for the capabilities described here
- [Backend performance](../backend-performance/_index.md) — the layer above, where these bottlenecks surface as latency
