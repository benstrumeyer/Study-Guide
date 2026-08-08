# L08 — Transactions, Isolation Levels, and the Anomalies

> **Isolation is a dial, not a switch**: most engineers set it once at the ORM default and never look at it again — then spend days debugging data corruption that no test ever caught.

**Tier:** Advanced  ·  **Lesson handle:** Four two-transaction timelines (dirty read, non-repeatable read, phantom read, write skew) each annotated with the lowest isolation level that prevents it, plus one real operation with a chosen isolation level and a justified concurrency-vs-correctness trade.

---

## Intuition

Imagine you manage a parking garage. You need to count how many spaces are occupied.

One way: walk through the garage with your eyes open. Cars are moving the whole time you count. A car you saw in space 14 might have pulled out before you reach the exit. A car you haven't counted yet might park in space 7 while you're in the back row. By the time you announce "42 cars," the actual number has changed twice. You didn't lie — you just counted a moving target.

Another way: take a photograph of the garage first, then count from the photo. Cars still move during your count, but you're working from a frozen image. Your number is consistent with a single moment in time, even if that moment is already a few seconds in the past. The photograph is your snapshot.

A third way: lock the garage entrance and exit before you start counting. No cars move at all until you're done. Your count is perfectly accurate. Your customers are furious.

Those three approaches map exactly to the three broad strategies a database uses for isolation:

- **Eyes-open counting** is read committed — you see only committed data, but it can change between your reads.
- **Photograph counting** is snapshot isolation — every read in your transaction sees the state of the database as it was when your transaction started.
- **Locking the garage** is serializable — transactions appear to run one at a time, at the cost of blocking.

The level you pick is not a global truth about how careful you are. It is a per-operation trade between how much concurrency you want to permit and which anomalies you're willing to risk. The garage owner counting revenue at end-of-day can afford to lock for two minutes. The dashboard widget updating every five seconds cannot.

This lesson constructs every major anomaly as a concrete two-transaction interleaving — not just a name to memorize, but a sequence of events you can watch happen. Then it maps each to the minimum level that stops it, explains how real engines (which use MVCC rather than the textbook locking model) diverge from the standard, and gives you a workflow for choosing a level deliberately rather than by default.

---

## What's actually happening

### ACID and the letter everyone forgets

Transactions give you ACID: **Atomicity** (all steps commit or all roll back), **Consistency** (the schema's rules hold before and after), **Isolation** (concurrent transactions don't corrupt each other), **Durability** (committed data survives a crash).

Atomicity and durability are binary — a transaction either commits completely or it doesn't; the WAL either flushes to disk or the engine refuses to say it's durable. Engineers trust these without much thought.

Consistency, in the ACID sense, means the database-level constraints hold. The engine enforces that. Also not a tunable.

**Isolation is the one you dial.** Full isolation — serializable — means concurrent transactions produce results identical to some sequential ordering of the same transactions. Every weaker level is a deliberate relaxation of that guarantee, trading correctness headroom for throughput. The SQL standard defines four named levels; real engines implement those names with MVCC in ways that give you more than the standard promises and, in one critical case, less.

### The four anomalies as concrete interleavings

Think of a timeline as two columns, T1 on the left and T2 on the right, with time flowing downward. Each row is one statement from one transaction. This notation makes the anomaly visible as a pattern of interleaving.

---

#### Anomaly 1: Dirty Read

T1 modifies a row but has not committed. T2 reads that row and sees T1's uncommitted value. T1 then rolls back.

```
T1                                T2
BEGIN
UPDATE balance SET amount = 0
  WHERE account = 'alice'
  -- (not committed yet)
                                  BEGIN
                                  SELECT amount
                                    FROM balance
                                    WHERE account = 'alice'
                                  -- T2 sees 0 (T1's uncommitted write)
                                  COMMIT
ROLLBACK
-- T1 never committed; alice's balance
-- is restored to its original value,
-- but T2 already acted on 0.
```

T2 read data that never officially existed. If T2 sent an email saying "your balance is $0," that email is wrong and can't be unsent.

**Minimum level that prevents it: READ COMMITTED.** At this level the database only returns rows from committed versions. T2 can't see T1's write until T1 commits.

---

#### Anomaly 2: Non-Repeatable Read

T2 reads a row. T1 updates and commits that row. T2 reads the same row again and gets a different value.

```
T2                                T1
BEGIN
SELECT price FROM products
  WHERE id = 42
-- T2 sees price = 100
                                  BEGIN
                                  UPDATE products SET price = 120
                                    WHERE id = 42
                                  COMMIT
SELECT price FROM products
  WHERE id = 42
-- T2 sees price = 120 (changed!)
COMMIT
```

T2 is in the middle of a business calculation. It used 100 for the first part and 120 for the second part. The two halves of its calculation are based on inconsistent snapshots of the same row.

**Minimum level that prevents it: REPEATABLE READ.** At this level T2's re-read of row 42 returns the same value it saw the first time, even though T1 has since committed a change.

---

#### Anomaly 3: Phantom Read

T2 runs a query with a WHERE clause and gets a result set. T1 inserts (or deletes) a row that satisfies that clause and commits. T2 runs the same WHERE clause again and gets a different set of rows.

```
T2                                T1
BEGIN
SELECT * FROM orders
  WHERE customer = 'bob'
  AND status = 'pending'
-- 3 rows returned
                                  BEGIN
                                  INSERT INTO orders
                                    (customer, status, amount)
                                    VALUES ('bob', 'pending', 50)
                                  COMMIT
SELECT * FROM orders
  WHERE customer = 'bob'
  AND status = 'pending'
-- 4 rows returned (new row appeared!)
COMMIT
```

The "phantom" is a row that didn't exist in the first scan and appeared in the second. T2 might be enforcing a business rule like "no customer may have more than five pending orders." If it checked the count, found three, decided insertion was safe, and then a phantom appeared, its check was against stale data.

**Minimum level that prevents it: SERIALIZABLE (in the standard definition).** REPEATABLE READ in the SQL standard prevents row-level re-reads from changing but does not prevent phantoms, because phantoms are about the WHERE-range set, not individual row versions.

---

#### Anomaly 4: Write Skew

This is the hardest one, and the one most engineers have never named. Two transactions each read shared state, each observe that some invariant holds, each make a write that is locally safe — and together they violate the invariant.

The canonical example: a hospital requires that at least one doctor be on call at any moment. T1 and T2 are two doctors clocking out.

```
T1 (doctor Alice clocks out)      T2 (doctor Bob clocks out)
BEGIN                             BEGIN
SELECT count(*) FROM on_call
-- sees 2 (Alice and Bob)
                                  SELECT count(*) FROM on_call
                                  -- sees 2 (Alice and Bob)
-- count is 2, > 1, safe to leave
UPDATE on_call
  SET active = false
  WHERE doctor = 'alice'
                                  -- count is 2, > 1, safe to leave
                                  UPDATE on_call
                                    SET active = false
                                    WHERE doctor = 'bob'
COMMIT                            COMMIT
-- Result: 0 doctors on call. Invariant violated.
```

Neither transaction did anything wrong in isolation. Both read a valid count. Both wrote to a different row than the other. Neither transaction conflicted with the other's write. And yet together they broke the rule.

```mermaid
sequenceDiagram
    participant T1 as T1, Alice
    participant DB
    participant T2 as T2, Bob

    T1->>DB: SELECT count of on_call
    DB-->>T1: 2
    T2->>DB: SELECT count of on_call
    DB-->>T2: 2
    Note over T1,T2: Both saw 2, so both decided leaving is safe
    T1->>DB: UPDATE on_call SET active=false WHERE doctor=alice
    T2->>DB: UPDATE on_call SET active=false WHERE doctor=bob
    Note over DB: 0 doctors on call, invariant violated<br/>no write-write conflict was ever detected
```
*Write skew: each transaction's write is safe by itself — the violation only exists in the combination.*

**Write skew is not prevented by REPEATABLE READ — not even by snapshot isolation.** It requires SERIALIZABLE (which detects the anti-dependency between the two transactions' reads and writes) or an explicit locking strategy such as `SELECT FOR UPDATE` or `SELECT FOR SHARE`.

**Minimum level that prevents it: SERIALIZABLE** (or an explicit lock on the rows read — more on that shortly).

---

### The four standard levels, summarized

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Write Skew |
|---|---|---|---|---|
| READ UNCOMMITTED | possible | possible | possible | possible |
| READ COMMITTED | prevented | possible | possible | possible |
| REPEATABLE READ | prevented | prevented | possible (standard) | possible |
| SERIALIZABLE | prevented | prevented | prevented | prevented |

READ UNCOMMITTED exists as a named level mostly for completeness. Practically no production code uses it intentionally. It is the garage with the door propped open — useful only if you need the absolute cheapest possible read and don't care if the number is fabricated.

READ COMMITTED is the default in PostgreSQL, Oracle, and SQL Server. Most applications tolerate non-repeatable reads and phantoms because most transactions are short and single-statement. For a single `SELECT` or a simple `INSERT`, there is no second read for a non-repeatable read to affect.

REPEATABLE READ is the default in MySQL/InnoDB (which implements it via MVCC). As you will see in a moment, MySQL's implementation goes further than the standard requires, also preventing phantoms in many cases. But write skew remains possible.

SERIALIZABLE is the strictest level and the one that matches the mathematical ideal of sequential execution. It is not free — engines must detect or prevent conflicting access patterns, which produces either more locking or more aborted transactions that must be retried.

---

### Real engines diverge from the standard: MVCC and snapshot isolation

The SQL standard was written with pessimistic locking in mind. Acquire a shared lock for reads, an exclusive lock for writes; hold them appropriately. This model is clean for reasoning but creates reader-writer contention: a transaction reading rows blocks any transaction trying to write them, and vice versa.

Modern engines — PostgreSQL, MySQL/InnoDB, Oracle, SQL Server in snapshot mode — use **multi-version concurrency control (MVCC)**. Instead of blocking readers, the engine keeps multiple versions of each row. When a writer updates row 42, it does not overwrite the old version; it writes a new version and marks when it became current. Readers look up the version current as of their snapshot timestamp and see that version, regardless of what writers are doing right now.

This gives the crucial property: **readers never block writers, and writers never block readers.** Contention happens only when two writers try to change the same row.

MVCC naturally implements something stronger than READ COMMITTED: each statement sees the state as of when that statement started (statement-level snapshot) or as of when the transaction started (transaction-level snapshot). The transaction-level snapshot is **snapshot isolation**.

Snapshot isolation prevents dirty reads (you can't see uncommitted versions), non-repeatable reads (your snapshot doesn't change mid-transaction), and phantoms (the set of rows matching your WHERE clause doesn't change, because no new committed rows enter your snapshot). By the letter of the SQL standard, snapshot isolation behaves like SERIALIZABLE for those three anomalies.

**But snapshot isolation still permits write skew.** Both doctors' transactions see the same initial snapshot. Both reads are consistent. The writes go to different rows, so there is no direct write-write conflict the engine can detect. The anomaly slips through because snapshot isolation only checks: "did we write to the same row?" It does not check: "did we read data that another transaction changed?"

This produces a naming hazard. PostgreSQL's REPEATABLE READ level is implemented as snapshot isolation. It is stronger than the standard's REPEATABLE READ (which permits phantoms) but weaker than SERIALIZABLE (which prevents write skew). The name "repeatable read" does not tell you whether write skew is possible — you have to know whether your engine uses locking or MVCC to implement that level.

**Serializable Snapshot Isolation (SSI)**, which PostgreSQL has used for its SERIALIZABLE level since version 9.1, addresses this by tracking read-write dependencies between concurrent transactions. When it detects a dangerous anti-dependency cycle — the pattern that produces write skew — it aborts one transaction with a serialization failure. This means SERIALIZABLE under SSI is not implemented by blocking: it is implemented by optimistic detection and abort. The cost is not lock contention; it is retry logic when aborts happen.

**Long transactions and vacuum.** Because MVCC keeps old row versions around for any active snapshot, a long-running transaction holds back the cleanup of old versions. In PostgreSQL, the vacuum process cannot reclaim row versions older than the oldest active transaction's snapshot. A transaction that sits open for hours while the system is under write load can cause table bloat and index bloat, eventually degrading read performance across the whole table. This is a real operational hazard independent of isolation correctness: even a read-only transaction, if left open, will hold back vacuum.

---

### When a constraint or lock beats raising the level

A common reflex when you discover a write skew: raise the level to SERIALIZABLE. This works, but it is a blunt instrument. Serializable protection applies to the entire transaction, increasing the chance of abort and retry for every operation in that transaction, not just the one that needed protection.

Two sharper tools:

**Explicit locks.** If you know your invariant depends on reading a specific set of rows before writing, lock those rows at read time with `SELECT FOR UPDATE` (exclusive lock) or `SELECT FOR SHARE` (shared lock). T1's `SELECT count(*) FROM on_call FOR UPDATE` would block T2's read of the same rows, serializing the two doctors' reads and preventing the skew. The lock is acquired exactly where you need it, not globally.

**Uniqueness constraints.** Many write skew patterns reduce to a race for a unique slot. If the invariant is "only one user may hold the 'admin' role at a time," a uniqueness constraint on (role='admin', active=true) is sharper than serializable isolation. The constraint is enforced by the engine at every write, in every transaction, at every isolation level, without needing to think about what level is active. Constraints are permanently enforced. Isolation is per-transaction.

The hierarchy of tools, from sharpest to broadest:
1. A schema constraint (unique, check, foreign key) — enforced everywhere, at any level.
2. An explicit lock (`SELECT FOR UPDATE`) on the specific rows the invariant depends on.
3. SERIALIZABLE isolation for the transaction — catches any anti-dependency pattern but requires retry logic.
4. Re-architecting so the invariant is checked and enforced by a single serialized writer (a queue, a serialized application lock) — removes the concurrency problem rather than managing it.

Choose the sharpest tool that fits the invariant.

---

## The workflow (copy this)

Use this sequence every time you assign an isolation level to an operation.

**Step 1: Name the invariant.**
What business rule must hold after this transaction commits? Write it as a sentence: "No customer may have more than one active subscription." "The sum of account balances must not go negative." "At least one administrator must remain active." If you cannot state the invariant, you cannot reason about isolation.

**Step 2: Identify the reads that protect the invariant.**
Which SELECTs does this transaction issue that feed into the decision to write? These reads are the ones an anomaly can corrupt.

**Step 3: Classify the threat.**
- If the transaction reads a value and another transaction could change that value mid-flight, you're exposed to a non-repeatable read.
- If the transaction uses a WHERE-range count or existence check and another transaction could insert or delete rows in that range, you're exposed to a phantom.
- If two concurrent copies of this transaction each read a shared count and each write to different rows, you're exposed to write skew.
- If none of the above, READ COMMITTED is probably fine.

**Step 4: Choose the minimum-sufficient response.**
- Non-repeatable read on a fixed row: REPEATABLE READ, or explicit re-check after any update.
- Phantom into a WHERE range: SERIALIZABLE, or restructure the invariant as a unique constraint.
- Write skew on a shared invariant: SERIALIZABLE, or `SELECT FOR UPDATE` on the rows the invariant depends on.
- Dirty read: READ COMMITTED (or check whether you can restructure to avoid the read of uncommitted data entirely).

**Step 5: State the contention cost.**
How many concurrent transactions run this path? Under SERIALIZABLE or with row locks, what is the expected serialization failure rate or lock wait time? Is the invariant worth that cost, or can a constraint or architectural change absorb the problem more cheaply?

**Step 6: Write it down.**
Comment the transaction in code: what invariant it protects, what anomaly you identified, what level you chose, and why. Future readers should not have to reconstruct this.

---

## Produce the artifact

### Part 1: The four annotated timelines

Use this template for each anomaly. Fill in the blank cells for your own domain; the ones below are generic examples you can copy directly.

```
=== DIRTY READ ===
Invariant threatened: correct account balance for downstream decisions
T1                                   T2
BEGIN
UPDATE accounts SET balance = 0
  WHERE id = 'alice'
-- (uncommitted)
                                     BEGIN
                                     SELECT balance FROM accounts
                                       WHERE id = 'alice'
                                     -- sees 0 (uncommitted!)
                                     COMMIT
ROLLBACK
-- T2 made decisions on data that never existed
Minimum level to prevent: READ COMMITTED

=== NON-REPEATABLE READ ===
Invariant threatened: consistent price used throughout a checkout calculation
T2                                   T1
BEGIN
SELECT price FROM products
  WHERE id = 99
-- sees 100
                                     BEGIN
                                     UPDATE products SET price = 150
                                       WHERE id = 99
                                     COMMIT
SELECT price FROM products
  WHERE id = 99
-- sees 150 (changed mid-transaction!)
COMMIT
Minimum level to prevent: REPEATABLE READ

=== PHANTOM READ ===
Invariant threatened: "no more than 5 pending orders per customer" check
T2                                   T1
BEGIN
SELECT count(*) FROM orders
  WHERE customer_id = 7
  AND status = 'pending'
-- count = 4, below limit
                                     BEGIN
                                     INSERT INTO orders
                                       (customer_id, status)
                                       VALUES (7, 'pending')
                                     COMMIT
SELECT count(*) FROM orders
  WHERE customer_id = 7
  AND status = 'pending'
-- count = 5... or INSERT proceeds and violates limit
COMMIT
Minimum level to prevent: SERIALIZABLE
(or a uniqueness/check constraint that enforces the limit at the schema level)

=== WRITE SKEW ===
Invariant threatened: at least one doctor must remain on call
T1 (Alice clocks out)                T2 (Bob clocks out)
BEGIN                                BEGIN
SELECT count(*) FROM on_call
  WHERE active = true
-- count = 2, safe to leave
                                     SELECT count(*) FROM on_call
                                       WHERE active = true
                                     -- count = 2, safe to leave
UPDATE on_call
  SET active = false
  WHERE doctor_id = 1
                                     UPDATE on_call
                                       SET active = false
                                       WHERE doctor_id = 2
COMMIT                               COMMIT
-- 0 doctors on call. Invariant destroyed.
Minimum level to prevent: SERIALIZABLE
(or SELECT ... FOR UPDATE on the on_call rows read by both transactions)
```

### Part 2: One operation decision

Use this block for a real operation in your system. Fill each field.

```
OPERATION: <one-line description, e.g. "Place a limited-edition product order">
INVARIANT: <business rule, e.g. "Stock count must not go below 0">
READS INVOLVED: <which SELECTs feed the write decision>
ANOMALY THREAT: <dirty read / non-repeatable read / phantom / write skew / none>
LEVEL CHOSEN: <READ COMMITTED / REPEATABLE READ / SERIALIZABLE>
SHARP TOOL USED (if any): <uniqueness constraint on X / SELECT FOR UPDATE on Y / none>
CONCURRENCY COST: <expected abort/wait rate, acceptable?>
JUSTIFICATION: <one sentence — why this level and not one higher or lower>
```

Example filled in:
```
OPERATION: Reserve a seat on a flight
INVARIANT: Seat count sold must not exceed capacity
READS INVOLVED: SELECT count of sold seats for this flight
ANOMALY THREAT: Phantom read (concurrent inserts by other booking transactions)
LEVEL CHOSEN: READ COMMITTED
SHARP TOOL USED: Uniqueness constraint on (flight_id, seat_number); also SELECT FOR UPDATE on the specific seat row
CONCURRENCY COST: Row-level lock on one seat row; minimal contention
JUSTIFICATION: The uniqueness constraint on the seat row makes the isolation level irrelevant — the constraint enforces the invariant at every level.
```

---

## Pitfalls

**Pitfall 1: Assuming REPEATABLE READ stops write skew.**
The tell: Two concurrent transactions each pass a "safe to proceed" check and together violate a shared invariant — even though both were run at REPEATABLE READ or snapshot isolation. You discover it in production because tests run transactions sequentially.
Fix: Recognize that write skew involves two transactions reading a shared invariant and writing to different rows. REPEATABLE READ (and snapshot isolation) do not detect this pattern. Use SERIALIZABLE or `SELECT FOR UPDATE` on the rows whose aggregate state defines the invariant.

**Pitfall 2: Defaulting every transaction to SERIALIZABLE and eating contention.**
The tell: Database CPU is reasonable but throughput tanks under concurrent load, or you see a steady trickle of serialization failure errors that nobody is handling.
Fix: Audit each transaction against the workflow above. Most read-heavy or single-statement operations need only READ COMMITTED. Reserve SERIALIZABLE for operations that genuinely have write-skew risk. Also ensure that every code path that runs under SERIALIZABLE has retry logic for serialization failures — if it doesn't, those errors surface as user-visible 500s.

**Pitfall 3: Using a higher isolation level where a uniqueness constraint would do.**
The tell: A `SERIALIZABLE` transaction is protecting a "no duplicate email" or "only one active subscription" rule that could be expressed as a `UNIQUE` constraint on the table.
Fix: Add the constraint. The database enforces it at every isolation level, at every entry point, forever. The constraint is cheaper, simpler, and more robust than relying on the transaction code to check for duplicates before inserting.

**Pitfall 4: Ignoring serialization failure retries.**
The tell: You run at SERIALIZABLE (especially with SSI), your code does not catch the serialization failure error code, and the failure surfaces as a generic application error. Or worse, the failure is silently ignored and the transaction's intended effect is simply lost.
Fix: Serializable under SSI is optimistic — it commits quickly but may abort at commit time. Any code path that uses SERIALIZABLE must wrap the transaction in a retry loop: catch the serialization failure error, back off briefly, and re-run the entire transaction. This is not optional.

**Pitfall 5: Holding a transaction open across a network call.**
The tell: A transaction begins, fetches some data, makes an HTTP request to a third-party service (payment processor, geolocation API, inventory service), and only commits after the response returns. Round-trip latency is hundreds of milliseconds; the transaction holds row-level locks or a snapshot the whole time.
Fix: Do the network call outside the transaction. Fetch the data, close the transaction, make the network call, then open a new transaction to write the result. If the network call fails, you haven't held locks. If you need the data to be consistent with the write, re-read it inside the write transaction with a quick check.

**Pitfall 6: Assuming all engines mean the same thing by a level name.**
The tell: Code migrates from MySQL to PostgreSQL (or vice versa) and anomalies appear that the old engine didn't show — or anomalies disappear that the old engine did show. Both engines nominally ran at REPEATABLE READ.
Fix: MySQL's REPEATABLE READ uses MVCC and also prevents many phantoms due to gap locking in InnoDB, beyond the SQL standard's definition. PostgreSQL's REPEATABLE READ is snapshot isolation, which prevents phantoms as a side effect but does not prevent write skew. Oracle's SERIALIZABLE is snapshot isolation and does not prevent all write-skew patterns. When changing engines, re-audit critical transactions against that engine's documented semantics, not the SQL standard's definition of the level name.

---

## Terms used

- **Transaction** — a group of operations that commit or roll back as a unit, providing ACID guarantees.
- **ACID** — atomicity, consistency, isolation, durability; the guarantees a transactional database provides.
- **Isolation level** — the setting controlling how much concurrent transactions' changes are visible mid-flight.
- **Dirty read** — reading another transaction's uncommitted data that may later roll back.
- **Non-repeatable read** — re-reading the same row and getting a different value because another transaction committed an update between reads.
- **Phantom read** — re-running the same WHERE clause and getting a different set of rows because a concurrent transaction committed an insert or delete that matches the clause.
- **Write skew** — two transactions each reading shared state and writing safely in isolation, but together violating a shared invariant.
- **READ UNCOMMITTED** — the loosest isolation level, permitting dirty reads.
- **READ COMMITTED** — forbids dirty reads but allows non-repeatable and phantom reads.
- **REPEATABLE READ** — forbids non-repeatable reads; behavior on phantoms and write skew varies by engine.
- **SERIALIZABLE** — the strictest level, behaving as if transactions ran one at a time; prevents all four anomalies.
- **MVCC** — multi-version concurrency control; keeps row versions so readers see a consistent snapshot without blocking writers.
- **Snapshot isolation** — an MVCC-based level giving each transaction a consistent snapshot at transaction start; prevents dirty reads, non-repeatable reads, and phantoms, but not write skew.
- **Vacuum** — the cleanup of obsolete row versions; held back by long-running transactions, causing table bloat.
- **Explicit lock** — a deliberately acquired lock on rows or tables (`SELECT FOR UPDATE`, `SELECT FOR SHARE`) to serialize access where isolation level alone is insufficient.
- **Uniqueness constraint** — a schema rule preventing duplicate values; often a sharper tool than raising the isolation level.
- **Optimistic concurrency** — detecting conflicting writes at commit time rather than locking up front; SSI is an example at the isolation level.

---

## Going deeper

**Read:**
- The PostgreSQL documentation chapter on transaction isolation is unusually precise about what each level actually prevents and how SSI works. Read it even if you don't use PostgreSQL — it distinguishes the SQL standard definition from the MVCC implementation clearly.
- "A Critique of ANSI SQL Isolation Levels" (Berenson et al., 1995) — the paper that named snapshot isolation and write skew and showed the SQL standard's definitions were incomplete. It is dense but rewards close reading of the anomaly definitions.
- Peter Bailis's work on "Highly Available Transactions" explains which anomalies are avoidable without coordination across replicas and which are not, which is the bridge to distributed consistency.

**Practice:**
- Take a feature you own that writes to two or more tables in one transaction. Work through the artifact template: name the invariant, find the anomaly threat, choose the level. If the level is already set by your ORM, verify it is deliberate.
- Deliberately construct each of the four anomalies in a local database session by opening two `psql` connections and interleaving statements by hand. Seeing the dirty read appear on screen makes it concrete in a way that no diagram can.
- Find one place in your codebase where a `SELECT` inside a transaction feeds a business decision and no explicit lock or constraint protects the invariant. Classify the threat and propose the fix.

**Bridge to Rung 9:** You now understand correctness within a single transaction on a single database. Rung 9 takes this schema into production and asks: how do you change it while the system is live? Expand-contract migration — the pattern of adding new columns before removing old ones, running both shapes in parallel, and cutting over behind a feature flag — is the live-migration analog of choosing the right isolation level: the goal is to maintain invariants across time rather than across concurrent transactions. The habits you built here — naming what must stay consistent, choosing the minimum disruption that preserves it — carry directly into migration design.
