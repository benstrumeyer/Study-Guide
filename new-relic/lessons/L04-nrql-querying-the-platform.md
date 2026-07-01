# NRQL: Querying the Whole Platform
> **The single language underneath everything**: NRQL powers every chart, alert, and dashboard in New Relic — learn it once and you can ask any question your data can answer.

**Tier:** Novice  ·  **Lesson handle:** Write five NRQL queries against your own data that answer concrete questions (e.g., "p95 latency by endpoint over 24h", "error count faceted by host"), each using a different function or clause, and explain what each row of output means.

---

## Intuition

Imagine you are the world's most patient librarian. Your library is NRDB — the New Relic Database — and every piece of telemetry your system has ever emitted is a book on its shelves: transactions, spans, log lines, infrastructure samples, browser events, everything. The books are organized by type (the event type is the shelf label), and every book has a set of sticky-note attributes on its cover: `hostname`, `duration`, `error`, `httpResponseCode`, and so on.

NRQL is your way of asking the librarian questions. Not "show me the third shelf on the left," but questions like:

- "How many books about errors arrived in the last hour, grouped by which application shelved them?"
- "What was the average weight of all Transaction books over the past 24 hours, plotted minute by minute?"
- "Which 10 endpoints had the heaviest books — the slowest p95 response times — this week?"

The librarian goes off, counts and weighs and groups, and returns a table. That table is the raw output of every NRQL query. When you add it to a dashboard, New Relic renders it as a chart. When you attach it to an alert, New Relic evaluates the number every evaluation window. But the query itself is always just a question that returns a table.

This is the mental model to hold: **NRQL is SQL-shaped, targets a specific event type, aggregates or filters attributes, and returns a table that the rest of the platform renders in context.** The clicking you do in the UI is just a query-builder writing NRQL on your behalf. Once you can write the query yourself, the builder becomes optional.

---

## What's actually happening

### The anatomy of a NRQL query

Every NRQL query has the same skeleton:

```
SELECT <what you want>
FROM <event type>
WHERE <filter conditions>
FACET <grouping attribute>
SINCE <start time>
UNTIL <end time>
TIMESERIES <bucket size>
LIMIT <row cap>
```

`SELECT` and `FROM` are mandatory. Everything else is optional, but the order matters — you cannot write `WHERE` before `FROM`, for example.

**FROM** names the table in NRDB. Common built-in event types you will query constantly:

| Event type | What's in it |
|---|---|
| `Transaction` | One row per web or non-web request handled by an APM agent |
| `TransactionError` | One row per unhandled exception or error during a transaction |
| `Span` | One row per distributed-tracing span |
| `Log` | One row per log line ingested via the Log API or forwarding agents |
| `Metric` | Dimensional metrics sent via the Metric API or OpenTelemetry |
| `SystemSample` | One row per infrastructure agent host sample (CPU, memory, disk) |
| `PageView` | One row per browser page load captured by the Browser agent |
| `NrConsumption` | New Relic's own usage accounting, useful for cost queries |

You can also query custom event types your application sends via the Event API.

**SELECT** picks what you want to know. The most important thing to understand is that you almost never want raw rows — you want **aggregations**. A raw `SELECT *` against `Transaction` over 24 hours might return millions of rows. An aggregation like `SELECT count(*), average(duration)` returns exactly two numbers. Aggregations are what charts and alerts use.

### The aggregation functions you will use most

**`count(*)`** — total number of matching events. The denominator of almost every rate calculation.

**`average(attribute)`** — arithmetic mean. Good for typical-case latency, but misleading when outliers exist (a single 30-second timeout inflates the average without being visible).

**`percentile(attribute, 50, 95, 99)`** — returns the value at the Nth percentile. `percentile(duration, 95)` answers: "95% of requests completed faster than X." This is the right function for latency; use it instead of `average` whenever tail behavior matters to users.

**`uniqueCount(attribute)`** — the count of distinct values seen for an attribute. Use it to count unique users (`uniqueCount(userId)`), unique hosts (`uniqueCount(hostname)`), or unique error classes.

**`rate(count(*), 1 minute)`** — divides an aggregated count by a time denominator, giving you a per-unit-time rate. `rate(count(*), 1 minute)` on `Transaction` gives requests per minute. This is the canonical way to express throughput in NRQL.

**`sum(attribute)`** — total of a numeric attribute. More useful for counters (bytes sent, errors emitted) than for latency.

**`latest(attribute)`** — the most recent value seen for an attribute in the time window. Good for "what is the current version deployed on each host."

**`filter(aggregation, WHERE ...)`** — an inline filter applied to a single column while other columns see the full data set. The canonical use is computing an error rate: `filter(count(*), WHERE error IS true) / count(*) * 100`.

### FACET: splitting the answer by a dimension

`FACET hostname` tells NRQL: "give me one row of results per distinct value of `hostname`." It turns a single aggregate number into a leaderboard. You can facet by up to five attributes simultaneously — `FACET appName, hostname` gives you one row per (app, host) pair. By default, NRQL returns the top 10 groups; add `LIMIT MAX` (capped at a platform limit, check current docs for the exact ceiling) or a specific number up to that cap to see more.

FACET results are sorted by the first SELECT value descending by default. You can override this with `FACET ... ORDER BY someAggregation ASC/DESC`.

### TIMESERIES: plotting over time

Without `TIMESERIES`, a query covering the last 24 hours collapses all 24 hours into a single row — one number. With `TIMESERIES`, it splits those 24 hours into buckets and returns one row per bucket. `TIMESERIES 1 hour` gives 24 rows; `TIMESERIES 5 minutes` gives 288. When you combine `FACET` and `TIMESERIES`, you get a multi-series chart: one line per facet value, plotted over time. This is how every "lines by host" chart is built.

If you omit the bucket size, NRQL chooses an automatic bucket size based on the time window. This is usually fine for exploratory queries.

### SINCE and UNTIL: defining the time window

`SINCE 1 hour ago` is the most common time clause — it sets the query start to one hour before now. You can also write `SINCE 24 hours ago`, `SINCE 7 days ago`, or an absolute timestamp like `SINCE '2026-06-01 00:00:00'`. `UNTIL` sets the end (default: now). Some useful forms:

- `SINCE today` — midnight local time to now
- `SINCE 1 week ago UNTIL 1 day ago` — a window that ends yesterday
- `SINCE 30 minutes ago COMPARE WITH 1 week ago` — current window vs. the same window last week (returns two rows)

The platform limits how far back you can query based on your data retention settings (check current docs for your plan's retention tiers). Querying beyond your retention window returns an empty result, not an error.

### Querying the Metric type

The `Metric` event type is different from the others. It stores **dimensional metrics** — pre-aggregated, named measurements with a set of dimension attributes. You query it with a slightly different pattern:

```sql
SELECT average(newrelic.timeslice.value)
FROM Metric
WHERE metricTimesliceName = 'WebTransaction/Uri/checkout'
SINCE 1 hour ago
TIMESERIES
```

APM also exposes legacy **metric timeslice data** under names like `apm.service.transaction.duration`. You can query these with functions like `average()`, `sum()`, or `rate()` directly against the metric name:

```sql
SELECT average(apm.service.transaction.duration)
FROM Metric
WHERE appName = 'checkout-service'
FACET transactionName
SINCE 30 minutes ago
```

The critical rule: **you cannot mix `Metric` queries with event type queries in the same SELECT statement.** Each query targets exactly one FROM source. If you want to correlate an APM metric with a `Transaction` event on a dashboard, you use two separate queries — two tiles side by side.

### How the output table maps to charts and alerts

The output of every NRQL query is a table:

- **No FACET, no TIMESERIES** → one row, one or more columns → renders as a "billboard" (big number).
- **FACET, no TIMESERIES** → N rows (one per facet value), columns are your SELECT expressions → renders as a table or bar chart.
- **TIMESERIES, no FACET** → one row per time bucket → renders as a single line chart.
- **FACET + TIMESERIES** → one row per (facet value, time bucket) → renders as a multi-line chart.

Alert conditions evaluate the first numeric column of the table. If you have a faceted alert, each facet value is evaluated independently — New Relic calls these "faceted alerts" and fires a separate incident per breaching facet value.

---

## The workflow (copy this)

1. **Open the query console.** In the New Relic UI, click **Query your data** in the top navigation (or press the keyboard shortcut if you have one bound). The NRQL console opens with a blank editor and a time-picker.

2. **Identify your event type.** Ask: what kind of telemetry contains the thing I want to measure? For application latency: `Transaction`. For errors: `TransactionError`. For logs: `Log`. For host CPU: `SystemSample`. If you are unsure, type `SHOW EVENT TYPES` and run it — NRDB returns all event types that have reported data in the last week.

3. **Write a baseline count query.** Before aggregating anything interesting, confirm data is flowing:
   ```sql
   SELECT count(*) FROM Transaction SINCE 1 hour ago
   ```
   If this returns zero, something is wrong with ingestion. Diagnose that first.

4. **Add your aggregation.** Replace `count(*)` with the function that answers your question. Start simple; add complexity one clause at a time.

5. **Add a WHERE filter** to scope to the entity you care about:
   ```sql
   WHERE appName = 'checkout-service'
   ```

6. **Add FACET** to split by a dimension you care about (endpoint, host, HTTP status code, region).

7. **Add TIMESERIES** to turn the aggregate into a trend line. Use `TIMESERIES AUTO` to let NRQL choose the bucket size.

8. **Tune SINCE/UNTIL.** Start with `SINCE 1 hour ago` for exploratory work. Widen to `SINCE 24 hours ago` once you know the query is fast.

9. **Read the table before adding it to a dashboard.** Understand every column header and every row. If a row surprises you, click into it — the data explorer often lets you drill down.

10. **Save to a dashboard.** Click **Add to dashboard** and choose an existing dashboard or create a new one. The query is stored verbatim; changing the dashboard time-picker overrides the `SINCE`/`UNTIL` in the query.

---

## Produce the artifact

Your deliverable for this lesson is **five NRQL queries written against your own account data**, each targeting a different aggregation function or clause, with a plain-English explanation of what each row of output means.

Use the template below. Fill in the bracketed placeholders with values real to your environment.

---

### Query 1 — Throughput over time (`rate`)

**Question I'm answering:** How many requests per minute is my service handling, and how has that changed over the last 24 hours?

```sql
SELECT rate(count(*), 1 minute) AS 'Requests per minute'
FROM Transaction
WHERE appName = '[your-app-name]'
TIMESERIES AUTO
SINCE 24 hours ago
```

**What each row means:**
Each row is one time bucket (NRQL chose the bucket size automatically). The single column `Requests per minute` is the number of Transaction events that arrived in that bucket, divided by the bucket width in minutes. A bucket showing `142` means your service handled 142 requests per minute on average during that interval. A sudden drop to `0` is not a good sign.

**Render as:** Line chart. One line, one series.

---

### Query 2 — p95 latency by endpoint (`percentile` + `FACET`)

**Question I'm answering:** Which API endpoints are slowest at the 95th percentile right now?

```sql
SELECT percentile(duration, 95) AS 'p95 latency (s)'
FROM Transaction
WHERE appName = '[your-app-name]'
  AND transactionType = 'Web'
FACET name
LIMIT 20
SINCE 1 hour ago
```

**What each row means:**
Each row is one transaction name (usually the route or controller action, like `WebTransaction/Uri/api/checkout`). The `p95 latency (s)` column tells you the duration threshold below which 95% of all requests to that endpoint completed. A row showing `WebTransaction/Uri/api/orders` → `1.84` means that 95% of order-listing requests finished in under 1.84 seconds — and 5% took longer. The rows are sorted by p95 descending, so the worst offenders appear first.

**Render as:** Bar chart or table.

---

### Query 3 — Error count by host (`count` + `FACET`)

**Question I'm answering:** Are errors distributed evenly across hosts, or is one host responsible for a disproportionate share?

```sql
SELECT count(*) AS 'Error count'
FROM TransactionError
WHERE appName = '[your-app-name]'
FACET host
SINCE 1 hour ago
LIMIT MAX
```

**What each row means:**
Each row is one hostname. The `Error count` column is the total number of unhandled exceptions or errors that occurred on that host in the past hour. If `host-03` shows 980 errors and every other host shows fewer than 50, you have a host-specific problem — a bad deployment, a corrupted dependency cache, a full disk triggering cascading failures. `LIMIT MAX` ensures you see all hosts, not just the default top 10.

**Render as:** Bar chart.

---

### Query 4 — Unique users affected by errors (`uniqueCount`)

**Question I'm answering:** How many distinct users hit an error in the past 24 hours, and how does that break down by error class?

```sql
SELECT uniqueCount(userId) AS 'Affected users',
       count(*) AS 'Total errors'
FROM TransactionError
WHERE appName = '[your-app-name]'
  AND userId IS NOT NULL
FACET error.class
SINCE 24 hours ago
LIMIT 10
```

**What each row means:**
Each row is one error class (e.g., `java.sql.SQLTimeoutException`, `NullPointerException`). The `Affected users` column counts how many distinct `userId` values appear in errors of that class — this is far more meaningful than raw error count because one noisy user causing a retry storm shouldn't look like a mass incident. The `Total errors` column gives context: if `Affected users` is 1 and `Total errors` is 8,000, one user is hammering a broken endpoint. If both are high and close together, the error is widespread.

**Render as:** Table (two columns tell a richer story than a bar chart here).

---

### Query 5 — Error rate as a percentage over time (`filter` + `TIMESERIES`)

**Question I'm answering:** What percentage of my requests are failing, and when did it spike?

```sql
SELECT filter(count(*), WHERE error IS true) / count(*) * 100
  AS 'Error rate (%)'
FROM Transaction
WHERE appName = '[your-app-name]'
TIMESERIES 5 minutes
SINCE 6 hours ago
```

**What each row means:**
Each row is a 5-minute bucket. The single column is the error rate as a percentage: the count of errored transactions divided by total transactions in that bucket, multiplied by 100. A row showing `2.3` means 2.3% of requests in that 5-minute window ended in an error. A spike from `0.5` to `14.0` at 14:35 is a visible incident start time. Plotting this as a time series lets you see exactly when the incident began and ended, which you would miss in a single aggregate number.

**Render as:** Line chart. Add a reference line or alert threshold at your SLO error budget (e.g., 1%).

---

### Bonus: Querying the Metric type

If your service emits OpenTelemetry metrics or if you want to query APM-derived dimensional metrics, practice this form:

```sql
SELECT average(http.server.duration) AS 'Avg request duration (ms)'
FROM Metric
WHERE service.name = '[your-otel-service-name]'
FACET http.route
TIMESERIES AUTO
SINCE 1 hour ago
```

Note that `http.server.duration` is an OpenTelemetry semantic convention attribute name, not a New Relic-specific one. The column headers on your result rows are the `http.route` value (e.g., `/api/checkout`, `/api/users/{id}`) and the average duration in milliseconds for each route.

---

## Pitfalls

**Pitfall 1: Querying `Transaction` for error rate but not finding errors**

The `Transaction` event has an `error` boolean attribute set to `true` when the APM agent marks the transaction as failed. However, `TransactionError` is the event that has the error *details* (stack trace, error class, message). If you write `FROM Transaction WHERE error = true`, you get a count — but if you need the error message, you must join conceptually by querying `TransactionError` separately. The fix: know which event type has the attribute you need before you write the query.

**Pitfall 2: Using `average(duration)` for latency SLOs**

Average latency is easy to game accidentally. A single 30-second timeout in a 1-minute window with 999 fast requests inflates the average to 0.06 seconds — it barely shows up. But users who hit that slow request experienced 30 seconds of pain. Always use `percentile(duration, 95)` or `percentile(duration, 99)` when you care about user experience. Use `average` only when you are computing a throughput-weighted cost (e.g., average CPU time per request for capacity planning).

**Pitfall 3: FACET defaulting to top 10**

When you write `FACET hostname` without a `LIMIT` clause, NRQL returns only the top 10 hostnames by the first SELECT column. If you have 30 hosts and you're looking for the one with the most errors, you might miss it if it's ranked 11th. Add `LIMIT MAX` for diagnostic queries or use `LIMIT 50` for a reasonable cap. Be aware that extremely high LIMIT values on high-cardinality facets can slow the query.

**Pitfall 4: Mixing Metric and event types in one query**

You cannot write `FROM Transaction, Metric SELECT ...`. Each NRQL query targets exactly one event type. If you want to correlate a `Metric` query result with a `Transaction` result, use two separate queries on the same dashboard and align their time windows. This is a platform constraint, not a workaround.

**Pitfall 5: TIMESERIES producing one giant bucket**

If you write `TIMESERIES 1 day` but your `SINCE` window is only `1 hour ago`, you get one bucket covering the whole hour — which looks exactly like a non-TIMESERIES query. The bucket size must be smaller than the window. A safe default: `TIMESERIES AUTO` lets NRQL choose a sensible granularity based on the window width.

**Pitfall 6: Forgetting that SINCE overrides the dashboard time picker**

When you save a query to a dashboard with an explicit `SINCE 1 hour ago` in the query text, the dashboard time picker is ignored for that tile. To make a tile respect the time picker, omit the `SINCE`/`UNTIL` clauses entirely — the dashboard picker will then control the window. Only hardcode `SINCE`/`UNTIL` when you intentionally want a tile to always show a fixed window (e.g., "errors in the last deployment window").

**Pitfall 7: uniqueCount on high-cardinality attributes is approximate**

`uniqueCount()` uses a HyperLogLog approximation. For very large cardinalities (millions of distinct values), the result is accurate to within a few percent, not exact. For critical billing or user-count reporting, be aware of this. Check the current New Relic docs for the current cardinality threshold above which approximation kicks in.

**Pitfall 8: rate() denominator confusion**

`rate(count(*), 1 minute)` does not mean "the count divided by 1." It means "normalize this count to a per-minute rate, regardless of the actual time window." If your query window is 1 hour and there were 6,000 transactions, `rate(count(*), 1 minute)` returns 100 — 6,000 divided by 60 minutes. If you use `rate(count(*), 1 second)` on the same data, you get approximately 1.67. Always include the denominator unit so a reader of your query knows what "per-what" means.

---

## Terms used

**NRQL (New Relic Query Language)** — the SQL-inspired query language that is the single query layer across all New Relic data types: events, metrics, logs, and spans. Pronounced "nur-kel" by most New Relic employees.

**Event type** — the table name in NRDB. Every telemetry record belongs to exactly one event type (`Transaction`, `Span`, `Log`, `Metric`, etc.).

**Attribute** — a key-value pair on an event record. The column in the table. `duration`, `hostname`, `error`, `httpResponseCode` are all attributes.

**Aggregation function** — a function that collapses many rows into one value: `count()`, `average()`, `percentile()`, `uniqueCount()`, `rate()`, `sum()`, `latest()`, `filter()`.

**FACET** — the GROUP BY of NRQL. Splits results into one row per distinct value of an attribute. Supports up to five simultaneous attributes. Defaults to returning the top 10 groups.

**TIMESERIES** — a clause that splits the time window into buckets and returns one row per bucket, enabling trend-line charts. Can be combined with FACET for multi-series charts.

**SINCE / UNTIL** — time-window clauses that define the start and end of the data to query. Relative (`SINCE 1 hour ago`) or absolute (ISO timestamp).

**rate()** — an aggregation function that normalizes a count or sum to a per-unit-time value regardless of the actual query window width.

**percentile()** — an aggregation function that returns the Nth-percentile value of a numeric attribute. Takes multiple percentile arguments in a single call: `percentile(duration, 50, 95, 99)`.

**uniqueCount()** — an approximation-based aggregation that returns the count of distinct values of an attribute. Uses HyperLogLog under the hood.

**filter()** — an inline conditional aggregation that applies an additional WHERE predicate to a single aggregation column while other columns remain unfiltered. The canonical way to compute error rates.

**Metric (event type)** — the special NRDB table for dimensional, pre-aggregated metric data. Queried with the same NRQL syntax but with different attribute semantics from raw event types. Cannot be mixed with other event types in a single FROM clause.

**LIMIT MAX** — a NRQL keyword meaning "return as many rows as the platform allows for this query type." The exact ceiling is documented and may change; check current New Relic docs.

**Billboard** — a New Relic chart type that renders a single aggregate number (no TIMESERIES, no FACET, or a FACET with a single group) as a large display value. Useful for SLO target cards.

**COMPARE WITH** — a NRQL clause that runs the same query twice: once for the current window and once for the same-width window offset by the specified duration. Returns both results in one table for week-over-week or day-over-day comparison.

---

## Going deeper

**Practice variations on each of the five queries:**
- Change `percentile(duration, 95)` to `percentile(duration, 50, 95, 99)` in Query 2 — you get three columns from one call.
- Add `COMPARE WITH 1 week ago` to Query 5 to see if today's error rate is better or worse than last week.
- Try `FACET appName, host` (two attributes) in Query 3 to see whether it's the host or the app deployment that's the real culprit.

**Explore the query builder's chart switcher:** Run any query, then cycle through chart types (line, area, bar, table, billboard, heatmap). Each type reveals different things from the same table — a heatmap is particularly good for showing percentile distributions.

**Read the NRQL reference:** The official reference at [docs.newrelic.com/docs/nrql/nrql-syntax-clauses-functions](https://docs.newrelic.com/docs/nrql/nrql-syntax-clauses-functions/) lists every function with exact argument signatures. Bookmark it. When you see an unfamiliar function in someone else's query, this is where you look it up.

**Bridge to L05 — Distributed Tracing:** Once you can query individual services, you are ready to follow a single request across service boundaries. Distributed tracing is powered by the `Span` event type — which you can now query in NRQL (`FROM Span WHERE trace.id = '...'`) — but its real power comes from the waterfall UI that stitches those spans into a causal chain. Lesson 5 teaches you to go from "the system is slow" to "this specific downstream span on this entity is the bottleneck."

---

*Sources consulted while writing this lesson:*
- [NRQL reference | New Relic Documentation](https://docs.newrelic.com/docs/nrql/nrql-syntax-clauses-functions/)
- [Get started with NRQL | New Relic Documentation](https://docs.newrelic.com/docs/nrql/get-started/introduction-nrql-new-relics-query-language/)
- [Query APM metric timeslice data with NRQL | New Relic Documentation](https://docs.newrelic.com/docs/data-apis/understand-data/metric-data/query-apm-metric-timeslice-data-nrql/)
- [Query the Metric data type | New Relic Documentation](https://docs.newrelic.com/docs/data-apis/understand-data/metric-data/query-metric-data-type/)
- [Use advanced NRQL functions | New Relic Documentation](https://docs.newrelic.com/docs/nrql/nrql-tutorials/nrql-tutorial-advanced-functions/)
- [Set a query's time range | New Relic Documentation](https://docs.newrelic.com/docs/nrql/using-nrql/query-time-range/)
- [Rate limits with NRQL | New Relic Documentation](https://docs.newrelic.com/docs/nrql/using-nrql/rate-limits-nrql-queries/)
