Relational Databases. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/high-level-lesson.md)
5. [Query Sandbox](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/lessons/L01-query-sandbox.md)
6. [Join Visualizer](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/lessons/L02-join-visualizer.md)
7. [Normalization N Plus One](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/lessons/L03-normalization-n-plus-one.md)
8. [Window Functions](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/lessons/L04-window-functions.md)
9. [Index Types](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/lessons/L05-index-types.md)
10. [Isolation Levels](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/lessons/L06-isolation-levels.md)
11. [Deadlock Mvcc](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/lessons/L07-deadlock-mvcc.md)
12. [Replication Lag Ryw](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/lessons/L08-replication-lag-ryw.md)
13. [Expand Contract Migration](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/lessons/L09-expand-contract-migration.md)
14. [Cdc Wal Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/lessons/L10-cdc-wal-pipeline.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/relational-databases/dictionary.md)


Part 1. Index.

Relational Databases.

The ladder.
SQL query sandbox, Typed tables (numeric, timestamptz, uuid) and SELECT / WHERE / ORDER BY against a real Postgres orders table with per column type badges.
Join visualizer, Primary and foreign keys, INNER vs LEFT JOIN row survival, and GROUP BY aggregates where COUNT(o.id) and COALESCE(SUM,0) matter.
Normalization & the N+1 problem, 1NF/2NF/3NF and deliberate denormalization, plus the ORM N+1 pattern measured against the single JOIN that replaces it.
Window functions, CTEs & leaderboard, OVER windows with ROW NUMBER/RANK/DENSE RANK, PARTITION BY, running totals, named CTEs, and WITH RECURSIVE tree traversal.
Index types & query planning, B tree, hash, GIN, GiST plus composite, partial and covering indexes compared on one query via EXPLAIN (ANALYZE, BUFFERS).
Isolation levels & phantom reads, Dirty, non repeatable and phantom reads across the four isolation levels, reproduced with two connections and explained through MVCC snapshots.
Deadlocks & lock ordering fix, Row level locks forming a wait for cycle, ERROR 40P01 and victim selection, and the lock ordering convention that prevents it.
Replication lag & read your writes, WAL streaming lag measured by LSN comparison, read your writes with wait or primary fallback, and MVCC dead tuple bloat with VACUUM ANALYZE.
Online schema migration: expand / contract, Renaming a column under live traffic in three phases, nullable ADD COLUMN, batched backfill, then SET NOT NULL and DROP COLUMN.
CDC pipeline from the Postgres WAL, Logical replication via publication and replication slot, draining decoded events with pg logical slot get changes to feed downstream sinks.

Reference.
Rubric, rate yourself
Concepts, the route up
Dictionary, every term


Part 2. Rubric.

Relational Databases, Rubric.

Ten levels, one per lesson, in ladder order. Each level is written as something you can
do, not something you can recognise. The "stuck between levels" line is the honest
tell that you have the vocabulary of the next level but not yet the reflex.

Route up: concepts.md. Instrument panel: tools.md.
Failure playbook: debug.md.

Level 1, Typed tables and a single declarative statement.

Lesson: L01, SQL query sandbox

You can:
Read a schema as a set of named, typed columns and say what each type buys you, numeric for money because float accumulates rounding error, timestamptz because a
bare timestamp drops the offset and corrupts silently, uuid because it needs no
central counter.
Write and describe what you want without describing how to
find it.
Combine two predicates with AND, compare a numeric column exactly, and range filter a
timestamptz against an ISO 8601 literal.
State why a result set with no has no guaranteed order even when it looks stable.

Stuck between 1 and 2: you can write single table queries fluently but you reach for a
second query when you need data from a second table, because you are not yet confident about
which rows a join keeps.

Level 2, Keys, and which rows survive a join.

Lesson: L02, Join visualizer

You can:
Explain a primary key as a uniqueness guarantee that comes with a B tree index, and a
foreign key as a constraint the engine enforces, not documentation.
Predict the row count of an versus a on the same data before
running it, including the duplicate rows a one to many produces.
Say why a left row with no match survives with NULL in every right column.
Choose over after a because counts the
all NULL row, and wrap SUM in so the summary means something.

Stuck between 2 and 3: your joins are correct but your schema still repeats the same fact
on many rows, and your application still loops over parents issuing one query per child.

Level 3, One fact in one place, and one round trip.

Lesson: L03, Normalization & the N+1 problem

You can:
Name the transitive dependency that breaks 3NF in a flat table and pull the offending
columns into their own table with a foreign key back.
Say what 1NF and 2NF forbid, and describe denormalization as a deliberate read performance
trade rather than an accident.
Recognise the N+1 shape in ORM code, one query for the parents, one per parent for the
children, and explain why it is invisible at five rows and fatal at fifty thousand.
Replace it with a single join and regroup the flat result in memory.
State that a foreign key does not create an index; you add it, or every child lookup is a
sequential scan paid N times.

Stuck between 3 and 4: you can aggregate with but you lose the individual rows
whenever you need a per row ranking or a running total alongside them.

Level 4, Looking sideways without collapsing the result.

Lesson: L04, Window functions, CTEs & leaderboard

You can:
Explain that is what turns an aggregate into a window function, and that the row
is never removed from the output.
Pick correctly between ROW NUMBER, RANK, and DENSE RANK by what you want ties to do, unique ordinal, shared rank with a gap after, or shared rank with no gap.
Use to reset a calculation per group, and a frame
to make a running total explicit.
Name an intermediate result with a CTE so it is computed once, instead of a correlated
subquery that re runs per row.
Write a anchor plus recursive step to walk a tree of arbitrary depth,
accumulating depth and a path, the only standard SQL way to do it.

Stuck between 4 and 5: your SQL expresses anything you want, but you cannot say why one
correct query takes ten seconds and another takes ten milliseconds.

Level 5, Making the planner skip the table.

Lesson: L05, Index types & query planning

You can:
Choose an index type on purpose: B tree for equality, range, and; hash for bare
equality only; GIN for elements inside a value (array membership, JSONB containment,
full text); GiST for geometry, ranges, and other user defined types.
Order composite index columns so the leading prefix matches the equality predicate and the
trailing column matches the range and the sort.
Reach for a partial index when you always query a small slice of a large table, and a
covering INCLUDE index when you want an index only scan with zero heap access.
Read and separate estimated cost from actual time, spot a large
estimated vs actual row gap as stale statistics, and fix it with ANALYZE.
Compare plans against a no index baseline instead of guessing at improvement.

Stuck between 5 and 6: single queries are fast and correct, but under concurrent load you
see results that contradict themselves and you have no vocabulary for why.

Level 6, Choosing how much of the world leaks in.

Lesson: L06, Isolation levels & phantom reads

You can:
Distinguish a dirty read, a non repeatable read, and a phantom read by exactly what changed, uncommitted data, the same row's value, or the set of rows matching the same WHERE.
Order READ UNCOMMITTED becomes READ COMMITTED becomes REPEATABLE READ becomes SERIALIZABLE by what each forbids.
Explain that MVCC gives readers a snapshot without blocking writers, that READ COMMITTED
takes a fresh snapshot per statement while REPEATABLE READ fixes it at the transaction's
first read, and that this is precisely why phantoms disappear at the stricter level.
Reproduce a phantom deliberately with two separate connections, and read the result as
evidence rather than as a bug.
Argue the trade in both directions, too loose gives load dependent heisenbugs, too strict
gives serialization failures and lock contention.

Stuck between 6 and 7: you can pick an isolation level, but when transactions hang or abort
against each other your only move is to retry.

Level 7, Breaking wait for cycles by convention.

Lesson: L07, Deadlocks & the lock ordering fix

You can:
Describe a deadlock as a cycle in the wait for graph, and identify the cross hold that
creates it, A holds row 1 wanting row 2 while B holds row 2 wanting row 1.
Recognise as the detector choosing a victim and rolling it
back so the survivor's lock is granted.
Fix it by convention: every caller acquires the same resources in the same order, which
converts a cycle into a brief wait.
Explain why plain readers take no lock at all, MVCC filters row versions by xmin/xmax
against the snapshot, while two writers on the same row must serialize.
Use pg locks joined to pg stat activity to see who holds what and who is waiting, and
know that deadlock timeout controls how fast the detector fires.

Stuck between 7 and 8: you reason well about one database instance, but you cannot say what
a user sees when reads and writes go to different machines.

Level 8, Reasoning about a replica that is always behind.

Lesson: L08, Replication lag & read your writes

You can:
Explain streaming replication as WAL shipped and replayed, and lag as the gap between
pg current wal lsn on the primary and pg last wal replay lsn on the replica.
Predict the stale read hazard concretely: write to the primary, redirect to a replica backed
read, and the writer's own change is missing until they refresh.
Implement read your writes, capture the write LSN, compare it to the replica's replay LSN,
then either wait or fall back to the primary, and state that the guarantee covers only the
writing session while everyone else stays eventually consistent.
Explain bloat as MVCC's dead tuples accumulating from updates and deletes, read
n live tup/n dead tup from pg stat user tables, and know that
reclaims space for reuse and refreshes planner statistics without returning bytes to the OS.

Stuck between 8 and 9: you can operate a running system, but changing its schema still means
a maintenance window because you assume one is the migration.

Level 9, Changing the schema while traffic is on it.

Lesson: L09, Online schema migration: expand / contract

You can:
State the real constraint: during a rolling deploy both the old and new application versions
hit the same schema, so the schema must never disagree with any running version.
Split a rename into expand (add the nullable column, a metadata only change on Postgres 11+,
no rewrite, no lock), backfill (small batches with short lived row locks until the
predicate drains), and contract (, then drop the old column).
Refuse to contract while any NULL remains, as a safety check rather than a hope.
Use plus a later when the table is too large to risk even a
brief full table lock.
Generalise the pattern past renames, type changes, splitting a column, adding a
non nullable column, changing constraints.

Stuck between 9 and 10: your database is safe to evolve, but keeping a search index, cache,
or warehouse in sync still means application code that dual writes.

Level 10, Treating the log as the integration point.

Lesson: L10, CDC pipeline from the Postgres WAL

You can:
Explain that the WAL already exists for crash safety, and that logical replication exposes a
decoded, table level view of it.
Set up the two objects CDC needs, a publication declaring which tables are exposed, and a
replication slot that acts as a durable named cursor into the WAL.
Say why a slot is safe and dangerous: Postgres will not discard WAL a slot has not
confirmed, so a consumer may go offline briefly without data loss, and an inactive,
never drained slot accumulates WAL until the disk fills.
Choose a decoder deliberately: test decoding for human readable output while learning,
pgoutput for production and for tools built on it.
Drain events with pg logical slot get changes (which advances the slot) versus peek without
advancing, and apply them downstream as upserts and deletes.
Describe the payoff: the application writes once, and the fan out to every sink is
infrastructure rather than application code.

Past level 10: you stop treating the database as a place rows are kept and start treating it
as an ordered log of facts that other systems subscribe to. The depth companions to each half of
this ladder are listed at the bottom of index.md.


Part 3. Concepts.

Relational Databases, Concepts.

The route up. One section per lesson, each with a Cluster (the ideas that lesson binds
together) and a Handle (the one sentence to carry forward). The point of this file is the
order: why each rung is where it is, and what would break if you skipped it.

Level definitions live in rubric.md. The whole ladder as one readable file is
high level lesson.md.

The shape of the ladder.

The ten lessons are not ten topics. They are three movements, and each movement only makes
sense once the previous one is reflex.

Movement 1 asks can you say what you want. Movement 2 asks does it still hold when many
people ask at once. Movement 3 asks can you change it without stopping. Every rung in
movement 2 assumes you can already write the query it is making fast or safe, and both rungs
in movement 3 assume you know what the WAL and MVCC are doing, which is why L08 has to come
before them.

L01, SQL query sandbox.

lesson

Cluster: schema as named typed columns numeric vs float for money timestamptz
vs bare timestamp uuid vs a sequential key SELECT / WHERE /
declarative retrieval.

Handle: A table is a contract, and SQL describes what you want rather than how to get it.

This is first because the type decisions are the earliest ones that are expensive to undo.
numeric is not a preference, IEEE 754 cannot represent exactly, so currency
arithmetic on float accumulates error that no later lesson can repair. timestamptz stores
a UTC instant; the bare timestamp drops the offset and corrupts silently when a server or a
user moves timezone. And the declarative framing set up here is what makes L05 possible at
all: because you said what and not how, there is a planner with freedom to choose, and
choosing well is a skill you can learn.

The one habit to leave with: no means no guaranteed order, however stable it looks.

L02, Join visualizer.

lesson

Cluster: primary key as uniqueness plus an automatic B tree index foreign key as an
engine enforced constraint and its NULL filled right side
with aggregates vs.

Handle: Know which rows survive before you run the query.

Joins come second because everything above them is unreadable without them, and because the
single most common SQL error is not syntax, it is a row count you did not predict. A
one to many join duplicates the parent; a keeps a parent that matched nothing and
fills the right side with NULL. Both of those facts detonate at the next step, aggregation:
after a, counts the all NULL row and reports 1 where the truth is 0,
while ignores NULL and reports 0. That is not trivia. It is why L03's fix
works and why L04's window frames are worth learning.

L03, Normalization & the N+1 problem.

lesson

Cluster: 1NF atomic values 2NF no partial dependency 3NF no transitive dependency
foreign key + UNIQUE as enforcement deliberate denormalization the N+1 query pattern
the join that replaces it B tree index on the FK column.

Handle: Store each fact once, then traverse the relationship in one round trip, not N.

This rung pairs a design idea with its operational consequence on purpose, because they are
the same idea seen twice. Normalization splits a fact out into its own table; that split
creates a relationship; and the moment there is a relationship, application code can traverse
it badly. The N+1 is exactly that bad traversal: one query for the parents, then one query per
parent. It is invisible in development at five rows and causes timeouts in production at fifty
thousand, which is why it survives code review so reliably.

Two details that carry forward. First, a foreign key does not create an index, you add it,
or every child lookup is a sequential scan, and under N+1 you pay that scan N times. That
observation is the seed of L05. Second, denormalization is legitimate when chosen consciously
for read performance; the failure mode is duplicating a fact by accident.

L04, Window functions, CTEs & leaderboard.

lesson

Cluster: as the window frame ROW NUMBER / RANK / DENSE RANK and tie
behaviour running totals CTEs as named
intermediate results CTE vs correlated subquery anchor and recursive step.

Handle: Let each row see its neighbours without deleting anyone from the result.

L02 taught you to collapse rows with. L04 is the complement: keep every row and
attach what the group knows. That is the whole meaning of OVER, no OVER is an aggregate
that collapses, OVER is a window that does not. The three ranking functions differ only in
what ties do, and the difference is real: scores rank as under RANK
and under DENSE RANK.

CTEs sit here rather than earlier because their payoff is proportional to query complexity, and
this is the first lesson where queries get complex. The performance argument is concrete: a
correlated subquery re runs once per row, a CTE computes the intermediate result once and the
outer query joins it like a table. earns its place separately, it is the only
standard SQL construct that can walk a tree or graph of arbitrary depth, anchor rows first, then
the recursive step joined back to the running result until nothing new appears.

This closes movement 1. From here nothing new is expressible; everything is about cost and
concurrency.

L05, Index types & query planning.

lesson

Cluster: heap pages and the sequential scan B tree / hash / GIN / GiST composite index
column order partial index covering INCLUDE index and the index only scan the planner's
cost estimate estimated vs actual rows ANALYZE.

Handle: An index is only useful if the planner can use it for the query you actually run.

Movement 2 opens here because indexing is where the declarative bargain from L01 gets settled.
You never told the engine how to find rows, so it estimates the cost of each access path and
picks the cheapest, and your job is to make a cheap path exist and to verify which one it took.

Choose the structure by what the value is: B tree when order is meaningful (equality, ranges,
), hash for bare equality, GIN when you query elements inside a value, GiST for
user defined types like geometry and ranges. Then choose the shape by what the query does, composite column order must match the predicate, a partial index shrinks to the slice you
actually read, a covering index puts every needed column in the leaf so the heap is never
touched.

The discipline the lesson enforces: measure the no index baseline first, then change one
thing. Percentage improvement against nothing is not a number.

L06, Isolation levels & phantom reads.

lesson

Cluster: the transaction as a unit dirty read non repeatable read phantom read
READ UNCOMMITTED becomes READ COMMITTED becomes REPEATABLE READ becomes SERIALIZABLE MVCC snapshots
per statement vs per transaction snapshot.

Handle: The isolation level decides how much of the outside world leaks into a transaction
while it runs.

Now that one query is fast, the question becomes what a query means while other people are
writing. The three anomalies are distinguished by exactly what changed under you: uncommitted
data you should never have seen (dirty), the same row with a different value (non repeatable),
or the same WHERE returning a different set of rows (phantom).

The mechanism is the part worth holding: MVCC tags every row version with visibility
information, so a reader sees a consistent snapshot without blocking a writer. At READ COMMITTED
each statement takes a fresh snapshot, which is precisely why a phantom appears. At REPEATABLE
READ the snapshot is fixed at the transaction's first read, which is precisely why it does not.
The anomaly is not a bug, it is the level doing what you asked.

The trade runs both ways, and saying only one half is the giveaway: too loose and you get
heisenbugs that only appear under load, too strict and you pay in serialization failures and
lock contention.

L07, Deadlocks & the lock ordering fix.

lesson

Cluster: row level locks from, UPDATE, DELETE locks held until
commit or rollback the wait for cycle the deadlock detector and victim
selection xmin/xmax and why readers take no lock lock ordering as a convention
pg locks, pg stat activity, deadlock timeout.

Handle: A deadlock is a cycle, and a convention about acquisition order is what makes a
cycle impossible.

L06 explained why readers do not block. L07 is the other half of the same MVCC story: writers
on the same row must serialize, so they take row level locks, and locks held across a
transaction can form a cycle. A holds row 1 and wants row 2 while B holds row 2 and wants row 1, neither will yield, so the detector finds the cycle in the wait for graph and rolls one side
back.

The fix is the reason this lesson is a rung and not a footnote. It is not "retry harder" and it
is not a Postgres feature, it is a convention. If every caller acquires resources in the same
order, the cross hold that a cycle requires can never form; the second party simply waits, then
proceeds. Retrying treats the symptom and leaves the cycle in the code.

L08, Replication lag & read your writes.

lesson

Cluster: WAL written before acknowledgement streaming replication and replay lag as
pg current wal lsn minus pg last wal replay lsn the stale read hazard read your writes
by LSN comparison, with wait or primary fallback session scoped guarantee MVCC dead tuples
and bloat pg stat user tables and autovacuum.

Handle: A replica is always behind; the only person who must not notice is the one who just
wrote.

This rung closes movement 2 by widening the frame from one instance to several, and it does the
essential setup for movement 3 by introducing the WAL. Both matter. The consistency story is
that reads spread across replicas are eventually consistent, and the one user for whom that is
unacceptable is the author of the write, capture the primary's LSN after the write, compare it
to the replica's replay LSN, and either wait or fall back to the primary. Everyone else keeps
eventual consistency, which is fine.

The bloat story is the same MVCC from L06 and L07 seen from the operations side: nothing is
overwritten in place, so updates and deletes leave dead tuples that occupy disk.
marks that space reusable and refreshes the planner statistics that L05 depends on, it does not
hand bytes back to the OS. That connection is worth holding: a bloated table with stale
statistics is a slow query problem wearing an operations costume.

L09, Online schema migration: expand / contract.

lesson

Cluster: rolling deploy with two app versions live nullable as a
metadata only change on Postgres 11+ batched backfill with short lived locks the
drain predicate then plus
generalising past renames.

Handle: Never let the schema disagree with any version of the application that is currently
running.

Movement 3 opens with the realisation that a migration is a deploy, not a statement. During a
rolling deploy the old and new application versions are both hitting the same schema, so a
single breaks the old version the instant it lands. Expand /
contract removes that instant entirely by keeping both columns alive across a window.

Two things generalise. The safety check before contracting, refuse if any NULL remains, is
the pattern, not the detail. And the same three phases handle type changes, splitting one column
into two, adding a non nullable column, and tightening constraints.

L10, CDC pipeline from the Postgres WAL.

lesson

Cluster: the WAL as the crash safety record that already exists logical replication as a
decoded table level view of it publication as the table list replication slot as a durable
named cursor WAL retention while a slot lags test decoding vs pgoutput
pg logical slot get changes (advances) vs peek (does not) sinks applying upserts and deletes
pg replication slots.

Handle: The log the database already keeps for its own safety is the cleanest integration
point you will ever get.

Last rung, and it depends on nearly everything before it. It needs the WAL from L08, the
transaction boundaries from L06, and the awareness from L03 that the alternative, application
code writing to the database and then to a search index and then to a cache, is where
duplicated facts and drift come from. CDC removes that entirely: the application writes once,
and the fan out is infrastructure.

The slot is the whole lesson in one object. Because Postgres will not discard WAL a slot has not
confirmed reading past, a consumer can go offline briefly and lose nothing, and an inactive slot
nobody drains will fill the disk. Same property, both directions. Knowing that is the difference
between using CDC and operating it.

Where to go next.

Depth companions for each half of this ladder, schema design upstream of L01, plan reading
beyond L05, storage internals under L05, L07, the full migration discipline behind L09, and where
an L10 stream normally lands, are listed at the bottom of index.md.


Part 4. High Level Lesson.

Relational Databases: A 10 Level Mini Course.

Relational databases store data as named, typed tables, and SQL is the declarative language for slicing, filtering, joining, and mutating them. This course takes you from "I can write a SELECT" to "I understand how Postgres actually works under the hood": query planning, indexing, transaction isolation, locking and MVCC, replication, safe schema evolution, and change data capture. By Level 10 you'll be able to reason about a production Postgres system the way an engineer who has debugged one in anger does, not just write queries, but predict how they'll perform, fail, and interact with concurrent traffic.

Each level builds on the last: types and filtering (L1) become joins across tables (L2), which expose why normalization matters and how naive ORM code destroys performance (L3). Then we add analytical power (window functions, CTEs, L4) and make it fast (indexing and query planning, L5). From there we go under the hood of concurrency: isolation levels and phantom reads (L6), deadlocks and MVCC (L7), replication lag and vacuum (L8). Finally we tackle two production engineering skills: changing a live schema safely (L9) and streaming every mutation out of the database in real time (L10).

How to use this lesson: Read it top to bottom once for the throughline, then treat it as a reference, jump to any level when you want to go deep on that topic. Ask questions out loud as you go; each level is self contained enough to discuss on its own, but later levels assume you've internalized the vocabulary from earlier ones (PK/FK from L2, MVCC from L6/L7, WAL from L8/L10).

The 10 Level Map.

Level 1, SQL Query Sandbox.

Capability: Read a schema and understand column types as contracts; write SELECT/WHERE/ORDER BY queries confidently.

Concepts in this level's cluster: schema, column types (numeric, timestamptz, uuid), SELECT/WHERE/, declarative querying, EXPLAIN.

Teaching.

A relational database is a set of named, typed tables, and every query you write runs against a schema, the declaration of those tables and their column types. The types aren't decoration; they're a contract the engine enforces on your behalf, and getting them right at design time avoids entire categories of bugs later:
stores exact decimal values. This matters enormously for money: floating point (float/real) uses IEEE 754 binary representation, so is not exactly. Rounding error that's invisible in a demo becomes a real accounting discrepancy at scale. Rule of thumb: any monetary amount is numeric, never float.
timestamptz ("timestamp with time zone") stores a UTC instant internally and converts to the session's timezone only for display. Plain timestamp (no timezone) drops the offset entirely, which causes silent corruption the moment your server's timezone changes or your users span regions, because two different clients could write the "same" wall clock time meaning two different instants. Default to timestamptz.
uuid is a 128 bit random identifier. It avoids the "sequential leak" problem of an auto incrementing integer serial key (an attacker or competitor can infer your row count and creation order from consecutive IDs) and lets you generate valid primary keys in multiple places, different servers, offline clients, without any central coordination. That property matters a lot the moment you have more than one place minting new rows.

With types in place, the SELECT statement is the everyday workhorse, built from three clauses you'll use constantly:
picks which columns come back (or for all of them).
filters rows: the engine evaluates the predicate independently for every row and keeps only the ones where it's true. This works intuitively across types, string equality, numeric comparison, and even timestamp range comparisons, because Postgres understands the semantics of each type it stores.
sorts the result. This one has a subtlety worth internalizing early: without, the database makes zero guarantee about row order, even if a table "looks" stable in your testing, that's an accident of storage layout, not a guarantee, and it can change between runs or Postgres versions.

The declarative nature of SQL is the deeper idea here: you describe what rows you want (a WHERE predicate, a sort order), not how to retrieve them (which pages to scan, which index to use). That "how" is the job of Postgres's query planner, and the tool for looking under that hood is EXPLAIN (prefixing any SELECT with it, or to actually execute the query and see real numbers). It shows you which indexes the planner chose and how its row count estimates compared to what actually happened. This is the tool you reach for the instant a query is slower than you expect, a habit that pays off for the rest of this course, since planning and indexing come back hard in Level 5.

Prove it: Build (or use) a sandbox with a seeded orders table and preset queries covering: no filter with descending sort, two equality conditions combined with AND, a single customer filter with ascending sort, a numeric comparison, a timestamptz range filter, and a plain equality filter. For each, confirm the returned rows and column types (Postgres reports each column's underlying type OID) match what the WHERE/ORDER BY clauses predict.

Level 2, Join Visualizer.

Capability: Understand PK/FK relationships and the row survival difference between INNER and LEFT JOIN; use GROUP BY with aggregates correctly.

Concepts in this level's cluster: primary key, foreign key, INNER JOIN, LEFT JOIN (LEFT OUTER JOIN), GROUP BY, aggregate functions (COUNT, SUM, AVG, MIN, MAX), COALESCE for NULL handling.

Teaching.

A primary key (e.g., ) is a column guaranteed unique within its table. Postgres auto creates a B tree index on it, so looking up a row by PK is O(log n) rather than a full scan. A foreign key  is a constraint that tells Postgres "this value must exist in the referenced column." This does two things at once: it prevents orphaned rows (you literally cannot insert an order for a nonexistent customer, Postgres rejects the insert), and it documents the relationship directly in the schema rather than in a comment or in application code.

Joins are how you traverse that FK relationship in a query, and the single most important thing to internalize is which rows survive:
INNER JOIN evaluates the ON predicate for every combination of left table and right table rows and keeps only the ones where it's true. A customer with zero orders simply disappears from the result, there's no matching row to pair it with, so it's excluded entirely.
LEFT JOIN (a.k.a. LEFT OUTER JOIN) does the same matching, but never drops a left table row. If a customer has no matching order, that customer still appears once, with NULL in every column that came from the right table. Think of it as "give me everything on the left, decorated with a match from the right if one exists."

This distinction is the number one thing to get right when writing a join: ask yourself "do I want rows from the left table that have no match?" If yes, LEFT JOIN; if you only want matched pairs, INNER JOIN.

GROUP BY partitions a result set into groups sharing the same value(s) in specified columns, and aggregate functions (COUNT, SUM, AVG, MIN, MAX) then compute one summary value per group, collapsing many rows into one. The place people get tripped up: if you LEFT JOIN before grouping, a customer with no orders contributes one row where every joined column is NULL. over that group correctly returns NULL (not 0) because SQL aggregates ignore NULLs and "no rows summed" is different from "summed to zero", so you wrap it in to turn that NULL into a meaningful zero for display.

A second, subtler gotcha: versus behave differently in a LEFT JOIN + GROUP BY. counts non NULL values of that specific column, so a customer whose only "row" is the LEFT JOIN's NULL filled phantom row correctly counts as 0 orders. counts rows, including that NULL filled phantom row, and would incorrectly report 1. Whenever you're counting "how many child rows does this parent have" after a LEFT JOIN, count a column from the child table that can't be NULL for a real row (typically its PK), not.

Prove it: Seed a customers/orders pair where one customer has zero orders. Confirm INNER JOIN excludes that customer entirely, LEFT JOIN includes them with NULL order fields, and a LEFT JOIN + GROUP BY with and reports 0 orders / $0 spend for them rather than NULL or an inflated count.

Level 3, Normalization & the N+1 Problem.

Capability: Recognize normal forms and apply them; recognize the N+1 query anti pattern in ORM code and fix it with a JOIN.

Concepts in this level's cluster: 1NF, 2NF, 3NF, deliberate denormalization, B tree indexes on foreign keys, the N+1 problem, query count as a performance metric.

Teaching.

Normalization organizes data so each fact lives in exactly one place. The canonical failure mode without it: a flat table where every row (say, a blog post) repeats the author's name, email, and bio. Change the author's bio and you must find and update every one of their post rows, miss one and your data now lies about itself.

The normal forms formalize progressively stricter versions of "no redundant, unstable duplication":
1NF, every column holds one atomic value; no comma separated lists crammed into a single cell.
2NF, no partial dependency: every non key column depends on the whole primary key, not just part of it. This only bites when you have a composite (multi column) key.
3NF, no transitive dependency: non key columns depend on the key, not on each other. In a flat posts table, author bio depends on author email, and author email depends on the post's id only indirectly (through the author), that chain  is transitive, and it breaks 3NF.

The fix for the flat table example: pull author name, author email, author bio into their own authors table, keep only author id as a foreign key on posts, and add a UNIQUE constraint on authors.email so the database itself enforces that no two rows describe the same person. Now author bio is stored exactly once, and changing it is a single row update.

It's worth naming the exception explicitly: deliberate denormalization is choosing to duplicate a fact anyway, usually in analytical/read heavy workloads where joins are expensive relative to storage and the data rarely changes. The key word is deliberate, you do it as a conscious performance tradeoff with eyes open, not because you never normalized in the first place.

Indexes connect directly to this: without an index, forces Postgres to read every row in the table (a sequential scan). With a B tree index on author id, it navigates the index tree in O(log n) steps instead. Crucially, a foreign key constraint does not automatically create an index on the referencing column, you add that yourself. This matters a lot for what comes next, because the N+1 pattern pays that per lookup cost over and over.

The N+1 problem is what happens when application code forgets that a relationship should be traversed with one query instead of many. The classic ORM shape:

With 3 authors that's 4 total queries (1 + N). ORMs generate this pattern silently, and it's invisible in development with a handful of rows, but the query count scales linearly with the number of parent rows, so in production with 50,000 authors it becomes 50,001 queries and the endpoint times out. This is a textbook case of something that looks fine in a demo and only surfaces under real load.

The fix is a JOIN:

One round trip. Postgres fetches both tables and matches rows in a single execution; the application then does a trivial in memory grouping pass on the flat result by author id. The number of SQL round trips is a first class performance metric you should watch, pg stat statements (a Postgres extension that tracks execution counts per query shape) is the fastest way to catch N+1 in a running app: look for a query with a very high calls count and low mean exec time per call, that combination is the fingerprint of a loop firing the same query shape over and over. ORM query logging (Prisma's, Sequelize's, Drizzle's built in logging) makes the pattern obvious the moment you read the log in development.

Prove it: Build the same logical result three ways, a flat denormalized table (queryCount 1, but redundant data), the N+1 pattern (queryCount = 1 + N), and a JOIN (queryCount always 1), and confirm the query counts empirically, side by side.

Level 4, Window Functions, CTEs & Leaderboard.

Capability: Compute per row rankings, partitioned rankings, and running totals without collapsing the result set; use CTEs, including recursive ones, to structure complex queries.

Concepts in this level's cluster: window functions and the OVER clause, ROW NUMBER/RANK/DENSE RANK, running aggregates with frame clauses, CTEs (WITH), recursive CTEs.

Teaching.

A regular collapses many rows into one summary row per group, the individual rows disappear. Window functions let you compute something that looks across other rows while keeping every original row intact: think of adding columns to the right of every row, this row's overall rank, its rank within its own group, its running cumulative total, without losing anyone from the output. The clause is what defines the "window": the set of rows the function is allowed to look at while computing the value for the current row. No OVER clause means a plain aggregate that collapses rows; adding OVER turns it into a window function that preserves them.

Three ranking functions look similar but handle ties completely differently, and getting this wrong is a very common bug:

Concretely, scores yield ROW NUMBER: 1,2,3,4,5; RANK: 1,1,3,4,4; DENSE RANK: 1,1,2,3,3. Use RANK when ties should leave a gap (classic sports ranking: two people tied for 1st means the next person is 3rd), DENSE RANK when they shouldn't (a compact 1,1,2,3 sequence), and ROW NUMBER whenever you just need a unique ordinal regardless of ties (e.g., for pagination).

scopes the window to a subset of rows, it's the window function equivalent of, but without collapsing rows. resets the ranking separately within each department, so someone can be number 1 in their department without needing to beat the top scorer in a different department.

Running totals use a frame clause to make the accumulation explicit: computes, for each row, the sum of every row from the first through the current one in the defined order, a running total, spelled out precisely by.

CTEs  let you name an intermediate result at the top of a query and reference it like a real table anywhere in the main query, a whiteboard for jotting down "compute this first, then use it." Compare a CTE to a correlated subquery like embedded directly in a SELECT list: that subquery re executes once per outer row. A CTE computes its result once and the outer query reuses it, better for both readability and (usually) performance, though it's worth noting Postgres's planner may inline a simple CTE rather than materializing it; the readability win is the more reliable of the two benefits.

Recursive CTEs  are the only standard SQL construct that can traverse a tree or graph of arbitrary, unknown in advance depth. The shape is always: an anchor query providing starting rows, then a recursive step that joins each new "current" row set back to itself to produce the next set, 'd together. Postgres executes this as a loop: run the anchor, apply the recursive step to get new rows, repeat until the recursive step produces zero new rows, then union everything. A typical use is walking an org chart from the CEO down, accumulating a depth counter and a path string as it goes, something a plain SELECT literally cannot express, because plain SQL has no looping construct otherwise.

Prove it: Build a leaderboard with intentional ties and confirm ROW NUMBER, RANK, and DENSE RANK diverge exactly as the table above predicts. Add a version and confirm rankings reset per department. Write a department totals query using a CTE that pre aggregates, then joins back for a per row percentage share. Write a recursive CTE that walks an org tree from a single root row and accumulates a depth and path.

Level 5, Index Types & Query Planning.

Capability: Choose the right index type and shape for a query pattern, and verify the choice with EXPLAIN ANALYZE.

Concepts in this level's cluster: sequential scan vs. index scan, B tree index, hash index, GIN index, GiST index, composite index (column order), partial index, covering index / index only scan, the query planner, and how to read cost/actual time/rows/buffers.

Teaching.

Postgres stores table rows in unordered heap pages. Every query either reads all of them (a sequential scan) or uses an index to jump straight to the relevant subset first. Think of a library: no catalog means walking every shelf (sequential scan); a catalog sorted by author lets you jump to the right drawer (an index).

Index types, each suited to a different access pattern:
B tree, the default, and the workhorse for roughly 95% of indexes. A balanced tree sorted by the indexed value; excellent for equality, range queries (, BETWEEN), and for satisfying an on the indexed column directly from the index's sort order.
Hash, a flat hash table giving O(1) equality lookups but nothing else, no range queries, no sorting support. Rarely needed in practice since B tree already handles pure equality nearly as fast.
GIN (Generalized Inverted Index), an inverted index: for each element inside a value (an array item, a JSONB key, a full text lexeme) it records which rows contain it. Essential for lookups, JSONB containment, and full text search, anything where you're searching for a piece of a composite value.
GiST (Generalized Search Tree), a framework for user defined data types like geometry and ranges; powers PostGIS spatial queries and range overlap  operators.

Composite indexes span multiple columns, e.g. Column order is not cosmetic: Postgres can use this index for a query filtering only on user id (a "leading prefix" match) or on both columns together, but, the same columns, reversed order, does not efficiently serve. The rule: put the equality filtered column(s) first, range/sort columns after.

Partial indexes  index only the rows matching a condition. If 95% of rows are one status but your hot query only ever filters for a rare status, a partial index scoped to that status is dramatically smaller, more likely to stay resident in cache, and cheaper to maintain on every write.

Covering indexes  add extra, non key columns onto the index's leaf pages so Postgres can answer a query entirely from the index, never touching the heap at all. This is called an index only scan, and it eliminates the single most expensive part of a normal index lookup (the follow up trip to the heap page) when the table is large.

Reading is the core diagnostic skill of this level. A plan line looks like:
cost, arbitrary planner units (roughly "estimated disk pages read"); first number is startup cost, second is total cost. This is the planner's prediction, made before running anything.
actual time, milliseconds, from actually executing the query (only appears with ANALYZE). This is ground truth.
rows, estimated vs. actual row counts. A large gap between them means the planner's statistics are stale, the fix is to run to refresh them, since stale statistics can make the planner pick a genuinely bad plan.
Buffers (with the BUFFERS option), how many 8 kB heap pages were actually touched. A true index only scan reads zero heap pages.

Putting it together on one query pattern: no index forces a sequential scan of the whole table; a B tree on user id alone gets you to the right user's rows via an index scan but still has to sift the date range and sort on the heap side; a composite resolves both the equality and the range from the index and the sort order already matches, so it stays an index scan but does far less work; a partial index scoped further by an additional predicate shrinks the index further; and a covering index with INCLUDE on the remaining selected columns turns the whole thing into an index only scan with zero heap access.

Two supporting tools: pg stat user indexes shows how many times each index has actually been scanned in production, the definitive way to find unused indexes that are pure write overhead with no read benefit. (distinct from ) refreshes the planner's statistics and should be run after any bulk load.

Prove it: Take one fixed query against a large table and run it under five index configurations (none / B tree on the equality column / composite / partial / covering), recording the plan node type, cost, actual time, and heap block count for each, and confirm the ranking (seq scan worst, covering index only scan best) matches the table above.

Level 6, Isolation Levels & Phantom Reads.

Capability: Understand what a transaction isolation level actually controls, name the SQL standard anomalies, and predict which anomalies each level allows.

Concepts in this level's cluster: transactions, isolation as the "I" in ACID, dirty read, non repeatable read, phantom read, the four isolation levels (READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE), MVCC snapshots.

Teaching.

A transaction groups statements so they commit or roll back as a single unit. Isolation governs how much of the rest of the database, specifically, other transactions' concurrent, possibly still in flight changes, is allowed to "leak in" while your transaction is running. The intuition: you're counting cars in a parking lot for a report. "Eyes open counting" means a car drives in mid count and your second tally disagrees with your first, your own report contradicts itself. "Photo first counting" means you snap a photo and count from that frozen image, cars still come and go in reality, but both your counts agree, because you're not looking at reality, you're looking at a snapshot of it. Isolation level is simply which of these two counting styles your transaction uses.

The SQL standard names three anomalies, each one a specific way that "letting reality leak in" can bite you:
Dirty read, seeing another transaction's data that hasn't even committed yet. (Worth noting: Postgres never allows this, at any isolation level, it's off the table entirely on this engine.)
Non repeatable read, you read the same row twice within one transaction and get two different values, because someone else committed an update to that row in between your two reads.
Phantom read, you re run the same WHERE predicate twice and get a different set of rows, because someone else committed an INSERT or DELETE matching that predicate in between.

The four levels, loosest to strictest, each forbid strictly more anomalies than the last: READ UNCOMMITTED becomes READ COMMITTED becomes REPEATABLE READ becomes SERIALIZABLE.

Postgres implements this with MVCC (multi version concurrency control): every row version carries visibility metadata, so a reader can see a consistent snapshot of the database without ever blocking a concurrent writer, and vice versa. The mechanical difference between levels comes down to when the snapshot is taken: at READ COMMITTED, each individual statement within a transaction gets a fresh snapshot, so a later statement in the same transaction can see commits that happened after an earlier statement ran, which is exactly what produces phantoms. At REPEATABLE READ, the snapshot is fixed once, at the transaction's first read, and held for the whole transaction, which is why phantoms vanish at that level. It's worth flagging explicitly: Postgres's REPEATABLE READ already blocks phantom reads, which is actually stricter than the SQL standard strictly requires at that level, a Postgres specific behavior worth knowing if you've read the standard's abstract description elsewhere and expect it to allow phantoms.

Concretely: three connections, A begins a transaction at some isolation level and counts rows matching a predicate (say, 3 matching rows), this first read is also what fixes A's snapshot under REPEATABLE READ or SERIALIZABLE. Connection B, entirely separately, inserts one more matching row and commits. A then re runs the identical count. At READ COMMITTED, A's second count sees 4 (the phantom appeared, because that statement took a fresh snapshot including B's commit). At REPEATABLE READ or SERIALIZABLE, A's second count still sees 3 (A is reading from its original frozen snapshot; B's row is simply invisible to it, even though it's fully committed).

Choosing a level in real systems is a genuine tradeoff, not a "just pick the strictest" decision: loosen it and you risk heisenbugs that only appear under concurrent load and are maddening to reproduce; tighten it and you pay in serialization failures (transactions that must be retried because the database detected they couldn't be safely interleaved) and lock contention.

Prove it: Run the exact three connection choreography above (A reads, B inserts and commits, A re reads, A commits) at both READ COMMITTED and REPEATABLE READ, and confirm the phantom appears at the former and not the latter.

Level 7, Deadlocks & Lock Ordering Fix.

Capability: Diagnose a deadlock, understand Postgres's detection and resolution mechanism, understand MVCC's role in reads vs writes, and fix recurring deadlocks with a lock ordering convention.

Concepts in this level's cluster: row level locks, wait for cycles, the deadlock detector, MVCC internals (xmin/xmax), lock ordering as the structural fix.

Teaching.

Postgres takes row level locks for, UPDATE, and DELETE, and holds each lock until its transaction commits or rolls back. A deadlock happens when two transactions each hold a lock the other one needs next, forming a wait for cycle: transaction A holds a lock on row 1 and is waiting on row 2; transaction B holds a lock on row 2 and is waiting on row 1. Neither can ever proceed, because each is waiting on the other to release something it will never voluntarily release. The classic mental image: two people at a table, one grabs the salt then reaches for the pepper, the other grabs the pepper first then reaches for the salt, both are now stuck waiting on each other forever.

Postgres doesn't let this hang forever. It runs a deadlock detector periodically (triggered whenever a backend starts waiting on a lock), which searches for cycles in the wait for graph using a depth first search. When it finds one, it picks a victim, generally the transaction that's cheapest to retry, and raises, rolling that transaction back entirely. The surviving transaction's pending lock request is then granted and it proceeds normally. This is a real error code you will see in production logs, not a theoretical construct.

MVCC is what's underneath all of this, and it's worth separating reads from writes here because they're treated completely differently. Every row version carries xmin (the transaction ID that created it) and xmax (the transaction ID that deleted or updated it, if any). A reader doesn't take any lock at all, it just filters which row versions it can see based on whether their xmin committed before its own snapshot and their xmax hasn't (yet) committed before that snapshot. This is why plain SELECTs never block on writers in Postgres. Writers, on the other hand, absolutely do need row level locks, because two writers both trying to update the same row must be serialized, one has to go first, or you'd corrupt the update. A reader seeing a slightly stale version is fine and expected under MVCC; two writers stomping on each other's changes is not, and that's exactly the case row level locking exists to prevent.

The fix for recurring deadlocks is lock ordering, a convention, not a Postgres feature. A wait for cycle requires at least two parties holding complementary locks in opposite orders. If every caller in your codebase always acquires lock A before lock B (say, always locks the lower numbered account row first, then the higher numbered one, regardless of which account is the "source" or "destination" of a transfer), then the first transaction through gets A and the second transaction simply waits for A, it never gets to hold B while wanting A, so the cross hold that creates a cycle can't form in the first place. This converts what would have been a deadlock into a brief, ordinary wait.

Concretely: in the deadlock scenario, A locks row 1 then tries to lock row 2 while B has already locked row 2 and tries to lock row 1, a genuine cycle, one side gets aborted. In the fixed scenario, both A and B always acquire row 1 first, then row 2, A finishes and releases both locks before B even gets row 1, so B simply waits briefly and then proceeds with no cycle possible.

Two system views round out this level operationally: pg locks shows every lock currently held or being waited on (join it to pg class for table names and pg stat activity for the actual SQL), this is what you query when a query hangs and you suspect contention. pg stat activity shows all active backend connections and their state (, active, idle) plus their current or last query, the primary tool for finding a stuck or runaway transaction. The deadlock timeout setting controls how long Postgres waits before it even checks for a cycle (default 1 second), lowering it in development makes cycles surface faster for testing, but you don't want it too low in production, where the detector itself has a cost if it runs constantly.

Prove it: Reproduce the classic deadlock (A locks row 1 then wants row 2; B locks row 2 then wants row 1, concurrently) and confirm Postgres raises and aborts exactly one side. Then rerun the same two transfers with both sides locking row 1 before row 2, and confirm both complete with no error and the final balances are correct.

Level 8, Replication Lag & Read Your Writes.

Capability: Understand streaming replication and the stale read hazard it creates; implement read your writes to guarantee a user sees their own recent write; understand MVCC bloat and vacuum.

Concepts in this level's cluster: WAL based streaming replication, replication lag, LSN (log sequence number), the stale read hazard, read your writes (RYW) technique, MVCC dead tuple bloat, VACUUM / / autovacuum.

Teaching.

Postgres writes every committed change to the WAL (write ahead log) before acknowledging it as durable, that's the same WAL that underlies crash recovery. A read replica connects to the primary, streams WAL segments over the network, and replays them in order to reconstruct the same state a bit behind. Because replay takes real time, the replica's replay position (pg last wal replay lsn) is always less than or equal to the primary's current position (pg current wal lsn), the gap between them is replication lag. Under light load it's typically well under 10ms; under heavy write pressure it can stretch to seconds.

The mental picture: the primary is a whiteboard in a meeting room; a read replica is a photographer snapping a photo every few seconds and projecting it in the hallway. Most hallway viewers are fine seeing a slightly old photo, that's ordinary eventual consistency. But if you're the person who just wrote on the whiteboard and you immediately run to the hallway, you'll see the photo without your own change in it yet.

This produces the stale read hazard in a very common architecture: write to the primary for durability, read from replicas to spread load. A user posts a comment, gets redirected to the comments page, that page reads from a replica, and their own comment is missing because the replica hasn't replayed it yet. They refresh a moment later and it appears. That "I see it, then I don't, then I do" experience is purely a replication lag artifact, not a bug in the comment logic.

Read your writes (RYW) is the standard fix, and it only needs to solve this for the one person who just wrote, everyone else can stay eventually consistent, which is fine and much cheaper:
After a write, capture the primary's current WAL position via pg current wal lsn.
When that same user's next read is routed to a replica, check the replica's current replay position via pg last wal replay lsn.
If the replica's LSN is ≥ the write's captured LSN, the replica has definitely replayed that write, it's safe to read from it.
If not, either poll briefly until it catches up, or fall back to reading straight from the primary for this one request.

This is a targeted, per session guarantee, not a global consistency upgrade, and that's exactly why it's cheap: you're not slowing down every reader, only briefly gating the one reader who has a specific stake in seeing their own recent write.

The second half of this level is a related but distinct MVCC consequence: dead tuple bloat. Because MVCC never mutates a row in place, an UPDATE writes an entirely new row version and marks the old one dead rather than overwriting it; a DELETE similarly marks a row dead without physically removing its bytes. These dead tuples accumulate on disk and waste space, that's bloat. pg stat user tables exposes n live tup and n dead tup per table so you can see this directly.

VACUUM walks a table, identifies dead tuples, and marks their space reusable by future inserts/updates (though notably it does not return that space to the operating system, does that, but it takes an exclusive lock on the table, which is a much bigger operational cost). does both the cleanup and refreshes the planner's row count statistics in the same pass, which matters because bloat and stale statistics tend to show up together and compound each other's symptoms. In production, autovacuum runs this automatically in the background; the settings you tune (like autovacuum vacuum scale factor) control how aggressively it triggers relative to how many rows have changed.

Prove it: Write a row on the "primary," capture its LSN, then read from a simulated lagging replica both with and without the read your writes polling loop, confirm the naive read can miss the row (or return stale data) while the RYW gated read always sees it, waiting only as long as actually necessary. Separately, insert then delete a large fraction of rows in a table, observe n dead tup climb via pg stat user tables, run, and confirm it drops back down.

Level 9, Online Schema Migration: Expand / Contract.

Capability: Change a live table's schema (rename a column, change a type, add a required column) without any running version of the application ever breaking.

Concepts in this level's cluster: the rolling deploy problem (multiple app versions hitting one schema simultaneously), the expand/contract pattern, metadata only, batched backfill, +, safe column drop.

Teaching.

During any rolling deploy, old and new versions of your application are running against the same database schema at the same time, this is always true, not an edge case. A naive single statement migration like breaks the old app version the instant it runs, because that old version is still sending queries that reference full name, and that column no longer exists. The general principle: never let there be a moment where the schema disagrees with any version of the application that might still be running.

The mental image: replacing a load bearing wall in a house while people still live in it. You don't demolish the old wall and then build the new one, you build the new wall beside the old one, transfer the load gradually, and only remove the old wall once nothing depends on it anymore. Expand/contract applies this to schema changes as three distinct, safely deployable phases.

Phase 1, Expand. Add the new column as nullable with no default. In Postgres 11+, this is purely a metadata only operation, no table rewrite, no lock that blocks concurrent access, and it completes in microseconds regardless of table size (this specific behavior is a Postgres version dependent detail worth remembering; older Postgres, or MySQL before 8.0, rewrites the whole table for the same statement). After deploying the app version that writes both columns, both the old and new app versions keep working: the new version writes to both full name and display name; the old version only knows about full name and is unaffected.

Phase 2, Backfill. Rows that existed before the new app version deployed only have full name populated. A background job copies in small batches (on the order of 500, 1,000 rows per update statement), each batch taking and releasing its row locks quickly rather than holding one giant lock for the whole table. This is the only phase that touches every row, and doing it in small chunks is precisely what keeps it from causing noticeable contention with live traffic. The batch loop typically targets and is done once that predicate returns nothing.

Phase 3, Contract. Once the backfill is verified complete and every running app server has been upgraded to the version that reads display name, you finish the migration, then. There's a refinement worth knowing for large tables: the validation itself can be split into two steps, add the constraint as first (Postgres accepts new rows under the constraint immediately but skips scanning existing rows, so it doesn't block on table size), then run separately, which scans the existing rows for compliance without taking a blocking lock the whole time. Once the column has no NULLs left (checked explicitly, you should safety check for remaining NULLs before constraining, so you can't accidentally lock in a half backfilled table), dropping the old column is itself a cheap metadata only operation.

The pattern generalizes well beyond a simple rename: it's the same three phase shape for changing a column's type, splitting one column into two, adding a new non nullable column to an existing table, or changing a constraint, anywhere you need the schema to support two "shapes" simultaneously for a transition window.

Prove it: Starting from a table with one column and existing rows, run all three phases against live "old" and "new" write paths: confirm the expand phase completes near instantly and doesn't break inserts using only the old column name; run a batched backfill and confirm NULLs in the new column disappear row by row as each batch commits; confirm the contract phase refuses to proceed if any NULLs remain, and succeeds (dropping the old column, enforcing NOT NULL on the new one) once they don't.

Level 10, CDC Pipeline from the Postgres WAL.

Capability: Tap Postgres's write ahead log to stream every mutation to a downstream system (search index, cache, warehouse) in real time, with zero coupling to the application code that made the write.

Concepts in this level's cluster: the WAL as crash safety mechanism, logical replication, publications, replication slots, decoder plugins (test decoding, pgoutput), consuming/draining a slot, downstream sinks and upserts, production tooling (Debezium, pg recvlogical).

Teaching.

The WAL exists in every Postgres installation for one core reason: crash safety. Before any change is applied to a heap page, Postgres first writes a record describing that change to the WAL; on restart after a crash, it replays the WAL to reconstruct any work that wasn't fully flushed to the data files yet. This log exists regardless of whether you ever configure CDC, CDC is simply a way of reading a log that's already there for another purpose.

Change Data Capture (CDC) taps that log so downstream systems can mirror every mutation in real time without the application ever having to explicitly notify them. The mental image: a restaurant kitchen with an order ticket rail. The waiter puts the ticket on the rail first, the permanent record, and the cooks work from it; even if a dish gets dropped, the ticket is still there and the order can be replayed. The kitchen never shouts "a burger just sold!" directly to the cashier, a runner watches the rail and relays each completed ticket to whoever needs it (cashier, inventory, analytics). The WAL is the rail; your CDC consumer is the runner; the search index, cache, and data warehouse are the sinks. The kitchen (your application) never changes to make this work, the fan out lives entirely in infrastructure.

Logical replication is the feature that exposes a decoded, table level view of the WAL (as opposed to the raw physical byte level log used for streaming replication of an entire cluster). Two objects opt you in:
Publication  declares which tables (and optionally which columns) are exposed, a subscription list.
Replication slot (pg create logical replication slot) is a durable cursor into the WAL that Postgres holds open on behalf of one named consumer. Critically, Postgres will not discard WAL segments until every slot covering them has confirmed it has read past them. This is what makes slots safe against a consumer going offline briefly, the WAL simply accumulates and waits rather than being deleted out from under the consumer. It's also the operational hazard to know about: an inactive slot that's never drained will cause WAL to accumulate indefinitely and can fill your disk, this is worth monitoring in production via the pg replication slots view.

A slot is created with a decoder plugin argument, and there are two you'll encounter:
test decoding emits human readable text, e.g., great for learning and debugging because you can read it directly.
pgoutput is the standard binary protocol used by both streaming replication and production CDC tooling like Debezium.

Both carry the same semantic content; test decoding just trades efficiency for human readability.

Consuming events is a single SQL level call: returns rows, each representing one WAL record (a BEGIN, a DML statement, a COMMIT). Calling this function advances the slot's position, so events aren't returned twice on the next call, it's a drain, not a peek (there's a separate peek function, pg logical slot peek changes, for inspecting pending events without consuming them). In production at higher throughput, this same fundamental mechanism is what pg recvlogical (a CLI tool for a continuous live stream) or Debezium (a Kafka based production CDC connector) build on top of, Debezium specifically wraps pgoutput and additionally handles slot management, a schema registry, and offset storage, so the manual slot and drain loop you'd write by hand is a minimal version of what it automates.

The downstream sink applies each event as an upsert (for INSERT/UPDATE) or a delete. If the sink is a search index, this keeps it exactly current with the source table; if the sink is another Postgres database, this is logical replication in its standard, complete form. The architectural property worth internalizing: the application writes to Postgres exactly once, using ordinary DML with zero CDC specific code, the entire fan out to as many sinks as you want lives outside the application, in infrastructure that watches the WAL.

One configuration prerequisite matters and is easy to miss: logical replication requires set on the Postgres instance (one setting in postgresql.conf or the equivalent Docker/managed service environment variable). Without it, slot creation will actually succeed, but no events are ever emitted, a confusing failure mode if you don't know to check this setting first.

Prove it: Create a publication and both a pgoutput and a test decoding slot on a table. Apply an INSERT, an UPDATE, and a DELETE as ordinary DML with no special code path. Drain the text decoding slot and confirm you get back one structured event per mutation, correctly typed as insert/update/delete, with the LSN advancing each time so repeated drains don't return the same event twice.

Glossary.
Schema, the declared set of tables and their column types that a query runs against.
numeric, exact decimal type; use for money to avoid floating point rounding error.
timestamptz, timestamp stored as a UTC instant, converted to session timezone for display; safer than timezone less timestamp.
uuid, 128 bit random identifier; avoids sequential ID leakage and needs no central coordinator to generate.
Primary key (PK), column(s) guaranteed unique in a table, auto indexed by Postgres.
Foreign key (FK), a constraint requiring a column's value to exist in a referenced table's column; prevents orphaned rows.
INNER JOIN, keeps only rows with a match on both sides.
LEFT JOIN (LEFT OUTER JOIN), keeps every left side row, filling unmatched right side columns with NULL.
GROUP BY / aggregates, partitions rows into groups and computes one summary value (COUNT, SUM, AVG, MIN, MAX) per group.
1NF / 2NF / 3NF, normal forms: atomic columns; no partial dependency on a composite key; no transitive dependency between non key columns.
Denormalization, deliberately duplicating data for read performance, chosen consciously.
N+1 problem, one query to fetch parents, then one additional query per parent to fetch children; query count scales with row count. Fixed by a JOIN.
Window function, computes a value across a set of related rows ("window," defined by OVER) without collapsing them, unlike GROUP BY.
ROW NUMBER / RANK / DENSE RANK, three ways of numbering rows that differ in how they treat ties and whether ties leave a gap in the sequence., scopes a window function to reset per group, like GROUP BY but without collapsing rows.
CTE (WITH), a named, reusable intermediate result at the top of a query.
Recursive CTE, anchor + recursive step, looped until no new rows appear; the only standard SQL way to traverse trees/graphs of arbitrary depth.
Sequential scan, reading every row in a table because no usable index exists.
B tree index, the default, balanced tree index; best for equality, range, and ordering.
GIN index, inverted index for searching inside composite values (arrays, JSONB, full text).
GiST index, extensible index framework for custom types like geometry and ranges.
Composite index, a multi column index where column order determines which query shapes it can serve.
Partial index, an index limited to rows matching a predicate; smaller and cheaper when only a subset is ever queried.
Covering index / index only scan, an index with extra included columns letting a query be answered without touching the table heap at all.
EXPLAIN /, shows the query plan; ANALYZE actually executes and reports real timing/row counts/buffer usage alongside the planner's estimates.
Isolation level, how much of other transactions' concurrent activity is visible to yours (READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE).
Dirty read / non repeatable read / phantom read, three specific anomalies from weak isolation; Postgres never permits dirty reads.
MVCC (multi version concurrency control), Postgres's mechanism for giving each transaction a consistent snapshot without blocking concurrent writers; every row version tracks xmin/xmax.
Row level lock, taken by, UPDATE, DELETE; held until commit/rollback.
Deadlock / wait for cycle, two transactions each waiting on a lock the other holds; Postgres detects the cycle and aborts one side.
Lock ordering, the structural fix to deadlocks: always acquire shared locks in the same order everywhere.
Replication lag, the gap between a primary's committed WAL position and a replica's replayed position.
LSN (log sequence number), Postgres's monotonic pointer into the WAL, used to compare primary/replica progress.
Read your writes (RYW), guaranteeing the writing session sees its own write even when reading from a lagging replica, by comparing LSNs.
Bloat / dead tuples, disk space occupied by old row versions left behind by MVCC's never overwrite behavior.
VACUUM / VACUUM ANALYZE / autovacuum, reclaims dead tuple space and refreshes planner statistics; autovacuum runs this automatically in production.
Expand / contract, the three phase safe schema migration pattern: add new structure alongside old, backfill in batches, then remove the old structure once nothing depends on it.
WAL (write ahead log), the durability log every Postgres write goes through first; the foundation for both crash recovery and CDC.
Logical replication / publication / replication slot, the mechanism, subscription declaration, and durable consumer cursor that together expose table level change events from the WAL.
CDC (Change Data Capture), streaming every database mutation to downstream systems in real time by tapping the WAL, decoupled from application code.


Part 5. Query Sandbox.

SQL query sandbox.
A relational database is just a set of named, typed tables, and SQL is the language that lets you slice, filter, and sort those tables with a single declarative sentence.

Intuition.

Think of a spreadsheet where every column has a strict type enforced by the database engine rather than the person entering data. The type isn't decoration, it's a contract: the engine stores numeric amounts without the rounding errors that floating point arithmetic introduces, keeps timestamptz datetimes anchored to UTC so they survive daylight saving changes, and generates uuid primary keys that are globally unique without a central counter. SQL's is your query language: you describe what rows you want, not how to find them, and the database figures out the retrieval.

What's actually happening.

Every SQL query runs against a schema, a declaration of tables and their column types. Types are the first design decision that matters:
stores exact decimal values. float would silently accumulate rounding error on currency arithmetic ( is not exactly in IEEE 754). For money, always numeric.
timestamptz ("timestamp with time zone") stores a UTC instant and converts to the session timezone on display. timestamp (without timezone) drops the offset, which causes silent data corruption when servers change timezone or users are in different regions.
uuid is a 128 bit random identifier. It avoids the sequential leak problem of a serial (integer) key and allows rows to be created in multiple places without coordination, useful for distributed systems and for not exposing a record count to the outside world.

A SELECT statement has three core clauses you use every day, choose which columns to return (or for all)., filter rows; the database evaluates the predicate per row and keeps only those where it's true. Comparisons work intuitively on every type., sort the result set. Without, the database makes no guarantee about row order, even if it looks stable in practice.

Walkthrough.

The PoC seeds a single orders table with eight rows. server.ts exposes two routes, returns the column list and the full set of preset queries. This route needs no database connection; it is always available and is called on page load to populate the schema panel and the preset buttons., runs a named, hard coded SQL query against Postgres. On every call the server runs SEED SQL first ( + ), so the table and its rows are always present regardless of whether you just started a fresh database. The query result includes both the raw rows and the fields metadata, specifically the Postgres OID (object identifier) of each column's type, which the client translates into a human readable label (uuid, numeric, timestamptz, etc.) and color codes.

The six presets cover every concept in the cluster:
All orders, to see newest first; no filter.
Completed USD orders, showing how two equality conditions combine with AND.
Alice's orders, single customer filter, ascending.
High value orders ( $100), numeric comparison demonstrating that on a numeric column works exactly.
Orders since April 2024, range filter on timestamptz using an ISO 8601 literal; Postgres parses and compares it as an instant.
Pending orders, plain equality on the status column.

Each result panel shows: the SQL verbatim, a plain English description of what the clause does, the returned rows, and a per column type badge derived from the OID. UUID values are truncated to 8 characters in the UI to save space, the full value is the actual uuid type in the database. When Postgres is not running, the route returns with a hint to start the Docker profile; the UI shows the error with the hint text so you know exactly what to do.

Tools.
PostgreSQL, the real database engine; numeric, timestamptz, and uuid are all native Postgres types, and the behavior described here is the actual engine behavior, not a simulation.
pg (node postgres), the Node.js driver; returns both rows (the data) and fields (column metadata including OIDs), which is how the UI knows the type of every column at runtime.
psql, the Postgres command line client; run to inspect the schema, and paste any query from the preset list to run it interactively. Indispensable for exploring and debugging SQL.
EXPLAIN, prefix any SELECT with EXPLAIN (or to actually run it) to see the query plan: which indexes the planner chose, estimated vs actual row counts, and where time was spent. Use it whenever a query is slower than expected., Postgres function that returns the type name of any expression; useful for confirming the actual storage type of a computed or coerced value in psql.
DevTools Network panel, inspect the response to see the raw JSON, including the fields array with OIDs, exactly as the client receives it.
Docker, starts the Postgres container; the routes return with a helpful message until this is running.


Part 6. Join Visualizer.

Join visualizer.
Primary keys identify rows, foreign keys link tables together, and joins let you query those links, understanding which rows survive each join type is the single most important SQL mechanic to internalize.

Intuition.

Think of two stacks of index cards: customers on the left, orders on the right. Every order card has a customer number pencilled in the corner.
INNER JOIN, lay both stacks face up and keep only the pairs that share the same number. Cards with no partner in the other stack get thrown away. Dave placed no orders, so his card hits the bin.
LEFT JOIN, same matching, but never throw away a left stack card. If Dave has no partner, you keep his card and write "n/a" across every right stack field.
GROUP BY + aggregates, once you have a joined result, fold it: one card per customer, with the count and total written in the margin. COUNT tallies; SUM adds up.

The FK column (customer id on demo orders) is the pencilled number, the rule that decides which cards pair.

What's actually happening.

Primary key, a column guaranteed unique in its table; Postgres auto creates a B tree index on it so lookups by PK are O(log n).

Foreign key, a constraint telling Postgres "this value must exist in the referenced column." It prevents orphaned orders (you can't reference customer id 99 if that customer doesn't exist) and documents the relationship in the schema itself.

INNER JOIN evaluates the ON predicate for every combination of left and right rows, keeps only those where the predicate is true. The result set contains only matched rows.

LEFT JOIN (aka ) extends INNER JOIN: any left table row that matched nothing still appears, with NULL in every right table column. No left row is ever lost.

GROUP BY partitions the result into groups sharing the same value(s). Aggregate functions, COUNT, SUM, AVG, MIN, MAX, are applied per group, collapsing multiple rows into one summary row. If you before grouping, customers with no orders contribute a NULL order row; turns that NULL into so the summary is meaningful.

Walkthrough.

Schema (server.ts ): demo customers has id (PK) and name. demo orders has id (PK), customer id (FK becomes demo customers.id), product, and amount (numeric, not float, exact decimal for money). Seed inserts Alice, Bob, Carol, Dave; Alice gets two orders, Bob and Carol one each, Dave none, this setup makes the join type differences immediately visible.

runs:

Returns 4 rows, Alice appears twice (two orders), Dave is absent. The colour coding in the UI makes it obvious which customer each row came from.

changes INNER to and returns 5 rows, identical to INNER except Dave now appears with NULL in the order columns. This is the key difference: LEFT JOIN is "give me every customer, whether or not they've bought anything."

wraps a LEFT JOIN in a with and. Using (not ) is deliberate: when o.id is NULL (Dave's row), COUNT ignores it and returns. would count the NULL row and return, a subtle but important distinction. Results are ordered by so the biggest spenders appear first.

Graceful degradation: every route is wrapped in try/catch. If Postgres is unreachable (Docker not running), the server returns with error and hint fields; the UI surfaces the hint in an amber banner rather than crashing.

Row colouring in the UI: each customer is assigned a colour (violet, sky, amber, rose). That colour follows each row through both the raw tables and the join results, so you can see Alice's two order rows come from the same source customer.

Tools.
PostgreSQL, the engine enforcing PK uniqueness, FK referential integrity, and computing the joins. The constraint enforcement is real: try inserting an order with and Postgres rejects it.
numeric type, use this (not float or real) for monetary amounts. float can't represent 0.1 exactly; numeric is exact decimal arithmetic.
pg (node postgres), the Node driver. Uses a Pool here (shared connections across multiple requests) because these are simple reads with no isolation requirements, contrast with the L06 isolation demo which uses raw Client instances.
psql, run and to inspect column types and FK constraints; run joins by hand to feel the row counts before the UI shows them.
EXPLAIN, run to see whether Postgres uses a nested loop, hash join, or merge join. On four rows it's trivially a sequential scan, but on millions of rows the join strategy becomes critical.
DevTools Network panel, watch the three separate fetch calls (seed, join type, agg) with their response payloads; useful for confirming the shapes your server returns.
pg dump, snapshot the demo schema and data  to share a reproducible state or diff schema changes.


Part 7. Normalization N Plus One.

Normalization & the N+1 problem.
Normalization organizes data so each fact lives in exactly one place; the N+1 problem is what happens when you forget that relationships between those places need to be traversed efficiently.

Intuition.

Imagine a contact list in a shared spreadsheet. Every row is a phone call. For each call you wrote down the caller's name, email address, and department, on every single row. Now the caller changes departments. You have to hunt down and update 47 rows. Miss one and your data lies.

Normalization is moving the caller's details into a separate Contacts sheet with a single row per person, and putting just a contact ID on each call row. Now a department change is one edit.

The N+1 problem is what happens when you forget to use that relationship efficiently. You load all the contacts (1 trip to the Contacts sheet), then for each one you flip over to the Calls sheet to find their calls (1 more trip per contact = N more trips). With 3 contacts that's 4 trips. With 1 000 it's 1 001. A JOIN is flipping both sheets open at once and reading them together, always 1 trip.

What's actually happening.

Normalization.

1NF (First Normal Form): every column holds one atomic value, no comma separated lists in a cell.

2NF: no partial dependency, every non key column depends on the whole primary key, not just part of it. (Relevant when the key is composite.)

3NF: no transitive dependency, non key columns depend on the key, not on each other. In flat posts, author bio depends on author email, which itself depends on id. That transitive chain breaks 3NF.

The fix: pull author name, author email, and author bio into an authors table. Posts keep only author id as a foreign key. Now author bio is stored once. A UNIQUE constraint on authors.email enforces that no two rows describe the same person.

Deliberate denormalization is the reverse: you choose to duplicate a fact for read performance, usually in analytical workloads where joins are expensive and data rarely changes. But you do it consciously, not by accident.

Indexes.

When Postgres looks up, without an index it reads every row in posts (a sequential scan). With a B tree index on author id it navigates the index tree in O(log n) steps. The foreign key doesn't create the index automatically, you add it. With the N+1 pattern you're paying that scan cost N times; with a JOIN you pay it once (or zero times if the planner finds a smarter path).

The N+1 pattern.

It appears in ORM code like:

ORMs generate this silently. The total query count scales with the number of parent rows, so in development (with 5 rows) it's invisible; in production (with 50 000 rows) it causes timeouts.

The fix: a JOIN.

One round trip. Postgres fetches both tables and matches rows as it goes. The application then groups the flat result by author id, a trivial in memory pass.

Walkthrough.

The PoC runs against real Postgres (server.ts) and has four routes under, idempotent setup. Creates two schemas side by side:
flat posts, one table with all author and post columns mixed together (duplicates and all).
authors + posts, the normalized pair, with a REFERENCES foreign key enforcing referential integrity.

Seed inserts 3 authors and 8 posts, then re derives the normalized data from the flat table so they're always in sync., queries flat posts and returns all rows plus. The Flat tab renders the raw rows; the duplicated email and bio columns are highlighted in rose to make the redundancy visible., runs exactly the ORM anti pattern:
(1 query)
A JavaScript for loop that fires for each author (N queries)
It returns the grouped result and a queryCount of. With 3 authors that's 4., one SQL JOIN query returns every author and post row. The server groups them into the same shape as the N+1 response. queryCount is always.

The UI has three tabs. Each tab shows a fetch button and, after fetching, the result plus a query badge (green for 1, red for many). When both the N+1 and JOIN tabs have been fetched, a side by side comparison card appears showing the raw numbers, the point where the concept clicks.

All routes degrade gracefully: if Postgres isn't running they return with a hint telling you to run. The UI surfaces this in an amber warning banner.

Tools.
PostgreSQL, the actual engine; normalization, foreign keys, and indexes are database level constructs, not application level.
pg (node postgres), raw SQL driver; used here specifically so the generated SQL is visible and unambiguous, unlike an ORM that hides it.
REFERENCES /, declares the relationship between posts.author id and authors.id; Postgres enforces it, making orphaned posts impossible.
UNIQUE constraint, on authors.email; prevents two author rows describing the same person, the database level enforcement of 3NF.
EXPLAIN /, shows the query plan; use it to see whether Postgres chose a sequential scan or an index scan, and what the actual vs estimated row counts are. Run on the N+1 inner query to see the scan cost per iteration.
psql, connect directly  and run, to inspect the schema. Run by hand to see plans.
pg stat statements, a Postgres extension that tracks how many times each query has been executed; the fastest way to catch N+1 in a running app (look for a query with a very high calls count and low mean exec time).
ORM query logging, in Prisma, Sequelize, or Drizzle (built in), enable SQL logging in development to see every generated query. The N+1 is usually obvious the moment you read the log.
Docker, spins up the Postgres instance the routes connect to; everything 503s until it's running.


Part 8. Window Functions.

Window functions, CTEs & leaderboard.
SQL gives you two ways to look sideways at other rows without collapsing the result: window functions let each row peek at its neighbors; CTEs let you name a sub result and reference it like a table.

Intuition.

Window functions.

Imagine a race result sheet. A regular hands you a summary slip per team, individual runners vanish. A window function is like adding columns to the right of every runner's row: their overall place, their place within their team, the running cumulative time so far, all without dropping anyone from the sheet.

The "window" is the set of rows the function looks at when computing each cell. You define it with.

CTEs.

A CTE  is a named temporary result you write at the top of a query. Think of it as a whiteboard: jot down an intermediate calculation, then reference it by name as many times as you need in the main query. It makes complex SQL readable, and it lets you express recursion, which plain SELECT cannot do at all.

What's actually happening.

Window functions.

The OVER clause defines the window frame, the rows visible to the function as it computes the value for this row. No OVER clause means a plain aggregate; OVER means a window function. The row itself is never removed from the output.

Three ranking functions over the same window, three different behaviors:

So scores yield:
ROW NUMBER: 1, 2, 3, 4, 5
RANK: 1, 1, 3, 4, 4
DENSE RANK: 1, 1, 2, 3, 3

scopes the window to a subset of rows. resets the ranking for each department, Grace is number 1 in PM without beating Alice in Eng.

is a running total: for each row, sum every row from the first through the current one. The frame clause makes this explicit.

Regular CTEs.

dept agg is computed once; the outer JOIN references it like a real table. Compare to a correlated subquery, that re runs once per row in wf scores. The CTE pays the aggregation cost once, then reuses it. (Postgres's planner may inline a simple CTE, but the intent and readability are the same.)

Recursive CTEs.

Postgres executes this as a loop: start with the anchor rows, apply the recursive step to get new rows, repeat until no new rows are produced, then union everything together. It's the only standard SQL construct that can traverse a graph or tree of arbitrary depth.

Walkthrough.

The PoC has three tabs, each calling a different route on server.ts.

Leaderboard tab, seeds wf scores (10 players, three departments, several intentional ties) on first hit. The query selects every player once and attaches five computed columns, row num, rank, dense rank, running total, and dept rank, all via window functions. The UI table highlights cells where (gaps in red) and where (no gap in amber), making the difference tangible. The score bar and running total column show how accumulates.

CTE dept totals tab, the CTE dept agg pre aggregates per department, then the outer query joins and computes each player's percentage share. The UI renders a bar chart per department scaled to 100%: you can immediately see that Grace and Ivy tie at 450 but each represents a different share of PM's total than Alice's 420 represents of Eng's total.

Recursive CTE tab, seeds wf org (a 9 node org tree) on first hit. The recursive CTE starts at the CEO (the only row), then iteratively joins children, accumulating depth and a path string. The UI renders the tree indented by depth, and shows the raw path column at the bottom so you can see exactly what the recursive step built.

All three routes degrade gracefully if Postgres is unreachable: they catch the connection error, return with, and the UI surfaces the amber warning banner, the page never crashes.

Tools.
PostgreSQL, the real engine; window functions and recursive CTEs are standard SQL but this PoC runs them against an actual Postgres instance so you can inspect real execution plans.
pg (node postgres), thin driver using dedicated Client connections (not a pool), one per request, to keep connection state unambiguous., the three ranking window functions; reach for RANK when ties should leave gaps (sports rankings), DENSE RANK when they shouldn't, ROW NUMBER when you need a unique ordinal regardless., running aggregate; the ROWS frame clause makes the accumulation explicit and predictable., scopes a window function to a subset of rows, resetting the calculation per group; equivalent to within the window.
(CTE), name an intermediate result for readability and reuse; use when the same sub query appears more than once or when the query logic has a natural "first compute X, then use X" shape., the only standard SQL way to traverse trees and graphs; the anchor provides starting rows and the recursive step joins back to the running result until no new rows emerge., run this on any of the three queries in psql to see the actual execution plan, real vs estimated row counts, and where time is spent. Essential for understanding whether Postgres inlined a CTE or materialized it.
psql, run the window function and CTE queries directly to experiment with variations or frame clauses without touching the app.
pg stat statements, extension that tracks execution counts and total time per query shape; use in production to find which window function queries are the expensive ones.
Docker, spins up the Postgres container the routes connect to; required before any route works (they 503 with a clear hint otherwise).


Part 9. Index Types.

Index types & query planning.
An index is a pre sorted data structure that lets Postgres skip most of the table; the right index type and column order can drop a ten second query to milliseconds, and the wrong one does nothing at all.

Intuition.

Think of a library. Without a catalog you'd walk every shelf to find a book, that's a sequential scan. A card catalog sorted by author is like a B tree index on author: you jump straight to the right drawer. A card catalog that also lists the shelf location and the title on the same card means you never even have to walk to the shelf, that's a covering index. A catalog limited to just sci fi books is a partial index: it's smaller and faster when you only ever want that section.

What's actually happening.

Postgres stores table rows in unordered heap pages. Every query either reads all those pages (sequential scan) or uses an index to find exactly which rows it needs first.

Index types.
B tree (the default). A balanced tree sorted by the indexed value. Excellent for equality  and range queries (, BETWEEN), and for on the indexed column. The workhorse for 95% of indexes.
Hash. A flat hash table, O(1) equality lookups, but useless for ranges or sorting. Rarely needed since B tree handles equality just as fast in practice.
GIN (Generalized Inverted Index). An inverted index: for each element inside a value (an array item, a JSONB key, a tsvector lexeme) it stores which rows contain it. Essential for lookups, JSONB containment, and full text search.
GiST (Generalized Search Tree). A framework for user defined datatypes, geometry, ranges, network addresses. Powers PostGIS spatial queries and range overlap operators.

Composite, partial, and covering.
Composite index, columns listed in order. Postgres can use it for queries filtering on col a alone (leading prefix), or on both. The order matters: helps perfectly, but does not.
Partial index, only rows matching the predicate are indexed. If 95% of orders are delivered but you always query shipped, an index scoped to is tiny, stays in cache, and updates cheaply.
Covering index, adds extra columns to the index leaf pages so Postgres can answer the query from the index alone, never touching the heap. This is called an index only scan. It eliminates the most expensive part of an index lookup when the table is large.

and cost.

When Postgres receives a query, the query planner estimates the cost of every possible access path and picks the cheapest. runs the real plan and shows you both the estimated and actual costs:
cost, arbitrary units (roughly "disk pages read"). First number is startup cost; second is total.
actual time, milliseconds. The ground truth.
rows, estimated vs actual. A large gap means stale statistics; run to fix.
Buffers (with BUFFERS option), how many 8 kB heap pages were read. Covered queries read zero heap pages.

Walkthrough.

The PoC uses a single table orders with 100 000 rows (user id, status, amount, created at). Every run targets exactly the same query:

Step 1, Seed. creates the table (idempotent), inserts 100k randomised rows once, and drops all non PK indexes so every run starts from a clean state.

Step 2, Run an index type. drops any existing index, creates the requested one (or none), then runs on the query. It returns both the raw plan text (for the full picture) and a numeric summary.

What each index does to the plan:

The UI shows the node type (the plan label), total cost, actual time, and heap blocks read, and computes the percentage improvement vs the no index baseline. Run "No index" first to set the baseline, then step through the rest.

If Postgres isn't running the routes respond with a hint to start the sql Docker profile, the demo never hard crashes.

Tools.
PostgreSQL, the real engine; all index behaviour here is live MVCC Postgres, not simulation.
pg (node postgres), the Node driver; plain Client connections (not a pool) so each explain run owns its DDL lifecycle cleanly., your primary SQL debugging tool. ANALYZE executes the query and records actual times/rows; BUFFERS shows how many 8 kB pages were touched. Use this whenever a query is slower than expected., the human readable version of the same plan; easier to read in a terminal or for pasting into a bug report.
pg indexes system view, lists every index on every table; used here to confirm what's currently installed before each run.
psql, run to inspect the schema and to list indexes interactively; use for quick manual benchmarks.
pg stat user indexes, shows how many times each index has actually been scanned in production; the definitive way to find unused indexes that are wasting write overhead., updates the planner's row count statistics; run it after bulk loads to stop the planner from making wildly wrong cost estimates.
Docker, brings up the Postgres instance the routes connect to; required before any route works.


Part 10. Isolation Levels.

Isolation levels & phantom reads.
A transaction's isolation level decides how much the rest of the database is allowed to "leak in" while it runs. Loosen it and you trade consistency for concurrency; a phantom read is one specific way that trade bites you.

Intuition.

You're counting cars in a parking lot for a report. Eyes open counting (READ COMMITTED): a car drives in halfway through, your second tally is higher than your first, and your own report contradicts itself. Photo first counting (REPEATABLE READ / SERIALIZABLE): you snap a photo and count from it, cars come and go in reality, but your snapshot is frozen, so both counts agree. The isolation level is just which of these two counting styles the transaction uses.

What's actually happening.

A transaction groups statements so they commit or roll back as a unit. Isolation (the I in ACID) controls visibility of other transactions' committed changes mid flight. The SQL standard defines anomalies and the levels that forbid them:
Dirty read, seeing another transaction's uncommitted data. (Postgres never allows this, even at its loosest.)
Non repeatable read, re reading the same row and getting a different value because someone committed an update between your reads.
Phantom read, re running the same WHERE and getting a different set of rows because someone committed an INSERT/DELETE matching your predicate.

Levels, loosest to strictest: READ UNCOMMITTED becomes READ COMMITTED becomes REPEATABLE READ becomes SERIALIZABLE, each forbidding more anomalies. Postgres implements this with MVCC (multi version concurrency control): every row version is tagged with transaction visibility info, so a reader sees a consistent snapshot without blocking writers. At READ COMMITTED each statement gets a fresh snapshot; at REPEATABLE READ the snapshot is fixed at the transaction's first read, which is why phantoms vanish. (Notably, Postgres's REPEATABLE READ already blocks phantoms, stricter than the standard strictly requires.)

Walkthrough.

The PoC runs the anomaly against real Postgres using three separate client connections so the isolation is unambiguous (server.ts).

Setup per run: create widgets if needed, insert exactly 3 red rows, a clean baseline.

Then the choreography, with two distinct connections A and B:
A and becomes 3. This first read also fixes A's snapshot under REPEATABLE READ / SERIALIZABLE.
B (a separate connection) INSERT one more red row, and because it autocommits, that row is now committed and visible to anyone not holding an earlier snapshot.
A runs the identical count again.
A COMMITs; the response reports first, second, and.

The client lets you run each level and shows the verdict:
READ COMMITTED becomes 3 then 4: the phantom appears (A's second statement took a fresh snapshot that includes B's insert).
REPEATABLE READ / SERIALIZABLE becomes 3 then 3: A counts from its frozen snapshot; B's row is invisible to it.

If Postgres isn't running, every route degrades gracefully, with a hint to start the sql Docker profile, so the PoC never hard crashes; it just tells you what's missing. (Requires; Docker must be running.)

Tools.
PostgreSQL, the real engine; the whole point is to watch MVCC actually hold a snapshot, not simulate it.
pg (node postgres), the driver; uses dedicated Client connections (not a pool) because isolation is per connection per transaction, a pooled connection would muddy which transaction sees what., sets the level explicitly per transaction; this is the knob the whole PoC turns., confirms what level the server actually applied (catches typos/defaults)., the day to day SQL debug tool: run it on a slow query to see the real plan, row estimates vs actuals, and where time goes.
psql, open two terminal sessions and run the BEGIN/INSERT/COMMIT dance by hand to feel the anomaly without the app.
pg locks / pg stat activity, system views to inspect who holds what lock and which transactions are waiting; use when a query hangs or you suspect contention/deadlock.
Docker, spins up the Postgres instance; required before the routes work (they 503 with a hint otherwise).

Choosing a level in real systems is exactly this trade, too loose and you get heisenbugs under load, too strict and you pay in serialization failures and lock contention.


Part 11. Deadlock Mvcc.

Deadlocks & lock ordering fix.
A deadlock is what happens when two transactions each hold a lock the other needs, they wait for each other forever, so Postgres kills one to break the stalemate. The fix is always the same: make every caller lock the same resources in the same order.

Intuition.

Two people at a dinner table. Alex grabs the salt, then reaches for the pepper. Bri grabs the pepper first, then reaches for the salt. Each is now waiting for the other to let go. Neither will, because they're both waiting. A deadlock. A third person (Postgres) just picks one of them and says "you lose, put it down and try again."

The fix: agree that everyone always picks up salt first, pepper second. Now Bri has to wait for Alex to put down the salt before she can grab it, but once Alex puts it down, Bri can grab both in sequence. No cycle, no deadlock, just a brief wait.

What's actually happening.

Postgres uses row level locks for, UPDATE, and DELETE. A lock is held until the transaction commits or rolls back. When two transactions need the same set of locked rows but acquire them in opposite order, they create a wait for cycle:
A holds lock on row 1, waits for row 2.
B holds lock on row 2, waits for row 1.

Neither can proceed. Postgres runs a deadlock detector periodically (triggered whenever a backend starts waiting). It looks for cycles in the wait for graph using a depth first search. When it finds one it picks a victim, usually the transaction that's cheapest to retry, and raises, rolling back that transaction. The surviving transaction's lock request is then granted.

MVCC (Multi Version Concurrency Control) is what lets Postgres give each transaction a snapshot without blocking plain reads. Every row version carries xmin (the transaction that created it) and xmax (the transaction that deleted/updated it). A reader doesn't take any lock; it just filters row versions by whether xmin committed before its snapshot and xmax hasn't. Writers still take row level locks because two writers updating the same row must serialize, a reader seeing a stale version is fine; two writers stomping each other is not.

The lock ordering fix is a convention, not a Postgres feature. It works because a cycle requires at least two parties holding complementary locks. If everyone always acquires lock A before lock B, the first party through gets A, and the second waits on A, never forming the cross hold that creates a cycle.

Walkthrough.

The PoC runs both scenarios against real Postgres using three dedicated pg.Client connections per scenario (setup, A, B). Pools would muddy which connection owns which transaction.

Shared setup: accounts table (id, balance) is created if needed, then wiped and seeded with two rows: and.

Deadlock scenario:
A and B both BEGIN.
A acquires, locks row 1.
B acquires, locks row 2.
Both then fire their blocking requests concurrently via Promise.allSettled: A tries to lock row 2, B tries to lock row 1. Postgres's deadlock detector fires, aborts one (the rejected Promise), and the other's lock is granted.
Both are rolled back. The response reports which side was aborted and the full step by step trace.

Fixed scenario:
A and B both BEGIN.
A acquires row 1, then row 2, does its updates, and commits, releasing both locks.
B then acquires row 1 (no wait, A is done), then row 2, does its updates, commits.
Final balances are returned: row 1 = 95, row 2 = 105.

Lock inspector: queries pg locks joined to pg class and pg stat activity to show live row level lock state on the accounts relation, useful if you want to open two psql sessions and watch contention in real time.

If Postgres isn't up, every route returns with a hint to start the sql Docker profile, same graceful degradation pattern as the L06 PoC.

Tools.
PostgreSQL, the real engine; is a real Postgres error code you will see in production logs. This PoC reproduces it on demand.
pg (node postgres), the driver; dedicated Client instances (not a pool) ensure each connection has its own transaction state and lock set. Pooled connections share nothing about transaction context but using a pool here would risk confusing which connection holds which lock., the explicit row level write lock statement. Takes a lock immediately (blocking if another transaction holds it) without needing to actually update the row yet.
pg locks, system view; shows every lock currently held or waited on. Join to pg class for table names, pg stat activity for the SQL being run. Use when a query hangs and you suspect lock contention.
pg stat activity, shows all active backend connections with their state (, active, idle) and the current/last query. The primary tool for finding stuck or long running transactions.
deadlock timeout (GUC), how long Postgres waits before checking for a deadlock cycle (default 1 s). Lower it in dev to make cycles surface faster; don't go too low in prod or the detector runs constantly.
psql, open two terminal sessions and manually replay the BEGIN / / dance to feel the block, then commit one to unblock the other. Nothing beats doing it by hand once., the first tool to reach for on a slow query: shows the actual plan, real vs estimated row counts, and where time goes. Not directly used here (this PoC is about locks, not plans) but essential for slow query tuning in the same cluster.
Docker, spins up Postgres; required before any route works (they 503 with a hint otherwise).


Part 12. Replication Lag Ryw.

Replication lag & read your writes.
A read replica is never quite up to date, replication lag is the gap between what the primary just committed and what the replica has replayed. Read your writes (RYW) is the technique that closes that gap for the one person who just wrote something.

Intuition.

Think of a primary database as a whiteboard in a meeting room, and a read replica as a photographer who snaps a photo every few seconds and projects it in the hallway. Most people in the hallway see a slightly old version of the whiteboard, that's lag. But you're the person who just wrote on it. If you immediately run to the hallway you'll see your own change missing from the photo. Read your writes says: "wait for the photo to update before showing it to the person who just wrote."

The vacuum/bloat story is different but equally physical. Postgres never overwrites a row, it writes a new version and marks the old one dead. A deleted row leaves a "ghost" on disk. Vacuum is the janitor that sweeps up the ghosts so the space can be reused.

What's actually happening.

Streaming replication.

Postgres writes every committed change to the WAL (write ahead log) before acknowledging it. A replica connects to the primary, receives WAL segments over a TCP stream, and replays them in order. The replica's pg last wal replay lsn is always ≤ the primary's pg current wal lsn, the gap is lag. Under light load it's typically 10 ms; under write pressure it can grow to seconds.

The stale read hazard.

A typical pattern: write to the primary for durability, read from replicas to spread load. If a user posts a comment and is immediately redirected to the comments page, which reads from a replica, their own comment may be missing. The user refreshes; it appears. This "I see it, then I don't" experience is a stale read caused by replication lag.

Read your writes (the fix).

The standard technique:
After every write, capture the primary's WAL position (pg current wal lsn).
When the same user's next read lands on a replica, check pg last wal replay lsn.
If the replica's LSN ≥ the write's LSN, the replica has replayed that write, safe to read.
If not, either wait (poll) or fall back to reading from the primary.

This gives a guarantee only for the writing session, other users still get eventual consistency, which is fine.

MVCC and dead tuple bloat.

Postgres's MVCC (multi version concurrency control) never mutates a row in place. An UPDATE writes a new row version and marks the old one dead. A DELETE marks the row dead without removing its bytes. These "dead tuples" accumulate and waste disk space, that's bloat. The pg stat user tables view exposes n live tup and n dead tup per table.

VACUUM walks the table, identifies dead tuples, and marks their space reusable. also updates table statistics so the query planner makes better choices. It does not return space to the OS (use for that, but it takes an exclusive lock). In production, autovacuum runs this automatically; you tune autovacuum vacuum scale factor and related settings to control how aggressively it fires.

Walkthrough.

The PoC has three panels, all backed by real Postgres (server.ts).

Stale read panel.

Two routes: inserts a row on the "primary" and returns the row id plus the current WAL LSN (pg current wal lsn). simulates the replica by sleeping pg sleep before returning the last 10 rows plus the replica's pg last wal replay lsn. The lag slider (0, 2000 ms) lets you feel what a slow replica looks like. In a real system you'd point REPLICA URL at a physical standby, the same routes work without changing anything else.

Read your writes panel.

ties both sides together: it writes on the primary, captures the write LSN, then polls the replica until pg last wal replay lsn advances past it (or times out after 4 seconds). The response shows how many polls it took, whether it succeeded, and the final replay LSN. The lag slider controls how long the first poll sleeps, simulating a slow replica. With a real replica the polling loop is identical; the only difference is the replica URL points to a different host.

Vacuum & bloat panel.

inserts N rows then deletes a configurable fraction, intentionally creating dead tuples. reads pg stat user tables live. runs and returns the after stats. Watch dead tup drop to near zero after the vacuum. You can create bloat repeatedly and compare before/after to see the effect clearly.

All routes degrade gracefully: if Postgres isn't reachable they return with a hint to run, so the PoC never hard crashes.

Tools.
PostgreSQL, the engine; MVCC, WAL based replication, and autovacuum are all built in. The demo uses a single instance and simulates lag in process; a production setup uses REPLICA URL pointing at a hot standby.
pg (node postgres), the driver; dedicated Client connections (not a pool) so LSN reads and row reads go to the intended host.
pg current wal lsn, returns the primary's current WAL position as a human readable LSN (e.g. ). Capture it immediately after a write.
pg last wal replay lsn, returns the replica's replay position. Compare to the write LSN to decide whether the replica is "caught up enough."
pg stat user tables, the system catalog view that shows live/dead tuple counts, last vacuum/analyze time, and index scan counts per table. Essential for spotting bloat without a third party tool., reclaims dead tuples and updates planner statistics in one pass. Run manually when you need immediate space/plan reclamation; autovacuum handles this in production., run on slow queries to see whether stale statistics are misleading the planner (a post bloat symptom); compare row estimates to actuals.
psql, connect directly to primary and replica hosts to inspect pg stat replication (lag per replica), run /, and manually execute VACUUM or.
pg stat replication, system view on the primary listing every connected standby, its replay LSN, and write/flush/apply lag in bytes and time. Use this to monitor real world lag in production.
Docker, spins up the Postgres instance. Routes return 503 with a hint when it's not running.


Part 13. Expand Contract Migration.

Online schema migration: expand / contract.
Renaming a column while your app serves live traffic requires a multi phase deploy, not a single. The expand / contract pattern is the standard way to do it safely at any scale.

Intuition.

Imagine you're replacing a load bearing wall in a house while people are still living there. You don't knock it down first and then build the new one, you build the new wall beside the old one, transfer the load gradually, then remove the old one once nothing depends on it anymore. That's exactly expand / contract: the old column and the new column co exist for a window of time, the application learns to write to both and read from either, and only once every row carries valid data do you drop the old one.

What's actually happening.

Databases are shared state systems. When multiple app servers are running, which is always true during a rolling deploy, and are both hitting the same schema simultaneously. A single statement breaks v1 the instant it runs, because v1 still sends full name in every query.

The fix is to never have a moment where the schema disagrees with any running version of the application. Expand / contract achieves this by splitting the migration into three safe checkpoints:

Phase 1, Expand. (nullable, no default). In Postgres 11+ this is a metadata only operation: it takes no table rewrite, no lock, and completes in microseconds regardless of table size. After this deploy both columns exist; v2 writes both, v1 only writes full name, neither breaks.

Phase 2, Backfill. Rows inserted before v2 was deployed only have full name. A background job copies for each such row in small batches (e.g. 500, 1 000 rows per update) with short lived row locks. This is the only phase that touches every row, and because it happens in tiny chunks it never causes noticeable contention. When the loop drains the predicate, every row now carries a value in both columns.

Phase 3, Contract. Once the backfill is complete and all app servers are on v2 (which reads display name): set on display name, then drop full name. The constraint validation in Postgres 11+ can also be split: add it as first (skips scanning old rows), then later to scan without blocking writes. Dropping the column is then a safe metadata operation.

The pattern generalises beyond column renames to type changes, splitting one column into two, adding non nullable columns, and changing constraints.

Walkthrough.

The PoC steps through all four phases against a real Postgres instance, exposing each as a separate POST endpoint so you can watch the schema change live.

Phase 0, Baseline. Drops and recreates ec users with a single column and seeds 20 rows. This is the starting state: the schema the old application was built against.

Phase 1, Expand. Calls. Because it is nullable and carries no default, Postgres writes nothing to disk, it is a catalog only change. The endpoint then inserts 2 additional rows using the new write path that populates both columns, simulating the first deploy of v2. In the snapshot you'll see rows 1, 20 have NULL in display name; rows 21, 22 have real values.

Phase 2, Backfill. Loops an in batches of 5, committing after each. The response reports how many batches and rows were touched. After this phase every row has a non null display name. NULLs in the snapshot table disappear row by row as each batch commits.

Phase 3, Contract. The server first safety checks for any remaining NULLs (throws if any exist, so you can't accidentally constrain a half backfilled table). Then: followed by. The snapshot now shows only id and display name, the old column is gone and the new one is enforced.

The GET returns the live column list and first 8 rows at any point in the flow, letting the UI reflect the schema state after each phase.

If Postgres is not running every route returns with a hint  rather than crashing, the same graceful degradation pattern used throughout this lab.

Tools.
PostgreSQL, the real engine; without a default is the critical Postgres 11+ behavior that makes expand near zero cost. On older versions (or MySQL pre 8.0) the same operation rewrites the entire table.
pg (node postgres), the driver; uses a Pool because these operations are short UPDATE batches, not long lived transactions that need a dedicated Client., the expand step; makes it idempotent so the migration can be re run safely.
/, advanced Postgres technique to add a NOT NULL constraint without taking a full table lock; the validate step runs as a non blocking scan. Used in production when tables are too large to risk even a brief lock.
information schema.columns, the system view queried by to show which columns currently exist and their nullability; useful during migration to confirm each phase applied correctly.
psql, connect directly to inspect and watch the schema change between phases; also lets you query pg locks to verify that batch updates aren't blocking concurrent reads.
pg stat activity, system view to watch in flight queries; during a backfill job you can observe the batch UPDATEs and confirm they are not accumulating lock waiters., profile the backfill UPDATE to confirm it uses the index on id and that the filter is efficient; if the table lacks an index covering that predicate, each batch may do a sequential scan.
pg stat user tables, check n dead tup and last autovacuum after a large backfill; writing to many rows generates dead tuples and may require a manual before query plans update.
Docker, spins up the Postgres container; required before any route works (they return 503 otherwise).


Part 14. Cdc Wal Pipeline.

CDC pipeline from the Postgres WAL.
Every write to Postgres is first recorded in the Write Ahead Log, Change Data Capture taps that log so a downstream system (search index, cache, replica, data warehouse) can mirror every mutation in real time, with zero coupling to the application that made it.

Intuition.

Imagine a restaurant kitchen with an order ticket rail. When a waiter takes an order the ticket goes on the rail first, it's the permanent record, then the cooks work from it. Even if a cook drops a dish, the ticket is still there; the order can be replayed. The kitchen never shouts directly to the cashier "a burger just sold!" Instead, a runner monitors the rail and relays each completed ticket to whoever needs it (cashier, inventory, analytics).

That rail is the WAL. The runner is your CDC consumer. The cashier, inventory system, and analytics are your sinks (search index, cache, data warehouse). The kitchen (your app) never changes; all coordination flows through the immutable ticket log.

What's actually happening.

The WAL (Write Ahead Log) is how Postgres guarantees crash safety. Before any change lands on a heap page, Postgres writes a record to the WAL. On restart it replays the WAL to reconstruct any uncommitted work. This log exists for every Postgres installation regardless of any CDC configuration.

Logical replication exposes a decoded, table level view of that log. You opt in with two objects:
Publication, declares which tables (and optionally columns) to expose. Think of it as a subscription list.
Replication slot (pg create logical replication slot), a cursor into the WAL that Postgres holds open for a named consumer. Postgres does not discard WAL segments until every slot that covers them has confirmed it has read past them. This durability guarantee is what makes slots safe: the consumer can be offline for a bit without losing events.

The slot takes a decoder plugin argument. pgoutput is the binary protocol used by streaming replication; test decoding emits human readable strings like:

Both carry the same semantic content. This PoC uses test decoding so you can read the output directly without implementing the binary protocol.

Consuming events is a single SQL call. It returns rows, each row is one WAL record (BEGIN, DML statement, COMMIT). Calling it advances the slot's LSN, so the same events are not returned twice. In production, Debezium, pgoutput streaming, or pg recvlogical do the same thing at higher throughput.

The downstream sink applies events as upserts (INSERT/UPDATE) or deletes. If the sink is Elasticsearch, this keeps the search index exactly current. If it's another Postgres database, it's logical replication in its standard form. The key property: the application only writes once (to Postgres); the CDC fan out is entirely infrastructure.

Walkthrough.

The PoC has five routes, all under, idempotent bootstrap. Creates the products table if absent, creates the poc pub publication, and creates both a pgoutput slot (poc cdc slot) and a test decoding slot (poc cdc text slot). Seeds three rows if the table is empty. Safe to call repeatedly; guards prevent duplicates., applies one INSERT, UPDATE, or DELETE to products. The body carries. The handler validates the combination (UPDATE requires all three fields, DELETE only needs id) and returns the affected row. Crucially, this is just a normal DML statement, no CDC specific code. The WAL capture is transparent., calls pg logical slot get changes on the text slot, parses each line with a regex, and returns structured objects. BEGIN/COMMIT lines are filtered out in the UI (they're architectural noise for this demo). The server advances the slot's LSN each call, so events are consumed exactly once per drain cycle., a plain. This is the "source of truth" view, the table the search index is supposed to mirror. After you mutate a row and drain events, you can compare this list with what the CDC stream told the sink., drops both replication slots and truncates the table so the demo is repeatable without leftover slot state.

The Demo UI flow:
Setup initialises the slot and seeds three products. The source table appears on the left.
Pick an operation (insert / update / delete), fill in the fields, click Apply mutation. The server mutates and immediately drains the slot, events appear in the right panel.
Click drain slot any time to pull accumulated events; events accumulate in reverse chronological order so the newest is always at the top.
Reset wipes everything and starts clean.

Each event line shows its LSN (log sequence number, Postgres's monotonic position pointer), the operation type (color coded: green = INSERT, amber = UPDATE, red = DELETE), the table name, and the field values as decoded by test decoding.

If Postgres is unreachable every route returns with a human readable hint, exactly like the other be db PoCs. No route ever throws an unhandled error.

Tools.
PostgreSQL logical replication, the built in WAL decoding feature; requires (one line in postgresql.conf or the Docker compose env). Everything else in this PoC is standard SQL.
pg create logical replication slot, creates the durable consumer cursor; combined with a publication, this is the CDC foundation. Use pg replication slots to inspect active slots.
pg logical slot get changes, the polling API: call it to drain pending events and advance the slot LSN. In production, pg recvlogical (CLI) or streaming replication protocol does this continuously.
test decoding plugin, built in decoder that emits human readable change records; ideal for debugging and learning. Switch to pgoutput for production or to connect Debezium.
pgoutput plugin, the standard binary protocol decoder; used by Debezium, logical replication standby servers, and most production CDC tooling.
Debezium, the production CDC connector (Kafka based) that wraps pgoutput, handles slot management, schema registry, offset storage, and fan out to many consumers. The PoC's slot + drain loop is a minimal version of what Debezium does.
pg replication slots view, inspect all slots. Critical for ops: an inactive slot that is never drained will cause WAL to accumulate and disk to fill.
pg (node postgres), the driver used here; note each route opens and closes a Client (not a pool) because replication slot calls don't benefit from pooling and the single connection lifecycle is clearer for teaching.
psql, run by hand to inspect pending events without advancing the slot (peek, not get). Also use for a live stream in the terminal.
Docker, the compose file sets (or equivalent). Without, slot creation succeeds but events are never emitted.


Part 15. Debug.

Relational Databases: Debugging at Staff Level.
How a production Postgres system actually fails, the order you look at things in the first fifteen minutes, and the judgment call every senior engineer eventually faces: when to stop root causing and stabilize instead.

Database bugs have a signature that makes them uniquely nasty: the database is almost always correct about what you asked it to do, so the bug lives in the gap between what you asked and what you meant. A query returns the wrong rows because your join dropped them, not because Postgres miscounted. An endpoint times out because your code fired 50,000 queries, not because any one was slow. Half of database debugging is refusing to blame the engine and instead asking, precisely, what it was told to do. The other half is knowing that Postgres has already written the answer into a system view, see./tools.md, and remembering to look.

How this layer fails.

The characteristic failure modes of a relational database aren't random; they cluster around the specific mechanisms the course covers. Knowing the taxonomy lets you pattern match a symptom to a cause instead of flailing.
Correctness of result failures. The query runs, returns rows, and the rows are wrong. The dominant cause is join semantics from L2: an silently dropping parents that have no children when you meant, or a inflating a count because someone counted (which counts the NULL phantom row) instead of the child's PK. Runner up: SUM over an all NULL group returning NULL instead of because nobody wrapped it in COALESCE. These never throw an error, they just quietly lie.
Volume triggered performance cliffs. Fine in dev, dead in prod. The archetype is the N+1 from L3, query count scaling linearly with row count until the endpoint times out at production cardinality. Its cousin is the missing index (L5): a sequential scan that's instant on 1,000 rows and catastrophic on 10 million. Both are invisible at demo scale by construction.
Plan regressions. A query that was fast for months suddenly isn't, with no code change. The planner's row count statistics went stale (L5), often after a bulk load or a data distribution shift, and it flipped from an index scan to a sequential scan or a bad join order. Same SQL, different plan, cliff.
Concurrency anomalies. The isolation failures of L6: a non repeatable read or phantom that only manifests when two transactions interleave, so it reproduces one time in a thousand and never on your laptop. These are true heisenbugs, the act of stepping through in a debugger serializes the transactions and makes the bug vanish.
Lock and deadlock failures. L7 territory: a hard deadlock aborting one transaction, or the subtler and more common session silently holding locks and pinning the vacuum horizon, starving everything downstream.
Replication consistency failures. L8's stale read hazard: a user writes to the primary, reads from a lagging replica, and their own write is missing. This looks exactly like a lost write or a caching bug, and it isn't, it's physics.
Bloat and vacuum failures. MVCC's dead tuples (L8) accumulating faster than autovacuum reclaims them, usually because a long running transaction is holding the vacuum horizon back. Symptom: a table's on disk size and scan time creep upward while its live row count is flat.
Migration and slot failures. A schema change that locks a hot table under load (L9), or a logical replication slot no consumer is draining, quietly retaining WAL until the disk fills and the primary halts (L10).

The triage sequence.

The first fifteen minutes have an order, and the order exists because each step either localizes the fault or rules out the cheapest to check causes first.

First, is it wrong, or is it slow? These are completely different investigations and conflating them wastes the most time. Wrong results means you go straight to the query's join and aggregate semantics (L2/L3), the engine is doing exactly what you asked. Slow or hanging means you go to load and locking. Establish which one you have before touching anything else.

Second, did anything change? Deploy, migration, data volume, traffic pattern? A query that was fine yesterday and is dying today is a regression, and regressions have a moment of onset you can bisect to. A query that was never fast is a design problem. These lead to opposite tactics, so you separate them immediately. "No code changed" specifically points at stale statistics or a crossed data volume threshold, not at your application.

Third, one query or the whole system? If a single endpoint is slow, capture the exact SQL it emits (ORM log) and it. If everything is slow, don't chase one query, go to pg stat statements sorted by total time to find the workload's center of mass, and to pg stat activity to check for a stuck session poisoning the pool. The reason this ordering matters: drilling into one query's plan when the real problem is a lock holding session is thirty wasted minutes staring at a blameless query.

Fourth, is it contention? If things are hanging rather than merely slow, pg stat activity for and long active sessions, then pg locks for the wait graph. Contention hides from single query analysis because the query itself is fine, it's waiting, not working.

The through line: cheap, decisive checks first (wrong vs slow, changed vs always), narrowing to expensive ones (plan reading, lock graph tracing) only once you've ruled out the fast answers.

Localizing the fault.

The database gives you unusually clean ways to halve the search space. Use them instead of guessing.
Bisect the query, not just the code. A complex query returning wrong or slow results: strip it to its core FROM + first join and confirm that is right, then add clauses back one at a time. The row count changing unexpectedly the moment you add a particular join tells you exactly which join is dropping or multiplying rows, that's your bug, isolated to one line.
Bisect scale to expose cliffs. Suspect an N+1 or a missing index? Run the endpoint against 100 rows, then 10,000, and watch whether time grows linearly (an index/constant work problem) or super linearly (an N+1, whose query count, check pg stat statements calls delta, grows with cardinality). The shape of the growth curve localizes the class of bug before you read a single plan.
Bisect the plan by reading estimate vs actual. In an tree, walk down to the first node where the estimated row count diverges hard from the actual. Everything above that node inherited the lie; the divergence point is where the planner lost the plot, and it's almost always a stats problem on that specific table.
Bisect time with a regression window. For a "it got slow last Tuesday" regression, the onset timestamp is a bisection axis: what deployed, migrated, or crossed a volume threshold in that window? A slow query log with timestamps (see Setup that pays rent./tools.md) turns "sometime recently" into a specific hour.
Bisect isolation to confirm a concurrency bug. If you suspect an anomaly, re run the exact scenario at a stricter isolation level (REPEATABLE READ instead of READ COMMITTED, per L6). If the bug disappears at the stricter level, you've confirmed it's an isolation anomaly and not a logic error, which also hands you one candidate fix.

The hard bugs.

These are the five that eat afternoons. Each has a way a staff engineer corners it.

The N+1 that only wakes up in production. Invisible in dev because the loop over three test rows fires four fast queries; lethal in prod where the loop fires 50,001. Corner it by making query count observable, not just latency: watch the calls delta in pg stat statements across one request, or read the ORM query log in dev. The tell is a single query shape with an enormous call count and a tiny mean time, a fast query run a pathological number of times. The fix is the L3 JOIN, but you can't fix what you can't see, so you instrument the count first.

The plan regression with no code change. The maddening one, because everyone's first instinct is "but we didn't change anything." You didn't, the data did, and the planner's statistics went stale, so it flipped to a bad plan for the same SQL. Corner it by comparing the current against a known good plan for the same query: look for a node type that changed (index scan becomes seq scan) and an estimate vs actual gap. Run ANALYZE on the suspect table to refresh statistics and re check. If a bulk load or delete just happened, stale stats are the prime suspect before anything else.

The isolation heisenbug. Reproduces one time in a thousand, never under a debugger, because stepping through serializes the transactions and destroys the interleaving that caused it (L6). You cannot corner this by re running and hoping. You corner it by reasoning about the interleaving: identify the two transactions, ask what one reads that the other writes, and map it to a named anomaly, non repeatable read (same row, two values) or phantom (same predicate, different row set). Once you can name the anomaly, the isolation level that forbids it is the fix, and you've turned a probabilistic ghost into a deterministic one.

The lock holding zombie transaction. Everything downstream is blocked or vacuum has stopped reclaiming space, and no single query is obviously at fault. The culprit is a session, code opened a transaction, did one thing, and never committed (often an app that started a transaction then went to make a slow network call, or an errored request that never rolled back). It holds its locks and pins the MVCC snapshot horizon, so both contention and bloat trace back to it. Corner it by querying pg stat activity for ordered by duration, the oldest one is very often your entire incident.

The undrained replication slot filling the disk. The 3am page: disk usage climbing steadily on the primary with no obvious write growth. A logical slot (L10) whose consumer died or wedged retains WAL indefinitely because Postgres refuses to discard segments any slot still needs. Corner it via pg replication slots, an inactive slot with large retained WAL bytes is the smoking gun. The trap is that the consumer process may still look alive while silently failing to advance its slot, so you check the retention bytes, not just whether the consumer is up.

False trails.

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves you from confidently debugging the wrong thing.
"The data disappeared after we deployed" becomes looks like a lost write, is usually replication lag. The user wrote to the primary and immediately read from a lagging replica (L8). It's not lost; the replica just hasn't replayed it. The tell: it reappears on refresh a moment later. Don't go hunting through write logs for a bug that isn't there.
"The count is off by a bit" becomes looks like a data integrity bug, is usually a join/aggregate artifact. A counting instead of the child PK inflates counts by the phantom NULL row (L2); a fan out join multiplies a SUM. The data is fine; the query is over or under counting. Check the join semantics before you suspect corruption.
"It's slow, so it needs an index" becomes often the index already exists and isn't being used. The planner may be ignoring a perfectly good index because its statistics are stale and it mis estimates the row count, or because the index column order doesn't match the query's filter shape (L5). Adding another index does nothing; EXPLAIN reveals it was never a missing index problem.
"Reads are slow, blame the query" becomes the query is fine, a writer is holding a lock. Under MVCC, plain reads don't block on writers (L7), so a blocked read specifically means someone took an explicit lock (, or DDL). The query plan is blameless; the cause is in pg locks, not EXPLAIN.
"Autovacuum is broken, the table keeps bloating" becomes autovacuum is running fine, a long transaction is holding the horizon. Vacuum cannot reclaim tuples still potentially visible to an open transaction (L8). The fix isn't tuning autovacuum harder; it's finding and killing the ancient session pinning the snapshot.
"The migration is hung" becomes it may be blocked behind an unrelated lock, not slow itself. A schema change (L9) can sit waiting to acquire a lock that a long running query or idle transaction holds on the same table. It's not the DDL that's slow; it's queued. Check pg locks before assuming the migration itself is the problem.

When to stop debugging.

The staff level judgment that separates a senior engineer from a thorough one: root causing and mitigating are different activities, and in an active incident mitigation comes first. Users don't care why the disk filled; they care that the site is down. You stabilize, then you investigate.

You stop root causing and stabilize when the symptom is actively harming users and you have a reversible lever:
Roll back first when a deploy or migration is the onset. If the timeline points at a change and the change is reversible, revert it and restore service before you understand the mechanism. Understanding is a luxury you buy back with a stable system. The expand/contract discipline (L9) exists precisely so schema changes stay individually reversible for this reason.
Mitigate the disk fill immediately. An undrained slot filling the disk toward a hard stop is not the moment for a leisurely investigation, the primary going read only or crashing is far worse than the CDC gap. Restart or drop and recreate the consumer to relieve WAL retention now, diagnose the wedge after.
Kill the zombie transaction, then find who opened it. An session strangling the system gets terminated to restore service; the code path that leaked it gets fixed afterward, calmly.
Reach for the primary when lag is the problem. If replication lag is breaking read your writes for users right now, route the affected reads to the primary as a stopgap while you address the lag's cause. It costs some primary load; it buys correctness immediately.

Preserve evidence while you stabilize, because the mitigation often destroys the crime scene. Before you kill a stuck session, capture the pg stat activity and pg locks rows, they vanish the instant the connection closes. Before you drop and recreate a wedged slot, record its retained WAL bytes and last position. Before you ANALYZE a table to fix a bad plan, save the current output, refreshing statistics erases your only proof of what the bad plan was. The discipline is: snapshot the transient state, then pull the lever. A stabilized system with preserved evidence lets you root cause at your own pace; a stabilized system with the evidence wiped leaves you waiting, tense, for the incident to recur so you can finally see it.

See also./tools.md, the instrument panel these techniques operate; every view and setting named here lives there./high level lesson.md, the 10 level course and glossary; the concept ground truth (this guide's overview file; there is no separate concepts.md)./L03 normalization n plus one.md, the N+1 anti pattern and its fix in depth./L07 deadlock mvcc.md, deadlocks, MVCC, and lock holding sessions./L08 replication lag ryw.md, stale reads, vacuum, and bloat./database migrations schema evolution/ index.md, safe, reversible schema change under load./query optimization/ index.md, plan regressions and index tuning at depth./distributed systems/ index.md, replication consistency in the broader distributed context.


Part 16. Tools.

Relational Databases: Tools.
The staff engineer's instrument panel for a production Postgres system, what each tool actually answers, the one power move per tool, and the blind spot it will never show you.

This guide assumes the vocabulary from the 10 level course: EXPLAIN, MVCC, WAL, LSN, isolation levels, vacuum, replication slots. The course teaches you what these things are. This guide is about which instrument you reach for when something is on fire, and, the real staff skill, what you wire up before the fire so you have data to look at when it starts.

The unifying idea: Postgres is unusually introspectable. Almost every internal decision, which plan it chose, which locks are held, how far a replica has replayed, how many dead tuples a table carries, is exposed through a system view or a function you can query with ordinary SQL. Most database debugging is not clever; it is knowing that the answer is already sitting in a view and asking for it.

The toolbox at a glance.

Core tools, deeply.

EXPLAIN and.

What it is. The window into the planner. Plain EXPLAIN prints the plan the planner would run with its cost estimates but executes nothing. actually runs the query and annotates every node with real timing, real row counts, and loop counts. Add BUFFERS and it also reports how many 8 kB pages each node touched, the single most honest measure of work done, because it's immune to cache warmth noise in a way wall clock time isn't.

How a staff engineer actually uses it. The tutorial teaches you to read the top line. The staff move is to read the plan bottom up and inside out, execution starts at the leaf nodes, and to hunt for two specific tells. First, the estimate vs actual row gap: a node that says but means the planner is flying blind and every decision above that node is built on a lie; that's a statistics problem (ANALYZE the table), not a query problem. Second, on an inner node: that node's cost is per loop, so a cheap looking node with is 2.5 seconds of real work, this is exactly how an N+1 hides inside a single query plan as a nested loop join. You always run it as, never the bare form, because buffers is what distinguishes "slow because it read the whole heap" from "slow because it sorted in memory."

Power move. Wrap the statement in a transaction and roll it back. ANALYZE on a mutating statement executes it for real, this is how you get a true plan for a write without leaving the write behind.

Blind spot. It only sees the query you handed it, in isolation, right now. It cannot tell you that this query is fired 50,000 times a second, that it's fast alone but self contends under concurrency, or that it's blameless and your latency comes from a different query entirely. A plan is a portrait of one query; it is not a picture of your workload.

pg stat statements.

What it is. An extension that aggregates every executed query into normalized shapes (literals stripped, so and fold into one row) and tracks per shape total calls, total and mean execution time, rows returned, and cache hit ratios.

How a staff engineer actually uses it. This is where you start when the complaint is "the database is slow" and no one can name the query. You don't sort by mean time, the slowest per call query might run twice a day and cost nothing. You sort by total time (calls no mean), because that surfaces the query eating the most database wall clock across the whole workload, which is almost always something moderately fast run absurdly often. That same view is your N+1 detector from L3: a shape with a very high calls count and a tiny mean exec time is the fingerprint of a loop firing the same query per parent row.

Power move. Snapshot the view, wait through one representative traffic window, snapshot again, and diff the two, or reset the stats at the start of the window. Cumulative since boot numbers blur incidents together; the delta over a known window is what isolates "what changed during the 2pm spike."

Blind spot. It aggregates away the specifics. It tells you a shape is expensive but not why, it holds no plans and no individual parameter values. It's the "which query" tool; the instant it points at one, you hand that query to EXPLAIN for the "why."

pg stat user indexes and pg stat user tables.

What they are. Per object counters. pg stat user indexes records how many times each index has been scanned (idx scan). pg stat user tables records sequential vs. index scans per table, and, critically for L8, n live tup and n dead tup, the live and dead row version counts, plus the last (auto)vacuum and (auto)analyze timestamps.

How a staff engineer actually uses it. Two recurring jobs. For an index audit, an index with after a full traffic cycle is read by nothing, it's pure write amplification and bloat with zero query benefit, and it's a safe drop candidate (confirm across a representative window, not a quiet Sunday). For bloat triage, a table where n dead tup rivals or exceeds n live tup, with an old last autovacuum, explains slowness that no query change will fix: the heap is mostly tombstones the scans still have to wade through. The last vacuum timestamp tells you whether autovacuum is keeping up or falling behind on that specific table.

Power move. Cross reference a high seq scan table in pg stat user tables against your query patterns, a large table taking sequential scans on a hot path is a missing index flare you can see without touching a single query plan.

Blind spot. idx scan counts scans, not usefulness, an index scanned constantly but returning huge row sets may still be a bad index. And these counters reset on crash/restart and can be reset manually, so a zero can mean "unused" or "recently reset." Read the numbers against a known uptime.

pg stat activity and pg locks.

What they are. The real time pair. pg stat activity has one row per connection: its state (active, idle, ), the query it's running or last ran, how long it's been in that state, and what it's waiting on. pg locks has one row per lock held or requested, which you join to pg class for table names and back to pg stat activity for the offending SQL.

How a staff engineer actually uses it. When something hangs, this is the first place you look, and the single most valuable thing you're hunting for is a connection stuck in, a session that ran a statement, never committed or rolled back, and is now holding locks and pinning an old MVCC snapshot indefinitely. That one state is behind a huge share of "why is everything blocked" and "why is vacuum not reclaiming anything" incidents (a long open transaction holds back the vacuum horizon, so dead tuples can't be cleaned even while autovacuum runs). For a genuine deadlock (L7), Postgres has already aborted one side and logged, you don't need these views for that. You need them for the lock waits that don't resolve: pg locks gives you the wait graph, pg stat activity names the blocker.

Power move. Filter pg stat activity for ordered by how long they've been in that state, and you've found your snapshot pinning, lock hoarding culprit in one query before you even look at pg locks.

Blind spot. It's a snapshot of now. A deadlock that fires and resolves in 40ms, or a lock storm that already passed, leaves no trace here, the row is gone the instant the connection moves on. For anything transient you need logging (see Setup), not live views.

The replication and slot views (pg stat replication, pg replication slots, LSN functions).

What they are. The lag instruments from L8 and L10. On the primary, pg stat replication shows each connected replica and its reported replay position; pg current wal lsn gives the primary's current WAL position and pg last wal replay lsn (run on the replica) gives the replica's replay position, subtract to get lag in bytes. pg replication slots shows every slot and, crucially, how much WAL it's forcing the primary to retain.

How a staff engineer actually uses it. Before you ever route reads to a replica, you check typical and peak lag here, that number is the width of your stale read window and it dictates whether you need the read your writes LSN gate from L8. For CDC (L10), pg replication slots is a standing disk safety monitor: an slot that no consumer is draining pins WAL forever and will eventually fill the disk and take the primary down. That's the classic 3am CDC page.

Power move. Alert on slot retention bytes, not just consumer liveness. A consumer process can be "up" and heartbeating while silently failing to advance its slot; the retained WAL number is the ground truth that catches a wedged but alive consumer before the disk does.

Blind spot. Lag is reported from the replica's last checkpoint of progress, a replica that has stopped replying entirely can show deceptively frozen numbers rather than exploding ones. Absence of increasing lag is not the same as healthy; confirm the replica is actually connected.

Choosing under pressure.

"A specific endpoint got slow." Start at the ORM query log or pg stat statements to see what SQL that endpoint emits, you're first ruling out N+1 (many calls) before assuming one slow query. Once you have the offending statement, it. Don't reach for plans first; you might be optimizing a query that runs 200 times when the fix is to make it run once.

"The whole database is slow, no single query named." pg stat statements sorted by total time, over a fresh window. It ranks the entire workload by real cost and hands you the top offender to drill into. This is the "where do I even start" tool.

"A query is hanging / connections are piling up." pg stat activity first, look for and long active sessions. If it's a mutual block, join through pg locks for the wait graph. You're looking for a stuck session, and the answer is almost always a transaction someone forgot to close.

"Users see stale data right after writing." This is replication lag (L8), not a bug in the write. Check pg stat replication / LSN delta to confirm the replica is behind, then decide whether the fix is a read your writes LSN gate or routing that user's next read to the primary.

Setup that pays rent.

The staff move is that the incident is never the time to add instrumentation, by then the evidence has already scrolled past. You wire these up cold, so the data is waiting when you need it:
Install pg stat statements now, in every environment. It's a shared library extension that must be loaded at server start, so retrofitting it during an incident means a restart you can't afford. Loaded ahead of time, it's already been accumulating the workload history you'll want the moment latency spikes.
Set log min duration statement to a sane threshold. This logs the full text (and parameters) of any statement slower than the threshold, a persistent record of individual slow queries, which is exactly what the live views can't give you after the fact. Start conservative so you don't drown the log, then tighten.
Enable auto explain for slow statements. The auto explain contrib module captures the actual execution plan of queries that cross a duration threshold, automatically, in the log. This is the difference between "we saw it was slow" and "here is the exact plan it ran when it was slow", you cannot reproduce a bad plan after the statistics have shifted, so you have to capture it when it happens.
Turn on log lock waits. It logs whenever a session waits longer than deadlock timeout for a lock, giving you a durable trail of contention events that pg locks can only show while they're live. Pair it with logging of deadlocks  so every lock incident leaves a footprint.
Enable track io timing. Without it, reports pages touched but not the time spent on I/O, turning it on lets your plans distinguish CPU bound from I/O bound work, which changes the fix entirely.
Stand up replication lag and slot retention alerts before you route a single read to a replica or attach a single CDC consumer. The disk fill from an undrained slot failure (L10) and the stale read hazard (L8) are both entirely predictable and entirely preventable with a threshold alarm you set up on day zero.

See also./debug.md, the staff level debugging playbook that puts these instruments to work./high level lesson.md, the 10 level course these tools serve; the concept ground truth./L05 index types.md, reading EXPLAIN ANALYZE and choosing index shapes in depth./L07 deadlock mvcc.md, pg locks / pg stat activity in the deadlock context./L08 replication lag ryw.md, LSN comparison, vacuum, and the replication views./postgresql/ index.md, Postgres specific operational depth./query optimization/ index.md, going deeper on planning and index tuning.


Part 17. Dictionary.

Relational Databases, Dictionary.

Plain English definitions for every term a learner encounters across the ten lessons of this
ladder, from typed columns and joins through isolation, locking, replication, migrations, and
change data capture. Grouped alphabetically by heading; see Concepts for how the
terms build on each other and the lessons for them in context.

A.

Aggregate function, A function (COUNT, SUM, AVG, MIN, MAX) that collapses many rows
into one summary value per group. Used after; see also window function for the
version that keeps every row instead of collapsing them. (L02)

ANALYZE, The Postgres command that walks a table and refreshes the query planner's
row count and value distribution statistics. Run it after a bulk load or large backfill, or the
planner keeps costing queries against stale numbers. (L05)

Autovacuum, The background process that runs VACUUM automatically in production, triggered
by how many rows in a table have changed since the last pass. It is the always on version of the
manual step; its aggressiveness is tuned with settings like
autovacuum vacuum scale factor. (L08)

B.

Backfill, The phase of an expand/contract migration where a background job copies data from
the old column into the new one in small batches, so every pre existing row ends up with a valid
value before the old column is dropped. (L09)

Bloat, Disk space wasted by dead tuples that have accumulated faster than VACUUM has
reclaimed them. Bloat also degrades query plans, because a bloated table's live row statistics can
drift stale between ANALYZE runs. (L08)

B tree index, The default Postgres index type: a balanced, sorted tree of the indexed
column's values. It handles equality, range comparisons (, BETWEEN), and on
the indexed column, and covers the large majority of real world indexing needs.
(L05)

BUFFERS, An option to that reports how many 8&nbsp;kB heap pages a query
actually touched. An index only scan that never reaches the heap shows zero buffers here, the
clearest evidence a covering index is working. (L05)

C.

Change data capture (CDC), Tapping a database's write ahead log so a downstream system
(search index, cache, warehouse) can mirror every mutation in near real time, without the
application writing to that system directly. Built on logical replication.
(L10)

COALESCE, A function that returns its first non NULL argument. Used after a
plus to turn a NULL aggregate, like SUM over a customer with no matching orders, into a plain so the summary row is meaningful. (L02)

Composite index, An index on more than one column, in a declared order, (user id,
created at). Postgres can use it for a query filtering on the leading column alone or on both
columns together, but the column order must match how the query actually filters; the reverse
order does not help the same query. (L05)

Correlated subquery, A subquery that references a column from the outer query, so it
re executes once per outer row. Contrasted with a CTE, which computes its result once and is
reused, the correlated form pays the computation cost N times instead of one.
(L04)

Covering index, An index built with so extra columns ride along on the
index's leaf pages. If every column a query needs is present in the index, Postgres never has to
visit the underlying table at all. (L05)

CTE (Common Table Expression), A named, temporary result written with at
the top of a query and referenced like a table in the rest of it. Makes complex queries readable
and lets an intermediate calculation be computed once and reused, and is also the only standard
way to express recursion. (L04)

D.

Dead tuple, A row version that Postgres has marked obsolete, the old version after an
UPDATE, or a row's bytes after a DELETE, but has not yet reclaimed. MVCC never overwrites a
row in place, so every update or delete leaves one of these behind until VACUUM sweeps it up.
(L08)

Deadlock, The state where two transactions each hold a lock the other is waiting for, so
neither can proceed. Postgres detects the resulting wait for cycle and forcibly aborts one side
to break it. (L07)

Deadlock detector, The periodic Postgres process, triggered whenever a backend starts
waiting on a lock, that searches the wait for graph for cycles using a depth first search. When it
finds one it picks a victim transaction to abort, usually the cheapest one to retry, and grants
the lock to the survivor. (L07)

deadlock timeout, The Postgres setting (default 1 second) controlling how long a backend
waits on a lock before the deadlock detector checks for a cycle. Lowering it in development makes
deadlocks surface faster; setting it too low in production makes the detector run constantly.
(L07)

Denormalization, Deliberately duplicating a fact across rows or tables to speed up reads,
typically in analytical workloads where joins are expensive and the underlying data changes
rarely. The distinguishing feature from a normalization mistake is that it is a conscious choice,
not an accident. (L03)

Dense rank, See DENSE RANK.

DENSE RANK, A window ranking function where tied rows share the same rank and the next
distinct value continues with no gap in the numbering, scores rank.
Contrast with RANK, which leaves a gap after a tie. (L04)

Dirty read, Seeing another transaction's uncommitted data. Postgres never permits this at
any isolation level, even its loosest. (L06)

E., The Postgres error code raised when the deadlock detector aborts a
transaction to break a wait for cycle. Seeing this in production logs means two code paths are
acquiring the same rows in opposite order. (L07)

Eventual consistency, The guarantee that a read replica will eventually reflect a write
made on the primary, but not necessarily immediately. It is an acceptable default for most readers;
read your writes is the targeted exception carved out for the person who just wrote.
(L08), Prefixing a query with EXPLAIN shows the planner's chosen access path
without running it; adding ANALYZE actually executes the query and reports real timings and row
counts alongside the estimates, making it the primary tool for diagnosing a slow query.
(L01, L05)

Expand / contract, A three phase pattern for changing a live schema safely: add the new
column alongside the old one (expand), copy data across in batches (backfill), then enforce the
new column and drop the old one only once every app server has cut over (contract). Exists because
a single statement rename breaks any application version still running against the old name.
(L09)

F.

First normal form (1NF), The baseline normalization rule: every column holds one atomic
value, with no comma separated lists or repeating groups packed into a single cell.
(L03)

Foreign key, A column level constraint declaring that a value must exist in a referenced
table's column. It prevents orphaned rows and documents
the relationship directly in the schema, but it does not automatically create an index on that
column. (L02, L03)

G.

GIN index (Generalized Inverted Index), An index that stores, for each element inside a
value (an array item, a JSONB key, a full text lexeme), which rows contain it. Used for ANY
array lookups, JSONB containment, and full text search. (L05)

GiST index (Generalized Search Tree), A framework for indexing user defined data types such
as geometry, ranges, and network addresses. Powers spatial queries and range overlap operators. (L05), Partitions a result set into groups that share the same value(s) in the given
column(s), so an aggregate function can be applied once per group instead of once overall.
Frequently paired with a, in which case COALESCE and the choice between
and both matter. (L02)

H.

Hash index, A flat hash table used purely for equality lookups; it offers no benefit for
range queries or sorting, and B tree already handles equality efficiently, so hash indexes are
rarely the right choice. (L05)

Heap page, The unordered on disk storage unit where Postgres keeps table rows. A query either
reads all of a table's heap pages (a sequential scan) or uses an index to jump straight to the
pages it needs. (L05)

I.

information schema.columns, A standard SQL system view listing every column in every
table, including type and nullability. Useful mid migration to confirm a schema change actually
took effect. (L09), Evaluates the join's ON predicate for every combination of left and right
rows and keeps only the combinations where it is true. Rows with no match on either side are
dropped from the result entirely. (L02)

Index only scan, A query plan node where Postgres answers a query entirely from an index's
leaf pages, without touching the underlying heap at all. Happens when a covering index includes
every column the query needs. (L05)

Isolation level, The setting that controls how much of the rest of the database is allowed to
"leak in" while a transaction runs, how visible other transactions' concurrent commits are.
Postgres supports READ COMMITTED, REPEATABLE READ, and SERIALIZABLE (plus READ UNCOMMITTED, which
behaves like READ COMMITTED). (L06)

L., Extends so that every row from the left table appears in the
result even if nothing on the right matches it; unmatched rows get NULL in every right table
column. Also called. (L02)

Lock ordering, The convention that every part of an application acquires the same set of
locks in the same fixed order, regardless of which code path is doing the acquiring. It prevents
deadlocks by construction, because a wait for cycle requires two transactions to hold locks in
opposite order relative to each other. (L07)

Logical replication, A Postgres feature that decodes the WAL into a table level stream of
row level changes, opted into with a publication and consumed through a replication slot. The
foundation both streaming replication (in its pgoutput form) and CDC pipelines are built on.
(L10)

LSN (Log Sequence Number), Postgres's monotonically increasing pointer into the WAL,
identifying an exact position in the log. Comparing a write's LSN to a replica's replayed LSN is
how read your writes decides whether the replica has caught up. (L08)

M.

MVCC (Multi Version Concurrency Control), Postgres's mechanism for letting readers see a
consistent snapshot without blocking writers: every row version is tagged with visibility
information (xmin/xmax), so a reader filters versions by what had committed at the time its
snapshot was taken instead of taking a lock. Writers still take row level locks, because two
writers touching the same row must serialize even though readers never need to.
(L06, L07)

N.

N+1 problem, The pattern where code runs one query to fetch a set of parent rows, then loops
over them firing one additional query per parent to fetch related rows, total queries scale with
the number of parents instead of staying constant. Invisible with a handful of test rows; causes
timeouts once the table is large. The fix is a single JOIN.
(L03)

Non repeatable read, Re reading the exact same row twice within a transaction and getting a
different value, because another transaction committed an update to it in between. Prevented by
REPEATABLE READ and SERIALIZABLE. (L06), A qualifier on that adds the constraint immediately without
scanning existing rows to check it, deferring that check to a later. Lets a
constraint be added on a large table without taking a long blocking scan up front.
(L09)

Numeric, A Postgres type storing exact decimal values, as opposed to float, which is
binary floating point and cannot represent a value like exactly. Always the right choice for
money and other values where rounding error is unacceptable. (L01)

O.

OVER clause, What turns an aggregate style function into a window function: RANK OVER
(ORDER BY score DESC). Its presence means the function computes a value per row without
collapsing the result set; its absence means a plain aggregate that does collapse rows.
(L04)

P.

Partial index, An index built with a WHERE clause, so only the rows matching that predicate
are indexed. Useful when queries consistently target a small, well known slice of a table, the
resulting index is smaller, stays in cache, and is cheaper to update.
(L05), Scopes a window function to a subset of rows sharing a value, resetting the
window's calculation for each partition, the window function equivalent of.
(L04)

Phantom read, Re running the exact same WHERE predicate twice within a transaction and
getting a different set of rows, because another transaction committed an INSERT or DELETE
matching that predicate in between. Appears under READ COMMITTED; Postgres's REPEATABLE READ
already prevents it, which is stricter than the SQL standard strictly requires.
(L06)

pg current wal lsn, Returns the primary's current WAL position. Captured immediately
after a write so it can later be compared against a replica's replay position.
(L08)

pg last wal replay lsn, Returns how far a replica has replayed the WAL it has received.
Always less than or equal to the primary's current LSN; the gap between them is replication lag.
(L08)

pg locks, A system view listing every lock currently held or being waited on. Joined with
pg class for table names and pg stat activity for the query text, it is the tool for
inspecting live lock contention. (L07)

pg logical slot get changes, The function that drains pending events from a logical
replication slot and advances the slot's confirmed position, so the same events are not returned
twice. In production this role is usually filled by pg recvlogical or a streaming connector like
Debezium instead. (L10)

pg replication slots, A system view listing every replication slot, whether it is active,
and how far behind it has fallen. Watched in production because an inactive slot that nobody
drains prevents Postgres from discarding old WAL, filling disk over time.
(L10)

pg stat activity, A system view showing every active backend connection, its state (idle,
active, idle in transaction), and the query it is running or last ran. The primary tool for
finding a stuck or long running transaction. (L07)

pg stat user tables, A system view exposing live row and dead row counts (n live tup,
n dead tup) per table, along with when it was last vacuumed or analyzed. The way to spot bloat
without a third party tool. (L08)

pgoutput, The binary decoder plugin used by Postgres streaming replication and by most
production CDC tooling (including Debezium) to read logical replication output. Contrast with
test decoding, which emits the same information as human readable text.
(L10)

Predicate, The boolean condition in a WHERE clause, evaluated once per row; the database
keeps only the rows where it is true. (L01)

Primary key, A column (or columns) guaranteed unique within its table. Postgres automatically
builds a B tree index on it, so lookups by primary key are logarithmic rather than a full scan.
(L02)

Publication, A Postgres object created with that declares which tables
(and optionally which columns) a logical replication consumer is allowed to see. Functions as a
subscription list for CDC and logical replication. (L10)

Q.

Query planner, The Postgres component that, for a given query, estimates the cost of every
possible access path (sequential scan, each available index) and chooses the cheapest one. The
whole reason EXPLAIN and indexing matter: SQL is declarative, so the planner, not the
developer, decides how a query actually runs. (L05)

R.

RANK, A window ranking function where tied rows share the same rank, but the next distinct
value skips ahead by the number of ties, scores rank. Contrast with
DENSE RANK, which leaves no gap. (L04), The Postgres default isolation level. Each statement within a transaction
takes a fresh snapshot, so a later statement can see another transaction's commits that happened
after an earlier statement ran, which is exactly why phantom and non repeatable reads appear at
this level. (L06)

Read your writes (RYW), A consistency guarantee scoped to the person who just wrote: after a
write, capture the primary's LSN, and when that same user's next read lands on a replica, wait (or
fall back to the primary) until the replica's replayed LSN has caught up past that write.
(L08), An isolation level where the transaction's snapshot is fixed at its first
read and held for the rest of the transaction, so a later statement sees exactly what the first
one saw. This is what prevents non repeatable and phantom reads.
(L06)

Replication lag, The gap between what the primary has committed and what a replica has
replayed, measured as the difference between pg current wal lsn and
pg last wal replay lsn. Typically under 10 ms under light load, but can grow to seconds under
write pressure. (L08)

Replication slot, A durable, named cursor into the WAL that a logical replication consumer
holds open. Postgres will not discard WAL segments a slot has not confirmed reading past, which is
what lets a consumer go offline briefly without losing events, and what makes an abandoned,
never drained slot dangerous, since it keeps WAL from being discarded indefinitely.
(L10)

Rolling deploy, A deployment where old and new versions of an application are running
simultaneously against the same database while traffic shifts over. The reason a schema migration
cannot be a single statement: both versions must be able to work against the schema at once.
(L09)

ROW NUMBER, A window ranking function that assigns a unique, arbitrary ordinal to every row
with no regard for ties, scores number.
(L04)

Row level lock, A lock Postgres takes on an individual row, held from the moment it is
acquired (via, UPDATE, or DELETE) until the transaction commits or rolls
back. Two transactions locking the same rows in opposite order is what creates a deadlock.
(L07)

Running total, A cumulative sum computed per row with a window function, most commonly SUM OVER (ORDER BY. ROWS UNBOUNDED PRECEDING), which for each row sums every row from the first
through the current one. (L04)

S.

Schema, The declaration of a database's tables and their column types, which every query runs
against. Type choices made in the schema (numeric vs float, timestamptz vs timestamp) are
the earliest design decisions and among the most expensive to undo later.
(L01)

Second normal form (2NF), A normalization rule, relevant only when the primary key is
composite, requiring that every non key column depend on the whole key rather than only part of
it, no partial dependency. (L03), Explicitly takes a row level write lock immediately, without needing to
actually update the row yet. Blocks if another transaction already holds a lock on that row.
(L07)

Sequential scan, A query plan node that reads every row in a table's heap pages in order,
because no index is available (or usable) for the query. The behavior an index exists to avoid.
(L05)

SERIALIZABLE, The strictest standard isolation level, forbidding every anomaly a lower
level would allow, at the cost of more serialization failures and lock contention under
concurrent load. (L06)

Sink, The downstream system a CDC pipeline feeds, a search index, cache, or data warehouse, that applies incoming change events as upserts and deletes to stay in sync with the source table.
(L10)

Snapshot, The consistent, point in time view of the database that MVCC gives a reading
transaction, letting it see committed data as of a fixed moment without blocking concurrent
writers. Whether a fresh snapshot is taken per statement or held for the whole transaction is what
distinguishes READ COMMITTED from REPEATABLE READ. (L06)

Stale read, Reading a replica and getting an older view of the data than the primary
currently holds, because replication lag hasn't caught up yet, the everyday symptom of
replication lag, most jarring when it's your own just written data that's missing.
(L08)

Streaming replication, The mechanism by which a replica connects to a primary, receives WAL
segments over a continuous connection, and replays them in order to stay in sync. The source of
the gap measured as replication lag. (L08)

T.

test decoding, A built in Postgres logical decoding plugin that emits change events as
human readable text lines, useful for learning and debugging. Contrast with pgoutput, the binary
protocol used in production. (L10)

Third normal form (3NF), A normalization rule requiring that non key columns depend on the
primary key and not on each other, no transitive dependency. Violated when, for example, a
flattened table stores an author's bio keyed off their email rather than off the row's own primary
key. (L03)

timestamptz, Postgres's "timestamp with time zone" type: internally it stores a UTC instant
and converts to the session's timezone on display. Plain timestamp drops the offset entirely,
which silently corrupts data when a server or a user changes timezone.
(L01)

Transaction, A group of statements that commit or roll back together as a single unit. The
isolation level governs how much of the rest of the database's concurrent activity is allowed to
be visible to a transaction while it is in flight. (L06)

Transitive dependency, A non key column that depends on another non key column rather than
directly on the primary key, the specific flaw third normal form eliminates.
(L03)

U.

Upsert, An operation that inserts a row if it does not yet exist and updates it if it does.
The standard way a CDC sink applies incoming change events, since it does not need to know in
advance whether a given row already exists downstream. (L10)

uuid, A 128 bit random identifier type, used as an alternative to a sequential integer
primary key. It avoids leaking a record count to the outside world and lets rows be created in
multiple places without central coordination. (L01)

V., Reclaims the space occupied by dead tuples and, in the same pass, refreshes
the planner statistics that ANALYZE alone would update. Does not return space to the operating
system, only does that, at the cost of an exclusive lock. In production this role
is normally filled automatically by autovacuum. (L08), The follow up step to adding a constraint as: it scans the
table to confirm every existing row satisfies the constraint, without blocking concurrent writes
the way an upfront validating scan would. (L09)

W.

WAL (Write Ahead Log), The log Postgres writes every committed change to before it lands on a
heap page, guaranteeing crash safety by letting the log be replayed on restart. It exists on every
Postgres installation regardless of replication, and is what both streaming replication and
logical replication / CDC are built on top of. (L08,
L10)

Wait for graph, The graph of which transactions are waiting on locks held by which other
transactions. A deadlock is a cycle in this graph; the deadlock detector's job is to find one.
(L07)

Window function, A function that computes a value per row by looking at a defined set of
other rows (its "window," set by ) without collapsing the result set the way a
aggregate does. ROW NUMBER, RANK, DENSE RANK, and running total
are all window functions. (L04), The recursive form of a CTE: an anchor query provides starting rows, then a
recursive step repeatedly joins back to the accumulated result until no new rows appear, and
everything is unioned together. The only standard SQL construct that can traverse a tree or graph
of arbitrary depth. (L04)

X.

xmax, The per row version field recording which transaction deleted or updated a row (thus
ending that version's visibility). Paired with xmin to let MVCC determine, without any lock,
whether a given row version is visible to a particular reader's snapshot.
(L07)

xmin, The per row version field recording which transaction created that row version. A
reader filters row versions by whether their xmin committed before its own snapshot was taken,
which is how MVCC gives readers a consistent view without ever taking a lock.
(L07)
