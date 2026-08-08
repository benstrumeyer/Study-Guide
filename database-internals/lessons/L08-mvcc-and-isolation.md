# L08 — MVCC and How Isolation Is Implemented

> **The invisible filing cabinet**: Every write spawns a new dated revision; every reader gets the edition that existed when they walked in — so the library never closes for reshelving.

**Tier:** Advanced  ·  **Lesson handle:** A two-transaction write-skew scenario under snapshot isolation, a demonstration that the strictest isolation level aborts one transaction, the application-side retry loop, and a sentence on which engine mechanism reclaims old versions.

---

## Intuition

Imagine a shared Google Doc, but with one unusual rule: when anyone edits the document, the system does not overwrite the previous text — it saves an entirely new revision, stamped with the editor's name and the time they saved it. The original revision stays intact on the server. Anyone who opened the document before that edit happened is silently handed the older revision; they read a perfectly coherent document from start to finish without ever seeing the partial, half-typed state that existed during the edit. They finish reading. They close the tab. At some point later, the system notices nobody is still reading revisions from before a certain date and quietly prunes them to save space.

This is multi-version concurrency control in one paragraph. The database does not overwrite rows — it creates new versions. Readers are handed a snapshot — the specific set of versions that were committed as of the moment they started. Because readers read old versions and writers only create new ones, neither ever blocks the other. No reader has to wait for a writer to finish, and no writer has to wait for a reader to finish. Locks are reserved for a much narrower job: preventing two writers from touching the same row at the same time.

Everything else in this lesson is the elaboration of that single mechanism: how versions are tagged, how snapshots decide what is visible, how the isolation level you choose determines the freshness of the snapshot you receive, what anomalies each snapshot policy still allows to slip through, and what price you pay in storage when old versions accumulate.

---

## What's actually happening

### The lifecycle of a row version

When a transaction writes a row — whether it is an INSERT, UPDATE, or DELETE — the engine does not modify the existing physical copy of that row in place. Instead it creates a new physical row version tagged with the transaction ID that created it. The old version is tagged with the transaction ID that superseded it (or with a "deleted by" marker in the case of a DELETE). Both versions sit in the page, or in overflow storage, side by side.

An UPDATE to a single row therefore produces two physical row versions: the before-image, now tagged as superseded, and the after-image, tagged as current. The before-image is not dead; it is still needed by any transaction whose snapshot predates the commit of the update. Only when no live transaction needs the before-image anymore does the engine's version-cleanup process get to remove it.

This is the core tradeoff you accept the moment your database uses MVCC: in exchange for non-blocking reads and clean isolation, you accept that storage can hold more than one physical copy of a logical row, and that something has to clean those extra copies up eventually. Ignore the cleanup side, and the cost appears in places that feel unrelated — slower sequential scans, larger on-disk footprints, bloated buffer pool usage (which connects directly to rung 9).

### Snapshots: what am I allowed to see?

When a transaction begins (or, under some isolation levels, when each individual statement begins), the engine assigns it a snapshot. The snapshot is essentially an answer to the question: "At this moment, which transactions have committed?" More precisely, it records the set of transaction IDs that are in-flight (started but not yet committed) and the highest transaction ID issued so far. From that information the engine can evaluate, for any row version it encounters during a scan, whether that version is visible to this transaction.

The visibility rule, simplified: a row version is visible if the transaction that created it committed before this transaction's snapshot was taken, and if that version has not been superseded by another committed transaction that also committed before the snapshot was taken. Versions created by transactions that were still in-flight at snapshot time are invisible, even if those transactions commit afterward. Versions created by transactions with IDs higher than the snapshot's high-water mark are also invisible. The exact bookkeeping differs between engines but the logical outcome is the same: you see a consistent, point-in-time slice of the committed database.

This is why readers never block writers and writers never block readers. The reader is always looking at old, already-committed versions. It does not care what any concurrent writer is doing right now because no in-progress writer can affect the versions the reader is entitled to see.

### Isolation levels as snapshot policies

The isolation level is the policy that governs how fresh a snapshot a transaction receives. You can think of it as a dial with three positions, each position trading anomaly-prevention for snapshot-staleness.

**Read committed** is the least protective and most common default. Under read committed, the snapshot is refreshed at the start of each statement. If you run two SELECT statements in the same transaction one second apart, the second statement may see rows committed by other transactions between the two statements. This prevents dirty reads (you never see uncommitted data) but deliberately allows the data to shift between statements in the same transaction.

**Repeatable read / snapshot isolation** takes one snapshot at the start of the whole transaction and holds it for the duration. Every query in the transaction, no matter when it runs, sees the same consistent view of the database as of when the transaction began. This prevents dirty reads and non-repeatable reads. It does not, as we will see, fully prevent all anomalies.

**Serializable** is the strictest level. It either adds conflict detection on top of snapshot isolation (the SSI approach many modern engines use) or uses predicate locking to detect when the snapshot a transaction read from would have looked different had it executed in some other order. When a conflict is detected, one transaction is aborted with a serialization failure. The application is expected to catch that error and retry the transaction. Serializable is the only level that prevents write skew.

### The four anomalies — concrete examples

**Dirty read.** Transaction A updates a row to a new value but has not committed. Transaction B, running concurrently, reads the row and sees A's not-yet-committed value. If A later rolls back, B has processed data that never officially existed. MVCC prevents this at every level above read-uncommitted: B's snapshot only contains committed versions.

**Non-repeatable read.** Transaction A reads a row and gets value X. While A is still open, transaction B commits an update that changes that row to value Y. Transaction A reads the same row again and now sees Y. The same row returned two different values within a single transaction. Read committed permits this because it refreshes the snapshot per statement. Repeatable read and above prevent it.

**Phantom.** Transaction A runs a range query — say, all rows where status = 'active' — and sees five rows. While A is still open, transaction B inserts a new active row and commits. Transaction A re-runs the same range query and now sees six rows. The new row is a "phantom" — it appeared between two identical queries. Repeatable read in its pure snapshot form prevents this naturally (the snapshot is frozen, so new inserts are invisible). Some engines, however, draw a distinction between repeatable read and snapshot isolation that affects this edge; for safety, treat snapshot isolation as the level that reliably prevents phantoms.

**Write skew.** This is the subtle one, and it is the reason serializable exists. Two doctors, Alice and Bob, are on call for a hospital. The rule is that at least one doctor must be on call at any time. Both doctors run the same check: "Are there at least two doctors currently on call?" Both see two doctors on call. Both decide it is safe to take themselves off call. Both update their own row and commit. Now zero doctors are on call. Neither transaction violated any constraint it could see, yet the combined result violates the invariant.

This is write skew. The two transactions read an overlapping set (the count of on-call doctors) and each updated a disjoint part of it (their own row). Under snapshot isolation, both see the snapshot as of when they began — a world with two doctors — and neither transaction's write conflicts with the other's at the row level (they touched different rows). Snapshot isolation sees no conflict and lets both commit. The resulting state is one that neither transaction would have produced alone; it is an impossible joint outcome.

```mermaid
sequenceDiagram
    participant Alice as Txn A (Alice)
    participant DB as Database (snapshot isolation)
    participant Bob as Txn B (Bob)

    Alice->>DB: BEGIN
    Bob->>DB: BEGIN
    Note over DB: both snapshots see Alice=true, Bob=true

    Alice->>DB: SELECT count of on_call = true
    DB-->>Alice: 2
    Bob->>DB: SELECT count of on_call = true
    DB-->>Bob: 2

    Note over Alice: 2 on call, safe to go off-call
    Note over Bob: 2 on call, safe to go off-call

    Alice->>DB: UPDATE alice.is_on_call = false
    Bob->>DB: UPDATE bob.is_on_call = false
    Alice->>DB: COMMIT
    DB-->>Alice: success, no row-level conflict
    Bob->>DB: COMMIT
    DB-->>Bob: success, no row-level conflict

    Note over DB: final state: zero doctors on call, invariant broken
```

*Neither commit conflicts at the row level, so snapshot isolation lets both through — the anomaly is only visible at the level of the invariant, which the engine never checked.*

Only serializable prevents write skew, because serializable detects that the two transactions' reads and writes are logically interdependent even though they touched different rows.

### Serialization failures are expected, not exceptional

When a serializable transaction is aborted due to a detected conflict, the engine returns a specific error code indicating a serialization failure. In PostgreSQL this is error class 40001. The application is supposed to catch this error and retry the entire transaction from the beginning. This is not a bug in the application or the database. It is the protocol.

The important mental shift is: a serialization failure means "please try again, the engine detected a conflict that could have produced a non-serializable outcome." It does not mean "your data is wrong" or "the database is broken." Applications built on serializable isolation should be designed from the start to have a retry loop at the transaction boundary. Many teams underestimate this and are surprised by aborts in production. The fix is a retry loop, not lowering the isolation level.

### MVCC version cleanup: the hidden cost that grows

Old row versions are not free. They occupy space in pages. When a page that used to hold ten rows is now holding ten current versions plus eight superseded versions, the page is crowded. Sequential scans read every version to decide which ones are visible — the dead versions still have to be examined and skipped. The buffer pool (rung 9) holds these bloated pages in RAM, so the effective capacity of your memory shrinks. The working set of data that fits in the buffer pool gets smaller without any obvious warning.

The engine reclaims old versions through a cleanup process. In PostgreSQL this is called VACUUM (and its automatic form, autovacuum). In MySQL InnoDB it is the purge thread operating on the undo log. In SQL Server it is version store cleanup in tempdb under snapshot isolation. The mechanics differ but the purpose is the same: find row versions that no active transaction's snapshot still needs, and free the space they occupy.

The oldest active transaction in the database determines how far back cleanup can go. If a transaction started an hour ago and is still open — perhaps it is a long-running report, perhaps it is a forgotten connection — version cleanup cannot remove any version created since that transaction's snapshot time. All superseded versions from the last hour accumulate. The older the long-running transaction, the longer the tail of un-reclaimable garbage. This is one of the more common sources of mysterious bloat and unexplained performance degradation in production systems, and it connects to the incident chain described in rung 10.

### Explicit row locks coexist with MVCC

MVCC does not mean "no locks." It means "readers do not acquire locks on rows." Two mechanisms coexist.

The MVCC path: a plain SELECT reads the appropriate snapshot version and acquires no lock. A concurrent writer can freely create a new version of any row a reader is looking at, because the reader is looking at an older version anyway.

The locking path: a SELECT ... FOR UPDATE (or SELECT ... FOR SHARE in engines that support it) explicitly acquires a lock on the rows it reads, signaling the intent to update them. Another transaction attempting the same on the overlapping rows will be blocked until the lock holder commits or rolls back. This is useful when you need to serialize a read-then-write pattern, such as "read the current balance, compute a new balance, write it back" — you want to hold a lock during the read so no other session can interpose a conflicting write.

Under serializable isolation the engine performs its own form of this conflict detection automatically for all reads, not just explicitly locked ones. Under lower isolation levels, FOR UPDATE is the application's tool for opting into locking where it matters.

---

## The workflow (copy this)

1. **Identify the anomaly you actually need to prevent.** List the invariants your application must maintain — "the total balance cannot go negative," "at least one doctor must be on call," "no duplicate bookings for a slot." Categorize each: is a dirty read sufficient to break it? A non-repeatable read? Write skew?

2. **Choose the isolation level by that anomaly.** If dirty reads are your only concern, read committed may suffice and is cheapest. If you need stable reads within a transaction, repeatable read or snapshot isolation. If write skew could occur, you need serializable.

3. **Identify write-skew-shaped patterns.** Look for any transaction that: reads a count, sum, or existence check; then makes a write decision conditioned on that read; and where other transactions could affect the same check. These are write-skew candidates. Either promote to serializable or restructure the transaction to use explicit locking (SELECT ... FOR UPDATE) to serialize the check-and-act.

4. **Add a serialization-failure retry loop at every transaction boundary that runs at serializable.** The retry loop should be unconditional on the specific error code. Retry with exponential backoff and a maximum retry count. Log retries for observability. Treat repeated failures as a signal of contention, not database malfunction.

5. **Audit for long-running transactions.** Any transaction held open without finishing cleanup work — a batch job that opens a transaction at start and commits at end, a reporting query that runs for minutes — will hold back version cleanup. Either break it into smaller transactions, or run it on a read replica so it does not block cleanup on the primary.

6. **Monitor version cleanup health.** Know the metric your engine exposes: PostgreSQL has `pg_stat_user_tables.n_dead_tup` (dead tuple count) and `last_autovacuum`; InnoDB exposes history list length in `SHOW ENGINE INNODB STATUS`. If dead versions are accumulating faster than they are being reclaimed, you have a cleanup bottleneck.

---

## Produce the artifact

The artifact is the write-skew scenario fully annotated, a demonstration of which isolation level aborts it, the retry loop, and a note on version cleanup.

```
-- SCENARIO: On-call scheduling (write-skew risk)
-- Invariant: at least one doctor must be on call at all times.

-- TABLE: oncall(doctor_id, name, is_on_call BOOLEAN)
-- Current state: Alice on_call=true, Bob on_call=true

-- === UNDER SNAPSHOT ISOLATION (repeatable read) ===

-- Transaction A (Alice wants to go off-call):
BEGIN;  -- snapshot taken: sees Alice=true, Bob=true
SELECT COUNT(*) FROM oncall WHERE is_on_call = true;
-- returns 2 → "safe to go off-call"
UPDATE oncall SET is_on_call = false WHERE doctor_id = 'alice';
COMMIT;  -- succeeds, no row-level conflict

-- Transaction B (Bob wants to go off-call, ran concurrently):
BEGIN;  -- snapshot taken at same instant: sees Alice=true, Bob=true
SELECT COUNT(*) FROM oncall WHERE is_on_call = true;
-- also returns 2 → "safe to go off-call"
UPDATE oncall SET is_on_call = false WHERE doctor_id = 'bob';
COMMIT;  -- also succeeds, touched a different row than A

-- RESULT: Alice=false, Bob=false → invariant violated.
-- Snapshot isolation did not detect this. Write skew occurred.


-- === UNDER SERIALIZABLE ISOLATION ===

-- Transaction A: same as above, BEGIN at ISOLATION LEVEL SERIALIZABLE
-- Transaction B: same, runs concurrently

-- Engine detects that A's and B's reads are logically interdependent:
-- both read the same aggregate over oncall, both wrote to that set.
-- One transaction is aborted:

-- ERROR: could not serialize access due to concurrent update
--   (error class 40001 / SQLSTATE 40001)

-- The aborted transaction retries and now sees the committed state:
-- Alice=false, Bob=true → count=1 → correctly refuses to go off-call.


-- === APPLICATION-SIDE RETRY LOOP (pseudocode) ===

MAX_RETRIES = 5

def go_off_call(doctor_id):
    for attempt in range(MAX_RETRIES):
        try:
            with db.transaction(isolation="serializable"):
                count = db.query_scalar(
                    "SELECT COUNT(*) FROM oncall WHERE is_on_call = true"
                )
                if count <= 1:
                    raise InvariantError("Cannot go off-call: only one doctor on call")
                db.execute(
                    "UPDATE oncall SET is_on_call = false WHERE doctor_id = %s",
                    [doctor_id]
                )
            return  # committed successfully
        except SerializationFailure:
            if attempt == MAX_RETRIES - 1:
                raise  # exhaust retries → surface to caller
            sleep(exponential_backoff(attempt))
    # never reached

-- NOTE on version cleanup:
-- Superseded row versions from these transactions are reclaimed by
-- PostgreSQL's autovacuum (pg_stat_user_tables.n_dead_tup drops after
-- a vacuum pass), InnoDB's purge thread (history list length in SHOW
-- ENGINE INNODB STATUS), or equivalent engine-specific mechanism.
-- A long-running transaction open during this period will delay cleanup
-- until it closes.
```

---

## Pitfalls

**Pitfall 1: Assuming repeatable read prevents write skew.**
The tell: a team sets `ISOLATION LEVEL REPEATABLE READ`, adds invariant checks inside transactions, and considers the invariant protected. They find cases in production where the invariant was violated despite the isolation level appearing "high."
Fix: understand that snapshot isolation (repeatable read in most engines) prevents dirty reads, non-repeatable reads, and phantoms, but not write skew. Write skew involves disjoint writes on an overlapping read set — no row-level conflict exists, so the engine does not abort either transaction. Only serializable closes this gap. For every invariant you defend inside a transaction, ask whether two concurrent transactions could each see a safe state while producing an unsafe joint outcome. If yes, you need serializable or explicit locking.

**Pitfall 2: Treating serialization failures as bugs instead of retrying.**
The tell: a monitoring alert fires on a spike in database errors. Engineers open the error log, see "serialization failure," and begin an investigation into query correctness or data corruption. Incident post-mortems say "the database rejected valid transactions."
Fix: serialization failures (error class 40001 in PostgreSQL, equivalent codes in other engines) are a protocol, not an error condition. They mean a conflict was detected; retry the transaction. Every code path running at serializable isolation should have a retry loop. Treat a total absence of serialization failures as either a signal that the isolation level is doing nothing (very low contention) or, more worryingly, that the path is accidentally running at a lower level.

**Pitfall 3: Ignoring version-cleanup bloat until it becomes a crisis.**
The tell: a table that rarely changes has slow sequential scans. EXPLAIN shows a high page count relative to the live row count. The ratio of dead to live tuples in monitoring is rising. Nobody notices until query latency spikes.
Fix: monitor dead tuple counts and vacuum/purge activity as first-class metrics, not afterthoughts. In PostgreSQL, watch `n_dead_tup` and `last_autovacuum` in `pg_stat_user_tables`. In InnoDB, watch the history list length. Set up alerts when these grow beyond a threshold appropriate to your write volume. If autovacuum is not keeping up, tune its aggressiveness rather than waiting for manual intervention.

**Pitfall 4: Holding transactions open far longer than necessary.**
The tell: a long-running report query or a batch job wraps its entire execution in a single transaction. Version cleanup on the primary database halts at the snapshot time of that transaction. Dead versions accumulate. Buffer pool fills with bloated pages. Hit ratio drops. Query plans degrade. The cause is not visible in the query plans — it is in `pg_stat_activity` or equivalent, showing a long-running idle-in-transaction session.
Fix: never hold a transaction open during user-facing I/O, sleep calls, or long computation. Commit early, commit often. Run long-running reports on a read replica where their snapshot does not block primary cleanup. If a batch job must be transactional, use chunked transactions with explicit intermediate commits.

**Pitfall 5: Assuming higher isolation is always "safer" with no cost.**
The tell: an architect sets all application transactions to serializable "just to be safe," without adding retry logic or measuring abort rates. Under moderate contention, abort rates rise, retries silently starve, and throughput collapses. The team concludes "the database can't handle the load" when the real issue is unhandled serialization failures piling up.
Fix: higher isolation has real costs: more abort/retry cycles under contention, and in some engines, more aggressive locking or tracking overhead. Choose the lowest isolation level that correctly protects the invariants you actually have. Add serializable only where write skew is a real risk, and pair it with a tested retry loop. Measure abort rates in production.

**Pitfall 6: Confusing snapshot isolation with true serializability.**
The tell: documentation for some engines uses the terms interchangeably, or labels snapshot isolation as "serializable." Engineers believe they have full anomaly protection and skip the write-skew audit.
Fix: know your engine. Snapshot isolation and serializable isolation are distinct. Snapshot isolation prevents dirty reads, non-repeatable reads, and phantoms. It does not prevent write skew. True serializability adds either serializable snapshot isolation (SSI) conflict detection or predicate locking on top. Check your engine's documentation and confirm what its "repeatable read" and "serializable" labels actually implement — they are not uniform across engines.

---

## Terms used

- **MVCC (multi-version concurrency control)** — the concurrency strategy of creating new row versions on writes rather than overwriting in place, so readers and writers do not block each other.

- **Row version** — one physical copy of a logical row, tagged with the transaction ID that created it; old versions linger until no active snapshot needs them.

- **Snapshot** — a consistent view of which committed versions are visible to a transaction as of a chosen instant; determined by which transactions had committed at snapshot time.

- **Isolation level** — a policy defining which concurrency anomalies a transaction may observe; the spectrum runs from read committed through repeatable read / snapshot isolation to serializable.

- **Read committed** — takes a fresh snapshot per statement; prevents dirty reads; allows non-repeatable reads and phantom reads.

- **Repeatable read / snapshot isolation** — takes one snapshot per transaction; prevents dirty reads and non-repeatable reads; snapshot isolation also prevents phantoms; does not prevent write skew.

- **Serializable** — the strictest isolation level; adds conflict detection or predicate locking on top of snapshot isolation; prevents all listed anomalies including write skew; introduces serialization failures as a retry mechanism.

- **Dirty read** — reading data written by an uncommitted transaction; if that transaction rolls back, the reader processed data that never officially existed.

- **Non-repeatable read** — re-reading a row within a transaction and seeing it changed by another committed transaction between the two reads.

- **Phantom** — re-running a range query within a transaction and finding new rows that satisfy it, inserted and committed by another transaction between the two reads.

- **Write skew** — two transactions each read an overlapping set and update disjoint parts based on what they read, producing a combined state neither alone would have allowed; only serializable prevents it.

- **Serialization failure** — an abort raised under serializable isolation when the engine detects a conflict that could produce a non-serializable outcome; the correct response is to retry the transaction.

- **Version garbage collection (vacuum / purge / undo cleanup)** — the engine mechanism that reclaims superseded row versions once no active snapshot still needs them, preventing storage bloat and scan slowdown.

- **FOR UPDATE** — an explicit row-level lock acquired by a SELECT statement, used to serialize a read-then-write pattern under isolation levels below serializable.

- **Transaction ID** — the unique identifier the engine assigns to each transaction, used to tag row versions and evaluate snapshot visibility.

- **History list length** — an InnoDB metric counting the number of undo log records not yet purged; a proxy for MVCC version accumulation pressure.

---

## Going deeper

**Read.** If you want to understand snapshot isolation and serializable snapshot isolation precisely, the foundational paper is Berenson et al., "A Critique of ANSI SQL Isolation Levels" (SIGMOD 1995) — it defined the anomaly taxonomy this lesson uses. For SSI specifically, Ports and Grittner, "Serializable Snapshot Isolation in PostgreSQL" (VLDB 2012) is approachable and describes exactly what PostgreSQL implements.

**Practice.** Reproduce each anomaly against your database at each isolation level:

1. Open two `psql` (or equivalent) sessions. Set both to `READ COMMITTED`. In session A, begin a transaction and update a row without committing. In session B, read that row. Confirm you see the pre-update value (MVCC prevented the dirty read).

2. Set both sessions to `READ COMMITTED`. In session A, begin a transaction and read a row. In session B, update and commit that row. In session A, read the same row again. Confirm the value changed — this is the non-repeatable read that read committed permits.

3. Repeat step 2 at `REPEATABLE READ`. Confirm session A's second read returns the original value.

4. Simulate write skew: two sessions at `REPEATABLE READ`, both read the same aggregate, both update disjoint rows, both commit. Confirm both commits succeed. Check that the invariant is now violated.

5. Repeat step 4 at `SERIALIZABLE`. Confirm one session receives a serialization failure. Add the retry loop. Confirm the invariant holds.

6. After each experiment, check dead tuple counts: `SELECT relname, n_dead_tup, last_autovacuum FROM pg_stat_user_tables WHERE relname = 'oncall';` — watch them accumulate and then drop after a vacuum pass.

**Bridge to rung 9.** All of these versions — the old before-images, the current after-images, the pages crowded with both — live in the buffer pool. The buffer pool is a finite pool of RAM. When version bloat fills pages with dead tuples, those pages consume buffer pool slots. The effective working set of live data that fits in RAM shrinks. The hit ratio falls. Page requests spill to disk. What looked like an MVCC problem manifests as an I/O problem. Rung 9 is about reading that hit ratio and understanding whether your workload is memory-bound or I/O-bound — and now you know that MVCC version accumulation is one of the levers that shifts you from one regime to the other without any change in your query patterns.
