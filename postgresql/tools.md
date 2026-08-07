# PostgreSQL: Tools

> The instrument panel a staff engineer keeps within reach — what each dial reads, when to trust it, and what it can never tell you.

Anyone can memorise `EXPLAIN ANALYZE`. The staff move is knowing *which* instrument answers the question in front of you, reading it in the right order, and — the part that separates seniority from mastery — knowing the blind spot of each tool so you don't stare at a healthy gauge while the engine burns. Postgres exposes an unusually honest set of instruments: the planner will show you its own reasoning, the statistics views will show you where time actually went, and the lock views will show you who is blocking whom. Your job is to build the reflex of reaching for the right one under pressure.

This guide assumes the vocabulary from [the concepts ladder](./concepts.md) — plan nodes, MVCC, dead tuples, isolation levels, the leftmost-prefix rule. If a term here feels unmoored, that ladder is where it's grounded.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `EXPLAIN (ANALYZE, BUFFERS)` | "What did the planner *decide*, and where did the time and I/O actually go for this one query?" | You have a specific slow query in hand and want to see its plan tree and real per-node cost. |
| `pg_stat_statements` | "Across the whole workload, which statements consume the most total time?" | You don't yet know *which* query is slow — you need the workload's top offenders ranked. |
| `pg_stat_activity` | "What is every backend doing *right now*, and what is it waiting on?" | Live incident: things are slow or stuck this second and you need the current state. |
| `pg_locks` (joined to `pg_stat_activity`) | "Who holds the lock that's blocking whom?" | Queries are hanging, not slow — a lock-wait or deadlock is suspected. |
| `pg_stat_user_tables` / `pg_stat_user_indexes` | "Is this table bloating, is autovacuum keeping up, and are my indexes actually being used?" | Investigating write-path slowdowns, bloat, or dead indexes over time. |
| `auto_explain` | "What plan did that slow query use *when it was slow* — the one I can't reproduce now?" | Intermittent slowness you can't catch live; capture plans automatically in the log. |
| `log_min_duration_statement` | "Which statements crossed a latency threshold, with their parameters?" | You want a durable, low-overhead record of slow queries as they happen in prod. |
| `pgstattuple` / bloat queries | "How much of this table or index is dead space I can reclaim?" | Confirming a bloat hypothesis before choosing a remediation. |
| `pg_stat_replication` | "How far behind is each replica, and is replication healthy?" | Read-replica staleness, failover readiness, or replication-lag alarms. |
| PgBouncer (pooler stats) | "Am I starving on connections, and where is the queue?" | Connection exhaustion, `too many clients` errors, or throughput ceilings at scale. |

---

## Core tools, deeply

### `EXPLAIN (ANALYZE, BUFFERS)` — the planner's confession

**What it is.** `EXPLAIN` prints the plan the planner *chose* along with its cost *estimates*. Adding `ANALYZE` actually runs the query and prints the *real* time and *real* row counts beside every estimate. Adding `BUFFERS` tells you how many 8 KB pages each node touched, split into shared-buffer cache hits versus reads that had to go past the cache. The full picture from a single command: what Postgres planned, what really happened, and whether the cost was CPU or I/O.

**How a staff engineer actually uses it.** The tutorial reads a plan top-down and fixates on the biggest cost number. You do the opposite. You read the tree *bottom-up*, because leaf nodes feed their parents, and you go straight to the one comparison that matters: **estimated rows versus actual rows** at each node. A node that expected 10 rows and got 400,000 is the origin of the disaster — that misestimate is why the planner picked a Nested Loop that then executed its inner side hundreds of thousands of times. You find the *first* node (deepest in the tree) where estimate and reality diverge by an order of magnitude, and you stop there: everything above it is downstream damage, not the root cause. Only then do you glance at `BUFFERS` to decide your lever — heavy reads point at indexing or bloat; heavy CPU with accurate row counts points at the query shape itself.

**One power move.** Run it as `EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS)`. `SETTINGS` prints any planner-related configuration that has been changed from default — so when a query is fast on your laptop and slow in prod, you can see at a glance that prod has, say, a different `work_mem` or `random_page_cost` driving a different plan, instead of chasing data differences that aren't there.

**Its blind spot.** `EXPLAIN ANALYZE` tells you about *one execution of one query in isolation*. It cannot tell you that this query is fine but runs 900 times per page load, and it cannot tell you the query was slow last night because a lock made it wait — waiting time is not planning time, and a plan can look pristine while the real problem was contention. For "is this the query that matters?" you need `pg_stat_statements`; for "was it blocked?" you need the lock views. Also remember `ANALYZE` *executes* the statement — never point it at an `UPDATE`/`DELETE` in prod without wrapping it in a transaction you roll back.

### `pg_stat_statements` — the workload's most-wanted list

**What it is.** An extension that accumulates, per normalised statement, the total and mean execution time, call count, rows returned, and cache-hit ratios across the entire server since it was last reset. It collapses `WHERE id = 1` and `WHERE id = 2` into a single tracked template so you see the *pattern's* aggregate cost.

**How a staff engineer actually uses it.** You resist the urge to sort by *mean* time. The query that takes 5 seconds once is a curiosity; the query that takes 40 milliseconds but runs two million times a day is your actual outage in slow motion. You sort by **total time** first — mean multiplied by calls — because that is where your database's finite capacity is truly being spent. This is how you find the cheap-looking query hammering the box that no single trace would ever flag. Then you take the top offender's normalised text over to `EXPLAIN ANALYZE` for the deep read.

**One power move.** Reset its counters at the start of a defined window (a deploy, a load test, a suspicious hour) and read it again at the end. Now the totals describe *that window only* instead of all-time history, turning a lifetime accumulator into a targeted before/after diff of exactly what your change did to the workload.

**Its blind spot.** It knows totals, not distribution — a statement with a fine mean can be hiding a brutal p99 behind thousands of fast calls, and `pg_stat_statements` averages that pain away. It also normalises away the specific parameter values, so it cannot tell you *which* customer id triggered the pathological plan. And it says nothing about queries that never finished or were killed. It ranks suspects; it does not interrogate them.

### `pg_stat_activity` — the live x-ray

**What it is.** One row per server connection, showing each backend's current state (active, idle, idle-in-transaction), the SQL it is running, how long its transaction and current query have been open, and — critically — its `wait_event_type` and `wait_event`, which name *what the backend is blocked on* right now (a lock, an I/O, a client, a latch).

**How a staff engineer actually uses it.** During an incident this is the first place you look, and you read it as a triage nurse, not a historian. Two patterns you hunt for immediately: long-lived `idle in transaction` sessions (a transaction someone opened and walked away from — it is pinning MVCC's cleanup horizon and blocking vacuum for the *whole* database), and clusters of backends parked on the same `wait_event`, which tells you they are all queued behind one thing. The `wait_event` column turns "the database is slow" into "eleven backends are waiting on a specific lock" in one glance.

**One power move.** Sort active backends by transaction start time and look at the oldest. The single oldest running transaction is disproportionately dangerous: it is the one holding back vacuum's cleanup horizon, so bloat and dead tuples pile up behind it across every table. Finding and ending that one session often fixes a problem that looked system-wide.

**Its blind spot.** It is a *snapshot* — a strobe flash, not a film. A query that flickers slow every few seconds may simply never be caught in the instant you look, and rapid-fire short queries are effectively invisible between samples. It shows the present with no memory of the past; for "what was slow an hour ago" you need the logs, not this view.

### `pg_locks` — the contention map

**What it is.** A row for every lock currently held or waited for, with the lock mode, the object, and the backend. Joined against `pg_stat_activity` it becomes a blocked-by graph: this backend waits for a lock that *that* backend holds.

**How a staff engineer actually uses it.** When queries *hang* rather than *run slow*, this is the tool — slowness is a planning/execution problem, hanging is almost always a locking problem, and the two demand different instruments. You build (or keep saved) a query that reports blocking-versus-blocked pairs so you can name the culprit backend directly rather than eyeballing raw lock rows. The judgment is in reading the *chain*: A waits on B waits on C, and C is that forgotten `idle in transaction` session — you kill the head of the chain, not the visible victim at the tail.

**One power move.** Keep the blocking-tree query in your runbook *before* the incident, parameterised and ready to paste. Reconstructing a lock-graph join from memory while prod is down costs you the exact minutes that matter.

**Its blind spot.** It shows locks held at the moment of the query. A deadlock that Postgres already detected and aborted has, by definition, cleared itself and won't appear — that story lives in the server log's deadlock report. And it shows the *fact* of a lock, not the *history* of why the holder has held it so long.

### `pg_stat_user_tables` and `pg_stat_user_indexes` — the maintenance dashboard

**What it is.** Per-table and per-index counters: live and dead tuple estimates, sequential versus index scan counts, rows inserted/updated/deleted, and the timestamps and counts of the last (auto)vacuum and (auto)analyze.

**How a staff engineer actually uses it.** This is your write-path and maintenance health check. A climbing dead-tuple count with a stale last-autovacuum timestamp is bloat forming in real time and autovacuum falling behind — the early warning before the table gets slow. On the index side you invert the question: instead of "which index do I need," you ask **"which index is never scanned"** — a near-zero scan count on an index that is being maintained on every write is pure write-amplification tax you can drop. That restraint is the discipline the indexing rung preaches, made measurable.

**One power move.** Compare `seq_scan` against `idx_scan` on a large, hot table. A large table racking up sequential scans in an OLTP workload is a missing-or-unused-index flag that no single `EXPLAIN` would surface, because each individual query looked acceptable.

**Its blind spot.** These are cumulative counters since the last stats reset, and the tuple counts are *estimates* maintained by vacuum/analyze, not an exact census — right after a big churn, before vacuum runs, they can lie about the true dead-space. For a precise measurement you drop down to `pgstattuple`. They also can't tell you *why* autovacuum is behind, only that it is.

### `auto_explain` and `log_min_duration_statement` — the flight recorders

**What they are.** Two logging facilities. `log_min_duration_statement` writes any statement exceeding a millisecond threshold to the server log, with its parameters. `auto_explain` goes further and logs the *actual plan* of statements that cross a threshold — optionally with analyze-level timing — so you capture the plan of a slow query *as it ran*, not as it would run now.

**How a staff engineer actually uses it.** These exist for the bug you cannot reproduce on demand: the query that's fast every time *you* run it but tail-latency-spikes at 3 a.m. under real data skew and cache state. You can't sit at the console waiting for it, so you set the recorder and let it catch the slow execution's plan for you. The staff instinct is to tune the threshold with care — set it low enough to catch the problem, high enough that you're not logging half the workload and turning your observability tool into the new bottleneck.

**One power move.** `auto_explain` can capture the *actual* plan and row counts of the slow run. This is how you catch **plan flips** — the query that normally uses an index scan but occasionally, when statistics drift or a parameter value is atypical, flips to a sequential scan and blows up. Re-running it by hand shows you the good plan and hides the crime; the recorder caught the bad one in the act.

**Its blind spot.** Analyze-level logging adds measurable per-query overhead, so leaving it maximally verbose in prod has a real cost — it is a targeted instrument, not an always-on one. And a threshold-based recorder is blind to death by a thousand cuts: a flood of individually-under-threshold queries never trips it, yet collectively saturates the server. That failure mode belongs to `pg_stat_statements`.

---

## Choosing under pressure

**"A specific query is slow and I can reproduce it."** Go straight to `EXPLAIN (ANALYZE, BUFFERS)`. You have the query in hand and can run it, so skip the workload-level tools entirely and read the plan tree bottom-up for the first big estimate-versus-actual gap. This is the cleanest case — don't over-instrument it.

**"The database is slow but I don't know which query."** Start at `pg_stat_statements`, sorted by *total* time, to name the top few offenders — then hand the winner to `EXPLAIN ANALYZE`. Reaching for `EXPLAIN` first here is the classic mistake: you can't explain a query you haven't identified, and you'll waste the incident guessing.

**"Queries are hanging, not just slow."** This is contention, not planning. Skip `EXPLAIN` — it has nothing to say about waiting — and go to `pg_stat_activity` (read `wait_event`) plus `pg_locks` (find the blocking chain). Kill the head of the chain, which is frequently a forgotten `idle in transaction` session.

**"Writes got slow / a table feels heavy."** Suspect MVCC bookkeeping. Check `pg_stat_user_tables` for a rising dead-tuple count and a stale last-autovacuum, confirm the magnitude with a bloat query or `pgstattuple`, and remediate by tuning autovacuum aggressiveness or reorganising — reaching for `VACUUM FULL` on a live system is the panic move the concepts ladder explicitly warns against.

---

## Setup that pays rent

The staff move is that the incident is *not* the moment to add logging. By the time the pager fires, the diagnostic data you didn't collect is already gone. Configure this before you need it:

- **Enable `pg_stat_statements` from day one.** It is the single most operationally valuable extension Postgres offers, its overhead is negligible, and it can only tell you about the workload it has been *watching*. Turned on during an incident, it starts from an empty table and knows nothing about the hour that just hurt you. Turned on at launch, it hands you the ranked suspect list the instant you ask.

- **Set `log_min_duration_statement` to a sane threshold in prod.** A durable, low-overhead record of every statement that crossed your latency line — with parameters — waiting in the log for the day you need it, instead of a blank history and regret.

- **Have `auto_explain` available and know its knobs**, so the intermittent, unreproducible slow query gets its plan captured automatically rather than escaping every time you try to catch it live.

- **Keep the blocking-tree and bloat queries in a runbook, saved and parameterised.** Reconstructing a `pg_locks`-to-`pg_stat_activity` join or a bloat estimate from memory while prod is down burns the exact minutes the outage is costing you. Write them once, calm; paste them later, under fire.

- **Wire replica lag and long-transaction age into alerting.** The oldest transaction pinning vacuum's horizon and a silently lagging replica are both slow-motion failures — cheap to watch continuously, expensive to discover only once bloat has ballooned or a failover has served stale reads.

- **Turn on autovacuum logging** (a minimum-duration threshold for logging autovacuum runs) so that when bloat does strike, you already have the evidence of whether autovacuum was keeping up or silently losing the race — rather than guessing after the fact.

---

For how to *wield* these instruments during an actual failure — the ordered triage moves, the classic nightmare bugs, and the false trails — see [the debugging playbook](./debug.md). For the conceptual grounding beneath every tool here, return to [the concepts ladder](./concepts.md).
