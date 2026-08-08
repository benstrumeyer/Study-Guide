# Transactions, Isolation Levels, Locking, and Concurrency
> **Multi-user correctness lives here**: isolation levels are the dial between consistency and concurrency, and locking is how SQL Server enforces them.

**Tier:** Expert  ·  **Lesson handle:** Reproduce a blocking chain and a deadlock with two sessions, capture the deadlock graph to identify the victim and the resource cycle, then resolve it by changing access order, indexing, or moving the workload to an optimistic snapshot isolation level — and justify the tempdb cost of that choice.

---

## Intuition

Imagine a busy bank branch with twenty tellers serving twenty customers simultaneously. Every teller reaches into the same filing cabinets, pulls folders, crosses out balances, writes new ones, and puts them back. If tellers could read a folder mid-update — while another teller's pencil is still moving — you'd get corrupted account balances. The obvious fix is a rule: before you touch a folder, put a sticky note on it that says "I have this." Before someone else touches it, they check for sticky notes.

That's locking. The sticky note is a lock. The rule that governs when you grab locks, what kind you grab, and when you release them is the **isolation level**. And the bounded unit of work that either fully happens or fully doesn't — the "transfer $500 from account A to account B" — is the **transaction**.

The tension is practical: the more aggressively you lock, the safer your data, but the longer everyone waits. A purely serialized bank branch would have one line, one teller, and furious customers. A purely concurrent one would have fraud. Every production system sits somewhere on that spectrum, and the decision is yours to make deliberately.

SQL Server gives you six isolation levels ranging from "don't bother locking reads at all" to "lock the range so nobody can even insert a row that would change your result." It also gives you two optimistic alternatives that replace read locks with a version store — so readers never block writers and writers never block readers — at the cost of tempdb I/O. Learning to choose is the expert skill this lesson develops.

---

## What's Actually Happening

### ACID and Transaction Scope

Every statement in SQL Server runs inside a transaction, whether you asked for one or not. The three scope modes are:

- **Autocommit**: the default. Each individual statement is its own transaction — it commits on success or rolls back on failure automatically.
- **Explicit**: you open with `BEGIN TRAN`, do multiple statements, then `COMMIT` or `ROLLBACK`. SQL Server holds all locks until you close the transaction.
- **Implicit**: enabled via `SET IMPLICIT_TRANSACTIONS ON`. A transaction opens automatically on certain statement types (SELECT, INSERT, etc.) and stays open until you explicitly commit or roll back. Rarely used intentionally; often the source of accidental long-running transactions.

ACID guarantees:

| Property | Meaning |
|---|---|
| **Atomicity** | All-or-nothing. If any statement fails, the whole transaction rolls back. |
| **Consistency** | Constraints, triggers, and referential integrity all fire or none of them do. The database moves between valid states. |
| **Isolation** | Concurrent transactions see each other only as much as the isolation level permits. |
| **Durability** | Once committed, a transaction survives a crash. The write-ahead log (WAL) ensures this — log records are flushed to disk before the commit returns. |

### The Four Concurrency Phenomena

The isolation level you choose determines which of these phenomena a transaction can experience:

**Dirty read**: Session A reads a row that Session B has modified but not yet committed. If B rolls back, A read data that never officially existed.

**Non-repeatable read**: Session A reads a row. Session B updates and commits it. Session A reads the same row again in the same transaction and gets a different value.

**Phantom read**: Session A executes a range query (e.g., `WHERE salary > 100000`). Session B inserts a new qualifying row and commits. Session A runs the same range query again and sees a new row that wasn't there before.

**Lost update**: Two sessions both read a value, both compute a new value based on the old one, and both write back. The second write silently overwrites the first. This is a form of non-repeatable read vulnerability.

### The Six Isolation Levels

SQL Server supports four ANSI levels plus two row-versioning levels:

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom | Mechanism |
|---|---|---|---|---|
| READ UNCOMMITTED | Yes | Yes | Yes | Takes no shared locks on reads |
| READ COMMITTED *(default)* | No | Yes | Yes | Takes and immediately releases shared locks |
| REPEATABLE READ | No | No | Yes | Holds shared locks until end of transaction |
| SERIALIZABLE | No | No | No | Holds range locks; blocks inserts into the range |
| READ COMMITTED SNAPSHOT (RCSI) | No | Yes | Yes | Reads committed version from version store; no shared locks |
| SNAPSHOT | No | No | No | Reads a transaction-start snapshot from version store |

**READ UNCOMMITTED** is the `WITH (NOLOCK)` equivalent. Avoid it for anything that must be correct. It is occasionally useful for approximate counts on enormous tables where a few phantom rows don't matter.

**READ COMMITTED** (the SQL Server default) takes a shared lock to read a row, then releases it immediately. This prevents dirty reads but allows non-repeatable reads: between two reads of the same row within one transaction, another session can commit an update.

**REPEATABLE READ** holds shared locks on every row touched until the transaction ends. Other sessions can read those rows but cannot modify them. Phantoms are still possible because the lock is on existing rows, not on the range.

**SERIALIZABLE** is the strongest pessimistic level. SQL Server uses **key-range locks** to lock not only existing rows matching the predicate but the gaps between them, preventing phantom inserts. The trade-off is maximal blocking potential.

**READ COMMITTED SNAPSHOT ISOLATION (RCSI)** is a database-level setting, not a per-session setting. When enabled (`ALTER DATABASE ... SET READ_COMMITTED_SNAPSHOT ON`), sessions using READ COMMITTED (the default) stop taking shared locks on reads entirely. Instead, they read the last committed version of each row from tempdb's version store. Writers still take exclusive locks, but readers never conflict with writers. This is the most common production upgrade from default READ COMMITTED and dramatically reduces blocking in OLTP workloads.

**SNAPSHOT ISOLATION** is a per-session level. Each transaction sees a consistent point-in-time snapshot from the moment `BEGIN TRAN` was issued. No shared locks on reads. Update conflicts are detected at write time: if another transaction has modified a row since your snapshot was taken, you get error 3960 and must retry. This provides true repeatable reads and phantom protection without shared locks, but at higher version-store cost than RCSI and with the possibility of update conflicts.

### How Locking Actually Works

When a session needs to access a row, page, or table, SQL Server's Lock Manager grants or queues a lock. Lock modes:

**Shared (S)**: Granted for reads under pessimistic isolation. Multiple sessions can hold S locks on the same resource simultaneously. Incompatible with X.

**Update (U)**: An intermediate mode acquired before SQL Server escalates to X for a modification. Only one session can hold U on a resource at a time, even though other sessions can hold S. This prevents a classic deadlock pattern where two sessions holding S both try to escalate to X simultaneously.

**Exclusive (X)**: Granted for INSERT, UPDATE, DELETE. No other session can hold any lock on the resource. Held until end of transaction.

**Intent locks (IS, IU, IX)**: Placed on parent objects (table, page) to signal intent to lock at a lower granularity (page, row). A session acquiring a row-level X lock also acquires an IX lock on the containing page and table. This lets other sessions quickly detect table-level conflicts without inspecting every row.

**Schema locks (Sch-S, Sch-M)**: Schema stability (Sch-S) is taken during query compilation; schema modification (Sch-M) is taken for DDL. Sch-M is incompatible with everything.

**Lock granularity**: SQL Server locks at the row level by default (technically at the key level for clustered indexes). It can also lock at the page level or the table level. Finer granularity = more concurrency but more lock manager overhead.

**Lock escalation**: When a single transaction accumulates a large number of row or page locks on one table (the threshold is configurable but defaults to around 5,000 locks), SQL Server may escalate to a single table-level lock. This reduces lock manager memory pressure but kills concurrency for other sessions against that table. You can observe escalation via the `lock_escalation` extended event and suppress it per-table with `ALTER TABLE ... SET (LOCK_ESCALATION = DISABLE)` — but only do this if you understand why escalation was occurring.

### Blocking vs. Deadlocks

**Blocking** is normal and expected. Session B wants a lock that Session A holds. Session B waits. When Session A commits or rolls back, the lock releases and B proceeds. Blocking becomes a problem when it is excessive (long waits) or chains (A blocks B, B blocks C, C blocks D — D's user is furious and nobody knows why).

The key diagnostic query:

```sql
SELECT
    blocking.session_id          AS blocked_session,
    blocking.blocking_session_id AS blocker_session,
    blocking.wait_type,
    blocking.wait_time / 1000.0  AS wait_seconds,
    blocking.last_wait_type,
    blocking_stmt.text           AS blocked_sql,
    blocker_stmt.text            AS blocker_sql
FROM sys.dm_exec_requests AS blocking
CROSS APPLY sys.dynamic_management_views.dm_exec_sql_text(blocking.sql_handle) AS blocking_stmt  -- see note below
JOIN sys.dm_exec_sessions AS blocker
    ON blocker.session_id = blocking.blocking_session_id
CROSS APPLY sys.dm_exec_sql_text(blocker.most_recent_sql_handle) AS blocker_stmt
WHERE blocking.blocking_session_id <> 0;
```

(In practice use `sys.dm_exec_requests` joined to `sys.dm_exec_sql_text` directly — the pseudocode above illustrates the shape.)

**Deadlock** is blocking with a cycle. Session A holds a lock on resource R1 and wants R2. Session B holds R2 and wants R1. Neither can proceed. SQL Server's deadlock monitor detects cycles (typically within a few seconds), picks one session as the **deadlock victim** based on the transaction's cost (cheapest to rollback by default, tunable with `SET DEADLOCK_PRIORITY`), rolls back the victim, and raises error 1205 to the victim's session. The surviving session proceeds.

```mermaid
sequenceDiagram
    participant A as Session A
    participant B as Session B

    A->>A: BEGIN TRAN, lock row 1
    B->>B: BEGIN TRAN, lock row 2
    A->>B: request lock on row 2 (blocks)
    B->>A: request lock on row 1 (blocks)
    Note over A,B: Deadlock monitor detects the cycle
    B-->>A: Session B chosen as victim, error 1205
    A->>A: COMMIT TRAN
```

*Two sessions, each holding what the other wants — the deadlock monitor breaks the cycle by killing one.*

### Reading a Deadlock Graph

SQL Server records deadlock information in the system health extended event session (always running by default). The deadlock graph is an XML document. In SQL Server Management Studio, opening it shows an interactive diagram with:

- **Process nodes** (circles): one per session involved in the deadlock.
- **Resource nodes** (rectangles): the lock resources over which they conflict.
- **Arrows**: the direction of "session holds this lock" vs. "session is waiting for this lock."
- The **victim** is marked with an X.

The cycle is the closed loop in the diagram: A holds R1 → waiting for R2 ← B holds R2 → waiting for R1 ← A.

From the XML you can extract:
- The exact SQL statements each session was executing.
- The object and index involved.
- The lock modes held and requested.
- The deadlock priority and transaction cost.

This is your primary evidence for diagnosis. Do not tune based on speculation.

### The Version Store in tempdb

Both RCSI and SNAPSHOT isolation rely on a **row version store** in tempdb. When a row is modified, SQL Server writes the old version of the row into the version store and tags the live row with a pointer to it. Readers that need the pre-modification version follow the pointer chain back in time.

Consequences:

1. **tempdb I/O increases** proportionally to the update rate and the length of open snapshot transactions. A long-running SNAPSHOT transaction keeps old versions alive for the duration; if the workload is write-heavy, the version store can grow substantially.
2. **Row size grows by 14 bytes** on every table in a database where either versioning level is enabled, because SQL Server must store a version pointer in each live row.
3. **Version cleanup** happens in the background. Versions older than the oldest open snapshot transaction are eligible for cleanup. If a rogue long-running transaction holds a snapshot open for hours, the version store balloons.
4. **Monitoring**: `sys.dm_tran_version_store` and `sys.dm_db_file_space_usage` (for tempdb) tell you current version store size.

---

## The Workflow (Copy This)

This is a six-step diagnostic and resolution workflow. Run it against a dedicated development or staging instance — never experiment with explicit locking on production without understanding the consequences.

### Step 1: Create the Lab Schema

```sql
-- Run once on a test database
CREATE TABLE dbo.Account (
    AccountId   INT         PRIMARY KEY,
    HolderName  NVARCHAR(100) NOT NULL,
    Balance     DECIMAL(18,2) NOT NULL
);

INSERT INTO dbo.Account VALUES
    (1, 'Alice',   5000.00),
    (2, 'Bob',     3000.00),
    (3, 'Charlie', 1500.00);
```

### Step 2: Reproduce Blocking

Open **Session A** and leave it open (do not commit):

```sql
-- SESSION A
BEGIN TRAN;

UPDATE dbo.Account
SET Balance = Balance - 500
WHERE AccountId = 1;   -- Alice pays Bob

-- Deliberately do NOT commit yet.
-- Simulate a slow application by leaving this transaction open.
```

Open **Session B** in a separate query window:

```sql
-- SESSION B
-- This will block immediately because Session A holds an X lock on AccountId = 1.
SELECT AccountId, Balance
FROM dbo.Account
WHERE AccountId = 1;   -- default READ COMMITTED: needs shared lock, blocked by X
```

Session B hangs. Confirm the block:

```sql
-- SESSION C (third window) - diagnostic
SELECT
    r.session_id,
    r.blocking_session_id,
    r.wait_type,
    r.wait_time / 1000.0 AS wait_seconds,
    t.text AS waiting_sql
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.blocking_session_id <> 0;
```

You should see Session B blocked by Session A, wait type `LCK_M_S` (waiting for shared lock).

Commit Session A:

```sql
-- SESSION A
COMMIT TRAN;
```

Session B immediately returns its result.

### Step 3: Reproduce a Deadlock

Open **Session A**, run the first statement only, do not commit:

```sql
-- SESSION A
BEGIN TRAN;
UPDATE dbo.Account SET Balance = Balance - 100 WHERE AccountId = 1;  -- locks row 1
```

Switch to **Session B**, run its first statement, do not commit:

```sql
-- SESSION B
BEGIN TRAN;
UPDATE dbo.Account SET Balance = Balance - 50 WHERE AccountId = 2;   -- locks row 2
```

Now Session A tries to lock row 2 (it will block waiting for Session B):

```sql
-- SESSION A (still in the same transaction)
UPDATE dbo.Account SET Balance = Balance + 100 WHERE AccountId = 2;
```

Now Session B tries to lock row 1 (creating the cycle):

```sql
-- SESSION B (still in the same transaction)
UPDATE dbo.Account SET Balance = Balance + 50 WHERE AccountId = 1;
```

Within a few seconds, SQL Server's deadlock monitor fires. One session receives error 1205:

```
Msg 1205, Level 13, State 51
Transaction (Process ID N) was deadlocked on lock resources with another process
and has been chosen as the deadlock victim. Rerun the transaction.
```

The surviving session's transaction is still open; commit or roll back it manually.

### Step 4: Capture the Deadlock Graph

The deadlock XML is captured automatically in the `system_health` extended event session. Retrieve it:

```sql
SELECT
    xdr.value('@timestamp', 'datetime2')  AS deadlock_time,
    xdr.query('.')                        AS deadlock_graph_xml
FROM (
    SELECT CAST(target_data AS XML) AS target_data
    FROM sys.dm_xe_session_targets  t
    JOIN sys.dm_xe_sessions         s ON s.address = t.event_session_address
    WHERE s.name = 'system_health'
      AND t.target_name = 'ring_buffer'
) AS ring_buffer_data
CROSS APPLY target_data.nodes('//RingBufferTarget/event[@name="xml_deadlock_report"]') AS xevents(xdr)
ORDER BY deadlock_time DESC;
```

Click the XML result in SSMS to open it as a hyperlink, which renders the deadlock graph visually. Identify:
- Which session was the victim (marked with an X)
- Which rows/keys were involved
- Which statements each session was running

### Step 5: Resolve the Deadlock

**Fix 1 — Consistent access order.** Both sessions should always update AccountId 1 before AccountId 2. Deadlocks formed by inconsistent ordering dissolve because the cycle never forms.

```sql
-- CANONICAL TRANSFER PROC: always lock the lower AccountId first
CREATE OR ALTER PROCEDURE dbo.Transfer
    @FromId INT, @ToId INT, @Amount DECIMAL(18,2)
AS
BEGIN
    SET NOCOUNT ON;
    DECLARE @FirstId INT  = CASE WHEN @FromId < @ToId THEN @FromId ELSE @ToId END;
    DECLARE @SecondId INT = CASE WHEN @FromId < @ToId THEN @ToId ELSE @FromId END;

    BEGIN TRAN;
    BEGIN TRY
        UPDATE dbo.Account SET Balance = Balance - @Amount WHERE AccountId = @FromId;
        UPDATE dbo.Account SET Balance = Balance + @Amount WHERE AccountId = @ToId;
        COMMIT TRAN;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0 ROLLBACK TRAN;
        THROW;
    END CATCH;
END;
```

Wait — the canonical ordering approach above locks by the *lower AccountId* first regardless of direction, but the UPDATE still applies the correct debit/credit logic. The key point: **every caller uses the same proc and therefore the same order**.

**Fix 2 — Index the predicate.** Many deadlocks arise from table or page scans that lock many rows unnecessarily. A covering index on the WHERE column reduces the rows touched, which reduces lock contention. Inspect the deadlock graph for the index used; if it's a scan, consider adding or improving a nonclustered index.

**Fix 3 — Enable RCSI.** If the workload is OLTP-style (short reads, short writes, high concurrency), enabling Read Committed Snapshot Isolation at the database level eliminates most reader-writer conflicts:

```sql
-- Requires brief exclusive access; run during a maintenance window or low-traffic period.
-- All connections except yours must be disconnected.
ALTER DATABASE YourDatabaseName
SET READ_COMMITTED_SNAPSHOT ON
WITH ROLLBACK IMMEDIATE;
```

After this, sessions running at the default READ COMMITTED level no longer take shared locks on reads. They read committed versions from tempdb instead. Writers still serialize against each other via X locks. Monitor tempdb growth after enabling.

**Fix 4 — Use SNAPSHOT isolation for long-running reads.** A reporting query that runs for ten minutes under SERIALIZABLE or even REPEATABLE READ will block writers and be blocked by writers for its entire duration. Move it to SNAPSHOT:

```sql
-- Per-session; requires database-level enablement first
ALTER DATABASE YourDatabaseName SET ALLOW_SNAPSHOT_ISOLATION ON;

-- In the reporting session:
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;
BEGIN TRAN;
-- ... long read queries here; see committed data as of BEGIN TRAN
COMMIT;
```

### Step 6: Verify the Fix

Re-run Steps 2 and 3 with the fix in place. Confirm:
- No blocking (or reduced wait time below an acceptable threshold).
- No deadlock error 1205.
- Query results are correct (no phantom balances, no lost updates).
- Check tempdb growth via `sys.dm_db_file_space_usage` if you enabled RCSI.

---

## Produce the Artifact

Below is a complete blocking and deadlock lab script. Run it on a dev instance to produce a deadlock graph, then annotate each section with what you observed.

```sql
-- ============================================================
-- L08 LAB: Blocking and Deadlock Reproduction + Resolution
-- ============================================================
-- Prerequisites: a test database; run as two separate SSMS tabs.

-- SETUP (run once)
USE YourTestDB;
GO

DROP TABLE IF EXISTS dbo.Account;
CREATE TABLE dbo.Account (
    AccountId   INT           PRIMARY KEY CLUSTERED,
    HolderName  NVARCHAR(100) NOT NULL,
    Balance     DECIMAL(18,2) NOT NULL CHECK (Balance >= 0)
);
INSERT INTO dbo.Account VALUES
    (1, 'Alice',   5000.00),
    (2, 'Bob',     3000.00),
    (3, 'Charlie', 1500.00);
GO

-- ============================================================
-- PART 1: BLOCKING DEMO
-- ============================================================

-- === TAB A: Begin a transaction but do not commit ===
BEGIN TRAN;
UPDATE dbo.Account SET Balance = Balance - 500 WHERE AccountId = 1;
-- STOP HERE. Switch to Tab B.

-- === TAB B: This SELECT blocks under READ COMMITTED ===
-- (Run this; it will hang until Tab A commits)
SELECT AccountId, HolderName, Balance FROM dbo.Account WHERE AccountId = 1;

-- === TAB C: Observe the block ===
SELECT
    r.session_id          AS blocked_spid,
    r.blocking_session_id AS blocker_spid,
    r.wait_type,
    r.wait_time / 1000.0  AS wait_sec,
    SUBSTRING(t.text, 1, 200) AS blocked_sql
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.blocking_session_id <> 0;

-- === TAB A: Commit to unblock Tab B ===
COMMIT;

-- ============================================================
-- PART 2: DEADLOCK DEMO
-- ============================================================

-- === TAB A ===
BEGIN TRAN;
UPDATE dbo.Account SET Balance = Balance - 100 WHERE AccountId = 1;
-- Pause: switch to Tab B and run its first statement, then come back.
UPDATE dbo.Account SET Balance = Balance + 100 WHERE AccountId = 2;
-- One of the two tabs will receive error 1205. Note which one.

-- === TAB B ===
BEGIN TRAN;
UPDATE dbo.Account SET Balance = Balance - 50  WHERE AccountId = 2;
-- Pause: switch to Tab A and run its second statement, then run this:
UPDATE dbo.Account SET Balance = Balance + 50  WHERE AccountId = 1;

-- ============================================================
-- PART 3: CAPTURE THE DEADLOCK GRAPH
-- ============================================================
SELECT
    xdr.value('@timestamp', 'datetime2')  AS deadlock_time,
    xdr.query('.')                        AS deadlock_xml
FROM (
    SELECT CAST(target_data AS XML) AS target_data
    FROM sys.dm_xe_session_targets t
    JOIN sys.dm_xe_sessions s ON s.address = t.event_session_address
    WHERE s.name = 'system_health'
      AND t.target_name = 'ring_buffer'
) AS rb
CROSS APPLY target_data.nodes('//RingBufferTarget/event[@name="xml_deadlock_report"]') AS xe(xdr)
ORDER BY deadlock_time DESC;

-- Click the XML link in SSMS to view the graph.
-- ANNOTATION TASK:
--   1. Which session was the victim? Why (cost heuristic)?
--   2. What resource (key/page/table) was the contention point?
--   3. What statements were each session running?

-- ============================================================
-- PART 4: RESOLVE WITH CONSISTENT ORDER
-- ============================================================
CREATE OR ALTER PROCEDURE dbo.Transfer
    @FromId INT, @ToId INT, @Amount DECIMAL(18,2)
AS
BEGIN
    SET NOCOUNT ON;
    BEGIN TRAN;
    BEGIN TRY
        -- Always update lower AccountId first to impose consistent lock ordering
        IF @FromId < @ToId
        BEGIN
            UPDATE dbo.Account SET Balance = Balance - @Amount WHERE AccountId = @FromId;
            UPDATE dbo.Account SET Balance = Balance + @Amount WHERE AccountId = @ToId;
        END
        ELSE
        BEGIN
            UPDATE dbo.Account SET Balance = Balance + @Amount WHERE AccountId = @ToId;
            UPDATE dbo.Account SET Balance = Balance - @Amount WHERE AccountId = @FromId;
        END
        COMMIT TRAN;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0 ROLLBACK TRAN;
        THROW;
    END CATCH;
END;
GO

-- Re-run the deadlock scenario using the proc instead.
-- Tabs A and B both call dbo.Transfer simultaneously:
-- Tab A: EXEC dbo.Transfer @FromId=1, @ToId=2, @Amount=100;
-- Tab B: EXEC dbo.Transfer @FromId=2, @ToId=1, @Amount=50;
-- No deadlock should occur.

-- ============================================================
-- PART 5: ENABLE RCSI AND OBSERVE READER BEHAVIOR
-- ============================================================

-- Check current state:
SELECT name, is_read_committed_snapshot_on, snapshot_isolation_state_desc
FROM sys.databases
WHERE name = DB_NAME();

-- Enable RCSI (requires single-user or ROLLBACK IMMEDIATE):
-- ALTER DATABASE YourTestDB SET READ_COMMITTED_SNAPSHOT ON WITH ROLLBACK IMMEDIATE;

-- After enabling, re-run the blocking demo from Part 1.
-- Tab B's SELECT should return immediately (reads from version store)
-- even while Tab A's transaction is still open.

-- Monitor version store:
SELECT
    database_id,
    reserved_page_count * 8.0 / 1024 AS version_store_mb
FROM sys.dm_tran_version_store_space_usage;
```

---

## Pitfalls

### Pitfall 1: Leaving Transactions Open in Application Code

A common pattern in application code: open a connection, begin a transaction, call the database, handle the result — but forget to commit or roll back on every code path (especially in exception handlers). The transaction stays open indefinitely. It holds locks. Everything touching those rows eventually blocks.

**Fix**: use `try/finally` or equivalent in your language to guarantee `COMMIT` or `ROLLBACK` is called. In T-SQL stored procedures, always pair `BEGIN TRAN` with a `BEGIN TRY / BEGIN CATCH` that rolls back on failure.

### Pitfall 2: Mixing RCSI with Long SNAPSHOT Transactions

RCSI eliminates read-locking beautifully, but if you also have long-running SNAPSHOT transactions running concurrently with a high-volume write workload, the version store in tempdb grows without bound until those transactions close. The version cleanup thread cannot reclaim versions needed by the oldest open snapshot.

**Fix**: monitor `sys.dm_tran_active_snapshot_database_transactions` for transactions that have been open for an unexpectedly long time. Set application query timeouts so runaway sessions are killed before they starve tempdb.

### Pitfall 3: WITH (NOLOCK) as a "Performance Fix"

Teams reach for `WITH (NOLOCK)` / `READ UNCOMMITTED` because it eliminates blocking and "makes queries faster." It does — by reading uncommitted, potentially inconsistent data. You can read a row mid-INSERT that gets rolled back, see a row twice because a page split moved it during your scan, or miss a row for the same reason.

**Fix**: enable RCSI instead. Readers get non-blocking reads of committed data. The correctness guarantee is identical to READ COMMITTED, not degraded. `WITH (NOLOCK)` should be reserved for truly approximate workloads (e.g., "how many rows are in this table, roughly?").

### Pitfall 4: Lock Escalation Surprises

A batch UPDATE of 50,000 rows takes row-level X locks. Once it accumulates enough locks, SQL Server escalates to a table-level X lock. Any concurrent reader or writer against that table blocks for the duration of the batch.

**Fix**: break large batch operations into smaller chunks:

```sql
-- Instead of: UPDATE dbo.BigTable SET Col = 1 WHERE condition;
-- Do this in a loop:
DECLARE @rows INT = 1;
WHILE @rows > 0
BEGIN
    UPDATE TOP (2000) dbo.BigTable
    SET Col = 1
    WHERE condition AND Col <> 1;
    SET @rows = @@ROWCOUNT;
    WAITFOR DELAY '00:00:00.100';  -- brief breathing room for other sessions
END;
```

The brief delay between batches gives other sessions a window to run and keeps the lock count well below the escalation threshold.

### Pitfall 5: Assuming SELECT Never Blocks

Under default READ COMMITTED, a SELECT takes and immediately releases a shared lock. But under REPEATABLE READ or SERIALIZABLE it holds shared locks. And a SELECT that causes a table scan can take many locks. A SELECT can also be blocked by an X lock on a row it needs.

**Fix**: know your isolation level. `SELECT @@ISOLATION_LEVEL` does not exist; use:

```sql
DBCC USEROPTIONS;  -- shows current isolation level for your session
```

Or query `sys.dm_exec_sessions` for other sessions' isolation levels.

### Pitfall 6: Diagnosing Blocking from the Wrong Seat

Developers often look at the blocked session (the waiting one) and try to tune its query. The root cause is always in the **blocking session** — the one holding the lock — and specifically in why it is holding that lock for so long (uncommitted transaction, long-running query, deadlock in another chain).

**Fix**: always identify the head of the blocking chain first. Walk `sys.dm_exec_requests.blocking_session_id` recursively up to the session with `blocking_session_id = 0` — that is your actual problem.

### Pitfall 7: Deadlock Priority Misuse

`SET DEADLOCK_PRIORITY LOW` makes your session always be chosen as the victim. Developers add this to "fix" deadlocks by ensuring their session is sacrificed. But this means the session may be killed repeatedly without making progress, and the deadlock itself is not fixed — it just has a designated loser.

**Fix**: treat `SET DEADLOCK_PRIORITY` as a last resort for sessions that can safely retry (e.g., a batch job with retry logic). Fix the actual deadlock with consistent lock ordering, shorter transactions, or RCSI.

---

## Terms Used

**ACID**: Atomicity, Consistency, Isolation, Durability — the four guarantees of a transaction.

**Autocommit**: SQL Server's default mode where each statement is an implicit single-statement transaction.

**Blocking**: A condition where one session must wait for another session to release a lock before it can proceed. Expected behavior; becomes a problem when chains are long or waits are excessive.

**Deadlock**: A cycle of sessions where each holds a lock the next one needs. SQL Server detects and resolves by killing one session (the victim).

**Deadlock graph**: An XML or visual diagram produced by SQL Server documenting the resources and sessions involved in a deadlock. Captured automatically by the `system_health` extended event session.

**Deadlock victim**: The session SQL Server chooses to roll back to break a deadlock cycle. Chosen by lowest transaction cost by default; overridable with `SET DEADLOCK_PRIORITY`.

**Dirty read**: Reading uncommitted data written by another transaction that may subsequently roll back.

**Exclusive lock (X)**: A lock held by a writing session; incompatible with all other lock types.

**Intent lock (IS/IU/IX)**: A coarse-grained lock placed on parent objects (table, partition, page) to signal intent to lock at a finer granularity below.

**Isolation level**: The setting that controls which concurrency phenomena a transaction is allowed to experience and what locking behavior SQL Server uses to enforce it.

**Key-range lock**: A lock used under SERIALIZABLE that covers not only existing index keys but the gaps between them, preventing phantom inserts.

**Lock escalation**: SQL Server's automatic promotion of many fine-grained locks to a single coarse-grained (usually table-level) lock to reduce Lock Manager memory pressure.

**Lost update**: Two sessions read the same value, compute a new value, and both write back — the second write silently overwrites the first.

**Non-repeatable read**: Reading the same row twice within one transaction and getting different values because another session committed a change between the two reads.

**Phantom read**: A range query executed twice within one transaction returns different rows because another session inserted (or deleted) qualifying rows between the two executions.

**READ COMMITTED**: The SQL Server default isolation level. Takes shared locks on reads but releases them immediately. Prevents dirty reads; allows non-repeatable reads.

**READ COMMITTED SNAPSHOT ISOLATION (RCSI)**: A database-level setting that replaces shared read locks with row-versioning reads from tempdb. Readers never block writers; writers never block readers.

**REPEATABLE READ**: Holds shared locks on read rows until end of transaction. Prevents dirty and non-repeatable reads; allows phantoms.

**SERIALIZABLE**: The strictest pessimistic isolation level. Uses key-range locks to prevent all four concurrency phenomena. Maximum blocking potential.

**Shared lock (S)**: A lock taken for reads under pessimistic isolation. Multiple sessions can hold S locks on the same resource simultaneously. Incompatible with X.

**SNAPSHOT isolation**: A per-session optimistic isolation level. Each transaction sees a consistent point-in-time snapshot from `BEGIN TRAN`. No shared read locks. Update conflicts detected at write time.

**Tempdb version store**: A region of tempdb where SQL Server stores old row versions for RCSI and SNAPSHOT isolation. Grows with write volume and long-running snapshot transactions.

**Update lock (U)**: An intermediate lock mode acquired before escalating to X, preventing the double-S-to-X deadlock pattern.

**Version store**: See tempdb version store.

**Wait type**: A string code (e.g., `LCK_M_S`, `LCK_M_X`) visible in `sys.dm_exec_requests` describing what resource and lock mode a blocked session is waiting for.

---

## Going Deeper

**Immediate next topics:**

- **Extended Events for lock monitoring**: Beyond `system_health`, build a custom XE session that captures `lock_acquired`, `lock_released`, and `deadlock_graph` events filtered to your database. This gives you a live trace without the overhead of SQL Profiler.
- **`sys.dm_os_wait_stats` and wait-based tuning**: Blocking is visible at the query level, but wait statistics aggregate the entire server's wait experience. The next lesson (L09) opens with wait stats as the primary signal for where a system is hurting.
- **Optimistic concurrency in application design**: Application-level optimistic concurrency (e.g., a `rowversion` / `timestamp` column checked on UPDATE) can replace database-level isolation in some designs, pushing conflict detection into the application while reducing lock scope.
- **`sys.dm_tran_locks`**: Real-time view of all currently held locks — useful for live debugging but too volatile for historical analysis. Pair it with `sys.dm_exec_requests` for a complete picture.

**Bridge to L09**: You now understand how individual queries acquire and release locks and why those decisions affect concurrency. The next rung zooms out from individual queries to the whole system: wait statistics let SQL Server tell you, in aggregate, where it is spending time waiting — and that broader signal is the starting point for performance tuning at scale.
