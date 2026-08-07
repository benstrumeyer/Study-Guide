# SQL Server: Tools

> The staff engineer's instrument panel — the small set of instruments you actually reach for when a query is slow, a session is blocked, or the server is on fire, and the discipline of wiring them up *before* the incident.

Every tool below answers a specific question. The junior mistake is to own one tool (usually the execution plan) and try to make it answer every question. The staff move is to know which instrument answers which question, reach for it in the right order, and — most importantly — to have instrumented the server *before* you needed the reading. The methodology from [L09](./lessons/L09-performance-tuning-at-scale.md) is the frame: let the server tell you where it hurts, then zoom in. These tools are how it tells you.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Wait statistics** (`sys.dm_os_wait_stats`) | "What is the whole server spending its time waiting *for*?" | First, always — before you look at any single query. The server-wide triage instrument. |
| **Query Store** | "Which queries cost the most, and *when did this one's plan change*?" | Plan regressions, "it was fast yesterday," ranking hot queries over real time windows. |
| **Actual execution plan** | "How did the optimizer *actually* run this one query, and where did its estimate diverge from reality?" | You have narrowed the problem to a specific query and need to see the operators and the cardinality error. |
| **`SET STATISTICS IO / TIME ON`** | "How many logical reads and how much CPU did this query *really* cost?" | Measuring a fix. The honest before/after number that a plan's cost estimate cannot give you. |
| **Live blocking DMVs** (`sys.dm_exec_requests`, `sys.dm_os_waiting_tasks`, `sys.dm_tran_locks`) | "Who is blocking whom, on what resource, right now?" | An active incident — sessions piling up, timeouts, the app hanging. |
| **Extended Events / `system_health`** | "What happened while I wasn't watching?" (deadlocks, timeouts, errors) | Post-mortem on an intermittent event you couldn't catch live. |
| **Missing-index & index-usage DMVs** | "Which indexes would the optimizer have liked, and which existing ones are dead weight?" | Index design and cleanup — never as a blind auto-apply. |
| **`DBCC SHOW_STATISTICS`** | "What does the optimizer *believe* about this column's distribution, and is that belief stale?" | Cardinality estimates are wrong and you suspect the histogram is out of date or too coarse. |
| **Free diagnostic procs** (sp_WhoIsActive, First Responder Kit) | "Give me the curated answer without me hand-writing the DMV join." | Almost always, in practice — they wrap the raw DMVs in battle-tested output. |

---

## Core tools, deeply

### Wait statistics — the server's own scoreboard

**What it is.** `sys.dm_os_wait_stats` is a cumulative tally: every time a worker thread cannot instantly get what it needs — a page from disk, a lock, a memory grant, a CPU scheduler — it records the time it spent waiting, bucketed by wait type. The numbers accumulate since the last service restart or manual clear.

**How a staff engineer actually uses it.** Not by reading the raw DMV — that list is dominated by benign idle waits (`SLEEP_TASK`, `WAITFOR`, `XE_*`, `BROKER_*`). The real usage is *differential*: take a snapshot, wait a fixed interval under live load, take a second snapshot, subtract. That delta tells you what the server is waiting on *right now*, not what it waited on cumulatively over three weeks of mostly-idle nights. Then you collapse the top handful into resource categories — IO (`PAGEIOLATCH_*`, `WRITELOG`), CPU (`SOS_SCHEDULER_YIELD`), memory (`RESOURCE_SEMAPHORE`), locking (`LCK_M_*`), tempdb contention (`PAGELATCH_*`) — because the category, not the individual wait, tells you which of the other tools to reach for next. High `LCK_M_*` sends you to the blocking DMVs; high `PAGEIOLATCH_SH` sends you to the plans doing giant scans.

**Power move.** Capture the delta over a representative window and store it. A single reading is a fact; a baseline is a diagnosis. When someone says "the server is slow today," a normal-day baseline lets you say *how* today differs instead of guessing.

**Blind spot.** Wait stats are server-wide and blind to *which query* caused the wait. They tell you the server is IO-bound; they cannot name the query hammering the disk. That's the handoff to Query Store and the plan cache.

### Query Store — the flight recorder

**What it is.** A persistent, per-database performance history (SQL Server 2016 onward) that survives restarts and plan-cache eviction. It records every distinct query text, every distinct plan for that query, and aggregated runtime stats — CPU, duration, logical reads, memory, execution count — per time interval.

**How a staff engineer actually uses it.** Two workflows dominate. First, *ranking*: "show me the top queries by total logical reads in the last 8 hours" — total cost, not per-execution cost, because a cheap query run a million times outweighs one expensive report. Second, and this is the one that earns its keep, *regression detection*: a query that had one plan for months suddenly has two, and the new one is 20× slower. Query Store shows you both plans side by side, the exact interval the switch happened, and lets you **force** the good plan to stabilize production *now* while you fix the root cause (usually stale statistics or parameter sniffing) properly later.

**Power move.** Forcing a known-good plan is the fastest, most reversible stabilization lever in the entire toolbox. It buys you calm without a code change or a deploy — and it's fully undoable. Treat it as a splint, not a cure: forced plans hide the underlying cardinality problem, so pair every forced plan with a ticket to fix why the optimizer chose wrong.

**Blind spot.** Query Store only sees what ran *inside a database with it enabled*. It doesn't capture blocking, it doesn't see waits, and it's per-database, so a query hopping databases or a server-level problem won't show up. It answers "which query and which plan," never "who was blocking whom."

### The execution plan — the optimizer's confession

**What it is.** The tree of physical operators the optimizer chose — seeks, scans, the three join flavors (nested loops, merge, hash), sorts, spools, parallelism exchanges. The *estimated* plan is a prediction; the *actual* plan (captured by running the query with actual-plan collection on, or watched live via Live Query Statistics) carries the real row counts alongside the estimates.

**How a staff engineer actually uses it.** They do not admire the shape or chase the highest-cost-percentage operator — that number is itself an estimate and often lies. They hunt for the single most diagnostic signal: **the operator where estimated rows and actual rows diverge sharply** (see [L07](./lessons/L07-optimizer-execution-plans-statistics.md)). A 4-row estimate feeding a 400,000-row reality is why the optimizer picked nested loops instead of a hash join, why it under-granted memory and spilled to tempdb, why the whole plan is wrong downstream. That divergence is the root; the expensive operator is usually just the symptom. They also read the warning triangles critically — implicit conversions killing a seek, memory-grant spills, the missing-index green text (a hint, never an order).

**Power move.** Read the plan *right to left, following the fat arrows*. Arrow thickness is row volume; the first place a thin arrow becomes a fat one, against what the estimate promised, is where your cardinality estimate broke. That single read localizes most plan problems faster than the cost percentages ever will.

**Blind spot.** A plan is one query in isolation. It cannot tell you that this query is fine but runs 10,000 times a second, cannot tell you it's being blocked rather than slow, and its cost numbers are model estimates, not measured truth. For measured truth you need `SET STATISTICS IO/TIME ON`.

### SET STATISTICS IO / TIME — the honest scale

**What it is.** Two session settings that make the server report, per query, the actual logical reads (pages touched in memory) and physical reads per table, plus CPU and elapsed time.

**How a staff engineer actually uses it.** As the tie-breaker between a plan that *looks* better and a query that *is* better. Logical reads are the single most honest, most repeatable cost metric in SQL Server: they don't fluctuate with a warm-vs-cold cache the way elapsed time does, and they're not an estimate the way plan cost is. The staff workflow from [L06](./lessons/L06-indexes-clustered-nonclustered-covering.md) is: turn it on, run the slow query, note the logical reads, apply the fix, run again, and prove the reads dropped from six figures to two. That number is the win you put in the ticket.

**Power move.** Trust logical reads over wall-clock time when measuring. Elapsed time lies — a warm cache, a busy neighbor, a lucky parallel run all move it. Logical reads are deterministic for a given plan and data size, so they isolate *your change* from the noise of a shared server.

**Blind spot.** It measures the query you ran, in the state the cache was in, for the parameters you passed. It says nothing about how the query behaves under concurrency, or with the *other* parameter value that gets a different plan.

### Live blocking DMVs — the incident camera

**What it is.** The real-time view: `sys.dm_exec_requests` (what every active request is doing and waiting on), `sys.dm_os_waiting_tasks` (the blocking chain — who waits behind whom), `sys.dm_tran_locks` (which locks are held and requested on which resources), joined out to `sys.dm_exec_sql_text` and `sys.dm_exec_input_buffer` to see the actual statements.

**How a staff engineer actually uses it.** During a live blocking incident (see [L08](./lessons/L08-transactions-isolation-locking-concurrency.md)), they find the *head of the blocking chain* — the one session at the root that everyone else is stacked behind — and look at what it's doing. Nine times out of ten it's an open transaction sitting idle (an application that opened a transaction and went to lunch, or a lost `COMMIT`). You don't kill blocked sessions; you resolve the head.

**Power move.** In practice, don't hand-write the five-way DMV join under pressure — run a free curated proc (sp_WhoIsActive is the community standard) that surfaces the blocking chain, the lead blocker, its open-transaction state, and the running statement in one result set. The incident is not the time to debug your own diagnostic query.

**Blind spot.** These are *live* views. The moment the blocking clears, the evidence is gone — the DMVs show nothing. For anything intermittent you cannot reliably catch live, you need a recorder that was already running: Extended Events.

### Extended Events and the system_health session — the always-on recorder

**What it is.** SQL Server's low-overhead event-capture framework (the modern successor to Profiler/SQL Trace). Critically, every server ships with a running session called `system_health` that already captures deadlock graphs, severe errors, and long lock waits *by default* — a recorder that's been running since before your incident.

**How a staff engineer actually uses it.** For the intermittent bug you can't reproduce on demand. A deadlock at 3 a.m., a timeout that happens twice a week — you can't sit watching the live DMVs for it. So you read the deadlock graph out of `system_health` after the fact (it's already there), or you author a targeted, filtered Extended Events session that captures *only* the specific event and predicate you care about, so it can run for days at negligible cost.

**Power move.** Before building anything custom, check `system_health` first — the deadlock graph, the error, the long wait you're chasing is very often already recorded there for free. People build elaborate capture sessions to catch data the server already saved.

**Blind spot.** A capture set up *after* the incident tells you nothing about the incident that already happened — it only helps with the *next* occurrence. And an unfiltered, overly broad session on a busy server is itself a performance problem. Precision in the predicate is the whole game.

---

## Choosing under pressure

**"The whole server is slow right now."** → Wait statistics *delta* first (or a proc like sp_BlitzFirst that samples it for you). Never open a single query plan yet — you don't know which resource is saturated. The top waits pick your next tool: locking waits → blocking DMVs; IO waits → Query Store to find the query burning the IO.

**"This one query is slow."** → Actual execution plan, hunting the estimate-vs-actual row divergence, *plus* `SET STATISTICS IO ON` for the honest read count. The plan tells you *why*; the IO stats give you the number to beat.

**"It was fast yesterday, slow today."** → Query Store, straight to the regressed query's plan history. Look for a second plan appearing. If you find one, force the good plan to stabilize now, then investigate the statistics/sniffing cause. This is the single highest-signal "it changed" tool.

**"Sessions are piling up / the app is timing out."** → Live blocking DMVs (or sp_WhoIsActive) to find the head of the blocking chain *immediately*, because the evidence evaporates when it clears. Screenshot or save the output before you resolve it — that's your only record.

---

## Setup that pays rent

The staff move is that the incident is not the time to start collecting data. You configure the instruments while everything is calm, so that when it isn't, the readings already exist.

- **Enable Query Store on every production database, and set its capture and retention deliberately.** The default retention may be too short to survive a weekend; a plan regression you can't see the "before" of is a regression you can't prove or force away. This is the single highest-leverage thing to turn on before you need it.
- **Capture wait-stat and file-IO baselines on a normal day, on a schedule, and keep the history.** A reading without a baseline is a number without meaning. "IO waits are high" is only actionable next to "…and they're 5× a normal Tuesday." Snapshot `sys.dm_os_wait_stats` and `sys.dm_io_virtual_file_stats` periodically and store the deltas.
- **Confirm `system_health` is running and know how to read it.** It's on by default, but people disable it or never learn to extract the deadlock graph. Practice pulling a deadlock graph out of it *before* you have a production deadlock at 3 a.m. — reading it for the first time during an incident is the slow way.
- **Install the free diagnostic procs into a utility database ahead of time.** sp_WhoIsActive and the First Responder Kit (sp_Blitz and friends) are the community-standard curated wrappers over the raw DMVs. Having them already deployed means that during an incident you run one proc instead of hand-writing a five-table DMV join under stress.
- **Turn on index-usage tracking mentally, not literally — just remember the DMVs reset on restart.** `sys.dm_db_index_usage_stats` accumulates seeks/scans/updates per index but zeroes on every service restart, so a "this index is never used" conclusion is only valid if the server has been up long enough to be representative. Note the last restart time before you trust it, and before any index-cleanup decision from [L06](./lessons/L06-indexes-clustered-nonclustered-covering.md).
- **Have a statistics and index maintenance job, and know its schedule.** Half of all "the plan suddenly went bad" incidents trace to statistics that were stale or freshly updated at the wrong moment (see [L07](./lessons/L07-optimizer-execution-plans-statistics.md)). If you don't know when stats were last updated, you can't reason about cardinality estimates at all.

See also: [Debugging at Staff Level](./debug.md) for how you actually drive these instruments during an incident, and the [Concepts ladder](./concepts.md) for the theory each one rests on.
