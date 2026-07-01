# Rung 8 — Pagination, Denormalization, and Reads at Scale

> **Offset pagination is counting to page 5000 by reading every page before it**: keyset pagination is keeping a bookmark — and precomputing is deciding the answer before anyone asks.

**Tier:** Advanced  ·  **Lesson handle:** One deep-pagination query converted from OFFSET to keyset with its latency behavior described as flat at any depth, plus one expensive aggregate proposed as a materialized view or rollup with its freshness cost and write-path maintenance named explicitly.

---

## Intuition

Imagine you work the reference desk at a library that keeps its card catalog in a single enormous binder. The binder is sorted by Dewey Decimal number. A patron comes up and asks: "Can I see the books on page 5,000 of the catalog?" You have two options.

The first option — offset pagination — is the naive one. You open the binder at page one and count forward. Page one, page two, page three... all the way to page 5,000. You never needed any of those earlier pages. You just needed to count past them. When you finally arrive at page 5,000, you hand the patron ten entries and they leave happy. Next patron: "Can I see page 5,001?" You start counting again from the beginning.

The second option — keyset pagination — is the clerk's trick. After you hand that first patron their ten entries, you leave a sticky note on the last entry: the Dewey Decimal number of the last book you showed. The next time someone asks for the next page, you don't open from the front. You find the sticky note and start reading from there. It doesn't matter if the binder has ten pages or ten million pages. The time to get from your bookmark to the next ten entries is always the same.

Now imagine the library is so busy that a few questions come up constantly: "How many books do we have in the science section?" "What was the most-checked-out book this month?" "What's the average rating across all reviews?" Every time someone asks, a librarian walks every shelf in the building to count and tally. The answer takes five minutes whether it's the first ask of the day or the ten-thousandth. The fix is a chalkboard on the wall near the exit — a precomputed rollup, updated whenever a book moves, that answers those questions instantly. But the chalkboard has a cost: someone has to maintain it, and if they forget to update it, the numbers go stale.

That is the whole lesson. Offset pagination is counting from the beginning every time. Keyset is the bookmark. Precomputing is the chalkboard. And every chalkboard comes with two questions you must answer honestly: how stale can this answer be, and who is responsible for erasing and redrawing it?

---

## What's actually happening

### Offset pagination: the engine reads everything you skip

The SQL pattern looks harmless:

```sql
SELECT id, title, created_at
FROM posts
ORDER BY created_at DESC
LIMIT 20 OFFSET 10000;
```

What the engine actually does: it must produce — or at least scan past — the first 10,020 rows in `created_at DESC` order before it can hand you the 20 you asked for. Even with an index on `created_at`, the engine has to walk 10,000 index entries just to count past them. On page one the offset is zero, which is effectively free. On page two the offset is 20. On page 500 the offset is 9,980. On page 5,000 the offset is 99,980. The latency grows linearly with depth, and it grows whether you have the world's best index or not.

This is called a **late materialization** problem on some engines, and a **wasted work** problem on others, but the shape is always the same: the database engine does real, measurable work for rows you will immediately discard. There is no shortcut built into `OFFSET`. The engine must honor the sort order, and honoring the sort order means visiting or counting the earlier entries.

There is a secondary problem when rows are being inserted or deleted between page loads. If you are on page 3 and a new row appears at the top of the sort, every subsequent page shifts by one row. Your page 4 request will re-show the last row of your page 3, or skip a row entirely depending on timing. OFFSET pagination is intrinsically racy at the boundaries.

**Where offset pagination is acceptable:** small datasets, infrequently-accessed back pages, and use cases where the user genuinely wants to jump to a specific page number (a paginated data-export UI where someone says "jump to page 400"). For those cases, the degradation is real but may not matter at the scale you're operating at. Always measure before you reject the pattern — if your table has 10,000 rows and you never page past 50, offset is fine.

**Where offset pagination becomes a problem:** infinite-scroll feeds, APIs that are called repeatedly by many clients, and tables that grow continuously. The combination of deep offsets and high call frequency is what makes this expensive.

### Keyset (seek) pagination: the bookmark pattern

The fix is to remember the sort key of the last row you returned, and use it as the starting point for the next page:

```sql
-- First page (no bookmark yet):
SELECT id, title, created_at
FROM posts
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Subsequent pages (using the bookmark):
SELECT id, title, created_at
FROM posts
WHERE (created_at, id) < (:last_created_at, :last_id)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

The `WHERE` clause is a range predicate on the sort key. If the database has an index on `(created_at DESC, id DESC)`, this predicate is a direct seek to the first matching entry in that index. The engine doesn't count past anything — it jumps. The cost of fetching page 1, page 500, and page 50,000 is the same: one index seek plus reading 20 rows. Latency is flat at any depth.

This is why the sort key needs to be in `(created_at, id)` form rather than just `created_at`. If two rows share the same `created_at` value, a pure `created_at < :last` predicate would skip them both or include both. The `id` tiebreaker ensures the boundary is exact, with no duplicates and no gaps. This is the **stable unique sort key** requirement, and it is not optional.

The predicate `(created_at, id) < (:last_created_at, :last_id)` is using row-value comparison, which most relational databases support. Some ORMs don't generate it automatically. In those cases you can expand it manually:

```sql
WHERE created_at < :last_created_at
   OR (created_at = :last_created_at AND id < :last_id)
```

This is logically equivalent, though slightly more verbose.

### The keyset tradeoff: what you give up

Keyset pagination is not free of constraints. It changes the access model in ways that matter.

**You cannot jump to an arbitrary page number.** You can only move forward or backward from your current position. You know the bookmark; you don't know what's at position 99,980. This is why infinite-scroll UIs and API cursors are natural fits for keyset, but a paginated UI with a "jump to page 400" control is not.

**You cannot count the total number of pages efficiently.** A `SELECT COUNT(*)` on a large table is itself expensive, and users often expect "showing page 3 of 847." With keyset you typically drop that display entirely, or approximate it, or run the count query asynchronously and cache it. This is a product tradeoff, not a technical failure.

**The sort key must be stable.** If rows can change their sort key values (a `last_updated_at` field that changes on every edit, for example), the bookmark can drift. A row could move past your bookmark after you saved it, causing it to appear twice or not at all. For feeds sorted by an immutable `created_at` this is a non-issue; for feeds sorted by mutable fields, you need to think carefully.

**Forward and backward navigation require thought.** Going backward means storing the first key of the current page and doing a `>` predicate with a reversed sort. It works, but it's more bookkeeping.

None of these constraints are showstoppers. They are tradeoffs you name and defend, the same way you will name every tradeoff in this lesson.

### Precomputing for reads: materialized views and rollup tables

The second half of this lesson is about a different kind of read problem. Keyset pagination makes it cheap to read a page of rows from a large table. But some read patterns aren't about fetching pages — they're about answering questions that require aggregating many rows.

"How many active users did we have yesterday?"
"What's the total revenue per product category this quarter?"
"What's the average review score for this vendor?"

If your `events` table has a hundred million rows, a `GROUP BY` query that touches every row to produce a summary is expensive no matter how well-indexed it is. The fix is to compute the answer ahead of time and store it somewhere cheap to read.

There are three flavors of precomputation, and they differ in how and when they stay fresh:

**Materialized view.** A stored, refreshable snapshot of a query's result. You define the query once; the database (or your application) runs it on a schedule and stores the result as a table. Reads hit the stored result, not the base tables, so they're fast. The cost: the result is only as fresh as the last refresh. Some databases support incremental refresh — updating only the changed portions — but many don't, meaning a refresh re-runs the whole query. Materialized views are ideal when the underlying data changes infrequently relative to how often the result is read, and when moderate staleness is acceptable.

```sql
-- Conceptual definition (syntax varies by engine):
CREATE MATERIALIZED VIEW daily_revenue AS
SELECT
    date_trunc('day', created_at) AS day,
    sum(amount)                    AS total_revenue
FROM orders
WHERE status = 'completed'
GROUP BY 1;

-- Refresh (full):
REFRESH MATERIALIZED VIEW daily_revenue;
```

The read is then just `SELECT * FROM daily_revenue WHERE day = :target_day` — a trivially cheap scan of a tiny table.

**Rollup (summary) table.** A table you maintain yourself, incrementally, as data changes. Instead of a scheduled full refresh, you update the rollup at write time — when an order is inserted, you increment that day's `total_revenue` row. When an order is deleted or updated, you adjust accordingly. The advantage over a materialized view is that the rollup can be kept perfectly fresh with low write overhead. The disadvantage is that you own the maintenance code: every write path that touches the base table must also update the rollup, and any bug in that code produces wrong answers silently.

**Cached aggregate.** The lightest-weight option: store a single value in a cache layer (Redis, Memcached, a dedicated table column) and expire or invalidate it when the underlying data changes. This is common for counters: a `posts.comment_count` column that's incremented on insert and decremented on delete, avoiding a `SELECT COUNT(*)` join on every page load. The trade-off is the same: something has to maintain it, and if that something fails or is skipped, the count drifts.

### The two costs you must name every time

Every precomputation introduces exactly two costs. State them explicitly, every time, in documentation and in code review. Not naming them is how systems end up with stale dashboards and confused on-call engineers.

**Freshness cost.** How stale can this data be? If you refresh the materialized view once a day, reads can be up to 24 hours behind. If you update the rollup table at write time, it's nearly real-time. If you cache a count column on the row, it's as fresh as the last write that touched it. Know the number, state it, and get explicit sign-off from the stakeholders who read it. "Revenue dashboard is refreshed nightly" is a business decision, not a technical shortcut — but only if someone has consciously made that decision.

**Write-path cost.** What happens at write time to keep this precomputed structure accurate? A materialized view refreshed on a cron: the cron job's cost plus the refresh query's cost. A rollup table maintained on insert: an extra `UPDATE` per insert. A cached aggregate maintained by every write path: every service that writes to the base table must also update the cache. The write-path cost can be paid in latency (synchronous update), throughput (background job contention), or complexity (more code to maintain). Name which you're choosing.

Denormalization — deliberately duplicating or precomputing data to make reads faster — is a trade, not a shortcut. When you make that trade consciously, state the terms. When you inherit a system that made the trade unconsciously, your job is to find the terms and name them, because they are already being paid whether anyone knows it or not.

---

## The workflow (copy this)

**Step 1: Identify the slow read pattern.**
Determine which of the two problems you're solving. Is it a paginated query whose latency grows with depth? Or is it an aggregate query that's expensive to compute on every read? They require different fixes.

**Step 2: For pagination — measure latency at several depths.**
Run the current offset query at offset 0, offset 1,000, offset 10,000, and offset 100,000 (or whatever realistic depths exist in your system). Record the latencies. Plot or list them. If they grow linearly, you have confirmed the offset problem.

**Step 3: Rewrite to keyset.**
Identify your sort key. Ensure it is unique (add a tiebreaker column if needed). Write the keyset query. Confirm there is an index on the sort key columns in the sort order. Run `EXPLAIN ANALYZE` on both the old and new queries at a deep offset and compare the plan nodes, especially the node type and estimated/actual row counts.

**Step 4: Measure again at several depths.**
Run the keyset query at "page 1," "page 500," and "page 5,000" (by walking the cursor forward, not by setting an offset). Record latencies. They should be flat or nearly flat.

**Step 5: For aggregates — identify the query and its call frequency.**
Find the expensive aggregate query. Record its plan, its latency, and how often it runs. This is your baseline. Note: a query that takes 2 seconds but runs once per day is probably acceptable. A query that takes 500 ms but runs on every page load for every user is not.

**Step 6: Design the precomputation.**
Choose materialized view, rollup table, or cached aggregate based on how frequently the base data changes and how stale the read result can be. Write down both costs before writing any code: "freshness cost: up to X minutes stale; write-path cost: Y."

**Step 7: Implement and verify correctness.**
Build the precomputation. Run the original aggregate query against the base table and compare results against the precomputed version with the same input data. They should match exactly before you switch any reads.

**Step 8: Switch reads and measure.**
Point the read path at the precomputed structure. Measure latency of the new read. Record the baseline difference.

**Step 9: Document the maintenance contract.**
Write down — in a comment, a README, a runbook — what maintains the precomputed structure, how often it runs, and what to do if it gets out of sync. This is the most skipped step and the one that causes the most incidents six months later.

---

## Produce the artifact

```
PAGINATION CONVERSION RECORD
==============================
Query description:
  [What this query fetches — e.g., "Latest posts by a user, sorted newest first"]

Original offset query:
  [Paste the original SQL]

Depth latency measurements (original):
  Offset 0:       _____ ms
  Offset 1,000:   _____ ms
  Offset 10,000:  _____ ms
  Offset 100,000: _____ ms (if applicable)

Sort key analysis:
  Sort column(s): [e.g., created_at DESC]
  Is it unique?   YES / NO
  Tiebreaker needed? YES (add: [column]) / NO
  Index covering sort key exists? YES / NO
    If no: [index to create]

Keyset query:
  [Paste the rewritten SQL]

Depth latency measurements (keyset):
  "Page 1" (bookmark = none):     _____ ms
  "Page 500" (bookmark walked):   _____ ms
  "Page 5,000" (bookmark walked): _____ ms (if applicable)

Latency behavior: FLAT / GROWING (explain if growing)

Tradeoff accepted:
  [ ] Cannot jump to arbitrary page number
  [ ] Total page count not available in O(1)
  [ ] Sort key must remain stable and unique
  Product sign-off: [name or "N/A for API cursor pattern"]

---

DENORMALIZATION PROPOSAL
=========================
Expensive query description:
  [What it computes — e.g., "Total revenue by product category, all time"]

Original aggregate query:
  [Paste the SQL]

Call frequency: _____ calls/minute or calls/day
Per-call latency (baseline): _____ ms
Estimated total cost: _____ ms × _____ calls = _____ ms/day

Precomputation type chosen:
  [ ] Materialized view (scheduled refresh)
  [ ] Rollup table (maintained at write time)
  [ ] Cached aggregate (maintained at write time, stored separately)

FRESHNESS COST:
  Data may be up to: _____ [seconds / minutes / hours] stale
  Acceptable because: [business justification]
  Stakeholder who approved staleness: [name or "N/A — internal metric"]

WRITE-PATH COST:
  What maintains this structure: [cron job / trigger / application code / all writers]
  Frequency of maintenance: [on every write / every N minutes / nightly]
  Estimated overhead per write: [extra UPDATE / background job / negligible]
  Who owns the maintenance code: [team or service name]

Correctness verification:
  [ ] Original query and precomputed result compared on same dataset
  [ ] Results match within acceptable tolerance

Maintenance documented in: [link to runbook / comment location]
```

---

## Pitfalls

**Pitfall 1: Keyset on a non-unique sort key.**
The tell: your paginated results have duplicates on some pages and missing rows on others. Users notice but can't explain why. You look at the keyset query and the sort key is something like `created_at` without a tiebreaker, and multiple rows share the same `created_at` timestamp (which happens constantly in bulk imports, high-frequency writes, or any system using second-level precision rather than microsecond precision).
Fix: always include a unique column — typically the primary key — as the final tiebreaker in the sort key. Change `ORDER BY created_at DESC` to `ORDER BY created_at DESC, id DESC` and update your `WHERE` predicate to use the row-value form `(created_at, id) < (:last_created_at, :last_id)`. The tiebreaker ensures an exact, unambiguous boundary.

**Pitfall 2: Offset pagination hidden behind an infinite scroll.**
The tell: your UI looks like a cursor-based feed (no page numbers, just "load more"), but the API underneath is still using `LIMIT N OFFSET M`. It works fine in development on a table with a few hundred rows, and goes unnoticed until the table has millions. By the time the first users are scrolling deep enough to trigger pain, the latency is already bad and many users have already experienced it.
Fix: treat infinite-scroll as a hard requirement for keyset pagination. If the UI has no "jump to page N" control, there is no user-visible reason to use offset. Convert to keyset at the point where the table grows large enough to matter — ideally before it does.

**Pitfall 3: A materialized view that is never refreshed.**
The tell: the dashboard shows numbers that match last quarter exactly, or worse, numbers that never change no matter how much data is added. Someone built the materialized view, tested it once (when it was fresh), and moved on. The refresh cron was never set up, or it was set up but failed silently for weeks.
Fix: treat refresh as part of the feature, not an afterthought. Set up the refresh job before the feature ships. Add monitoring that alerts when the materialized view's last-refresh timestamp is older than your stated freshness SLA. Log every refresh with its duration and row count so you notice when it starts taking longer.

**Pitfall 4: Denormalizing without owning the write-path maintenance.**
The tell: the precomputed column or rollup table is accurate on day one, then slowly drifts. Six months later the numbers are wrong and nobody knows why. You trace it back and find that a second write path — a bulk importer, a background job, a different service — was added after the original feature and never updated the rollup.
Fix: document the maintenance contract explicitly and enforce it at code review. Every code path that writes to the base table is required to also maintain the precomputed structure. Consider a database trigger as a backstop (it runs regardless of which code path writes), but be aware that triggers add write latency and can be surprising to future engineers. Either way, the contract must be written down somewhere discoverable.

**Pitfall 5: Serving stale aggregates where correctness is non-negotiable.**
The tell: a finance team reports that the revenue total on the dashboard doesn't match their accounting system. The developer says "it refreshes every hour, that's fine." The finance team says "we submitted a regulatory filing based on that number." Staleness was acceptable for a metrics dashboard but not for a number with legal consequences.
Fix: before choosing a staleness budget, ask "what is the worst thing someone could do with this number if it's wrong?" If the answer involves money, compliance, safety, or irreversible decisions, the freshness cost must be very small or zero. Either refresh synchronously (expensive), use a rollup maintained at write time (cheap but complex), or serve reads directly from the base table (slow but always correct). Choosing the precomputed option for correctness-sensitive reads is a product and legal decision, not a technical one.

**Pitfall 6: Using `OFFSET` as a "temporary" workaround.**
The tell: the ticket says "we'll fix the pagination later when it becomes a problem." The offset query ships. Six months later the table has 50 million rows, the deep-page queries are timing out, and "fix later" is now a P1 incident. Converting offset to keyset under pressure means also migrating the client API to pass cursors instead of page numbers — which may break existing clients.
Fix: build keyset from the start for any table that is expected to grow continuously. The keyset API (return a cursor token, accept a cursor token) is not harder to build than offset pagination. The only thing that makes it feel harder is familiarity: offset is what most tutorials show. Decide deliberately, not by default.

---

## Terms used

- **Offset pagination** — paging with `LIMIT` and `OFFSET`, which scans and discards all skipped rows and degrades as the offset grows.
- **Keyset (seek) pagination** — paging by remembering the last row's sort key and seeking past it with a `WHERE` predicate, staying fast at any depth.
- **Sort key (pagination)** — the stable, ideally unique column(s) keyset pagination orders and seeks by; must include a tiebreaker when the primary sort column is not unique.
- **Denormalization** — deliberately duplicating or precomputing data to make reads faster, at a write-path and freshness cost.
- **Materialized view** — a stored, refreshable result of a query that serves reads quickly but may be stale until refreshed.
- **Rollup (summary) table** — a precomputed aggregate table maintained as data changes to serve fast summary reads.
- **Cached aggregate** — a stored aggregate value (e.g., a count) kept to avoid recomputing it on every read.
- **Freshness cost** — the staleness a precomputed structure accepts: its data is only as current as the last refresh.
- **Write-path cost** — the extra work added to writes (or a background job) to maintain a denormalized structure.
- **Sargable** — describes a predicate that can be turned into an index range scan; the keyset `WHERE (sort_key) > (:bookmark)` predicate is sargable when the sort key is indexed.
- **Covering index** — an index that includes every column a query reads, enabling an index-only scan; important for keyset queries that project additional columns alongside the sort key.
- **Index scan** — a plan operation that uses an index to jump to matching rows; what the keyset `WHERE` predicate triggers instead of a full scan.
- **Write-side cost (index maintenance)** — the overhead of keeping an index up to date on every write; relevant when adding an index to support keyset pagination on a high-write table.
- **Cardinality** — the estimated number of rows flowing out of a plan node; deep-offset queries produce high-cardinality intermediate results that are immediately discarded.
- **Latency** — how long a single query takes from start to finish; the primary measurement for comparing offset vs keyset at depth.
- **Baseline** — a recorded measurement of a query's performance before any change, used to judge whether the conversion helped.
- **EXPLAIN ANALYZE** — a command that runs the query and reports the actual plan with real row counts and timings; use it to confirm the keyset query is using the index you expect.

---

## Going deeper

**Read:**
- For the mechanics of how your specific engine handles `OFFSET` scans internally, search your engine's documentation for "LIMIT OFFSET" or "row skipping." The behavior is nearly universal across relational databases but the plan node names differ.
- For materialized view refresh mechanics and incremental refresh support, your engine's documentation is the authoritative source — "incremental materialized view" or "fast refresh" are the terms to search. Support varies widely.
- For rollup-table patterns, search "write-through cache" and "counter table" — these are the names the application-layer literature uses for the same idea.

**Practice:**
- Take a table in a project you own that uses offset pagination. Measure latency at depth 0, 1,000, and 10,000. Then rewrite one query to keyset and measure again. Fill out the artifact above with real numbers.
- Find one aggregate query in your codebase that runs on every page load. Calculate its total cost per day (calls × latency). Write a proposal for a materialized view or rollup — even if you don't implement it — and state both costs explicitly. Hand it to a colleague and ask if the freshness budget is acceptable.

**Bridge to Rung 9:**
Everything in this lesson assumes you already know which queries are hurting you. You found the deep-paging query because a user complained, or you spotted the expensive aggregate because you were staring at the query log. Rung 9 is about finding the queries you *don't* know about — the ones silently consuming the most total time across your whole system. The slow-query log and statement-statistics views are how you rank queries by total time (frequency × cost) and surface the top offenders before they become incidents. Once you have that ranked list, the tools from rungs 1–8 are how you fix them. Rung 9 is how you know which one to fix first.
