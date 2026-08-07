# Query Optimization: Tools

> The staff engineer's instrument panel for making slow queries fast — what each instrument tells you, the one power move for each, and the blind spot it hides.

Every optimization on the [concepts ladder](./concepts.md) rests on measurement, and measurement means instruments. The amateur reaches for an index and hopes; the staff engineer reaches for the plan, the statistics, and the ranking of total cost, and only *then* decides. This page is the panel: the small set of instruments that turn "the query feels slow" into a number, a cause, and a defended fix. Engine names differ — PostgreSQL, MySQL, SQL Server, and their kin each spell these tools their own way — so treat the capability as the constant and verify the exact spelling in your engine's current docs before you bet on it.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Timing / repeated runs | *How slow is it, warm vs cold, and is it even worth my time?* | First, always — before touching anything (rung 1) |
| `EXPLAIN` (estimated plan) | *What does the engine* intend *to do, and where's the biggest node?* | The moment a query is confirmed slow (rung 2) |
| `EXPLAIN ANALYZE` (actual plan) | *What did it* actually *do — real rows, real time, estimate-vs-actual?* | When estimates look wrong or a plan surprises you (rungs 2, 7) |
| Buffers / IO in the plan | *Is this slow from CPU work or from reading pages off disk?* | When a scan is expensive but you don't know why |
| The statistics / analyze step | *Does the planner's model of my data match reality?* | When estimate diverges from actual (rung 7) |
| Statement-statistics view | *Which queries cost the most* total *time across the whole system?* | When choosing what to optimize at all (rung 9) |
| Slow-query log | *Which individual statements crossed a latency threshold?* | Catching the outliers and the rare monsters (rung 9) |
| Query / ORM logs | *Is the app firing N queries where one would do?* | Hunting N+1 and unexpected round trips (rung 6) |
| A benchmark harness | *Did my change actually help, repeatably, under load?* | Proving keep-or-revert with a real number (rungs 1, 10) |

## Core tools, deeply

### `EXPLAIN` — the plan, before it runs

**What it is.** You ask the engine for the tree of steps it intends to execute — scans at the leaves, joins and sorts above them, each node tagged with an *estimated* row count and a relative cost. It is the planner narrating its intentions without doing the work.

**How a staff engineer actually uses it.** Not "read top to bottom." You read from the innermost leaf outward, because that's execution order, and you go straight for the single node doing the most work — almost always a scan of a big table or a join multiplying rows. You are not admiring the whole tree; you are hunting the one operation that owns the latency. On a first pass you ignore the absolute cost numbers (they're unitless and engine-specific) and read *shape*: is that a full scan where you expected a targeted lookup? Is a nested loop sitting on top of an unindexed inner table? The shape tells the story faster than the numbers.

**Power move.** Run `EXPLAIN` *before* you change anything and again after, and diff the two plans — not the two latencies. A latency change tells you *that* something moved; a plan diff tells you *what* moved and lets you confirm the engine is using the index you just built rather than getting faster for some unrelated reason (a warmer cache, a quieter box). An index that never appears in the plan is not helping you.

**Blind spot.** Plain `EXPLAIN` shows *estimates only*. It never ran the query, so its row counts are the planner's guesses — which is exactly the thing that's wrong when a plan is bad. It will confidently show you a "cheap" plan that takes ten seconds in reality. For truth, you must run it.

### `EXPLAIN ANALYZE` — the plan, with the receipts

**What it is.** The same tree, but the engine actually executed the query and now reports, per node, the *actual* rows produced and the *actual* time spent — beside the estimates it made beforehand.

**How a staff engineer actually uses it.** You read one thing first: the gap between **estimated** and **actual** row counts at each node. That single ratio is the planner confessing where its model of your data is wrong, and a wrong model — not a fundamentally slow query — is behind a surprising share of bad plans (rung 7). A node that estimated 10 rows and produced 2 million is why the planner chose a nested loop that then looped two million times. You find the deepest node where estimate and actual diverge hardest, because errors compound upward: a bad estimate at a leaf poisons every join decision above it.

**Power move.** Ask for buffer/IO accounting alongside timing when your engine supports it. Two nodes can show identical wall-clock time for opposite reasons — one burned CPU comparing rows, the other blocked reading thousands of pages off disk — and the fix is completely different (a better predicate vs. a covering index or more memory). Timing alone can't separate them; the IO counters can.

**Blind spot.** It runs the query. On a write statement or an expensive read against production, that's a real side effect and a real load. It also warms the cache, so the *second* `EXPLAIN ANALYZE` looks faster than the first for reasons that have nothing to do with your change — you must compare cold-to-cold or warm-to-warm, never cold-to-warm.

### The statistics / analyze step — the planner's worldview

**What it is.** The planner does not scan your data to make decisions; it reads a periodically-gathered summary: approximate row counts, a histogram of how values are distributed in a column, the most-common values, and the number of distinct values. From these it computes selectivity and cardinality — and those numbers drive every scan-method and join choice it makes.

**How a staff engineer actually uses it.** When a plan is wrong and the estimate-vs-actual gap points at stale or skewed statistics, you refresh the stats *first*, before adding any structure. Half of "the planner picked a terrible plan" incidents are cured by re-analyzing a table whose data shifted since the last gather — a bulk load, a big delete, a monthly partition that just filled. It is the cheapest possible fix and it treats the actual cause rather than papering over it with another index.

**Power move.** When two predicates are on columns that move together — a city and its postal code, a status and a type — the planner assumes independence and multiplies their selectivities, badly underestimating rows. The move is to tell the engine those columns are correlated via its extended/multi-column statistics mechanism, so it stops multiplying. This fixes a whole class of "why is it looping millions of times" bugs that no single-column index can touch.

**Blind spot.** Statistics are a *sample* taken at a *point in time*. They cannot know about data you loaded five minutes ago, and a sample can miss a rare-but-deadly skewed value entirely. Fresh stats also don't help a genuinely mis-shaped query — sargability and index design are separate problems the analyze step can't reach.

### The statement-statistics view — total cost, ranked

**What it is.** The database keeps cumulative per-statement counters — how many times each normalized query shape ran, and the total and mean time it consumed. Postgres exposes this via the `pg_stat_statements` extension; other engines keep their own equivalent. It is the system telling you where its time actually goes.

**How a staff engineer actually uses it.** You rank by *total* time consumed — calls × mean cost — not by worst single latency. This is the instrument that repeatedly overturns intuition: the biggest drain is almost never the scary report everyone complains about; it's a fast-looking query running ten thousand times a minute whose aggregate cost dwarfs everything. You optimize the query with the highest total cost, and this view is the only place that number lives.

**Power move.** Watch the *deltas*, not the lifetime totals. Snapshot the counters, wait through a representative window (a peak hour, a batch run), snapshot again, and diff. The lifetime numbers are polluted by whatever happened at startup or during last week's migration; the delta shows you what's hurting *right now*, which is what you can act on.

**Blind spot.** It aggregates by normalized shape, so it's blind to the pathological *parameter value* — one shape averaging 5ms can hide a single customer whose data makes it take 40 seconds, and the mean smooths that away. It also tells you nothing about *why* a query is slow; it only nominates the suspect. You still have to pull the plan.

### The slow-query log — the outlier trap

**What it is.** A log that records any statement whose duration crosses a threshold you set. Where the statistics view shows aggregate drain, the log catches individual outliers — the specific execution that took eight seconds at 3am.

**How a staff engineer actually uses it.** As a complement, never a replacement, to the statistics view. The log catches the rare monster that runs a hundred times a day and is invisible in a total-cost ranking; the statistics view catches the frequent medium query the log's threshold never trips. You need both eyes. The staff move is setting the threshold *deliberately* — high enough to not drown in noise, low enough to catch the queries a user would actually notice.

**Power move.** Turn it on with a plan-capture mechanism (an auto-explain-style facility, where your engine has one) so the log records not just *that* a query was slow but the plan it took *at that moment*. Slow queries are often slow only intermittently — a parameter-sensitive plan, a cache miss, a lock wait — and a plan captured after the fact, on a warm cache, won't reproduce it. Capturing the plan at the moment of slowness is the difference between diagnosing and guessing.

**Blind spot.** A threshold-based log is structurally blind to the death-by-a-thousand-cuts query that's always just under the line. Ten thousand runs at 90% of threshold cost more than one run at 5× threshold, and the log never shows the former.

### Query / ORM logs — the N+1 detector

**What it is.** The stream of actual statements the application sends, whether from the database's own statement log or the ORM's query logging. It's the only place the application-side pathology of rung 6 becomes visible.

**How a staff engineer actually uses it.** You watch for the *signature* of N+1: the same query shape repeated dozens or hundreds of times in a tight burst, differing only in a single bound parameter, right after one query that fetched a list. Each individual query is fast, which is exactly why N+1 hides from every latency-based tool — only the *count* is fatal. You count round trips per request, not milliseconds per query.

**Power move.** Assert on query count in a test. Once you've fixed an N+1 by batching it into a join or an `IN (…)` list, wrap the endpoint in a test that fails if it issues more than the expected handful of queries. N+1 regressions are trivially reintroduced by an innocent-looking ORM change (a lazy relation touched in a loop), and a count assertion catches it in CI instead of in production.

**Blind spot.** Logs show you the queries that ran; they don't show you the *round-trip latency* those N calls cost, which depends on network distance to the database. The same N+1 is a minor annoyance on a co-located database and a catastrophe across an availability zone — the log looks identical in both.

### A benchmark harness — keep-or-revert, proven

**What it is.** A repeatable way to run a query (or a workload) enough times to get a stable number, controlling for cache warmth and concurrency. It can be as light as a scripted loop of timed runs or as heavy as a load-testing rig replaying production traffic.

**How a staff engineer actually uses it.** As the arbiter of the optimization loop (rung 10). You never claim a win from a single run — you measure a warm baseline, make *one* change, re-measure under matched conditions, and keep or revert on the number. The discipline it enforces is *one change at a time*: change three things and a benchmark can't tell you which one helped or which one quietly slowed the write path.

**Power move.** Benchmark the *write* path too, not just the read you were optimizing. Every index you add is a tax on every insert, update, and delete touching its columns; the read got faster and you can prove it, but if you didn't measure writes you don't actually know the net result. The staff engineer's before-and-after always has two numbers.

**Blind spot.** A benchmark is only as representative as its data and its concurrency. A query that flies against 10,000 rows on an idle laptop can collapse against 50 million rows under production contention — different plan, different cache behavior, different locks. A green benchmark on unrepresentative data is a false negative waiting to page you.

## Choosing under pressure

- **"This one query is slow and I have it in hand."** `EXPLAIN ANALYZE` first, always. Read the estimate-vs-actual gap and the most expensive node before you form any hypothesis. The plan tells you whether you're looking at a missing index, a non-sargable predicate, or a bad estimate — and those have completely different fixes. Guessing the fix before reading the plan is the single most common way to waste an afternoon.
- **"The whole database feels slow and I don't know which query."** Statement-statistics view, ranked by total time over a recent delta window. Resist the urge to optimize the query someone just complained about; optimize the one at the top of the total-cost list, which is usually a different query entirely.
- **"A page is slow but every individual query looks fast."** Query/ORM logs, counting round trips. This shape screams N+1. No single query is the problem, so no single-query tool will find it — you have to count.
- **"It was fine yesterday and it's terrible today, same query."** Check statistics freshness first (a data shift or a load may have staled them), then look for a parameter-sensitive plan flip. A sudden change with no code change is usually the planner's *model* changing, not the query — and re-analyzing is far cheaper than adding structure to compensate.

## Setup that pays rent

The incident is not the time to add instrumentation. The staff move is to have the panel already wired before the pager goes off, because the query you most need to diagnose is the one that already ran.

- **Turn on the statement-statistics collector as a default,** not as an emergency measure. If it wasn't running, your total-cost ranking starts accumulating only from *now*, and you're blind to the hour that just hurt you. It's cheap to keep on and irreplaceable when you need it.
- **Set a slow-query threshold deliberately, in advance,** and pair it with moment-of-slowness plan capture where the engine offers it. Deciding the threshold mid-incident means either drowning in noise or missing the culprit, and a plan reconstructed later on a warm cache won't reproduce the pathology.
- **Schedule and monitor the analyze step** so statistics stay fresh on tables that churn — and know which of your tables bulk-load or bulk-delete, because those are the ones whose stats go stale between scheduled runs and mislead the planner exactly when volume is highest.
- **Bake query-count assertions into tests for your hot endpoints** so N+1 regressions fail in CI. This is instrumentation you install once and it guards the pattern most likely to silently creep back.
- **Keep a representative dataset you can benchmark against** — not production (you don't hammer production to test a plan) and not a toy (a plan on 10k rows lies about 50M). Having realistic volume standing by is what lets you reproduce a plan safely and prove a fix before you ship it.

## See also

- [Concepts — the route up the ladder](./concepts.md)
- [Debugging at staff level — the playbook that uses these instruments](./debug.md)
- [Dictionary — every term defined](./dictionary.md)
- [Database Internals — the machinery under the plan (pages, B-trees, buffer pool)](../database-internals/_index.md)
- [Profiling & Benchmarking — measuring rigorously and reading the numbers](../profiling-benchmarking/_index.md)
- [Backend Performance — where query cost sits in the wider latency budget](../backend-performance/_index.md)
