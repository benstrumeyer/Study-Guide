# Relational Databases — Concepts

The route up. One section per lesson, each with a **Cluster** (the ideas that lesson binds
together) and a **Handle** (the one sentence to carry forward). The point of this file is the
*order*: why each rung is where it is, and what would break if you skipped it.

Level definitions live in [rubric.md](./rubric.md). The whole ladder as one readable file is
[high-level-lesson.md](./high-level-lesson.md).

## The shape of the ladder

The ten lessons are not ten topics. They are three movements, and each movement only makes
sense once the previous one is reflex.

```mermaid
flowchart TD
    subgraph M1["Movement 1 — Express it (L01-L04)"]
        L1["L01 typed tables<br/>SELECT / WHERE / ORDER BY"] --> L2["L02 keys and joins"]
        L2 --> L3["L03 normalization<br/>and the N+1"]
        L3 --> L4["L04 window functions<br/>and CTEs"]
    end
    subgraph M2["Movement 2 — Survive it (L05-L08)"]
        L5["L05 indexes and<br/>the query planner"] --> L6["L06 isolation levels"]
        L6 --> L7["L07 deadlocks and<br/>lock ordering"]
        L7 --> L8["L08 replication lag<br/>and read-your-writes"]
    end
    subgraph M3["Movement 3 — Evolve it (L09-L10)"]
        L9["L09 expand / contract<br/>migration"] --> L10["L10 CDC from the WAL"]
    end
    L4 --> L5
    L8 --> L9
```

Movement 1 asks *can you say what you want*. Movement 2 asks *does it still hold when many
people ask at once*. Movement 3 asks *can you change it without stopping*. Every rung in
movement 2 assumes you can already write the query it is making fast or safe, and both rungs
in movement 3 assume you know what the WAL and MVCC are doing — which is why L08 has to come
before them.

---

## L01 — SQL query sandbox
[lesson](./lessons/L01-query-sandbox.md)

**Cluster:** schema as named typed columns · `numeric` vs `float` for money · `timestamptz`
vs bare `timestamp` · `uuid` vs a sequential key · `SELECT` / `WHERE` / `ORDER BY` ·
declarative retrieval.

**Handle:** *A table is a contract, and SQL describes what you want rather than how to get it.*

This is first because the type decisions are the earliest ones that are expensive to undo.
`numeric` is not a preference — IEEE-754 cannot represent `0.1` exactly, so currency
arithmetic on `float` accumulates error that no later lesson can repair. `timestamptz` stores
a UTC instant; the bare `timestamp` drops the offset and corrupts silently when a server or a
user moves timezone. And the declarative framing set up here is what makes L05 possible at
all: because you said *what* and not *how*, there is a planner with freedom to choose, and
choosing well is a skill you can learn.

The one habit to leave with: no `ORDER BY` means no guaranteed order, however stable it looks.

---

## L02 — Join visualizer
[lesson](./lessons/L02-join-visualizer.md)

**Cluster:** primary key as uniqueness plus an automatic B-tree index · foreign key as an
engine-enforced constraint · `INNER JOIN` · `LEFT JOIN` and its NULL-filled right side ·
`GROUP BY` with aggregates · `COUNT(o.id)` vs `COUNT(*)` · `COALESCE(SUM(…), 0)`.

**Handle:** *Know which rows survive before you run the query.*

Joins come second because everything above them is unreadable without them, and because the
single most common SQL error is not syntax — it is a row count you did not predict. A
one-to-many join duplicates the parent; a `LEFT JOIN` keeps a parent that matched nothing and
fills the right side with NULL. Both of those facts detonate at the next step, aggregation:
after a `LEFT JOIN`, `COUNT(*)` counts the all-NULL row and reports 1 where the truth is 0,
while `COUNT(o.id)` ignores NULL and reports 0. That is not trivia. It is why L03's fix
works and why L04's window frames are worth learning.

```mermaid
flowchart LR
    C["customers<br/>Alice, Bob, Carol, Dave"] --> J{"join type?"}
    O["orders<br/>FK customer_id"] --> J
    J -->|INNER| I["matched pairs only<br/>Alice twice, Dave dropped"]
    J -->|LEFT| L["every customer kept<br/>Dave present, order cols NULL"]
    I --> G["GROUP BY customer<br/>COUNT, SUM per group"]
    L --> G
    G --> N["COUNT(*) counts the NULL row<br/>COUNT(o.id) does not"]
```

---

## L03 — Normalization & the N+1 problem
[lesson](./lessons/L03-normalization-n-plus-one.md)

**Cluster:** 1NF atomic values · 2NF no partial dependency · 3NF no transitive dependency ·
foreign key + `UNIQUE` as enforcement · deliberate denormalization · the N+1 query pattern ·
the join that replaces it · B-tree index on the FK column.

**Handle:** *Store each fact once, then traverse the relationship in one round trip — not N.*

This rung pairs a design idea with its operational consequence on purpose, because they are
the same idea seen twice. Normalization splits a fact out into its own table; that split
creates a relationship; and the moment there is a relationship, application code can traverse
it badly. The N+1 is exactly that bad traversal: one query for the parents, then one query per
parent. It is invisible in development at five rows and causes timeouts in production at fifty
thousand, which is why it survives code review so reliably.

Two details that carry forward. First, a foreign key does *not* create an index — you add it,
or every child lookup is a sequential scan, and under N+1 you pay that scan N times. That
observation is the seed of L05. Second, denormalization is legitimate when chosen consciously
for read performance; the failure mode is duplicating a fact by accident.

---

## L04 — Window functions, CTEs & leaderboard
[lesson](./lessons/L04-window-functions.md)

**Cluster:** `OVER (…)` as the window frame · `ROW_NUMBER` / `RANK` / `DENSE_RANK` and tie
behaviour · `PARTITION BY` · `ROWS UNBOUNDED PRECEDING` running totals · CTEs as named
intermediate results · CTE vs correlated subquery · `WITH RECURSIVE` anchor and recursive step.

**Handle:** *Let each row see its neighbours without deleting anyone from the result.*

L02 taught you to collapse rows with `GROUP BY`. L04 is the complement: keep every row and
attach what the group knows. That is the whole meaning of `OVER` — no `OVER` is an aggregate
that collapses, `OVER` is a window that does not. The three ranking functions differ only in
what ties do, and the difference is real: scores `450, 450, 420` rank as `1, 1, 3` under `RANK`
and `1, 1, 2` under `DENSE_RANK`.

CTEs sit here rather than earlier because their payoff is proportional to query complexity, and
this is the first lesson where queries get complex. The performance argument is concrete: a
correlated subquery re-runs once per row, a CTE computes the intermediate result once and the
outer query joins it like a table. `WITH RECURSIVE` earns its place separately — it is the only
standard SQL construct that can walk a tree or graph of arbitrary depth, anchor rows first, then
the recursive step joined back to the running result until nothing new appears.

This closes movement 1. From here nothing new is expressible; everything is about cost and
concurrency.

---

## L05 — Index types & query planning
[lesson](./lessons/L05-index-types.md)

**Cluster:** heap pages and the sequential scan · B-tree / hash / GIN / GiST · composite index
column order · partial index · covering `INCLUDE` index and the index-only scan · the planner's
cost estimate · `EXPLAIN (ANALYZE, BUFFERS)` · estimated vs actual rows · `ANALYZE`.

**Handle:** *An index is only useful if the planner can use it for the query you actually run.*

Movement 2 opens here because indexing is where the declarative bargain from L01 gets settled.
You never told the engine how to find rows, so it estimates the cost of each access path and
picks the cheapest — and your job is to make a cheap path exist and to verify which one it took.

Choose the structure by what the value *is*: B-tree when order is meaningful (equality, ranges,
`ORDER BY`), hash for bare equality, GIN when you query elements *inside* a value, GiST for
user-defined types like geometry and ranges. Then choose the shape by what the query does —
composite column order must match the predicate, a partial index shrinks to the slice you
actually read, a covering index puts every needed column in the leaf so the heap is never
touched.

```mermaid
flowchart TD
    Q["WHERE user_id = ?<br/>AND created_at > ?<br/>ORDER BY created_at DESC"] --> A{"index available?"}
    A -->|none| S["Seq Scan<br/>reads every row"]
    A -->|"B-tree on user_id"| B["Index Scan<br/>range still resolved heap-side"]
    A -->|"composite (user_id, created_at)"| C["Index Scan<br/>equality + range + sort from index"]
    A -->|"partial, WHERE status='shipped'"| P["Index Scan<br/>same plan, much smaller index"]
    A -->|"covering, INCLUDE (amount, status)"| V["Index-Only Scan<br/>zero heap blocks"]
    S --> E["EXPLAIN (ANALYZE, BUFFERS)"]
    B --> E
    C --> E
    P --> E
    V --> E
    E --> R{"estimated rows<br/>far from actual?"}
    R -->|yes| N["stale statistics — run ANALYZE"]
    R -->|no| K["compare cost, actual time,<br/>heap blocks vs the no-index baseline"]
```

The discipline the lesson enforces: measure the no-index baseline *first*, then change one
thing. Percentage improvement against nothing is not a number.

---

## L06 — Isolation levels & phantom reads
[lesson](./lessons/L06-isolation-levels.md)

**Cluster:** the transaction as a unit · dirty read · non-repeatable read · phantom read ·
READ UNCOMMITTED → READ COMMITTED → REPEATABLE READ → SERIALIZABLE · MVCC snapshots ·
per-statement vs per-transaction snapshot.

**Handle:** *The isolation level decides how much of the outside world leaks into a transaction
while it runs.*

Now that one query is fast, the question becomes what a query means while other people are
writing. The three anomalies are distinguished by exactly what changed under you: uncommitted
data you should never have seen (dirty), the same row with a different value (non-repeatable),
or the same `WHERE` returning a different *set* of rows (phantom).

The mechanism is the part worth holding: MVCC tags every row version with visibility
information, so a reader sees a consistent snapshot without blocking a writer. At READ COMMITTED
each statement takes a fresh snapshot, which is precisely why a phantom appears. At REPEATABLE
READ the snapshot is fixed at the transaction's first read, which is precisely why it does not.
The anomaly is not a bug — it is the level doing what you asked.

```mermaid
sequenceDiagram
    participant A as "Txn A (chosen level)"
    participant DB as Postgres
    participant B as "Txn B (separate connection)"
    A->>DB: BEGIN ISOLATION LEVEL ...
    A->>DB: SELECT count(*) WHERE color='red'
    DB-->>A: 3 (snapshot fixed here if REPEATABLE READ)
    B->>DB: INSERT one more red row, autocommit
    DB-->>B: committed
    A->>DB: identical SELECT count(*) again
    DB-->>A: READ COMMITTED gives 4, REPEATABLE READ gives 3
    A->>DB: COMMIT
```

The trade runs both ways, and saying only one half is the giveaway: too loose and you get
heisenbugs that only appear under load, too strict and you pay in serialization failures and
lock contention.

---

## L07 — Deadlocks & the lock-ordering fix
[lesson](./lessons/L07-deadlock-mvcc.md)

**Cluster:** row-level locks from `SELECT … FOR UPDATE`, `UPDATE`, `DELETE` · locks held until
commit or rollback · the wait-for cycle · the deadlock detector and `ERROR 40P01` · victim
selection · `xmin`/`xmax` and why readers take no lock · lock ordering as a convention ·
`pg_locks`, `pg_stat_activity`, `deadlock_timeout`.

**Handle:** *A deadlock is a cycle, and a convention about acquisition order is what makes a
cycle impossible.*

L06 explained why readers do not block. L07 is the other half of the same MVCC story: writers
on the same row *must* serialize, so they take row-level locks, and locks held across a
transaction can form a cycle. A holds row 1 and wants row 2 while B holds row 2 and wants row 1
— neither will yield, so the detector finds the cycle in the wait-for graph and rolls one side
back.

The fix is the reason this lesson is a rung and not a footnote. It is not "retry harder" and it
is not a Postgres feature — it is a convention. If every caller acquires resources in the same
order, the cross-hold that a cycle requires can never form; the second party simply waits, then
proceeds. Retrying treats the symptom and leaves the cycle in the code.

---

## L08 — Replication lag & read-your-writes
[lesson](./lessons/L08-replication-lag-ryw.md)

**Cluster:** WAL written before acknowledgement · streaming replication and replay · lag as
`pg_current_wal_lsn()` minus `pg_last_wal_replay_lsn()` · the stale-read hazard · read-your-writes
by LSN comparison, with wait or primary fallback · session-scoped guarantee · MVCC dead tuples
and bloat · `pg_stat_user_tables` · `VACUUM ANALYZE` and autovacuum.

**Handle:** *A replica is always behind; the only person who must not notice is the one who just
wrote.*

This rung closes movement 2 by widening the frame from one instance to several, and it does the
essential setup for movement 3 by introducing the WAL. Both matter. The consistency story is
that reads spread across replicas are eventually consistent, and the one user for whom that is
unacceptable is the author of the write — capture the primary's LSN after the write, compare it
to the replica's replay LSN, and either wait or fall back to the primary. Everyone else keeps
eventual consistency, which is fine.

The bloat story is the same MVCC from L06 and L07 seen from the operations side: nothing is
overwritten in place, so updates and deletes leave dead tuples that occupy disk. `VACUUM ANALYZE`
marks that space reusable and refreshes the planner statistics that L05 depends on — it does not
hand bytes back to the OS. That connection is worth holding: a bloated table with stale
statistics is a slow-query problem wearing an operations costume.

---

## L09 — Online schema migration: expand / contract
[lesson](./lessons/L09-expand-contract-migration.md)

**Cluster:** rolling deploy with two app versions live · `ADD COLUMN` nullable as a
metadata-only change on Postgres 11+ · batched backfill with short-lived locks · the
`WHERE … IS NULL` drain predicate · `SET NOT NULL` then `DROP COLUMN` · `NOT VALID` plus
`VALIDATE CONSTRAINT` · generalising past renames.

**Handle:** *Never let the schema disagree with any version of the application that is currently
running.*

Movement 3 opens with the realisation that a migration is a *deploy*, not a statement. During a
rolling deploy the old and new application versions are both hitting the same schema, so a
single `ALTER TABLE … RENAME COLUMN` breaks the old version the instant it lands. Expand /
contract removes that instant entirely by keeping both columns alive across a window.

```mermaid
flowchart TD
    P0["Phase 0 — baseline<br/>full_name only, v1 in production"] --> P1
    P1["Phase 1 — expand<br/>ADD COLUMN display_name, nullable, no default"] --> W1["metadata-only, no rewrite, no lock<br/>v1 writes full_name, v2 writes both"]
    W1 --> P2["Phase 2 — backfill<br/>batched UPDATE WHERE display_name IS NULL"]
    P2 --> W2["short-lived row locks per batch<br/>loop until the predicate drains"]
    W2 --> CH{"any NULL left?"}
    CH -->|yes| P2
    CH -->|no| P3["Phase 3 — contract<br/>SET NOT NULL, then DROP COLUMN full_name"]
    P3 --> W3["safe only once every server runs v2<br/>drop is a metadata operation"]
```

Two things generalise. The safety check before contracting — refuse if any NULL remains — is
the pattern, not the detail. And the same three phases handle type changes, splitting one column
into two, adding a non-nullable column, and tightening constraints.

---

## L10 — CDC pipeline from the Postgres WAL
[lesson](./lessons/L10-cdc-wal-pipeline.md)

**Cluster:** the WAL as the crash-safety record that already exists · logical replication as a
decoded table-level view of it · publication as the table list · replication slot as a durable
named cursor · WAL retention while a slot lags · `test_decoding` vs `pgoutput` ·
`pg_logical_slot_get_changes` (advances) vs peek (does not) · sinks applying upserts and deletes
· `pg_replication_slots`.

**Handle:** *The log the database already keeps for its own safety is the cleanest integration
point you will ever get.*

Last rung, and it depends on nearly everything before it. It needs the WAL from L08, the
transaction boundaries from L06, and the awareness from L03 that the alternative — application
code writing to the database and then to a search index and then to a cache — is where
duplicated facts and drift come from. CDC removes that entirely: the application writes once,
and the fan-out is infrastructure.

```mermaid
flowchart LR
    APP["application<br/>ordinary INSERT / UPDATE / DELETE"] --> PG["Postgres heap"]
    APP --> WAL["WAL<br/>written before acknowledgement"]
    WAL --> LOG["logical decoding<br/>publication selects the tables"]
    LOG --> SLOT["replication slot<br/>durable named cursor"]
    SLOT --> DEC{"decoder plugin"}
    DEC -->|test_decoding| H["human-readable lines<br/>for learning and debugging"]
    DEC -->|pgoutput| BIN["binary protocol<br/>production tooling and standbys"]
    H --> SINK["sinks apply upserts and deletes<br/>search index, cache, warehouse"]
    BIN --> SINK
    SLOT --> RISK["never drained means<br/>WAL is retained and disk fills"]
```

The slot is the whole lesson in one object. Because Postgres will not discard WAL a slot has not
confirmed reading past, a consumer can go offline briefly and lose nothing — and an inactive slot
nobody drains will fill the disk. Same property, both directions. Knowing that is the difference
between using CDC and operating it.

---

## Where to go next

Depth companions for each half of this ladder — schema design upstream of L01, plan reading
beyond L05, storage internals under L05–L07, the full migration discipline behind L09, and where
an L10 stream normally lands — are listed at the bottom of [_index.md](./_index.md).
