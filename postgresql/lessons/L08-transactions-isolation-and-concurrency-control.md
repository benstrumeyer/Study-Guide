# Transactions, Isolation, and Concurrency Control
> **The correctness rung**: Isolation levels are not a dial you turn up for "more safety" — each level makes a specific contract about which anomalies it prevents, and Postgres's Repeatable Read still lets write skew slip through.

**Tier:** Advanced  ·  **Lesson handle:** Construct two concurrent transactions that produce a write-skew anomaly under Repeatable Read, then show Serializable detects and aborts one with a serialization failure — and write the application-side retry loop that makes Serializable usable in production.

---

## Intuition

Imagine a hospital scheduling system. Two doctors are both on call. A business rule says: at least one doctor must always be on call. Doctor A opens their shift, sees Doctor B is on call, and thinks "I can safely sign off." Doctor B opens their shift simultaneously, sees Doctor A is on call, and thinks the same thing. Both commit. Now neither doctor is on call. No one lied. No one read stale data. Both read exactly what was there at the moment they looked. And yet the system is now in an invalid state.

This is **write skew**. It is not a bug in your query. It is not a bug in your index. It is a fundamental consequence of how snapshot isolation works: each transaction gets a consistent view of the world as it was when it started, makes a decision based on that view, and then writes — without knowing that another transaction made the same kind of decision concurrently and that the combined effect of both writes violates an invariant neither write violated alone.

The mental model to carry: **isolation is not about data freshness; it is about which logical anomalies are ruled out by construction.** The SQL standard defines four isolation levels, each making a progressively stronger promise. Postgres implements three of them, but the implementation is not what most people expect — and the gap between "Repeatable Read" as specified and "Repeatable Read as Postgres delivers it" is the exact gap where write skew lives.

The other piece of intuition worth carrying: **locking and isolation are different mechanisms solving overlapping problems.** Isolation levels work through visibility rules (MVCC snapshots). Explicit locks work through blocking. Understanding when to reach for each — and when using one substitutes for the other — is the practical payoff of this lesson.

```mermaid
sequenceDiagram
    participant A as Session A
    participant DB as on_call table
    participant B as Session B
    A->>DB: SELECT on_call rows, sees Anya and Ben both on call
    B->>DB: SELECT on_call rows, sees Anya and Ben both on call
    A->>DB: UPDATE Anya off call, COMMIT
    B->>DB: UPDATE Ben off call, COMMIT
    Note over DB: Invariant violated, zero doctors on call
```
*Two Repeatable-Read transactions each read a safe snapshot, then commit writes that jointly break an invariant neither write violated alone.*

---

## What's Actually Happening

### ACID, briefly

Every transaction in Postgres gives you four guarantees when it commits successfully:

- **Atomicity**: either all changes in the transaction are visible, or none are. A crash mid-transaction rolls everything back.
- **Consistency**: the database moves from one valid state to another. Constraints are checked at commit (or at statement end for NOT DEFERRABLE constraints).
- **Isolation**: concurrent transactions behave as if they ran serially — to whatever degree the chosen isolation level specifies.
- **Durability**: a committed transaction survives crashes. The WAL (write-ahead log, covered in L07 context) ensures this.

Isolation is where the subtlety lives, because "as if serial" is expensive to enforce strictly, and the SQL standard offers a menu of partial guarantees.

### The four SQL isolation levels and their anomaly contracts

The SQL standard defines isolation levels by which **anomalies** they prevent:

| Anomaly | Description |
|---|---|
| **Dirty read** | Reading uncommitted data from another transaction |
| **Non-repeatable read** | Re-reading a row and seeing a different value because another transaction committed between reads |
| **Phantom read** | Re-running a query and seeing new rows because another transaction inserted and committed |
| **Write skew** | Two transactions each read a shared condition, each decide it is safe to write, and the combined writes violate the condition |
| **Lost update** | Two transactions both read a value, both compute a new value based on it, and the second overwrite destroys the first's work |

| Level | Dirty Read | Non-repeatable Read | Phantom | Write Skew |
|---|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Prevented* | Possible* |
| Serializable | Prevented | Prevented | Prevented | Prevented |

*The asterisks for Postgres's Repeatable Read are important: because Postgres uses snapshot isolation (MVCC), phantoms are also prevented — you always see the same snapshot. But write skew is **not** prevented. The standard's definition of Repeatable Read doesn't actually require preventing write skew, and Postgres's snapshot-isolation-based implementation prevents phantoms as a side effect but leaves write skew open.

### What Postgres actually implements

**Read Committed** (the default): Each statement gets a fresh snapshot. If another transaction commits between your two SELECT statements, the second statement sees the new data. This means non-repeatable reads can happen. For most OLTP workloads, this is fine. For anything where a transaction must reason about a consistent view across multiple statements, it is not.

**Repeatable Read**: The entire transaction sees a single snapshot taken at the start of the first statement after `BEGIN`. Re-reading the same row always returns the same value. Phantom rows don't appear. But write skew is still possible, because the transaction can base a write decision on a read of rows it does not itself intend to modify. Those rows can change under it without triggering a conflict.

**Serializable**: Postgres uses **Serializable Snapshot Isolation (SSI)**, introduced in PostgreSQL 9.1. SSI tracks read/write dependencies between transactions at runtime. If it detects a dangerous cycle — a pattern of dependencies that could only arise if the transactions were not running serially — it aborts one of them with `ERROR: could not serialize access due to read/write dependencies among transactions`. This is a **serialization failure**, and the correct response is to retry the transaction. SSI imposes measurable overhead, but it is far less than the overhead of traditional lock-based serializability, which would require predicate locks that block rather than detect and abort.

**Read Uncommitted**: Postgres accepts the syntax but internally promotes it to Read Committed. Dirty reads are never possible in Postgres, regardless of the isolation level specified.

### MVCC: the engine underneath

Multi-Version Concurrency Control (covered in L07) is the mechanism that makes all of this work without readers blocking writers. Every row version carries `xmin` (the transaction that created it) and `xmax` (the transaction that deleted or updated it). A snapshot is a list of transaction IDs that were in-progress or not yet started when the snapshot was taken. A row is visible to a snapshot if `xmin` committed before the snapshot and `xmax` is either not set or committed after the snapshot (or belongs to a transaction the snapshot considers invisible).

Read Committed takes a new snapshot per statement. Repeatable Read takes one snapshot at the beginning of the transaction and holds it. Serializable adds SSI's read/write dependency tracking on top of that same snapshot mechanism.

### Explicit locking

When MVCC's visibility rules are not strong enough, Postgres offers explicit row-level locks:

**`SELECT ... FOR UPDATE`**: Acquires an exclusive lock on each returned row. Other transactions attempting `FOR UPDATE` or `FOR SHARE` on the same rows will block until the first transaction commits or rolls back. Crucially, if another transaction has already locked those rows, `FOR UPDATE` blocks — so it can be used to serialize the read-then-write pattern that causes write skew, without using Serializable isolation.

**`SELECT ... FOR SHARE`**: Acquires a shared lock. Multiple transactions can hold `FOR SHARE` simultaneously. A transaction wanting `FOR UPDATE` on those rows must wait. Useful when you want to prevent deletion or update of a row you are basing a decision on, but you are willing to let other readers proceed.

**`FOR UPDATE NOWAIT`**: Fails immediately with `ERROR: could not obtain lock on row` rather than blocking. Useful when blocking is unacceptable and you want to surface the conflict to the application.

**`FOR UPDATE SKIP LOCKED`**: Skips rows that are already locked instead of waiting. The classic use case is a work queue: multiple workers can each grab a different unlocked job row without blocking each other.

**Table-level locks** (`LOCK TABLE ... IN EXCLUSIVE MODE`, etc.) are rarely needed in application code. They exist for DDL operations and for cases where you genuinely need to prevent all concurrent access to a table.

**Advisory locks**: Postgres provides application-defined locks that live outside the row/table system entirely. `pg_advisory_lock(bigint)` acquires a session-level lock on a 64-bit integer you choose. `pg_advisory_xact_lock(bigint)` acquires it only for the duration of the current transaction. Advisory locks are useful for application-level mutual exclusion (e.g., "only one process at a time runs the nightly rollup") where you want the database to coordinate without locking real data.

### Deadlocks

Two transactions can deadlock when each holds a lock the other wants. Postgres detects this and aborts one of the transactions with `ERROR: deadlock detected`. The aborted transaction's lock is released, and the other can proceed. The aborted transaction must be retried.

Deadlocks are not random bad luck — they are almost always caused by transactions acquiring locks in inconsistent orders. The fix is to standardize lock acquisition order across the application. If Transaction A always locks rows in (user_id, account_id) order and Transaction B does the same, they cannot deadlock. If A locks account first and B locks user first, they can.

---

## The Workflow (copy this)

This is the hands-on procedure. Run each block in a separate `psql` session (open two terminal windows). Comments label which session each command belongs to.

### Setup

```sql
-- Run this once in either session
CREATE TABLE on_call (
    doctor_id   int PRIMARY KEY,
    name        text NOT NULL,
    is_on_call  boolean NOT NULL DEFAULT false
);

INSERT INTO on_call VALUES
    (1, 'Dr. Anya Patel',   true),
    (2, 'Dr. Ben Okafor',   true);

-- Business rule: at least one doctor must always be on call.
-- We will enforce this at the application layer in this demo
-- (a real system might use a constraint trigger or serializable transactions).
```

### Step 1: Reproduce write skew under Repeatable Read

Open two psql sessions. Run the commands in the order shown — the interleaving is what creates the anomaly.

```sql
-- SESSION A
BEGIN ISOLATION LEVEL REPEATABLE READ;

-- A sees both doctors on call
SELECT * FROM on_call WHERE is_on_call = true;
-- Returns: Dr. Anya Patel (true), Dr. Ben Okafor (true)
-- A decides: "Two doctors on call, safe to sign off."
```

```sql
-- SESSION B (while A's transaction is open)
BEGIN ISOLATION LEVEL REPEATABLE READ;

-- B also sees both doctors on call (same snapshot era)
SELECT * FROM on_call WHERE is_on_call = true;
-- Returns: Dr. Anya Patel (true), Dr. Ben Okafor (true)
-- B decides: "Two doctors on call, safe to sign off."
```

```sql
-- SESSION A
-- A signs off
UPDATE on_call SET is_on_call = false WHERE doctor_id = 1;
COMMIT;
-- Succeeds. Dr. Patel is now off call.
```

```sql
-- SESSION B
-- B signs off (B's snapshot still shows Patel as on call — B never re-read)
UPDATE on_call SET is_on_call = false WHERE doctor_id = 2;
COMMIT;
-- Also succeeds. Now NO doctor is on call. Invariant violated.
```

```sql
-- Confirm the damage
SELECT * FROM on_call;
-- Both rows show is_on_call = false. Write skew achieved.
```

Reset:
```sql
UPDATE on_call SET is_on_call = true WHERE doctor_id IN (1, 2);
```

### Step 2: Serializable catches it

```sql
-- SESSION A
BEGIN ISOLATION LEVEL SERIALIZABLE;

SELECT * FROM on_call WHERE is_on_call = true;
-- Returns both doctors
```

```sql
-- SESSION B
BEGIN ISOLATION LEVEL SERIALIZABLE;

SELECT * FROM on_call WHERE is_on_call = true;
-- Returns both doctors
```

```sql
-- SESSION A
UPDATE on_call SET is_on_call = false WHERE doctor_id = 1;
COMMIT;
-- Succeeds.
```

```sql
-- SESSION B
UPDATE on_call SET is_on_call = false WHERE doctor_id = 2;
COMMIT;
-- ERROR:  could not serialize access due to read/write dependencies among transactions
-- DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
-- HINT:  The transaction might succeed if retried.
```

Session B's transaction was aborted by SSI. The invariant is intact. The hint is important: **the correct response is always to retry**.

Reset again:
```sql
UPDATE on_call SET is_on_call = true WHERE doctor_id IN (1, 2);
```

### Step 3: Explicit locking as an alternative (Repeatable Read)

If you cannot use Serializable (e.g., legacy app, performance constraints), you can fix write skew by locking the rows that your decision depends on:

```sql
-- SESSION A
BEGIN ISOLATION LEVEL REPEATABLE READ;

-- Lock the rows we're reading as part of our decision
SELECT * FROM on_call WHERE is_on_call = true FOR UPDATE;
```

```sql
-- SESSION B
BEGIN ISOLATION LEVEL REPEATABLE READ;

-- This blocks — A holds the lock
SELECT * FROM on_call WHERE is_on_call = true FOR UPDATE;
-- (waits)
```

```sql
-- SESSION A
UPDATE on_call SET is_on_call = false WHERE doctor_id = 1;
COMMIT;
-- Succeeds. A releases the lock.
```

```sql
-- SESSION B (now unblocked)
-- B re-reads and sees A's committed change (FOR UPDATE re-reads at latest committed data
-- even under Repeatable Read, because it acquires a lock on the current version)
-- B sees only one doctor on call — it must NOT sign off (application checks the count)
-- B's application code sees count=1, aborts the business operation, not the transaction:
ROLLBACK;
```

This approach works but puts the correctness burden on the application — every code path that reads before writing must use `FOR UPDATE`. Serializable is safer because it does not require you to enumerate which rows are "decision rows."

---

## Produce the Artifact

### Application-side retry loop (Python, using psycopg)

The serialization failure retry loop is the concrete deliverable. Any application using Serializable isolation must have one. Here is a production-quality version with clear structure:

```python
import psycopg
import logging
from psycopg import errors as pg_errors

logger = logging.getLogger(__name__)

MAX_RETRIES = 5

def run_serializable(conn_string: str, operation, *args, **kwargs):
    """
    Execute `operation(cursor, *args, **kwargs)` inside a SERIALIZABLE transaction.
    Retries automatically on serialization failure up to MAX_RETRIES times.

    `operation` should:
      - Accept a cursor as its first argument.
      - Perform all reads and writes for one logical unit of work.
      - NOT commit or rollback — that is handled here.
      - Raise an exception (other than SerializationFailure) to signal a
        business-logic error; the transaction will be rolled back and the
        exception re-raised without retry.
    """
    for attempt in range(1, MAX_RETRIES + 1):
        try:
            with psycopg.connect(conn_string) as conn:
                conn.autocommit = False
                conn.execute("SET TRANSACTION ISOLATION LEVEL SERIALIZABLE")

                with conn.cursor() as cur:
                    result = operation(cur, *args, **kwargs)

                conn.commit()
                return result

        except pg_errors.SerializationFailure as e:
            # 40001 = serialization_failure (includes could not serialize access)
            # 40P01 = deadlock_detected
            logger.warning(
                "Serialization failure on attempt %d/%d: %s",
                attempt, MAX_RETRIES, e
            )
            if attempt == MAX_RETRIES:
                raise RuntimeError(
                    f"Transaction failed after {MAX_RETRIES} attempts"
                ) from e
            # Brief back-off before retrying; exponential with cap is common
            # in practice but kept simple here for readability.
            continue

        except Exception:
            # Business logic error or unexpected DB error — do not retry
            raise


# Example operation: sign a doctor off call only if doing so leaves >= 1 on call.
def sign_off(cur, doctor_id: int):
    cur.execute(
        "SELECT COUNT(*) FROM on_call WHERE is_on_call = true"
    )
    (count,) = cur.fetchone()

    if count <= 1:
        raise ValueError("Cannot sign off: would leave no doctor on call")

    cur.execute(
        "UPDATE on_call SET is_on_call = false WHERE doctor_id = %s",
        (doctor_id,)
    )


# Caller:
try:
    run_serializable("host=localhost dbname=mydb user=app", sign_off, doctor_id=1)
    print("Signed off successfully")
except ValueError as e:
    print(f"Business rule prevented sign-off: {e}")
except RuntimeError as e:
    print(f"System error: {e}")
    # alert / circuit-break / escalate
```

Key design decisions worth noting in a code review:

1. **A new connection per retry** — this ensures there is no state left over from the failed transaction. Some connection pool libraries can hand out a connection that was in a failed state if not careful.
2. **Retry only on serialization failure** — business logic errors (like `ValueError`) are not retriable. Only Postgres error code `40001` (serialization failure) and `40P01` (deadlock) should trigger a retry.
3. **The operation is idempotent with respect to the invariant** — `sign_off` re-reads the count every time it runs. This is correct because under Serializable, the read is part of the serializable unit.
4. **Back-off** — in high-contention scenarios, immediate retry can cause a thundering herd. A small random jitter or exponential back-off is worth adding for production systems under load.

### Deadlock avoidance pattern

```sql
-- If your application locks multiple rows, always do it in a canonical order.
-- BAD (can deadlock if another session does the opposite order):
SELECT * FROM accounts WHERE id = 200 FOR UPDATE;
SELECT * FROM accounts WHERE id = 100 FOR UPDATE;

-- GOOD (consistent ascending order — deadlock impossible with symmetric lock order):
SELECT * FROM accounts WHERE id IN (100, 200) ORDER BY id FOR UPDATE;
```

### Advisory lock pattern

```sql
-- Acquire an advisory lock for the duration of a transaction.
-- Useful for coordinating application-level exclusion (e.g., nightly batch).
BEGIN;
SELECT pg_advisory_xact_lock(42);  -- 42 is your chosen application lock key
-- ... do the work ...
COMMIT;  -- lock released automatically

-- Non-blocking variant (returns false if lock is not available):
SELECT pg_try_advisory_xact_lock(42);
```

---

## Pitfalls

### 1. Assuming Repeatable Read prevents write skew

**Mistake**: Using `REPEATABLE READ` because it "sounds safe" and assuming it prevents all concurrency anomalies.

**Reality**: Repeatable Read in Postgres is snapshot isolation. It prevents dirty reads, non-repeatable reads, and phantom reads. It does not prevent write skew. The doctor scenario in this lesson is a real class of production bugs. Banking balance checks, inventory reservations, and quota enforcement are all vulnerable.

**Fix**: If your transaction reads a condition and writes based on it, and another concurrent transaction could read the same condition and write based on it, you either need Serializable isolation or explicit `FOR UPDATE` locks on the rows your decision depends on.

---

### 2. Forgetting to retry on serialization failure

**Mistake**: Using `SERIALIZABLE` but treating `ERROR: could not serialize access` as a fatal error — logging it, alerting, and never retrying.

**Reality**: Serialization failures are expected, normal events under Serializable isolation. They are not bugs; they are the mechanism working correctly. An application that does not retry them defeats the purpose of using Serializable.

**Fix**: Wrap every Serializable transaction in a retry loop. The hint in Postgres's error message says it explicitly: "The transaction might succeed if retried." Trust the hint.

---

### 3. Retrying the wrong things

**Mistake**: Retrying the entire HTTP request, not just the database transaction, when a serialization failure occurs. This can repeat side effects (sending emails, charging cards) that already ran in the failed attempt.

**Reality**: The database transaction rolled back, so no database change persisted — but any non-transactional side effect in your application code did happen.

**Fix**: Design the retry boundary carefully. Only the database work should be inside the retry loop. Side effects that must not repeat (external API calls, emails) should run after a successful commit, not inside the transaction.

---

### 4. Holding transactions open too long

**Mistake**: Opening a transaction, doing some computation (or waiting for user input), and then writing. Long-running transactions under Serializable isolation hold SSI state open for longer, increase the chance of serialization failures for other transactions, and under any isolation level, delay vacuum (L07).

**Reality**: Transaction duration directly affects contention. A transaction open for 30 seconds is not just holding locks — under MVCC it is also pinning old row versions.

**Fix**: Do all computation before opening the transaction. Open the transaction, do the reads, do the writes, commit. Keep the gap between BEGIN and COMMIT as short as possible.

---

### 5. Using `SELECT FOR UPDATE` on unindexed predicates

**Mistake**: Writing `SELECT * FROM orders WHERE status = 'pending' FOR UPDATE` without an index on `status`, then wondering why everything is slow under concurrency.

**Reality**: `FOR UPDATE` without an index causes a sequential scan, and every row encountered during the scan may be locked (or at least checked for visibility). Under high concurrency this creates a bottleneck that has nothing to do with the rows you actually care about.

**Fix**: Ensure predicates in `FOR UPDATE` queries are indexed. Use `FOR UPDATE SKIP LOCKED` for queue-style workloads where locking the entire result set is never the intent.

---

### 6. Deadlock panic

**Mistake**: Treating a deadlock as a serious system error requiring alerting and investigation every time it occurs.

**Reality**: Occasional deadlocks are expected in concurrent systems. Postgres detects and resolves them automatically. The aborted transaction should be retried (same retry loop as for serialization failures — `40P01` is the SQLSTATE).

**Fix**: Log deadlocks at warning level, not error. Retry automatically. If deadlocks are *frequent*, investigate lock order — that is a code problem worth fixing. But a deadlock once an hour is not a crisis.

---

### 7. Conflating `READ COMMITTED` with "safe for all applications"

**Mistake**: Accepting the default (`READ COMMITTED`) without thinking about it, because "it works most of the time."

**Reality**: Read Committed is safe for simple single-statement operations. It is dangerous for transactions that read, compute, and write — because the read can see different data than another statement in the same transaction saw, and the write can overwrite changes made after the read.

**Fix**: Be explicit about your isolation level. If you are writing `BEGIN; SELECT; UPDATE; COMMIT` patterns, decide consciously which level you need and document why.

---

## Terms Used

**ACID**: The four properties — Atomicity, Consistency, Isolation, Durability — that a database transaction guarantees when it commits successfully.

**Anomaly**: A concurrency behavior that would not occur if transactions ran one at a time. The SQL standard defines specific anomalies and specifies which isolation levels prevent them.

**Dirty read**: Reading data written by a transaction that has not yet committed. Not possible in Postgres at any isolation level.

**Non-repeatable read**: Reading the same row twice in one transaction and seeing different values, because another transaction committed a change between the two reads.

**Phantom read**: Re-running a query in one transaction and seeing rows that were not there before, because another transaction inserted and committed rows matching the predicate.

**Write skew**: Two concurrent transactions each read a shared condition, each decide a write is safe based on that condition, and the combined writes leave the database in a state that violates an invariant neither write violated independently. Occurs under Repeatable Read (snapshot isolation); prevented by Serializable.

**Lost update**: Two transactions both read a value, compute a new value from it, and write — the second write overwrites the first's work as if it never happened.

**Snapshot isolation**: An MVCC-based isolation implementation where each transaction sees a consistent snapshot taken at a fixed point in time. Postgres's Repeatable Read is snapshot isolation. It prevents phantoms as a side effect but does not prevent write skew.

**Serializable Snapshot Isolation (SSI)**: Postgres's implementation of Serializable isolation. It extends snapshot isolation with runtime dependency tracking to detect and abort transactions that form a dangerous read/write cycle. Introduced in PostgreSQL 9.1.

**Serialization failure**: The error (SQLSTATE `40001`) Postgres raises when SSI detects a dangerous dependency cycle and aborts a transaction to maintain serializability. The correct response is to retry the transaction.

**`SELECT FOR UPDATE`**: A row-locking clause that acquires an exclusive lock on each returned row. Subsequent `FOR UPDATE` or `FOR SHARE` attempts on the same rows block until the lock is released.

**`SELECT FOR SHARE`**: Acquires a shared lock on returned rows. Multiple transactions can hold shared locks simultaneously; exclusive locks must wait.

**`SKIP LOCKED`**: Modifier for `FOR UPDATE`/`FOR SHARE` that makes the query skip rows already locked by other transactions rather than waiting. Used in queue-style workloads.

**NOWAIT**: Modifier for `FOR UPDATE`/`FOR SHARE` that raises an error immediately if any row cannot be locked, rather than blocking.

**Advisory lock**: An application-defined lock keyed on a 64-bit integer, managed by Postgres but with no connection to any real row or table. Used for application-level mutual exclusion.

**Deadlock**: A situation where two or more transactions each hold a lock that another needs, creating a circular wait. Postgres detects deadlocks and aborts one of the involved transactions with SQLSTATE `40P01`.

**Read Committed**: Postgres's default isolation level. Each statement in the transaction gets a fresh snapshot. Non-repeatable reads and phantoms are possible.

**Repeatable Read**: Postgres's snapshot isolation level. The transaction holds one snapshot for its lifetime. Non-repeatable reads and phantoms are prevented. Write skew is not.

**Serializable**: Postgres's strongest isolation level, implemented via SSI. All four standard anomalies — including write skew — are prevented. Serialization failures may occur and must be retried.

**MVCC (Multi-Version Concurrency Control)**: The mechanism by which Postgres stores multiple versions of each row (identified by `xmin`/`xmax` transaction IDs) to allow readers and writers to proceed concurrently without blocking each other.

**`xmin` / `xmax`**: Hidden system columns on every Postgres row. `xmin` is the transaction ID that inserted the row version; `xmax` is the transaction ID that deleted or superseded it (zero if the row is still current).

---

## Going Deeper

**Master the retry loop first.** Before exploring exotic locking patterns, make sure any Serializable code you ship has a correct, tested retry loop. The most common production failure mode with Serializable is not write skew — it is a serialization failure that surfaces as an unhandled exception in production because nobody wrote the retry.

**Understand the SSI overhead.** SSI tracks read/write dependencies between concurrent transactions. At low concurrency this is cheap; at very high concurrency (hundreds of simultaneous Serializable transactions touching overlapping data) the overhead grows. Benchmark your specific workload. In practice, most OLTP systems spend far more time on index lookups and network round-trips than on SSI bookkeeping.

**Learn predicate locking vocabulary.** SSI internally uses a concept called predicate locks — lightweight markers that track "transaction T read rows matching predicate P." Unlike regular locks, predicate locks do not block; they are used only for conflict detection. You cannot observe or manipulate them directly, but understanding that they exist explains why SSI sometimes aborts a transaction that did not contend on any specific row.

**Study `pg_stat_activity` and `pg_locks`.** Real production debugging of lock contention requires querying these system views. `pg_locks` shows all currently held locks and their waiters. Joining `pg_locks` to `pg_stat_activity` on `pid` shows you which queries are blocking which other queries — essential for diagnosing production lock storms.

**Cross-reference with L07 (MVCC and Vacuum).** Long-running transactions interact with vacuum in a way that can cause table bloat and, in the extreme, transaction ID wraparound. The isolation model and the storage model are not independent. A transaction open for hours under Serializable is not just a concurrency problem — it is also a vacuum problem.

**Next rung — L09: JSONB, Extensions, and Schema Design That Scales.** Having mastered transactional correctness, you are ready for the judgment rung: when to be rigidly relational, when to use JSONB for semi-structured data, and how to extend Postgres with the right tool (full-text search, geospatial, time-series) rather than reinventing it. The migration handle in L09 shows how to evolve a schema safely while the system stays live — which requires everything you learned here about transaction isolation.
