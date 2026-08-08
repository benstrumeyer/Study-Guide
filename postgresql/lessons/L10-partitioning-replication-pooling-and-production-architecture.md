# Partitioning, Replication, Pooling, and Production Architecture
> **The architect's rung**: Design a complete data tier that survives growth, survives traffic spikes, and survives the failure of any single component — then defend every choice in writing.

**Tier:** Master  ·  **Lesson handle:** Design the data tier for a high-write, high-read service: a partitioning scheme for a fast-growing time-series table, a primary plus read replicas with a stated tolerance for replica lag, and a connection-pooling layer — then write a one-page architecture note defending each choice and naming the failure mode each guards against.

---

## Intuition

Imagine a large metropolitan library that started as a single room. For years one librarian handled everything: shelving, finding books, checking them out. Then the city grew. The single room became a bottleneck, the shelves groaned, and the one librarian was overwhelmed at peak hours.

The solution was not to buy a faster librarian. It was to restructure the whole operation:

- **Partitioning** is splitting the stacks across wings of the building, organized by subject. When a patron asks for a science book, the librarian walks straight to the science wing and never touches the history shelves. The total shelving work is distributed; any search touches only the relevant wing.

- **Replication** is opening branch libraries throughout the city. The main branch holds the authoritative collection and pushes updates to the branches every night. Patrons can borrow from any branch for casual reading. For transactions that must be legally accurate — say, the official city record — they go to the main branch. The branches might be a day behind, and patrons must understand that.

- **Connection pooling** is the receptionist desk at the front door. Each librarian can only assist one patron at a time, and hiring a librarian is expensive (they need training, a desk, a coffee machine). The receptionist queues incoming patrons, assigns them to a free librarian, and the moment that librarian finishes, the receptionist sends the next patron over. No patron holds a librarian hostage for the hour they spend actually reading the book.

Your production Postgres system faces exactly these three structural problems at scale. This lesson teaches you to solve each one deliberately, and then to write down why — because a design you cannot defend in a document is a design you cannot hand to another engineer.

---

## What's actually happening

### Declarative Partitioning

Postgres declarative partitioning (introduced in version 10 and matured substantially since) lets you define a **partitioned table** that acts as a logical container, backed by multiple **partition tables** that store the actual rows. You never insert into a partition directly in application code; you insert into the parent, and Postgres routes the row to the correct child.

Three strategies exist:

**Range partitioning** divides rows by a contiguous range of a column value — most commonly a timestamp or date. This is the natural fit for time-series data: events from January live in the January partition, February rows live in the February partition. When you query `WHERE created_at >= '2025-03-01' AND created_at < '2025-04-01'`, the planner performs **partition pruning** — it reads the partition definition, determines that only the March partition can contain matching rows, and never touches any other partition. The I/O saving is proportional to how many partitions you have.

**List partitioning** divides rows by exact membership in a set of values — region codes, tenant IDs, product categories. It is useful when your query predicates are equality checks on a low-cardinality categorical column.

**Hash partitioning** divides rows by the hash of a column value modulo the number of partitions. It distributes rows evenly with no ordering guarantee, which is useful for sharding a large lookup table evenly or distributing write load when there is no natural range. It does not help partition pruning based on ranges, only on equality.

The critical insight about range partitioning for time-series is **partition elimination is free query speed**. If your `events` table holds three years of data across 36 monthly partitions and you query a single month, Postgres touches roughly 1/36th of the physical data. This is not a hint or a trick you have to configure per query; it is automatic once the partition key appears in the WHERE clause.

Equally important: old partitions become **cold data management handles**. When you no longer need data older than two years, you do not run a slow DELETE that rewrites hot pages and bloats the table. You run `DROP TABLE events_y2023m01` — a metadata operation that returns in milliseconds and immediately frees disk. This is the single most underappreciated operational benefit of partitioning.

**Partition-wise joins and aggregates** allow the planner, when joining two partitioned tables on their partition keys, to join matching child partitions directly in parallel. This is a planner optimization you enable explicitly and is worth knowing exists, though it only applies when both tables share a compatible partitioning scheme.

**Global indexes do not exist in Postgres.** Each partition has its own local indexes. A UNIQUE constraint on the parent table must include the partition key, because Postgres cannot enforce uniqueness across partitions. This is a real design constraint: if your application requires a globally unique ID that is not the partition key, you must handle that differently (a separate sequence-backed column, or a separate lookup table, or accept that uniqueness is per-partition).

### Streaming Replication

Postgres streaming replication is **physical replication**: the primary sends a continuous stream of WAL (write-ahead log) bytes to one or more standby servers. The standby applies those WAL records to a byte-for-byte copy of the primary's data files. The result is a standby that mirrors the primary's physical state, including every table, index, sequence, and system catalog.

The standby operates in **read-only hot standby mode**: it can serve SELECT queries while simultaneously applying incoming WAL. This is how **read replicas** work. Your application points read-heavy queries (reports, dashboards, full-text search) at the replica's connection string, and the primary is relieved of that load.

**Asynchronous replication** (the default) means the primary commits a transaction and returns success to the client before confirming that any standby has received or applied the WAL. Throughput is high; latency is low; but if the primary dies instantly after committing, committed data might not have reached the standby. The standby might be seconds or minutes behind, depending on WAL generation rate and network conditions.

**Synchronous replication** means the primary waits for at least one standby to acknowledge that it has written the WAL to disk (or applied it — the `synchronous_commit` setting controls exactly what "acknowledged" means) before returning success to the client. Zero data loss on failover; cost is added commit latency equal to one round-trip to the standby. You configure this via `synchronous_standby_names` on the primary. The tradeoff is stark: if your named synchronous standby goes away, the primary blocks commits until it returns or until you change the configuration. Plan for this.

**Replica lag** is the practical concern with async replication. Lag is the time gap between a change being committed on the primary and being visible on a standby. Lag accumulates when the primary generates WAL faster than the standby can apply it (heavy write burst), when network bandwidth is saturated, or when the standby is running a long query that causes **query conflict**: hot standby cancels standby queries that conflict with WAL cleanup on the standby. The `hot_standby_feedback` setting can suppress some conflicts by telling the primary not to vacuum away rows the standby is still reading, at the cost of potentially delaying vacuum on the primary.

You monitor lag with the `pg_stat_replication` view on the primary (`write_lag`, `flush_lag`, `replay_lag` columns) and with `pg_last_xact_replay_timestamp()` on the standby. Any serious production system has an alert on replica lag exceeding its stated tolerance.

**Logical replication** is fundamentally different. Instead of shipping raw WAL bytes, Postgres decodes the WAL into logical change events (INSERT, UPDATE, DELETE row data) and sends those over a **publication/subscription** channel. A subscriber can be a different Postgres version, a different operating system, or even a different database system altogether. Logical replication lets you replicate only specific tables, perform zero-downtime major version upgrades (run old and new versions simultaneously while the new catches up), and feed changes to external systems like Kafka or analytics databases. The tradeoffs: DDL changes are not replicated automatically, sequences are not replicated, and large objects are not supported. Logical replication is a streaming pipeline of row changes, not a physical mirror.

### Connection Pooling

Every Postgres backend process is a forked OS process. When a client connects, Postgres forks a new process for that connection. That process costs memory (typically several to tens of megabytes of shared memory overhead plus stack), uses a file descriptor, and participates in lock management structures. Thousands of idle connections consume real RAM and create pressure on shared memory structures even while doing nothing.

More critically: the cost of **establishing** a connection — TCP handshake, authentication, SSL negotiation, fork overhead — is measured in milliseconds. An application that opens a new connection per request at high request rates burns this cost on every single request. Connection setup latency dominates query latency for fast queries.

The classical solution is a **connection pool** in the application process, implemented by frameworks and ORMs. But this only helps within a single application process. In a microservices or multi-instance deployment, each application server maintains its own pool, and the total connection count is `(instances) × (pool size per instance)`. With enough instances this still overwhelms Postgres.

The solution at production scale is a **server-side connection pooler** like **PgBouncer**. PgBouncer sits between your application and Postgres, maintaining a small pool of actual Postgres connections and multiplexing many client connections onto them.

PgBouncer supports three pooling modes:

**Session pooling**: one Postgres backend is assigned to a client for the duration of the client's connection. This is barely better than no pooler — it reduces connection setup cost but does not allow multiplexing idle connections.

**Transaction pooling**: a Postgres backend is assigned to a client only for the duration of a transaction. The moment the transaction ends, the backend is returned to the pool and can immediately be assigned to another client. This is the mode that allows a pool of, say, 25 actual Postgres backends to serve hundreds or thousands of client connections without resource exhaustion. The catch: within a session you cannot rely on session-level state — prepared statements, advisory locks, `SET LOCAL` settings, temporary tables, and cursors all break or require special handling in transaction mode. You must configure your application and ORM carefully.

**Statement pooling**: a backend is assigned per SQL statement. This restricts you to single-statement transactions. Too restrictive for most applications.

The design decision at production scale is almost always: **PgBouncer in transaction mode** with a pool size tuned to the number of connections Postgres can serve efficiently (often somewhere in the dozens to low hundreds, verify with your own benchmarks and hardware). Behind that, your application connects to PgBouncer as if it were Postgres; PgBouncer handles all the multiplexing.

```mermaid
flowchart TD
    App["Application instances<br/>(hundreds of client connections)"] --> PGB["PgBouncer<br/>(transaction pooling, ~25 backends)"]
    PGB --> Primary["Primary<br/>(writes, strong reads)"]
    Primary -- "async WAL stream" --> R1["Read replica 1"]
    Primary -- "async WAL stream" --> R2["Read replica 2"]
    PGB -- "read-heavy queries" --> R1
    PGB -- "read-heavy queries" --> R2
```
*PgBouncer multiplexes many application connections onto a small backend pool, routing writes to the primary and read-heavy traffic to replicas that lag asynchronously behind it.*

### Failover and High Availability

Physical replication alone does not give you automatic failover — it gives you a warm standby you can promote manually. **High availability** requires:

1. A mechanism to detect primary failure (heartbeat checks, health monitoring).
2. A mechanism to promote a standby to primary.
3. A mechanism to redirect application traffic to the new primary.
4. A mechanism to prevent a **split-brain** scenario where both the old and new primary accept writes.

Tools like **Patroni**, **repmgr**, and cloud-managed Postgres services handle these steps. Patroni, the most widely deployed open-source solution, uses a distributed consensus store (etcd, Consul, or ZooKeeper) to elect a primary and manage promotion. The consensus store ensures only one node can hold the primary lease at a time — this is the split-brain guard.

The **RTO** (recovery time objective — how long the service is unavailable during failover) and **RPO** (recovery point objective — how much data is lost) are the metrics you commit to. Async replication gives low RTO (seconds to promote a standby) but RPO greater than zero. Sync replication gives RPO of zero but higher commit latency during normal operation.

**Connection routing** after failover is often handled by a virtual IP (VIP) that floats to the new primary, by DNS TTL, or by HAProxy/PgBouncer detecting the new primary. Each approach has different failover latency. Verify the actual behavior in your environment.

### Consistency vs. Availability Tradeoffs

The CAP theorem frames an impossible choice in the face of a network partition. In practice, you are usually choosing where on the **consistency-availability spectrum** to sit under normal operation:

- **Strong consistency**: reads always reflect the latest committed write. Achieved by routing all reads to the primary. Cost: primary handles all query load; no horizontal read scaling.
- **Read-your-writes consistency**: a user who just wrote data will see that write on subsequent reads. Achievable by routing a session's reads to the primary immediately after a write, then releasing to replicas. Requires session affinity or application-level tracking.
- **Eventual consistency**: reads from replicas may lag behind the primary. Acceptable for dashboards, analytics, and data that is not user-facing in real time. Not acceptable for, say, inventory counts where showing stale stock causes oversells.

The architecture note you write must state explicitly which tables or query classes require strong consistency and which can tolerate replica lag — and what your stated lag tolerance is.

---

## The workflow (copy this)

Follow these steps to design a production data tier for a high-write, high-read time-series service. Use a hypothetical `events` table (user activity events, sensor readings, application logs — pick the one closest to your context).

**Step 1 — Define the access patterns before touching DDL.**

Write down:
- Approximate write rate (rows/second, peak vs. sustained).
- Approximate read rate (queries/second, read-to-write ratio).
- Query shapes: do reads always filter by time range? By tenant? By event type?
- Retention policy: how old is the oldest data you need online? When can data be archived or deleted?

You cannot choose a partition key or a replica strategy without these numbers. If you do not have them, instrument your application and come back. Guessing produces partitioning schemes that do not prune.

**Step 2 — Design the partitioning scheme.**

For a time-series `events` table where queries nearly always include a time-range predicate:

```sql
CREATE TABLE events (
    id          BIGSERIAL,
    tenant_id   INT         NOT NULL,
    event_type  TEXT        NOT NULL,
    occurred_at TIMESTAMPTZ NOT NULL,
    payload     JSONB,
    PRIMARY KEY (id, occurred_at)   -- partition key must be in PK
) PARTITION BY RANGE (occurred_at);

-- Create partitions covering the range you need.
-- In production, automate this with a cron job or pg_partman extension.
CREATE TABLE events_y2025m01
    PARTITION OF events
    FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

CREATE TABLE events_y2025m02
    PARTITION OF events
    FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');

-- ... and so on.
```

Note that `occurred_at` is in the PRIMARY KEY. This is required — Postgres cannot enforce uniqueness across partitions, so the partition key must be part of every unique constraint.

On each partition, create appropriate local indexes:

```sql
-- Queries filter by tenant within a time window
CREATE INDEX ON events_y2025m01 (tenant_id, occurred_at);
-- Queries filter by event type
CREATE INDEX ON events_y2025m01 (event_type, occurred_at);
```

Consider `pg_partman` for automated partition creation and retention management (dropping or detaching old partitions). Verify current docs for the version compatible with your Postgres release.

**Step 3 — Decide partition granularity.**

Monthly partitions are a common default for moderate write rates. At very high write rates (billions of rows per month), weekly or daily partitions may be appropriate. At low write rates, quarterly or yearly partitions avoid excessive object counts. The rule: pruning must reduce I/O meaningfully, but too many partitions (hundreds or more) create planner overhead and complicate maintenance. Verify current Postgres documentation for guidance on the practical upper partition count for your version.

**Step 4 — Set up streaming replication.**

On the primary in `postgresql.conf`:

```
wal_level = replica          -- minimum for streaming
max_wal_senders = 5          -- adjust to number of standbys + headroom
wal_keep_size = 512MB        -- keep enough WAL for replicas to catch up
# For synchronous replication on your most critical standby:
# synchronous_standby_names = 'standby1'
# synchronous_commit = on
```

In `pg_hba.conf` on the primary, allow the replication user:

```
host  replication  replicator  <standby_ip>/32  scram-sha-256
```

On each standby, use `pg_basebackup` to take an initial base backup from the primary, then start Postgres — it will stream WAL from the primary automatically once the `primary_conninfo` is set in `postgresql.auto.conf` (or via a `standby.signal` file, depending on your Postgres version — check current docs).

Configure `hot_standby = on` on standbys to allow read queries.

**Step 5 — Instrument replica lag.**

On the primary:

```sql
SELECT
    client_addr,
    state,
    write_lag,
    flush_lag,
    replay_lag
FROM pg_stat_replication;
```

On each standby:

```sql
SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;
```

Set up monitoring alerts. Define your lag tolerance explicitly (for example: "analytics queries tolerate up to 30 seconds of lag; order status queries must read from primary").

**Step 6 — Deploy PgBouncer.**

Install PgBouncer on a host between your application and Postgres (or on the application hosts themselves for lower latency).

In `pgbouncer.ini`:

```ini
[databases]
myapp = host=primary.db.internal port=5432 dbname=myapp

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 5432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = transaction          ; the key setting
max_client_conn = 1000           ; total clients PgBouncer will accept
default_pool_size = 25           ; actual Postgres backends per database/user pair
min_pool_size = 5
reserve_pool_size = 5
reserve_pool_timeout = 3
server_idle_timeout = 600
log_connections = 0              ; disable in production to reduce log noise
```

Point your application at PgBouncer's address and port. The application believes it is talking to Postgres directly.

**Step 7 — Write the architecture note.**

This is not optional. The document forces you to state tradeoffs explicitly, and it is what the next engineer reads when something breaks at 3 AM. See the artifact section below.

**Step 8 — Test failure modes, not just happy path.**

- Kill the primary. Verify the standby promotes. Verify the application reconnects. Measure the outage duration.
- Kill PgBouncer. Verify application behavior (it should fail fast or retry; decide which).
- Saturate the connection pool. Verify clients wait or get a clear error; verify they do not cascade into retry storms.
- Let a replica fall behind deliberately. Verify your monitoring catches it. Verify the application routes correctly based on lag.

---

## Produce the artifact

### Partitioned Table DDL (fill in your values)

```sql
-- Parent table: partition by the column that appears in every WHERE clause
CREATE TABLE events (
    id              BIGSERIAL,
    tenant_id       INT             NOT NULL,
    event_type      TEXT            NOT NULL,
    occurred_at     TIMESTAMPTZ     NOT NULL,
    payload         JSONB,
    PRIMARY KEY (id, occurred_at)
) PARTITION BY RANGE (occurred_at);

-- Partition template: one per month (automate with pg_partman)
CREATE TABLE events_y2025m06
    PARTITION OF events
    FOR VALUES FROM ('2025-06-01') TO ('2025-07-01');

-- Per-partition indexes (must be created on each child)
CREATE INDEX ON events_y2025m06 (tenant_id, occurred_at);
CREATE INDEX ON events_y2025m06 (event_type, occurred_at);

-- Verify pruning: EXPLAIN should show only events_y2025m06
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM events
WHERE occurred_at >= '2025-06-01' AND occurred_at < '2025-07-01';
```

### Replication Health Check Queries

```sql
-- On primary: check all standbys and their lag
SELECT
    application_name,
    client_addr,
    state,
    sync_state,
    write_lag,
    flush_lag,
    replay_lag
FROM pg_stat_replication
ORDER BY replay_lag DESC NULLS LAST;

-- On standby: current lag in seconds
SELECT
    extract(epoch FROM (now() - pg_last_xact_replay_timestamp()))
    AS lag_seconds;

-- On standby: is it in recovery (i.e., is it a standby)?
SELECT pg_is_in_recovery();
```

### PgBouncer Status Check

```sql
-- Connect to PgBouncer's admin database: psql -p 5432 pgbouncer -U pgbouncer
SHOW POOLS;
-- Look at: cl_active, cl_waiting, sv_active, sv_idle, sv_used
-- cl_waiting > 0 means clients are queued: pool may be undersized

SHOW STATS;
-- total_query_time, avg_query_time: overall throughput picture

SHOW CLIENTS;
-- See which application hosts are connected
```

### One-Page Architecture Note (fill in your numbers)

```
==========================================================================
Data Tier Architecture Note — [Service Name]
Author: [Name]  Date: [Date]  Reviewed by: [Name]
==========================================================================

SERVICE PROFILE
  Write rate:        [N] rows/second sustained; [N] rows/second peak
  Read rate:         [N] queries/second; read:write ratio [N]:1
  Data volume:       [N] GB current; [N] GB/month growth
  Retention policy:  [N] months online; archive after

COMPONENT 1: RANGE PARTITIONING ON events.occurred_at
  Granularity:       Monthly partitions
  Rationale:         Every analytical query includes a time-range filter.
                     Monthly partitions reduce I/O per query by ~[N]x.
                     Old partitions are DROPped (metadata op, instant)
                     rather than deleted (slow, causes bloat).
  Failure mode guarded against:
                     Table bloat from unbounded retention. Without partitioning,
                     a multi-year DELETE would cause significant dead-tuple bloat
                     and require emergency VACUUM. DROP PARTITION avoids this entirely.
  Failure mode accepted:
                     Queries without occurred_at in WHERE cannot prune and
                     scan all partitions. Application must enforce the predicate.
  Operational note:  pg_partman automates partition creation. Verify current
                     docs for configuration with your Postgres version.

COMPONENT 2: STREAMING REPLICATION — 1 PRIMARY, 2 STANDBYS
  Mode:              Asynchronous (both standbys)
  Lag tolerance:     ≤ 30 seconds for analytics reads; 0 for order/inventory reads
  Read routing:      Analytics and reporting queries → replica round-robin
                     Writes, order reads, inventory reads → primary
  Lag monitoring:    Alert if replay_lag > 30 seconds (PagerDuty)
  Failure mode guarded against:
                     Primary disk failure / OS crash. Standby promotes in
                     [estimated N] seconds via Patroni. RPO: up to [N] seconds
                     of committed writes may be lost (async lag at time of failure).
  Failure mode accepted:
                     Under async replication, a hard primary crash can lose
                     commits that had not yet streamed to any standby.
                     Tolerable for [our event type] because [reason].
                     Not tolerable for financial transactions — those are
                     routed to primary and would require sync replication
                     on a dedicated standby if added.
  Docs to verify:    postgresql.org → Streaming Replication, pg_stat_replication

COMPONENT 3: PGBOUNCER — TRANSACTION POOLING
  Pool size:         25 backends per (database, user) pair
  Max clients:       1,000 (application instances × threads × pool per thread)
  Mode:              Transaction (not session) pooling
  Failure mode guarded against:
                     Connection exhaustion from [N] application instances each
                     opening a process-level pool. At peak, raw connections would
                     reach [N × pool_size]; PgBouncer caps actual Postgres
                     backends at 25 regardless of client count.
  Failure mode accepted:
                     Session-level features (prepared statements in session scope,
                     advisory locks, temporary tables, LISTEN/NOTIFY) are
                     unavailable in transaction pooling mode. Application
                     must use named prepared statements via protocol-level
                     support, or avoid session features entirely.
                     LISTEN/NOTIFY consumers must connect directly to Postgres,
                     bypassing PgBouncer.
  Docs to verify:    pgbouncer.org → Configuration Reference

FAILOVER SEQUENCE
  1. Patroni detects primary unavailability (after [N]-second timeout).
  2. Patroni elects a new leader via etcd consensus; promotes standby.
  3. VIP or DNS record updates to new primary address.
  4. PgBouncer reconnects to new primary (pause_on_connect + reconnect).
  5. Application resumes; first requests after reconnect may fail and retry.
  Estimated RTO: [N] seconds. Tested: [date].

KNOWN LIMITATIONS AND FUTURE WORK
  - No cross-partition unique constraints. Application generates IDs from
    a separate sequence and treats id as globally unique by construction.
  - Logical replication not yet configured. Major version upgrade will use
    logical replication cutover to minimize downtime.
  - Geographic redundancy not in scope for v1. Replica is in same AZ as primary.
==========================================================================
```

---

## Pitfalls

**Pitfall 1: Choosing a partition key that does not appear in WHERE clauses.**

The fix: partition key selection must be driven by your query predicates, not by what seems natural. If your queries filter on `tenant_id` and `occurred_at`, consider whether a two-level partitioning scheme (range on `occurred_at`, then list or hash on `tenant_id`) is warranted. But start simple: one level of range partitioning on the dominant filter column first.

**Pitfall 2: Forgetting to include the partition key in every unique constraint.**

Postgres cannot enforce a unique constraint that spans partitions. If you try to create a unique index on `id` alone on a partitioned table, you get an error. The partition key must be part of the constraint. Design your ID strategy before you partition. A BIGSERIAL `id` is still globally unique by virtue of the sequence; it just cannot have a database-enforced unique index on the parent table alone.

**Pitfall 3: Not automating partition creation.**

The most common operational failure with partitioned tables is arriving at the boundary of the last partition with no next partition defined. Postgres will reject inserts into the parent table that have no matching partition. You must automate partition creation (via pg_partman, a cron job, or a deployment step) and alert when you are within N days of the partition horizon. Verify pg_partman docs for your Postgres version's compatibility.

**Pitfall 4: Assuming replica lag is zero or negligible.**

Under sustained write load, replica lag can grow substantially. A write burst of minutes can leave replicas tens of seconds or minutes behind. Any business logic that reads "just after writing" and expects the read to be current will fail if routed to a replica. Explicitly mark which queries require primary reads in your routing layer; do not rely on "replicas are usually fast enough."

**Pitfall 5: Using session pooling mode in PgBouncer and calling it "pooling."**

Session mode assigns one backend per client session. It reduces connection setup overhead but does not multiplex. The benefit is minor. Transaction mode is the setting that actually lets 1,000 client connections share 25 backends. Make sure your PgBouncer configuration says `pool_mode = transaction`.

**Pitfall 6: Using session-level features with transaction pooling.**

In transaction pooling mode, SET, advisory locks, LISTEN, temporary tables, and named prepared statements (in the simple query protocol) do not survive across transactions because the backend may be different for each transaction. If your application or ORM uses `SET search_path` at session start, or uses `pg_advisory_lock`, those will silently fail or produce surprising behavior. Audit your application before switching to transaction mode. PgBouncer's documentation lists the specific features that break — check the current release notes.

**Pitfall 7: Writing the architecture note after the system is built and never updating it.**

The note is living documentation. It must be updated when you change replica topology, adjust pool size, change lag tolerances, or add new partition columns. A stale note is worse than no note because it misleads the engineer at 3 AM. Treat it as a required artifact in your change management process.

**Pitfall 8: Not testing failover until an actual outage.**

Promotion is not automatic without a HA manager (Patroni, etc.). Even with one, the promotion sequence must be tested. Run a quarterly chaos drill: terminate the primary unexpectedly and measure actual RTO and RPO. You will almost certainly discover something your documentation did not anticipate — a PgBouncer reconnect timeout that is too long, a VIP update that requires manual intervention, an application that does not retry on connection error.

**Pitfall 9: Setting pool size too high.**

More backends is not always better. Postgres performance under high concurrency often degrades due to lock contention, shared memory pressure, and context-switch overhead. For many workloads, a pool of 20–50 backends outperforms one of 200. Benchmark with realistic load to find the inflection point. Start conservative.

**Pitfall 10: Ignoring the `max_connections` ceiling.**

PgBouncer's `default_pool_size × number of database/user pairs` must be less than Postgres `max_connections` minus the connections reserved for superusers and replication senders. Calculate this explicitly. A PgBouncer pool that tries to open more connections than `max_connections` allows will fail to connect for excess backends.

---

## Terms used

**Declarative partitioning** — Postgres feature (stable since version 10+) that lets you define a parent table and have Postgres automatically route rows to child partition tables based on a partition key and strategy.

**Partition key** — The column (or expression) whose value determines which partition a row belongs to.

**Partition pruning** — The planner optimization that reads partition boundary definitions and skips partitions whose ranges cannot match the query's WHERE clause predicates.

**Range partitioning** — Partition strategy that assigns rows to partitions based on whether the partition key value falls within a contiguous range (e.g., one month).

**List partitioning** — Partition strategy that assigns rows based on exact membership in an explicit set of values.

**Hash partitioning** — Partition strategy that assigns rows based on the hash of the partition key modulo the number of partitions, distributing rows evenly.

**Streaming replication** — Postgres physical replication mechanism where the primary continuously streams WAL bytes to standbys, which apply them to maintain a physical byte-for-byte mirror.

**WAL (Write-Ahead Log)** — The sequential log Postgres writes every change to before applying it to data files; the foundation of both crash recovery and replication.

**Standby / read replica** — A Postgres instance in recovery mode applying WAL from a primary; can serve read queries in hot standby mode.

**Asynchronous replication** — Replication mode where the primary commits and returns to the client before confirming the standby received the WAL. Higher throughput, RPO > 0.

**Synchronous replication** — Replication mode where the primary waits for a standby acknowledgment before returning commit success. RPO = 0, higher commit latency.

**Replica lag** — The time difference between the latest commit on the primary and the latest WAL applied on a standby.

**Hot standby feedback** — A setting that causes the standby to report its oldest active transaction to the primary, preventing the primary from vacuuming rows the standby still needs; reduces standby query cancellations at the cost of potentially delaying vacuum on the primary.

**Logical replication** — Replication that decodes WAL into logical row-level change events (INSERT/UPDATE/DELETE) and sends those to subscribers; supports cross-version replication, selective table replication, and external consumers.

**Publication/subscription** — The logical replication model: the primary defines a publication (a set of tables and change types to share); a subscriber connects and receives the change stream.

**Connection pool** — A cache of open database connections that are reused across client requests to avoid the overhead of establishing a new connection per request.

**PgBouncer** — A widely-used lightweight connection pooler for Postgres that sits between application and database.

**Transaction pooling** — PgBouncer mode that assigns a Postgres backend to a client only for the duration of one transaction, enabling high client-to-backend multiplexing ratios.

**Session pooling** — PgBouncer mode that holds a backend for the full client session; low multiplexing benefit.

**RTO (Recovery Time Objective)** — The maximum tolerable duration of service unavailability during a failure and recovery event.

**RPO (Recovery Point Objective)** — The maximum tolerable amount of data loss (measured in time) when a failure occurs.

**Split-brain** — A failure scenario where two nodes simultaneously believe they are the primary and accept writes, causing data divergence. Prevented by distributed consensus (etcd, Consul, ZooKeeper) in HA solutions like Patroni.

**Patroni** — An open-source high-availability solution for Postgres that uses a distributed consensus store to manage primary election and automatic failover.

**pg_partman** — A Postgres extension that automates partition creation and maintenance (retention, detach, drop) for time-based and serial-based partitioned tables. Verify current docs for version compatibility.

**Partition-wise join/aggregate** — A planner optimization that parallelizes joins or aggregates across matching partitions of two co-partitioned tables.

**pg_stat_replication** — A system view on the primary that shows connected standbys, their replication state, and write/flush/replay lag.

---

## Going deeper

The mechanical skills from this lesson — writing partition DDL, reading `pg_stat_replication`, configuring PgBouncer — are the starting point, not the endpoint. Here is where to go next:

**Patroni and HA orchestration.** Read the Patroni documentation carefully, especially the sections on DCS (distributed configuration store) selection, the `pause` API for maintenance windows, and the `switchover` vs. `failover` distinction. Then practice the full failover drill in a staging environment until you can narrate the entire sequence from memory.

**pg_partman.** If you are running any partitioned table in production, pg_partman pays for itself in reduced operational toil. Study its retention management (partition drop vs. detach for archiving), premake settings, and integration with logical replication. Always verify the current docs — major Postgres version upgrades sometimes require pg_partman version bumps.

**Logical replication for zero-downtime upgrades.** Major version upgrades are one of the most stressful operational events in a Postgres deployment. Logical replication enables a rolling upgrade: set up a new-version standby receiving logical changes from the old version, let it catch up, switch writes over, and drop the old primary — all with a cutover window of seconds. The Postgres documentation's "Upgrading a Postgres Cluster" section explains the mechanics; verify the current version's supported upgrade paths.

**pgBadger and slow query analysis.** Production performance problems often live in queries that do not appear in benchmarks. pgBadger parses Postgres log files (with `log_min_duration_statement` set) into readable reports. Pair this with the EXPLAIN ANALYZE skills from L5 to close the loop between "something is slow" and "here is the specific query plan causing it."

**Observability: Prometheus + postgres_exporter.** Instrument every metric covered in this lesson — replica lag, pool utilization, partition sizes, autovacuum activity — into a time-series monitoring system. An architecture that cannot be observed cannot be operated safely. The postgres_exporter project exposes most pg_stat_* views as Prometheus metrics; verify current docs for the exporter version compatible with your Postgres release.

**The complete curriculum.** This rung (L10) is where the full PostgreSQL picture comes together. It builds on every previous rung:
- L5 (EXPLAIN ANALYZE) told you how the planner thinks — partition pruning is visible in EXPLAIN output as "Partitions selected."
- L6 (Indexing) explained why each partition needs its own local indexes.
- L7 (MVCC and Vacuum) explained why DROP PARTITION is safe and why DELETE on a large table is dangerous.
- L8 (Transactions and Isolation) set the foundation for understanding what "committed write" means in the context of replication lag.
- L9 (JSONB and Schema Design) showed when to put semi-structured data in JSONB columns — the `payload JSONB` column in our partitioned `events` table is exactly that pattern.

You now have the complete mental model: from how a single query is evaluated (L1) to how an entire production system is designed to survive failure at scale (L10). The next step is to build something real with these pieces, instrument it thoroughly, break it deliberately, and fix it under pressure. That is how the mental models become intuition.
