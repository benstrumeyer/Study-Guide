---
title: "MongoDB — Document Database: Tools"
tags: [mongodb, database, study-guide, tools]
---

# MongoDB: Tools

> The staff engineer's instrument panel — what you reach for to answer "is this query fast, is this cluster healthy, and where did the latency go," and what each instrument can and cannot see.

The [concepts ladder](./concepts.md) teaches you what MongoDB *is*. This page is about what you *look through* to operate it. A tutorial shows you `explain()` once and moves on. A staff engineer treats these tools as a diagnostic kit with a deliberate order of use, knows the one blind spot of each, and — the part nobody teaches — wires the important ones up *before* the incident, because 2 a.m. is not the moment to discover profiling was off the whole time.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `explain("executionStats")` | Did *this one query* use an index, and how much did it actually read? | You have a specific slow query in hand and want the ground truth about its plan |
| Database profiler (`system.profile`) | *Which* queries were slow, over a window of real traffic? | You know the system is slow but don't yet know which operation is guilty |
| Slow query log | Which operations crossed the slow-op threshold, in the server's own log stream? | You want a durable, always-on record without querying a capped collection |
| `db.currentOp()` / `killOp()` | What is running *right now*, and can I stop the one that's hurting? | Live incident — something is holding the database hostage this second |
| `$indexStats` + `getIndexes()` | Which indexes exist, and which ones is anything actually using? | Index audit — pruning dead weight, or confirming a new index gets traffic |
| `db.collection.stats()` / `db.stats()` | How big is this collection, its indexes, and does the working set fit RAM? | Capacity questions, "why did it get slow with no code change" |
| `rs.status()` / replication info helpers | Is the replica set healthy, who is primary, how far behind are secondaries? | Failover, replication lag, "reads look stale" reports |
| `db.serverStatus()` | What are the server's live counters — connections, memory, page faults, opcounters? | Trend and saturation questions; the raw feed monitoring scrapes |
| `mongostat` / `mongotop` | What is the cluster doing per-second, and which collection eats the most time? | Fast triage from the shell when you don't yet have a dashboard open |
| Atlas Performance Advisor / Query Profiler / Compass | Recommendations and a visual plan, without hand-rolling every diagnostic | You're on Atlas, or you want a GUI to explore a plan and index suggestions |
| `mongodump` / `mongorestore` | Can I capture or restore a logical copy of this data? | Evidence capture, small-scale backup, moving a collection between environments |

---

## Core tools, deeply

### `explain()` — the single source of truth for one query

**What it is.** A method you chain onto a query, an update, or an aggregation that makes MongoDB describe how it *would* run (or how it *did* run) the operation. It has three depths: the planner-only view (which plan won and what indexes were considered), the `executionStats` view (the winning plan actually executed, with counts and timings), and the all-plans view (every candidate the optimizer raced, useful when you suspect it picked the wrong one).

**How a staff engineer actually uses it.** You do not read the pretty summary. You go straight to the stage tree and read it bottom-up, because that is execution order. You are hunting for three numbers and one word. The word is the leaf stage: `COLLSCAN` means no index touched the query; `IXSCAN` means one did. The three numbers are `nReturned` (documents the query yielded), `totalKeysExamined` (index entries scanned), and `totalDocsExamined` (full documents fetched). The health signal is the ratio: when `docsExamined` and `keysExamined` sit close to `nReturned`, the index is doing its job. When you examine 400,000 to return 12, you are paying for a scan wearing an index costume. You also watch for a blocking `SORT` stage — that means MongoDB sorted in memory instead of walking an index in order, which is the fingerprint of an index whose key order violates the ESR rule from Rung 5.

**One power move.** Run `explain("executionStats")` on the query *before* you add an index and again *after*, and diff the three numbers. This turns "I think this index helped" into "docsExamined went from 411,920 to 12." That before/after is exactly the artifact the Rung 5 handle asks for, and it is the thing you paste into the PR so a reviewer doesn't have to trust you.

**Its blind spot.** `explain` describes one query in isolation, on the plan cache's current mood, on *this* node. It cannot tell you the query is slow *because forty other queries are hammering the same collection*, it cannot see lock contention, and its timings are unreliable under real concurrent load because it runs the plan in a measurement context. It answers "is this plan good," never "is the system healthy." For that you leave `explain` and go to the profiler.

### The database profiler — traffic-level truth

**What it is.** A switch you flip per-database that records operations into a special capped collection (`system.profile`). You can set it to log every operation, or — the sane setting — only operations slower than a threshold you choose.

**How a staff engineer actually uses it.** You almost never log *everything*; on a busy database that is a self-inflicted wound, because the profiler write competes with real traffic and the capped collection churns fast. Instead you set a slow-op threshold and let it collect a representative window of real traffic. Then you query `system.profile` like any other collection: sort by duration, group by the query shape, and find the pattern — usually it is not one villain query but one *shape* of query issued ten thousand times, each individually "only" 40ms. That aggregate is invisible to `explain` and obvious to the profiler.

**One power move.** Profile a short window on a representative secondary or a staging replica of production traffic rather than the primary, so your diagnostic doesn't add load to the node already under stress — then mine `system.profile` for the query shapes with the worst *total* time (count × mean), not the worst single sample. The worst single sample is often a one-off; the worst aggregate is your actual bottleneck.

**Its blind spot.** The profiler is sampling *what already happened*, and `system.profile` is capped — it silently discards its oldest entries, so a slow window that scrolled off is simply gone. It also adds overhead, so it is not something you leave cranked to "log all" permanently. And it is per-database and per-node: turn it on where the traffic actually lands.

### `db.currentOp()` and `killOp()` — the live incident pair

**What it is.** `currentOp` is a snapshot of every operation the server is executing right now — how long each has run, what it's waiting on, whether it holds or waits for locks. `killOp` terminates one by its operation id.

**How a staff engineer actually uses it.** This is your first move when the database is on fire *right now* and you don't have time for a profiling study. You look for the operation that has been running for an absurd duration, or the one blocking a queue of others, or the runaway aggregation someone kicked off against production. `killOp` is the surgical stop — you end that one operation without restarting the server and dropping every connection. The discipline is to *identify before you kill*: note the op's shape, namespace, and client before you terminate it, because the kill destroys the evidence of what it was.

**One power move.** When reads suddenly stall, look in `currentOp` for operations parked in a waiting state on a lock or on the storage engine, not just for long-running ones — a fast query that's *blocked* looks innocent by duration but is the actual victim, and the culprit is whatever it's queued behind.

**Its blind spot.** It is a single instant. Something that flaps — spikes for 200ms, recovers, spikes again — may never appear in the snapshot you happen to catch. `currentOp` sees the present, never the pattern; for the pattern you need the profiler or a monitoring history.

### `$indexStats` and `getIndexes()` — the index audit

**What it is.** `getIndexes()` lists the indexes on a collection. The `$indexStats` aggregation stage reports, per index, how many times the query planner has actually *used* it since the server last started.

**How a staff engineer actually uses it.** Every index is a tax: it must be updated on every write, and it consumes RAM you'd rather spend on the working set. Unused indexes are pure cost with zero benefit. The audit move is to list every index, cross-reference against `$indexStats` usage counts, and find the ones with near-zero use — those are candidates for removal. The staff nuance: a "zero use" count since restart doesn't automatically mean *delete*; it might back a rare-but-critical monthly report, or a unique constraint you rely on for correctness. So usage data narrows the suspect list; judgment makes the cut.

**One power move.** Before deleting a suspected-dead index, hide it rather than drop it — MongoDB lets you make an index invisible to the planner while keeping it maintained, so if something breaks you unhide it instantly instead of rebuilding a huge index under pressure. You get the "is anything secretly depending on this" test without the irreversible cost.

**Its blind spot.** Usage counts reset when the server restarts and are per-node, so a recently-restarted primary will make healthy indexes look unused. Read the numbers relative to uptime, and check every member of the replica set — a secondary serving analytics reads may lean on an index the primary never touches.

### `db.collection.stats()` and `db.serverStatus()` — the size and saturation feeds

**What it is.** `collection.stats()` reports the on-disk and in-memory footprint of a collection and its indexes. `serverStatus()` is the firehose of live server counters: connections open, operation counts by type, memory, cache pressure, and more.

**How a staff engineer actually uses it.** The number one MongoDB performance failure, per Rung 10, is the *working set outgrowing RAM*. `collection.stats()` and the storage-engine cache figures in `serverStatus()` are how you catch that before it catches you: you compare the size of the indexes-plus-hot-documents your app touches against the memory the cache actually has. When a system "got slow with no code change," this is very often the answer — data grew past the RAM cliff and the engine started paging from disk on every query. `serverStatus()` is also the raw feed your monitoring scrapes, so knowing it by hand means you can read your own dashboards critically.

**One power move.** Track the *trend*, not the snapshot. A single `serverStatus()` reading tells you little; the same counters sampled over days tell you the connection count is climbing without releasing (a pool leak) or the cache eviction rate is creeping up (working set approaching the cliff). The staff move is to have these already graphed so the slope is visible before the wall.

**Its blind spot.** These are aggregate counters. They tell you connections are saturated or the cache is thrashing; they do not tell you *which query* is responsible. They diagnose the symptom's *category*, then hand you back to the profiler and `explain` to find the specific offender.

### `rs.status()` and the replication info helpers — the cluster's vital signs

**What it is.** `rs.status()` reports replica-set health: who is primary, each member's state, and how current each secondary is. Companion helpers summarize the oplog window and per-secondary replication lag.

**How a staff engineer actually uses it.** Two questions dominate: "did we fail over cleanly" and "why are reads stale." For the first, `rs.status()` shows you the election result and whether every member rejoined. For the second, replication lag is the answer — if you read from secondaries (a read preference choice from Rung 7) and a secondary is seconds behind, clients legitimately see old data. The oplog window is the other vital sign: it tells you how long a secondary can be offline and still catch up by replaying the oplog rather than doing a full resync. A shrinking oplog window under heavy write load is a quiet emergency.

**One power move.** Watch the oplog window as a leading indicator, not a lagging one. When a write-heavy migration or backfill is about to run, check the window *first* — a big burst of writes can churn the oplog so fast that a briefly-lagging secondary falls off the end and needs a full resync, which is far more expensive than the migration itself.

**Its blind spot.** It reports replica-set topology and currency, nothing about query performance. A perfectly healthy replica set with zero lag can still be serving every query via `COLLSCAN`. Cluster health and query health are independent axes.

### `mongostat`, `mongotop`, and the Atlas GUIs — fast triage and recommendations

**What it is.** `mongostat` streams per-second server activity (op counts, queues, network); `mongotop` shows which collections consume the most read and write time. On Atlas, the Performance Advisor suggests indexes from observed traffic, the Query Profiler visualizes slow ops, and Compass renders explain plans graphically.

**How a staff engineer actually uses it.** `mongostat` is the "what is this thing even doing" glance before you commit to a real investigation — a wall of near-zero with one column pinned tells you where to point the profiler. On Atlas, the Performance Advisor is a genuine shortcut: it watches real traffic and proposes indexes, which saves you hand-deriving ESR order for routine cases. The staff discipline is to treat its suggestions as *hypotheses* — validate each proposed index with `explain` before-and-after, because an advisor optimizes the query it saw, not the write cost it imposes on everything else.

**One power move.** Use Compass or the Atlas Query Profiler to *find* the offending query shape visually, then drop back to `mongosh` and `explain("executionStats")` to *prove* the fix. GUI for discovery, shell for verification — the GUI is faster to browse, the shell is what you can paste into a PR as evidence.

**Its blind spot.** The advisors only know the traffic they observed in their window; a query pattern that spikes monthly is invisible to them, and they weigh read speed far more than the write-amplification and RAM cost of the index they recommend. They optimize locally; the global tradeoff is still your call.

---

## Choosing under pressure

**"A specific endpoint is slow and I have the query."** Straight to `explain("executionStats")` on that query. Read the leaf stage and the examined-vs-returned ratio. You will usually have your answer — missing index, wrong key order, or a blocking in-memory sort — in under two minutes, without touching the rest of the system.

**"The whole database feels slow but I don't know which query."** Do not start guessing with `explain` — you'd be searching a haystack query-by-query. Turn on the profiler with a slow-op threshold, collect a real-traffic window, and mine `system.profile` for the worst query shapes by *total* time. Let the traffic tell you who the villain is, then `explain` that one.

**"It's on fire right now, users are erroring."** `db.currentOp()` first. Find the runaway or the blocker, capture its shape, `killOp` it to stop the bleeding. Stabilize *then* investigate — the incident is not the time for a profiling study. This is the mitigate-first reflex covered in the [debugging playbook](./debug.md).

**"It got slow and nothing was deployed."** Suspect the RAM cliff before you suspect a query. Check `collection.stats()` sizes and the storage-engine cache pressure in `serverStatus()`, and check `rs.status()` for a silent failover or a lagging secondary. Data growth and topology changes cause "spontaneous" slowdowns far more often than code you didn't ship.

---

## Setup that pays rent

The staff move is that none of the tools above should be *discovered* during an incident. You wire them up while it's calm, so that when it isn't, you're reading instruments instead of installing them.

- **Turn the profiler's slow-op threshold on before you need it, at a level you can live with.** A sensible always-on slow-operation threshold means that when something degrades, you *already have* a window of guilty query shapes waiting in `system.profile` — instead of starting to collect data only after users complain, having missed the incident's opening minutes.

- **Ship the monitoring graphs, not just the counters.** `serverStatus()` and `rs.status()` are only useful as *trends*. Have replication lag, oplog window, connection count, cache eviction rate, and page-fault rate graphed and alerted *before* launch. The RAM cliff and the pool leak both announce themselves as a slope for days before they become an outage — but only if someone is plotting the slope.

- **Alert on the oplog window and replication lag specifically.** These are the two replica-set vital signs that turn a recoverable blip into a full resync or a data-loss window if ignored. They deserve their own alerts, not just a dashboard nobody looks at.

- **Establish the baseline while healthy.** Capture `explain` plans, the examined-vs-returned ratios, and `serverStatus` counters for your critical queries *when everything is fine*. "Is 8,000 keys examined bad?" is unanswerable without a baseline; "it was 40 last month" makes the same number an obvious regression. The baseline is the cheapest diagnostic you will ever own, and you can only take it before the incident.

- **Keep a known-good `mongodump` path ready.** Not as your primary backup strategy, but so that when you need to freeze a collection's state as evidence — or reproduce a prod-only bug in staging — the command and permissions already work and you're not debugging the backup tool during the actual emergency.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook these instruments feed
- [Concepts ladder](./concepts.md) — what each tool is measuring
- [Dictionary](./dictionary.md) — precise definitions of COLLSCAN, IXSCAN, oplog, working set, and the rest
- [L05: indexes — compound, multikey, text](./lessons/L05-indexes-compound-multikey-text.md) — where `explain` and the ESR rule live
- [L10: operating, tuning, and when not to use MongoDB](./lessons/L10-operating-tuning-and-when-not-to-use-mongodb.md) — the profiler, working set, and capacity picture
