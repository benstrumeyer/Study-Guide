# Rung 4 — Sargability: Writing Queries an Index Can Use

> **The index isn't broken — the query is**: Most "why isn't my index working?" mysteries are query-shape problems. Learn to spot predicates that hide the column from the index, predict sargability by eye, and rewrite into a form the index can actually use.

**Tier:** Novice  ·  **Lesson handle:** A real non-sargable predicate shown to leave the index unused in the plan, then rewritten (or given an expression index) and shown to use the index — with the before/after plans side-by-side.

---

## Intuition

Imagine you keep an address book sorted alphabetically by last name. The whole point of that sorting is that you can open the book roughly in the middle, decide whether "Miller" comes before or after the name you're hunting, and cut your search space in half — then in half again, then again. In a few flips you've landed on the right page. That's the entire value of the sorted structure.

Now someone asks you to find everyone whose last name, spelled backwards, starts with the letter "N." Nhoj. Nos. Nnamredla. The sort order of the forward spellings is completely useless. You have no choice but to read every single entry in the book from the first page to the last, flip each name, and check. The book is still physically sorted. The index is still there. But the question you're being asked doesn't match the thing the book is sorted on. You've lost all leverage.

That is exactly what happens when you write a SQL predicate that wraps the indexed column in a function or arithmetic. The database has built an index on the raw column value — the forward spelling. Your query asks about a transformation — the backwards spelling. The index is sitting right there, perfectly built, and it cannot help at all.

This concept has a name: **sargability**. A predicate is sargable when the index can turn it into a range seek — a direct jump to the first matching entry, followed by a linear walk forward until matches stop. A predicate is non-sargable when the index cannot do that, and the engine must fall back to scanning every row.

The good news: once you understand what makes a predicate non-sargable, you develop a feel for it. You can look at a WHERE clause and predict, in ten seconds and before running a single EXPLAIN, whether the index is going to be used. That predictive skill is what this lesson builds.

---

## What's Actually Happening

### What "sargable" means, precisely

The word comes from the IBM System R research project of the 1970s. "SARG" stood for "Search ARGument." A predicate was called sargable if it could be expressed as a comparison that an index range scan could satisfy directly — meaning the predicate could be stated as: "give me all entries whose key falls between these two boundary values."

A standard equality check is sargable: `WHERE email = 'alice@example.com'` says "find the one entry whose key is exactly this value." The index walks directly to it.

A range check is sargable: `WHERE created_at >= '2024-01-01' AND created_at < '2024-02-01'` says "find all entries whose key falls in this window." The index jumps to the first entry that is at or after the start, walks forward, and stops when it crosses the end. No scanning of unrelated rows.

A function applied to the column is not sargable: `WHERE DATE(created_at) = '2024-01-15'` says "for every row, compute this derived value, then check it." The derived value is not in the index. There is no shortcut.

### The index is sorted on the raw column

To understand why function wrapping breaks things, you need a clear picture of what an index physically is.

An index is a separate data structure — conceptually a sorted list — containing a copy of the indexed column's values alongside pointers back to the original rows. When you define an index on `email`, the database stores entries sorted lexicographically by the raw email string. When you query with `WHERE email = 'alice@example.com'`, the engine can do a binary search — or the equivalent B-tree traversal — directly on that sorted structure. It is extremely fast.

When you query with `WHERE LOWER(email) = 'alice@example.com'`, the engine faces a problem. The index is sorted by the raw email values — possibly `Alice@example.com`, `ALICE@EXAMPLE.COM`, `alice@example.com` — scattered at different positions because the raw strings sort differently. There is no range in the raw-value index that corresponds cleanly to "all rows where the lowercased value equals this." The engine cannot use the index as a range structure. It must read every row, apply `LOWER()` to the raw value, and compare. The index is useless.

### The big offenders

There are four families of predicates that reliably kill index use.

**1. Function or arithmetic applied to the column.**

Any time you wrap the column — the left side of the comparison — in a function or arithmetic operation, you have almost certainly made the predicate non-sargable. Classic examples:

- `WHERE LOWER(email) = ?` — lower-cases the column, not the constant
- `WHERE UPPER(username) = ?` — same problem
- `WHERE DATE(created_at) = ?` or `WHERE created_at::date = ?` — strips the time component by casting the column
- `WHERE YEAR(created_at) = 2024` — extracts year from the column
- `WHERE col + 1 = ?` or `WHERE col * 2 > ?` — arithmetic on the column
- `WHERE LENGTH(description) > 100` — derived value not in the index

In every case, the column is being transformed before comparison. The index holds untransformed values. The engine cannot use it.

**2. Implicit type mismatch.**

This one is sneaky because you often can't see it without inspecting the schema. It happens when the column is one type and the constant you're comparing against is a different type — and the database resolves the mismatch by casting the column, not the constant.

A common example: a column defined as `VARCHAR` (a string type) that stores user IDs which happen to look like numbers. A query written as `WHERE user_id = 12345` with an integer literal is comparing a string column to an integer. Many databases will implicitly cast the entire column to integer before comparing, making the index unusable. Others will cast the literal instead, which preserves sargability. The behavior is engine-specific, which is why this bug hides.

Another version: a column stored as `CHAR(10)` being compared against a `VARCHAR` constant in a database that resolves the difference by padding — the transformation happens on the column side.

The lesson: always match the literal type to the column type. If the column is a string, quote the literal. If the column is an integer, don't quote it. When in doubt, cast the constant, not the column.

**3. Leading-wildcard LIKE.**

`LIKE 'foo%'` is sargable. `LIKE '%foo'` is not. This asymmetry confuses people, but it falls directly out of the sort-order logic.

An index on a text column is sorted lexicographically — alphabetically, character by character from left to right. `LIKE 'foo%'` means "starts with foo," which is a range: everything from `foo` up to `fop` (the next string after any string beginning with `foo`). That range exists cleanly in a left-to-right sorted structure. The engine jumps to the first entry starting with `foo` and reads forward until the strings stop matching. Index used.

`LIKE '%foo'` means "ends with foo." There is no contiguous range in a left-to-right sorted index that represents "all strings ending with foo." Strings ending with `foo` are scattered everywhere: `abcfoo`, `xfoo`, `zzzfoo`. The engine must read every entry and check. Index useless.

`LIKE '%foo%'` (substring anywhere) is similarly useless to a standard index.

This is also why user-facing search boxes that start with a wildcard — the classic "search by partial name" UI that sends `'%' + userInput` to the database — tend to cause full table scans. The developer adds an index, sees no improvement, and concludes the index is broken. It's not. The query shape is wrong.

**4. OR across multiple non-indexed columns.**

This is slightly different from the others but worth mentioning here. An `OR` condition across two columns — `WHERE status = 'active' OR role = 'admin'` — can defeat index use even when both columns are individually indexed. The engine would need to union two separate index scans, which is sometimes done but often not chosen because the estimated cost is unfavorable. This becomes a bigger problem at advanced rungs; flag it as something to be aware of.

### Applying a function to the constant is fine

This is the thing people get backwards most often. The restriction is on the column side, not the constant side. Applying a transformation to the constant — the literal value — is perfectly sargable.

`WHERE email = LOWER('Alice@EXAMPLE.COM')` — the function is applied to the constant. The index holds raw email values. The constant is lowercased once, before the query runs, and the result (`alice@example.com`) is then compared against the raw index values. The index is fully usable.

`WHERE created_at >= '2024-01-01'::timestamp` — the cast is on the constant, not the column. Fine.

The mental model: the engine reads the constant expression once, collapses it to a single value, and then uses that value as the boundary for an index range scan on the raw column. The column is never touched until rows are returned.

### The range rewrite for date truncation

The most common case where people accidentally apply a function to the column is date truncation. They want all rows from a given calendar day, and they write:

```sql
-- Non-sargable: casts the column to a date
WHERE DATE(created_at) = '2024-01-15'
WHERE created_at::date = '2024-01-15'
WHERE TRUNC(created_at) = '2024-01-15'
```

The fix is to express the same intention as a range on the raw column:

```sql
-- Sargable: bounds the column in its native type
WHERE created_at >= '2024-01-15 00:00:00'
  AND created_at <  '2024-01-16 00:00:00'
```

The two formulations return identical results (assuming no future-dated rows and no timezone complications). The second formulation leaves `created_at` completely untouched; the index can perform a range scan directly. This pattern generalizes: anytime you're truncating or extracting from a datetime column, ask yourself whether you can express it as a range on the original column instead.

### When you cannot rewrite: expression indexes

Sometimes the query shape is genuinely fixed and cannot be rewritten. The classic example is case-insensitive email lookup. The application stores emails in mixed case (`Alice@Example.Com`), and every lookup needs to match case-insensitively. You cannot change the lookup to operate on raw values. You cannot change the stored data without touching the whole table and every insert.

The escape hatch is an **expression index** (also called a functional index). Instead of indexing the raw column, you index the result of the transformation:

```sql
-- PostgreSQL example (qualitative — syntax varies by engine)
CREATE INDEX idx_users_email_lower ON users (LOWER(email));
```

This index stores entries sorted by the lowercased email value. Now the query:

```sql
WHERE LOWER(email) = LOWER(?)
```

...becomes sargable, because the index is sorted on exactly the thing being compared. The engine can do a range seek directly against the lowercased values.

Expression indexes are powerful but narrowly focused. An expression index on `LOWER(email)` only helps queries that apply exactly `LOWER()` to `email`. It does not help queries on raw `email`, does not help `UPPER(email)`, and does not help `LOWER(username)`. Each expression you want to make indexable requires its own expression index. Name these clearly so their purpose is obvious to future developers.

The other escape hatch — when the column type itself is causing the mismatch — is to change the column's type to match how it is actually used. If a `VARCHAR` column stores nothing but integers, and you are always comparing it to integer literals, changing the column type to `INTEGER` is cleaner than writing workarounds. This is a schema change with migration implications, but it solves the root cause rather than patching around it.

### Predicting sargability by eye

Before running an EXPLAIN, you can develop a reliable intuition for sargability by asking one question as you read each predicate:

**Is the bare column name, with no transformation applied, directly facing the comparison operator?**

Walk through the WHERE clause predicate by predicate. For each one, find the column reference and check whether anything wraps it. If the column appears as `col = ?` or `col >= ? AND col < ?` or `col LIKE 'prefix%'`, the index can almost certainly be used (assuming the index exists and is on the right column). If the column appears as `FUNCTION(col) = ?` or `col + N = ?` or `col::other_type = ?`, the index is almost certainly not being used.

This visual scan takes seconds and is accurate for the vast majority of cases. You build it into your habit: when you write or review a WHERE clause, your eye naturally checks whether each column is bare.

---

## The Workflow (copy this)

Follow these steps whenever you suspect a predicate is keeping an index from being used.

**Step 1: Find the predicate candidates.**
List every condition in the WHERE clause and any ON clauses in JOINs. These are the candidates to check for sargability.

**Step 2: Apply the bare-column test to each predicate.**
For each predicate, ask: "Is the column bare — unmodified, unwrapped — on one side of the comparison operator?" If yes, it passes. If no, flag it.

**Step 3: For flagged predicates, identify the reason.**
Categorize the problem: function/arithmetic on the column, type mismatch, or leading wildcard. The fix depends on the category.

**Step 4: Attempt a rewrite.**
- If it's a function/arithmetic, look for a range rewrite: express the same condition as bounds on the raw column.
- If it's a type mismatch, cast the constant (the literal), not the column.
- If it's a leading wildcard, consider whether the wildcard is actually required. If the user is searching "contains X," full-text search or a trigram index may be the real solution (beyond this rung, but flag it).

**Step 5: If a rewrite is not possible, consider an expression index.**
Build the index on the exact expression your query applies to the column. Update the query to use the same expression on both sides.

**Step 6: Capture the before-plan.**
Before applying any change, run `EXPLAIN` (or `EXPLAIN ANALYZE` on a non-production environment) on the original query and save the output. Look for the scan type on the relevant table: sequential scan = index not used, index scan or index-only scan = index used. Record the estimated (or actual) rows and cost.

**Step 7: Apply the rewrite or create the expression index.**

**Step 8: Capture the after-plan.**
Run the same EXPLAIN command on the rewritten query. Confirm the plan now shows an index scan. Compare the estimated rows and cost to the before-plan.

**Step 9: Verify correctness.**
Run both the original and rewritten queries on a representative sample of data. Confirm they return identical results. The rewrite is only valid if the semantics are unchanged.

**Step 10: Document the pair.**
Record both the original predicate, why it was non-sargable, the rewritten predicate, and the before/after plans. This is your lesson artifact.

---

## Produce the Artifact

Your artifact for this lesson is a documented before/after pair. The template below shows the structure. Fill it in with a real query from your own work, or construct a representative example using a schema you control.

```
=== SARGABILITY AUDIT RECORD ===

Table: <table name>
Column: <column name>
Index: <index name or definition>

--- BEFORE (non-sargable) ---

Query predicate:
  WHERE <the original predicate>

Reason it is non-sargable:
  [ ] Function/arithmetic wraps the column: <name the function>
  [ ] Type mismatch: column is <type>, literal is <type>
  [ ] Leading wildcard: LIKE '<pattern>'

EXPLAIN output (key line):
  -> <Seq Scan / Full Table Scan on <table>> (rows=<N> ...)
     Filter: <predicate as shown in plan>

--- AFTER (sargable rewrite) ---

Rewritten predicate:
  WHERE <new predicate>

Why it is now sargable:
  <one sentence: the bare column is compared to a constant of matching type>

OR (if expression index used instead of rewrite):
  Expression index created:
    CREATE INDEX <name> ON <table> (<expression>);
  Query uses index expression:
    WHERE <expression> = <constant>

EXPLAIN output (key line):
  -> <Index Scan using <index> on <table>> (rows=<N> ...)
     Index Cond: <predicate>

--- OUTCOME ---
Estimated rows (before): <N>
Estimated rows (after):  <N>
Plan change observed:    Seq Scan -> Index Scan
Correctness verified:    [ ] Yes — identical result sets on test data

Notes:
  <any caveats, e.g. timezone assumptions in the date range rewrite>
```

Complete this template fully. The goal is not just to make the index work; it is to understand exactly why the original predicate blocked it and exactly why the rewrite fixes it. The record should be self-explanatory to someone reading it three months later.

---

## Pitfalls

**Pitfall 1: Casting the column instead of the literal.**

The tell: you see something like `WHERE CAST(user_id AS INTEGER) = 12345` and assume the problem is solved because you "did the cast." But you cast the column, which still forces a transformation of every row. The index is still useless.

Fix: cast the constant, not the column. `WHERE user_id = CAST(12345 AS VARCHAR)` leaves the column bare and compares it to a properly typed literal. Better still, fix the application code to pass the correct type in the first place so no runtime cast is needed anywhere.

**Pitfall 2: OR across indexed columns defeating the index.**

The tell: you have indexes on both `status` and `created_at`, you write `WHERE status = 'active' OR created_at > ?`, and EXPLAIN shows a sequential scan anyway.

Fix: an OR across different columns is hard for the planner to satisfy with indexes because it would need to union the results of two separate index scans and deduplicate. Sometimes the planner does this (Postgres calls it a BitmapOr); often it decides a seq scan is cheaper. Rewrite to a UNION ALL of two separate queries — each with a single-column predicate — when you need maximum control. Alternatively, evaluate whether the OR is the right relational expression for the intent. This is a topic explored further at rung 7 (statistics and plan shapes).

**Pitfall 3: Implicit collation or encoding coercion hidden by the driver.**

The tell: the query looks fine, the column is VARCHAR, the literal is a string, but EXPLAIN still shows a seq scan. The column has a collation that doesn't match the database default, or the driver is passing a different encoding, and the database is silently casting the column to normalize.

Fix: check `EXPLAIN` carefully for filter conditions that show a type cast you didn't write. Look at the column's definition — especially its collation — and ensure the application passes values in the same collation. This is uncommon but deeply frustrating when it occurs because it's invisible in the SQL text.

**Pitfall 4: Assuming an expression index covers every query that touches that expression.**

The tell: you create `INDEX ON users (LOWER(email))` and then find that `WHERE email ILIKE ?` (case-insensitive LIKE in PostgreSQL) or `WHERE UPPER(email) = ?` still does a seq scan. You expected the expression index to cover any case-insensitive comparison.

Fix: an expression index is very literal. It indexes `LOWER(email)` and only helps queries that compare `LOWER(email)` to a constant. `ILIKE` uses a different code path. `UPPER()` produces a different expression. Each one needs its own index or a query rewrite to match the expression that is indexed. Be explicit about which queries you are targeting and write a test for each.

**Pitfall 5: Leading wildcards from user search input.**

The tell: a search box sends user input to the backend, which appends a wildcard on both sides: `LIKE '%' + userInput + '%'`. Performance is fine in development with small data, catastrophic in production with millions of rows. An index exists on the column and provides zero benefit.

Fix: if you need substring search, a standard B-tree index cannot help you. Options include: anchoring the search to a prefix if the use case allows it (left-to-right search only), adding a trigram index (GIN on `pg_trgm` in Postgres, FULLTEXT in MySQL), or routing to a purpose-built search system. This is an architectural boundary: the standard index is simply the wrong tool for substring search, and no amount of rewriting will make it sargable.

**Pitfall 6: Forgetting that sargability is necessary but not sufficient.**

The tell: you confirm the predicate is sargable, but the plan still shows a seq scan. You conclude sargability analysis is wrong.

Fix: sargability tells you the predicate *can* use an index; it does not guarantee the planner *will* choose to. The planner might estimate that the table is small enough that a seq scan is cheaper, or that selectivity is so low that a seq scan beats random I/O. Check whether the index exists at all, whether statistics are up to date, and what the selectivity estimate is. Rung 7 covers the statistics side in depth. Sargability is the prerequisite; planner statistics drive the final choice.

---

## Terms Used

- **Sargable** — describes a predicate that can be turned into an index range scan. The predicate compares the bare column value to a constant boundary, allowing the index to jump to the start of the matching range and walk forward.

- **Non-sargable predicate** — a predicate the index cannot serve because a function or arithmetic wraps the column, a type mismatch triggers a hidden column-side conversion, or a leading wildcard offers no left anchor for a left-to-right sorted index.

- **Expression (functional) index** — an index built on a transformation of a column, such as `LOWER(email)`, used when a query always applies that transformation and a rewrite to the raw column is not possible.

- **Leading wildcard** — a LIKE pattern that begins with `%` (for example `LIKE '%foo'`), which an index cannot use because the sorted structure has no contiguous range corresponding to "ends with."

- **Implicit type mismatch** — comparing a column and a literal of different types, where the database resolves the difference by converting the column rather than the literal, silently preventing index use.

- **Index scan** — a plan operation that uses an index to locate matching rows without scanning every page of the table.

- **Sequential scan (full table scan)** — a plan operation that reads every page of a table; what you fall back to when an index cannot be used.

- **Selectivity** — the fraction of rows a predicate keeps; high selectivity (few rows survive) favors an index; low selectivity (most rows survive) may make a seq scan cheaper.

- **EXPLAIN** — a command that shows the query plan the database intends to use, with the planner's pre-run estimates of cost and row counts.

- **EXPLAIN ANALYZE** — a command that runs the query and reports the actual plan with real row counts and timings, so you can compare estimates to reality.

- **Index** — a sorted side-structure holding a copy of one or more columns plus pointers to rows, used to locate rows without scanning every page.

- **Write-side cost (index maintenance)** — the work of updating every index on each insert, update, or delete; expression indexes carry this cost just like regular indexes.

---

## Going Deeper

**Read:**
You have now handled the single-column case: one predicate, one column, one index. The next natural question is: what happens when the query has multiple WHERE conditions, or needs to sort by a column, or reads many columns? The answer is composite, covering, and partial indexes — the topic of rung 5.

**Practice:**
Take three queries from a codebase you have access to — any queries that touch a table with a meaningful number of rows. Apply the bare-column test to every predicate. Write down whether each is sargable and why. If any fail, attempt the rewrite and capture the before/after plan. One example where you see a real seq-scan-to-index-scan flip will cement this lesson more firmly than ten examples on paper.

**Bridge to Rung 5:**
Rung 5 asks a more refined question: given that the predicate is sargable, is the *shape* of the index right? A composite index on `(a, b)` can be used by a query filtering on `a` alone, but not one filtering on `b` alone. An index can sometimes answer a query entirely without touching the table — if it includes every column the query reads. A partial index built on a subset of rows can be far smaller and cheaper. These are questions about fitting the index to the full query, not just making individual predicates sargable. Sargability is the floor; rung 5 optimizes above it.
