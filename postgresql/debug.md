# PostgreSQL: Debugging at Staff Level

> When the database is the suspect: how a staff engineer triages, bisects, and corners the classic Postgres failures — and knows when to stop root-causing and just stabilise.

Debugging Postgres is different from debugging application code because the database is a stateful, concurrent, self-maintaining system with a mind of its own. The same query with the same code can be fast for a month and then fall off a cliff — not because anything you wrote changed, but because statistics drifted, a table bloated, a plan flipped, or a long transaction pinned the cleanup horizon. The failures are rarely in the SQL text; they are in the *interaction* between your workload and the engine's bookkeeping. This playbook is about reading that interaction fast, under pressure, without thrashing.

It leans on the vocabulary from [the concepts ladder](./concepts.md) — MVCC, dead tuples, plan nodes, isolation levels, autovacuum, replica lag — and on the instruments catalogued in [the tools guide](./tools.md). Read those first if a term here feels ungrounded.

---

## How this layer fails

Postgres failures cluster into a handful of characteristic shapes. Learn to recognise the *shape* and you've already halved the search space.

- **Plan regressions.** A query that was fast gets slow with no code change. The planner's row estimates drifted (stale statistics after a big data change), a value crossed a selectivity boundary, or the data distribution shifted — and the planner flipped from an index scan to a sequential scan, or from a Hash Join to a Nested Loop that now executes its inner side hundreds of thousands of times. The SQL is identical; the *plan* is not.

- **Bloat and vacuum starvation.** UPDATE and DELETE don't remove rows; they leave dead tuples that autovacuum must later reclaim. When autovacuum falls behind — or a long-running transaction holds back the cleanup horizon so it *can't* reclaim — tables and indexes swell with dead space. Scans read more pages to find the same live rows, index-only scans stop working, and everything gradually slows. This is the quintessential Postgres slow-motion failure: nothing breaks, everything just degrades.

- **Lock contention and deadlocks.** Queries stop *running* and start *waiting*. A migration takes a lock that blocks reads; two transactions grab the same rows in opposite order and deadlock; a forgotten `idle in transaction` session holds a lock indefinitely. The symptom is hanging, not slowness — a crucial distinction, because it points at a completely different set of tools.

- **Connection exhaustion.** Each Postgres connection is a backend *process*, so connection count is a hard resource ceiling. An application that opens connections faster than it closes them, or a pool sized past what the server can bear, produces `too many clients` errors and a database that rejects new work while the existing work looks fine.

- **Transaction ID wraparound pressure.** On very high-write databases, if autovacuum cannot freeze old rows fast enough, Postgres will start screaming warnings and, at the limit, refuse new writes to protect the cluster from wraparound corruption. Rare, existential, and always the downstream consequence of vacuum having been losing a race you weren't watching.

- **Replica lag and read-after-write surprises.** With asynchronous replication, a read replica trails the primary. Code that writes to the primary and immediately reads from a replica sees stale data — a "bug" that is really a consistency-model mismatch, not a defect.

- **Isolation anomalies.** Under the default Read Committed, or even Repeatable Read, concurrent transactions can interleave in ways that violate an invariant the code assumed — most notoriously *write skew*, where two transactions each read a set and update a disjoint part based on what they read, and both commit into an inconsistent whole. These manifest as impossible data, only under concurrency, usually only in prod.

---

## The triage sequence

The first fifteen minutes decide whether you converge or thrash. The order below is deliberate, and the reasoning behind the order matters more than the steps.

**First: separate "slow" from "stuck."** Before anything else, look at `pg_stat_activity` and ask whether backends are *active* (running, burning CPU/IO) or *waiting* (parked on a `wait_event`). This one fork routes the entire investigation. Active-and-slow is a planning or bloat problem and sends you toward `EXPLAIN` and the statistics views. Waiting-and-stuck is a contention problem and sends you toward `pg_locks`. Guess wrong here and you'll spend twenty minutes reading plans for a query whose only problem was that it sat behind a lock.

**Second: is it one query or the whole box?** If it's slow, go to `pg_stat_statements` sorted by total time. Either one statement dominates (you have your suspect — take it to `EXPLAIN ANALYZE`) or the load is diffuse across many statements (suspect a systemic cause: bloat, a connection storm, a failing replica shifting read load, or a resource ceiling). Naming *scope* before *cause* stops you from deep-diving a single query when the real story is system-wide.

**Third: find the oldest transaction.** Sort active backends by transaction start time and look at the eldest. A single long-lived transaction is disproportionately destructive — it pins MVCC's cleanup horizon so autovacuum cannot reclaim dead tuples *anywhere*, it may hold locks that queue everyone behind it, and it is the most common root cause that *looks* like a broad, mysterious, whole-database slowdown. Checking it early is cheap and frequently ends the investigation outright.

The logic of this order: you move from *cheapest, most-discriminating signal* to *most-specific diagnosis*. The slow-versus-stuck fork costs one glance and eliminates half the tools. Scope costs one query and eliminates half of what's left. The oldest-transaction check costs one more and catches the single most common systemic culprit. Only after those three do you commit to the expensive, narrow work of reading a specific plan.

---

## Localizing the fault

The core question in every Postgres investigation is the same: *is the problem in the query, or in the state of the database the query runs against?* That is your first cut, and it halves the search space.

**Cut 1 — same query, different environment.** Run the exact suspect query against a replica, a staging clone, or a point-in-time restore. If it's fast there and slow in prod, the query text is exonerated and the problem is *state*: bloat, statistics, cache warmth, or contention specific to the live database. If it's slow everywhere, the problem is intrinsic to the query or the data shape, and you focus on the plan. This single comparison is the highest-leverage bisection you have.

**Cut 2 — plan or execution.** Compare `EXPLAIN` (estimate only, doesn't run) against `EXPLAIN ANALYZE` (runs, shows reality). If the *plan itself* looks wrong before it even runs — a sequential scan where an index exists, an estimate wildly off — the problem is the planner's information (statistics). If the plan looks reasonable but *actual* time balloons at one node, the problem is execution reality: a misestimate feeding a bad join, or pages that had to come from disk. `BUFFERS` splits that last question further into I/O versus CPU.

**Cut 3 — find the first diverging node.** Within a single plan, read bottom-up and locate the *deepest* node where estimated rows and actual rows diverge by an order of magnitude. Everything above that node is downstream damage; the divergence point is the root. This is bisection *inside* the plan tree — you don't reason about the whole tree, you binary-search for the origin of the lie.

**Cut 4 — time-bisect the regression.** For "it was fine last week," bisect on *time*, not code. What changed between then and now? A data-volume threshold crossed, a bulk load without a follow-up `ANALYZE`, an autovacuum that stopped keeping up, a new index that shifted a plan, a migration. The suspect list for a Postgres regression is usually about state changes over time, not deploys — which is exactly why teams miss it looking only at their own commit log.

---

## The hard bugs

**The plan flip (a heisenbug by nature).** A query is fast 99% of the time and catastrophically slow the other 1%, and every time you run it by hand it's fast — so it looks unreproducible. The cause is usually a parameter value with atypical selectivity, or statistics that drift and occasionally push the planner across a cost boundary into a different plan. A staff engineer corners this by refusing to trust the manual re-run, which always shows the *good* plan and hides the crime. Instead you set `auto_explain` to capture the *actual* plan of slow executions as they happen, so the recorder catches the bad plan in the act. Once you can see the flip, the fix is usually to give the planner better information (extended/multi-column statistics, a fresh `ANALYZE`) so it stops mis-estimating that value.

**Bloat that hides behind a healthy-looking query.** The query plan is fine, the index exists and is used, yet it keeps getting slower. The culprit is dead tuples: the table has swollen so scans read many more pages to return the same live rows, and the visibility map has decayed so index-only scans quietly fall back to heap fetches. `EXPLAIN` looks innocent because the *plan* is correct — the pages are just mostly ghosts. You corner it with `pg_stat_user_tables` (rising dead tuples, stale last-autovacuum) confirmed by a bloat query or `pgstattuple`, then remediate by fixing *why* vacuum fell behind — very often a long transaction pinning the horizon, or autovacuum tuned too gently for the write rate — rather than reaching for `VACUUM FULL`, which takes an exclusive lock and is the wrong tool on a live system.

**Write skew under Repeatable Read.** Two transactions each check an invariant, each see it satisfied, each act, and together they violate it — the classic being two on-call engineers both marking themselves off-shift because each saw the other still on. It appears only under concurrency, only in prod, and is invisible to single-threaded testing. A staff engineer reproduces it deliberately with two concurrent sessions to confirm the anomaly, then fixes it structurally: promote the critical path to Serializable (SSI will detect the dangerous interleaving and abort one transaction) *and* wrap that path in a serialization-failure retry loop, because Serializable without retry logic just converts silent corruption into loud errors.

**The `idle in transaction` phantom.** Everything is slow, or bloat is climbing, or a lock is held, and no *running* query explains it — because the offender isn't running. A backend opened a transaction and went idle (a bug in application transaction handling, a connection returned to a pool without commit/rollback, a debugger paused at a breakpoint). It still holds its snapshot, pinning the cleanup horizon and possibly a lock, indefinitely. You corner it by looking for `idle in transaction` states in `pg_stat_activity` sorted by age, and you fix the *code path* that leaks the open transaction — killing the session only clears the symptom.

**The deadlock that isn't in the lock view.** Two operations grab resources in opposite order and deadlock; Postgres's deadlock detector aborts one of them with an error. By the time you look at `pg_locks`, the deadlock has already resolved itself and left no trace there — so the live lock view is the wrong place to look. The evidence lives in the *server log's* deadlock report, which names both statements and the lock cycle. A staff engineer reads that report to find the ordering conflict, then fixes it by enforcing a consistent lock-acquisition order across the offending code paths.

---

## False trails

**"CPU is high, so we need a bigger box."** High CPU on the database is far more often a *symptom* of a bad plan doing enormous unnecessary work — a Nested Loop grinding through hundreds of thousands of inner iterations because of a row misestimate — than of genuine under-provisioning. Scaling the instance masks it for a while and doubles the bill; fixing the estimate makes the CPU evaporate. Look at the plan before you look at the invoice.

**"There's a lock, so locking is the problem."** A lock *wait* is usually the last link in a chain, not the cause. The lock is held by a transaction that is slow or idle for some *other* reason — a bad plan, or a leaked `idle in transaction` session. Chasing the lock itself, rather than walking the blocking chain to its head, treats the symptom. Always find who holds the lock and *why they won't let go*.

**"The query is slow, so we need an index."** Sometimes. But if the table is bloated, or statistics are stale, or the query already has a fine index and the real cost is heap fetches from a decayed visibility map, a new index adds write-amplification tax without fixing the cause — and an index the planner never chooses is pure overhead. Confirm the plan is actually blocked on a missing access path before adding one.

**"It's slow in prod but fast in staging, so prod hardware is the problem."** Usually it's not hardware — it's *state and settings*. Prod has more data (crossing a selectivity threshold into a different plan), a colder or differently-warmed cache, real bloat, and often different planner GUCs. Run `EXPLAIN (ANALYZE, BUFFERS, SETTINGS)` in both places and compare the plans and the settings before you blame the machine.

**"The average latency is fine, so the database is healthy."** Averages launder tail pain. A query with a healthy mean can hide a vicious p99 caused by an occasional plan flip, a lock wait, or a checkpoint. `pg_stat_statements` totals and means will look calm while a fraction of requests suffer badly — the average is the most reassuring and most misleading number on the dashboard.

---

## When to stop debugging

Root cause is a luxury the outage clock doesn't always afford. A staff engineer knows the difference between an interesting diagnostic problem and an active bleed, and switches from *understanding* to *stabilising* the moment users are being harmed and a safe mitigation exists.

**Mitigate first when the bleed is active and a lever is at hand.** If one forgotten `idle in transaction` session or one runaway query is choking the database, ending that session or cancelling that statement restores service *now* — you can understand how it got leaked afterward, from a stabilised system. If a bad migration is holding a lock that's blocking reads, killing or rolling it back is almost always right; the migration can be redesigned to acquire its lock more gently and retried later. If a plan flip is hammering prod, a targeted `ANALYZE` to refresh statistics, or nudging the workload off the pathological value, buys breathing room before the deeper fix. The judgment: *is continuing to root-cause costing users more than a clean mitigation would cost me in lost evidence?* When yes, stabilise.

**Roll back rather than fix forward when the change is recent and reversible.** If the degradation started right after a deploy, a migration, or a config change, and that change can be cleanly reversed, reverting is faster and lower-risk than diagnosing on a live system — you turn an open-ended investigation into a bounded, known-good state.

**Preserve evidence while you stabilise — this is the staff discipline that separates a clean incident from a repeat.** Before you kill the session or roll back, spend the thirty seconds to capture what the post-mortem will need: snapshot the relevant `pg_stat_activity` and `pg_locks` rows, save the `pg_stat_statements` top offenders, grab the `auto_explain` or slow-query log entries and the server-log deadlock reports for the incident window, and note the timestamps. The failure mode to avoid is killing the culprit, restoring service, and then having *no evidence left* to explain what happened — which guarantees you meet the same outage again next week. Stabilise the system and preserve the crime scene in the same motion.

---

## See also

- [Tools — the instrument panel](./tools.md) — the diagnostic instruments this playbook wields, each with its power move and blind spot.
- [Concepts ladder — the route up](./concepts.md) — MVCC, plan nodes, isolation levels, and the vocabulary every move here assumes.
- [Query optimization](../query-optimization/_index.md) — deeper on turning a diagnosed slow query into a fast one.
- [Database internals](../database-internals/_index.md) — what's happening beneath the plan nodes, tuples, and buffers you're reading here.
- [Zero-downtime operations](../zero-downtime-operations/_index.md) — running the migrations and lock-sensitive changes that cause many of the contention failures above, without the outage.
