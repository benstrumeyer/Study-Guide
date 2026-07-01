# Programmability: Stored Procedures, Functions, Triggers, and Error Handling
> **Package logic, handle failure deliberately**: move reusable database logic out of application strings and into typed, plan-cached, transactional objects — then defend them with TRY/CATCH.

**Tier:** Intermediate  ·  **Lesson handle:** Write a stored procedure that performs a multi-statement unit of work inside a transaction with TRY/CATCH error handling and a clean rollback path, and demonstrate why a parameterized proc is both safer and more plan-cache-friendly than concatenated dynamic SQL.

---

## Intuition

Imagine a bank teller processing a wire transfer. She does not make up the steps as she goes — she follows a printed procedure: debit the source account, credit the destination, log the transaction, confirm both happened or undo everything. If the printer catches fire halfway through, she does not leave the source account debited and the destination account untouched. She rolls back.

A **stored procedure** is that printed procedure, living inside the database. It has a name, it accepts typed parameters, and SQL Server compiles and caches a query plan for it the first time it runs. Every subsequent call reuses that plan and skips the parse-compile cycle. The logic is in one place. Any application that connects to the database gets the same behavior.

**Functions** are narrower: they compute and return a value. You call them inside a SELECT like a column expression. The trap is that scalar functions look cheap but can be called once per row, serializing what the optimizer would otherwise parallelize.

**Triggers** are stored procedures that fire automatically when a table changes. They solve real problems — audit logs, cascading denormalized updates — but they are invisible to callers and easy to abuse. The standard advice is: reach for a trigger only after a constraint or an application-layer approach has been ruled out.

**Error handling** is the membrane that keeps a half-done unit of work from poisoning your data. TRY/CATCH in T-SQL works the way you expect from other languages, with one important wrinkle: a transaction that enters an uncommittable state inside CATCH must be explicitly detected and rolled back, or it will silently evaporate when the connection closes — leaving a mess.

The mental model for this whole lesson: **database programmability is about encoding a contract**. The proc says "give me these typed inputs, and I promise to either complete this unit of work fully or leave the database exactly as I found it." Everything in this lesson is a mechanism for making that promise credible.

---

## What's Actually Happening

### Stored Procedures: Compilation and the Plan Cache

When you execute a stored procedure for the first time, SQL Server goes through five steps: parse the T-SQL text into a parse tree, bind column and table references (algebrize), optimize (the expensive step — the optimizer evaluates join orders, index access paths, etc.), compile the chosen plan into an executable form, and cache it under a key derived from the procedure's object ID and the parameter values sniffed on that first call.

Every subsequent execution with different parameter values **reuses** the cached plan unless something invalidates it (a recompile hint, `sp_recompile`, statistics update, schema change, or server restart). This is why procedures are more plan-cache-friendly than ad-hoc SQL strings: the cache key is stable, and you get one plan entry regardless of how many parameter combinations are used.

Ad-hoc SQL concatenated in application code produces a **new cache entry for every distinct string**. `WHERE CustomerID = 1` and `WHERE CustomerID = 2` are different strings — two plans, two cache entries, cache bloat. A parameterized call to a procedure is always `WHERE CustomerID = @CustomerID` — one plan.

### Parameter Sniffing

The plan cached on the first execution is optimized for the **parameter values present at that moment**. If the first caller passes `@CustomerID = 1` (a whale customer with 50,000 orders) and the optimizer builds a plan for that distribution, subsequent callers with `@CustomerID = 99999` (a customer with 2 orders) get the whale plan — full scans where seeks would be faster, or the reverse. This is **parameter sniffing**, and it produces correct results but sometimes terrible performance. The fix options include `OPTION (RECOMPILE)` (recompile per execution, pay CPU), `OPTIMIZE FOR` hints, local variable indirection (breaks sniffing by hiding the value from the optimizer — sometimes helpful, sometimes catastrophic), or splitting the procedure into specialized cases. This is introduced here; Lesson 7 covers diagnosis from execution plans.

### Scalar vs. Table-Valued Functions

A **scalar function** (SF) returns a single typed value: `dbo.GetCustomerDiscount(@CustomerID)`. When you reference one in a `SELECT` list or `WHERE` clause, SQL Server historically executes it once per row in a correlated loop — even if the underlying query could be a single seek. Before SQL Server 2019, the optimizer treated scalar UDFs as a black box and could not inline or parallelize them. In 2019+, SQL Server introduced **scalar UDF inlining**, which replaces the function call with its body's relational tree, allowing the optimizer to work normally. Inlining has eligibility conditions (the function must be deterministic and structurally simple); functions that don't qualify still serialize.

An **inline table-valued function** (iTVF) returns a table expression — essentially a parameterized view. Because its body is a single SELECT, the optimizer can inline it into the outer query and generate a single execution plan. Inline TVFs are the preferred pattern for reusable query logic.

A **multi-statement table-valued function** (mTVF) populates a declared table variable using multiple statements, then returns it. Like scalar functions before inlining, the optimizer cannot see inside: it assumes the result has one row (or a small fixed estimate), causing plan disasters when the result is large. Avoid mTVFs in hot paths.

### Triggers: AFTER vs. INSTEAD OF

An **AFTER trigger** fires after the DML statement completes and after any constraints are checked. The transaction is still open. If the trigger raises an error or rolls back, the entire triggering statement is rolled back. AFTER triggers have access to the `inserted` and `deleted` logical tables, which hold the new and old row images respectively.

An **INSTEAD OF trigger** fires **instead of** the DML statement — the original statement never executes. This is how you make a non-updatable view writable: the view's INSTEAD OF trigger intercepts the INSERT/UPDATE/DELETE and routes it to the underlying base tables.

Triggers fire once per statement, not once per row. If `UPDATE Orders SET Status = 'Shipped'` touches 1,000 rows, the AFTER UPDATE trigger fires once, and `inserted`/`deleted` each contain 1,000 rows. Triggers written with `SELECT TOP 1 FROM inserted` silently corrupt data on multi-row updates.

### TRY/CATCH and Transaction State

```sql
BEGIN TRY
    -- statements
END TRY
BEGIN CATCH
    -- error handling
END CATCH
```

When a statement inside the TRY block raises a severity-11-or-higher error, control jumps to CATCH. Errors below severity 11 (informational messages) do not trigger CATCH. Severity 20+ errors sever the connection and cannot be caught.

Inside CATCH, `XACT_STATE()` returns:
- **1** — a transaction is open and committable. You can choose to commit or roll back.
- **-1** — a transaction is open but **uncommittable** (doomed). You **must** roll back; attempting to commit raises an error.
- **0** — no active transaction.

The correct pattern always checks `XACT_STATE()` before deciding. Ignoring it and issuing a bare `ROLLBACK` when there is no transaction raises error 3903; ignoring it and trying to commit a doomed transaction raises error 3930.

`THROW` (SQL Server 2012+) re-raises the caught error with its original error number, severity, and state, and terminates the batch. `RAISERROR` is the older mechanism; it can raise custom messages and is more flexible, but does not re-raise the original error metadata as cleanly. Prefer `THROW` in new code.

### Temp Tables vs. Table Variables

| | Temp Table (`#t`) | Table Variable (`@t`) |
|---|---|---|
| Scope | Session; visible to called procs | Batch/proc; not visible to called procs |
| Statistics | Yes — optimizer uses row count and distribution | No — optimizer assumes 1 row (or a small estimate in newer compat levels) |
| Transaction log | Logged (with optimizations in tempdb) | Logged |
| DDL inside proc | Causes recompile when table is created | No recompile |
| Rollback behavior | Rolled back with enclosing transaction | Not rolled back — persists after ROLLBACK |

The "table variables are not rolled back" behavior is subtle. If you insert rows into `@t` inside a transaction and then ROLLBACK, the `@t` rows survive. This can be a feature (audit records you want to keep regardless) or a bug (you expected the whole unit of work to undo).

For small, single-use result sets (dozens of rows), table variables are fine. For anything with significant row counts that the optimizer needs to plan around, use a temp table and let statistics work.

### SET NOCOUNT and Proc Hygiene

By default, SQL Server sends a "rows affected" message to the client after every DML statement. In a procedure with ten UPDATE statements, the client receives ten messages. With `SET NOCOUNT ON` at the top of the procedure, those messages are suppressed. This matters for:
- **ORMs and older ADO.NET drivers** that check `@@ROWCOUNT` implicitly and misinterpret the multi-message stream.
- **Network chattiness** in high-throughput procedures.
- **Clarity**: the caller only gets the result sets you explicitly intend.

`SET NOCOUNT ON` does not affect `@@ROWCOUNT` — that variable still reflects the rows touched by the last statement.

### Parameterized SQL and Injection Safety

SQL injection happens when user-supplied text is concatenated into a SQL string and then executed. The attacker's payload becomes part of the command:

```sql
-- DANGEROUS: concatenated dynamic SQL
DECLARE @sql NVARCHAR(MAX) = 
    'SELECT * FROM Customers WHERE Name = ''' + @UserInput + '''';
EXEC(@sql);
```

If `@UserInput` is `'; DROP TABLE Customers; --`, the concatenated string executes a DROP. A parameterized procedure is immune because the parameter value is **never interpreted as SQL syntax** — it is always bound as a typed data value:

```sql
-- SAFE: parameterized procedure
CREATE PROCEDURE dbo.GetCustomerByName
    @Name NVARCHAR(100)
AS
    SELECT * FROM dbo.Customers WHERE Name = @Name;
```

When dynamic SQL is genuinely required (runtime column names, runtime table names, conditional ORDER BY), use `sp_executesql` with a typed parameter list rather than `EXEC(@string)`:

```sql
EXEC sp_executesql
    N'SELECT * FROM dbo.Orders WHERE CustomerID = @cid',
    N'@cid INT',
    @cid = @CustomerID;
```

`sp_executesql` keeps the injected parameter outside the command string and allows the plan cache to reuse entries (the parameterized string is the cache key).

---

## The Workflow (Copy This)

This workflow walks you through building and testing the canonical artifact: a transactional stored procedure with TRY/CATCH and a clean rollback path.

**Step 1 — Model the unit of work.**
Identify every DML statement that must succeed or fail together. Write them down as plain English before touching T-SQL. Example: "Transfer funds: debit source account, credit destination account, insert audit row."

**Step 2 — Write the procedure skeleton with hygiene settings.**
```sql
CREATE OR ALTER PROCEDURE dbo.<ProcName>
    @Param1 <DataType>,
    @Param2 <DataType>
AS
SET NOCOUNT ON;
SET XACT_ABORT ON;   -- optional but recommended (see Pitfalls)
```
`CREATE OR ALTER` (SQL Server 2016+) creates the object if it does not exist and replaces it if it does, in a single idempotent statement. No more `IF OBJECT_ID ... DROP`.

**Step 3 — Wrap the work in a transaction inside TRY.**
```sql
BEGIN TRY
    BEGIN TRANSACTION;

    -- statement 1
    -- statement 2
    -- statement 3

    COMMIT TRANSACTION;
END TRY
```

**Step 4 — Write the CATCH block with XACT_STATE check.**
```sql
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK TRANSACTION;

    THROW;   -- re-raise the original error to the caller
END CATCH;
```

**Step 5 — Add output parameters or a return code if the caller needs status.**
Output parameters return values to the caller through the parameter list. Return codes (the integer returned by `RETURN <n>`) communicate status by convention (0 = success, nonzero = failure). Return codes cannot carry rich error information; prefer output parameters or re-raised errors.

**Step 6 — Test with both happy-path and failure-path inputs.**
Deliberately introduce a failure (pass a value that violates a constraint, reference a nonexistent key) and verify that no partial data was written. Query the affected tables before and after the failing call; they should be identical.

**Step 7 — Verify the plan cache entry.**
```sql
SELECT text, usecounts, size_in_bytes
FROM sys.dm_exec_cached_plans
CROSS APPLY sys.dm_exec_sql_text(plan_handle)
WHERE text LIKE '%<ProcName>%';
```
After two or three executions with different parameter values, `usecounts` should be greater than 1 — confirming plan reuse.

---

## Produce the Artifact

Below is a complete, runnable example. The scenario: a banking transfer between two accounts. The procedure debits one account, credits another, writes an audit row, and either commits all three or rolls back all three.

### Setup: tables

```sql
CREATE TABLE dbo.Account (
    AccountID   INT           PRIMARY KEY,
    Balance     DECIMAL(18,2) NOT NULL CHECK (Balance >= 0),
    Name        NVARCHAR(100) NOT NULL
);

CREATE TABLE dbo.TransferAudit (
    AuditID        INT IDENTITY PRIMARY KEY,
    FromAccountID  INT           NOT NULL,
    ToAccountID    INT           NOT NULL,
    Amount         DECIMAL(18,2) NOT NULL,
    TransferredAt  DATETIME2     NOT NULL DEFAULT SYSUTCDATETIME()
);

-- Seed data
INSERT dbo.Account VALUES (1, 1000.00, 'Alice'), (2, 500.00, 'Bob');
```

### The stored procedure

```sql
CREATE OR ALTER PROCEDURE dbo.TransferFunds
    @FromAccountID INT,
    @ToAccountID   INT,
    @Amount        DECIMAL(18,2),
    @NewFromBalance DECIMAL(18,2) OUTPUT   -- returns resulting balance to caller
AS
SET NOCOUNT ON;
SET XACT_ABORT ON;

-- Input validation before touching any data
IF @Amount <= 0
    THROW 50001, 'Transfer amount must be positive.', 1;

IF @FromAccountID = @ToAccountID
    THROW 50002, 'Source and destination accounts must differ.', 1;

BEGIN TRY
    BEGIN TRANSACTION;

    -- Debit source (the CHECK constraint on Balance catches insufficient funds)
    UPDATE dbo.Account
    SET    Balance -= @Amount
    WHERE  AccountID = @FromAccountID;

    IF @@ROWCOUNT = 0
        THROW 50003, 'Source account not found.', 1;

    -- Credit destination
    UPDATE dbo.Account
    SET    Balance += @Amount
    WHERE  AccountID = @ToAccountID;

    IF @@ROWCOUNT = 0
        THROW 50004, 'Destination account not found.', 1;

    -- Audit row
    INSERT dbo.TransferAudit (FromAccountID, ToAccountID, Amount)
    VALUES (@FromAccountID, @ToAccountID, @Amount);

    -- Return the new source balance to the caller
    SELECT @NewFromBalance = Balance
    FROM   dbo.Account
    WHERE  AccountID = @FromAccountID;

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK TRANSACTION;

    -- Re-raise: let the caller see the original error number and message
    THROW;
END CATCH;
```

### Calling it

```sql
-- Happy path
DECLARE @Result DECIMAL(18,2);

EXEC dbo.TransferFunds
    @FromAccountID  = 1,
    @ToAccountID    = 2,
    @Amount         = 200.00,
    @NewFromBalance = @Result OUTPUT;

SELECT @Result AS AliceNewBalance;   -- 800.00

-- Failure path: overdraft (CHECK constraint on Balance fires)
EXEC dbo.TransferFunds
    @FromAccountID  = 1,
    @ToAccountID    = 2,
    @Amount         = 999.00,    -- Alice only has 800 after the first transfer
    @NewFromBalance = @Result OUTPUT;

-- Error is raised; verify balances are unchanged
SELECT AccountID, Balance FROM dbo.Account;
```

### A scalar function (and the inlineable alternative)

```sql
-- Scalar UDF: works, but may serialize on older compat levels
CREATE OR ALTER FUNCTION dbo.GetAccountBalance (@AccountID INT)
RETURNS DECIMAL(18,2)
AS
BEGIN
    DECLARE @Balance DECIMAL(18,2);
    SELECT @Balance = Balance FROM dbo.Account WHERE AccountID = @AccountID;
    RETURN @Balance;
END;

-- Usage (potentially one seek per row in the outer query)
SELECT AccountID, dbo.GetAccountBalance(AccountID) AS Balance
FROM   dbo.Account;

-- Inline TVF alternative: optimizer sees through it
CREATE OR ALTER FUNCTION dbo.GetAccountRow (@AccountID INT)
RETURNS TABLE
AS
RETURN
    SELECT Balance FROM dbo.Account WHERE AccountID = @AccountID;

-- Usage: CROSS APPLY, single plan
SELECT a.AccountID, b.Balance
FROM   dbo.Account AS a
CROSS APPLY dbo.GetAccountRow(a.AccountID) AS b;
```

### An AFTER trigger for audit (use sparingly)

```sql
CREATE OR ALTER TRIGGER dbo.trg_Account_AfterUpdate
ON dbo.Account
AFTER UPDATE
AS
SET NOCOUNT ON;

-- Guard: only fires when Balance actually changed
IF NOT UPDATE(Balance) RETURN;

-- Must handle multi-row: join inserted/deleted, do not use TOP 1
INSERT dbo.TransferAudit (FromAccountID, ToAccountID, Amount, TransferredAt)
SELECT
    d.AccountID,
    i.AccountID,
    i.Balance - d.Balance,
    SYSUTCDATETIME()
FROM inserted AS i
JOIN deleted  AS d ON i.AccountID = d.AccountID
WHERE i.Balance <> d.Balance;
```

Note: this trigger overlaps with the explicit audit INSERT in the procedure. In a real system, pick one mechanism; do not double-write.

### Dynamic SQL done safely

```sql
-- Suppose you need to query a table whose name is a parameter
-- WRONG — injectable
CREATE PROCEDURE dbo.GetFromTable_Unsafe @TableName NVARCHAR(128)
AS
    EXEC('SELECT * FROM ' + @TableName);

-- RIGHT — validate + sp_executesql with QuoteName
CREATE OR ALTER PROCEDURE dbo.GetFromTable_Safe @TableName NVARCHAR(128)
AS
SET NOCOUNT ON;

-- Validate against catalog; reject unknown names entirely
IF NOT EXISTS (
    SELECT 1 FROM sys.tables
    WHERE OBJECT_NAME(object_id) = @TableName
      AND SCHEMA_NAME(schema_id) = 'dbo'
)
    THROW 50010, 'Unknown table name.', 1;

DECLARE @sql NVARCHAR(MAX) =
    N'SELECT * FROM dbo.' + QUOTENAME(@TableName);

EXEC sp_executesql @sql;
```

`QUOTENAME` wraps the name in brackets and escapes embedded brackets, preventing injection even for object names. Combine it with the catalog check for defense in depth.

---

## Pitfalls

### 1. Missing XACT_STATE() check in CATCH → silent partial commit

**Mistake:** Issuing `ROLLBACK` unconditionally when `XACT_STATE()` is 0 (no active transaction) raises error 3903 and aborts the CATCH block before re-raising your original error.

**Fix:** Always guard the rollback:
```sql
IF XACT_STATE() <> 0
    ROLLBACK TRANSACTION;
```

---

### 2. Calling ROLLBACK inside CATCH when you didn't BEGIN TRANSACTION

**Mistake:** A procedure calls a helper that has its own TRY/CATCH with `ROLLBACK`, but the outer caller also has a transaction. The inner ROLLBACK rolls back **everything**, including the outer transaction's work. The outer CATCH then sees `XACT_STATE() = 0` and does nothing — data is partially applied.

**Fix:** Use savepoints for nested rollback points, or restructure so that only the outermost caller manages transactions. A common pattern is the "nested transaction guard":
```sql
DECLARE @IsOuterTransaction BIT = 0;
IF @@TRANCOUNT = 0
BEGIN
    SET @IsOuterTransaction = 1;
    BEGIN TRANSACTION;
END

-- ... work ...

IF @IsOuterTransaction = 1
    COMMIT TRANSACTION;
```
Inside CATCH, only rollback if you were the one who opened the transaction.

---

### 3. Scalar function in WHERE or JOIN ON → per-row execution

**Mistake:**
```sql
SELECT * FROM dbo.Orders WHERE dbo.IsHighValue(OrderID) = 1;
```
The function executes once per row in `Orders`, cannot use an index on the column it reads inside, and prevents parallelism.

**Fix:** Inline the logic, use an inline TVF with CROSS APPLY, or (if on SQL Server 2019+ with compatible compat level) verify inlining is occurring via `sys.dm_exec_function_stats` and the execution plan.

---

### 4. Trigger written for single-row, breaks on multi-row DML

**Mistake:**
```sql
DECLARE @ID INT = (SELECT AccountID FROM inserted); -- fails silently on multi-row
```

**Fix:** Always write triggers as set-based operations against `inserted` and `deleted` as full tables, not as variables holding a single value.

---

### 5. Forgetting SET NOCOUNT ON → ORM confusion or rowcount misreads

**Mistake:** A procedure with five UPDATE statements sends five "1 row(s) affected" messages. Some ORMs interpret the last message's rowcount as the total result, producing incorrect `ExecuteNonQuery()` return values or triggering "concurrency violation" exceptions.

**Fix:** `SET NOCOUNT ON;` as the first line of every procedure and trigger.

---

### 6. Table variable statistics blindness on large result sets

**Mistake:**
```sql
DECLARE @Work TABLE (OrderID INT, Amount DECIMAL(18,2));
INSERT @Work SELECT OrderID, Amount FROM dbo.Orders WHERE Year = 2024;
-- @Work has 200,000 rows; optimizer thinks 1 row
SELECT * FROM dbo.Customers c JOIN @Work w ON c.CustomerID = w.OrderID;
```
The join plan is built for 1 estimated row: a nested loops join that scans Customers 200,000 times.

**Fix:** Use `#Work` (temp table) instead; the optimizer can read its statistics and choose a hash join or merge join.

---

### 7. Parameter sniffing biting a procedure after a "bad" first compilation

**Mistake:** During a low-traffic period, a procedure is first compiled for an atypical parameter value (e.g., a date range covering 90% of the table). The resulting full-scan plan is cached and used by everyone else.

**Fix (for diagnosis):** `OPTION (RECOMPILE)` on the problematic query inside the proc forces a fresh plan per execution. For a permanent fix, evaluate `OPTIMIZE FOR`, multiple procedures for distinct access patterns, or (SQL Server 2022+) Parameter Sensitive Plan optimization, which the optimizer can do automatically for some patterns. Full diagnosis requires reading the execution plan — see Lesson 7.

---

### 8. Dynamic SQL losing the transaction context

**Mistake:**
```sql
BEGIN TRANSACTION;
EXEC sp_executesql N'UPDATE dbo.Foo SET X = 1';
ROLLBACK;
-- Did the UPDATE roll back?
```
Yes, it did — `sp_executesql` runs in the same session and inherits the active transaction. But if the dynamic SQL inside `EXEC` raises an error and you are not catching it, the transaction can be left open, blocking other sessions indefinitely.

**Fix:** Wrap dynamic SQL execution in its own TRY/CATCH when calling it inside a transaction, and handle the error appropriately before returning.

---

## Terms Used

**Stored procedure** — A named, compiled, and cached T-SQL batch stored in the database. Accepts parameters, can perform DML, and participates in transactions.

**Scalar function (SF)** — A UDF that returns a single typed value. Can be called inline in queries but historically executes row-by-row. Eligible for inlining by the optimizer in SQL Server 2019+ under certain conditions.

**Inline table-valued function (iTVF)** — A UDF whose body is a single SELECT statement returning a table. The optimizer inlines its body into the calling query, enabling full optimization including index use and parallelism.

**Multi-statement table-valued function (mTVF)** — A UDF that populates a declared table variable over multiple statements. The optimizer cannot see inside; avoid in high-row-count scenarios.

**AFTER trigger** — A trigger that fires after the DML statement and constraint checks complete, within the same transaction.

**INSTEAD OF trigger** — A trigger that fires in place of the DML statement, preventing the original statement from executing. Used to make views updatable.

**`inserted` / `deleted`** — Logical tables available inside a trigger holding the new (inserted) and old (deleted) row images of the rows affected by the triggering statement.

**TRY/CATCH** — T-SQL structured error handling. Statements in BEGIN TRY are monitored; severity-11+ errors jump to BEGIN CATCH.

**XACT_STATE()** — Function returning the state of the current transaction: 1 (open, committable), -1 (open, uncommittable/doomed), 0 (no transaction). Must be checked inside CATCH before deciding to commit or roll back.

**THROW** — Statement (SQL Server 2012+) that raises an error or re-raises the caught error with its original metadata. Preferred over RAISERROR in new code.

**RAISERROR** — Older mechanism for raising errors with custom messages and severity levels. More flexible formatting options than THROW; does not re-raise original error metadata as cleanly.

**Parameter sniffing** — The behavior where SQL Server compiles a procedure plan optimized for the parameter values present at first compilation, then reuses that plan for all subsequent calls regardless of parameter values.

**Plan cache** — In-memory store of compiled query plans. Procedures are cached by object ID; ad-hoc SQL is cached by exact string match. Parameterization improves cache reuse.

**SET NOCOUNT ON** — Suppresses "rows affected" messages from DML statements inside a batch or procedure.

**SET XACT_ABORT ON** — Causes SQL Server to automatically roll back the current transaction if a statement raises a runtime error. Simplifies error handling by ensuring no half-committed state is possible when CATCH is reached.

**`sp_executesql`** — System procedure for executing parameterized dynamic SQL. Parameters are bound outside the SQL string, preventing injection and enabling plan cache reuse.

**QUOTENAME** — Function that wraps an identifier in brackets and escapes embedded brackets, safe for use when building dynamic SQL with runtime object names.

**Output parameter** — A procedure parameter declared with the OUTPUT keyword. The procedure writes a value to it; the caller reads the value after execution.

**Return code** — The integer value a procedure passes to the RETURN statement. Accessible to callers via the procedure call syntax. Conventional: 0 = success, nonzero = failure.

**Temp table (`#t`)** — A temporary table in tempdb with session scope. Has statistics; rolled back with enclosing transactions.

**Table variable (`@t`)** — A variable holding a table in memory (physically in tempdb). No user-visible statistics; survives ROLLBACK; scoped to the current batch.

**`@@ROWCOUNT`** — Session variable set after every DML statement to the number of rows affected. Useful for detecting "not found" conditions (0 rows updated).

**`XACT_ABORT`** — See SET XACT_ABORT ON above.

---

## Going Deeper

**Parameter sniffing in depth** — This lesson introduced sniffing as a naming concept. Lesson 7 (The Query Optimizer, Execution Plans, and Statistics) shows you how to read an actual execution plan, compare estimated vs. actual row counts, and pinpoint sniffing as the root cause vs. stale statistics vs. a genuinely bad plan shape.

**Index design inside procs** — The proc you wrote issues several point-lookup queries. Whether they use seeks or scans depends entirely on what indexes exist. Lesson 6 covers clustered and nonclustered index design, covering indexes, and the read/write trade-off — completing the picture of why a fast-looking proc can still be slow.

**Concurrency and locking inside transactions** — The `TransferFunds` procedure holds row locks for the duration of its transaction. If two sessions transfer simultaneously and touch the same accounts in opposite order, they can deadlock. Lesson 8 explains isolation levels, lock granularity, and how to diagnose and resolve deadlocks.

**Query Store for proc regression tracking** — SQL Server's Query Store captures plans and runtime statistics per query over time. After a statistics update forces a recompile and produces a worse plan, Query Store lets you identify the regression, force the previous plan, and track the fix. Lesson 9 covers this workflow.

**`CREATE OR ALTER` vs. schema migration tools** — For production deployments, raw `CREATE OR ALTER` in a script works but offers no rollback. Tools like Flyway, Liquibase, or DbUp version your schema migrations and track which scripts have run. As your codebase grows, consider adopting one.

> **Bridge to Lesson 6:** You now know how to write a procedure that correctly performs and protects a unit of work. The next question is whether that procedure is *fast*. Speed at the database layer is almost entirely a function of indexes — how SQL Server finds rows without reading every page. Lesson 6 opens the B-tree and shows you how to design indexes deliberately rather than by guesswork.
