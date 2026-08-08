# Relational Databases: Debugging at Staff Level

> How a production Postgres system actually fails, the order you look at things in the first fifteen minutes, and the judgment call every senior engineer eventually faces: when to stop root-causing and stabilize instead.

Database bugs have a signature that makes them uniquely nasty: the database is almost always *correct* about what you asked it to do, so the bug lives in the gap between what you asked and what you meant. A query returns the wrong rows because your join dropped them, not because Postgres miscounted. An endpoint times out because your code fired 50,000 queries, not because any one was slow. Half of database debugging is refusing to blame the engine and instead asking, precisely, what it was told to do. The other half is knowing that Postgres has already written the answer into a system view — see [./tools.md](./tools.md) — and remembering to look.

## How this layer fails

The characteristic failure modes of a relational database aren't random; they cluster around the specific mechanisms the course covers. Knowing the taxonomy lets you pattern-match a symptom to a cause instead of flailing.

- **Correctness-of-result failures.** The query runs, returns rows, and the rows are *wrong*. The dominant cause is join semantics from L2: an `INNER JOIN` silently dropping parents that have no children when you meant `LEFT JOIN`, or a `LEFT JOIN + GROUP BY` inflating a count because someone counted `*` (which counts the NULL phantom row) instead of the child's PK. Runner-up: `SUM` over an all-NULL group returning `NULL` instead of `0` because nobody wrapped it in `COALESCE`. These never throw an error — they just quietly lie.
- **Volume-triggered performance cliffs.** Fine in dev, dead in prod. The archetype is the N+1 from L3 — query count scaling linearly with row count until the endpoint times out at production cardinality. Its cousin is the missing index (L5): a sequential scan that's instant on 1,000 rows and catastrophic on 10 million. Both are invisible at demo scale by construction.
- **Plan regressions.** A query that was fast for months suddenly isn't, with *no code change*. The planner's row-count statistics went stale (L5) — often after a bulk load or a data-distribution shift — and it flipped from an index scan to a sequential scan or a bad join order. Same SQL, different plan, cliff.
- **Concurrency anomalies.** The isolation failures of L6: a non-repeatable read or phantom that only manifests when two transactions interleave, so it reproduces one time in a thousand and never on your laptop. These are true heisenbugs — the act of stepping through in a debugger serializes the transactions and makes the bug vanish.
- **Lock and deadlock failures.** L7 territory: a hard `ERROR 40P01` deadlock aborting one transaction, or the subtler and more common `idle in transaction` session silently holding locks and pinning the vacuum horizon, starving everything downstream.
- **Replication-consistency failures.** L8's stale-read hazard: a user writes to the primary, reads from a lagging replica, and their own write is missing. This looks exactly like a lost write or a caching bug, and it isn't — it's physics.
- **Bloat and vacuum failures.** MVCC's dead tuples (L8) accumulating faster than autovacuum reclaims them, usually because a long-running transaction is holding the vacuum horizon back. Symptom: a table's on-disk size and scan time creep upward while its live row count is flat.
- **Migration and slot failures.** A schema change that locks a hot table under load (L9), or a logical replication slot no consumer is draining, quietly retaining WAL until the disk fills and the primary halts (L10).

## The triage sequence

The first fifteen minutes have an order, and the order exists because each step either localizes the fault or rules out the cheapest-to-check causes first.

**First — is it wrong, or is it slow?** These are completely different investigations and conflating them wastes the most time. *Wrong results* means you go straight to the query's join and aggregate semantics (L2/L3) — the engine is doing exactly what you asked. *Slow or hanging* means you go to load and locking. Establish which one you have before touching anything else.

**Second — did anything change?** Deploy, migration, data volume, traffic pattern? A query that was fine yesterday and is dying today is a *regression*, and regressions have a moment of onset you can bisect to. A query that was never fast is a *design* problem. These lead to opposite tactics, so you separate them immediately. "No code changed" specifically points at stale statistics or a crossed data-volume threshold, not at your application.

**Third — one query or the whole system?** If a single endpoint is slow, capture the exact SQL it emits (ORM log) and `EXPLAIN (ANALYZE, BUFFERS)` it. If *everything* is slow, don't chase one query — go to `pg_stat_statements` sorted by total time to find the workload's center of mass, and to `pg_stat_activity` to check for a stuck session poisoning the pool. The reason this ordering matters: drilling into one query's plan when the real problem is a lock-holding `idle in transaction` session is thirty wasted minutes staring at a blameless query.

**Fourth — is it contention?** If things are hanging rather than merely slow, `pg_stat_activity` for `idle in transaction` and long-`active` sessions, then `pg_locks` for the wait graph. Contention hides from single-query analysis because the query itself is fine — it's *waiting*, not *working*.

The through-line: cheap, decisive checks first (wrong-vs-slow, changed-vs-always), narrowing to expensive ones (plan reading, lock-graph tracing) only once you've ruled out the fast answers.

## Localizing the fault

The database gives you unusually clean ways to halve the search space. Use them instead of guessing.

- **Bisect the query, not just the code.** A complex query returning wrong or slow results: strip it to its core `FROM` + first join and confirm *that* is right, then add clauses back one at a time. The row count changing unexpectedly the moment you add a particular join tells you exactly which join is dropping or multiplying rows — that's your bug, isolated to one line.
- **Bisect scale to expose cliffs.** Suspect an N+1 or a missing index? Run the endpoint against 100 rows, then 10,000, and watch whether time grows linearly (an index/constant-work problem) or super-linearly (an N+1, whose *query count* — check `pg_stat_statements` calls delta — grows with cardinality). The shape of the growth curve localizes the class of bug before you read a single plan.
- **Bisect the plan by reading estimate-vs-actual.** In an `EXPLAIN ANALYZE` tree, walk down to the *first* node where the estimated row count diverges hard from the actual. Everything above that node inherited the lie; the divergence point is where the planner lost the plot, and it's almost always a stats problem on that specific table.
- **Bisect time with a regression window.** For a "it got slow last Tuesday" regression, the onset timestamp is a bisection axis: what deployed, migrated, or crossed a volume threshold in that window? A slow-query log with timestamps (see Setup that pays rent, [./tools.md](./tools.md)) turns "sometime recently" into a specific hour.
- **Bisect isolation to confirm a concurrency bug.** If you suspect an anomaly, re-run the exact scenario at a *stricter* isolation level (REPEATABLE READ instead of READ COMMITTED, per L6). If the bug disappears at the stricter level, you've confirmed it's an isolation anomaly and not a logic error — which also hands you one candidate fix.

## The hard bugs

These are the five that eat afternoons. Each has a way a staff engineer corners it.

**The N+1 that only wakes up in production.** Invisible in dev because the loop over three test rows fires four fast queries; lethal in prod where the loop fires 50,001. Corner it by making *query count* observable, not just latency: watch the `calls` delta in `pg_stat_statements` across one request, or read the ORM query log in dev. The tell is a single query shape with an enormous call count and a tiny mean time — a fast query run a pathological number of times. The fix is the L3 JOIN, but you can't fix what you can't see, so you instrument the count first.

**The plan regression with no code change.** The maddening one, because everyone's first instinct is "but we didn't change anything." You didn't — the *data* did, and the planner's statistics went stale, so it flipped to a bad plan for the same SQL. Corner it by comparing the current `EXPLAIN ANALYZE` against a known-good plan for the same query: look for a node type that changed (index scan → seq scan) and an estimate-vs-actual gap. Run `ANALYZE` on the suspect table to refresh statistics and re-check. If a bulk load or delete just happened, stale stats are the prime suspect before anything else.

**The isolation heisenbug.** Reproduces one time in a thousand, never under a debugger, because stepping through serializes the transactions and destroys the interleaving that caused it (L6). You cannot corner this by re-running and hoping. You corner it by *reasoning about the interleaving*: identify the two transactions, ask what one reads that the other writes, and map it to a named anomaly — non-repeatable read (same row, two values) or phantom (same predicate, different row set). Once you can name the anomaly, the isolation level that forbids it is the fix, and you've turned a probabilistic ghost into a deterministic one.

**The lock-holding zombie transaction.** Everything downstream is blocked or vacuum has stopped reclaiming space, and no single query is obviously at fault. The culprit is a session `idle in transaction` — code opened a transaction, did one thing, and never committed (often an app that started a transaction then went to make a slow network call, or an errored request that never rolled back). It holds its locks and pins the MVCC snapshot horizon, so both contention *and* bloat trace back to it. Corner it by querying `pg_stat_activity` for `idle in transaction` ordered by duration — the oldest one is very often your entire incident.

**The undrained replication slot filling the disk.** The 3am page: disk usage climbing steadily on the primary with no obvious write growth. A logical slot (L10) whose consumer died or wedged retains WAL indefinitely because Postgres refuses to discard segments any slot still needs. Corner it via `pg_replication_slots` — an inactive slot with large retained-WAL bytes is the smoking gun. The trap is that the consumer *process* may still look alive while silently failing to advance its slot, so you check the retention bytes, not just whether the consumer is up.

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves you from confidently debugging the wrong thing.

- **"The data disappeared after we deployed" → looks like a lost write, is usually replication lag.** The user wrote to the primary and immediately read from a lagging replica (L8). It's not lost; the replica just hasn't replayed it. The tell: it reappears on refresh a moment later. Don't go hunting through write logs for a bug that isn't there.
- **"The count is off by a bit" → looks like a data-integrity bug, is usually a join/aggregate artifact.** A `LEFT JOIN + GROUP BY` counting `*` instead of the child PK inflates counts by the phantom NULL row (L2); a fan-out join multiplies a SUM. The data is fine; the query is over- or under-counting. Check the join semantics before you suspect corruption.
- **"It's slow, so it needs an index" → often the index already exists and isn't being used.** The planner may be ignoring a perfectly good index because its statistics are stale and it mis-estimates the row count, or because the index column order doesn't match the query's filter shape (L5). Adding another index does nothing; `EXPLAIN` reveals it was never a missing-index problem.
- **"Reads are slow, blame the query" → the query is fine, a writer is holding a lock.** Under MVCC, plain reads don't block on writers (L7), so a *blocked* read specifically means someone took an explicit lock (`SELECT … FOR UPDATE`, or DDL). The query plan is blameless; the cause is in `pg_locks`, not `EXPLAIN`.
- **"Autovacuum is broken, the table keeps bloating" → autovacuum is running fine, a long transaction is holding the horizon.** Vacuum cannot reclaim tuples still potentially visible to an open transaction (L8). The fix isn't tuning autovacuum harder; it's finding and killing the ancient `idle in transaction` session pinning the snapshot.
- **"The migration is hung" → it may be blocked behind an unrelated lock, not slow itself.** A schema change (L9) can sit waiting to acquire a lock that a long-running query or idle transaction holds on the same table. It's not the DDL that's slow; it's queued. Check `pg_locks` before assuming the migration itself is the problem.

## When to stop debugging

The staff-level judgment that separates a senior engineer from a thorough one: root-causing and mitigating are different activities, and in an active incident *mitigation comes first*. Users don't care why the disk filled; they care that the site is down. You stabilize, then you investigate.

You stop root-causing and stabilize when the symptom is actively harming users and you have a reversible lever:

- **Roll back first when a deploy or migration is the onset.** If the timeline points at a change and the change is reversible, revert it and restore service *before* you understand the mechanism. Understanding is a luxury you buy back with a stable system. The expand/contract discipline (L9) exists precisely so schema changes stay individually reversible for this reason.
- **Mitigate the disk-fill immediately.** An undrained slot filling the disk toward a hard stop is not the moment for a leisurely investigation — the primary going read-only or crashing is far worse than the CDC gap. Restart or drop-and-recreate the consumer to relieve WAL retention *now*, diagnose the wedge after.
- **Kill the zombie transaction, then find who opened it.** An `idle in transaction` session strangling the system gets terminated to restore service; the code path that leaked it gets fixed afterward, calmly.
- **Reach for the primary when lag is the problem.** If replication lag is breaking read-your-writes for users right now, route the affected reads to the primary as a stopgap while you address the lag's cause. It costs some primary load; it buys correctness immediately.

Preserve evidence *while* you stabilize, because the mitigation often destroys the crime scene. Before you kill a stuck session, capture the `pg_stat_activity` and `pg_locks` rows — they vanish the instant the connection closes. Before you drop and recreate a wedged slot, record its retained-WAL bytes and last position. Before you `ANALYZE` a table to fix a bad plan, save the current `EXPLAIN ANALYZE` output — refreshing statistics erases your only proof of what the bad plan was. The discipline is: snapshot the transient state, *then* pull the lever. A stabilized system with preserved evidence lets you root-cause at your own pace; a stabilized system with the evidence wiped leaves you waiting, tense, for the incident to recur so you can finally see it.

## See also

- [./tools.md](./tools.md) — the instrument panel these techniques operate; every view and setting named here lives there.
- [./high-level-lesson.md](./high-level-lesson.md) — the 10-level course and glossary; the concept ground truth (this guide's overview file; there is no separate concepts.md).
- [./L03-normalization-n-plus-one.md](./lessons/L03-normalization-n-plus-one.md) — the N+1 anti-pattern and its fix in depth.
- [./L07-deadlock-mvcc.md](./lessons/L07-deadlock-mvcc.md) — deadlocks, MVCC, and lock-holding sessions.
- [./L08-replication-lag-ryw.md](./lessons/L08-replication-lag-ryw.md) — stale reads, vacuum, and bloat.
- [../database-migrations-schema-evolution/_index.md](../database-migrations-schema-evolution/_index.md) — safe, reversible schema change under load.
- [../query-optimization/_index.md](../query-optimization/_index.md) — plan regressions and index tuning at depth.
- [../distributed-systems/_index.md](../distributed-systems/_index.md) — replication consistency in the broader distributed context.
