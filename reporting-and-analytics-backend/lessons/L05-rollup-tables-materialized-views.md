# Rollup tables and materialized views
> Precompute the answer once, so the dashboard just reads it.

**Tier:** 5/10 - Rollup tables and materialized views | **Lesson handle:** `rollup-tables-materialized-views`

## Intuition

You already moved the reporting query off the primary and onto a replica (Lesson 3). Checkout is safe again. But the CEO's dashboard is still slow, and it's still scanning millions of rows every time someone loads the page — it's just scanning them somewhere else now. Replicas buy you *load isolation*, not *query speed*. The query itself — `SUM(amount) FROM orders WHERE created_at BETWEEN ... GROUP BY day` over a 40-million-row table — costs what it costs, wherever you run it.

The next move is to stop asking that question at read time at all. If the CEO looks at "revenue by day" every morning, you don't need to recompute it from scratch every morning — you need to have *already computed it* the moment each day's orders finished happening, and just hand back the small number that's sitting there waiting.

That's the whole idea. A rollup table (or materialized view, which is the database-native way of expressing the same thing) is a small, pre-aggregated table that stores the *answer*, not the raw rows. The dashboard query goes from "scan 40 million rows and aggregate" to "read maybe 365 rows, one per day." Same information, radically different cost, because the expensive work — the scan and the aggregation — happened once, ahead of time, instead of once per page load.

## What's actually happening

Think about the shape of a typical dashboard query:

```sql
SELECT DATE(created_at) AS day, SUM(amount) AS revenue, COUNT(*) AS orders
FROM orders
WHERE created_at >= '2026-01-01'
GROUP BY DATE(created_at)
ORDER BY day;
```

Every time this runs, the database has to touch every row in the date range, extract the day, and accumulate sums and counts per group. If the dashboard has 20 viewers a day, that's 20 full scans of the same range producing the *exact same result* each time (modulo the rows that arrived since the last run). You're paying full computation cost for a result that barely changes between requests.

The fix is to separate two things that got fused together: the **grain** of the raw data (one row per order, arbitrary timestamp) and the **grain** the dashboard actually consumes (one row per day). A rollup table stores data at the consumption grain:

```sql
CREATE TABLE daily_revenue_rollup (
  day DATE PRIMARY KEY,
  revenue NUMERIC NOT NULL,
  order_count INT NOT NULL,
  updated_at TIMESTAMPTZ NOT NULL
);
```

Now the dashboard query is:

```sql
SELECT day, revenue, order_count FROM daily_revenue_rollup
WHERE day >= '2026-01-01'
ORDER BY day;
```

That's a primary-key range scan over a few hundred rows. It costs almost nothing, and it costs the same nothing whether one person or one thousand people load the dashboard.

**Grain is the whole design decision.** "Grain" means the level of detail one row in the rollup represents — one row per (day), or per (day, product_category), or per (hour, region, plan_tier). Pick the grain the dashboard actually needs, not finer "just in case." Every dimension you add to the grain (adding `region` to a `day` rollup) multiplies row count by the cardinality of that dimension and multiplies write-side maintenance cost. Every dimension you *don't* need but include anyway is pure waste — storage, refresh time, cache-invalidation surface, all for numbers nobody reads. The failure mode in both directions is real: too coarse and you can't answer the next question that comes in ("break it down by region") without rebuilding; too fine and you've basically just copied the raw table with extra steps and none of the speed win.

There are two ways to build this, and picking between them is a real decision, not a style preference:

**Rollup table (application-maintained).** A plain table you write to yourself, either by having your application code upsert into it whenever an order is written, or by running a scheduled job that recomputes it. You own the schema, the refresh logic, and the correctness. This works with any database, including ones with no materialized view support, and it's the only option once you want cross-database rollups (e.g., aggregating events from a separate analytics store into a table that lives next to your OLTP data).

**Materialized view (database-native).** Most relational databases (Postgres, and equivalents in others) let you declare a view whose result is *persisted* rather than recomputed on every query:

```sql
CREATE MATERIALIZED VIEW daily_revenue_mv AS
SELECT DATE(created_at) AS day, SUM(amount) AS revenue, COUNT(*) AS order_count
FROM orders
GROUP BY DATE(created_at);
```

The database stores this like a table. Reading it is just as fast as reading `daily_revenue_rollup` above. But getting fresh data into it means telling the database to recompute:

```sql
REFRESH MATERIALIZED VIEW daily_revenue_mv;
```

By default this refresh is a full recompute — it reruns the entire `SELECT` and replaces the whole result set. That's simple and always correct, but it means refresh cost scales with the *total* size of the source data, not with what changed since last refresh. Refreshing a materialized view over 40 million orders every 10 minutes will eventually cost more than the dashboard query it's replacing. Some databases support a "concurrently" or incremental refresh mode that avoids locking readers out during refresh, but even that is still typically a full recompute under the hood, not an incremental one — true incremental refresh (only folding in new rows) is a separate technique covered in Lesson 6, and it's usually easier to hand-roll in an application-maintained rollup table than to get from database-native materialized views.

So the tradeoff is: materialized views are less code (the database handles storage and the refresh mechanics), but you get less control over *how* the refresh happens and often pay for a full recompute. Rollup tables are more code (you write the upsert or batch job) but let you do incremental, cheap updates from day one. Many teams start with a materialized view because it's fast to stand up, and graduate to a hand-maintained rollup table once refresh cost becomes the bottleneck.

Either way, the mental model is the same: you have picked a **grain**, computed the aggregate **once** at write time or on a schedule, and turned every subsequent read into a cheap lookup instead of a live computation.

```mermaid
flowchart TD
    A["Dashboard needs: revenue by day"] --> B{Where does the row-level<br/>scan happen?}
    B -->|"No rollup"| C["Every page load scans<br/>millions of order rows"]
    B -->|"Rollup table / materialized view"| D["Scan happens once,<br/>on write or on schedule"]
    D --> E["Small precomputed table<br/>(one row per day)"]
    C --> F["Dashboard query = full aggregation"]
    E --> G["Dashboard query = primary-key<br/>range scan over ~365 rows"]
```
**Caption: the scan happens exactly once either way — the only question is whether it happens on every page load or once ahead of time.**

> **Common misconception:** "A materialized view is always fresh because it's a view." It is not. A materialized view is a snapshot frozen at the last `REFRESH`. Unlike a regular (non-materialized) view, which re-executes its query live on every read and is always current, a materialized view can silently go stale — the CEO can be looking at yesterday's numbers and have no way to tell from the query itself. Freshness is something you have to design and monitor (an `updated_at` column, a refresh schedule, an alert if refresh hasn't run), not something the view gives you for free.

## The workflow (copy this)

1. **Identify the actual question, not the actual table.** Look at the dashboard/report and write down the literal aggregate query it needs — the SELECT with its GROUP BY. That GROUP BY *is* your grain.
2. **Check whether one rollup can serve multiple related questions.** If the dashboard needs "revenue by day" and "revenue by day by product category," build one rollup at the finer grain (`day, category`) and have the coarser view sum over it — don't build two independent rollups that can drift apart. Don't go finer than any real consumer needs, though; unused dimensions are cost with no payoff.
3. **Decide table vs. materialized view.** Need incremental refresh soon, cross-source data, or a database without materialized view support → rollup table. Need something today, refresh volume is small, and full recompute is affordable → materialized view.
4. **Define the refresh mechanism up front, not after it's slow.** Cron/scheduled job calling `REFRESH MATERIALIZED VIEW`, or an application-level job that upserts new rows into the rollup table. Decide the cadence based on how fresh the dashboard actually needs to be (hourly finance dashboard vs. real-time ops dashboard are different problems).
5. **Add a freshness signal.** An `updated_at`/`refreshed_at` column or a small metadata table so the UI can show "as of 9:03am" and you can alert if a refresh job silently stops running.
6. **Index the rollup for its actual read pattern.** Even a small table benefits from the right primary key/index — usually the grain columns themselves (`day`, or `day, category`).
7. **Verify against the source once.** Run the raw aggregating query and the rollup read side by side for a known range and confirm they match, before you trust the rollup in production.
8. **Point the dashboard at the rollup, not the raw table.** This is the step that actually delivers the win — a rollup nobody reads from saves nothing.

## Produce the artifact

Take one real dashboard panel from your own system (or the CEO-dashboard example) and produce three things:

1. **The grain decision, written down in one sentence.** Example: "This rollup is grain (day, plan_tier) because the dashboard shows revenue-by-day with a plan-tier filter, and no consumer currently needs region or product-level breakdown."
2. **The DDL** for the rollup table or materialized view, including the freshness column.
3. **The refresh statement or upsert logic** you'll actually run — even a rough pseudocode `REFRESH MATERIALIZED VIEW ...` on a schedule, or an `INSERT ... ON CONFLICT (day) DO UPDATE` upsert — is enough at this stage; Lesson 6 will make it incremental.

This artifact is the thing you'd hand to a teammate to implement — it should be complete enough that they don't have to make the grain decision themselves.

## Pitfalls

- **Picking the grain too fine "to be safe."** A rollup at `(minute, user_id, order_id)` is not a rollup — it's the raw table with a different name. If you can't state which dimensions you dropped from the source, you haven't rolled anything up.
- **Picking the grain too coarse, then re-deriving detail with hacks.** If the CEO later asks "break that down by region" and your rollup has no region column, you either rebuild the rollup (fine, if planned) or someone bolts a join back to the raw table onto the "fast" dashboard query (not fine — you've silently reintroduced the original scan).
- **Forgetting that materialized view refresh can lock readers out.** A naive `REFRESH MATERIALIZED VIEW` blocks concurrent reads on some databases; the "concurrently" variant needs a unique index on the view and comes with its own restrictions. Test refresh under load before it surprises you during the CEO's morning check-in.
- **No staleness signal.** Without an `updated_at`, a broken refresh job looks identical to a healthy one — the numbers just quietly stop updating and nobody notices until someone asks why revenue "didn't grow" for two weeks.
- **Treating "materialized view" as a performance silver bullet regardless of refresh cost.** If the underlying query is itself a heavy scan and you refresh it every minute against a large source table, you haven't removed the expensive scan — you've just decoupled it from the read path and moved it to a fixed schedule where it can still contend with OLTP traffic if it runs against the primary. Point the refresh job at the read replica when possible.
- **Rollups that drift from the source with no reconciliation.** Especially for hand-maintained rollup tables fed by application code — if the upsert logic has a bug, or an event is dropped, the rollup silently diverges from what a raw query would show. Periodic reconciliation (a query comparing rollup totals to a spot-check raw aggregate) catches this before the CEO does.
- **One giant rollup trying to serve every dashboard.** Resist cramming every dimension anyone might ever want into a single rollup "to avoid building more than one." That collapses back into the too-fine problem and turns your rollup maintenance into its own expensive job. A few narrow, purpose-built rollups usually beat one wide one.

## Terms used

- **Grain** — the level of detail one row in a rollup represents (e.g., one row per day, or per day+category). The single most important design decision in a rollup.
- **Rollup table** — a plain, application- or job-maintained table that stores precomputed aggregates at a chosen grain.
- **Materialized view** — a database-native object that looks like a view but persists (materializes) its result set on disk, refreshed on demand or on a schedule rather than recomputed on every read.
- **Refresh** — the act of recomputing a materialized view's or rollup table's contents so it reflects current source data. Can be full (recompute everything) or incremental (fold in only new/changed rows — Lesson 6).
- **Staleness / freshness** — how far behind current reality a precomputed result is allowed to be before it's misleading; needs an explicit signal (timestamp) since it isn't visible from the query itself.
- **Upsert** — an insert that updates the row on conflict (e.g., `INSERT ... ON CONFLICT (day) DO UPDATE`), the common mechanism for application-maintained rollup refresh.

## Going deeper

- Read your database's documentation on materialized views specifically for refresh semantics and locking behavior (e.g., whether concurrent refresh is supported and what index it requires) — this varies enough between databases that it's worth confirming rather than assuming.
- Lesson 6 (Incremental aggregation) is the direct sequel to this lesson: once a full-recompute rollup starts costing too much to refresh, that's the lesson on folding in only new rows instead of rebuilding the whole thing.
- Lesson 7 (Caching report results) is a different lever that composes with this one — a rollup makes each read cheap; a cache in front of the rollup means even the cheap read only happens once per cache window instead of once per viewer.
- The dbt project's documentation on materializations (table vs. view vs. incremental) is a good real-world reference for how a mature analytics-engineering tool treats exactly this table-vs-recompute-vs-incremental spectrum, once you're past hand-rolled SQL.

## Check yourself

1. A teammate says "I materialized the dashboard query into a view, so now it's always accurate and fast." What's wrong with that claim?
2. You're deciding between a rollup table and a materialized view for a new dashboard panel. Name one factor that would push you toward each choice.
3. Why does adding an extra dimension (say, `region`) to a rollup's grain cost more than it might look like at first glance?
4. A materialized view refresh takes 45 minutes and is scheduled to run every 30 minutes against the primary database. What's actually going wrong here, and what's one fix?
5. What's the difference between what Lesson 3 (read replicas) buys you and what this lesson buys you? Why did you need Lesson 3 first?

<details>
<summary>Answers</summary>

1. It's fast, but "always accurate" is false — a materialized view is a snapshot as of its last `REFRESH`, not a live query. Without a freshness signal (`updated_at`) or a refresh schedule, it can be arbitrarily stale and nothing about the query itself reveals that.
2. Toward a materialized view: fast to stand up, full recompute is affordable, database supports it natively. Toward a rollup table: need incremental (not full) refresh, need to aggregate data from multiple sources, or the database has no materialized view support.
3. Adding a dimension multiplies row count by that dimension's cardinality (e.g., day × region instead of just day), which multiplies both storage and — more importantly — the cost of every refresh/upsert that maintains it, since now every write potentially touches many more rollup rows.
4. The refresh is a full recompute that takes longer than the interval between refreshes, so refreshes will start overlapping/queuing, and — if it runs against the primary — it's competing with OLTP traffic for resources, recreating the original problem this lesson exists to prevent. Fixes: point the refresh at a read replica, widen the refresh interval, or move to incremental refresh (Lesson 6) so each refresh only processes new rows instead of the whole table.
5. Read replicas isolate *load* — the expensive scan runs on separate hardware so it can't starve checkout, but the query is still just as slow to run. Rollups/materialized views isolate *cost* — they make the query itself cheap by precomputing the answer. You needed replicas first because pointing a rollup's refresh job at something still means running a heavy scan somewhere, and you want that scan to run off the primary, not on it.

</details>

## TL;DR

- A rollup table or materialized view precomputes a dashboard's answer at a chosen **grain**, turning an expensive scan-and-aggregate into a cheap lookup.
- Grain is the core design decision: match it to what the dashboard actually consumes — not finer (wasted cost) and not coarser (can't answer follow-up questions) than needed.
- Materialized views: database-native, less code, but refresh is typically a full recompute and can lock readers depending on the database.
- Rollup tables: more code (you own the upsert/refresh logic), but support cheap incremental refresh and cross-source aggregation.
- Refresh must be designed explicitly — decide the mechanism and cadence up front, and run it off a replica, not the primary, when the source scan is heavy.
- Always add a freshness signal (`updated_at`) — staleness is invisible otherwise, and a broken refresh job looks identical to a healthy one until someone notices stale numbers.
- Read replicas (Lesson 3) isolate load; rollups/materialized views isolate cost — they solve different halves of the same problem and typically get layered together.
- Full-recompute refresh doesn't scale forever — when it does, Lesson 6's incremental aggregation is the fix, not a shorter cron interval.
