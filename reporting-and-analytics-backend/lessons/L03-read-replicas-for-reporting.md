# Read replicas for reporting
> Move the heavy scan off the primary and onto a copy of the data — you buy load isolation, not speed.

**Tier:** 3/10 - Read replicas for reporting | **Lesson handle:** `read-replicas-for-reporting`

## Intuition

Lesson 1 established the fight: a reporting query and a transactional query compete for the same CPU, I/O, locks, and connection pool on one database. The cheapest fix anyone reaches for isn't a new architecture — it's a second copy of the database.

Think of it like a library with one photocopier. Every checkout clerk and every researcher doing a deep-dive lit review shares that one machine. The obvious move isn't to make the machine faster — it's to buy a second photocopier and send researchers to it. The clerks keep working uninterrupted. The researchers still take just as long to do their deep dive; they're just not blocking the checkout line anymore.

That's a read replica. It's a live, continuously-updated copy of your primary database that only serves reads. Point your reporting traffic at it, and the CEO's dashboard query can no longer starve checkout of connections, locks, or I/O bandwidth — because it's not touching the same machine anymore.

What a replica does *not* do is make the query itself cheaper. If the dashboard query was a slow full-table aggregation on the primary, it's an equally slow full-table aggregation on the replica. You've relocated the fire, not put it out.

## What's actually happening

A read replica is produced by streaming replication: the primary ships its write-ahead log (or an equivalent change stream) to one or more replica servers, which continuously replay those changes to keep their own copy of the data current. This is standard, built-in functionality in Postgres (streaming replication / logical replication), MySQL (binlog replication), and every major managed database service (RDS read replicas, Cloud SQL read replicas, Aurora replicas, etc.) — you are almost never building this replication mechanism yourself, you are turning it on and configuring where reads go.

The replica is not a snapshot taken once — it's continuously catching up. That continuous catch-up is the whole story of this lesson, because it introduces the one cost this pattern can't get out of: **replication lag**. The replica is always at least slightly behind the primary. Under normal load, that might be tens of milliseconds. Under load — and a big reporting scan competing for I/O *on the replica itself* is exactly the kind of load that widens this gap — it can grow to seconds, minutes, or, in a bad outage, much worse.

So the trade you're making is explicit:

| | Primary only | Primary + read replica for reporting |
|---|---|---|
| Reporting query cost | Same slow scan | Same slow scan |
| Contention with checkout | Reporting queries steal CPU/IO/locks/connections from OLTP | Isolated — reporting runs on separate hardware |
| Data freshness | Always current (reads own writes) | Lagged by replication delay — seconds to minutes typical, more under stress |
| Operational cost | None extra | Extra database instance to run, monitor, and pay for |
| Failure mode | OLTP queries queue behind reporting queries | Replica falls further behind, or replica saturates and reporting queries queue on *it* instead |

Two things people get wrong here, both worth naming up front.

First: a read replica is a **load-isolation** tool, not a **query-performance** tool. If your dashboard query takes 45 seconds on the primary because it's scanning and aggregating millions of rows, it will take roughly 45 seconds on the replica too — same query plan, same amount of data, same lack of the right index. You've stopped it from slowing down checkout, but the marketing team is still staring at a spinner for 45 seconds. Fixing *that* is lessons 4 and 5 (denormalization, rollups) — those change the shape or amount of work the query does. A replica changes *where* the work happens.

Second: replicas don't eliminate contention, they relocate and reshape it. If reporting traffic is heavy enough, it will saturate the replica's own CPU and I/O — and now you have a new problem: the replica falls behind on applying the replication stream, because it's too busy running reporting scans to keep up with incoming writes. Lag balloons. Now your "real-time-ish" dashboard is stale by minutes, and if anything depends on that replica being reasonably fresh (some reporting job, some cache warm, some alert), it starts breaking too.

```mermaid
sequenceDiagram
    participant App as Checkout app
    participant Primary as Primary DB
    participant Replica as Read replica
    participant Dash as CEO dashboard

    App->>Primary: INSERT order (write)
    Primary-->>App: commit ack
    Primary->>Replica: stream WAL / binlog (async)
    Note over Replica: applies changes,<br/>always slightly behind
    Dash->>Replica: SELECT SUM(...) huge scan
    Replica-->>Dash: result (correct, but stale by lag window)
    Note over App,Primary: checkout traffic never<br/>touches the replica or vice versa
```
**Takeaway: writes go to the primary and stream asynchronously to the replica; reporting reads the replica and gets isolation from OLTP load in exchange for staleness equal to the current lag.**

> **Common misconception:** "We added a read replica, so our dashboard queries are fast now." No — they're *isolated*, not fast. A bad query plan doing a sequential scan over 40 million rows is just as bad on a replica as on the primary. Read replicas fix the *blast radius* of a slow query, not its *duration*. If the dashboard was slow before, it's still slow — it's just slow somewhere that doesn't take checkout down with it.

There's a second, subtler misconception worth flagging: "the replica is a live mirror, so it's basically real-time." Under light load, replication lag is often small enough that this feels true and people start writing code that assumes read-after-write consistency against the replica — a user updates their profile, immediately re-reads it from the replica-backed reporting view, and sees stale data. Any workflow that writes then immediately needs to read that exact write should stay on the primary. Replicas are for reporting and analytics reads that can tolerate being a little behind, not for read-your-own-writes flows.

## The workflow (copy this)

This is the practical sequence for actually standing this up and using it correctly, not just conceptually understanding it.

1. **Confirm the primary is actually the bottleneck, and confirm the query itself isn't the bottleneck.** Check CPU, I/O wait, active connections, and lock waits on the primary during the times reporting queries run. If the query is slow *and* the primary is under contention from it, a replica helps. If the query is slow but the primary is idle, a replica gives you nothing — the query is the problem, go straight to indexing, denormalization (lesson 4), or rollups (lesson 5).

2. **Provision the replica.** In a managed database (RDS, Cloud SQL, Aurora, Supabase, etc.) this is usually a checkbox or a single CLI/console action — "create read replica." Self-hosted, it means configuring streaming replication (Postgres: `primary_conninfo`, replication slots, `hot_standby = on`; MySQL: binlog replication with a replica user). Either way, size the replica for the reporting workload, not a scaled-down copy of the primary — reporting scans can be I/O- and memory-hungry in ways OLTP traffic isn't.

3. **Route reporting traffic to the replica's connection string, and only reporting traffic.** This is usually done at the application layer (a second connection pool / datasource pointed at the replica host) or via a proxy (PgBouncer, ProxySQL, or your cloud provider's reader endpoint) that splits reads by tag or by query origin. Do not route it by "is this a SELECT" — plenty of SELECTs (checking inventory before a purchase) need current data and belong on the primary.

4. **Instrument replication lag and alert on it.** Every managed database exposes a lag metric (e.g., Postgres: query `pg_last_wal_replay_lsn()` vs primary's `pg_current_wal_lsn()`, or simpler, the built-in replica lag metric in your cloud console). Put this on a dashboard and set an alert threshold — say, page or notify if lag exceeds a number your reporting consumers have agreed is acceptable.

5. **Decide and document a staleness tolerance with whoever consumes the reports.** "This dashboard can be up to 5 minutes behind" is a real, useful SLA. Put a literal timestamp or "as of" label in the UI if the audience cares (finance and exec dashboards often do). This turns a vague anxiety ("is this data even right?") into a stated, defensible contract.

6. **Load-test the replica with realistic reporting queries before trusting it in production**, especially the worst-case query (the one someone will eventually run — an unbounded date range, a `SELECT *` with a join fan-out). Confirm that even under that load, replication lag stays within your documented tolerance. If it doesn't, you need either a dedicated replica per workload class, query limits, or to jump ahead to rollups/caching sooner than you'd like.

## Produce the artifact

Write a one-page **Read Replica Runbook** for your reporting setup. It should contain:

- **Topology diagram** (a version of the sequence diagram above, annotated with your actual host names/endpoints).
- **Routing rule**: which query types/services connect to the replica vs the primary, stated as a rule someone new to the team could apply without asking you ("any query issued from the `reporting` service or tagged `readonly=true` in the ORM goes to the reader endpoint; everything else goes to the primary").
- **Lag SLA**: the number you've committed to (e.g., "reporting data is guaranteed fresh within 2 minutes under normal load; dashboards display a lag indicator if this is exceeded").
- **Alert threshold and owner**: what lag value pages someone, and who.
- **Known failure mode**: what happens and what the on-call should do if the replica falls badly behind (e.g., "if lag exceeds 15 minutes, the reporting service falls back to a cached last-good result and displays a staleness banner — see lesson 7").

This artifact matters because "we have a read replica" is not itself a policy — without a documented routing rule and lag SLA, engineers will inconsistently decide per-query where to point traffic, and someone will eventually run a report against the primary "just this once."

## Pitfalls

- **Treating the replica as a performance fix.** As covered above — it isolates load, it does not speed up a bad query plan. Don't stand one up and declare victory if the dashboard is still slow; it's just slow somewhere safer now.
- **Read-your-own-writes bugs.** Code paths that write then immediately read the same data should stay on the primary. This bites hardest in places you don't expect — a background job that writes a status row then reads it back to confirm, hitting the replica and seeing the pre-write state.
- **Letting reporting saturate the replica and starve replication itself.** A replica applying incoming writes is itself doing work; if reporting queries max out its CPU/I/O, lag grows precisely when you need the replica most (heavy reporting periods, like month-end). Watch lag *during* heavy reporting windows, not just at rest.
- **No lag monitoring at all.** Teams often wire up the replica, route traffic, and never instrument lag — so the first time anyone learns lag has grown to 40 minutes is when a customer or exec complains the numbers look wrong.
- **One replica serving every non-primary need.** If the same replica serves reporting, ad-hoc analyst queries, a search index rebuild, and a nightly batch job, they all contend with each other on the replica the same way OLTP and reporting used to contend on the primary — you've just moved the fight one hop over. Heavy, unpredictable workloads may warrant their own dedicated replica.
- **Assuming replicas scale write throughput.** They don't — every replica still has to apply every write. Adding replicas adds read capacity and isolation, never write capacity. If your bottleneck is write volume, this lesson's pattern doesn't touch it.
- **Skipping the staleness conversation with stakeholders.** If finance thinks the revenue dashboard is real-time and it's actually running against a replica that occasionally lags 10 minutes during batch imports, that gap surfaces as a trust problem ("the numbers don't match!") rather than an engineering problem — and it's much more expensive to fix trust after the fact than to have stated the SLA up front.

## Terms used

- **Read replica** — a database instance that continuously receives and applies a copy of the primary's write stream, and serves read-only queries.
- **Streaming replication** — the mechanism by which a primary ships its write-ahead log (Postgres) or binary log (MySQL) to replicas in near-real-time, replica-side, applied continuously.
- **Replication lag** — the time delta between a write committing on the primary and that same write becoming visible on a replica.
- **Load isolation** — separating workloads onto different hardware/instances so contention in one does not degrade the other, even though each workload's own cost is unchanged.
- **Read-your-own-writes consistency** — the guarantee that a client reading immediately after its own write sees that write; broken by default when reads are routed to a lagging replica.
- **Reader endpoint** — the connection string/DNS name a cloud provider exposes that routes to one or more read replicas (sometimes load-balanced across several), as distinct from the primary/writer endpoint.
- **Write-ahead log (WAL) / binlog** — the durable, ordered log of changes a database writes before applying them, which replication streams to replicas.

## Going deeper

- Read your database's own replication documentation for the exact lag metrics and configuration knobs available (Postgres streaming replication docs, MySQL replication docs, or your managed provider's read-replica page) — the mechanism above is the general shape, but exact settings and defaults differ by engine and provider, and change over versions.
- Look into **logical replication** as a variant: instead of replicating the whole physical database, it replicates a subset of tables/changes, which is sometimes used to build a purpose-shaped reporting copy rather than a full mirror.
- When you outgrow "one replica, one lag number," look at read-replica fleets with query routing by workload class (analytics replica vs. hot-standby-for-failover replica vs. search-indexing replica) — different consumers, different tolerance for lag and load, different instances.
- This lesson's replica still runs the same slow query on the same row-oriented, normalized schema. Lessons 4 (denormalization) and 5 (rollups/materialized views) are the next moves that actually shrink the work the query does — apply them *on top of* a replica, not instead of one, once isolation alone stops being enough.
- For the eventual graduation point where replicas-plus-rollups run out of road entirely, see the data-engineering-warehousing guide and lesson 9 of this ladder ("When to adopt a warehouse").

## Check yourself

<details>
<summary>1. A teammate says "let's add a read replica, that'll make the dashboard load faster." What's wrong with that framing, and what will actually change?</summary>

It conflates load isolation with query speed. Adding a replica will not make the dashboard's own query run faster — the same scan, same query plan, same amount of data will take roughly the same amount of time on the replica as it did on the primary. What changes is that the scan no longer competes with checkout traffic for the primary's CPU, I/O, locks, and connection pool. If the dashboard needs to actually load faster, that requires shrinking the work the query does (indexing, denormalization, rollups), not moving where it runs.

</details>

<details>
<summary>2. Under what condition does adding a read replica make replication lag *worse*, and why?</summary>

When the reporting workload routed to the replica is heavy enough to saturate the replica's own CPU/I/O. The replica has to spend cycles applying the incoming replication stream *and* serving reporting scans; if reporting queries dominate, the replica falls behind on applying writes, and lag grows — often worst exactly when reporting load is highest (e.g., month-end), which is the worst time for it to happen.

</details>

<details>
<summary>3. Why is it wrong to route every SELECT query to the replica by default?</summary>

Some reads need current data — e.g., checking inventory immediately before completing a purchase, or any read-your-own-writes flow where code writes then immediately reads the same row. Routing those to a lagging replica can return stale data and cause correctness bugs. Routing decisions should be based on whether the read can tolerate staleness, not on whether it's syntactically a SELECT.

</details>

<details>
<summary>4. What's the minimum operational addition a team must make when it stands up a reporting replica, beyond provisioning the instance and pointing traffic at it?</summary>

Lag monitoring and an agreed staleness tolerance (SLA) with the people consuming the reports. Without measuring lag, nobody knows when the replica has silently fallen far behind; without a stated tolerance, "the numbers look wrong" becomes a trust incident instead of an expected, documented behavior.

</details>

<details>
<summary>5. A dashboard runs against a replica and is still taking 45 seconds to load, same as it did against the primary before. Isolation is confirmed working — checkout is no longer affected. What's the next lesson in this ladder to reach for, and why not just add more replicas?</summary>

Denormalization (lesson 4) or rollup tables/materialized views (lesson 5) — because the 45 seconds is a property of the query's shape and the amount of raw data it scans, not of which machine it runs on. Adding more replicas would only add more read capacity/isolation for concurrent reporting traffic; it does nothing to reduce how long any single scan takes.

</details>

## TL;DR

- A read replica is a continuously-updated, read-only copy of the primary database, kept current via streaming replication (WAL/binlog).
- It buys **load isolation**: reporting scans no longer contend with OLTP for CPU, I/O, locks, and connections on the primary.
- It does **not** buy query speed — the same query takes roughly the same time on the replica as on the primary.
- The cost is **replication lag**: the replica is always somewhat behind, and heavy reporting load on the replica can widen that lag further.
- Route only staleness-tolerant reads to the replica; keep read-your-own-writes flows and anything needing current data on the primary.
- Instrument lag, alert on it, and put a documented staleness SLA in front of stakeholders — "we have a replica" is not itself a policy.
- Replicas add read capacity, never write capacity.
- Use a replica as the foundation you layer denormalization, rollups, and caching on top of (lessons 4-7) — not as a substitute for them.
