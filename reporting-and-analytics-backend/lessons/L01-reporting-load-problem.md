# Why reports threaten your app
> A reporting query and a transactional query are both just "SQL," but they consume your database in opposite ways — and when they collide, checkout loses.

**Tier:** 1/10 - Why reports threaten your app | **Lesson handle:** `reporting-load-problem`

## Intuition

Picture your production database as a single kitchen with one stove, a handful of burners, and a line of tickets coming in. Most of the tickets are simple: "one burger, well done" — grab a patty, flip it, plate it, done in ninety seconds. That's a transactional query: look up one order, update one row, commit, move on. The kitchen is built for a fast stream of these.

Now someone from corporate walks in and hands the chef a ticket that says "tell me the total weight of every burger this kitchen has ever cooked, broken down by day, for the last two years." To answer that, the chef has to go through every ticket stub ever filed, add them up, and produce one number. That's a reporting query — an aggregation over a huge slice of history to produce a small answer.

Both tickets go through the same kitchen. The corporate ticket doesn't ask for an unusual ingredient or a new burner — it asks for sustained, heavy use of the exact same equipment the burger line depends on. While the chef is buried in two years of stubs, the burger line backs up. That is the entire lesson: two very different workloads sharing one physical resource, and the big one starving the small one just by being big.

This is why "the CEO dashboard took down checkout" is such a common, almost folkloric outage story. Nobody wrote buggy code. The dashboard query was even *correct*. It just did what aggregation queries do — touch a lot of data — on the one system that also has to do what checkout does: respond in milliseconds, every time, no exceptions.

## What's actually happening

Let's get specific about what "sharing a kitchen" means in a real relational database, because each shared resource fails in a different way.

**CPU.** Your database has a finite number of cores. A point lookup (`SELECT * FROM orders WHERE id = ?`) uses an index, touches a handful of pages, and returns in microseconds of CPU time. A reporting query that scans or aggregates millions of rows — grouping, sorting, computing sums — can pin a core (or several, if the engine parallelizes the scan) for seconds or minutes. During that time, every transactional query queued behind it on that core waits longer than it should. The database doesn't know or care that checkout is "more important" — it schedules work, not priorities, unless you've explicitly configured resource governance (and most OLTP databases don't do this well by default).

**I/O.** Transactional workloads are tuned around the assumption that most reads hit rows already warm in the buffer pool/cache — recent orders, active sessions, the stuff people actually look at right now. A reporting query that scans a whole table (or a large date range of it) will pull cold pages off disk, and in doing so it evicts the *warm* pages that transactional queries depend on. This is the quiet killer: the report doesn't just compete for I/O bandwidth in the moment, it degrades cache hit rates for everyone *after* it too, because it just flushed your working set out of memory.

**Locks.** This is the one that turns "slow" into "down." Depending on isolation level and engine, a large aggregating query can take shared locks across a wide swath of rows (or, worse, escalate to page/table-level locks) for the duration of the scan. If your write path needs a conflicting lock on any of that data — even something as mundane as updating an order status — it blocks until the report is done. Now a slow SELECT has turned into blocked, timing-out WRITEs. Modern MVCC engines (Postgres, MySQL/InnoDB) reduce this by letting readers not block writers in the common case, but long-running transactions still hold back cleanup (vacuum/purge), extend row-version chains, and can still collide with writers under stricter isolation levels or explicit locking reads.

**The connection pool.** This one is the most mechanical and the easiest to reproduce. Your app almost certainly caps how many concurrent connections it opens to the database — say, 50. A dashboard endpoint that runs three heavy queries per page load, viewed by ten people, can occupy a meaningful fraction of that pool for the multiple seconds each query takes. Every one of those held connections is a connection checkout can't get. Checkout doesn't fail because its query is slow — checkout fails because it can't get a connection *at all*, and times out waiting in the pool's queue. This is the failure mode most likely to look like a total outage rather than "the site feels sluggish," because it's binary: you either get a connection or you don't.

The common thread: none of these resources know the *business importance* of a query. The database schedules CPU, I/O, locks, and connections based on what arrives and what's requested, not on whether the requester is a customer buying something or an executive checking a number. Isolation between these workloads has to be built — it does not happen automatically.

```mermaid
flowchart TD
    A[Incoming query] --> B{Point lookup or big scan?}
    B -->|Point lookup, checkout| C[Uses index, few pages,\nmicroseconds of CPU]
    B -->|Aggregating scan, dashboard| D[Full/partial table scan,\nseconds of CPU]
    C --> E[Shared resources:\nCPU cores, buffer cache,\nrow locks, connection pool]
    D --> E
    E --> F{Resources still available\nfor checkout's query?}
    F -->|Yes| G[Checkout responds fast]
    F -->|No: cache evicted,\nlocks held, pool exhausted| H[Checkout times out or blocks]
```
**Both queries are scheduled on the same finite resources — the database has no concept of "this one matters more."**

> **Common misconception:** "The dashboard query is just slow, so at worst the dashboard is slow." In practice the dashboard's slowness is rarely contained to the dashboard — it borrows CPU, evicts cache, holds locks, and occupies pool connections that the *transactional* path also needs. A slow report degrades everything sharing its database, not just itself.

## The workflow (copy this)

You don't need to have shipped an incident to reason about this risk. Use this checklist any time someone (a PM, a founder, your own curiosity) wants to add a reporting or analytics query against your production OLTP database.

1. **Classify the query.** Is it a point lookup / narrow range scan touching a small, index-covered set of rows (transactional-shaped), or does it aggregate, group, sort, or join across a large fraction of a table's history (reporting-shaped)? If you're unsure, run `EXPLAIN` and look at estimated rows scanned versus rows returned — a query that scans 2 million rows to return 12 is reporting-shaped no matter what it's called in code.

2. **Estimate the blast radius.** How many rows/pages does it touch? Multiply by expected concurrent viewers (a dashboard loaded by 5 executives simultaneously is 5x the load of one).

3. **Ask where it runs today.** If the answer is "same primary database as checkout," that's the red flag this whole lesson is about. It doesn't mean it's wrong yet — a query that scans a 500-row table is reporting-*shaped* but harmless. It means you now owe yourself the next steps.

4. **Check for contended resources specifically.** Does it hold locks that a hot write path also needs? Does it run inside a long transaction? Does it get invoked synchronously in the request path of a page real users are waiting on?

5. **Decide on isolation before you decide on speed.** The instinct is to reach for an index or a cache to make the query *fast*. Resist that first — first ask whether it should run *somewhere else* (a replica, a rollup table, a warehouse). Isolation protects checkout even if the report stays slow; speed alone does not protect checkout if it still runs hot against the primary.

6. **If it must run against the primary for now, bound it.** Set a statement timeout, run it against a read-only transaction/isolation level that won't block writers, schedule it for low-traffic windows, and monitor connection pool saturation before and after you ship it.

Step 5 is the one people skip, and it's the one this whole guide's later lessons (replicas, rollups, caching, pipelines) exist to answer properly — this lesson's job is just to make you *ask* the question.

## Produce the artifact

Take one reporting or analytics query that exists in your codebase right now — a dashboard, an admin "stats" page, a nightly summary email, anything that aggregates data for human consumption rather than serving a single transaction. If you don't have one yet, imagine the first one you'll be asked to build (revenue by day, signups by week, whatever's realistic for your app).

Write up a one-page **Load Risk Note** with these five fields:

- **Query shape:** point lookup, narrow range, or wide aggregation? (Back this with an `EXPLAIN` if the query exists.)
- **Rows touched vs. rows returned:** the ratio is the tell — a query that touches 10,000x more rows than it returns is a scan, dressed as a `SELECT`.
- **Where it runs today:** primary DB in the request path? Primary DB on a cron? Somewhere else already?
- **Shared resource it stresses most:** CPU, I/O/cache, locks, or connection pool — pick the one you think would show symptoms first, and say why.
- **One sentence naming the isolation gap:** e.g., "This runs on the same primary and same connection pool as checkout, with no timeout, so a slow report can exhaust the pool checkout depends on."

This note is the seed for everything later in the guide — every subsequent lesson (replicas, denormalization, rollups, caching, pipelines, warehouses) is a candidate fix for the gap you just named. Keep it; you'll extend it, not throw it away.

## Pitfalls

- **Assuming "it's just a SELECT" means it's safe.** Read-only doesn't mean cheap, and it doesn't mean lock-free. A big read can still block writers depending on isolation level, and it will still compete for CPU, cache, and connections regardless of whether it ever writes a byte.

- **Testing the query against a small or empty local database.** A query that returns in 40ms against 10,000 seed rows can take tens of seconds against 50 million production rows. Load-shape problems are invisible until you test at production scale (or reason from `EXPLAIN` and row-count estimates instead of trusting a fast local run).

- **Putting the heavy query in the same request path as a user-facing action.** Even if the report itself is harmless in isolation, calling it synchronously inside an endpoint that also touches checkout-adjacent tables couples their fates unnecessarily — a slow report now makes an unrelated page slow too.

- **Forgetting the connection pool is a hard ceiling.** CPU and I/O contention degrade performance gracefully (things get slower). A connection pool is closer to a wall — once it's full, new requests don't get slower, they get rejected or time out. Under-provisioned pools turn a "sluggish dashboard" into a full outage.

- **Believing a single bad query is the whole problem, and stopping at "just add an index."** An index can make a specific report faster, but it doesn't address the structural issue: an ad hoc reporting workload and a transactional workload sharing one primary database will keep producing new versions of this problem as more reports get added. This lesson is about recognizing the shape of the risk, not patching one instance of it.

## Terms used

- **OLTP (Online Transaction Processing):** the workload style of your primary application database — many small, fast reads and writes, each touching few rows, optimized for correctness and low latency per operation.
- **OLAP (Online Analytical Processing):** the workload style of reporting/analytics — few, large queries that scan and aggregate across many rows to produce summarized answers. (Covered in depth next lesson.)
- **Aggregating scan:** a query that reads a large number of rows to compute a summary (`SUM`, `COUNT`, `AVG`, `GROUP BY`) rather than to retrieve individual records.
- **Point lookup:** a query that retrieves one row or a small, index-bounded set of rows by a specific key.
- **Buffer pool / cache:** the in-memory area a database uses to keep frequently accessed pages available without hitting disk; eviction happens when new pages need room and old ones haven't been used recently.
- **Lock contention:** when one query holds a lock on data that another query needs, forcing the second to wait.
- **Connection pool:** a capped set of reusable database connections that an application maintains, so it doesn't open a new (expensive) connection per request; exhaustion means new requests queue or fail.
- **Statement timeout:** a database or driver setting that forcibly cancels a query after it runs longer than a configured duration, used to bound worst-case damage from an unexpectedly heavy query.

## Going deeper

- Run `EXPLAIN (ANALYZE, BUFFERS)` (Postgres) or `EXPLAIN ANALYZE` (MySQL) on your heaviest existing report query and read the actual rows-scanned number, not just the plan shape — it's usually more alarming than expected.
- Look up your database's connection pool metrics (both app-side, e.g. a pool library, and DB-side, e.g. `pg_stat_activity` in Postgres) and check current utilization under normal load — you want headroom, not a pool running near its cap already.
- Read up on your specific engine's isolation levels and what a long-running read transaction does to write-path performance (e.g., Postgres's MVCC and how long transactions delay `VACUUM`; MySQL/InnoDB's undo log growth under long reads) — the mechanism differs by engine, but the shape of the risk doesn't.
- Preview forward: the next lesson (OLTP vs OLAP) formalizes *why* these two workloads want opposite physical layouts, which is the reason isolating them (rather than just tuning them) becomes the answer.

## Check yourself

<details>
<summary>Q1: A teammate says "the dashboard query is read-only, so it can't cause an outage." What's wrong with that reasoning?</summary>

<p></p>Read-only doesn't mean resource-free. It still competes for CPU, evicts cache used by transactional queries, can hold locks that block writers depending on isolation level and query structure, and — most dangerously — occupies connection pool slots that transactional requests need. A read-only query exhausting the connection pool produces a full outage on writes, not just slow reads.
</details>

<details>
<summary>Q2: Why is connection pool exhaustion described as a "wall" rather than a gradual slowdown, unlike CPU or I/O contention?</summary>

<p></p>CPU and I/O contention degrade performance continuously — queries just get slower as contention increases. A connection pool has a hard numeric cap; once every connection is checked out, the next request doesn't get a slow connection, it gets no connection and either queues until timeout or fails outright. That's a binary, all-or-nothing failure rather than a gradual one.
</details>

<details>
<summary>Q3: You test a new reporting query locally against a 5,000-row seed database and it runs in 20ms. Why might this tell you nothing about production risk?</summary>

<p></p>Load-shape problems scale with data volume, and 5,000 rows is far below the scale where a wide aggregating scan becomes expensive. The same query against 50 million production rows can take orders of magnitude longer, because the cost of a scan grows with rows touched, not with query complexity. You need to either test at realistic scale or reason from `EXPLAIN`'s row estimates, not trust a fast local run.
</details>

<details>
<summary>Q4: Name the four shared resources described in this lesson and, for each, one word describing how a heavy reporting query damages it.</summary>

<p></p>CPU — occupies/pins it for the scan's duration. I/O/cache — evicts warm pages that transactional queries relied on. Locks — holds them across a wide row range, blocking conflicting writes. Connection pool — occupies slots for the query's full duration, leaving fewer available for other requests.
</details>

<details>
<summary>Q5: Your Load Risk Note says a query "touches 2 million rows to return 15." What does that ratio tell you, and what should you do before optimizing the query's speed?</summary>

<p></p>That ratio (roughly 130,000:1) marks the query as reporting-shaped — an aggregating scan, not a transactional lookup — regardless of how it's labeled in code. Before reaching for speed (indexes, caching), the lesson's workflow says to first ask whether it should run somewhere else entirely (a replica, a rollup, off the primary) — isolation protects checkout even before the query itself gets any faster.
</details>

## TL;DR

- A reporting query (big aggregating scan) and a transactional query (point lookup, short write) are both "just SQL," but they use your database in opposite ways.
- They share four physical resources on one primary database: CPU, I/O/cache, locks, and the connection pool — none of which know which query is "more important."
- CPU and I/O contention degrade performance gradually; connection pool exhaustion fails abruptly and can produce a full outage on the transactional path.
- A reporting query doesn't need to be buggy or unusually slow to cause damage — it just needs to be big, and to run on the same infrastructure checkout depends on.
- Classify a query by rows-touched vs. rows-returned, not by its label — a "SELECT" that scans millions of rows to return a dozen is reporting-shaped.
- Before optimizing a report's *speed*, ask whether it should run somewhere else entirely — isolation is the first move, not the last resort.
- This lesson's artifact (a Load Risk Note naming the isolation gap) is the seed every later fix in this guide — replicas, rollups, caching, pipelines, warehouses — will address directly.
