# L07 — Statistics, Estimates, and Why the Plan Is Wrong

> **The planner navigates by a map, not by looking out the window**: when the map is wrong, even a perfect routing algorithm picks the wrong road.

**Tier:** Advanced  ·  **Lesson handle:** A query with a large estimate-vs-actual row mismatch: the cause diagnosed (stale stats / correlated columns / skew), the matching fix applied, and the estimate and plan shown to change — with one sentence on the selectivity error that misled the planner.

---

## Intuition

Picture a GPS navigation app. The app does not watch live traffic out your window. It works from a map that was downloaded and cached — a snapshot of roads and conditions gathered by data teams at some earlier point. Most of the time the map is good enough and the routing is fine. But occasionally the map thinks a freeway exit is still open when it was closed for construction six months ago. The app confidently routes you onto the ramp. You drive half a mile and hit a dead end. The algorithm was perfectly rational given the map. The map was just wrong.

The query planner is the GPS. Your live data is the road outside the window. The statistics the database collects — histograms, row counts, most-common-value lists — are the downloaded map. The planner never counts rows in your data while it is building a plan; it reads the cached map and does math on it. If the map is accurate, the plan is usually good. If the map is stale, skewed, or blind to correlations between columns, the planner will route a query down a dead end with the same confidence it would have had if the map were perfect.

The advanced optimizer does not add an index and hope for the best. They read the plan's estimates, find the place where the map diverged from the road, diagnose why the map is wrong, and correct the map. Correcting the map is sometimes a one-line command. The plan improves immediately, no index needed.

---

## What's actually happening

### The statistics the planner builds from

Every major relational database maintains a statistics catalog — a set of tables or system views that describe the shape of your data without storing the data itself. These statistics are gathered by an explicit analyze step (called `ANALYZE` in PostgreSQL, `UPDATE STATISTICS` in SQL Server, `ANALYZE TABLE` in MySQL/MariaDB, `DBMS_STATS.GATHER_TABLE_STATS` in Oracle). Most databases also run this step automatically in the background, but the timing and thresholds vary.

The key statistics the planner consults are:

**Row count.** The total number of rows in the table as of the last analyze. This single number anchors all cardinality estimates. If a bulk load doubled the table's size and analyze has not run since, every estimate the planner makes will be anchored to half the real data.

**Histogram.** A per-column summary of the value distribution. Rather than listing every possible value, the histogram divides the column's range into buckets and records roughly how many rows fall in each bucket. When you write `WHERE created_at BETWEEN '2024-01-01' AND '2024-03-31'`, the planner consults the histogram to estimate what fraction of rows fall in that range. If the distribution is roughly uniform the histogram is very accurate; if a single value accounts for seventy percent of rows and the histogram smoothed over it, the estimate can be off by orders of magnitude.

**Most-common values (MCV).** For columns with heavy repetition, the planner tracks the most frequent values and their exact frequencies separately from the histogram. This is what lets the planner know that `status = 'active'` returns sixty percent of an `orders` table while `status = 'refunded'` returns two percent, and choose different plans accordingly. Without an MCV list the planner would assume uniform distribution and divide one by the number of distinct values, which would be wildly wrong for either predicate.

**Distinct-value count (n_distinct).** An estimate of how many distinct values exist in the column. This is the denominator in the simplest selectivity formula. If the planner thinks a column has one thousand distinct values and you filter for a single value, it estimates one-in-a-thousand rows — a selectivity of 0.001. If the real count is ten, the estimate is off by two orders of magnitude.

### Selectivity and cardinality: the two numbers that drive every plan choice

**Selectivity** is the fraction of rows a predicate retains. A predicate that matches every row has selectivity 1.0. One that matches one row in a million has selectivity 0.000001. The planner computes selectivity for every predicate in your `WHERE` clause using the statistics above.

**Cardinality** is the absolute count of rows the planner expects to flow out of a plan node. It is: `(selectivity) × (row count of the input)`. Cardinality estimates propagate up the plan tree — each node's estimate feeds into the estimate for the node above it. An error at a leaf node compounds at every parent.

These two numbers determine everything downstream. A low cardinality estimate at a scan node tells the planner "this will produce a handful of rows" — and a handful of rows is the criterion for choosing an index scan over a sequential scan, and for choosing a nested loop join over a hash join. Get the cardinality wrong and the plan choice flips. A node that was supposed to output twenty rows but actually outputs two hundred thousand will drag the entire plan with it.

### Reading actual versus estimated rows: the master diagnostic skill

When you run `EXPLAIN ANALYZE` (or the equivalent in your engine), every plan node shows two row counts side by side: the planner's estimate and the actual count that was measured when the query ran. For a node that behaves as expected these two numbers will be in the same ballpark — within a factor of two or three. When they diverge by an order of magnitude or more, that node is where the planner's map is wrong.

The technique is straightforward. Look at every node in the plan. Find the node with the largest ratio of actual to estimated (or estimated to actual). That is your target. Everything below it in the tree fed it bad input; everything above it inherited the error. You do not have to fix the plan globally — you have to fix the model at that node.

A rule of thumb: a ratio under three is noise. A ratio between three and ten is worth investigating. A ratio above ten is a problem worth fixing. A ratio above one hundred is almost certainly causing a wrong plan shape — the wrong join type, the wrong join order, a sequential scan where an index was warranted, or an index scan where a sequential scan would be faster.

---

### Cause 1 — Stale statistics

The most common cause of estimate divergence is also the easiest to fix: the statistics were gathered when the data looked different from how it looks now.

This happens most visibly after bulk operations. A table that held one million rows got a load of fifty million rows overnight. The planner's row count is still one million. Every selectivity estimate, every cardinality, every join cost is scaled to one-sixth of reality. The planner may choose a nested loop join that is catastrophically slow at the real scale because a nested loop was perfectly fine at one million rows.

It also happens gradually. A table that starts the year with two hundred thousand rows and grows to eight million by year end may have had statistics refreshed three times during that growth. If the last refresh was at four million rows, the estimates for predicates on recent data will be off, because the histogram was built on the older, smaller population.

**The fix.** Run the analyze step. In PostgreSQL: `ANALYZE table_name;`. In MySQL: `ANALYZE TABLE table_name;`. In SQL Server: `UPDATE STATISTICS table_name;`. In Oracle: gather stats via the `DBMS_STATS` package. The command is fast on small tables and measurable but usually acceptable on large ones, because it works from a sample, not a full scan.

After running analyze, re-run `EXPLAIN ANALYZE`. The estimates at the previously-divergent node should now be much closer to actuals. If they are, you are done — no index, no schema change, just fresher data.

One important follow-up: if the table is large and frequently bulk-loaded, the automatic analyze threshold may not be sensitive enough. Most databases trigger auto-analyze when approximately ten percent of rows have changed. On a table of ten million rows, that threshold is one million changed rows — you may accumulate significant drift before auto-analyze fires. Lowering the threshold for that table, or adding an explicit `ANALYZE` step at the end of your ETL pipeline, is a durable fix.

---

### Cause 2 — Correlated columns

The planner assumes that predicates on different columns are statistically independent. This assumption is usually wrong for columns that naturally move together.

Consider an `addresses` table with a `city` column and a `postal_code` column. Every postal code belongs to exactly one city. If you write `WHERE city = 'Portland' AND postal_code = '97201'`, the planner estimates selectivity as:

```
selectivity(city = 'Portland') × selectivity(postal_code = '97201')
```

Because it multiplies them, it produces a far smaller number than the true selectivity. The predicate `city = 'Portland' AND postal_code = '97201'` matches a large chunk of rows — all the Portland rows that have that code — but the planner's independence assumption makes it think the combined filter is extremely selective, because it multiplied two already-small numbers. The planner estimates fewer rows than actually pass the filter, causing it to choose plans optimized for small row counts: nested loops, index scans, small hash buckets. At actual scale these choices can be disastrously expensive.

```text
Bitmap Heap Scan on addresses  (cost=45.20..612.80 rows=12 width=64)
                                (actual time=0.891..14.203 rows=1840 loops=1)
  Recheck Cond: (city = 'Portland' AND postal_code = '97201')
```
The planner expected 12 rows from multiplying two independent selectivities; the real count was 1,840 — the independence assumption failed.

The same pattern appears anywhere domain logic ties columns together: country and timezone, product category and subcategory, order status and fulfillment date (an order cannot have a fulfillment date if it has never been fulfilled), user role and permission flag.

**The fix.** Databases that support it offer extended statistics or multi-column statistics: a statistic that records the joint distribution of two or more columns together, so the planner knows they are not independent. In PostgreSQL, you create these explicitly:

```sql
CREATE STATISTICS addr_city_postal (dependencies)
    ON city, postal_code
    FROM addresses;
ANALYZE addresses;
```

After this, when the planner sees both columns in a predicate together, it uses the dependency information instead of multiplying independent selectivities. The combined estimate improves substantially. SQL Server and Oracle have their own mechanisms for correlated statistics; the concept and the diagnostic are the same regardless of engine.

---

### Cause 3 — Skewed values

A histogram divides a column's value range into roughly equal-width or equal-frequency buckets and records the average density per bucket. This works well when values are roughly uniformly distributed. It fails when a single value is extraordinarily more common than the others — what practitioners call skew.

Imagine a `transactions` table with a `status` column. Ninety-eight percent of rows have `status = 'settled'`. The remaining two percent are divided among a dozen other statuses. If you query `WHERE status = 'settled'`, the planner may consult the histogram and see a bucket with a high density — but if the MCV list did not capture 'settled' (because the list has a bounded size and other values filled it), the estimate may still be off. Conversely, if you query `WHERE status = 'disputed'` and 'disputed' represents 0.01 percent of rows, the planner must estimate from a histogram bucket that averages across many values and may substantially overestimate how many 'disputed' rows exist.

The direction of the error matters. An overestimate of rows causes the planner to choose plans appropriate for large inputs: sequential scans, hash joins with large build sides. An underestimate causes plans appropriate for small inputs: index scans, nested loops. Neither direction is universally worse, but both cause wrong decisions when the divergence is large.

**Fix considerations.** Increasing the histogram bucket count for a skewed column gives the histogram more resolution to capture hot spots. In PostgreSQL, `ALTER TABLE t ALTER COLUMN status SET STATISTICS 500; ANALYZE t;` increases the target from the default of around one hundred buckets to five hundred for that column specifically. For extreme skew on an equality predicate, a partial index on the uncommon values (which the planner can match at planning time) sidesteps the estimation problem entirely: the partial index's predicate tells the planner exactly which rows it covers.

---

### Cause 4 — Parameter-sensitive plans

When an application sends the same query repeatedly with different parameter values, the database may cache and reuse a single plan for that query shape. This plan was optimized for the first parameter value the planner saw, or for a representative estimate of all parameter values. For most values, the plan will be adequate. For an atypical value — one where the distribution of results is dramatically different — the cached plan can be very wrong.

This is parameter sensitivity. A query that fetches orders for a particular `user_id` might have a perfectly good index-scan plan for any ordinary user who has placed ten orders. But for the one user who is a large enterprise account with fifty thousand orders, the planner is still running the index scan it cached for the ten-order case, even though a sequential scan or a different join order would be faster at that scale.

This cause is subtler than stale stats or correlated columns because the statistics can be perfectly accurate. The problem is that one plan was chosen for many values, and the optimal plan varies by value. The diagnostic is: you see a large estimate-versus-actual divergence, you refresh stats, the estimates do not improve, and the bad behavior disappears when you run the query with a different parameter value.

**Fix considerations.** Options include: hinting the database to re-plan for specific parameter values (using plan hints, `OPTION(RECOMPILE)` in SQL Server, or `PLAN` hints in Oracle); structuring the application to use different query shapes for the outlier case; or, in some engines, enabling adaptive query plans that can detect and recover from mid-execution divergence. This is the most engine-specific of the four causes and requires familiarity with your database's plan caching behavior.

---

### Applying the fix that matches the diagnosis

The critical discipline here is diagnostic specificity. Rung 3 taught you that indexes help when a predicate is selective. That is still true. But the lesson at this rung is that when the planner is choosing the wrong plan because its cardinality estimates are wrong, adding an index does not fix the model. It may accidentally fix the symptom — the plan happens to improve because forcing an index scan reduces cost even with wrong estimates — but the underlying model error remains. The next slow query from the same root cause will require another accidental index, and another.

The matching-fix principle:

| Cause | Root problem | Fix |
|---|---|---|
| Stale statistics | Row counts and histograms are outdated | Run analyze; tune auto-analyze thresholds |
| Correlated columns | Independence assumption inflates selectivity error | Create extended/multi-column statistics |
| Skewed values | Histogram resolution too low for hot values | Increase per-column statistics target; consider partial index |
| Parameter-sensitive plan | One cached plan wrong for atypical parameters | Recompile / hints / adaptive plans |

For each fix, the verification step is the same: re-run `EXPLAIN ANALYZE`, compare the estimate at the previously-divergent node to the actual row count, and confirm the ratio dropped to an acceptable range. If the estimate improved and the plan shape changed (different join type, scan type, or join order), you can see the planner making a better decision directly in the plan output. If the estimate improved but the plan shape did not change, either the plan was already optimal for the data or there is a second divergent node further up the tree.

---

## The workflow (copy this)

1. **Run `EXPLAIN ANALYZE` on the slow query.** Capture the full output. You need both estimates and actuals for every node.

2. **Scan every node for the estimate-to-actual ratio.** Look for: estimated rows, actual rows. Compute the ratio mentally. Any node above 10:1 or 1:10 is a candidate. Flag the worst offender.

3. **Name the divergent node.** Write down: what operation it is (scan, join, aggregate), what table or index it touches, and the ratio.

4. **Check the statistics age.** Look at when analyze last ran on the involved tables. If the data has changed substantially since then, stale stats is the prime suspect. Run analyze and jump to step 8.

5. **Check for correlated columns.** Does the predicate at the divergent node filter on two or more columns that are domain-linked? If yes, extended statistics is the prime suspect.

6. **Check for skew.** Does the predicate filter on a value you know or suspect is unusually common or rare? If yes, skew is the prime suspect.

7. **Check for parameter sensitivity.** Does the bad behavior disappear with a different parameter value, even after fresh stats? If yes, plan caching is the prime suspect.

8. **Apply the matching fix** (refresh stats / add extended stats / increase column stats target / recompile hint).

9. **Re-run `EXPLAIN ANALYZE`.** Verify: the estimate at the previously-divergent node should now be within a small factor of actual. Verify: the overall plan shape has improved (correct scan type, correct join type).

10. **Write one sentence on what misled the planner.** For example: "The planner estimated 12 rows for `city = 'Portland' AND postal_code = '97201'` because it multiplied independent selectivities; the actual count was 1,840; extended statistics corrected the estimate to 1,910." This sentence is the core of your artifact.

---

## Produce the artifact

The lesson handle is a written diagnostic record. Every time you apply this process to a real query, fill in this template. It forces precision and creates a paper trail for your team.

```
## Statistics Diagnostic Record

### Query summary
[One sentence: what the query does, which table(s), rough shape.]

### Observed behavior
- Environment: [prod / staging / local]
- Before fix: [latency / plan shape briefly]

### Divergent node
- Node type: [e.g., Hash Join, Seq Scan on orders]
- Table / index: [name]
- Estimated rows: [from EXPLAIN ANALYZE]
- Actual rows: [from EXPLAIN ANALYZE]
- Ratio: [actual / estimated or estimated / actual]

### Root cause
[ ] Stale statistics — last analyzed: [date/time if available]
[ ] Correlated columns — columns: [list]
[ ] Skewed value — column + value: [details]
[ ] Parameter-sensitive plan — atypical parameter: [description]

### Selectivity error sentence
[One sentence: "The planner estimated X rows because [reason]; actual was Y; fix corrected
estimate to Z."]

### Fix applied
[Exact command(s) run.]

### After fix: EXPLAIN ANALYZE delta
- Estimated rows at node: [new number]
- Actual rows: [same as before — the data did not change]
- Ratio: [should be much closer to 1]
- Plan shape changed? [Yes / No — describe if yes]

### Verdict
[ ] Estimate corrected, plan improved — done.
[ ] Estimate corrected, plan unchanged — already optimal or second divergence upstream.
[ ] Estimate still wrong — recheck cause, or escalate to engine-specific investigation.
```

Fill this out on paper or in a doc before you touch anything. The act of naming the node, writing the ratio, and choosing a checkbox forces you to commit to a diagnosis before you commit to a fix.

---

## Pitfalls

**Pitfall 1: Adding an index to treat a statistics symptom.**
The tell: you add an index, the query speeds up, but two weeks later a different query on the same table is slow for the same mysterious reason.
Fix: Before adding an index, check the estimate-versus-actual ratio on the slow query. If the planner is choosing a sequential scan because it estimates far fewer rows than actually exist, the problem is a wrong model, not a missing index path. Refresh stats first. If stats are fresh and accurate and the query is still slow, then an index is on the table.

**Pitfall 2: Forgetting to run analyze after a bulk load.**
The tell: a data pipeline finishes, application queries suddenly slow down or produce wrong plan shapes, and the problem disappears after a DBA "touches the table."
Fix: Make `ANALYZE` (or the engine equivalent) a mandatory final step in every ETL or bulk-load job. This is cheaper than it sounds because analyze works from a sample, not a full scan, and can complete in seconds on most tables. Treat it like flushing a write buffer — something you do at the end of the job, not something you wait for the background task to do eventually.

**Pitfall 3: Assuming column independence without checking.**
The tell: you add extended stats for one pair of correlated columns, the query improves, but then you have ten more column pairs in the same schema and you find the same symptom recurring.
Fix: When you onboard a new schema or write a new multi-predicate query, ask whether any two filter columns are domain-linked. Compile a list of candidate correlated pairs and check whether extended statistics exist for them. This is a ten-minute schema review that can prevent a category of estimate errors entirely.

**Pitfall 4: Chasing a one-off bad plan that is really parameter sensitivity.**
The tell: you refresh stats, the estimates look good in aggregate, but a specific user or specific date range still triggers a slow plan.
Fix: Run `EXPLAIN ANALYZE` with the exact bad parameter value. Compare the estimate at the divergent node to actuals. If the estimate is wrong for that specific value but the statistics are otherwise accurate, you are seeing parameter sensitivity. The fix is not in the statistics; it is in the plan caching behavior or in routing that outlier case differently in the application.

**Pitfall 5: Trusting the planner's estimates without running EXPLAIN ANALYZE.**
The tell: a colleague says "the plan looks fine" after reading `EXPLAIN` output, but the query is still slow. Or you run `EXPLAIN`, see an index scan, assume it must be fast, and stop investigating.
Fix: `EXPLAIN` (without `ANALYZE`) shows only estimates. It shows what the planner thinks will happen. `EXPLAIN ANALYZE` shows what actually happened. For any query you are seriously debugging, always run the version that executes — you cannot find an estimate divergence without actuals. If running the full query is too expensive in production, run it on a representative sample or in a staging environment that mirrors production data distribution.

**Pitfall 6: Fixing the root node but missing a compounding error higher in the tree.**
The tell: you fix the divergent node, re-run `EXPLAIN ANALYZE`, the estimate at that node improves, but the query is still slow and there is a different node with a large ratio further up.
Fix: After each fix, re-scan the entire plan output for ratios, not just the node you fixed. Estimate errors compound — a corrected leaf node feeds better numbers into its parent, which can expose a second, previously-hidden divergence. Work your way up the tree until every node's ratio is in an acceptable range.

---

## Terms used

- **Statistics** — sampled metadata about a table's data (row count, value distribution) that the planner uses to estimate costs. Gathered by an analyze step; may be stale between refreshes.

- **Analyze step** — the operation that gathers or refreshes table statistics for the planner. Called `ANALYZE` in PostgreSQL, `ANALYZE TABLE` in MySQL, `UPDATE STATISTICS` in SQL Server, and gathered via `DBMS_STATS` in Oracle.

- **Histogram** — a per-column statistic describing how values are distributed across the column's range, used to estimate selectivity for range and equality predicates.

- **Most-common values** — a statistic listing a column's most frequent values and their exact frequencies, used to produce accurate selectivity estimates for heavily repeated values (skewed columns).

- **Distinct-value count (n_distinct)** — the estimated number of distinct values in a column, used as a denominator when estimating selectivity for equality predicates.

- **Selectivity** — the fraction of rows a predicate keeps; a number between 0 and 1. A predicate with selectivity 0.001 retains one row in a thousand.

- **Cardinality** — the estimated number of rows flowing out of a plan node; equals selectivity times the node's input row count. Drives every join strategy and scan-type choice downstream.

- **Estimated rows vs actual rows** — the planner's predicted row count for a node versus the count actually produced when the query ran. A large ratio signals a wrong model.

- **Stale statistics** — statistics that no longer reflect the current data because the data changed substantially since the last analyze.

- **Correlated columns** — columns whose values move together (city and postal code, role and permission); the planner's independence assumption causes it to multiply their selectivities and underestimate the combined result.

- **Extended (multi-column) statistics** — statistics that record correlation between columns so the planner can produce better combined selectivity estimates instead of multiplying independent ones.

- **Skew (data skew)** — a heavily uneven value distribution where one or a few values account for a disproportionate fraction of rows; a histogram may smooth over this, misleading selectivity estimates.

- **Parameter-sensitive plan** — a cached plan that is good for typical parameter values but wrong for an atypical one, because the optimal plan differs significantly across the parameter's range.

- **EXPLAIN** — a command that shows the query plan the database intends to use, with the planner's pre-run estimates; does not execute the query.

- **EXPLAIN ANALYZE** — a command that runs the query and reports the actual plan with real row counts and timings alongside estimates; the essential diagnostic tool for estimate divergence.

- **Plan node** — a single step in a query plan (a scan, join, sort, or aggregate) that consumes child rows and produces rows; each node carries its own estimated and actual row counts.

- **Nested loop join** — a join that, for each outer row, looks up matches in the inner input; the right choice when the outer is small and the inner is indexed; catastrophically wrong at large outer sizes.

- **Hash join** — a join that builds a hash table from one input and probes it with the other; appropriate for large, unsorted inputs; chosen when cardinality estimates indicate a large input.

- **Sequential scan (full table scan)** — a plan operation that reads every page of a table; appropriate when selectivity is low (many rows needed) but wasteful when only a handful of rows match.

- **Index scan** — a plan operation that uses an index to jump to matching rows; appropriate when selectivity is high (few rows needed); chosen when cardinality estimates indicate a small output.

---

## Going deeper

**Read:**
- Your database engine's documentation on statistics: look for the section describing what the analyze step collects, how sample rates are configured, and what the column-level statistics target controls. PostgreSQL's documentation on `pg_statistic` and `STATISTICS` target is particularly detailed and illuminating regardless of which engine you use day-to-day.
- The section of your engine's query planner documentation on selectivity estimation. Understanding the formulas (even at a high level) turns estimate reading from a black art into straightforward arithmetic.

**Practice:**
- Take any multi-predicate query from your codebase that has run slowly in the past. Run `EXPLAIN ANALYZE`. Find the node with the worst estimate-to-actual ratio. Write the diagnostic record from the artifact template above — even if you do not apply the fix, the act of naming the cause sharpen the pattern recognition.
- Deliberately create a correlated-column situation in a test database: make a table with a `city` and `postal_code` column, insert data where each code maps to exactly one city, and run a two-predicate query. Compare the estimate to actuals. Then create extended statistics and re-run. Watch the estimate move.

**Bridge to rung 8 — Pagination, Denormalization, and Reads at Scale:**
This lesson covered cases where the query itself is fine in principle, but the planner is choosing the wrong strategy because its model of your data is wrong. Rung 8 addresses a different problem: what do you do when the plan is essentially correct — good estimates, sensible scan and join choices — but the read pattern itself is fundamentally expensive? Offset-based pagination, for example, produces a perfect plan that still degrades at scale because the work it does is genuinely proportional to the offset. Materialized views and rollup tables trade freshness and write cost for read speed in ways the planner cannot help you with at all, because they require a deliberate schema decision. The transition from rung 7 to rung 8 is the transition from "the planner made a bad choice" to "the planner made the best choice available, and the pattern needs to change."
