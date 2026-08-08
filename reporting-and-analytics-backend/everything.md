Reporting And Analytics Backend. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/high-level-lesson.md)
5. [Reporting Load Problem](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/lessons/L01-reporting-load-problem.md)
6. [Oltp Vs Olap](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/lessons/L02-oltp-vs-olap.md)
7. [Read Replicas For Reporting](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/lessons/L03-read-replicas-for-reporting.md)
8. [Denormalization For Reads](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/lessons/L04-denormalization-for-reads.md)
9. [Rollup Tables Materialized Views](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/lessons/L05-rollup-tables-materialized-views.md)
10. [Incremental Aggregation](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/lessons/L06-incremental-aggregation.md)
11. [Caching Report Results](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/lessons/L07-caching-report-results.md)
12. [Event Metrics Pipelines](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/lessons/L08-event-metrics-pipelines.md)
13. [When To Move To A Warehouse](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/lessons/L09-when-to-move-to-a-warehouse.md)
14. [Analytics Backend As A System](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/lessons/L10-analytics-backend-as-a-system.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/reporting-and-analytics-backend/dictionary.md)


Part 1. Index.

Reporting & Analytics Backend.
Serving analytics without killing OLTP.

A 10 rung ladder from beginner to mastery.
Rate yourself
The route up (concepts)
Dictionary
High level lesson (mobile mini course)

Lessons.


Part 2. Rubric.

Reporting & Analytics Backend, Serve the Dashboard Without Killing Checkout: Self Assessment Rubric.

This subject has a single organizing law: analytics must never share fate with a transaction. Everything else, replicas, denormalized read models, rollups, materialized views, incremental aggregation, result caching, event pipelines, and eventually a real warehouse, is a different way of buying that separation, at a different cost, for a different freshness requirement. Rate yourself on where your consistent, judgment driven practice stops, not where you have once read about materialized views. The honest cut off is usually a rung below where it feels comfortable: many engineers can write a rollup query long before they can say which measures are safe to aggregate incrementally, when a cache will stampede, or when the homegrown stack should give way to a warehouse.
Factual note: This guide stays qualitative about anything vendor or version specific, exact materialized view refresh syntax, replication lag figures, which databases support incremental view maintenance, cache eviction defaults, and warehouse pricing. Verify specifics against current docs for your database (PostgreSQL, MySQL, SQL Server, etc.), your cache (Redis and friends), and any warehouse (BigQuery, Snowflake, Redshift) before you ship.


Part 3. Concepts.

Reporting & Analytics Backend, Serve the Dashboard Without Killing Checkout: Concepts Ladder.

Every growing application eventually faces the same collision: the business wants reports, a revenue dashboard, a funnel chart, a per customer usage breakdown, and the obvious place to get the numbers is the production database that also runs checkout, login, and every other transaction. But a reporting query and a transactional query are opposite animals. Checkout does a point lookup and a short write; the CEO dashboard scans millions of rows and aggregates them. Run the second against the database that's trying to do the first, and the dashboard doesn't just load slowly, it holds locks, saturates I/O, exhausts the connection pool, and drags checkout down with it. This ladder is the disciplined answer to that collision. It climbs from understanding why the two workloads conflict, through the layered techniques that separate them, read replicas, denormalized read models, pre aggregated rollups and materialized views, incremental aggregation, cached results, and event/metrics pipelines, up to the architect's judgment about when a homegrown stack has run out of road and it's time for a real warehouse. The through line, repeated a dozen ways: analytics must never share fate with a transaction. The whole job is to give reports their own load, their own shape, and their own freshness contract, so the dashboard can be as heavy as it likes and checkout never feels it.

This guide pairs with Data Engineering & Warehousing (where the warehouse story continues once you outgrow this one), Caching (result caching, TTLs, and stampede control), Query Optimization (diagnosing the slow scan itself), Data Modeling (normalized vs denormalized design), and Backend Performance (connection pools and the cost of contention).

Rung 1, Beginner Why reports threaten your app.

Cluster: the core collision, a reporting/analytics query (big scan, wide aggregation, long running) versus a transactional query (point lookup, short write) on the same database; why the dashboard's heavy read contends for the same CPU, I/O, locks, and connection pool that checkout needs; "the CEO dashboard took down checkout" as the canonical incident; the instinct that analytics load must be isolated, not merely optimized.

The first thing to internalize is that a reporting query and an application query are not the same kind of work, and putting them in the same database makes them enemies. A transactional request, add to cart, submit order, log in, touches a handful of rows, holds resources for milliseconds, and gets out of the way. A reporting request, "total revenue by product by month for the last two years", scans millions of rows, runs for seconds, and while it runs it consumes CPU, pins disk and memory bandwidth, may hold locks, and, the quiet killer, checks out a database connection and doesn't give it back for a long time. When a few of those land at once, the connection pool empties, and now the checkout requests that need a connection are queued behind an executive's dashboard refresh. The dashboard didn't just run slowly; it starved the transactional workload that shares its database.

This is why the canonical production incident in this whole subject is "the CEO opened the quarterly dashboard and checkout started timing out." The lesson is not "make the report faster", you can, and it still competes for the same resources. The lesson is structural: analytical load and transactional load must be separated, so that no matter how heavy a report gets, it cannot degrade the transactions the business runs on. Every technique in this guide is, at bottom, a different way of buying that separation, of a different resource, at a different cost, for a different freshness requirement. Recognizing that the problem is shared fate, not raw query speed, is the foundation the rest of the ladder is built on.

Handle: The dashboard and the checkout are fighting over one database, and the dashboard fights dirty.

Lesson./lessons/L01 reporting load problem.md

Rung 2, Beginner OLTP vs OLAP.

Cluster: the foundational split, OLTP (Online Transaction Processing: many small concurrent writes, short transactions, normalized schema, point lookups, row oriented storage) vs OLAP (Online Analytical Processing: few huge reads, full column scans, aggregations, denormalized/columnar); why the two have opposite physical requirements so no single engine is great at both; why "just add an index" doesn't turn an OLTP database into a good analytics engine.

Underneath the collision from Rung 1 is a deep structural fact: databases are tuned for one of two fundamentally different workloads, and the two want opposite things. OLTP, Online Transaction Processing, is the world of the application database: thousands of concurrent short transactions, mostly point lookups by primary key and small writes, against a normalized schema that stores each fact once to keep writes cheap and consistent. Its ideal physical layout is row oriented storage, so a single row can be written or fetched in one I/O. OLAP, Online Analytical Processing, is the world of reporting: a smaller number of enormous read queries that scan whole columns across millions of rows, join across tables, and aggregate. Its ideal layout is columnar storage, so that reads only the revenue column instead of dragging every column of every row off disk.

These are not preferences; they are opposite optimizations. A schema normalized for cheap, consistent writes forces analytical queries into expensive multi table joins. Row storage that makes a point lookup fast makes a full column scan slow. This is why you cannot simply "tune" your OLTP database into a good analytics engine, an index helps a point lookup, but the wide aggregating scan the dashboard needs is exactly what the OLTP engine is built not to specialize in. Understanding the OLTP/OLAP split is what turns the Rung 1 incident from a mystery into an expected consequence: you were running an OLAP workload on an OLTP system, and the two were always going to fight. Every later rung is a way to give the analytical workload something closer to what it actually wants.

Handle: One database tuned for many tiny writes cannot also be great at a few gigantic reads.

Lesson./lessons/L02 oltp vs olap.md

Rung 3, Novice Read replicas for reporting.

Cluster: the first and cheapest isolation move, a read replica (a live copy of the primary fed a stream of changes) that reporting reads are pointed at, so heavy scans run on a machine that isn't serving checkout; replication lag and the eventual consistency it implies; what a replica does not fix (same schema, same row store, so the query is still slow, you've isolated the blast radius, not sped up the query); when read your writes matters and why reports usually tolerate seconds of staleness.

The lowest effort way to stop reports from taking down checkout is to stop running them on the machine that serves checkout. A read replica is a continuously updated copy of the primary database: the primary streams its changes to the replica, which applies them so it holds (very nearly) the same data. You point all reporting and dashboard queries at the replica, and now a monstrous aggregation scan burns CPU and I/O on a server whose only job is to be scanned, the primary, and the transactions it serves, never feel it. This is often the single highest leverage move in the whole guide because it's cheap (most databases replicate out of the box) and it directly buys the load isolation Rung 1 said you needed.

The cost you take on is replication lag: the replica is always slightly behind the primary, usually by milliseconds to seconds, more under load. That makes replica reads eventually consistent, a report might not reflect an order placed one second ago. For analytics this is almost always fine; a revenue dashboard does not care that it's three seconds stale, and "read your writes" consistency (seeing your own just submitted change) belongs to the transactional path, not the reporting path. The crucial thing a replica does not do is make the query itself fast: the replica has the same normalized schema and the same row oriented storage as the primary, so the wide analytical scan is exactly as slow, you've simply moved the pain to a machine where it hurts no one who matters. Isolation first; shape and precomputation come next.

Handle: Give reports their own copy of the database so their heavy reads can't crush the writers.

Lesson./lessons/L03 read replicas for reporting.md

Rung 4, Novice Denormalization for reads.

Cluster: why the analytics query is slow even in isolation, it joins many normalized tables and recomputes derived fields every time; denormalization for reads (pre join and flatten into a wide, read optimized table so a report becomes a single cheap scan); the read model vs write model distinction (CQRS in spirit); the trade you're making (extra storage and write time maintenance in exchange for fast reads); keeping the flattened table in sync as the source changes.

A replica isolates the load but leaves the query slow, and a big reason it's slow is shape: the normalized OLTP schema splits one business concept across many tables, an order references a customer, which references a region; a line item references a product, which references a category, so a reporting query has to join five or ten tables and re derive the same fields on every run. Denormalization for reads attacks the shape directly. You build a separate, wide, flattened table purpose built for reading: order facts that already carries the customer's region, the product's category, the computed line total, all the joins pre joined, all the derivations pre derived. Now the report that used to be a ten table join is a single scan of one table with the columns already sitting side by side.

The conceptual leap here is separating the write model from the read model: the normalized tables remain the source of truth optimized for correct, cheap writes, while the denormalized table is a derived structure optimized purely for reads, the same instinct as CQRS (Command Query Responsibility Segregation), where the shape you write through and the shape you read from are deliberately different. You are trading something real for this: extra storage (the data now lives twice) and extra work at write time or on a refresh schedule to keep the flattened table in sync with its sources. That trade, pay more at write time and in disk so that reads become trivial, is the recurring bargain of the entire reporting stack, and denormalization is its first clear instance. The read model is allowed to be redundant, wide, and slightly stale, because its only job is to be fast to read.

Handle: Pay at write time to pre join the mess, so the report is one flat scan instead of a ten table join.

Lesson./lessons/L04 denormalization for reads.md

Rung 5, Intermediate Rollup tables and materialized views.

Cluster: the expensive dashboard problem, every dashboard load re scans and re aggregates millions of raw rows to produce a handful of numbers; pre aggregation as the fix (compute the answer once, store it small, serve it many times); rollup / summary tables (daily revenue by product) built by a scheduled job; materialized views (a view whose results are physically stored and refreshed) as the database native version; the concept of grain (the level of detail a rollup is aggregated to) and choosing it to match how the dashboard slices.

Even flattened and on a replica, a dashboard that aggregates from raw rows is doing something wasteful: it scans two years of order facts to compute twelve monthly revenue numbers, and it does that every single time someone opens the page. The insight of pre aggregation is that the answer barely changes and is tiny, so compute it once and store the small result. A rollup table (also called a summary or aggregate table) is exactly that: a table like daily revenue by product where a scheduled job has already run the and written one row per product per day. The dashboard now reads a few thousand pre summed rows instead of scanning millions of raw ones, and a query that took thirty seconds returns in milliseconds. The materialized view is the database native form of the same idea: unlike a plain view (which is just a stored query re run every time), a materialized view physically stores its result set and is refreshed on demand or on a schedule.

The key design decision in a rollup is its grain, the level of detail it's aggregated to. daily revenue by product has a grain of one row per (day, product); you can always sum days up into months or products up into categories, but you can never recover an hour of detail from a daily rollup, so the grain must be at least as fine as the finest slice any dashboard needs. Choose the grain too coarse and you can't answer the question; too fine and the rollup is nearly as big as the raw data and you've saved little. This is where the "expensive dashboard query problem" is really solved: not by making the scan faster, but by ensuring the dashboard never does the scan at all, it reads a precomputed answer at the grain it needs. The open question this rung leaves, how do you refresh the rollup without re scanning everything every time?, is the next rung.

Handle: Compute the number once and store it small; don't re aggregate a million rows on every dashboard load.

Lesson./lessons/L05 rollup tables materialized views.md

Rung 6, Intermediate Incremental aggregation.

Cluster: why full rollup refreshes stop scaling, recomputing daily revenue by product from all history every night grows with total data, not with new data; incremental aggregation (process only rows changed since a high watermark and merge them into the rollup); additive vs non additive measures (SUM/COUNT merge trivially; COUNT DISTINCT, MEDIAN, percentiles do not); late arriving data and restatement (a correction to an old period means you must recompute that period, not just append); idempotent merges so a re run doesn't double count.

A rollup refreshed by recomputing from all of history has a hidden time bomb: its cost grows with your total data, not with the new data, so the nightly job that took two minutes last year takes two hours this year and eventually can't finish inside its window. Incremental aggregation fixes this by only doing work proportional to what changed. You track a high watermark, the timestamp or id of the last row you already folded in, extract just the rows newer than it, aggregate those, and merge the result into the existing rollup: yesterday's daily revenue by product plus today's new orders, not a recomputation of all time. The nightly job now scales with a day of data forever.

The catch is that not every metric merges cleanly, and this is the concept that separates people who understand aggregation from people who copy patterns. A measure is additive if you can combine partial results by adding them: SUM, COUNT, MIN, MAX all merge trivially, today's sum plus the stored sum is the true total. A measure is non additive if it cannot: COUNT DISTINCT (unique visitors), MEDIAN, and percentiles cannot be merged from sub totals, because knowing today's distinct users and yesterday's distinct users does not tell you the combined distinct count (someone might appear in both). These require either keeping the underlying detail, or specialized sketch structures (like HyperLogLog for approximate distinct counts). The other two traps are late arriving data, an event for last Tuesday that shows up today, which a naive watermark would miss, and restatement, where a correction to a past period means you must recompute that period, not merely append to today. And every incremental merge must be idempotent: re running it after a failure must not double count, or your revenue quietly inflates. Incremental aggregation is where pre computation grows up from a nightly full rebuild into something that scales.

Handle: Don't re add the whole history every night, fold in only what's new, and know which metrics you're allowed to add.

Lesson./lessons/L06 incremental aggregation.md

Rung 7, Advanced Caching report results.

Cluster: caching the computed report, not just precomputing the source data, the same dashboard requested by a thousand execs should be produced once and served from cache; a result cache keyed by (report + parameters + time bucket); TTL and staleness tolerance (reports tolerate minutes of staleness that transactions never would); cache invalidation vs time based expiry; the cache stampede / thundering herd when a hot dashboard's entry expires and every viewer recomputes it at once; how caching (lazy, expiring, on demand) differs from a rollup (eager, maintained, always there).

A rollup makes the underlying query cheap, but there is still a layer above it worth optimizing: the fully assembled report itself, the specific dashboard, for a specific date range and filter set, rendered into a specific JSON payload or chart. If a thousand people open the same "company overview" dashboard this hour, and it's the same for all of them, recomputing it a thousand times is a thousand times too many. A result cache stores the finished answer keyed by everything that determines it, the report name, its parameters, and a time bucket, so the first request computes it and the next nine hundred ninety nine get it from memory. The freshness bargain that makes this safe is the same one running through the whole guide: a report can tolerate being a few minutes stale in a way a bank balance during checkout never could, so a TTL (time to live) of five or fifteen minutes is usually perfectly acceptable, and time based expiry is often simpler and safer than trying to precisely invalidate the cache the instant underlying data changes.

The failure mode that separates a naive cache from a robust one is the cache stampede (thundering herd): a wildly popular dashboard's cache entry expires, and in the same instant all thousand concurrent viewers miss the cache and all fire the expensive recomputation at once, the very load spike caching was meant to prevent, now concentrated into a single moment that can hammer the replica and echo back toward the transactional system. The fixes are standard and worth knowing: a lock or single flight so only one request recomputes while others wait, or serving the slightly stale value while one background refresh runs. It's also worth being precise about how a cache differs from a rollup, because they're easy to conflate: both precompute, but a rollup is eager and maintained (a job keeps it current, it's always there), while a cache is lazy and expiring (it's populated on demand by the first requester and thrown away after its TTL). You often want both, a rollup so the query is cheap, and a result cache so the assembled dashboard is served without even touching the rollup on most requests.

Handle: The same dashboard viewed by a thousand execs should be computed once, cached, and served, mind the stampede when it expires.

Lesson./lessons/L07 caching report results.md

Rung 8, Advanced Event and metrics pipelines.

Cluster: decoupling analytics from the transactional schema entirely, instead of deriving metrics by interrogating live order/user tables, emit an event or metric as each thing happens and build aggregates off that append only stream; the event stream / append only log and a metrics table as a pre warehouse pipeline; why this frees analytics from the OLTP schema's shape and load, and captures things the OLTP tables don't even store (a page view, a button click, a funnel step); the pipeline shape (emit becomes collect becomes roll up) as a lightweight precursor to a warehouse.

Every technique so far has derived analytics from the transactional tables, replicating them, flattening them, rolling them up. The next conceptual jump is to stop interrogating the checkout tables for analytics at all, and instead have the application emit an event or metric as each meaningful thing happens: an order placed event, a page viewed event, a signup completed event, written to an append only stream or a dedicated metrics table. Analytics is then built off that stream rather than off the live OLTP schema. This buys three things at once. It removes analytics' dependency on the transactional schema's shape (you record exactly the fields analytics wants, in the grain it wants). It removes analytics' load from the transactional database (events flow to their own store). And, the part often missed, it captures data the OLTP tables never held in the first place: a product page view, a search with no results, a checkout step the user abandoned. None of those are rows in your orders table, but they're exactly what a funnel or engagement report needs.

The shape of this is a lightweight pipeline: emit (the app writes events), collect (they land in an append only log, a queue, or an events table), and roll up (a job aggregates the raw event stream into the summary tables and rollups from Rungs 5 and 6). This is deliberately a pre warehouse pattern, you can build it inside your existing database and infrastructure, with an events table and a nightly aggregation job, long before you own a Snowflake or a BigQuery. It's the same event and rollup skeleton a real warehouse pipeline uses, just hosted on the tools you already have. Building it teaches the instinct that analytics is fundamentally about recording what happened as an immutable fact, separate from the mutable transactional state, which is precisely the mental model that a warehouse formalizes. When this homegrown pipeline starts straining, you've arrived at the next rung's question.

Handle: Record what happened as it happens on its own stream, so analytics stops interrogating the checkout tables, and captures the clicks they never stored.

Lesson./lessons/L08 event metrics pipelines.md

Rung 9, Expert When to adopt a warehouse.

Cluster: recognizing that the homegrown replica plus rollup plus cache stack has run out of road; the honest signals (rollups multiplying and contradicting each other, analysts needing ad hoc questions no fixed rollup answers, needing to join across multiple source systems, data volume outgrowing the OLTP engine, wanting true columnar/MPP scan speed); the build vs buy and cost calculus of a dedicated data warehouse; framing the move as graduating the pipeline you already built, not throwing it away; the hand off to the warehousing discipline.

There is a point where the elegant homegrown stack, replica for isolation, denormalized tables for shape, rollups for cost, cache for serving, an events table for capture, stops being the right answer, and the expert skill is recognizing that point honestly rather than heroically extending the homegrown system past its limits. The signals are concrete. Your rollups have multiplied into dozens of overlapping summary tables that now disagree with each other about "revenue." Analysts keep needing ad hoc questions that no pre built rollup answers, and each new question means an engineer builds a new table. You need to join your product data against a different source system, the billing provider, the CRM, the ad platform, and there's no single database that holds them all. Raw data volume has grown past what your OLTP engine scans in acceptable time even on a replica. Or you simply want the genuine columnar, massively parallel scan speed that a purpose built analytical engine gives and a general purpose OLTP database never will.

When several of those are true, the answer is a real data warehouse, a system built from the ground up for OLAP: columnar storage, MPP (massively parallel processing) execution, effectively unlimited scan compute, and a place where all your sources land and are modeled together. The decision is a genuine build vs buy and cost calculus (a warehouse is real money and real operational surface), not a reflex, plenty of businesses are well served by the homegrown stack for years, and reaching for a warehouse too early is its own mistake. The right frame is that you are graduating the pipeline you already built: the events, the rollups, the grain decisions, the additive/non additive distinctions all carry over, the warehouse just gives them a home designed for the job. This rung is deliberately the hand off point: the moment you decide to adopt a warehouse, the center of gravity moves to a different discipline, which the companion guide picks up in full.

Handle: When you're maintaining a warehouse badly by hand, dozens of clashing rollups, cross source joins, ad hoc questions, buy a real one.

Lesson./lessons/L09 when to move to a warehouse.md continues in Data Engineering & Warehousing

Rung 10, Master The analytics backend as a system.

Cluster: holding the whole toolkit as one coherent model and choosing per requirement, not per habit; matching each reporting need to the right layer by its freshness, cost, query flexibility, and load isolation demands; the layered defense that keeps checkout safe (isolate load becomes reshape becomes pre aggregate becomes cache becomes capture via events becomes warehouse when warranted); treating analytics as a product with freshness SLAs, a consistent metric definition, and a cost budget; the discipline reduced to one sentence, analytics must never share fate with a transaction.

At mastery the rungs stop being a sequence of tricks and become a single decision framework. Every reporting requirement arrives with four questions, and the answer to them picks the tool: How fresh must it be (real time, minutes, overnight)? How much does it cost to serve at the volume it'll be hit? How flexible must the querying be (one fixed dashboard, or open ended analyst exploration)? And how must its load be isolated from the transactional system? A near real time operational counter, a fixed executive dashboard refreshed hourly, and an analyst's ad hoc exploration are three different problems with three different right answers, a cached rollup off a replica for one, an incremental summary table for another, a warehouse for the third, and the master reaches for the layer the requirement demands rather than the one they reflexively favor. Reaching for a warehouse when a replica and a rollup would do is as much a failure of judgment as trying to serve everything off the primary.

Seen whole, the guide is a layered defense of one asset, the transactional system that runs the business, against one threat: analytical load. You isolate the load onto a replica, reshape it with denormalized read models, pre aggregate it into rollups and materialized views, make that pre aggregation scale with incremental merges, cache the assembled results, capture what the OLTP tables never held with an event pipeline, and graduate to a warehouse when the homegrown stack is genuinely outmatched. And the master treats the whole thing as a product: reports have owners and freshness SLAs ("the revenue dashboard is current as of the top of each hour"), a metric means the same thing everywhere it appears, and every layer has a cost you can name and defend. The entire discipline compresses into one sentence you can teach a junior in a hallway: a report and a transaction must never share fate, give analytics its own load, its own shape, and its own freshness contract, so the heaviest dashboard the business can dream up never once makes checkout stutter.

Handle: Every analytics feature is a freshness and isolation decision; never let a report share fate with a transaction.

Lesson./lessons/L10 analytics backend as a system.md


Part 4. High Level Lesson.

Reporting & Analytics Backend, Serve the Dashboard Without Killing Checkout.

A standalone mini course. Everything you need is in this one file, no other lesson required. Read it end to end, or use it as a sparring partner for voice Q&A: cover a Part, quiz yourself, flip back only when stuck.

How to use this file.

This is the whole ten rung ladder compressed into one self contained walkthrough. Each Part below covers one rung: the Handle (the one sentence version you should be able to say from memory), the mechanism explained in full prose, a worked example, and a short self quiz. Read straight through the first time. After that, you can jump to any Part and it'll stand on its own, each one restates the context it needs rather than assuming you remember the previous Part.

The through line that ties all ten parts together, worth holding in your head before you start: a report must never share fate with a transaction. Every technique in this course is a different way of buying that separation, different resource, different cost, different freshness guarantee, but that's the whole job, end to end.

Part 1, Why reports threaten your app.

Handle: The dashboard and the checkout are fighting over one database, and the dashboard fights dirty.

The mechanism.

Start with the core collision, because everything else in this course is a response to it. Your production database serves two fundamentally different kinds of requests, and people call both of them "just a query," which hides how differently they behave.

A transactional query, someone adding an item to a cart, submitting an order, logging in, touches a handful of rows, usually by primary key or a narrow index range, holds whatever locks it needs for milliseconds, and gets out of the way. It's the bread and butter workload your application database is built for: high concurrency, short duration, small footprint per request.

A reporting query, "total revenue by product by month for the last two years", is a completely different animal wearing the same clothes. It scans millions of rows, groups and aggregates them, runs for seconds or minutes, and while it runs it is actively consuming shared resources the whole time. Both are "SQL." Both might even show up in the same codebase, called from the same framework. But one is a point lookup and the other is a wide aggregating scan, and running both against the same database means putting a sprinter and a marathon runner on the same single lane track and expecting neither to block the other.

Here is what actually breaks when they collide, resource by resource:

CPU. A point lookup uses an index and touches a few pages, microseconds of CPU. An aggregating scan can pin a core (or several) for seconds to minutes, computing sums, sorts, and groupings across a huge row range. Every transactional query queued behind that work on the same core waits longer than it should. The database schedules work, not priority, it has no innate concept that checkout matters more than a dashboard refresh.

I/O and cache. Transactional workloads are tuned around an assumption: most reads hit rows already warm in the buffer pool, the stuff people are actively looking at right now. A reporting query that scans a huge date range pulls cold pages off disk, and in doing so evicts the warm pages transactional queries depend on. This is the quiet killer, because the damage doesn't end when the report finishes, everyone who queries right after it now hits a colder cache and pays for it.

Locks. This is the one that turns "slow" into "down." Depending on isolation level, a large aggregating scan can hold shared locks across a wide swath of rows for its whole duration. If a write needs a conflicting lock on any of that data, even a mundane order status update, it blocks until the report finishes. A slow SELECT has just become a blocked, timing out WRITE. Modern MVCC engines (Postgres, MySQL/InnoDB) reduce this in the common case by letting readers not block writers, but long running reads still hold back cleanup work and can still collide with writers under stricter isolation or explicit locking.

The connection pool. This is the most mechanical failure and the easiest to reproduce. Your app almost certainly caps concurrent database connections, say, 50. A dashboard endpoint running three heavy queries per page load, viewed by ten people at once, can occupy a meaningful slice of that pool for the many seconds each query takes. Every connection it holds is a connection checkout can't get. And unlike CPU or I/O, which degrade gradually, things just get slower as contention rises, a connection pool is a hard wall. Once it's full, the next request doesn't get a slow connection, it gets no connection, and either queues until timeout or fails outright. This is why "the CEO opened the quarterly dashboard and checkout started timing out" is such a common, almost folkloric outage story: nobody wrote buggy code, the dashboard query was even correct, it just did what aggregation queries do, touch a lot of data, on the one system that also has to respond in milliseconds, every time, no exceptions.

The lesson underneath all four of these is structural, not tactical: the fix is not "make the report faster." You can optimize a report's SQL and it will still, at whatever speed, be competing for the same CPU, I/O, locks, and connections checkout needs. The real fix is isolation, separating analytical load from transactional load so that no matter how heavy a report gets, it structurally cannot degrade the transactions the business runs on. Every later rung in this course is a different way of buying exactly that isolation.

A practical diagnostic worth internalizing now: classify any query not by what it's called in code, but by the ratio of rows touched to rows returned. A query that scans two million rows to return fifteen is reporting shaped no matter what endpoint it lives behind, run EXPLAIN and look at the estimated rows scanned versus rows returned if you're ever unsure.

Worked example.

Your team ships an "Admin Stats" page that runs directly against the production primary, synchronously, whenever anyone loads the page. It works fine in staging (5,000 seed rows, 20ms). In production, the orders table has 40 million rows spanning three years. The finance lead loads the page every morning at 9am to check yesterday's numbers. One morning, three people on the finance team open it within the same minute, three concurrent full history scans. The connection pool (capped at 40) fills with these three long running queries plus their normal load, checkout requests start queuing for a connection, and within ninety seconds customers are seeing timeout errors at checkout. Nobody touched the checkout code. The report, merely by being big, synchronous, and pointed at the primary, took it down. The postmortem's real finding isn't "the query needs an index" (though it does); it's "this query should never have been allowed to run against the primary, in the request path, with no isolation from the connection pool checkout depends on."

Self quiz.
Why is "the query is read only, so it's safe" a dangerous half truth?
Why does a connection pool fail as a hard wall rather than a gradual slowdown, unlike CPU or I/O contention?
A report scans 2 million rows to return 15. What does that ratio tell you, and what should you consider before trying to speed the query up?

Answers
Read only doesn't mean resource free. It still consumes CPU, evicts cache that transactional queries rely on, can hold locks that block writers depending on isolation level, and, most dangerously, occupies connection pool slots checkout needs. A read only query can cause a full write path outage without ever writing a byte.
CPU and I/O contention degrade continuously, queries just get slower as contention rises. A connection pool has a hard numeric cap; once every connection is checked out, the next request doesn't get a slower connection, it gets none, and either queues to timeout or fails outright. That's binary, not gradual.
That ratio ( 130,000:1) marks it as reporting shaped regardless of its label. Before optimizing its speed, ask whether it should run somewhere else entirely, isolation protects checkout even if the query itself stays exactly as slow; speed alone doesn't protect checkout if the query still runs hot against the primary.

Part 2, OLTP vs OLAP.

Handle: One database tuned for many tiny writes cannot also be great at a few gigantic reads.

The mechanism.

Part 1 showed you the collision. This part explains why it's structural rather than incidental, why you can't just tune your way out of it.

Databases (and the schemas built on top of them) are optimized for one of two fundamentally different workload shapes, and the two want opposite things from the physical layout of data.

OLTP, Online Transaction Processing, is the world of your application database. It's thousands of concurrent short transactions, mostly point lookups by primary key and small writes, against a normalized schema. Normalization means each fact is stored exactly once, a customer's address lives in one customers row, referenced by foreign key from every order, rather than being copied onto every order row. This keeps writes cheap and consistent: update the address once, and every order that references it is automatically "up to date" because it never stored a separate copy to begin with. The ideal physical storage for this is row oriented: all the columns of a single row are stored together on disk, so fetching or writing one full row, one order, one customer, is a single, cheap I/O operation.

OLAP, Online Analytical Processing, is the world of reporting. It's a smaller number of enormous read queries that scan whole columns across millions of rows, join across tables, and aggregate. Its ideal physical layout is columnar: each column is stored contiguously on its own, so a query like reads only the revenue column off disk instead of dragging every other column of every row along with it. If you only need one or two columns out of forty to compute an aggregate, columnar storage means you only pay for the columns you touch.

These aren't matters of taste, they are literally opposite optimizations of the same physical resource (how bytes are laid out on disk and read into memory). A schema normalized for cheap, consistent writes forces analytical queries into expensive multi table joins, because the facts a report wants together (customer region, product category, order total) are deliberately split apart across tables to keep writes atomic and non redundant. Row storage that makes a point lookup fast, grab one row, all its columns, done, makes a full column scan slow, because reading "just the revenue column" from row oriented storage still means reading every other column along the way, since they're interleaved on disk. Columnar storage that makes cheap makes writing or updating a single full row expensive, because that one row's data is now scattered across dozens of separate column files instead of sitting together.

This is why you cannot simply "tune" your OLTP database into a good analytics engine. An index helps a point lookup enormously, that's exactly the kind of access pattern indexes are built for. But the wide aggregating scan a dashboard needs is precisely the thing the OLTP engine, and its row oriented, normalized design, is built not to specialize in. You can add every index you want and the fundamental physical mismatch, reading whole rows to answer a question that only needs two columns, joining five normalized tables to reconstruct one denormalized fact, remains.

Understanding this split is what turns Part 1's incident from a mystery into an expected consequence: you were running an OLAP shaped workload on an OLTP shaped system, and the two were always going to fight, no matter how carefully the query was written. Every technique from Part 3 onward is a way of giving the analytical workload something structurally closer to what it actually wants, more isolation, a different shape, precomputed answers, rather than trying to force one engine to be excellent at both jobs simultaneously.

Worked example.

Your orders table is normalized, with referencing and. This is exactly right for OLTP, placing an order is one insert into orders, a few inserts into order items, and nothing else needs to change; the schema keeps writes small and consistent. Now ask it for "revenue by region and product category, last 90 days." That single question requires joining orders to customers to get region, joining order items to orders to get line level revenue, and joining order items to products to categories to get category, a four or five table join across potentially tens of millions of rows, computed fresh every time, with the row oriented storage forcing the engine to drag every unrelated column of every touched row along for the ride. Adding an index on orders.created at speeds up finding "orders in the last 90 days," but does nothing about the join fan out or the column scan shaped cost of the aggregation itself. This is the structural reason the query stays slow no matter how well indexed the OLTP schema is, the schema was never shaped for this question.

Self quiz.
Why does normalizing a schema for cheap writes make it expensive for analytical reads?
Why does row oriented storage help a point lookup but hurt a wide column aggregation?
A teammate says "let's just add more indexes to make the dashboard query fast." What's the flaw in that plan?

Answers
Normalization stores each fact exactly once and splits related facts across separate tables to keep writes atomic and non redundant. That's ideal for a single row write, but an analytical query that wants many of those facts together (customer region + product category + order total) now has to reconstruct them via multi table joins across potentially millions of rows, the very thing normalization was designed to defer, not eliminate.
Row oriented storage keeps all columns of one row together on disk, so fetching/writing one full row is one cheap I/O, ideal for a point lookup. But an aggregation that only needs one or two columns (e.g., ) still has to read every other interleaved column along the way, because they're physically stored together, not by column, so a wide scan pays for data it doesn't need.
Indexes accelerate finding specific rows (e.g., a date range), but they don't fix the structural cost of joining many normalized tables together or the column scan shaped cost of aggregating across millions of rows. The engine and schema are optimized for point lookups, not wide scans, and no index changes that underlying physical mismatch.

Part 3, Read replicas for reporting.

Handle: Give reports their own copy of the database so their heavy reads can't crush the writers.

The mechanism.

If reports and transactions are structurally destined to fight over shared resources on one database, the cheapest and lowest effort fix is to stop putting them on the same database at all. A read replica is a continuously updated copy of the primary database: the primary streams its changes (via its write ahead log or equivalent replication mechanism) to the replica, which applies them so it holds, very nearly, the same data as the primary. You point all reporting and dashboard queries at the replica instead of the primary. Now a monstrous aggregating scan burns CPU and I/O on a machine whose only job is to be scanned; the primary, and the transactions it serves, never feel it.

This is often the single highest leverage move in this whole course, for two reasons. First, it's cheap: most production databases (Postgres, MySQL, and their managed cloud equivalents) support replication essentially out of the box, with no application code changes beyond pointing reporting queries at a different connection string. Second, it directly buys the load isolation Part 1 established you need, CPU contention, cache eviction, lock contention, and connection pool exhaustion on the primary are all avoided, because the heavy work simply isn't running there anymore.

The cost you take on is replication lag: the replica is always slightly behind the primary, typically by milliseconds to a few seconds, more under heavy write load or network hiccups. That makes replica reads eventually consistent rather than immediately consistent, a report run against the replica might not yet reflect an order placed one second ago on the primary. For analytics, this is almost always an acceptable trade. A revenue dashboard genuinely does not care that it's three seconds stale. The consistency guarantee that does matter, read your writes, seeing the effect of the action you personally just took, belongs to the transactional path (a user should immediately see their own order confirmation), not the reporting path, so pointing reports at a lagging replica rarely causes a real problem in practice.

Here is the crucial thing a replica does not do, and it's the single most important thing to hold onto from this rung: it doesn't make the query itself faster. The replica has the exact same normalized schema and the exact same row oriented storage as the primary, it's a copy, not a redesign. The wide analytical scan that took thirty seconds on the primary still takes thirty seconds on the replica; you have simply moved where that thirty seconds of pain happens, from a machine that also serves checkout to a machine that serves nobody who matters if it's briefly saturated. You bought isolation. You did not buy speed. Isolation comes first in this course's ordering deliberately, it's the cheapest, most general purpose fix, and every subsequent rung (denormalization, rollups, caching) is about attacking the query's actual cost, which a replica leaves completely untouched.

Worked example.

Following on from Part 1's incident: the team's first fix isn't to rewrite the Admin Stats query, it's to stand up a read replica of the primary Postgres database (most managed Postgres offerings support this with a few clicks or a ), and repoint the Admin Stats endpoint's connection string at the replica instead of the primary. The query is exactly as slow as before, still a full scan of orders grouped by day, still thirty seconds. But now when three finance people load the page simultaneously, those three thirty second scans burn CPU, I/O, and connections on the replica, which has its own separate connection pool and its own hardware. Checkout, running entirely against the primary, never notices. The outage risk from Part 1 is eliminated even though nobody touched a single line of the report's SQL. The team now has room to work on making the query itself cheap, which is exactly where Parts 4 and 5 pick up.

Self quiz.
What specific problem does a read replica solve, and what problem does it explicitly not solve?
Why is replication lag usually acceptable for analytics but not for the transactional path?
A teammate points the reporting queries at a replica and says "great, now the dashboard will load fast." What's wrong with that expectation?

Answers
It solves load isolation, heavy reporting scans run on separate hardware/connections from the primary, so they can't starve transactional queries of CPU, I/O, locks, or connection pool slots. It does not solve query speed, the replica has the identical schema and storage layout as the primary, so the same expensive scan takes the same amount of time to run there.
Analytics reports (revenue dashboards, summaries) tolerate being a few seconds stale without any real business impact. The transactional path needs read your writes consistency, a user must immediately see the effect of their own action (e.g., their order confirmation), which a lagging replica can't reliably guarantee, so that path stays on the primary.
A replica isolates load, it doesn't speed up the query. The dashboard will be exactly as slow to compute as it was before, it just won't take checkout down while it runs. Making it actually load fast requires reshaping or precomputing the query's answer (denormalization, rollups), not just relocating where it runs.

Part 4, Denormalization for reads.

Handle: Pay at write time to pre join the mess, so the report is one flat scan instead of a ten table join.

The mechanism.

A replica isolates the load but leaves the query exactly as slow as it always was, and Part 2 already told you a big reason why: shape. The normalized OLTP schema splits one business concept across many tables, an order references a customer, who references a region; a line item references a product, which references a category, because that split is what makes writes cheap and consistent. But it means a reporting query has to reassemble all of that on every single run: join five or ten tables, and re derive the same computed fields (line total, region name, category name) from scratch, every time someone loads the report.

Denormalization for reads attacks that shape directly, rather than trying to make the join itself faster. You build a separate, wide, flattened table purpose built for reading, something like order facts, where each row already carries the customer's region, the product's category, and the computed line total, with all the joins pre joined and all the derivations pre derived at write time (or on a refresh schedule) instead of at read time. The report that used to require a ten table join with several computed expressions becomes a single scan of one table where every column the report needs is already sitting side by side in the same row.

The conceptual leap worth naming explicitly is separating the write model from the read model, the same instinct behind CQRS (Command Query Responsibility Segregation), where the shape you write through is deliberately different from the shape you read from. The normalized tables remain the single source of truth, optimized for correct, cheap, non redundant writes, you never denormalize the tables checkout actually writes to. The denormalized table is explicitly a derived structure, built purely to make reads fast, and it's allowed to be redundant (the same category name copied onto a million order rows), wide (many more columns than any one normalized table), and slightly stale, because its only job in life is to be quick to scan.

You are trading something real to get this. Extra storage, the same underlying facts now effectively live twice, once normalized and once flattened. And extra work at write time or on a refresh schedule to keep the flattened table in sync with its normalized sources, either your application code writes to both the normalized tables and the denormalized read model in the same transaction (or via an outbox/event mechanism), or a scheduled job periodically rebuilds the flattened table from the normalized ones. That trade, pay more at write time and in disk, so that reads become close to free, is the recurring bargain that runs through the rest of this course. Denormalization for reads is its first clean instance, and every later rung (rollups, caching) is a variation on the same theme: move cost from read time, where it's paid on every single request, to write time or on a schedule, where it's paid once.

Worked example.

Continuing the earlier schema: reporting on "revenue by region and category, last 90 days" required joining orders, order items, products, categories, and customers. The team builds, populated by a job that runs the full join once and writes the flattened result. Going forward, every new order triggers an insert into order facts alongside the normal normalized inserts (kept in sync via the application code, in the same transaction, or via a change data capture job that watches the normalized tables). The dashboard query changes from a five table join to, one table, no joins. It's still scanning a lot of rows (denormalization alone doesn't precompute the aggregate, that's the next rung), but the per row cost dropped enormously because there's no join fan out and no repeated derivation of region/category names on every run.

Self quiz.
Why does denormalization for reads not touch the tables checkout writes to?
What two costs do you take on in exchange for a flatter, faster to scan read model?
Denormalization alone still leaves the query scanning many rows to aggregate. What earlier course fact explains why that's still an improvement over the original normalized join?

Answers
The normalized tables remain the write model and source of truth, optimized for cheap, consistent writes, that's the job OLTP schemas exist to do well (Part 2). The denormalized table is a separate, derived read model built purely to make reporting reads fast; keeping the write path normalized preserves write correctness and cost while giving reads their own optimized shape.
Extra storage (the same facts effectively duplicated, once normalized and once flattened) and extra write time or scheduled refresh work to keep the flattened table in sync with its normalized sources.
Even without precomputing the aggregate, removing the multi table join and the per row re derivation of computed fields (like region/category names) reduces the cost of each row touched, the scan itself is over fewer, denser, pre joined rows instead of requiring join fan out across five tables on every run.

Part 5, Rollup tables and materialized views.

Handle: Compute the number once and store it small; don't re aggregate a million rows on every dashboard load.

The mechanism.

Even flattened and running against a replica, a dashboard that aggregates from raw rows is doing something wasteful: it scans two years of order facts to compute twelve monthly revenue numbers, and it redoes that full scan every single time someone opens the page. Twenty viewers a day means twenty identical scans producing the exact same answer, modulo the handful of rows that arrived since the last view. The insight behind pre aggregation is simple once stated: the answer barely changes between requests and is tiny compared to the source data, so compute it once and store the small result, rather than recomputing it live on every read.

A rollup table (also called a summary or aggregate table) is exactly that: a table like daily revenue by product, where a scheduled job has already run the and written one row per product per day. The dashboard now reads a few thousand pre summed rows instead of scanning millions of raw ones, a query that took thirty seconds returns in milliseconds, because the expensive work (the scan and the aggregation) already happened, once, ahead of time, instead of once per page load.

A materialized view is the database native version of the same idea. A plain (non materialized) view is just a stored query, it re executes live every time you read from it, so it's always current but exactly as slow as running the underlying query directly. A materialized view instead physically stores its result set on disk, like a table, and is refreshed, recomputed, on demand or on a schedule via an explicit REFRESH command. Reading a materialized view is as cheap as reading any other table; the cost is paid at refresh time instead.

The single most important design decision in a rollup is its grain, the level of detail one row represents. daily revenue by product has a grain of one row per (day, product): you can always sum days up into months, or products up into categories, because rolling up from a finer grain to a coarser one is just further aggregation. But you can never recover an hour of detail from a table whose grain is a day, that information was thrown away when the rollup was built. This means the grain must be at least as fine as the finest slice any consumer of the rollup will ever need. Choose it too coarse and a legitimate follow up question ("break that down by region") becomes unanswerable without rebuilding the rollup from scratch. Choose it too fine, adding dimensions "just in case", and the rollup approaches the size of the raw data, multiplying storage and refresh cost while barely reducing query cost; you've saved little for a lot of extra maintenance.

Choosing between a rollup table and a materialized view is a real decision, not a style preference. A rollup table is one you write to yourself, either your application code upserts into it as data changes, or a scheduled job recomputes it, so you own the schema, the refresh logic, and the correctness guarantees, and it works with any database including ones with no materialized view support, and it's the only real option for cross database rollups (aggregating from more than one source system into one table). A materialized view is less code to stand up (the database handles storage and much of the refresh mechanics), but by default its refresh is a full recompute, it reruns the entire underlying query and replaces the whole result set. That's simple and always correct, but its cost scales with the total size of the source data, not with what actually changed, so refreshing a materialized view over forty million orders every ten minutes eventually costs more than the dashboard query it was meant to replace. Many teams start with a materialized view because it's fast to stand up, then graduate to a hand maintained rollup table once refresh cost becomes the actual bottleneck, which is exactly the problem the next rung, incremental aggregation, solves properly.

One trap worth naming as its own idea: a materialized view is not automatically fresh just because it looks like a view. It's a snapshot frozen at the last refresh, unlike a plain view, which is always current because it re executes live. Without an explicit freshness signal (an updated at/refreshed at column, a monitored refresh schedule), a broken refresh job looks identical to a healthy one from the outside, the numbers simply quietly stop updating, and nobody notices until someone asks why revenue "didn't grow" for two weeks.

Worked example.

The team's flattened order facts table (from Part 4) is now fast to scan per row, but the CEO dashboard still aggregates two years of it live on every page load, taking several seconds. They build a rollup, populated nightly (and upserted incrementally through the day) by a job that runs and writes the result. The dashboard query changes to, a primary key range scan over a few hundred rows, costing almost nothing whether one person or a thousand people load the page. The team deliberately chose the grain as rather than because no current dashboard panel breaks revenue down by region, adding that dimension "to be safe" would have multiplied row count and upsert cost for a breakdown nobody was asking for.

Self quiz.
Why can you never recover finer grained detail from a coarser rollup, and what does that imply about choosing a grain?
A teammate says a materialized view "is always accurate because it's a view." Why is that wrong?
What's the difference between what a read replica buys you (Part 3) and what a rollup table buys you? Why did you need the replica idea first?

Answers
Building a rollup at a given grain discards the finer detail below it, a daily rollup never stored hourly breakdowns, so there's nothing to recover. This means the grain has to be chosen at least as fine as the finest slice any real consumer will ever need, since going finer later requires rebuilding the rollup from source data, not just re querying it.
A materialized view stores a snapshot as of its last REFRESH, it is not re executed live like a plain (non materialized) view. Without an explicit freshness signal and a monitored refresh schedule, it can silently go stale, and nothing in the query itself reveals that it's out of date.
A read replica isolates load, the expensive scan runs on separate hardware so it can't starve checkout, but the query itself is exactly as slow to run. A rollup table isolates cost, it makes the query cheap by precomputing the answer ahead of time. You needed the replica idea first because even a rollup's refresh job has to run a heavy scan somewhere, and you want that scan to run off a replica, not against the primary that also serves checkout.

Part 6, Incremental aggregation.

Handle: Don't re add the whole history every night, fold in only what's new, and know which metrics you're allowed to add.

The mechanism.

Part 5 gave you rollups that turn an expensive live scan into a cheap read. But a rollup refreshed by fully recomputing from all of history has a hidden time bomb: its refresh cost grows with your total data, not with the new data since the last refresh. The nightly job that took two minutes last year takes two hours this year, and eventually stops finishing inside its scheduled window. Incremental aggregation fixes this by doing work proportional only to what actually changed.

The mechanism is a high watermark refresh loop. A watermark is a saved position, "the last row (by timestamp or ID) I've already folded into the rollup." Each refresh cycle: read the current watermark; query the source for rows changed since it (crucially, using the row's updated at, not its created at, so that edits to old rows re enter the delta batch, this matters enormously for the late data problem below); aggregate that delta batch by the rollup's grain; merge the result into the existing rollup rather than overwriting the whole table; then advance the watermark to the newest timestamp seen. The nightly job now scales with a day's worth of new data, forever, instead of with all of history.

The catch, and the concept that separates real understanding from pattern copying, is that not every measure can be merged this way. A measure is additive if partial results from disjoint batches can be combined with plain arithmetic and still equal the true total: SUM, COUNT, MIN, and MAX all merge trivially, today's sum plus yesterday's stored sum is the correct combined total, regardless of merge order (they're associative and commutative). A measure is non additive if it cannot be combined this way. The clearest example is, the number of unique customers who ordered today, plus the number who ordered yesterday, is not the number of unique customers across both days, because someone who ordered on both days gets counted twice. Percentiles and medians have the same problem: the median of batch A and the median of batch B tell you nothing mathematically about the median of the combined set. Even averages are secretly non additive when built from other rollups, you cannot average two averages and get the combined average unless the batches happen to be equal sized, so the standard fix is to store the numerator (SUM) and denominator (COUNT) separately in the rollup and divide only at query time, never pre dividing and storing the average itself. For genuinely non additive metrics you need to merge anyway, there are three real options, increasing in machinery: recompute the whole aggregate from raw rows (correct but reintroduces the expensive scan, sometimes fine for a rarely viewed metric); recompute just the affected bucket from source rows (bounded cost if the bucket is small, and correct because you're throwing away and redoing, not attempting to merge partial results); or use a mergeable approximate structure, a "sketch", like HyperLogLog for approximate distinct counts or t digest for approximate percentiles, which are specifically designed so combining two sketches is a cheap, exact operation even t truncated

The second hard problem is that data doesn't arrive in order, and buckets don't stay closed. Late data is a row whose event time is old but which arrives (or syncs) after you've already advanced the watermark past that point, an offline mobile client syncing an order two days later, a delayed webhook from a payment processor. Restatement is when an already aggregated row's value changes, a refund, a chargeback, a corrected invoice, the row isn't new, but its contribution to a bucket you already closed is now wrong. Both defeat a naive "append only new rows since watermark" strategy, because that strategy's whole premise is that once you've moved past a point in time, you're done with it. The structural fixes are watermarking on updated at (so edits to old rows resurface in the next delta batch) and a trailing reopen window, deliberately re scanning and recomputing the last N days on every refresh regardless of what the watermark says, as a safety margin against anything that slips through the updated at mechanism (a manual DB fix that bypasses application code, a backfill, clock skew).

This is where idempotency becomes non negotiable. If the refresh job crashes after writing a partial merge but before advancing the watermark, and the same batch runs again on retry, the result must be identical to running it once. A naive is not idempotent, running it twice double counts. The safe pattern is replace partition: instead of adding a delta to an existing bucket's value, recompute the whole bucket fully from source rows and overwrite it. This is naturally idempotent (rerunning gives the same answer every time) and handles late/restated data for free, at the cost of rescanning more source rows per refresh than a strict delta would. Most production systems use replace partition at a small, cheap to rescan grain, "always fully recompute today's bucket, never touch closed buckets except via the reopen window", because a full bucket recompute structurally cannot double count, while a pure additive delta can, silently, the moment a retry or a late row shows up.

Worked example.

The daily revenue rollup from Part 5 is refreshed incrementally: a refresh state table tracks last processed updated at. Each run queries, groups the delta by day, and for each affected day, recomputes that entire day's bucket from all order facts rows for that day (replace partition) rather than adding the delta to the stored total, deliberately, because a refund posted today against an order from twelve days ago needs to correctly revise that twelve day old bucket, and a pure additive delta approach with no reopen window would never touch it again once closed. The team also adds a distinct customers column using an HLL sketch rather than a raw, because they need weekly and monthly rollups built on top of the daily ones, and summing daily distinct customer counts would badly overcount anyone who ordered on more than one day. A nightly full recompute runs independently as a reconciliation pass, alerting if it disagrees with the incrementally maintained values beyond a small tolerance, the tripwire that catches every case the incremental logic didn't anticipate.

Self quiz.
Why can't you get a weekly rollup by summing seven daily rollups?
A refresh job does and crashes before recording the new watermark, so the batch reruns on retry. What breaks, and what's the standard fix?
Why should a watermark be based on updated at rather than created at or the event's own timestamp?

Answers
Distinct count sets can overlap across days, the same customer ordering on multiple days within the week, so summing the daily counts double counts anyone who appears in more than one day's set. Distinct counts aren't additive; you need raw rows, a mergeable sketch (HLL), or a rollup built directly at the weekly grain.
The delta gets applied twice, silently inflating the total by one batch's worth of value, a classic non idempotent retry bug. The standard fix is replace partition: recompute the affected bucket fully from source rows and overwrite it, so rerunning the same batch produces the same final answer instead of compounding it; alternatively, tie the rollup write and watermark advancement to a single transaction so a crash mid refresh can't leave the system half applied.
created at/event time is fixed at row creation and never changes, so a later edit to that row (a refund, a correction) won't have a timestamp past an already advanced watermark and will never be picked up by a "rows since watermark" query. updated at changes whenever the row is modified, so edits to old, already closed rows correctly resurface in the next refresh's delta batch.

Part 7, Caching report results.

Handle: The same dashboard viewed by a thousand execs should be computed once, cached, and served, mind the stampede when it expires.

The mechanism.

A rollup makes the underlying query cheap, but there's a layer above it still worth optimizing: the fully assembled report itself, the specific dashboard, for a specific date range and filter set, rendered into a specific JSON payload or chart. If a thousand people open the same "company overview" dashboard within the same hour, and it produces the same answer for all of them, recomputing it a thousand times, even against a cheap rollup, is a thousand times more work than necessary.

A result cache stores the finished, assembled answer, keyed by everything that determines it: the report name, its parameters (date range, filters), and typically a time bucket (so the cache key naturally rotates, e.g., "the 2pm 3pm version of this report"). The first request computes the report (querying the rollup, formatting the payload) and writes it to the cache; the next nine hundred ninety nine requests within that time bucket read the cached value directly and never touch the rollup, the replica, or any database at all.

The freshness bargain that makes this safe is the same one running through the whole course: a report can tolerate being a few minutes stale in a way a bank balance mid checkout never could. So a TTL (time to live) of five or fifteen minutes on a cached report is usually perfectly acceptable, and time based expiry is often simpler and safer than trying to precisely invalidate the cache the instant underlying data changes, which requires tracking every write path that could affect the report and firing an invalidation for each one. Most reporting systems just let the cache entry age out and get recomputed fresh, rather than chasing exact invalidation.

The failure mode that separates a naive cache from a robust one is the cache stampede (also called a thundering herd): a wildly popular dashboard's cache entry expires, and in the same instant, all thousand concurrent viewers miss the cache simultaneously and all fire the expensive recomputation at once. This is exactly the load spike caching was meant to prevent, now concentrated into a single moment, and it can hammer the underlying replica or rollup hard enough to echo back toward the transactional system if resources are shared anywhere upstream. The standard fixes are a lock or single flight pattern (only one of the thousand concurrent requesters actually recomputes; the rest wait briefly and then read the freshly written cache value instead of each independently recomputing), or serving the slightly stale value while a single background refresh runs to replace it (so nobody waits, and nobody stampedes).

It's worth being precise about how a result cache differs from a rollup, because the two are easy to conflate, both "precompute" in some sense, but they differ on a real axis. A rollup is eager and maintained: a scheduled job or incremental process actively keeps it current whether or not anyone is looking at it, and it's always sitting there ready to be read. A cache is lazy and expiring: it's populated on demand only when the first requester actually asks for that specific report plus parameters combination, and it's discarded after its TTL regardless of whether anyone asked for it again. You very often want both layered together, a rollup so the underlying query is cheap even on a cache miss, and a result cache on top so the fully assembled dashboard is served without even touching the rollup on the overwhelming majority of requests.

Worked example.

The "Company Overview" dashboard, backed by daily revenue rollup, is opened by roughly forty people across the org every morning between 8:55am and 9:05am. Without a result cache, that's forty separate queries against the rollup and forty separate JSON assembly passes in the same ten minutes, cheap individually, wasteful in aggregate. The team adds a result cache keyed by with a 15 minute TTL. The first request at 8:55 computes the report and caches it; the next thirty nine requests in that window read the cached payload directly. At 9:10, the bucket rolls over and the cache entry expires, but because the dashboard's popularity is now concentrated right at the top of each hour, the team adds a single flight lock so that when the entry expires and a burst of viewers all miss simultaneously, only the first one recomputes while the rest wait a few hundred milliseconds and then read the same freshly cached result, rather than forty concurrent recomputations all hitting the rollup at once.

Self quiz.
What's the practical difference between a rollup and a result cache, even though both "precompute" something?
What is a cache stampede, and name one standard fix for it.
Why is a time based TTL often preferred over precise invalidation for report caching?

Answers
A rollup is eager and maintained, a job keeps it current regardless of whether anyone reads it, and it's always available. A result cache is lazy and expiring, it's populated only when someone actually requests that exact report plus parameters combination, and it's discarded after a TTL whether or not it's read again. They're often layered together: rollup for cheap underlying queries, cache for avoiding even those queries on repeat requests.
A cache stampede is when a popular cache entry expires and many concurrent requesters all miss the cache at the same instant, all firing the expensive recomputation simultaneously, recreating the load spike caching was meant to prevent, concentrated into one moment. Fixes: a single flight lock (only one requester recomputes, others wait and read the result) or serving a slightly stale value while one background refresh runs.
Precise invalidation requires tracking every write path that could affect the report's underlying data and firing an invalidation exactly when each one occurs, real engineering overhead and a source of missed cases. A TTL is simpler to reason about and safe because reports already tolerate a few minutes of staleness (unlike transactional data), so letting the cache age out and recompute fresh is an acceptable and much simpler trade.

Part 8, Event and metrics pipelines.

Handle: Record what happened as it happens on its own stream, so analytics stops interrogating the checkout tables, and captures the clicks they never stored.

The mechanism.

Every technique so far has derived analytics from the transactional tables, replicating them (Part 3), flattening them (Part 4), rolling them up (Part 5), refreshing them incrementally (Part 6), caching the result (Part 7). The next conceptual jump is to stop interrogating the checkout tables for analytics at all, and instead have the application emit an event or metric as each meaningful thing happens: an order placed event, a page viewed event, a signup completed event, written to an append only stream or a dedicated events table, independent of, and separate from, the mutable OLTP schema.

This buys three distinct things at once, and it's worth separating them because they're easy to conflate into one vague benefit.

First, it removes analytics' dependency on the transactional schema's shape. Instead of reverse engineering "revenue by product category" from a normalized schema built for order placing, you record exactly the fields analytics wants, at exactly the grain analytics wants, at the moment the fact is true, no later reconstruction via joins required.

Second, it removes analytics' load from the transactional database entirely. Events flow to their own store (a queue, an append only log, a dedicated events table) as a side effect of normal application activity, rather than being extracted via a heavy query against live OLTP tables later.

Third, and this is the part most often missed, it captures data the OLTP tables never held in the first place. A product page view, a search that returned zero results, a checkout step a user started and then abandoned: none of these are rows in your orders table, because the transactional schema only needs to remember things that affect the business's current state. But they're exactly what a funnel report or an engagement dashboard needs, and there's no amount of clever querying against orders that will produce them, because the information simply was never recorded anywhere. An event pipeline is the only way to get it, because it records intent and behavior, not just committed transactions.

The shape of this pipeline is deliberately lightweight, and worth naming as three stages: emit (the application writes an event the moment something happens, a click, a page load, an order placed, typically fire and forget or via a lightweight async call so it doesn't slow down the user facing request); collect (events land in an append only log, a queue, or a dedicated events table, durable storage that doesn't try to be a live transactional system); and roll up (a job aggregates the raw event stream into the summary tables and rollups from Parts 5 and 6, using the same incremental, watermark based techniques). This is deliberately a pre warehouse pattern, you can build the whole thing inside your existing database and infrastructure, with a plain events table and a nightly (or incremental) aggregation job, long before you own a dedicated warehouse product. It's the same emit and rollup skeleton a real warehouse pipeline uses under the hood, just hosted on the tools you already have.

The deeper reason this matters conceptually, beyond the immediate practical wins: building this pipeline teaches the instinct that analytics is fundamentally about recording what happened as an immutable fact, separate from the mutable transactional state that represents "what is true right now." An order row gets updated (status changes, gets refunded); an order placed event, once written, never changes, it's a historical fact, not current state. That distinction, mutable current state tables versus an immutable append only history of what happened, is exactly the mental model a real data warehouse formalizes and scales up. Building a homegrown event pipeline first is what makes the eventual move to a warehouse (Part 9) a graduation of an existing pattern rather than a foreign new paradigm.

Worked example.

The team wants a signup funnel report: landing page view becomes signup form started becomes signup form submitted becomes email verified. None of these steps except the last one produces a row in any OLTP table, there's no signup form started table, because the transactional schema has no reason to remember a form was merely started. They add a minimal events pipeline: the frontend fires a lightweight, fire and forget call to for each funnel step, which writes into an append only table, deliberately simple, no foreign keys into the OLTP schema, no synchronous validation against it. A nightly job aggregates events into a table using the same incremental watermark pattern from Part 6. The dashboard reads the rollup, exactly as before, but now it can answer a question ("how many people start the signup form but never finish it?") that was structurally impossible to answer from the orders/users tables alone, because the abandoned attempts were never recorded anywhere except in this new event stream.

Self quiz.
Name the three distinct benefits an event pipeline buys you, separate from each other.
Why can't a sufficiently clever query against the orders table ever answer "how many users viewed the product page but didn't buy"?
What are the three stages of the emit collect roll up pipeline shape, and how does "roll up" connect back to earlier rungs in this course?

Answers
(1) Removes analytics' dependency on the transactional schema's shape, you record exactly the fields and grain analytics wants directly. (2) Removes analytics' load from the OLTP database, events flow to their own store instead of being extracted via heavy queries against live tables. (3) Captures data the OLTP tables never held at all, behavioral/intent data like page views or abandoned steps that were never written anywhere in the transactional schema.
Because the OLTP tables only store what's needed for the business's current state, a product page view that didn't lead to a purchase has no reason to be recorded in orders at all, so the information simply doesn't exist anywhere in that schema. No query, however clever, can retrieve data that was never written.
Emit (the app writes an event as something happens, typically async/fire and forget), collect (events land durably in an append only log/queue/table), and roll up (a job aggregates the raw event stream into summary/rollup tables). "Roll up" reuses exactly the rollup and incremental aggregation techniques from Parts 5 and 6, the event stream becomes the new source table those techniques are applied to.

Part 9, When to adopt a warehouse.

Handle: When you're maintaining a warehouse badly by hand, dozens of clashing rollups, cross source joins, ad hoc questions, buy a real one.

The mechanism.

There's a point where the elegant homegrown stack you've built across Parts 3 through 8, a replica for isolation, denormalized tables for shape, rollups for cost, incremental refresh for scale, a cache for serving, an events table for capture, stops being the right answer. The expert skill at this rung isn't building yet another clever homegrown fix; it's recognizing that point honestly, rather than heroically extending the homegrown system past where it should reasonably go.

The signals are concrete, and worth having as an actual checklist rather than a vague feeling:

Your rollups have multiplied and started to disagree with each other. What began as one clean daily revenue rollup has become a dozen overlapping summary tables, each built for a slightly different dashboard, each with a slightly different definition of "revenue" (does it include tax? refunds? which timezone?), and two dashboards now show two different numbers for "yesterday's revenue," and nobody can say with confidence which one is right.

Analysts keep needing ad hoc questions that no existing rollup answers. The whole value proposition of a rollup is that it's precomputed at a chosen grain for a known question. When the actual demand is "let me explore the data and ask whatever question occurs to me next," every new question means an engineer has to build a new rollup, and the team becomes a bottleneck on curiosity rather than an enabler of it.

You need to join across multiple source systems, not just multiple tables within one database, product usage data sitting in your OLTP database, billing data sitting in Stripe, marketing data sitting in an ad platform, support data sitting in a CRM. There's no single database that holds all of these, and no rollup table pattern extends cleanly across systems you don't operate.

Raw data volume has outgrown what your OLTP engine can scan in acceptable time, even running against a replica, you're pushing tens or hundreds of millions of rows and even isolated, indexed scans are becoming a real operational burden.

You want the genuine columnar, massively parallel scan speed a purpose built analytical engine gives, rather than the improvised speed of rollups layered over a fundamentally row oriented, single node OLTP engine.

When several of these are simultaneously true, the answer is a real data warehouse, a system built from the ground up for OLAP: columnar storage as its native design (not bolted on), MPP (massively parallel processing) execution that spreads a scan across many machines, effectively elastic scan compute, and a designed place for all your sources to land and be modeled together rather than joined ad hoc.

This is a genuine build vs buy and cost calculus, not a reflex to reach for as soon as things get slightly annoying. A warehouse is real money (storage plus compute, often billed by data scanned) and real new operational surface (a new system to run, secure, and understand). Plenty of businesses are well served by the homegrown replica rollup cache stack for years, and reaching for a warehouse too early, before the actual signals above are present, is its own mistake: unnecessary cost and complexity solving a problem you don't have yet.

The right frame, once the signals genuinely line up, is that you are graduating the pipeline you already built, not throwing it away and starting over. The events you're emitting, the rollup grain decisions you've already made, the additive versus non additive distinctions you already learned to respect, all of that carries over conceptually into the warehouse; the warehouse just gives those same ideas a home that's actually designed for the job, instead of one you improvised on top of an OLTP engine. This rung is deliberately the hand off point in this course: the moment you decide to adopt a warehouse, the center of gravity of the problem moves to a different discipline, data engineering and warehousing, which is where the deeper story (modeling, ELT/ETL, orchestration, warehouse native incremental models) continues.

Worked example.

Eighteen months after building the events pipeline from Part 8, the company has: eleven different rollup tables built by different engineers for different dashboards, two of which define "active user" differently (one counts logins, one counts any event); a data team that now wants to join product usage events against Stripe billing data and Salesforce CRM data to build a churn prediction dataset, which no rollup or replica can do since those systems aren't in the same database; and analysts increasingly asking one off questions ("how many trial users who viewed the pricing page more than twice converted within 14 days?") that no existing rollup was built to answer and that would each require a bespoke new table if built the old way. This is the concrete constellation of signals, clashing rollups, cross source joins, ad hoc exploratory demand, that says the homegrown stack has run out of road. The team adopts a warehouse: existing events continue to be emitted the same way, but now land in the warehouse (via a pipeline tool) instead of a local events table, and the rollup logic is rebuilt as warehouse native models with one agreed upon definition of each metric, replacing the eleven disagreeing tables with one source of truth.

Self quiz.
Name at least three concrete signals that indicate the homegrown stack has run out of road, not just "things feel slow."
Why is "graduating" the right frame for adopting a warehouse, rather than "starting over"?
Why is adopting a warehouse described as a genuine cost calculus rather than an automatic next step once a team is successful?

Answers
Any three of: rollups multiplying and disagreeing with each other on the same metric; analysts needing ad hoc questions no existing rollup answers; needing to join across multiple separate source systems (billing, CRM, ad platforms) that no single database holds; raw data volume outgrowing what the OLTP engine can scan acceptably even on a replica; wanting genuine columnar/MPP scan speed rather than improvised rollup speed.
Because the events you're already emitting, the grain decisions already made in your rollups, and the additive/non additive distinctions already learned all carry over conceptually into the warehouse, it's the same underlying analytics model, just given infrastructure actually designed for OLAP instead of one improvised on top of an OLTP engine. Nothing about the earlier work is wasted.
A warehouse is real ongoing money (storage and compute, often billed by data scanned) and real new operational surface to run and secure. Many businesses are well served by the homegrown stack for years; adopting a warehouse before the concrete signals are actually present means paying that cost and complexity to solve a problem that doesn't yet exist.

Part 10, The analytics backend as a system.

Handle: Every analytics feature is a freshness and isolation decision; never let a report share fate with a transaction.

The mechanism.

At mastery, the nine rungs above stop being a sequence of individual tricks and collapse into a single decision framework. Every new reporting requirement that lands on your desk arrives with four questions built into it, and the honest answers to those four questions pick the right tool, not habit, not whatever was used last time.

How fresh must it be? Real time (seconds), near real time (minutes), or is overnight genuinely fine? A near real time operational counter (how many orders are in flight right now) has completely different freshness needs than a monthly board deck.

How much does it cost to serve, at the volume it'll actually be hit? A dashboard one executive checks once a day has a different cost profile than a customer facing analytics page viewed by every paying user, every session.

How flexible must the querying be? Is it one fixed, known shape dashboard, or open ended analyst exploration where the next question can't be predicted in advance? A fixed dashboard is a rollup's ideal use case; open ended exploration is a warehouse's.

How must its load be isolated from the transactional system? Does it run in the request path of something users are waiting on, or is it comfortably async and out of band?

A near real time operational counter, a fixed executive dashboard refreshed hourly, and an analyst's ad hoc exploration of eighteen months of behavioral data are three genuinely different problems, and they have three different right answers, a cached rollup fed off a replica for the first, an incremental summary table with a result cache in front for the second, a warehouse for the third. The master's judgment is reaching for the layer the requirement itself demands, not the one they reflexively favor because it's familiar or was impressive the last time it solved a problem. Reaching for a warehouse when a replica and a rollup would have done the job completely is exactly as much a failure of judgment as trying to serve an analyst's open ended exploration off a single fixed rollup table, over engineering and under engineering are the same mistake, just pointed in opposite directions.

Seen as a whole, this course has built a layered defense of one asset, the transactional system that runs the actual business, against one recurring threat: analytical load. You isolate that load onto a replica (Part 3) so it can't starve checkout of CPU, I/O, locks, or connections. You reshape it with denormalized read models (Part 4) so a report is a flat scan instead of a multi table join. You pre aggregate it into rollups and materialized views (Part 5) so the read is a lookup, not a live computation. You make that pre aggregation scale with incremental, watermark based merges (Part 6) so refresh cost tracks new data, not total history. You cache the fully assembled results (Part 7) so a popular report is computed once and served many times. You capture what the OLTP tables never held at all with an event pipeline (Part 8), decoupling analytics from the transactional schema's shape and its load. And you graduate to a real warehouse (Part 9) when the honest signals say the homegrown stack has genuinely run out of road, not before, and not never.

The master treats analytics as a product, with the same operational rigor given to any other production system. Reports have owners and explicit freshness SLAs, "the revenue dashboard is current as of the top of each hour," stated plainly enough that everyone downstream can trust it without guessing. A metric means the same thing everywhere it's shown, "revenue" is defined once, not redefined independently by every rollup an engineer happens to build. And every layer in the stack has a cost that can be named and defended, nobody should be unable to explain why a given dashboard uses a replica plus rollup versus a full warehouse pipeline.

The entire discipline compresses into one sentence worth being able to say from memory, the same sentence that opened this course: a report and a transaction must never share fate. Give analytics its own load, its own shape, and its own freshness contract, so that the heaviest dashboard the business can dream up never once makes checkout stutter.

Worked example.

A product manager asks for three things in the same sprint planning meeting: (1) a live "orders in the last hour" counter for the ops team's wall display, (2) a weekly executive revenue by region and category report, and (3) the data team wants to explore whether trial users who engage with a specific onboarding flow convert at a higher rate, an open ended question with no fixed shape yet. Applying the framework: (1) needs near real time freshness, low query flexibility (one fixed number), and tight load isolation from checkout, a small rollup incrementally maintained every minute or two off a replica, no warehouse needed, wildly overkill for this. (2) needs low freshness urgency (weekly is fine), fixed query shape, and moderate cost tolerance, the existing daily revenue by product rollup plus a result cache handles it entirely, reusing infrastructure already built. (3) needs high query flexibility (nobody can specify the exact query shape in advance), joins onboarding flow events against trial conversion data that may span systems, and tolerates real staleness, this is the one legitimate candidate for pointing at a warehouse (if one exists) or, if the team hasn't graduated yet, exporting the relevant event and conversion data into a dedicated analyst sandbox rather than trying to force it through a fixed rollup. Three requirements in one meeting, three different right answers, chosen by the same four questions every time.

Self quiz.
What four questions does the master ask about every new reporting requirement before picking a tool?
List the layered defense in order, one verb per rung, from Part 3 through Part 9.
Why is reaching for a warehouse when a replica and rollup would suffice described as "exactly as much a failure of judgment" as under engineering?

Answers
How fresh must it be (real time / minutes / overnight)? How much does it cost to serve at the volume it'll be hit? How flexible must the querying be (one fixed dashboard vs. open ended exploration)? How must its load be isolated from the transactional system?
Isolate (replica) becomes reshape (denormalized read model) becomes pre aggregate (rollups/materialized views) becomes scale (incremental aggregation) becomes cache (result caching) becomes capture (event pipeline) becomes graduate (warehouse, when signals warrant it).
Because both directions waste resources relative to what the requirement actually needs, over engineering (a warehouse for a problem a rollup solves) spends unnecessary money and operational complexity, while under engineering (a single fixed rollup for open ended analyst exploration) fails to serve the actual need and forces workarounds. Good judgment means matching the tool to the requirement in either direction, not defaulting to either extreme.

Closing recap.

Ten rungs, one sentence underneath all of them: analytics must never share fate with a transaction. You now have the full vocabulary and the full toolkit, OLTP vs. OLAP, replicas, denormalized read models, rollups and materialized views, incremental watermark based aggregation with additive vs non additive measure discipline, result caching with stampede protection, event pipelines that decouple analytics from the transactional schema, and the honest signals for graduating to a real warehouse. Use this file to quiz yourself out loud, out of order, and if you can explain any Part's Handle and mechanism to someone else from memory, you've internalized that rung.


Part 5. Reporting Load Problem.

Why reports threaten your app.
A reporting query and a transactional query are both just "SQL," but they consume your database in opposite ways, and when they collide, checkout loses.

Tier: 1/10 Why reports threaten your app Lesson handle:

Intuition.

Picture your production database as a single kitchen with one stove, a handful of burners, and a line of tickets coming in. Most of the tickets are simple: "one burger, well done", grab a patty, flip it, plate it, done in ninety seconds. That's a transactional query: look up one order, update one row, commit, move on. The kitchen is built for a fast stream of these.

Now someone from corporate walks in and hands the chef a ticket that says "tell me the total weight of every burger this kitchen has ever cooked, broken down by day, for the last two years." To answer that, the chef has to go through every ticket stub ever filed, add them up, and produce one number. That's a reporting query, an aggregation over a huge slice of history to produce a small answer.

Both tickets go through the same kitchen. The corporate ticket doesn't ask for an unusual ingredient or a new burner, it asks for sustained, heavy use of the exact same equipment the burger line depends on. While the chef is buried in two years of stubs, the burger line backs up. That is the entire lesson: two very different workloads sharing one physical resource, and the big one starving the small one just by being big.

This is why "the CEO dashboard took down checkout" is such a common, almost folkloric outage story. Nobody wrote buggy code. The dashboard query was even correct. It just did what aggregation queries do, touch a lot of data, on the one system that also has to do what checkout does: respond in milliseconds, every time, no exceptions.

What's actually happening.

Let's get specific about what "sharing a kitchen" means in a real relational database, because each shared resource fails in a different way.

CPU. Your database has a finite number of cores. A point lookup  uses an index, touches a handful of pages, and returns in microseconds of CPU time. A reporting query that scans or aggregates millions of rows, grouping, sorting, computing sums, can pin a core (or several, if the engine parallelizes the scan) for seconds or minutes. During that time, every transactional query queued behind it on that core waits longer than it should. The database doesn't know or care that checkout is "more important", it schedules work, not priorities, unless you've explicitly configured resource governance (and most OLTP databases don't do this well by default).

I/O. Transactional workloads are tuned around the assumption that most reads hit rows already warm in the buffer pool/cache, recent orders, active sessions, the stuff people actually look at right now. A reporting query that scans a whole table (or a large date range of it) will pull cold pages off disk, and in doing so it evicts the warm pages that transactional queries depend on. This is the quiet killer: the report doesn't just compete for I/O bandwidth in the moment, it degrades cache hit rates for everyone after it too, because it just flushed your working set out of memory.

Locks. This is the one that turns "slow" into "down." Depending on isolation level and engine, a large aggregating query can take shared locks across a wide swath of rows (or, worse, escalate to page/table level locks) for the duration of the scan. If your write path needs a conflicting lock on any of that data, even something as mundane as updating an order status, it blocks until the report is done. Now a slow SELECT has turned into blocked, timing out WRITEs. Modern MVCC engines (Postgres, MySQL/InnoDB) reduce this by letting readers not block writers in the common case, but long running transactions still hold back cleanup (vacuum/purge), extend row version chains, and can still collide with writers under stricter isolation levels or explicit locking reads.

The connection pool. This one is the most mechanical and the easiest to reproduce. Your app almost certainly caps how many concurrent connections it opens to the database, say, 50. A dashboard endpoint that runs three heavy queries per page load, viewed by ten people, can occupy a meaningful fraction of that pool for the multiple seconds each query takes. Every one of those held connections is a connection checkout can't get. Checkout doesn't fail because its query is slow, checkout fails because it can't get a connection at all, and times out waiting in the pool's queue. This is the failure mode most likely to look like a total outage rather than "the site feels sluggish," because it's binary: you either get a connection or you don't.

The common thread: none of these resources know the business importance of a query. The database schedules CPU, I/O, locks, and connections based on what arrives and what's requested, not on whether the requester is a customer buying something or an executive checking a number. Isolation between these workloads has to be built, it does not happen automatically.

Both queries are scheduled on the same finite resources, the database has no concept of "this one matters more."
Common misconception: "The dashboard query is just slow, so at worst the dashboard is slow." In practice the dashboard's slowness is rarely contained to the dashboard, it borrows CPU, evicts cache, holds locks, and occupies pool connections that the transactional path also needs. A slow report degrades everything sharing its database, not just itself.

The workflow (copy this).

You don't need to have shipped an incident to reason about this risk. Use this checklist any time someone (a PM, a founder, your own curiosity) wants to add a reporting or analytics query against your production OLTP database.
Classify the query. Is it a point lookup / narrow range scan touching a small, index covered set of rows (transactional shaped), or does it aggregate, group, sort, or join across a large fraction of a table's history (reporting shaped)? If you're unsure, run EXPLAIN and look at estimated rows scanned versus rows returned, a query that scans 2 million rows to return 12 is reporting shaped no matter what it's called in code.
Estimate the blast radius. How many rows/pages does it touch? Multiply by expected concurrent viewers (a dashboard loaded by 5 executives simultaneously is 5x the load of one).
Ask where it runs today. If the answer is "same primary database as checkout," that's the red flag this whole lesson is about. It doesn't mean it's wrong yet, a query that scans a 500 row table is reporting shaped but harmless. It means you now owe yourself the next steps.
Check for contended resources specifically. Does it hold locks that a hot write path also needs? Does it run inside a long transaction? Does it get invoked synchronously in the request path of a page real users are waiting on?
Decide on isolation before you decide on speed. The instinct is to reach for an index or a cache to make the query fast. Resist that first, first ask whether it should run somewhere else (a replica, a rollup table, a warehouse). Isolation protects checkout even if the report stays slow; speed alone does not protect checkout if it still runs hot against the primary.
If it must run against the primary for now, bound it. Set a statement timeout, run it against a read only transaction/isolation level that won't block writers, schedule it for low traffic windows, and monitor connection pool saturation before and after you ship it.

Step 5 is the one people skip, and it's the one this whole guide's later lessons (replicas, rollups, caching, pipelines) exist to answer properly, this lesson's job is just to make you ask the question.

Produce the artifact.

Take one reporting or analytics query that exists in your codebase right now, a dashboard, an admin "stats" page, a nightly summary email, anything that aggregates data for human consumption rather than serving a single transaction. If you don't have one yet, imagine the first one you'll be asked to build (revenue by day, signups by week, whatever's realistic for your app).

Write up a one page Load Risk Note with these five fields:
Query shape: point lookup, narrow range, or wide aggregation? (Back this with an EXPLAIN if the query exists.)
Rows touched vs. rows returned: the ratio is the tell, a query that touches 10,000x more rows than it returns is a scan, dressed as a SELECT.
Where it runs today: primary DB in the request path? Primary DB on a cron? Somewhere else already?
Shared resource it stresses most: CPU, I/O/cache, locks, or connection pool, pick the one you think would show symptoms first, and say why.
One sentence naming the isolation gap: e.g., "This runs on the same primary and same connection pool as checkout, with no timeout, so a slow report can exhaust the pool checkout depends on."

This note is the seed for everything later in the guide, every subsequent lesson (replicas, denormalization, rollups, caching, pipelines, warehouses) is a candidate fix for the gap you just named. Keep it; you'll extend it, not throw it away.

Pitfalls.
Assuming "it's just a SELECT" means it's safe. Read only doesn't mean cheap, and it doesn't mean lock free. A big read can still block writers depending on isolation level, and it will still compete for CPU, cache, and connections regardless of whether it ever writes a byte.
Testing the query against a small or empty local database. A query that returns in 40ms against 10,000 seed rows can take tens of seconds against 50 million production rows. Load shape problems are invisible until you test at production scale (or reason from EXPLAIN and row count estimates instead of trusting a fast local run).
Putting the heavy query in the same request path as a user facing action. Even if the report itself is harmless in isolation, calling it synchronously inside an endpoint that also touches checkout adjacent tables couples their fates unnecessarily, a slow report now makes an unrelated page slow too.
Forgetting the connection pool is a hard ceiling. CPU and I/O contention degrade performance gracefully (things get slower). A connection pool is closer to a wall, once it's full, new requests don't get slower, they get rejected or time out. Under provisioned pools turn a "sluggish dashboard" into a full outage.
Believing a single bad query is the whole problem, and stopping at "just add an index." An index can make a specific report faster, but it doesn't address the structural issue: an ad hoc reporting workload and a transactional workload sharing one primary database will keep producing new versions of this problem as more reports get added. This lesson is about recognizing the shape of the risk, not patching one instance of it.

Terms used.
OLTP (Online Transaction Processing): the workload style of your primary application database, many small, fast reads and writes, each touching few rows, optimized for correctness and low latency per operation.
OLAP (Online Analytical Processing): the workload style of reporting/analytics, few, large queries that scan and aggregate across many rows to produce summarized answers. (Covered in depth next lesson.)
Aggregating scan: a query that reads a large number of rows to compute a summary (SUM, COUNT, AVG, ) rather than to retrieve individual records.
Point lookup: a query that retrieves one row or a small, index bounded set of rows by a specific key.
Buffer pool / cache: the in memory area a database uses to keep frequently accessed pages available without hitting disk; eviction happens when new pages need room and old ones haven't been used recently.
Lock contention: when one query holds a lock on data that another query needs, forcing the second to wait.
Connection pool: a capped set of reusable database connections that an application maintains, so it doesn't open a new (expensive) connection per request; exhaustion means new requests queue or fail.
Statement timeout: a database or driver setting that forcibly cancels a query after it runs longer than a configured duration, used to bound worst case damage from an unexpectedly heavy query.

Going deeper.
Run (Postgres) or (MySQL) on your heaviest existing report query and read the actual rows scanned number, not just the plan shape, it's usually more alarming than expected.
Look up your database's connection pool metrics (both app side, e.g. a pool library, and DB side, e.g. pg stat activity in Postgres) and check current utilization under normal load, you want headroom, not a pool running near its cap already.
Read up on your specific engine's isolation levels and what a long running read transaction does to write path performance (e.g., Postgres's MVCC and how long transactions delay VACUUM; MySQL/InnoDB's undo log growth under long reads), the mechanism differs by engine, but the shape of the risk doesn't.
Preview forward: the next lesson (OLTP vs OLAP) formalizes why these two workloads want opposite physical layouts, which is the reason isolating them (rather than just tuning them) becomes the answer.

Check yourself.

Q1: A teammate says "the dashboard query is read only, so it can't cause an outage." What's wrong with that reasoning?

Read only doesn't mean resource free. It still competes for CPU, evicts cache used by transactional queries, can hold locks that block writers depending on isolation level and query structure, and, most dangerously, occupies connection pool slots that transactional requests need. A read only query exhausting the connection pool produces a full outage on writes, not just slow reads.

Q2: Why is connection pool exhaustion described as a "wall" rather than a gradual slowdown, unlike CPU or I/O contention?

CPU and I/O contention degrade performance continuously, queries just get slower as contention increases. A connection pool has a hard numeric cap; once every connection is checked out, the next request doesn't get a slow connection, it gets no connection and either queues until timeout or fails outright. That's a binary, all or nothing failure rather than a gradual one.

Q3: You test a new reporting query locally against a 5,000 row seed database and it runs in 20ms. Why might this tell you nothing about production risk?

Load shape problems scale with data volume, and 5,000 rows is far below the scale where a wide aggregating scan becomes expensive. The same query against 50 million production rows can take orders of magnitude longer, because the cost of a scan grows with rows touched, not with query complexity. You need to either test at realistic scale or reason from EXPLAIN's row estimates, not trust a fast local run.

Q4: Name the four shared resources described in this lesson and, for each, one word describing how a heavy reporting query damages it.

CPU, occupies/pins it for the scan's duration. I/O/cache, evicts warm pages that transactional queries relied on. Locks, holds them across a wide row range, blocking conflicting writes. Connection pool, occupies slots for the query's full duration, leaving fewer available for other requests.

Q5: Your Load Risk Note says a query "touches 2 million rows to return 15." What does that ratio tell you, and what should you do before optimizing the query's speed?

That ratio (roughly 130,000:1) marks the query as reporting shaped, an aggregating scan, not a transactional lookup, regardless of how it's labeled in code. Before reaching for speed (indexes, caching), the lesson's workflow says to first ask whether it should run somewhere else entirely (a replica, a rollup, off the primary), isolation protects checkout even before the query itself gets any faster.

TL;DR.
A reporting query (big aggregating scan) and a transactional query (point lookup, short write) are both "just SQL," but they use your database in opposite ways.
They share four physical resources on one primary database: CPU, I/O/cache, locks, and the connection pool, none of which know which query is "more important."
CPU and I/O contention degrade performance gradually; connection pool exhaustion fails abruptly and can produce a full outage on the transactional path.
A reporting query doesn't need to be buggy or unusually slow to cause damage, it just needs to be big, and to run on the same infrastructure checkout depends on.
Classify a query by rows touched vs. rows returned, not by its label, a "SELECT" that scans millions of rows to return a dozen is reporting shaped.
Before optimizing a report's speed, ask whether it should run somewhere else entirely, isolation is the first move, not the last resort.
This lesson's artifact (a Load Risk Note naming the isolation gap) is the seed every later fix in this guide, replicas, rollups, caching, pipelines, warehouses, will address directly.


Part 6. Oltp Vs Olap.

OLTP vs OLAP.
Two workloads that want opposite physical layouts, which is why "just add a report" to your app database eventually stops working.

Tier: 2/10 OLTP vs OLAP Lesson handle:

Intuition.

Think about two people trying to use the same filing cabinet.

Person A opens one drawer, pulls exactly one folder, updates one page, and puts it back. They do this hundreds of times a minute, all day. They never care about any folder but the one they need right now.

Person B doesn't want one folder. They want to pull every folder out of every drawer, lay them all on a table, and count how many pages mention "Q2" across the whole cabinet. They do this once, but it takes an hour and the cabinet is unusable while they're mid count.

Person A is your checkout flow, your login, your "add item to cart." Person B is your CEO's dashboard, or the finance team's month end report. You already know from the previous lesson that they fight over the same physical resources. This lesson is about why their needs are so different that no single filing cabinet design serves both well, and why that's a design fact, not a tuning failure you can just index your way out of.

What's actually happening.

OLTP stands for Online Transaction Processing. OLAP stands for Online Analytical Processing. Both are decades old terms from the database world, and both describe a workload shape, not a specific product. Your Postgres, MySQL, or SQL Server database running your application is doing OLTP work. A tool built for OLAP, a columnar warehouse, a BI engine, DuckDB, ClickHouse, Snowflake, BigQuery, is optimized for a completely different access pattern.

Here's the shape of each workload:

OLTP is many small, concurrent transactions. A user logs in (read one row by primary key). A user adds a product to their cart (insert one row). A user checks out (a short transaction touching a handful of rows across a few tables, wrapped in a commit that must be atomic and durable right now). Each individual operation touches a tiny slice of the data, a handful of rows, but there are thousands of these happening per second, from thousands of different users, often with writes.

OLAP is the opposite in nearly every dimension: few queries, but each one scans a huge slice of the data. "Total revenue by region, by month, for the last two years." "How many users completed the funnel step by step, broken down by acquisition channel." These queries typically read millions of rows, aggregate them down to a handful of numbers, and are read only. Nobody is running an OLAP query 1,000 times a second, a handful of humans stare at a handful of dashboards.

That difference in workload shape drives a difference in the ideal physical layout of the data on disk, and the two ideal layouts point in opposite directions.

Normalization vs. denormalization. OLTP schemas are normalized: users, orders, order items, products are separate tables linked by foreign keys, each row storing a fact exactly once. This is what makes a single row write cheap and safe, when a user's email changes, you update one row in users, not thousands of denormalized copies scattered across the database. Normalization is optimized for the integrity and cost of writes.

OLAP wants the opposite. A report asking "revenue by product category by month" doesn't want to re join orders to order items to products to categories every time, that join, done over millions of rows, is exactly the expensive scan from Lesson 1. OLAP schemas favor wide, denormalized, pre joined tables (you'll see this formalized as the star schema / fact and dimension pattern in the data engineering warehousing guide) because the cost that matters is read cost, and joins at read time are the enemy.

Row oriented vs. column oriented storage. This is the layout difference that matters most and is least intuitive if you haven't hit it before.

A traditional OLTP database stores data row oriented: all the columns of one row are physically adjacent on disk. Fetch order number 4471, and the engine reads one contiguous chunk containing, everything about that one order, together. This is exactly right for OLTP: "give me everything about this one order" is a single, cheap, localized disk read.

But now run an OLAP shaped query: "sum the total column across 10 million orders." In a row oriented layout, the engine still has to read every column of every row to get at the one column it wants, it can't skip user id, status, shipping address without reading past them, because they're interleaved with total on disk. You pay for all the columns you don't need.

A column oriented (columnar) store flips this: all the values of one column are stored contiguously. All 10 million total values sit together on disk, physically separate from status, shipping address, everything else. Now "sum the total column" reads only the total column, nothing else, and because those values are homogeneous (all numbers), they compress extremely well and the CPU can process them in tight, vectorized batches. This is why columnar engines are dramatically better at aggregation shaped scans. The tradeoff: fetching "everything about order number 4471" now means touching many separate column files and stitching a row back together, exactly the operation OLTP does constantly and OLAP almost never does.

Indexing philosophy. OLTP leans on precise indexes (B trees, mostly) tuned to make point lookups and small range scans near instant, "find the row where." OLAP either uses much coarser structures (zone maps, min/max block statistics) or skips fine grained indexing altogether, because the query isn't looking for one row, it's scanning most of them anyway, and a columnar layout with compression already does most of the work an index would do.

Concurrency and locking model. OLTP is built around many concurrent short transactions competing for locks on the same hot rows (two customers can't both buy the last unit of the same product without the database serializing something). OLAP queries are typically long running, read only scans that don't need row level locking at all, the whole concurrency model can assume nobody is mutating the ten million rows mid scan.

Put together, you get two engines that are each excellent at their job specifically because they made the opposite choice from the other at every physical layer: storage layout, schema shape, indexing, and concurrency. There is no setting that unlocks both, a row store forced into big aggregations pays for irrelevant columns and lock overhead it doesn't need; a column store forced into single row point writes pays to touch and re compress dozens of separate column files for one row. This is the structural reason report queries feel slow and heavy on your app database, no matter how well tuned it is: you're running an OLAP shaped query against an engine physically built for OLTP.

Each engine's storage layout is shaped for one access pattern, and pays a real cost when forced into the other.
Common misconception: "OLAP" means "a data warehouse product" or "a big expensive system." It doesn't, OLAP describes a workload shape (few large scans/aggregations), and OLTP describes another (many small point transactions). You can run OLAP shaped queries against a plain Postgres instance, they'll just be slow, because Postgres's row oriented, lock aware, index for points design is optimized against that access pattern. Later lessons in this guide (rollups, replicas, warehouses) are all different strategies for closing that gap without abandoning your OLTP database.

The workflow (copy this).

This lesson is conceptual, there's no rollup or replica to build yet (that starts at Lesson 3). The actionable skill here is diagnosing which workload a given query belongs to, because that classification is the input to every later decision in this guide.
Take the query and ask: how many rows does it touch, and how many does it return?
Touches a handful, returns a handful becomes OLTP shape (point lookup, small range).
Touches thousands to millions, returns a handful (a sum, a count, a group by with a dozen buckets) becomes OLAP shape (aggregation over a wide scan).
Ask: is this a write? Any insert/update/delete that must commit atomically and be immediately visible to the next read is inherently OLTP shaped, there is no "OLAP write" in the relevant sense here (batch loads into a warehouse are a different, append oriented pattern, covered in Lesson 8).
Ask: does the answer need to be exactly current, or is "as of a few minutes/hours ago" fine? OLTP reads generally need current data (you can't show a customer a stale cart). OLAP reads, dashboards, reports, usually tolerate staleness. This tolerance is exactly what later lessons (replicas, rollups, caching) exploit; it's why those strategies are allowed to exist.
Classify the query, then route it. If it's OLTP shaped: leave it on the primary, on your normal indexed schema, no change needed. If it's OLAP shaped: it does not belong running cold against your primary OLTP database at all, that's the setup for the checkout killing dashboard query from Lesson 1. It's a candidate for the tools this guide builds up over the next several lessons (replica, rollup table, materialized view, cache, eventually a warehouse).
Watch for the trap query: OLTP shaped most of the time, OLAP shaped occasionally. "Show this user's order history" is OLTP shaped for a normal customer (a dozen rows) and silently becomes an OLAP shaped scan for your single biggest enterprise account with 400,000 historical orders. Classify by worst case shape, not average case.

Produce the artifact.

Take three real queries from your own application, pull them from a slow query log, an ORM's generated SQL, or just write down three you know exist, and classify them. This forces the abstract OLTP/OLAP distinction into contact with your actual schema, which is where it earns its keep.

For each query, fill in this table:

Then write one sentence per OLAP classified query naming where it currently runs (almost certainly: directly against your primary OLTP database, unindexed for this access pattern) and what that costs you under load, this sentence is the seed of the problem the rest of this guide solves.

If you genuinely have zero OLAP shaped queries anywhere in your app yet, that's a valid outcome, it means you don't need anything past this lesson yet, and you should stop reading this guide until reporting requirements actually show up. Don't build rollups and replicas for a report that doesn't exist.

Pitfalls.
Treating "add an index" as a universal fix. Indexes help OLTP point lookups enormously and help OLAP range scans somewhat, but they cannot turn a row store into a column store. A SUM over 10 million rows still has to touch 10 million row widths of data on a row oriented engine no matter how well indexed the WHERE clause is, because an index only helps you find rows faster, it doesn't change what you pay to read each one once found.
Assuming "columnar" is always better. Columnar layout is worse, not better, for OLTP. If you tried to run your checkout flow, insert one order row, one row at a time, thousands of times a minute, on a purely columnar engine, every single row write would mean touching and re compressing fragments across many separate column files. Columnar wins for OLAP for the exact structural reason it loses for OLTP.
Conflating "OLAP" with "the warehouse we'll buy eventually." You can and will use OLAP style techniques (denormalization, precomputed rollups) inside your existing OLTP database long before you need a dedicated warehouse. This lesson is about the workload distinction; the buy/build a warehouse decision is Lesson 9, several rungs of maturity later.
Classifying by query frequency instead of query shape. A query run once a day can still be OLTP shaped (one admin looking up one user), and a query run constantly can still be OLAP shaped (a live "total online now" counter recomputed every few seconds via a big scan). Shape, rows touched vs. rows returned, scan vs. point lookup, is what matters, not how often it fires.
Forgetting that the same table serves both workloads simultaneously. The orders table isn't "an OLTP table", it's a table that OLTP queries and OLAP queries both hit, which is precisely the resource contention problem from Lesson 1. Recognizing a query's workload shape is step one of deciding whether it's still safe to point that query at that same table at all.

Terms used.
OLTP (Online Transaction Processing): workload shape characterized by many small, concurrent, often writing transactions touching few rows each, typically requiring immediate consistency.
OLAP (Online Analytical Processing): workload shape characterized by fewer, larger, mostly read only queries that scan and aggregate many rows, typically tolerant of some staleness.
Row oriented storage: a physical layout where all columns of a single row are stored contiguously on disk, cheap to read/write one full row, expensive to scan one column across many rows.
Column oriented (columnar) storage: a physical layout where all values of a single column are stored contiguously, cheap to scan/aggregate one column across many rows, expensive to reconstruct one full row.
Normalization: structuring a schema so each fact is stored exactly once, in its own table, linked by foreign keys, minimizes write time duplication and update anomalies, at the cost of read time joins.
Denormalization: the opposite, duplicating or pre joining data into wider tables to make reads cheaper at the cost of write time upkeep and storage. (Full treatment in Lesson 4.)
Point lookup: a query that fetches one row (or a very small, precisely bounded set) by an indexed key, the canonical OLTP read.
Aggregation / scan query: a query that reads a large set of rows to compute a summary (sum, count, average, group by), the canonical OLAP read.
Zone map / block statistics: a coarse index (e.g., min/max value per data block) used by columnar engines to skip whole blocks of irrelevant data during a scan, standing in for the fine grained B tree indexes OLTP engines rely on.

Going deeper.
Look up how your specific OLTP database's storage engine lays out rows on disk (e.g., Postgres heap pages and TOAST, InnoDB's clustered index) to ground "row oriented" in something concrete for your stack.
Read about vectorized query execution, the technique columnar engines use to process a column's values in CPU cache friendly batches, to understand why columnar isn't just "smaller reads" but also faster processing per byte read.
The data engineering warehousing guide's star schema material is the natural next stop for how denormalized, OLAP shaped schemas are formally organized once you're ready to build one on purpose rather than accidentally.
Try running the same aggregation query (e.g., ) against your normal Postgres/MySQL table and, if you have access to one, against a columnar engine like DuckDB loaded with the same data, feeling the difference firsthand does more than reading about it.

Check yourself.
A query fetches a single row by primary key. A second query sums a total column across every row in the same table. Why can adding an index to the table help the first query dramatically while barely helping the second?
Why does row oriented storage make single row writes cheap, and why does that same property make full column aggregation expensive?
Someone says "we should just switch our production database to a columnar engine, it's better for reporting." What breaks if you did that for your checkout flow?
Is "OLAP" a specific product category, or a workload shape? What follows from getting that distinction right?
Your orders table gets an admin query that looks up one specific order by ID 99% of the time, but once a month runs a full table scan to generate a compliance report. Is this an OLTP table, an OLAP table, or something else, and what does that imply about how you should treat that once a month query?

Answers
An index helps the engine locate the specific row(s) it needs without scanning the whole table, huge win for a query that wants one row out of millions. The aggregation query already needs to touch nearly every row (it's summing all of them), so an index that helps you find rows faster doesn't reduce the fundamental cost of reading and processing that many rows' worth of data, that cost is dominated by storage layout (row vs. column), not lookup speed.
Row oriented storage keeps all of one row's columns physically adjacent, so writing (or reading) one full row is a single localized operation, cheap. But that same adjacency means that to read just the total column across many rows, the engine has to read past all the other interleaved columns of every row it visits, paying for data it doesn't need, expensive for column wide aggregation.
Every single row insert/update in checkout (new order, updated inventory count, cart change) would become a write that has to touch and re compress fragments spread across many separate per column storage segments instead of one contiguous row sized write. Columnar engines are typically optimized for large, append oriented or batch writes, not high frequency single row OLTP style writes, you'd likely see write latency and lock/throughput behavior get much worse for exactly the transactional workload checkout depends on.
It's a workload shape (many small transactions vs. few large scans), not a product category. Getting this right means you recognize you can have OLAP shaped problems (slow dashboard queries) on an ordinary OLTP database long before you own any dedicated "OLAP product", and that the fix starts with workload aware techniques (Lessons 3+), not necessarily a product purchase.
It's fundamentally an OLTP table serving one OLAP shaped query. The 99% case point lookups are fine as is. The monthly full scan is the one query that deserves special handling, routed to a replica, precomputed via a rollup, or otherwise isolated (tools from later lessons), precisely because running it cold against the primary risks the same resource contention that threatens checkout, even though it's rare.

TL;DR.
OLTP = many small, concurrent, often writing transactions touching few rows each; needs current data. OLAP = few large, mostly read only queries scanning/aggregating many rows; tolerates staleness.
The two workloads want opposite physical layouts: OLTP wants normalized schemas, row oriented storage, precise point lookup indexes, and lock aware concurrency. OLAP wants denormalized/pre joined schemas, column oriented storage, coarse block skipping, and lock free scanning.
Row oriented storage makes single row reads/writes cheap and full column scans expensive, because a row's columns sit together on disk. Column oriented storage flips that trade exactly.
Indexes speed up finding rows; they don't change the physical cost of reading the columns of however many rows the query needs, which is why indexing alone can't fix an OLAP shaped query on an OLTP engine.
"OLAP" is a workload shape, not a specific product, you can have OLAP shaped pain on a plain OLTP database long before you own a warehouse.
Classify queries by shape (rows touched vs. returned, write vs. read, staleness tolerance), not by frequency, a rare query can still be dangerously OLAP shaped.
Watch for queries that are OLTP shaped on average but OLAP shaped in the worst case (e.g., "one user's order history" for your biggest account).
This classification is the load bearing input for every later lesson in this guide, replicas, denormalization, rollups, caching, and eventually a warehouse are all different answers to "what do we do with the queries we just classified as OLAP shaped."


Part 7. Read Replicas For Reporting.

Read replicas for reporting.
Move the heavy scan off the primary and onto a copy of the data, you buy load isolation, not speed.

Tier: 3/10 Read replicas for reporting Lesson handle:

Intuition.

Lesson 1 established the fight: a reporting query and a transactional query compete for the same CPU, I/O, locks, and connection pool on one database. The cheapest fix anyone reaches for isn't a new architecture, it's a second copy of the database.

Think of it like a library with one photocopier. Every checkout clerk and every researcher doing a deep dive lit review shares that one machine. The obvious move isn't to make the machine faster, it's to buy a second photocopier and send researchers to it. The clerks keep working uninterrupted. The researchers still take just as long to do their deep dive; they're just not blocking the checkout line anymore.

That's a read replica. It's a live, continuously updated copy of your primary database that only serves reads. Point your reporting traffic at it, and the CEO's dashboard query can no longer starve checkout of connections, locks, or I/O bandwidth, because it's not touching the same machine anymore.

What a replica does not do is make the query itself cheaper. If the dashboard query was a slow full table aggregation on the primary, it's an equally slow full table aggregation on the replica. You've relocated the fire, not put it out.

What's actually happening.

A read replica is produced by streaming replication: the primary ships its write ahead log (or an equivalent change stream) to one or more replica servers, which continuously replay those changes to keep their own copy of the data current. This is standard, built in functionality in Postgres (streaming replication / logical replication), MySQL (binlog replication), and every major managed database service (RDS read replicas, Cloud SQL read replicas, Aurora replicas, etc.), you are almost never building this replication mechanism yourself, you are turning it on and configuring where reads go.

The replica is not a snapshot taken once, it's continuously catching up. That continuous catch up is the whole story of this lesson, because it introduces the one cost this pattern can't get out of: replication lag. The replica is always at least slightly behind the primary. Under normal load, that might be tens of milliseconds. Under load, and a big reporting scan competing for I/O on the replica itself is exactly the kind of load that widens this gap, it can grow to seconds, minutes, or, in a bad outage, much worse.

So the trade you're making is explicit:

Two things people get wrong here, both worth naming up front.

First: a read replica is a load isolation tool, not a query performance tool. If your dashboard query takes 45 seconds on the primary because it's scanning and aggregating millions of rows, it will take roughly 45 seconds on the replica too, same query plan, same amount of data, same lack of the right index. You've stopped it from slowing down checkout, but the marketing team is still staring at a spinner for 45 seconds. Fixing that is lessons 4 and 5 (denormalization, rollups), those change the shape or amount of work the query does. A replica changes where the work happens.

Second: replicas don't eliminate contention, they relocate and reshape it. If reporting traffic is heavy enough, it will saturate the replica's own CPU and I/O, and now you have a new problem: the replica falls behind on applying the replication stream, because it's too busy running reporting scans to keep up with incoming writes. Lag balloons. Now your "real time ish" dashboard is stale by minutes, and if anything depends on that replica being reasonably fresh (some reporting job, some cache warm, some alert), it starts breaking too.

Takeaway: writes go to the primary and stream asynchronously to the replica; reporting reads the replica and gets isolation from OLTP load in exchange for staleness equal to the current lag.
Common misconception: "We added a read replica, so our dashboard queries are fast now." No, they're isolated, not fast. A bad query plan doing a sequential scan over 40 million rows is just as bad on a replica as on the primary. Read replicas fix the blast radius of a slow query, not its duration. If the dashboard was slow before, it's still slow, it's just slow somewhere that doesn't take checkout down with it.

There's a second, subtler misconception worth flagging: "the replica is a live mirror, so it's basically real time." Under light load, replication lag is often small enough that this feels true and people start writing code that assumes read after write consistency against the replica, a user updates their profile, immediately re reads it from the replica backed reporting view, and sees stale data. Any workflow that writes then immediately needs to read that exact write should stay on the primary. Replicas are for reporting and analytics reads that can tolerate being a little behind, not for read your own writes flows.

The workflow (copy this).

This is the practical sequence for actually standing this up and using it correctly, not just conceptually understanding it.
Confirm the primary is actually the bottleneck, and confirm the query itself isn't the bottleneck. Check CPU, I/O wait, active connections, and lock waits on the primary during the times reporting queries run. If the query is slow and the primary is under contention from it, a replica helps. If the query is slow but the primary is idle, a replica gives you nothing, the query is the problem, go straight to indexing, denormalization (lesson 4), or rollups (lesson 5).
Provision the replica. In a managed database (RDS, Cloud SQL, Aurora, Supabase, etc.) this is usually a checkbox or a single CLI/console action, "create read replica." Self hosted, it means configuring streaming replication (Postgres: primary conninfo, replication slots; MySQL: binlog replication with a replica user). Either way, size the replica for the reporting workload, not a scaled down copy of the primary, reporting scans can be I/O and memory hungry in ways OLTP traffic isn't.
Route reporting traffic to the replica's connection string, and only reporting traffic. This is usually done at the application layer (a second connection pool / datasource pointed at the replica host) or via a proxy (PgBouncer, ProxySQL, or your cloud provider's reader endpoint) that splits reads by tag or by query origin. Do not route it by "is this a SELECT", plenty of SELECTs (checking inventory before a purchase) need current data and belong on the primary.
Instrument replication lag and alert on it. Every managed database exposes a lag metric (e.g., Postgres: query pg last wal replay lsn vs primary's pg current wal lsn, or simpler, the built in replica lag metric in your cloud console). Put this on a dashboard and set an alert threshold, say, page or notify if lag exceeds a number your reporting consumers have agreed is acceptable.
Decide and document a staleness tolerance with whoever consumes the reports. "This dashboard can be up to 5 minutes behind" is a real, useful SLA. Put a literal timestamp or "as of" label in the UI if the audience cares (finance and exec dashboards often do). This turns a vague anxiety ("is this data even right?") into a stated, defensible contract.
Load test the replica with realistic reporting queries before trusting it in production, especially the worst case query (the one someone will eventually run, an unbounded date range, a with a join fan out). Confirm that even under that load, replication lag stays within your documented tolerance. If it doesn't, you need either a dedicated replica per workload class, query limits, or to jump ahead to rollups/caching sooner than you'd like.

Produce the artifact.

Write a one page Read Replica Runbook for your reporting setup. It should contain:
Topology diagram (a version of the sequence diagram above, annotated with your actual host names/endpoints).
Routing rule: which query types/services connect to the replica vs the primary, stated as a rule someone new to the team could apply without asking you ("any query issued from the reporting service or tagged in the ORM goes to the reader endpoint; everything else goes to the primary").
Lag SLA: the number you've committed to (e.g., "reporting data is guaranteed fresh within 2 minutes under normal load; dashboards display a lag indicator if this is exceeded").
Alert threshold and owner: what lag value pages someone, and who.
Known failure mode: what happens and what the on call should do if the replica falls badly behind (e.g., "if lag exceeds 15 minutes, the reporting service falls back to a cached last good result and displays a staleness banner, see lesson 7").

This artifact matters because "we have a read replica" is not itself a policy, without a documented routing rule and lag SLA, engineers will inconsistently decide per query where to point traffic, and someone will eventually run a report against the primary "just this once."

Pitfalls.
Treating the replica as a performance fix. As covered above, it isolates load, it does not speed up a bad query plan. Don't stand one up and declare victory if the dashboard is still slow; it's just slow somewhere safer now.
Read your own writes bugs. Code paths that write then immediately read the same data should stay on the primary. This bites hardest in places you don't expect, a background job that writes a status row then reads it back to confirm, hitting the replica and seeing the pre write state.
Letting reporting saturate the replica and starve replication itself. A replica applying incoming writes is itself doing work; if reporting queries max out its CPU/I/O, lag grows precisely when you need the replica most (heavy reporting periods, like month end). Watch lag during heavy reporting windows, not just at rest.
No lag monitoring at all. Teams often wire up the replica, route traffic, and never instrument lag, so the first time anyone learns lag has grown to 40 minutes is when a customer or exec complains the numbers look wrong.
One replica serving every non primary need. If the same replica serves reporting, ad hoc analyst queries, a search index rebuild, and a nightly batch job, they all contend with each other on the replica the same way OLTP and reporting used to contend on the primary, you've just moved the fight one hop over. Heavy, unpredictable workloads may warrant their own dedicated replica.
Assuming replicas scale write throughput. They don't, every replica still has to apply every write. Adding replicas adds read capacity and isolation, never write capacity. If your bottleneck is write volume, this lesson's pattern doesn't touch it.
Skipping the staleness conversation with stakeholders. If finance thinks the revenue dashboard is real time and it's actually running against a replica that occasionally lags 10 minutes during batch imports, that gap surfaces as a trust problem ("the numbers don't match!") rather than an engineering problem, and it's much more expensive to fix trust after the fact than to have stated the SLA up front.

Terms used.
Read replica, a database instance that continuously receives and applies a copy of the primary's write stream, and serves read only queries.
Streaming replication, the mechanism by which a primary ships its write ahead log (Postgres) or binary log (MySQL) to replicas in near real time, replica side, applied continuously.
Replication lag, the time delta between a write committing on the primary and that same write becoming visible on a replica.
Load isolation, separating workloads onto different hardware/instances so contention in one does not degrade the other, even though each workload's own cost is unchanged.
Read your own writes consistency, the guarantee that a client reading immediately after its own write sees that write; broken by default when reads are routed to a lagging replica.
Reader endpoint, the connection string/DNS name a cloud provider exposes that routes to one or more read replicas (sometimes load balanced across several), as distinct from the primary/writer endpoint.
Write ahead log (WAL) / binlog, the durable, ordered log of changes a database writes before applying them, which replication streams to replicas.

Going deeper.
Read your database's own replication documentation for the exact lag metrics and configuration knobs available (Postgres streaming replication docs, MySQL replication docs, or your managed provider's read replica page), the mechanism above is the general shape, but exact settings and defaults differ by engine and provider, and change over versions.
Look into logical replication as a variant: instead of replicating the whole physical database, it replicates a subset of tables/changes, which is sometimes used to build a purpose shaped reporting copy rather than a full mirror.
When you outgrow "one replica, one lag number," look at read replica fleets with query routing by workload class (analytics replica vs. hot standby for failover replica vs. search indexing replica), different consumers, different tolerance for lag and load, different instances.
This lesson's replica still runs the same slow query on the same row oriented, normalized schema. Lessons 4 (denormalization) and 5 (rollups/materialized views) are the next moves that actually shrink the work the query does, apply them on top of a replica, not instead of one, once isolation alone stops being enough.
For the eventual graduation point where replicas plus rollups run out of road entirely, see the data engineering warehousing guide and lesson 9 of this ladder ("When to adopt a warehouse").

Check yourself.
A teammate says "let's add a read replica, that'll make the dashboard load faster." What's wrong with that framing, and what will actually change?

It conflates load isolation with query speed. Adding a replica will not make the dashboard's own query run faster, the same scan, same query plan, same amount of data will take roughly the same amount of time on the replica as it did on the primary. What changes is that the scan no longer competes with checkout traffic for the primary's CPU, I/O, locks, and connection pool. If the dashboard needs to actually load faster, that requires shrinking the work the query does (indexing, denormalization, rollups), not moving where it runs.
Under what condition does adding a read replica make replication lag worse, and why?

When the reporting workload routed to the replica is heavy enough to saturate the replica's own CPU/I/O. The replica has to spend cycles applying the incoming replication stream and serving reporting scans; if reporting queries dominate, the replica falls behind on applying writes, and lag grows, often worst exactly when reporting load is highest (e.g., month end), which is the worst time for it to happen.
Why is it wrong to route every SELECT query to the replica by default?

Some reads need current data, e.g., checking inventory immediately before completing a purchase, or any read your own writes flow where code writes then immediately reads the same row. Routing those to a lagging replica can return stale data and cause correctness bugs. Routing decisions should be based on whether the read can tolerate staleness, not on whether it's syntactically a SELECT.
What's the minimum operational addition a team must make when it stands up a reporting replica, beyond provisioning the instance and pointing traffic at it?

Lag monitoring and an agreed staleness tolerance (SLA) with the people consuming the reports. Without measuring lag, nobody knows when the replica has silently fallen far behind; without a stated tolerance, "the numbers look wrong" becomes a trust incident instead of an expected, documented behavior.
A dashboard runs against a replica and is still taking 45 seconds to load, same as it did against the primary before. Isolation is confirmed working, checkout is no longer affected. What's the next lesson in this ladder to reach for, and why not just add more replicas?

Denormalization (lesson 4) or rollup tables/materialized views (lesson 5), because the 45 seconds is a property of the query's shape and the amount of raw data it scans, not of which machine it runs on. Adding more replicas would only add more read capacity/isolation for concurrent reporting traffic; it does nothing to reduce how long any single scan takes.

TL;DR.
A read replica is a continuously updated, read only copy of the primary database, kept current via streaming replication (WAL/binlog).
It buys load isolation: reporting scans no longer contend with OLTP for CPU, I/O, locks, and connections on the primary.
It does not buy query speed, the same query takes roughly the same time on the replica as on the primary.
The cost is replication lag: the replica is always somewhat behind, and heavy reporting load on the replica can widen that lag further.
Route only staleness tolerant reads to the replica; keep read your own writes flows and anything needing current data on the primary.
Instrument lag, alert on it, and put a documented staleness SLA in front of stakeholders, "we have a replica" is not itself a policy.
Replicas add read capacity, never write capacity.
Use a replica as the foundation you layer denormalization, rollups, and caching on top of (lessons 4 7), not as a substitute for them.


Part 8. Denormalization For Reads.

Denormalization for reads.
Pre join your normalized tables into a wide table shaped like the report, so reading it is one scan instead of five joins.

Tier: 4/10 Denormalization for reads Lesson handle:

Intuition.

Normalization is a promise you made to your OLTP schema: every fact lives in exactly one place, so when it changes you update one row and every reader sees the truth. That promise is why orders, customers, products, and order items are separate tables instead of one giant sheet. It's the right promise for a system that's constantly writing.

But a report doesn't want the promise. A report wants the answer, "revenue by product category by day", and normalization forces it to reassemble that answer from scratch every time, by joining four or five tables and re deriving things it could have just been told. Every join is the database re proving a fact it already proved for the last person who ran this report five minutes ago.

Denormalization for reads is the trade: you give up the single source of truth guarantee for a copy of the data, and in exchange that copy is already shaped like the question people keep asking. You pay with storage (the same fact now lives in two places) and with write time work (someone has to keep the copy in sync). You get back a read that's a single scan instead of a five way join across normalized tables.

This is not the same move as rollup tables (lesson 5), which you'll hit next. Denormalization flattens, it turns related rows into one row per unit without discarding grain or summing anything away. A rollup aggregates, it turns many rows into fewer, coarser rows. You can and usually do use both together, in that order.

What's actually happening.

Picture a normalized OLTP schema for an e commerce app:

This is textbook third normal form. It's exactly what you want for OLTP: an order's total is derived from order items, never duplicated, so if a unit price is wrong you fix it in one place. A customer's region is a foreign key, not a copied string, so renaming a region touches one row.

Now someone wants "revenue by category by region, last 30 days." To answer that from this schema you join order items to orders to products to categories to customers to regions, filter, and group. Every one of those joins costs the query planner work: matching keys, probing indexes or hashing, materializing intermediate row sets. If order items has tens of millions of rows, a full join fan out across all these tables, even filtered to 30 days, can mean scanning and joining a lot of data, competing for the same buffer pool and I/O as your checkout writes (this is exactly the fight described in lesson 1).

A denormalized read model collapses this ahead of time into one row per order line, with every fact you'll ever filter or group by already sitting on that row:

Now the report is:

One table, no joins. category name and region name are sitting right there as plain columns instead of requiring a lookup through categories and regions. This is the entire trick: do the join once, at write time, instead of every time at read time.

Where does order line facts live? Three common shapes, roughly in order of how much they cost to keep fresh:
A denormalized table maintained by your application or an ETL job. Every time an order or order item changes, a process writes (or upserts) the corresponding wide rows. Simple to reason about, but now your write path, or a job trailing it, owns keeping two representations in sync.
A materialized view with a denormalizing definition. The database itself owns the join logic; you refresh it on a schedule or trigger. Covered more fully in lesson 5, but the shape of the view here is denormalizing (same grain, wide), not aggregating.
A change data capture (CDC) pipeline that watches the OLTP tables' write ahead log and streams changes into a separately hosted wide table (often on a replica or a dedicated reporting store). This decouples the denormalization work from your primary's write path entirely, the tradeoff is now CDC lag instead of query time join cost.

Whichever mechanism you pick, the row count doesn't change, denormalization is still one row per order line, same grain as order items. What changed is that every column you'd have needed a join to fetch is now sitting on the row. You've traded storage (categories and regions are now copied onto millions of rows instead of referenced once each) and write time upkeep (something has to notice products.category id changed and propagate it) for a read that no longer has to ask five tables a question.

Takeaway: the join happens once when the wide row is built, not once per report query.

The workflow (copy this).
Pick the report's grain, not the report's aggregation. Ask "what's the finest grained fact this report (and its likely siblings) will ever need?", usually one row per transactional event (order line, page view, support ticket). Denormalize to that grain; let rollups (lesson 5) handle the aggregation on top.
List every column a report will filter, group, or sort by, and trace each back to the table it actually lives in. These are your join targets. Anything the report only displays (never filters/groups/sorts on) is a weaker candidate, consider leaving lower cardinality display only lookups as a join if freshness matters more than read speed there.
Decide the propagation mechanism based on how fresh the wide table needs to be and how much you're willing to touch the OLTP write path: synchronous app level write (freshest, most invasive), async job on a queue/trigger (slight lag, decoupled), CDC stream to a separate store (most decoupled, most lag, least invasive).
Define the upsert key. For a fact table denormalizing order items, that's order item id, when a dimension (like products.name) changes, you don't reprocess every order line by hand; you write the propagation logic once, keyed on which fact rows reference the changed dimension row.
Write the backfill. A one time job that builds the wide table from the current state of all source tables. This is also your recovery path if the incremental sync ever drifts.
Write the incremental sync, keyed off whatever change signal your source of truth exposes, an updated at timestamp to poll, a trigger, an outbox row, or a CDC stream.
Verify correctness before you trust it: run the same report against the join and against the wide table over an identical time window and diff the results. Don't just eyeball row counts, reconcile actual aggregate values.
Decide who owns staleness. Write down, somewhere a future you will read, how far behind the wide table is allowed to drift from source before it's considered broken, and what alerts on it.

Produce the artifact.

Take one report your app (or a hypothetical one) actually needs, and produce:
The normalized source schema (3 5 tables) it currently, or would, join across.
The wide/denormalized table definition at the correct grain, listing every column and which source table/column it was pulled from.
The propagation trigger table, for each source table, what change (INSERT/UPDATE/DELETE) requires updating the wide table, and how the wide table finds the affected rows (by what key).

Example, using the schema above, for "revenue by category by region":

Notice the pattern: propagating a change to a highly referenced dimension (categories) is the expensive case, a category rename might touch millions of wide rows. This is the real cost of denormalization, and it's why step 8 above (own your staleness policy) matters: you may choose to let category name changes propagate lazily overnight rather than synchronously, because category renames are rare and revenue by day is not usually audited to the minute.

Pitfalls.
Common misconception: "Denormalization means duplicating data, so it's basically the same as caching."

It isn't. A cache is disposable, if it's wrong or missing, you recompute it from the source of truth and the world is fine. A denormalized read table is closer to a second copy of the truth that you've promised to keep in sync; if the sync breaks silently, the table doesn't error out, it just quietly lies, and every report built on it lies too. Caching is covered in lesson 7; treat this distinction as load bearing, a stale cache is a performance problem, a stale denormalized table is a correctness problem.
Forgetting fan out on dimension updates. The most common bug: you build the sync path for "new order line arrives" and forget that "someone renamed a product category" also has to reach the wide table, and reach every row referencing that category, not just new ones. Test dimension updates, not just new fact inserts.
Denormalizing before you know the report shape. If you flatten speculatively, "let's just put everything on one row", you end up rebuilding the wide table every time a new report needs one more column, and you've paid all the storage/upkeep cost without knowing it earns its keep. Denormalize a specific, known access pattern.
No backfill/reconciliation job. Incremental sync logic will eventually drift, a deploy bug drops an update, a race condition loses a write. Without a periodic (or on demand) full reconciliation against source, drift compounds silently for months.
Treating the wide table as writable. It's a read model. If application code starts writing directly to order line facts instead of to order items, you now have two sources of truth with no defined reconciliation direction. Keep writes one way: normalized tables in, denormalized table out.
Ignoring delete propagation. Teams reliably build INSERT and UPDATE propagation and forget DELETE. If an order item can be removed, the wide table needs to know how to remove (or tombstone) its row too.
Confusing this with a rollup. If you find yourself putting into the wide table's grain defining columns, you've quietly started building lesson 5's rollup, and you should ask whether you actually want two layers (denormalized fact table feeding a rollup) rather than one table doing both jobs badly.

Terms used.
Grain, what one row of a table represents (e.g., "one order line," "one page view"). Denormalization must preserve the source grain; only aggregation changes it.
Wide table, a table with many columns pulled from multiple source tables, one row per unit of the original grain.
Dimension, descriptive, mostly static data used to filter or group facts (category, region, customer). Borrowed loosely from warehouse modeling (see data engineering warehousing) without requiring a warehouse.
Fact, a measurable event row (an order line, a click) that dimensions describe.
Propagation, the mechanism that pushes a source table change into the denormalized copy.
CDC (change data capture), reading a database's write ahead log or equivalent to stream row changes elsewhere, without adding load to the primary's query path.
Fan out, one source row change requiring updates to many denormalized rows (a category rename touching every order line in that category).
Read model, a data shape maintained specifically to serve reads, distinct from the write optimized (normalized) schema that owns correctness.

Going deeper.
Search "CQRS (Command Query Responsibility Segregation)", the broader architectural pattern of maintaining separate write and read models, of which this lesson's technique is one instance.
Search "star schema fact and dimension tables", the warehouse modeling vocabulary (facts, dimensions, grain) this lesson borrows informally; useful once you outgrow a single wide table and reach for a real warehouse (lesson 9).
Search "change data capture Debezium" (or your database's native CDC/logical replication feature), the standard mechanism for propagating source changes without touching application write paths.
Look up your database's own UPSERT/MERGE/ syntax, the propagation logic in the workflow above is usually implemented as upserts keyed on the fact's natural key.

Check yourself.

Answers
Denormalization preserves grain; a rollup changes it. Why does that distinction matter for how you'd debug each one going stale?
A denormalized table stale on a dimension column (e.g., wrong category name) is wrong on specific rows you can identify and re derive from source with a targeted backfill. A stale rollup is wrong on an aggregate you can't un sum without recomputing the whole bucket, you can't patch one row's contribution to a SUM without recomputing the SUM. Denormalization bugs are locally fixable; rollup bugs usually require a full re aggregation of the affected bucket.
Why is renaming a category more expensive to propagate than adding a new order?
A new order touches one new wide row (or a handful, for its line items). A category rename can be referenced by every order line ever sold in that category, potentially millions of wide rows needing an update, versus one insert.
Why shouldn't application code write directly to a denormalized read table?
Because it breaks the one way sync contract, if writes can land in either the normalized source or the denormalized copy, there's no defined way to reconcile a conflict, and the "read model" stops being disposable/rebuildable from source, which was the whole point of separating it from the source of truth.
A report needs total revenue AND the individual line items behind it. Do you build one wide table or two?
Usually one denormalized fact table at the line item grain (this lesson), with the aggregate view built as a rollup or materialized view (lesson 5) on top of that fact table, rather than baking the aggregation into the same table, which would lose the individual line items.
What's the cheapest signal that your denormalized table's sync logic has a bug, before it shows up as a wrong number on a dashboard?
A scheduled reconciliation job that diffs the wide table's aggregate output against the same aggregate computed live via the normalized join, over a fixed recent window, a mismatch flags drift before a human notices the dashboard is wrong.

TL;DR.
Normalization is a write time promise (one source of truth); denormalization trades that promise for read speed by pre joining data into a wide table shaped like the report.
Denormalization preserves the source grain (one row per order line stays one row per order line), it flattens, it doesn't aggregate. That's the difference from rollups (lesson 5).
Mechanisms to keep the wide table in sync: app level synchronous writes, async jobs, or CDC streaming off the source's change log, in increasing order of decoupling and lag.
The real cost isn't storage, it's write time propagation, especially fan out, where one dimension change (a category rename) requires updating every fact row that references it.
Never let application code write directly to the denormalized table, keep the sync strictly one way from normalized source to wide read model.
Always pair incremental sync with a backfill/reconciliation job; incremental sync logic drifts silently over time without one.
Denormalize a known, specific access pattern, don't flatten speculatively before you know what a report needs.


Part 9. Rollup Tables Materialized Views.

Rollup tables and materialized views.
Precompute the answer once, so the dashboard just reads it.

Tier: 5/10 Rollup tables and materialized views Lesson handle:

Intuition.

You already moved the reporting query off the primary and onto a replica (Lesson 3). Checkout is safe again. But the CEO's dashboard is still slow, and it's still scanning millions of rows every time someone loads the page, it's just scanning them somewhere else now. Replicas buy you load isolation, not query speed. The query itself, over a 40 million row table, costs what it costs, wherever you run it.

The next move is to stop asking that question at read time at all. If the CEO looks at "revenue by day" every morning, you don't need to recompute it from scratch every morning, you need to have already computed it the moment each day's orders finished happening, and just hand back the small number that's sitting there waiting.

That's the whole idea. A rollup table (or materialized view, which is the database native way of expressing the same thing) is a small, pre aggregated table that stores the answer, not the raw rows. The dashboard query goes from "scan 40 million rows and aggregate" to "read maybe 365 rows, one per day." Same information, radically different cost, because the expensive work, the scan and the aggregation, happened once, ahead of time, instead of once per page load.

What's actually happening.

Think about the shape of a typical dashboard query:

Every time this runs, the database has to touch every row in the date range, extract the day, and accumulate sums and counts per group. If the dashboard has 20 viewers a day, that's 20 full scans of the same range producing the exact same result each time (modulo the rows that arrived since the last run). You're paying full computation cost for a result that barely changes between requests.

The fix is to separate two things that got fused together: the grain of the raw data (one row per order, arbitrary timestamp) and the grain the dashboard actually consumes (one row per day). A rollup table stores data at the consumption grain:

Now the dashboard query is:

That's a primary key range scan over a few hundred rows. It costs almost nothing, and it costs the same nothing whether one person or one thousand people load the dashboard.

Grain is the whole design decision. "Grain" means the level of detail one row in the rollup represents, one row per (day), or per (day, product category), or per (hour, region, plan tier). Pick the grain the dashboard actually needs, not finer "just in case." Every dimension you add to the grain (adding region to a day rollup) multiplies row count by the cardinality of that dimension and multiplies write side maintenance cost. Every dimension you don't need but include anyway is pure waste, storage, refresh time, cache invalidation surface, all for numbers nobody reads. The failure mode in both directions is real: too coarse and you can't answer the next question that comes in ("break it down by region") without rebuilding; too fine and you've basically just copied the raw table with extra steps and none of the speed win.

There are two ways to build this, and picking between them is a real decision, not a style preference:

Rollup table (application maintained). A plain table you write to yourself, either by having your application code upsert into it whenever an order is written, or by running a scheduled job that recomputes it. You own the schema, the refresh logic, and the correctness. This works with any database, including ones with no materialized view support, and it's the only option once you want cross database rollups (e.g., aggregating events from a separate analytics store into a table that lives next to your OLTP data).

Materialized view (database native). Most relational databases (Postgres, and equivalents in others) let you declare a view whose result is persisted rather than recomputed on every query:

The database stores this like a table. Reading it is just as fast as reading daily revenue rollup above. But getting fresh data into it means telling the database to recompute:

By default this refresh is a full recompute, it reruns the entire SELECT and replaces the whole result set. That's simple and always correct, but it means refresh cost scales with the total size of the source data, not with what changed since last refresh. Refreshing a materialized view over 40 million orders every 10 minutes will eventually cost more than the dashboard query it's replacing. Some databases support a "concurrently" or incremental refresh mode that avoids locking readers out during refresh, but even that is still typically a full recompute under the hood, not an incremental one, true incremental refresh (only folding in new rows) is a separate technique covered in Lesson 6, and it's usually easier to hand roll in an application maintained rollup table than to get from database native materialized views.

So the tradeoff is: materialized views are less code (the database handles storage and the refresh mechanics), but you get less control over how the refresh happens and often pay for a full recompute. Rollup tables are more code (you write the upsert or batch job) but let you do incremental, cheap updates from day one. Many teams start with a materialized view because it's fast to stand up, and graduate to a hand maintained rollup table once refresh cost becomes the bottleneck.

Either way, the mental model is the same: you have picked a grain, computed the aggregate once at write time or on a schedule, and turned every subsequent read into a cheap lookup instead of a live computation.

Caption: the scan happens exactly once either way, the only question is whether it happens on every page load or once ahead of time.
Common misconception: "A materialized view is always fresh because it's a view." It is not. A materialized view is a snapshot frozen at the last REFRESH. Unlike a regular (non materialized) view, which re executes its query live on every read and is always current, a materialized view can silently go stale, the CEO can be looking at yesterday's numbers and have no way to tell from the query itself. Freshness is something you have to design and monitor (an updated at column, a refresh schedule, an alert if refresh hasn't run), not something the view gives you for free.

The workflow (copy this).
Identify the actual question, not the actual table. Look at the dashboard/report and write down the literal aggregate query it needs, the SELECT with its GROUP BY. That GROUP BY is your grain.
Check whether one rollup can serve multiple related questions. If the dashboard needs "revenue by day" and "revenue by day by product category," build one rollup at the finer grain  and have the coarser view sum over it, don't build two independent rollups that can drift apart. Don't go finer than any real consumer needs, though; unused dimensions are cost with no payoff.
Decide table vs. materialized view. Need incremental refresh soon, cross source data, or a database without materialized view support becomes rollup table. Need something today, refresh volume is small, and full recompute is affordable becomes materialized view.
Define the refresh mechanism up front, not after it's slow. Cron/scheduled job calling, or an application level job that upserts new rows into the rollup table. Decide the cadence based on how fresh the dashboard actually needs to be (hourly finance dashboard vs. real time ops dashboard are different problems).
Add a freshness signal. An updated at/refreshed at column or a small metadata table so the UI can show "as of 9:03am" and you can alert if a refresh job silently stops running.
Index the rollup for its actual read pattern. Even a small table benefits from the right primary key/index, usually the grain columns themselves (day, or ).
Verify against the source once. Run the raw aggregating query and the rollup read side by side for a known range and confirm they match, before you trust the rollup in production.
Point the dashboard at the rollup, not the raw table. This is the step that actually delivers the win, a rollup nobody reads from saves nothing.

Produce the artifact.

Take one real dashboard panel from your own system (or the CEO dashboard example) and produce three things:
The grain decision, written down in one sentence. Example: "This rollup is grain (day, plan tier) because the dashboard shows revenue by day with a plan tier filter, and no consumer currently needs region or product level breakdown."
The DDL for the rollup table or materialized view, including the freshness column.
The refresh statement or upsert logic you'll actually run, even a rough pseudocode on a schedule, or an upsert, is enough at this stage; Lesson 6 will make it incremental.

This artifact is the thing you'd hand to a teammate to implement, it should be complete enough that they don't have to make the grain decision themselves.

Pitfalls.
Picking the grain too fine "to be safe." A rollup at is not a rollup, it's the raw table with a different name. If you can't state which dimensions you dropped from the source, you haven't rolled anything up.
Picking the grain too coarse, then re deriving detail with hacks. If the CEO later asks "break that down by region" and your rollup has no region column, you either rebuild the rollup (fine, if planned) or someone bolts a join back to the raw table onto the "fast" dashboard query (not fine, you've silently reintroduced the original scan).
Forgetting that materialized view refresh can lock readers out. A naive blocks concurrent reads on some databases; the "concurrently" variant needs a unique index on the view and comes with its own restrictions. Test refresh under load before it surprises you during the CEO's morning check in.
No staleness signal. Without an updated at, a broken refresh job looks identical to a healthy one, the numbers just quietly stop updating and nobody notices until someone asks why revenue "didn't grow" for two weeks.
Treating "materialized view" as a performance silver bullet regardless of refresh cost. If the underlying query is itself a heavy scan and you refresh it every minute against a large source table, you haven't removed the expensive scan, you've just decoupled it from the read path and moved it to a fixed schedule where it can still contend with OLTP traffic if it runs against the primary. Point the refresh job at the read replica when possible.
Rollups that drift from the source with no reconciliation. Especially for hand maintained rollup tables fed by application code, if the upsert logic has a bug, or an event is dropped, the rollup silently diverges from what a raw query would show. Periodic reconciliation (a query comparing rollup totals to a spot check raw aggregate) catches this before the CEO does.
One giant rollup trying to serve every dashboard. Resist cramming every dimension anyone might ever want into a single rollup "to avoid building more than one." That collapses back into the too fine problem and turns your rollup maintenance into its own expensive job. A few narrow, purpose built rollups usually beat one wide one.

Terms used.
Grain, the level of detail one row in a rollup represents (e.g., one row per day, or per day+category). The single most important design decision in a rollup.
Rollup table, a plain, application or job maintained table that stores precomputed aggregates at a chosen grain.
Materialized view, a database native object that looks like a view but persists (materializes) its result set on disk, refreshed on demand or on a schedule rather than recomputed on every read.
Refresh, the act of recomputing a materialized view's or rollup table's contents so it reflects current source data. Can be full (recompute everything) or incremental (fold in only new/changed rows, Lesson 6).
Staleness / freshness, how far behind current reality a precomputed result is allowed to be before it's misleading; needs an explicit signal (timestamp) since it isn't visible from the query itself.
Upsert, an insert that updates the row on conflict (e.g., ), the common mechanism for application maintained rollup refresh.

Going deeper.
Read your database's documentation on materialized views specifically for refresh semantics and locking behavior (e.g., whether concurrent refresh is supported and what index it requires), this varies enough between databases that it's worth confirming rather than assuming.
Lesson 6 (Incremental aggregation) is the direct sequel to this lesson: once a full recompute rollup starts costing too much to refresh, that's the lesson on folding in only new rows instead of rebuilding the whole thing.
Lesson 7 (Caching report results) is a different lever that composes with this one, a rollup makes each read cheap; a cache in front of the rollup means even the cheap read only happens once per cache window instead of once per viewer.
The dbt project's documentation on materializations (table vs. view vs. incremental) is a good real world reference for how a mature analytics engineering tool treats exactly this table vs recompute vs incremental spectrum, once you're past hand rolled SQL.

Check yourself.
A teammate says "I materialized the dashboard query into a view, so now it's always accurate and fast." What's wrong with that claim?
You're deciding between a rollup table and a materialized view for a new dashboard panel. Name one factor that would push you toward each choice.
Why does adding an extra dimension (say, region) to a rollup's grain cost more than it might look like at first glance?
A materialized view refresh takes 45 minutes and is scheduled to run every 30 minutes against the primary database. What's actually going wrong here, and what's one fix?
What's the difference between what Lesson 3 (read replicas) buys you and what this lesson buys you? Why did you need Lesson 3 first?

Answers
It's fast, but "always accurate" is false, a materialized view is a snapshot as of its last REFRESH, not a live query. Without a freshness signal (updated at) or a refresh schedule, it can be arbitrarily stale and nothing about the query itself reveals that.
Toward a materialized view: fast to stand up, full recompute is affordable, database supports it natively. Toward a rollup table: need incremental (not full) refresh, need to aggregate data from multiple sources, or the database has no materialized view support.
Adding a dimension multiplies row count by that dimension's cardinality (e.g., day no region instead of just day), which multiplies both storage and, more importantly, the cost of every refresh/upsert that maintains it, since now every write potentially touches many more rollup rows.
The refresh is a full recompute that takes longer than the interval between refreshes, so refreshes will start overlapping/queuing, and, if it runs against the primary, it's competing with OLTP traffic for resources, recreating the original problem this lesson exists to prevent. Fixes: point the refresh at a read replica, widen the refresh interval, or move to incremental refresh (Lesson 6) so each refresh only processes new rows instead of the whole table.
Read replicas isolate load, the expensive scan runs on separate hardware so it can't starve checkout, but the query is still just as slow to run. Rollups/materialized views isolate cost, they make the query itself cheap by precomputing the answer. You needed replicas first because pointing a rollup's refresh job at something still means running a heavy scan somewhere, and you want that scan to run off the primary, not on it.

TL;DR.
A rollup table or materialized view precomputes a dashboard's answer at a chosen grain, turning an expensive scan and aggregate into a cheap lookup.
Grain is the core design decision: match it to what the dashboard actually consumes, not finer (wasted cost) and not coarser (can't answer follow up questions) than needed.
Materialized views: database native, less code, but refresh is typically a full recompute and can lock readers depending on the database.
Rollup tables: more code (you own the upsert/refresh logic), but support cheap incremental refresh and cross source aggregation.
Refresh must be designed explicitly, decide the mechanism and cadence up front, and run it off a replica, not the primary, when the source scan is heavy.
Always add a freshness signal (updated at), staleness is invisible otherwise, and a broken refresh job looks identical to a healthy one until someone notices stale numbers.
Read replicas (Lesson 3) isolate load; rollups/materialized views isolate cost, they solve different halves of the same problem and typically get layered together.
Full recompute refresh doesn't scale forever, when it does, Lesson 6's incremental aggregation is the fix, not a shorter cron interval.


Part 10. Incremental Aggregation.

Incremental aggregation.
Refresh rollups by folding in only the rows that arrived since the last run, merging them idempotently, and know which measures tolerate that and which don't.

Tier: 6/10 Incremental aggregation Lesson handle:

Intuition.

Lesson 5 gave you rollup tables and materialized views: precompute the dashboard's answer so the read is cheap. But precomputed answers go stale the moment new orders land, and "just recompute the whole thing" is exactly the expensive scan you built the rollup to avoid, it just moves the cost from query time to refresh time, on a timer, forever.

Incremental aggregation is the fix: instead of recomputing daily revenue for all of history every five minutes, you compute it for the rows that changed since the last refresh, and merge those results into what's already there. The full recompute becomes a rare fallback, not the steady state operation.

This sounds like a small optimization. It's actually where rollups stop being a toy and start being infrastructure, because two hard problems show up the moment you go incremental:
Not every aggregate can be merged. SUM and COUNT combine cleanly across batches. and percentiles do not, merging two partial "distinct counts" without extra machinery gives you a wrong number, silently.
Data doesn't arrive in order, and it doesn't arrive once. A watermark tells you "I've processed everything up to here", until a refund posts three days late, or someone corrects a $50,000 typo on last month's invoice, and "everything up to here" was wrong.

Get this lesson right and your rollups stay cheap and correct as they scale. Get it wrong and you get a dashboard that's fast, wrong, and, worse, wrong in a way nobody notices until finance asks why the numbers don't reconcile.

What's actually happening.

The high watermark refresh loop.

A watermark is just a saved position: "the last row (or timestamp, or ID) I have already folded into the rollup." Each refresh cycle:
Read the current watermark (e.g., ).
Query the source for rows with (not created at, you need rows that changed, including edits to old rows, which is the seed of the late data problem below).
Aggregate that delta batch by the rollup's grain (day, customer, product, whatever the rollup key is).
Merge the delta into the existing rollup row for that key, rather than overwriting it.
Advance the watermark to the max timestamp seen in this batch.

Step 4 is where "merge" has to mean something specific: for an additive measure like revenue, merging a new day's partial sum into an existing rollup row is. That's an or, in a columnar/OLAP engine, a partition level upsert. Either way, the operation must be idempotent, if the refresh job crashes after writing but before advancing the watermark, and it re runs the same batch, the result must be identical to running it once. is not idempotent if you re add the same delta twice. The idempotent version keys the merge by watermark position (or uses MERGE/UPSERT with a natural key and a "replace this partition's value" semantic, not "add to this partition's value"), more on the two strategies below.

Two ways to make the merge idempotent.

Replace partition (recompute the bucket, not the delta): if your rollup grain is, and the delta batch touches July 14th, don't add to July 14th's existing total, recompute July 14th's total from all source rows for July 14th and overwrite the rollup row. This is naturally idempotent (re running gives the same answer) and handles late/corrected data for free, at the cost of touching more source rows than the strict delta (you rescan the whole bucket, not just the new rows).

Additive delta (add only the new rows' contribution): compute over just the new rows since the watermark, and add it to the existing rollup value. Cheaper per refresh (you scan only new rows), but only safe if you can guarantee each source row is counted exactly once across all time, which means you need exactly once watermark advancement (transactionally tied to the merge write) or a dedup key.

Most production systems use replace partition at a coarse grain (e.g., "always recompute today's bucket in full, but never touch yesterday's"), cheap because "today" is small, safe because a full bucket recompute can't double count.

Additive measures merge cheaply; non additive ones need either a full bucket recompute or a sketch built for merging.

Additive vs. non additive measures.

This is the conceptual core of the lesson, so be precise about it.

Additive (mergeable): SUM, COUNT, MIN, MAX. If you split your data into two batches, aggregate each independently, then combine the two partial results with (or MIN/MAX of the two), you get the exact same answer as aggregating everything at once. This is why daily rollups can be merged into weekly rollups which merge into monthly ones, additive measures are associative and commutative, so the merge order doesn't matter.

Non additive (not mergeable, naively), the number of unique customers who ordered today, plus the number of unique customers who ordered yesterday, is not the number of unique customers over the two days (someone probably ordered both days). You cannot merge two distinct counts by adding them.
Percentiles / medians (P50, P95), the median of batch A and the median of batch B tell you nothing about the median of A∪B. You cannot average two percentiles and get the combined percentile.
Ratios and averages built from other rollups, looks additive but isn't: you can't merge two averages by averaging them (a 5 order batch averaging $10 and a 500 order batch averaging $50 don't merge to $30). Store the numerator and denominator  separately and divide at query time, that's the standard fix, and it's why rollup tables usually store sums and counts, not pre divided averages.

For genuinely non additive measures like and percentiles, you have three real options, in order of how much machinery they cost:
Recompute the whole non additive aggregate from raw rows at query time or on a scheduled full refresh, correct, but you've reintroduced the expensive scan for that one metric. Sometimes fine if it's a rarely viewed metric.
Recompute just the affected bucket (replace partition, described above), correct and bounded in cost if the bucket is small (e.g., a single day), even though the underlying measure isn't additive, because you're not attempting to merge partial results, you're throwing them away and redoing the bucket.
Use a mergeable approximate structure ("sketch"): HyperLogLog (HLL) for approximate distinct counts, t digest or similar for approximate percentiles. These data structures are designed to merge, you can combine an HLL sketch from Monday with one from Tuesday and get a good estimate of the two day distinct count, with known, bounded error. This is the standard production answer for "unique visitors" and "P95 latency" dashboards at any real scale, trade exactness for mergeability.
Common misconception: "I'll just store the daily distinct count numbers and sum them for the weekly rollup." This silently overcounts every customer who ordered on more than one day that week. It compiles, it looks like every other rollup query, and it will produce a plausible looking number that is simply wrong, which is worse than an obviously broken query, because nobody double checks a number that looks right.

Late data and restatement.

A watermark assumes rows arrive roughly in order and, once a bucket is closed, it stays closed. Reality breaks both assumptions:
Late data: an event or transaction with an old event time shows up after you've already advanced the watermark past that time, a mobile client buffered an order offline and synced it two days later, or a payment processor sends a delayed webhook.
Restatement: an already aggregated row changes, a refund, a chargeback, a corrected invoice, a fixed data entry error. The row isn't new; its value is different from when you last aggregated it.

Both defeat a pure "append only new rows since watermark" strategy, because the watermark's whole premise is that once you've moved past a point in time, you're done with it. Two structural fixes:
Watermark on updated at, not created at/event time, so edits to old rows re enter the delta batch (this is why step 2 above said updated at). A restated invoice gets a fresh updated at and shows up in the next refresh even though its event time is a month old.
A trailing reopen window: even with updated at watermarking, deliberately re scan and replace partition the last N days (not just "since watermark") on every refresh, accepting the extra cost for the safety margin. This is the practical answer to "what if a row changed but somehow didn't get an updated updated at, or arrived through a path that doesn't touch that column", a fixed lookback bounds the blast radius of anything you didn't anticipate.

Either way, restatement means the rollup must support overwriting a bucket's value, not just adding to it, which is exactly what replace partition merges give you, and exactly what pure additive delta merges don't. This is the real reason replace partition dominates in practice: late data and restatement are the rule in any system with refunds, corrections, or offline clients, not the exception.

Watermarking on updated at (not the event's own date) is what lets a late refund correct an already closed day's bucket.

The workflow (copy this).
Pick the grain and the measures for the rollup (you likely already did this in Lesson 5, e.g., ).
Classify every measure as additive or not. Sums and counts: additive, merge freely. Distinct counts, percentiles, averages: flag them, they need numerator/denominator storage, sketches, or bucket recompute.
Choose the watermark column. Use the source table's updated at (or equivalent "last modified" column), not its creation/event timestamp, so edits re surface.
Choose merge strategy per bucket size. For small, cheap to rescan buckets (today's data, a single customer day), use replace partition: recompute the bucket fully from source rows and overwrite. For large historical buckets that rarely change, use additive delta merges with transactional watermark advancement, or don't touch them at all once closed.
Add a trailing reopen window (e.g., always fully re refresh the last 3 7 days) as a safety net against updated at gaps, clock skew, or late arrivals that slip through.
Make the refresh idempotent. Prefer MERGE/UPSERT keyed by the rollup grain over blind; wrap "write rollup rows" + "advance watermark" in one transaction (or make watermark advancement derivable from the rollup data itself) so a crash mid refresh can't double apply or skip a batch.
Schedule a periodic full recompute (nightly, weekly, whatever you can afford) as a reconciliation pass, independent of the incremental path, and alert if it disagrees with the incrementally maintained value beyond a tolerance. This is your tripwire for every case you didn't think of.
For non additive metrics you can't afford to fully recompute, introduce a mergeable sketch (HLL for distinct counts, t digest/DDSketch for percentiles) and store the sketch itself as the rollup's "value" for that measure, materializing the estimate at query time.

Produce the artifact.

Design the incremental refresh for a daily product sales rollup with grain and these measures: revenue cents (SUM), order count (COUNT), distinct customers (COUNT DISTINCT). Write out, concretely:
The watermark column and table you'd track it on (and whether it's a separate refresh state table or a column on the rollup itself).
The exact merge operation for revenue cents and order count (additive delta vs. replace partition, pick one and justify it against the late data problem).
What you'd do about distinct customers, full bucket recompute, or an HLL sketch column, and why, given that "day" buckets are small but "month to date" rollups built on top of them are not.
The trailing reopen window you'd use (how many days, and why that number).
One sentence on how the nightly full recompute reconciliation would be triggered and what it does on mismatch (log? alert? auto correct?).

This is the artifact a teammate should be able to read and implement from, grain, watermark, merge rule per measure, late data handling, reconciliation.

Pitfalls.
Summing pre aggregated averages or distinct counts across buckets. Store SUM and COUNT separately and divide at query time; never merge an AVG or a by simple arithmetic across buckets.
Watermarking on created at / event time instead of updated at. This silently drops every late correction and refund, the rollup looks fine and is quietly wrong.
Non idempotent merges  without transactional watermark advancement. A retried or double triggered refresh job double counts. This is one of the most common real world sources of "the dashboard total doesn't match finance's number."
No trailing reopen window and no periodic full recompute. Without either, there's no mechanism to catch late data that arrives through a path you didn't anticipate (a backfill job, a manual DB fix that skips application code and its updated at trigger, a queue replay).
Treating every measure as if it were additive because SUM and COUNT are the easy, common case, then bolting on or a percentile to the same rollup table with the same merge logic, producing a number that's wrong but looks exactly as trustworthy as the correct ones next to it.
Rescanning the entire table on every refresh "to be safe." This defeats the entire point of going incremental and just relocates Lesson 1's contention problem to a shorter interval, you're now running the expensive scan every five minutes instead of on page load, which can be worse.
Forgetting that restatement can move a value in either direction. A refund lowers revenue; a corrected under billed invoice raises it. Don't build reconciliation logic that only handles downward corrections.

Terms used.
Watermark, a saved position (usually a timestamp or monotonic ID) marking the last row already folded into a rollup; the next refresh processes only rows past it.
Idempotent, running the same operation twice (e.g., retrying a failed refresh) produces the same result as running it once; essential for safe retries.
Additive measure, an aggregate (SUM, COUNT, MIN, MAX) whose partial results from disjoint batches can be combined with simple arithmetic to get the same answer as aggregating all the data at once.
Non additive measure, an aggregate (COUNT DISTINCT, percentile, AVG) whose partial results cannot be combined by simple arithmetic without extra structure.
Replace partition merge, a refresh strategy that recomputes a bucket's value in full from source rows and overwrites the rollup row, rather than adding a delta to it; naturally idempotent and handles late/restated data.
Late data, source rows whose event time is old but which arrive (or are inserted/synced) after the corresponding rollup bucket has already been refreshed.
Restatement, a change to an already aggregated row's value (refund, correction, chargeback) rather than a brand new row.
Sketch (e.g., HyperLogLog, t digest), a compact, mergeable approximate data structure that lets you combine partial results for a naturally non additive measure (distinct counts, percentiles) at the cost of exactness.
Trailing reopen window, deliberately re processing the last N days of buckets on every refresh regardless of the watermark, as a safety margin against missed late data.

Going deeper.
Look up how your specific warehouse/database expresses idempotent upserts: Postgres, most warehouses', or an OLAP engine's partition replace semantics, the SQL shape differs but the replace partition concept is the same everywhere.
HyperLogLog and t digest are worth reading about specifically for why they're mergeable (their internal representation is designed so combining two sketches is itself a cheap, exact operation on the sketch, even though the estimate it represents is approximate), that mergeability is the whole reason they exist for this use case rather than just being "an approximation algorithm."
Stream processing frameworks (the kind you'll meet properly in Lesson 8's event pipelines) formalize "watermark" as a first class concept for handling out of order and late arriving events, the same idea you're using here on a table, generalized to an unbounded stream.
The tension between additive delta merges (cheap, fragile under late data) and full replace partition (safe, costlier per refresh) is a specific case of a general tradeoff in incremental computation between minimizing recomputation and guaranteeing correctness, worth noticing the pattern if you work with any kind of cache invalidation or derived data system later.

Check yourself.
Why can't you compute a weekly rollup by summing the seven daily rollups?
A refresh job updates the rollup with and then crashes before recording the new watermark, so the same batch runs again on retry. What goes wrong, and what are two different ways to prevent it?
Why should a watermark be based on updated at rather than created at or the event's own timestamp?
Your rollup grain is. A refund is issued today against an order from 12 days ago. Walk through what a replace partition refresh does with that row, versus what a pure additive delta refresh (with no reopen window) does.
What does storing and separately, instead of storing directly, buy you when merging rollups?

Answers
Distinct count sets can overlap across days (the same customer ordering on multiple days within the week), so adding the daily counts double counts anyone who appears in more than one day's set. Distinct counts aren't additive; you'd need the raw rows, a mergeable sketch (HLL), or a rollup built directly at the weekly grain.
The delta gets added twice, silently inflating the total by one batch's worth, a classic non idempotent retry bug. Fixes: (a) make the merge a replace partition recompute of the bucket instead of an additive, so re running gives the same final value; or (b) wrap the rollup write and the watermark advancement in a single transaction (or derive the watermark from the rollup data itself) so a crash before commit means neither happened, and retry is safe.
created at/event time is fixed at the moment the row was first created and never changes, so a later edit to that same row (a refund, a correction) won't have a timestamp past the watermark and will never be picked up by the "rows since watermark" query. updated at changes whenever the row is modified, so edits to old rows re enter the next refresh's delta batch.
Replace partition: the refresh recomputes the entire bucket from source rows and overwrites it, so the refund is correctly reflected even though that bucket was "closed" long ago. Pure additive delta with no reopen window: the refresh only looks at rows past the watermark within the current processing window and typically only touches recent buckets going forward, the 12 day old bucket's value never gets revised, so the rollup stays wrong until some other mechanism (reopen window, full recompute) catches it.
It lets you merge rollups correctly across any grouping (day into week into month) by adding the sums and adding the counts independently, then dividing once at the end, versus averaging pre computed averages, which gives a mathematically wrong answer whenever the batches being merged have different sizes.

TL;DR.
Incremental aggregation refreshes a rollup by processing only rows past a saved watermark, not the whole table, that's what keeps refreshes cheap as data grows.
Additive measures (SUM, COUNT, MIN, MAX) merge across batches with plain arithmetic. Non additive measures (COUNT DISTINCT, percentiles, AVG) do not, merging them naively produces a wrong number that looks right.
Fix non additive measures by storing components separately (SUM + COUNT instead of AVG), recomputing the whole bucket instead of merging partial results, or using a mergeable sketch (HyperLogLog for distinct counts, t digest for percentiles).
Merges must be idempotent: a retried refresh should never double count. Prefer replace partition (recompute and overwrite a bucket) over blind additive, and tie watermark advancement to the same transaction as the write.
Watermark on updated at, not creation/event time, so edits to old rows (refunds, corrections) re enter the refresh.
Late data and restatement are the norm, not the exception, in any system with corrections or offline clients, handle them with a trailing reopen window (always re refresh the last N days) plus a scheduled full recompute as a reconciliation backstop.
The goal: a rollup that's cheap to refresh and stays correct as new rows, late rows, and corrected rows keep arriving.


Part 11. Caching Report Results.

Caching report results.
Compute the dashboard once, hand the same answer to everyone who asks for it, and don't let a thousand simultaneous cache misses stampede the database that just went cold.

Tier: 7/10 Caching report results Lesson handle:

Intuition.

Picture the CEO dashboard at 9:01am. Forty people open it in the same three minutes because the all hands starts at 9:05. Every one of those forty page loads asks the same question: "what was revenue by region for the last 30 days?" If your rollup table (Tier 5) makes that query cheap, say it drops from a 40 second scan to an 80 millisecond read, you might think you're done. You're not. Forty concurrent 80 millisecond reads is still forty round trips, forty lock acquisitions, forty times the query planner does its work. Multiply by every widget on the dashboard and every dashboard in the company, and "cheap" queries add back up to real load.

The fix is the oldest trick in computing: don't do the same work twice. The first person to ask for "revenue by region, last 30 days" pays the cost of assembling that report. Everyone else who asks the identical question in the next few minutes gets the assembled answer handed back from memory. This is caching report results, not caching individual rows, not caching database connections, but caching the finished, assembled report: the JSON blob or rendered table that the dashboard actually displays.

It sounds like a rollup table wearing a different hat, and the two are cousins, but they solve different problems and fail in different ways. A rollup is a standing structure that someone (a cron job, a stream processor) keeps fresh on a schedule, whether or not anyone is looking at it. A cache is opportunistic, it only exists because someone asked, and it expires because nobody promised to keep it updated. Confusing the two is the most common mistake in this lesson, and it's worth sitting with before you touch any code.

What's actually happening.

The key is the question, not the data. A report cache entry is addressed by everything that makes one request's answer different from another's: the report type, the filter parameters (region, product line, customer segment), and, critically, the time bucket. "Revenue by region, last 30 days, as of the 9am refresh" is a different cache key than "as of the 10am refresh," even though the underlying SQL is identical. Get the key wrong, omit a parameter, or fail to bucket time, and you either serve stale answers to people who wanted fresh ones, or you never get a cache hit because every request looks unique.

A practical key scheme looks like:

Notice three things baked in on purpose:
A version tag (v3) so that when you change the report's calculation logic, old cached entries simply become unaddressable rather than getting served with new code and old semantics.
A time bucket, not a raw timestamp. Rounding "now" down to the nearest refresh interval (every 5 minutes, every hour, whatever your freshness SLA is) means many requests inside that window collapse onto the same key, which is the entire point of caching. A raw timestamp would give every request its own key and a permanent 0% hit rate.
Every filter parameter that changes the answer, in a canonical order, so and hash to the same key instead of silently doubling your cache.

TTL is a freshness promise, not a performance knob. You set a TTL (time to live) based on how stale an answer is allowed to be for this specific report, not based on how fast you want responses. A finance close report that only needs to be right as of last night's batch can have a TTL of hours. An operational dashboard someone is staring at during an incident might need a TTL of 30 seconds. The mistake is picking one global TTL for "reports" as a category, different reports have different staleness tolerance, and that tolerance is a product decision, not an infrastructure default.

The stampede problem. TTLs create a specific failure mode: the instant an entry expires, the next request misses the cache and goes to the database to rebuild it. If that report happens to be expensive and popular, dozens of requests can arrive in the gap between "cache entry expired" and "cache entry rebuilt," and every single one of them independently decides to recompute the same expensive query. This is a cache stampede (also called dogpiling or the thundering herd problem), and it can turn a cache, a thing meant to protect your database, into a synchronized hammer blow the moment it expires.

Three standard defenses, roughly in order of how much infrastructure they need:
Locking / single flight. The first request to miss acquires a lock (or claims a "recomputing" marker) and does the work; everyone else who misses in that window waits for the lock holder's result instead of recomputing independently. Simple to reason about, adds latency for waiters, and needs a timeout so a crashed recomputation doesn't wedge the lock forever.
Early / probabilistic refresh. Instead of a hard expiry, entries carry a "soft" expiry earlier than the "hard" one. Once past the soft expiry, a request has a small, increasing probability of triggering a background refresh while still serving the (slightly) stale cached value to the requester. This spreads recomputation out over time instead of concentrating it at one instant, and nobody waits.
Stale while revalidate. Serve the expired value immediately, but kick off a refresh in the background (or hand it to the next request in line) so the next reader gets a fresh copy. Readers almost never see the raw expensive query latency; the tradeoff is that someone, briefly, gets an answer that's a bit past its TTL.

All three share the same idea: separate "is this available to serve" from "is this the freshest possible answer," and never let more than one process rebuild the same expensive thing at the same time.
Common misconception: "We have a rollup table, so we don't need a cache", or its mirror image, "we have a cache, so we don't need a rollup table." A rollup keeps a summary fresh continuously regardless of demand; a cache stores an assembled answer only after demand exists, and lets it go stale between requests. A busy report often wants both: the rollup makes each individual query cheap (milliseconds instead of tens of seconds), and the cache means concurrent viewers share one of those cheap queries instead of each paying for their own.

Here's how a request actually flows through a report cache with stampede protection:

Takeaway: the second viewer never touches the database, they wait a beat and get the first viewer's answer.

The workflow (copy this).
Identify the report's natural freshness requirement. Ask the report owner: "if this number is 2 minutes stale, does anyone notice or care?" That answer becomes your TTL and your time bucket width. Don't guess, a too short TTL buys you nothing (constant misses), a too long one serves stale numbers during a live incident review.
Design the cache key. Include: report identifier, a version tag for the calculation logic, every filter/parameter in canonical (sorted) order, and the time bucket (not a raw timestamp). Write down the key format before writing code, it's the part people get subtly wrong.
Decide what layer caches it. Options, cheapest to build first: an in process memory cache (fine for a single app server, useless behind a load balancer with multiple instances unless you accept per instance misses); a shared cache like Redis or Memcached (the standard choice, one cache, all app instances hit it); an HTTP/CDN cache in front of a read only reporting API (good when the report is truly public read and cacheable at the edge). Most report caching setups land on a shared in memory store.
Pick a stampede defense proportional to the report's cost and popularity. A cheap query that's rarely concurrent doesn't need locking, let it recompute a few times, it's fine. An expensive query that forty people hit at 9:01am needs single flight locking or stale while revalidate at minimum.
Serve from cache first, always. The request handler checks the cache before touching the rollup table or replica. On a hit, return immediately. On a miss, follow your chosen stampede defense, then populate the cache before returning.
Invalidate on the events that actually change the answer, in addition to letting TTL expire it naturally. If the rollup refresh (Tier 6) just landed new data for this bucket, you can proactively evict or overwrite the corresponding cache entries rather than waiting for a stale TTL to lapse, this is what lets you set a longer TTL as a safety net while still being fresh in the common case.
Instrument hit rate and stampede incidents. A report cache with a 40% hit rate on a popular dashboard is a sign your key is too specific (check for accidental per user or per session components) or your TTL is too short. Near zero misses turning into a burst is the stampede signal, watch for it.

Produce the artifact.

Sketch your own report cache key scheme and TTL table for one dashboard you actually know. Fill in this table (or your own version of it) as the artifact for this lesson:

Writing this out for real reports in your system, not hypothetical ones, is the actual exercise, it forces you to name the freshness requirement out loud instead of leaving it as an unstated assumption baked into whatever TTL someone typed in six months ago.

Pitfalls.
Caching per user when the report is actually shared. If your cache key accidentally includes a session ID, user ID, or auth token where it doesn't belong, every viewer gets their own cache entry for an identical report, you've built infrastructure that looks like a cache but behaves like a per request computation with extra steps.
No version tag on the key. You ship a bug fix to the revenue calculation, deploy, and for the next TTL window everyone sees the old, wrong number because the cache didn't know the logic changed underneath it. A version component in the key makes deploys automatically invalidate stale semantics.
Treating TTL as a global constant. "All reports cache for 5 minutes" is a decision nobody made on purpose; it's what happens when you copy paste the first cache call you wrote. Different reports have different staleness tolerance, encode that explicitly.
No stampede protection on an expensive, popular report. This is the failure that recreates the exact problem caching was meant to solve: the moment the cache expires, every concurrent viewer independently re runs the expensive query, and you get a load spike synchronized to your TTL instead of spread out.
Confusing cache invalidation with rollup refresh. These are two different systems that need to talk to each other. If your rollup refreshes every 15 minutes but your cache TTL is 5 minutes, you're serving the same rollup snapshot three times over with unnecessary recomputation of the assembly step (joins, formatting, aggregation across rollup rows) even though the underlying data hasn't moved. Align them, or explicitly invalidate the cache when the rollup lands new data.
Caching errors or partial results. If the report query times out or throws, don't cache the failure (or worse, a partial/empty result) with the same TTL as a success, a transient blip can otherwise get "cached" as the answer for the next several minutes, which is worse than no cache at all.
Forgetting that a cache is not a source of truth. If the cache layer is flushed, restarted, or evicts under memory pressure, the system must still work, just slower, as every request falls through to the rollup/database. If your reports break outright when the cache is empty, you've built a dependency, not an optimization.

Terms used.
Cache key, the identifier used to store and look up a cached value; for report caching, a composite of report type, parameters, and time bucket.
TTL (time to live), the duration a cached entry is considered valid before it expires and must be recomputed.
Cache stampede (dogpiling, thundering herd), many concurrent requests independently recomputing the same expensive result at the moment a shared cache entry expires.
Single flight / locking, ensuring only one in flight computation exists per cache key at a time; concurrent requesters wait for that one computation instead of duplicating it.
Stale while revalidate, serving an expired cached value immediately while refreshing it in the background, so requesters rarely wait on the expensive recomputation.
Soft expiry vs. hard expiry, a soft expiry marks an entry as eligible for probabilistic background refresh while still servable; a hard expiry is the point past which the entry must not be served at all.
Time bucket, rounding a timestamp down to a fixed interval (e.g., nearest 5 minutes) so that many requests within that interval share one cache key instead of each minting a unique one.
Cache invalidation, proactively removing or overwriting a cache entry in response to an event (e.g., a rollup refresh), rather than waiting for TTL expiry.

Going deeper.
Compare this lesson's cache key discipline to HTTP caching (, ETag, conditional GET), the same freshness vs cost tradeoff shows up at the HTTP layer, and CDNs implement a version of stale while revalidate natively.
Look at how your cache layer (Redis, Memcached, or an in process LRU) exposes locking primitives, Redis's with an expiry is a common building block for single flight locks around cache misses.
Once you have both rollups (Tier 5 6) and caching (this lesson) running, read Tier 9's "when to adopt a warehouse", one of the signals that this homegrown stack has run out of road is when you find yourself building ever more elaborate cache invalidation choreography to keep multiple overlapping rollups and caches consistent with each other.
Cross link: data engineering warehousing's materialization and caching lessons cover the same TTL/staleness tradeoffs at warehouse scale (e.g., BI tool query result caching), which is where this pattern lands once a warehouse exists.

Check yourself.
Why does a time bucketed cache key ("bucket=09:00") work better than keying on the raw request timestamp?
A dashboard has a rollup table refreshed every 15 minutes and a report cache with a 5 minute TTL. What's actually being saved by the cache in the 10 minutes between rollup refreshes, if the rollup hasn't changed?
Describe two different ways to prevent a cache stampede, and name one tradeoff each introduces.
Why is caching a query error with the same TTL as a successful result dangerous?
What's the practical difference between a rollup table and a report cache, write it in one sentence each.

Answers
Because it collapses every request that falls within the same interval onto one cache key, so many concurrent (or near concurrent) requesters share a single cached computation. A raw timestamp gives nearly every request a unique key, so almost nothing ever hits the cache, you'd be computing the report fresh for every single request, defeating the purpose.
The cache is saving the cost of assembling the report from the rollup, joins, formatting, aggregating across rollup rows, any post processing, even though the underlying rollup data itself hasn't changed. You're not re running that assembly work for every viewer in that 5 minute window, just once.
(a) Single flight locking: the first miss acquires a lock and computes; others wait for that result. Tradeoff: waiters incur latency, and a crashed lock holder can wedge everyone without a timeout. (b) Stale while revalidate: serve the expired value immediately while refreshing in the background. Tradeoff: some requesters get a slightly stale answer past the nominal TTL in exchange for never blocking.
Because a transient failure (timeout, temporary outage) gets "cached" as if it were a valid, permanent answer, and every viewer for the rest of the TTL window sees the failure (or a bogus partial result) instead of the system naturally recovering on the next successful computation. It converts a brief blip into a sustained outage of correct data.
A rollup table is a standing, continuously maintained summary of the data itself, kept fresh on a schedule regardless of demand. A report cache is a temporary, on demand snapshot of an assembled, ready to display answer, kept only because someone recently asked and allowed to go stale between requests.

TL;DR.
Cache the assembled report result, not individual rows, keyed by report type, all filter parameters (canonical order), a version tag, and a time bucket (never a raw timestamp).
TTL is a per report freshness promise set by staleness tolerance, not a uniform performance knob.
Cache stampedes happen when a popular, expensive report's TTL expires and every concurrent viewer independently recomputes it at once, defend with single flight locking, probabilistic early refresh, or stale while revalidate.
A rollup keeps data fresh continuously regardless of demand; a cache stores an assembled answer only on demand and lets it go stale, most busy reports want both, working together.
Never cache errors or partial results with the same TTL as a success.
Explicitly invalidate on rollup refresh events where possible, so TTL is a safety net rather than the only freshness mechanism.
If the cache layer disappears (restart, eviction, flush), the system should degrade to slower but correct, not break.
When cache and rollup choreography gets elaborate just to stay consistent with itself, that's an early signal you're approaching the ceiling this lesson's toolkit was built for (see Tier 9).


Part 12. Event Metrics Pipelines.

Event and metrics pipelines.
Stop mining your OLTP tables for analytics they were never shaped to answer, emit what happened as a fact, once, and let everything downstream be built from that stream.

Tier: 8/10 Event and metrics pipelines Lesson handle:

Intuition.

Every rung so far in this guide has been about protecting your OLTP database from reporting load: replicas move the query elsewhere, denormalization makes the query cheaper, rollups precompute the answer, caching avoids recomputing it. All of that assumes the data you need to report on already lives in your transactional tables.

It often doesn't.

Your orders table tells you an order was placed. It does not tell you that a user added three items to cart, removed one, viewed the pricing page twice, abandoned checkout at the shipping address step, came back forty minutes later, and then bought. None of that is a "row" in any OLTP table, because OLTP tables are built to answer "what is true right now", the current state of an order, a user, a subscription. They are not built to answer "what happened, in order, over time." A overwrites the fact that the order was ever. The history is gone the instant the write commits, unless something captured it on the way past.

Event pipelines are the fix: instead of asking your transactional tables what happened, you record what happened directly, as an immutable fact, at the moment it happens, into its own append only stream. The transactional tables keep doing their job, holding current state for the app to operate on. The event stream does a different job, holding the full history of everything worth knowing for analytics, decoupled from whatever schema the app happens to use today.

This is the lesson where "reporting" stops being "a slow query against the same database" and starts being "a second, parallel pipeline that was designed for reporting from the start."

What's actually happening.

The core move: write facts, not state.

An OLTP row is mutable state: "this order's status is X." An event is an immutable fact: "at time T, this order transitioned to status X." State is what you get by replaying every event and keeping only the latest value per key. Events are strictly more informative than state, because state is a lossy projection of events, you can always derive current state from a full event history, but you can never recover history from state alone.

This is why analytics wants events. A dashboard asking "what's our cart abandonment rate by hour" cannot be answered from an orders table that only contains completed orders, the abandoned carts left no row at all, or worse, left a row that got overwritten into oblivion. It can be answered from an event stream containing cart item added, checkout started, checkout step completed, order placed events, each with a timestamp and a session id, because the funnel is the sequence of events.

Where events come from.

Two families, and most real systems have both:
Business/domain events, things your own backend already "knows" happened, because they correspond to state transitions you already have code for: order.placed, subscription.cancelled, payment.failed. The discipline here is to emit an event at the same moment you make the state change, not to reconstruct it later by diffing tables.
Behavioral/interaction events, things that never had a corresponding database write to begin with: page views, clicks, search queries, scroll depth, feature flag exposures, funnel steps. These are almost always emitted from the client (browser/mobile) or an edge layer, because the transactional backend was never involved in a "user hovered over a button."

Both kinds flow into the same append only log. The unifying idea is: emit the fact as a small, self contained, immutable message the instant it's known, and let something else worry about aggregating it later. The producer doesn't need to know who will read it or how, that's the whole point of decoupling.

Append only, not update in place.

The stream is a log: events are appended, never edited or deleted (short of retention/compliance policies). This has consequences that matter for reporting correctness, and they show up again in the next lesson (incremental aggregation), a stream lets you replay from any point, reprocess history when you find a bug in your rollup logic, and support multiple independent consumers reading the same events for different purposes (one consumer builds a rollup table, another feeds a fraud detection model, another just archives raw events to cheap storage) without those consumers stepping on each other.

Schema, but loose.

"Decoupled from the OLTP schema" does not mean schemaless chaos. Good event pipelines still define a shape per event type, an order placed event has a stable, versioned set of fields (order id, user id, amount, currency, timestamp, occurred at vs. recorded at). The decoupling is that this shape is owned by the event contract, not by whatever columns happen to exist in the orders table this quarter. You can add an order placed field without an ALTER TABLE anywhere near your OLTP database, and you can rename an OLTP column without breaking every historical event, because the event already committed its own copy of the data at the time it happened.

The pipeline shape.

At small to medium scale, before you have (or need) a real warehouse, the pipeline usually looks like: producers emit events becomes a durable, ordered log (a queue or log system) buffers and fans them out becomes one or more consumers read the log and roll events up into the summary tables your dashboards actually query (the rollup tables and materialized views from the earlier rung). The log is the new "table" analytics reads from, conceptually, except nothing reads the log directly for a dashboard; the log feeds rollups, and rollups feed dashboards.

Producers never know who consumes; the log lets many independent rollups and an archive all read the same facts without touching OLTP.

Why this is a pre warehouse pipeline, not a warehouse.

This whole setup, event log plus a handful of purpose built rollup consumers, is something you can build with tools you probably already run: a message queue (even a simple one), a background worker, and the same relational database you use for OLTP (just different tables, or a separate reporting database). It's small, single purpose, and each rollup is hand built for one dashboard's question. That's exactly its limitation, and exactly why the next lesson exists: this approach starts to strain once you have many ad hoc questions, need to join events against multiple unrelated sources, or the volume outgrows what hand rolled consumers can keep up with. At that point you graduate to a real warehouse. Building the event pipeline now is not wasted work, the warehouse will consume the same event stream, just with a fundamentally more general engine on the read side.
Common misconception: "Event pipeline" means Kafka, or means you need a warehouse to make sense of events. Neither is true. The essential idea, append only facts, decoupled from OLTP schema, consumed by purpose built rollups, works with a Postgres events table and a cron job at small scale. The technology scales up; the idea doesn't change. Reach for heavier stream infrastructure when volume or consumer count demands it, not because it sounds more "real."

The workflow (copy this).
Identify what the OLTP tables cannot answer. List the reporting questions that require history your current tables overwrite (funnels, "how many users did X before Y"), or things that never had a table row (clicks, views, search queries). If a question can be answered from current OLTP state via a rollup, you don't need an event for it yet, don't build pipeline you don't need.
Define the event contract, not just the payload. For each event type, nail down: event name (versioned, e.g. order placed v1), the fields and their types, occurred at (when it really happened) vs recorded at (when the pipeline saw it, these diverge under retries, offline clients, and backfills), and an idempotency key (so re delivery doesn't double count). Write this down somewhere durable, a schema registry, a shared doc, or a versioned schema file in the repo. Treat it like an API contract, because consumers depend on it exactly like one.
Emit at the source, synchronously with the fact becoming true. Business events: emit in the same transaction or immediately after the state changing write commits (outbox pattern if you need exactly once ish guarantees, emit an "event row" in the same DB transaction as the state change, have a separate process publish it to the log). Behavioral events: emit directly from client/edge, accepting that these are best effort and can be lost or duplicated.
Land events in an append only log. A queue/log (Kafka, SQS+something, Postgres plus a table, a simple events table with an auto increment id used as an offset), pick the simplest thing that gives you durability and ordered/offset based replay. At this stage a well indexed append only Postgres table is a completely legitimate choice.
Build one rollup consumer per question, reading from the log, writing to the rollup tables from the earlier rung. Each consumer is small and dumb: read events since its last watermark, aggregate, write. This is where incremental aggregation (next lesson) becomes the load bearing technique.
Keep a raw archive. Even the cheapest possible storage of raw events (a flat file dump, a cold table) pays for itself the day someone asks a question your rollups didn't anticipate, or the day you find a bug in a rollup and need to replay history to fix it.
Instrument the pipeline itself. Track event lag (time between occurred at and rollup update), consumer failure rate, and duplicate/drop rates. An event pipeline that silently drops 2% of events produces dashboards that are confidently wrong, which is worse than a dashboard that's visibly stale.

Produce the artifact.

Design an event pipeline for one concrete funnel: "signup becomes first purchase" conversion, something your OLTP tables cannot currently answer because intermediate steps (viewed pricing, started signup, abandoned signup, completed signup, browsed products, added to cart, purchased) aren't all durably recorded as rows anywhere, or get overwritten.

Produce, as your artifact, a short design doc containing:
The event contract table, one row per event type, columns: event name+version, emitted by (client/server), key fields, idempotency key, occurred at source.
The pipeline diagram (adapt the Mermaid flowchart above to your funnel's producers/consumers).
One rollup definition derived from these events, e.g. "daily signup becomes purchase conversion rate by acquisition channel", stating its grain, the events it consumes, and its refresh cadence.
A one paragraph answer to: "what happens if the client drops 5% of behavioral events?", name which numbers become approximate (funnel counts) versus which stay exact (server emitted order placed, since that one has a durable OLTP backed source of truth to reconcile against). This is the honest tradeoff of client emitted events: acknowledge it in the design instead of discovering it in a postmortem.

Pitfalls.
Treating events as a second copy of OLTP rows instead of a distinct fact stream. If your order placed event just mirrors every column of the orders table, you've built a slower, more complicated replica, not an event pipeline. Events should capture things state doesn't: the sequence, the intermediate steps, the things that never got a row.
No idempotency key, so retries double count. Networks retry. Consumers crash mid batch and reprocess. Without a stable idempotency key per event, "revenue today" silently inflates every time a retry happens. This is the single most common way homegrown pipelines produce numbers nobody trusts.
Confusing occurred at with recorded at. A mobile client that was offline for six hours delivers a batch of old events all at once. If your rollup buckets by recorded at, that user's activity all lands in the wrong hour. Always carry the client asserted occurred at through the pipeline, and be explicit about which one each rollup uses.
No raw archive, so you can never fix a bad rollup. If a consumer had a bug for two weeks and you only kept the (wrong) rollup output, there's nothing to replay from. The raw log is your insurance policy, keep it even if it's just cheap flat files.
Coupling the event schema to the current OLTP schema. If order placed v1's fields are literally "whatever columns orders has right now," a routine OLTP migration silently breaks every downstream consumer. Define the event contract independently and translate into it at emission time.
Building a full streaming platform before you have events worth streaming. This rung's whole point is that a Postgres table with an offset column is a legitimate log at modest volume. Reaching for Kafka/Kinesis/Flink on day one, before you've validated which events actually matter, is solving a scale problem you don't have yet, see the next lesson for the actual signals that justify heavier infrastructure.
Losing events on client crash/close with no retry buffer. Client emitted events (page views, clicks) are inherently best effort, but "best effort" should mean "buffered locally and flushed on next launch," not "gone if the tab closes before the network call fires."

Terms used.
Append only log, a storage structure where records are only ever added, never modified or deleted in place; consumers read forward from an offset/watermark.
Event, an immutable record that something happened at a point in time, as opposed to a row representing current state.
Idempotency key, a stable identifier on an event that lets a consumer detect and discard duplicate deliveries.
Outbox pattern, writing an event to a table in the same transaction as the state change it describes, then having a separate process reliably publish it, avoiding the "committed the state change but lost the event" failure mode.
occurred at vs recorded at, the timestamp the event claims to represent versus the timestamp the pipeline actually ingested it; they diverge under retries, offline clients, and backfills.
Consumer, a process that reads events off the log (from its own watermark/offset) and does something with them, e.g. builds a rollup.
Funnel, a sequence of events representing steps toward a goal (view becomes signup becomes purchase), analyzable only if every step is captured as a discrete fact.
Behavioral event, an interaction (click, view, scroll) with no corresponding OLTP row, typically emitted client side.
Domain event, a business fact corresponding to a state transition your backend already performs, emitted alongside the transactional write.

Going deeper.
Read up on the outbox pattern specifically, it's the standard answer to "how do I emit an event reliably without a distributed transaction between my database and my queue," and it will come up again anywhere you need exactly once ish delivery guarantees.
Look at how product analytics tools (the client SDK category, not naming specific vendors here since pricing/features change) structure their event schemas, most converge on a similar shape (event name, distinct/user id, session id, properties bag, timestamp) because they're solving the same funnel analysis problem this lesson describes.
The concept of CDC (change data capture) is the mirror image of hand emitted events: instead of your app code explicitly emitting a fact, a tool tails your OLTP database's write ahead log and turns every row change into an event automatically. Worth knowing as an alternative or complement, CDC guarantees you never forget to emit an event for a state change, at the cost of coupling your event stream back to the OLTP schema you were trying to decouple from. Investigate CDC tools if you find your team keeps forgetting to instrument new state transitions.
The next lesson in this guide (incremental aggregation) is the direct sequel: once you have an append only event stream, the technique for turning it into fresh rollups without rescanning everything each time is exactly incremental aggregation's subject, watermarks, additive vs. non additive measures, late data.
For where this pipeline eventually graduates to, see the guide's data engineering warehousing material and this guide's own "When to adopt a warehouse" lesson, the event log described here is very often literally the same stream a warehouse's ingestion layer consumes later; you're not throwing this away when you outgrow it.

Check yourself.
Why can't you answer "what's our cart abandonment funnel" from the orders table alone, no matter how well indexed it is?
What's the difference between occurred at and recorded at, and name one concrete scenario where a rollup using the wrong one produces a wrong dashboard number.
A teammate proposes emitting order placed events by having the event payload be at emission time. What's wrong with tying the event schema to the OLTP schema this way?
Why does an idempotency key matter more for server emitted domain events (which usually have retries/at least once delivery) than it might seem at first, what actually breaks without one?
Why is "Postgres table with an offset column" a legitimate event log at small scale, and what would push you toward heavier stream infrastructure?

Answers
The orders table only ever contains rows for orders that were completed. A user who added items and left never produced an order row at all, there's nothing to index or query, because the fact "user abandoned at step X" was never captured anywhere. You'd need a row emitted at each intermediate step, which is precisely what an event stream captures and OLTP state does not.
occurred at is when the event's subject actually happened (client asserted); recorded at is when your pipeline ingested it. A mobile client offline for hours delivers a burst of old events on reconnect, if a rollup buckets by recorded at, all that activity gets misattributed to the reconnect hour instead of when it really happened, skewing any hourly/daily breakdown.
It couples the event's shape to whatever columns orders has today. A routine migration (renaming or dropping a column) silently changes or breaks the event contract for every downstream consumer, even though nothing about the actual business fact changed. The event schema should be defined and versioned independently, with an explicit translation step at emission time.
At least once delivery is the norm for reliable pipelines (retries on failure, network timeouts where the producer isn't sure if the message landed). Without an idempotency key, a retried order placed event gets processed twice by a rollup consumer, double counting that order's revenue, and because rollups are additive by design (SUM/COUNT), that double count silently and permanently inflates the aggregate with no obvious symptom until someone reconciles against the source of truth.
At modest event volume, a well indexed append only table with an auto increment id (used as an offset/watermark) durably preserves order and lets consumers replay from any point, which is all a "log" fundamentally needs to provide. You'd move to heavier infrastructure (Kafka, Kinesis, etc.) when a single database can't sustain the write/read throughput, when you need many independent high throughput consumers reading concurrently without contending on the same table, or when you need stream native features like partitioning/exactly once processing frameworks that a plain table doesn't give you.

TL;DR.
OLTP tables hold current state, not history, they overwrite or never capture the intermediate facts (clicks, funnel steps, prior statuses) that reporting often needs.
An event is an immutable fact ("X happened at time T"); state is a lossy projection of a full event history.
Emit events at the source (client for behavioral, server alongside the state changing write for domain events) into an append only log, a Postgres table with an offset is a legitimate log at small scale.
Define each event type as a versioned contract (fields, idempotency key, occurred at) owned independently of the current OLTP schema, so OLTP migrations don't silently break analytics.
Consumers read the log and build the rollup tables/materialized views from earlier rungs, the log doesn't get queried directly by dashboards.
Keep a raw archive of events even if cheap/flat file, it's your only way to replay history and fix a buggy rollup after the fact.
Idempotency keys and occurred at vs recorded at discipline are the two most common sources of silently wrong analytics numbers.
This whole setup is a deliberate pre warehouse pipeline: small, hand built consumers per question. It doesn't get thrown away when you graduate to a warehouse, the warehouse typically consumes the same event stream with a more general engine.


Part 13. When To Move To A Warehouse.

When to Adopt a Warehouse.
The replica rollup cache stack you built is a set of point fixes, not a platform, know the signals that tell you it's run out of road.

Tier: 9/10 When to adopt a warehouse Lesson handle:

Intuition.

Every lesson before this one gave you a tool for one symptom. Reporting queries hammering the primary? Point them at a replica. One dashboard slow? Give it a rollup table. Many viewers hitting the same report? Cache it. Each fix works, in isolation, for the query it was built for.

The problem shows up when the next question arrives. Someone in sales ops wants signups broken down by acquisition channel and by the marketing campaign stored in a completely different system. Someone in finance wants a number that requires joining orders, refunds, and a CSV of manual adjustments nobody automated. Someone in product wants to slice retention by a dimension you didn't rollup for, because nobody could have predicted they'd ask that question a year ago.

You don't have a reporting problem anymore. You have an analysis problem, and rollup tables can't solve it because a rollup table only answers the question it was built to answer. This lesson is about recognizing that shift, the point where "add another rollup" stops being the fix and "stand up a warehouse" starts being the fix, and about not making that jump before you actually need to.

What's actually happening.

Everything you've built so far, replicas, rollups, materialized views, caches, an event pipeline, is what you might call a homegrown OLAP layer. It's real, and for a long time it's genuinely sufficient. But it has a structural ceiling, and the ceiling isn't about performance. It's about the fact that every piece of it is built to answer known questions.

A rollup table has a grain: it's daily revenue by product, or hourly signups by region. That grain is a decision someone made in advance about what question matters. When a new question needs a different grain, or a dimension that was never captured, or a join against data the rollup never touched, the rollup can't help you, you write a new one. Do that enough times and you have a pile of overlapping, slightly inconsistent rollup tables, each hand built for one dashboard, each maintained by whoever built it, each with its own subtly different definition of "active user" or "revenue."

That's the first signal: clashing rollups. Two dashboards report different numbers for what should be the same metric, because they were built by different people at different times against different rollup logic, and nobody can tell you which one is "right" without reading both queries line by line.

The second signal is ad hoc, exploratory questions, not "show me this dashboard" but "let me poke around and see what's true." A warehouse with a real SQL surface over normalized ish data lets an analyst write a new query in ten minutes. A rollup table world means every new question is a data engineering ticket: someone has to design the grain, backfill history, write the incremental job, test it, ship it. If your org's answer to "can we slice X by Y" is consistently "give us two weeks," that's the pipeline telling you it isn't built for questions, only for answers you already scripted.

The third signal is cross source joins. Your OLTP database has orders and users. It does not have marketing spend from your ad platforms, support ticket volume from your helpdesk tool, or the CSV your finance team uses for manual journal entries. As long as reporting only needs your app's own database, replicas and rollups suffice, they're all rollups of the same source. The moment leadership wants "cost per acquisition by channel," you need marketing spend and signups in the same query engine, and your OLTP adjacent stack has no home for third party data. A warehouse is explicitly built to be a landing zone for many sources at once.

The fourth signal is volume, but it's the weakest and most overused of the four, so hold it loosely. If your event pipeline (Lesson 8) is producing tens or hundreds of millions of rows a day, straight per row scans over a Postgres replica start to strain even with good indexing and rollups, and a columnar/MPP engine's compression and vectorized scans genuinely change what's tractable. But volume alone, without the other three signals, is often solved more cheaply by a better rollup or a bigger replica than by an entire warehouse migration. Don't reach for a warehouse because a number got big; reach for it because the shape of the problem changed.

Put together, the decision isn't "are we in pain," it's "is the pain about maintaining more rollups, or is it about the rollup model itself being the wrong tool." If you can imagine solving next quarter's ask with one more rollup table, you probably don't need a warehouse yet. If you can't, if the ask is inherently about combining sources, answering unscripted questions, or reconciling conflicting definitions of the same metric, a warehouse is solving a problem rollups structurally cannot.

One clean "yes, but a rollup would do" answer means stay; a "no" that lands on flexibility, cross source, clashing metrics, or true volume is a warehouse signal, and any one of the first three is usually enough on its own.
Common misconception: "We have a lot of data, so we need a warehouse." Volume is the least reliable signal of the four. Postgres with good rollups and a well tuned replica can comfortably serve billions of rows of pre aggregated history, the rollup shrinks the scan regardless of how much raw data feeds it. What actually forces a warehouse is the shape of demand: ad hoc questions, cross source joins, and metric definitions that keep colliding. A team with modest data volume but constant new analytical questions needs a warehouse sooner than a team with huge volume but one stable dashboard.

The workflow (copy this).

This isn't a "run these commands" workflow, it's a decision and transition process. Use it as a checklist when someone says "should we get a warehouse."
Inventory your current rollups and dashboards. List every rollup table / materialized view in production and what question each answers. This alone often surfaces clashing definitions you didn't know about.
Log every "can we slice by X" request for a month, whether or not you built it. Tag each one: was it answerable by an existing rollup, a quick new rollup, or genuinely not (needed a new source / new grain / true ad hoc exploration)?
Score against the four signals, clashing rollups, ad hoc/exploratory demand, cross source joins, volume beyond what tuned rollups handle. If two or more show up repeatedly in step 2's log, that's your answer, independent of how much data you have.
If the answer is "not yet," invest in fixing what you have: consolidate duplicate rollups into one shared definition, document metric definitions, add the one rollup grain analysts keep re deriving by hand. This is cheaper than a warehouse and buys real runway.
If the answer is "yes," don't rip out the OLTP adjacent stack, extend it. Your event/metrics pipeline (Lesson 8) already produces an append only stream; that's your natural feed into a warehouse's ingestion layer. Your rollup logic becomes a starting point for warehouse side transformation models, not throwaway work.
Migrate incrementally, dashboard by dashboard, keeping the OLTP replica path serving what it already serves well (near real time, single source, known shape reads) while new ad hoc and cross source needs move to the warehouse. Don't do a big bang cutover, run both, prove the warehouse's numbers reconcile with the old rollups, then sunset the redundant rollup.
Cross link to the warehousing guide  for the actual mechanics of picking and operating a columnar/MPP engine, ELT tooling, schema modeling (star schema, dbt style transforms), cost management. This lesson stops at the decision to graduate; that guide picks up the "how."

Produce the artifact.

Write a one page "Warehouse Readiness Memo", a real decision document, not a diagram. Structure:
Current stack summary: what replicas, rollups, materialized views, and caches exist today, and what each serves.
Signal scorecard: a short table scoring your org 0 3 on each of the four signals (clashing rollups, ad hoc demand, cross source joins, volume beyond tuning), with one concrete example per signal that scored above 0.
Recommendation: "stay" (with the one or two rollup/consolidation investments that buy the most runway) or "graduate" (with which dashboards/questions move first and why those, specifically, usually the ones already scoring highest on cross source or ad hoc).
Non negotiable: state explicitly what does not move, which reads stay on the OLTP adjacent path because they're low latency, single source, and already well served (e.g., "order status for the customer facing order page stays on the read replica; it is not an analytics query and never needs a warehouse").

The point of writing this down is that "should we get a warehouse" is a recurring question that gets re litigated every time someone hits a wall, and a memo with a scored rationale ends that argument faster than a Slack thread.

Pitfalls.
Reaching for a warehouse to fix a modeling problem. If your rollups are clashing because nobody agreed on what "active user" means, a warehouse doesn't fix that, you'll just get clashing warehouse tables instead. Fix the definition first; the storage engine was never the disagreement.
Treating warehouse adoption as a rip and replace. The event pipeline, the rollup logic, the metric definitions you already built are inputs to the warehouse, not competitors to it. Teams that scrap everything and start over lose a year re deriving business logic that already existed.
Adopting a warehouse before anyone asks ad hoc questions. If every report on your roadmap is a known, fixed grain dashboard, a warehouse buys you flexibility nobody is using yet, at the cost of a new system to operate, a new query language/dialect to learn, and a new pipeline to keep fed and monitored. Premature warehouses become expensive, under loved infrastructure.
Ignoring that a warehouse still needs freshness decisions. People sometimes expect "warehouse" to mean "instantly fresh." Most warehouse loads are batch or micro batch, same as your rollups. If a use case genuinely needs sub second freshness, that's still a job for the live replica or a cache, not the warehouse, the warehouse doesn't replace every other layer, it adds one more with its own freshness profile (see Lesson 10).
Letting the warehouse become a second source of truth for metrics that already have an owner. If revenue is defined one way in your billing rollup, migrate that definition into the warehouse deliberately, don't let an analyst re derive "revenue" from raw warehouse tables with slightly different filters and now have three answers instead of two.
Underestimating the operational cost. A warehouse is a new system with its own uptime, cost model, access control, and query governance. "We'll just point BI tools at it" undersells the work of keeping ingestion running, catching schema drift from sources, and managing who can run a query that scans a year of data.

Terms used.
OLAP (online analytical processing), workload type built for large aggregating scans, as introduced in Lesson 2; a warehouse is a purpose built OLAP engine.
Columnar storage, storing data by column rather than row, so aggregating scans over a few columns of a huge table avoid reading unused columns; core to why warehouses are fast at exactly what rollups optimize away.
MPP (massively parallel processing), an architecture that splits a query across many nodes/workers running in parallel, letting a warehouse scan huge datasets in a reasonable time.
ELT (extract, load, transform), the common warehouse era pattern of loading raw data first and transforming it inside the warehouse with SQL/dbt style models, versus the older ETL pattern of transforming before loading.
Star schema, a warehouse side modeling pattern (fact tables + dimension tables) commonly used to organize warehouse data for analytical queries; covered in depth in the warehousing guide.
Grain, the level of detail a table represents (e.g., "one row per order per day"); a recurring concept from Lesson 5, central to why rollups can't answer questions at a different grain.
Source of truth (for a metric), the single authoritative definition and computation path for a business metric, so different dashboards don't silently disagree.

Going deeper.
The mechanics of actually running a warehouse, engine choice, ELT tooling, schema modeling, cost/performance tuning, and how the event pipeline from Lesson 8 becomes a warehouse ingestion source, are covered in the companion guide. Treat that guide as the "how" to this lesson's "when."
Revisit Lesson 6 (incremental aggregation) and Lesson 8 (event pipelines) before migrating: the append only event stream and the additive/non additive measure distinctions you built there carry over directly into warehouse transformation models, they're not thrown away, they're relocated.
If you're the one making this call, it's worth explicitly separating "we have a data volume problem" from "we have a data variety/flexibility problem" in your own head before you read vendor marketing, most of which is written to make every problem look like the one their product solves.

Check yourself.
A team has one dashboard, refreshed nightly, showing daily revenue. The underlying rollup table has grown to two billion rows over several years and queries are still fast. Do they need a warehouse? Why or why not?

No, this is exactly the "volume alone isn't the signal" trap. A single, stable, known grain dashboard served by a rollup that's still performing fine has no clashing definitions, no ad hoc demand, and no cross source need. Row count alone doesn't force a warehouse; a well tuned rollup can serve enormous history because it's pre aggregated.
Marketing wants "revenue per dollar of ad spend by campaign." Your billing rollup has revenue by day. Your ad platforms have spend by campaign in a separate tool. What does this request tell you, and what's the wrong response?

This is a cross source join signal, the question can't be answered by any rollup of your OLTP data alone because ad spend never lived there. The wrong response is building a one off rollup that manually pastes in a marketing CSV each week; that's a warehouse's job (landing multiple sources) disguised as a rollup, and it will keep needing hand maintenance every time the CSV format or campaign list changes.
Why can't you just add "one more rollup" every time a clashing metric problem shows up?

Because clashing rollups aren't a rollup coverage problem, they're a definition governance problem. Adding another rollup adds a third (or fourth) definition of the metric rather than resolving which one is correct. The fix is agreeing on and centralizing the metric's definition, which a warehouse with a governed transformation layer (e.g., dbt style models) can help enforce, but only if the definition work happens first.
What's the risk of adopting a warehouse before any team asks ad hoc questions?

You take on the operational cost of a new system, ingestion pipelines, access control, query governance, uptime, cost management, to buy flexibility nobody is using. All your dashboards remain known grain and fixed, so the rollup stack was already sufficient; the warehouse becomes expensive infrastructure with no one exercising the capability it was built for.
Does adopting a warehouse mean retiring the read replica and rollup tables?

No. Low latency, single source, known shape reads (e.g., a customer facing order status page) are still better served by the OLTP adjacent path, replica or rollup, than by a warehouse, which is typically batch/micro batch and not built for that access pattern. The warehouse is an additional layer for ad hoc, cross source, and flexible analytical demand, not a wholesale replacement (Lesson 10 covers choosing the right layer per need).

TL;DR.
Rollups, replicas, and caches solve known questions well; they structurally cannot solve unscripted ones, that gap is what forces a warehouse, not raw data size.
Four signals to watch: clashing rollups (same metric, different numbers), ad hoc/exploratory demand (new questions need weeks of engineering, not minutes of SQL), cross source joins (data outside your OLTP database), and volume beyond what tuned rollups can absorb, the weakest signal alone, strong combined with the others.
Volume by itself is a poor reason to adopt a warehouse; well designed rollups scale to huge row counts because they're pre aggregated.
Don't rip out the existing stack, your event pipeline (Lesson 8) becomes the warehouse's ingestion source, and your rollup logic becomes a starting point for warehouse side transformation models.
Migrate incrementally, dashboard by dashboard, proving warehouse numbers reconcile with existing rollups before sunsetting them.
Fix definition/governance problems before reaching for a warehouse, a warehouse won't resolve disagreement about what "active user" means, it'll just host a third definition.
Low latency, single source, known shape reads stay on the replica/rollup path even after a warehouse exists; a warehouse adds a layer, it doesn't replace every other one.
Produce a scored "Warehouse Readiness Memo," not a gut call, so the decision to stay or graduate is legible and revisitable.
For the mechanics of running the warehouse itself, continue to.


Part 14. Analytics Backend As A System.

The analytics backend as a system.
Nine tools become one instrument: pick each layer by freshness, cost, flexibility, and isolation, then run the whole thing as a product with an SLA.

Tier: 10/10 The analytics backend as a system Lesson handle:

Intuition.

You've spent nine lessons acquiring tools one at a time: a replica here, a rollup table there, a cache in front of the dashboard, an event stream feeding it all. Each one solved the problem in front of you at the time. This lesson is about the moment you stop reaching for tools one at a time and start designing a system, because the tools interact, they compete for the same engineering budget, and a pile of point solutions bolted on in the order problems appeared is not the same thing as an architecture.

Think of it like furnishing a house room by room over five years versus hiring an architect up front. Both end up with furniture in every room. Only one of them has hallways that connect sensibly, plumbing that doesn't require tearing out a wall, and a story you can explain to a new roommate in two minutes. The individual pieces (replica, rollup, cache, stream) are the furniture. This lesson is the floor plan.

The floor plan has an axis system: every reporting need you'll ever be asked to serve can be placed on four axes, how fresh does this need to be, how much are we willing to spend to serve it, how flexible does the query need to be, and how much load isolation from OLTP does it need. Once you can place a request on those four axes, the right layer (or combination of layers) falls out almost mechanically. And once you're running multiple layers for real users, "it works on my machine" isn't the bar anymore, you need an SLA, an owner, and a story for what happens when a rollup job dies at 2am.

What's actually happening.

The four axes.

Every one of the tools from lessons 3 8 is a specific point in a four dimensional tradeoff space. Naming the axes explicitly turns "which tool do I use" from a vibe into a lookup.

Freshness, how stale can the answer be before it stops being useful? A live operational dashboard a warehouse floor manager watches to decide whether to open another lane needs freshness measured in seconds. A monthly board deck needs freshness measured in days. Freshness requirements are almost always specific to the question, not to "reporting" as a category, conflating them is the single most common design error in this space.

Cost, cost has two components people conflate. Compute cost is what it costs to answer the question (a raw scan over years of rows versus a lookup in a pre aggregated table). Engineering cost is what it costs to build and keep the layer that answers it (a materialized view refresh job is cheap to run but has an owner who gets paged; a cache is nearly free to build but bounded in what it can serve). A system design that only accounts for compute cost and ignores the standing engineering cost of maintaining five layers is a design that will collapse under its own operational weight.

Query flexibility, is this one fixed question asked over and over (today's revenue, this week's signups), or does someone need to slice and dice ad hoc ("show me revenue by referrer for users who churned within 30 days, filtered by three attributes nobody predicted")? Pre aggregation (rollups, materialized views, denormalized read models) buys speed by committing to a shape of question in advance. The moment the shape changes, the pre aggregate is either useless or needs a new one built. Ad hoc flexibility wants either a live replica with a real query engine behind it, or, past a certain point, a warehouse.

Load isolation, how much does this reporting workload risk hurting the transactional workload if left unmanaged? A once a day rollup job is isolated by construction if it runs against a replica during a low traffic window. A dashboard hitting the primary directly with an uncapped ad hoc query has zero isolation and is exactly the CEO dashboard takes down checkout scenario from lesson 1.

Placing tools on the axes.

Here's the ladder's toolkit placed against the four axes, as a decision aid rather than a rulebook:
Common misconception: "We need real time" is usually a preference stated as a requirement. Ask what decision the freshness actually gates. If a human looks at the dashboard once a day, five minute old data is real time to them. Chasing seconds level freshness for a report nobody checks more than once a day burns engineering cost on an axis nobody needed moved.

One question, one placement.

Take a single request, "show conversion rate by acquisition channel, last 30 days, filterable by campaign", and walk it through the axes:
Freshness: it's used for weekly planning meetings becomes hours is fine.
Cost: compute cost of a full scan over 30 days of events is real but not extreme; engineering cost should stay low, this isn't the company's most hit report.
Flexibility: filterable by campaign means the query shape isn't fully fixed, some flexibility is needed, but the dimension set (channel, campaign, date) is bounded.
Isolation: this must never be able to touch primary affecting resources, because it will get hit before a Monday planning meeting by five people refreshing the page.

That placement rules things out fast: a raw hit on a replica satisfies isolation and freshness but is wasteful on cost given it's asked repeatedly with the same shape. A single rollup table keyed by (date, channel, campaign) with additive counts, refreshed hourly, sitting behind a short cache, satisfies every axis cheaply. You didn't need a warehouse, and you didn't need sub second freshness. You needed to actually answer the four questions instead of defaulting to "add a cache" because that's the tool you reached for last time.

Layering is normal, the point is intentional layering.

A mature analytics backend of the kind covered in this ladder typically looks like several of these layers stacked, not one chosen:

No single arrow in this diagram is optional dogma, each one exists because a specific axis demanded it, and a smaller system that skips arrows it doesn't need is the better system.

The diagram is not a checklist to build all of. It's a map of where each piece would go if it's needed. A ten person startup's analytics backend might legitimately be just "replica + one rollup table + a cache", three of those seven nodes, and that's the correct amount of system for the load and the number of questions being asked. Adding the other four nodes because a blog post said mature companies have them is the opposite of the discipline this lesson teaches.

Running it as a product, not a side effect.

Once more than one person outside engineering depends on these numbers, the analytics backend has users, and users need an SLA, even an informal one, or you'll find out about failures from a Slack message asking why yesterday's dashboard shows zero.

An analytics SLA has the same shape as any other service SLA, just measured in different units:
Freshness SLA: "the daily rollup is complete by 6am UTC", not "the rollup runs every night," which says nothing about whether it finished.
Correctness SLA: "revenue in the rollup matches the OLTP source of truth within X% once late data settles", acknowledging that incremental aggregation (lesson 6) can be provisionally wrong before restatement.
Availability SLA: "the dashboard loads in under N seconds at P95", which is really a statement about the cache and rollup layers doing their job, not the report page itself.
Ownership: who gets paged when the rollup job fails, and what's the fallback (serve stale cached data with a visible "as of" timestamp, rather than a blank page or, worse, a query that falls through to a live scan of the primary).

A missed refresh should degrade to a labeled stale answer, not to an outage or a silent lie, that degradation path is itself part of the design, not an afterthought.

The failure mode this prevents is the same one that started the whole ladder: a report and a transaction sharing fate. If the fallback for "rollup job is late" is "let the dashboard fall through to a live query against the primary," you have quietly reintroduced lesson 1's problem through the back door of your own failure handling. The SLA has to specify the degraded path, and the degraded path has to never touch the primary under load.

When the system itself needs to change shape.

The system isn't static. The signals from lesson 9 (clashing rollups, too many ad hoc questions, cross source joins, volume) are really signals that the current placement on the four axes has stopped being achievable with the current toolkit, flexibility demand has outgrown what rollups and denormalized models can offer without linear growth in maintenance. Recognizing that is the same skill as the initial placement exercise, just applied over time instead of per question. The analytics backend as a system includes the expectation that its own shape will need to be revisited, not a belief that today's stack is the final one.

The workflow (copy this).

Use this whenever a new reporting need shows up, or when auditing an existing analytics stack that's grown without a plan:
Write down the actual question, not the requested dashboard. "Show me revenue" is not a question; "daily revenue by region, viewed by 8 people each morning, tolerant of yesterday's data" is.
Place it on the four axes: freshness, cost (compute + engineering), query flexibility, load isolation. Be honest, not aspirational, "real time" and "arbitrary slice and dice" are the two most over claimed requirements in this space.
Match axes to the smallest sufficient layer, using the table above as a starting point: replica alone for occasional flexible but isolated reads; denormalized read model for a known shape read often; rollup/materialized view for a fixed grain number checked repeatedly; cache stacked on top of any of these when many viewers share the same params/time bucket; event pipeline only when the OLTP schema genuinely can't capture the behavior (clicks, funnel steps); warehouse only when the signals from lesson 9 are present, not preemptively.
Define the SLA before shipping: freshness target, correctness tolerance, availability target, and, critically, the degraded mode behavior when a refresh job fails. Write down who owns the pager.
Verify the degraded path never touches the primary. Simulate the rollup job failing and confirm the dashboard serves a stale but labeled result, not a live query against OLTP.
Re run this workflow when the request changes shape, not just when it's first built. A report that started as "daily, fixed grain" and grew ad hoc filters has silently changed its position on the flexibility axis and may need a different layer.

Produce the artifact.

Produce a one page analytics backend map for your system (or a system you're designing). It has three parts:
A table, one row per report/dashboard currently served, with columns: Report name Freshness need Flexibility need Current layer(s) serving it Load isolation confirmed (yes/no).
The layer diagram (adapt the flowchart above) showing only the nodes you actually run, with arrows labeled by what triggers each transition (replication, scheduled refresh, cache TTL, event ingestion).
An SLA block per report: freshness target, correctness tolerance, availability target, owner, and degraded mode behavior on failure.

The test of a good artifact: someone unfamiliar with the system should be able to read it and answer "if the CEO's dashboard rollup job dies at 3am, what happens to checkout, and what does the CEO see at 9am?" without asking you.

Pitfalls.
Reaching for the tool you used last time instead of re running the axes. A team that just built a great caching layer starts caching everything, including a report that actually needed a rollup because the underlying query itself is what's slow (cache just delays the pain to the first unlucky viewer after each TTL expiry).
Stating freshness requirements as universal ("we need real time analytics") instead of per report. This inflates engineering cost across the board for reports where nobody would notice five minute staleness.
Building every layer in the diagram because it looked complete in a blog post, rather than building the smallest set of layers the current axes actually demand. More layers is more surface area to keep correct and more things that can silently drift out of sync with each other.
No SLA, so failures are discovered by executives instead of on call. A dashboard showing stale or wrong numbers with total silence is worse than one that's visibly down, because wrong numbers get used to make decisions.
Degraded mode logic that falls through to the primary. The entire point of the stack is load isolation; a fallback path that bypasses it under exactly the conditions (job failure, spike in traffic) when isolation matters most defeats the design.
Treating "when to adopt a warehouse" as a one time decision instead of an ongoing check. The signals from lesson 9 can reappear after a warehouse migration too, just at a different scale (a warehouse can also accumulate its own home grown mess of ungoverned models).
No named owner for rollup/pipeline jobs. "The dashboard" doesn't page anyone; a person or team does. If nobody owns the refresh job, nobody notices when the watermark stops advancing.

Terms used.
OLTP / OLAP, see lesson 2; transactional versus analytical workload shapes.
Read replica, see lesson 3; a copy of the primary serving reads with some replication lag.
Denormalized read model, see lesson 4; pre joined, flattened tables optimized for read speed over write simplicity.
Rollup table / materialized view, see lesson 5; precomputed summary at a fixed grain.
Incremental aggregation, watermark, additive measure, see lesson 6; refreshing rollups by folding in only new rows past a marker, and the distinction between measures that merge trivially (SUM, COUNT) and those that don't (COUNT DISTINCT, percentiles).
Cache stampede, see lesson 7; many concurrent requests recomputing the same expired cache key at once.
Event/metrics pipeline, see lesson 8; an append only stream of things that happened, decoupled from the OLTP schema.
Warehouse, see lesson 9; a columnar/MPP system built for arbitrary large scans and cross source joins, cross linked in data engineering warehousing.
SLA (service level agreement), a stated, owned commitment about freshness, correctness, and availability, with a defined degraded mode behavior on failure.

Going deeper.
Cross link: data engineering warehousing for what happens once the analytics backend graduates past the point this ladder covers, full warehouse modeling, ELT pipelines, and the organizational shift from "engineering owns reporting" to "a data team owns a warehouse."
Revisit lesson 1's framing (report and transaction fighting over CPU/IO/locks/connections) periodically against your actual system, it's the test every layer in this lesson's diagram exists to pass.
When you're deciding between "add another rollup" and "start planning a warehouse migration," treat it explicitly as a rung 9 decision (signals: clashing rollups, ad hoc demand, cross source joins, volume) rather than a vibe, and revisit the four axes from this lesson for the specific reports driving the pressure, sometimes only two or three reports actually need warehouse grade flexibility, and the rest of the stack is fine as is.

Check yourself.
A report needs to answer arbitrary ad hoc slice and dice questions from data across three source systems, asked a few times a week by analysts. Which axis values does this imply, and which layer(s) fit best?
Why is "we need real time analytics" usually not itself a valid requirement, and what should you ask instead?
A rollup refresh job fails silently at 2am. Design the degraded mode behavior for the dashboard it feeds, and explain why falling through to a live query on the primary is the wrong fallback.
Give an example of a report that started with low flexibility needs and grew ad hoc filtering demand over time. What does that growth mean for which layer should serve it?
What's the difference between compute cost and engineering cost as axes, and why does ignoring engineering cost lead to over built analytics stacks?

Answers
Flexibility: high (arbitrary slicing, cross source joins). Freshness: probably loose (few times a week, analyst use, not a live operational need). Isolation: needs to be high but doesn't need dedicated pre aggregation. This is a warehouse shaped need, pre aggregation commits to a shape in advance and would fight the ad hoc, cross source requirement; a replica alone can't join across separate source systems. This is exactly the lesson 9 signal set.
Because freshness requirements are per question, not per category, "real time" as a blanket rule inflates engineering cost for reports nobody checks more than once a day. Ask instead: what decision does the freshness of this specific number gate, and how quickly does that decision get made after the data lands?
The dashboard should serve the last known good rollup result with a visible "as of " label, while paging the owner of the refresh job. Falling through to a live query on the primary reintroduces the exact failure this whole stack was built to prevent (a reporting query competing with OLTP under exactly the conditions, a failure spike, when isolation is most needed).
A report that started as "daily fixed grain revenue number" and grew ad hoc campaign/channel filters has moved along the flexibility axis; a single fixed grain rollup table can no longer serve it cleanly without becoming several rollups (one per filter combination) or being replaced by a more flexible layer (denormalized read model with broader dimensions, or a bounded ad hoc query path against a replica).
Compute cost is what it costs to answer one instance of the question (scan size, CPU). Engineering cost is the standing cost of building and operating the layer that answers it (refresh jobs, on call, code to maintain). Ignoring engineering cost leads teams to add rollups, caches, and pipelines for reports where the compute cost was never actually a problem, leaving a stack with more moving parts than the load justifies.

TL;DR.
Every reporting need sits on four axes: freshness, cost (compute + engineering), query flexibility, and load isolation, place the actual question on these axes before picking a tool.
The ladder's tools (replica, denormalized model, rollup/materialized view, cache, event pipeline, warehouse) are points in that tradeoff space, not a checklist to all implement.
Layering is normal; over building because a diagram looked complete is not, build only the layers your current axes demand.
"We need real time" is usually an unexamined preference, ask what decision the freshness actually gates.
Once real users depend on the numbers, the stack needs an SLA: freshness target, correctness tolerance, availability target, and a named owner.
The most important SLA clause is the degraded mode behavior on refresh failure, serve stale but labeled data, never fall through to a live query against the primary.
Re run the axis placement when a report's shape changes (e.g., fixed daily number grows ad hoc filters), the right layer can change even if the report's name didn't.
The decision to graduate to a warehouse (lesson 9) is itself a re application of these same four axes at system scale, not a one time milestone.
A good system design is explainable in one page: which report, which axes, which layer, which SLA.


Part 15. Debug.

Reporting & Analytics Backend, Debugging at Staff Level.
How this layer actually breaks, stale numbers, double counted revenue, a dashboard strangling checkout, and the ordered moves a staff engineer makes to corner each one without making it worse.

Debugging the analytics backend is unlike debugging a transactional path, because most of its failures are quiet. A checkout bug throws an error someone sees; an analytics bug serves a wrong number that looks perfectly plausible, from a job that ran green, for months, until finance can't tie out revenue. The two questions that organize almost every incident here are "is a report sharing fate with a transaction right now?" (the loud failure) and "is this number stale, wrong, or both?" (the quiet one). Hold those two axes in your head and the taxonomy below sorts itself.

How this layer fails.

The characteristic failure modes of a reporting backend, specific to this domain:
Shared fate contention, the report strangles checkout. The Rung 1 incident in the flesh: a heavy analytical scan lands on the primary (or on a replica whose pool checkout also uses), holds connections and I/O, and transactions queue behind it. The symptom is transactional latency, but the cause is analytical load in the wrong place.
Stale but alive. The dashboard loads, the numbers look reasonable, and they're simply old, because replication lag grew, a rollup job silently stopped advancing its watermark, or a cache TTL is longer than anyone agreed to. Nothing errors. The data just quietly stops being current while looking current.
Double counted aggregates. A non idempotent incremental merge (Rung 6) re ran after a failure and folded the same rows in twice; revenue inflates a little each time it happens. The number is wrong, not stale, and it drifts upward.
Non additive measure summed as if additive. Someone rolled up visitors by summing daily distinct counts, or averaged averages. The total is confidently, structurally wrong in a way no amount of freshness fixes.
Grain mismatch. The dashboard asks for a slice finer than the rollup's grain (hourly from a daily rollup), so the answer is missing, wrong, or silently rounded to the coarser grain. Or the grain is too coarse to answer a new question and someone fakes it.
Late arriving data and restatement gaps. An event for last Tuesday shows up today; a naive watermark skips it, or a correction to a closed period never triggers a recompute, so history and present disagree.
Cache stampede. A hot dashboard's entry expires and every viewer recomputes at once, a self inflicted load spike that echoes back toward the replica and, if pools are shared, toward checkout.
Metric definition divergence. Two rollups both call themselves "revenue" and disagree, because they were built at different times with different filters (does it include tax? refunds? test orders?). Nothing is broken; everything is inconsistent.

The triage sequence, the first fifteen minutes.

Order matters because it moves from most harmful and cheapest to confirm toward subtle and expensive, and because the first branch decides whether you're in a loud incident or a quiet one.

First: is checkout hurting? Look at transactional latency and error rates before anything analytics specific. This is the branch point. If checkout is fine and only a report is wrong or slow, you are in a quiet incident and you have time, skip to localizing. If checkout is hurting, you are in a loud incident, the business is bleeding, and stabilizing comes before understanding. Why first: shared fate contention is the only failure here that damages the business in real time, so you rule it in or out immediately.

Second (loud branch): find the offender and its resource. Open the active query view and look for a long running analytical statement on the primary, that's the report in the wrong place, and it's both cause and fix in one. Cross check the connection pool metric: if the pool is saturated with analytical connections, that's the quiet killer from Rung 1, where the box has capacity but no free connections. Why second: you must name the specific offending workload before you can safely kill or reroute it.

Third (quiet branch): stale, wrong, or both? Check replication lag and the rollup watermark to now gap. If both are healthy, the number isn't stale, it's wrong, and you move to the aggregation layer. If lag or the watermark gap is large, the number is stale by mechanism and you've likely found it without touching a line of code. Why third and in this order: staleness is far cheaper to confirm than wrongness, and confirming it first stops you from hunting a correctness bug that doesn't exist.

The discipline: don't reach for EXPLAIN or read aggregation SQL until this sequence has told you which kind of failure you have. Slow, stale, and wrong are three different bugs, and the fastest way to waste an hour is to debug the wrong one.

Localizing the fault, cutting the search space in half.

The reporting stack is a layered pipeline, source rows becomes replica becomes denormalized read model becomes rollup becomes cache becomes rendered report, and that linearity is a gift: you can bisect it. The question at every step is "does the number agree with the layer beneath it?"
Bisect by layer with the reconciliation query. Pick a bounded, known period and compare the raw source's answer to the rollup's answer for that period. If they agree, every layer below the cache is innocent and the bug is in the cache or the query above, a whole half of the pipeline eliminated in one query. If they disagree, the bug is at or below the rollup, and you've cut the other way. This single comparison is the highest leverage cut in the domain.
Then bisect the aggregation layer by time. If source and rollup disagree, don't audit the whole rollup, reconcile period by period to find which periods drift. If only recent periods are wrong, suspect the incremental merge or late data. If an old, closed period changed, suspect a restatement that recomputed wrong, or a double count from a re run. The pattern of which periods disagree localizes the cause more than the size of the disagreement does.
Bisect "slow" by host. Run the same query on the primary and on the replica. Same slowness on both means it's the query's shape (route to EXPLAIN, then denormalize or roll up). Slow only under production concurrency but fast in isolation means it's contention (route to isolation and pool separation), not the query itself.
Bisect "wrong" by measure. When a dashboard has several numbers and only some are wrong, split additive measures (SUM, COUNT) from non additive ones (COUNT DISTINCT, MEDIAN, percentiles). If only the non additive ones are wrong, you've almost certainly found a measure being merged as if it were additive, a structural bug, not a data one.
Bisect stale vs wrong with a freshness probe. Insert or identify a known recent fact and ask the report for it. If it's simply not there yet, you're looking at lag or watermark staleness. If it's there but the aggregate is off, you're looking at a correctness bug. This cleanly separates the two quiet failures that most often get confused.

The hard bugs.

The double count that drifts. An incremental merge (Rung 6) isn't idempotent, so a failed and retried run folds the same rows in twice and revenue creeps upward a fraction each time. It's a nightmare because every individual run looks successful and the daily error is small enough to hide, you notice a quarter later when totals don't reconcile with the source of truth. How a staff engineer corners it: automated rolling window reconciliation that alerts on drift the day it starts, then bisect by period to find the affected runs. The permanent fix is making the merge idempotent, keyed upserts or a deterministic recompute of the touched period, so a re run is a no op, not a re add.

The non additive measure summed as additive. Daily distinct visitor counts summed into a monthly total; the number is always too high and no one can say by how much, because distinct counts genuinely cannot be added, the same visitor appears across days. It's a nightmare because it looks like ordinary aggregation and passes every "did the job run" check. How a staff engineer corners it: recognize the measure class from the symptom (a distinct/median/percentile that's off), confirm by reconciling against a from raw distinct count for one period, and fix by either keeping the underlying detail to recompute distinctness at read time, or adopting a sketch structure (like HyperLogLog for approximate distinct counts) that is mergeable. The deeper fix is cultural: label every measure additive or not at design time.

The stale rollup that looks alive. A scheduled job stops advancing its watermark, a silent failure, a stuck upstream, an exception swallowed, but the dashboard keeps serving the last good rollup, so everything looks current while the numbers freeze in the past. It's a heisenbug of attention: you only see it if you happen to notice the numbers haven't moved. How a staff engineer corners it: alert on the watermark to now gap, not merely on job failure, because the job "succeeding" while falling behind is exactly this bug. The gap metric turns an invisible freeze into a page.

The cache stampede. A wildly popular dashboard's cache entry expires and, in the same instant, every concurrent viewer misses and fires the expensive recompute together, the load spike caching was meant to prevent, now concentrated into one moment that can hammer the replica. It's prod only and load dependent, so it never reproduces in a quiet test. How a staff engineer corners it: read the cache hit rate for the rhythmic crater synchronized with TTL expiry, confirm against a replica load spike at the same instants, and fix with single flight (only one request recomputes while others wait) or serve stale while one refreshes. Staggered TTLs stop the synchronized expiry version.

The late arriving fact and the restatement it demands. An event timestamped last Tuesday arrives today; a naive high watermark keyed on arrival misses it, or a correction to a closed period is appended to today instead of recomputing Tuesday, so the rollup and the source permanently disagree for that period. It's nasty because the disagreement is in history, which no one re checks. How a staff engineer corners it: bisect by period to find the drifting closed period, then confirm it's late data (source has rows the rollup's window skipped) versus a restatement (source changed after the period closed). The fix is a watermark that accounts for event time versus arrival time, plus an explicit restatement path that recomputes an affected period rather than appending to the present.

False trails, symptoms that point at the wrong cause.
"The number is wrong", but it's just stale. The most common misdirection in the domain. A missing recent order looks like a correctness bug and sends people auditing aggregation SQL, when replication lag or a lagging watermark is quietly doing exactly what it does. Always rule out staleness (lag + watermark gap) before suspecting wrongness, it's cheaper to check and it's usually the answer.
"The query is slow, add an index." An index helps a point lookup; the reporting query is a wide aggregating scan, which is precisely what an index does not rescue (Rung 2). Chasing indexes on an OLAP query burns hours for no gain. The scan wants a rollup or a denormalized read model, not an index.
"Two dashboards disagree, so one has a bug." Often neither is broken, they encode different definitions of the same word (one "revenue" includes tax or test orders, the other doesn't). This masquerades as a data bug but is a metric definition divergence; the fix is a single agreed definition, not a code hunt.
"CPU looks fine, so it's not a resource problem." The quiet killer is the connection pool, not CPU, a few long analytical reads can starve checkout of connections while the box looks only warm. Judging contention by CPU alone hides the exact failure Rung 1 warns about; check pool saturation too.
"It reproduces fine in staging, so it's not load." The stampede and the contention failures are load and concurrency bugs that vanish at low traffic. A clean staging repro can falsely exonerate the real production cause; some bugs here only exist at fan out.
"The job succeeded, so the data is right." A green run proves the job ran, not that it produced correct numbers, idempotency bugs and non additive sums succeed loudly while being wrong. Success is not correctness; only reconciliation is.

When to stop debugging.

The loud incident and the quiet incident have opposite stopping rules, and knowing which you're in is the whole judgment.

Loud incident (checkout is hurting): stabilize first, root cause later. When a report is strangling the transactional system, the business is losing money every second you spend understanding why. The staff move is to stop root causing and stabilize immediately: kill the offending analytical query, reroute reporting off the primary, or shed the analytics load outright. You do not owe anyone a diagnosis while checkout is timing out, you owe them a working checkout. Only once transactions are safe do you return to why it happened. Mitigate first is not defeat here; it's the correct order of operations, because analytics must never share fate with a transaction and the fastest way to restore that separation is to sever the load, not to explain it.

Quiet incident (only the numbers are wrong): contain the blast radius, then take your time. A wrong dashboard number isn't burning money by the second, so you have room to root cause properly, but a wrong number that drives decisions is dangerous in a slower way. The move is to stop trusting the number before you stop debugging it: mark the report as suspect or take it down so no one acts on bad data, then investigate at a sane pace. A double count you half fix under pressure is worse than a dashboard that honestly says "under investigation."

Preserving evidence while you stabilize. The tension is that killing a query or rolling back a rollup destroys the state that would explain the bug. So before you mitigate: capture the offending statement and its plan from the active query view; snapshot the rollup's current (wrong) values and its watermark position before you recompute or roll back; save the reconciliation output that proved the discrepancy. In the loud case, note the pool and query state as you sever the load, a screenshot's worth of metrics is enough. The rule: stabilize the business immediately, but spend the extra thirty seconds to photograph the crime scene, because a rollup recomputed in a panic erases the exact drift you'll need to explain in the post mortem and to keep it from recurring.

The reflex to resist in both cases is heroically root causing while harm continues. Stabilize the transactional system, contain the bad number, preserve what you can, then debug in the calm you just bought.

See also.
Tools, the instrument panel, the instruments this playbook reaches for.
Concepts ladder, the ten rungs whose failure modes these are.
Caching, stampede control and TTL discipline in depth.
Query Optimization, diagnosing the slow scan when the bug is shape, not load.
Data Engineering & Warehousing, where these failure modes go once you graduate to a warehouse.


Part 16. Tools.

Reporting & Analytics Backend, Tools.
The instruments a staff engineer keeps within reach to see load, freshness, and grain, and to catch a report reaching for checkout's throat before it closes its grip.

The whole discipline in concepts reduces to one sentence: a report and a transaction must never share fate. Your tools exist to make that sentence observable. On a bad day you need to answer, fast: is a report starving the primary right now? how stale is this number, and is that within contract? is this dashboard scanning raw rows when a rollup already holds the answer? did the incremental merge double count? Every instrument below is chosen because it answers one of those questions in seconds instead of hours. The staff move is not knowing more tools than everyone else, it's having wired the right handful in before the CEO opened the quarterly dashboard.

The toolbox at a glance.

Core tools, deeply.

The active query view, your first look during an incident.

What it is. Every serious database exposes a live view of the statements currently executing, who is connected, what SQL each is running, how long it has been running, which host it's on, and whether it's waiting on a lock or I/O. In Postgres that's pg stat activity; other engines have their own equivalent. It is the single most valuable instrument in this domain because the canonical incident, the dashboard taking down checkout, is visible here in real time.

How a staff engineer actually uses it. Not by scrolling it. You go straight for the outliers: sort by how long a statement has been running and look at the top of the list. A transactional workload's statements are milliseconds old; anything that's been running for seconds is almost by definition an analytical scan, and if it's on the primary rather than a replica, you've already found your culprit and your root cause in one glance, a report is running where it should never run. You also read what it's waiting on: a long query that's blocked, not working, points you at lock contention rather than raw scan cost.

One power move. Correlate the offending statement's connection against your connection pool metric at the same instant. When you can say "these three eight second aggregations are holding three of a pool of twenty connections, and checkout is queuing for the remaining seventeen," you have converted a vague "site is slow" into a precise, defensible story, and the fix (kill the query, then move that report to a replica) writes itself.

Its blind spot. It only shows you now. A report that ran for six seconds and finished before you looked is invisible here, the view cannot tell you what already happened, only what is still happening. For the ones that got away, you need the slow query log. And it tells you a query is slow; it never tells you why, that's EXPLAIN's job.

EXPLAIN /, why the query is slow, and therefore which rung fixes it.

What it is. EXPLAIN shows the planner's intended execution plan without running it; runs the query and reports what actually happened, real row counts, real timings, where the time went. In this domain it is less a tuning tool than a diagnosis to remedy router.

How a staff engineer actually uses it. You read the plan to decide which technique from the ladder the query is begging for, not to shave milliseconds. A sequential scan over millions of rows that produces twelve output numbers is not asking for an index, it's asking for a rollup (Rung 5): the answer is tiny and barely changes, so precompute it. A plan dominated by joining five normalized tables and re deriving the same fields is asking for a denormalized read model (Rung 4). A plan that is a point ish lookup but slow only under concurrency is asking for load isolation on a replica (Rung 3). EXPLAIN turns "the dashboard is slow" into "the dashboard is slow because of X, and X is fixed by rung N."

One power move. Compare the planner's estimated row counts against ANALYZE's actual row counts. A large divergence means stale statistics are misleading the planner, and no amount of denormalization will help until the estimates are trustworthy, you'd be optimizing against a lie.

Its blind spot. It shows you one query in isolation, on a quiet moment. It cannot see contention, the plan looks identical whether the box is idle or the query is one of forty fighting for I/O, so a query that EXPLAINs "fine" can still be a menace in production concurrency. For that, you're back to the active query view and pool metrics. See Query Optimization for reading plans in depth.

Replication lag, the honesty meter for every replica served number.

What it is. A read replica (Rung 3) is always slightly behind the primary; the lag metric is how far, expressed as time or as a byte/position delta the replica reports. Because nearly all your reporting reads run off a replica, this number is the ground truth for how stale every dashboard is by default.

How a staff engineer actually uses it. You treat lag as a first class part of your freshness contract, not an afterthought. Reports tolerate seconds of staleness happily, that's the whole bargain of Rung 3, so a lag of two seconds is a non event. What you watch for is lag that grows: a replica falling minutes behind under heavy write load means every dashboard is quietly serving old numbers, and the "bug" where a just placed order isn't in the report is not a bug at all but lag doing exactly what it does. Knowing the lag lets you tell the difference between "stale by design" and "actually broken" without touching code.

One power move. Put replica lag on the same dashboard as the reports themselves, surface "data current as of N seconds ago" to the humans reading it. Half the "the numbers are wrong" escalations evaporate when the staleness is visible instead of secret, and you've turned an invisible property into a stated SLA (the Rung 10 move: run analytics as a product).

Its blind spot. Lag tells you the replica is behind; it says nothing about whether the data itself is correct once it arrives. A replica can be perfectly current and still feed a rollup that double counts. Lag is a freshness meter, never a correctness meter.

Connection pool saturation, the metric that catches the quiet killer.

What it is. The measure of how many connections in your pool are checked out versus available, over time. Rung 1 named the connection pool as the quiet killer: a report doesn't just burn CPU, it holds a connection for its whole long life, and a handful of them can empty the pool so checkout queues for a resource that has nothing to do with query speed.

How a staff engineer actually uses it. As the tie breaker in an ambiguous incident. When latency is up but CPU and I/O look merely warm, pool exhaustion is the usual explanation, the box isn't out of work capacity, it's out of connection capacity, and the requests that can't get a connection are stalled before they run a single instruction. Watching checkout latency track pool saturation is what lets you say the slowdown is contention, not the queries themselves being slow.

One power move. Give analytics its own pool (or its own replica with its own pool) entirely, so an analytical spike physically cannot consume the connections transactions need. Then this metric becomes an early warning tripwire on the analytics pool rather than a post mortem instrument on the shared one, the incident can't cross into checkout because the resources don't overlap.

Its blind spot. Saturation tells you connections are scarce, not which workload ate them. You still need the active query view to name the offending statements. Pool metrics find the fire; the query view finds the arsonist.

Rollup job run history, is pre aggregation still healthy?.

What it is. The operational record of your scheduled aggregation jobs (Rungs 5, 6): how long each run took, how many rows it processed, and, critically, where its high watermark sits. This is the instrument that tells you whether your precomputation layer is thriving or quietly dying.

How a staff engineer actually uses it. You watch the trend of run duration, not any single run. Rung 6's whole warning is that a full refresh rollup's cost grows with total data, so a job creeping from two minutes toward two hours is not a bad night, it's the time bomb going off in slow motion, and the fix is to convert it to incremental before it blows the window. You also watch that the watermark actually advances each run; a watermark that stalls means the job thinks it has no new data (or is silently failing), and the dashboard has quietly frozen while looking perfectly alive.

One power move. Alert on the gap between the watermark and wall clock now, not just on job failure. A job can "succeed" every night while falling further behind reality; the watermark to now gap is the true freshness of the rollup, and it's the number your SLA is really about.

Its blind spot. Run history tells you the job ran; it can't tell you the job produced correct numbers. An idempotency bug that double counts, or a non additive measure being wrongly summed, produces a fast, green, successful run with wrong output. For that, you need reconciliation.

Cache hit rate and keys, is the result cache earning its keep?.

What it is. The hit/miss ratio of your report result cache (Rung 7) plus visibility into the keys, what the cache is keyed on (report + parameters + time bucket) and which entries are hot. A result cache that isn't being hit is pure overhead; one keyed wrong is worse than none.

How a staff engineer actually uses it. A low hit rate on a dashboard you expected to cache well is the fingerprint of a bad key, usually a parameter in the key that shouldn't be there (a request id, a timestamp too precise, a user id on a report that's identical for everyone), so every request mints a fresh key and the cache never hits. You read the keys to find the accidental uniqueness. A high hit rate that suddenly craters at regular intervals is the fingerprint of a stampede: the hot entry expires, everyone misses at once, all recompute together.

One power move. Watch hit rate against replica load together. The payoff of the cache is replica reads avoided; when you can show hit rate up and replica scan volume down in the same window, you've proven the cache is doing the job the rollup shouldn't have to, most requests never touch even the precomputed table.

Its blind spot. Hit rate rewards serving something; it doesn't care if that something is stale past its contract. A cache with a too generous TTL shows a beautiful hit rate while serving numbers older than anyone agreed to. Hit rate is an efficiency meter, not a freshness meter, cross check it against your stated TTL and staleness tolerance. See Caching for stampede control in depth.

Reconciliation query, the correctness backstop.

What it is. A query you run against the raw source for a bounded, known period, whose result you compare to what the rollup or cache reports for that same period. It's less a product than a discipline: the ground truth check that catches the failures every other instrument is blind to.

How a staff engineer actually uses it. You keep a canned reconciliation for each important metric, "sum the raw order facts for last Tuesday and compare to daily revenue by product for last Tuesday", and run it after anything that could have corrupted the aggregate: a restatement, a late data backfill, a failed and retried incremental merge, or simply a number someone swears is wrong. A mismatch localizes the bug to the aggregation layer instantly; a match exonerates it and sends you looking at the query or the cache.

One power move. Run reconciliation automatically for a rolling recent window and alert on drift. Then double counting from a non idempotent merge (Rung 6's classic) surfaces as a small, growing discrepancy the day it starts, not three quarters later when finance notices revenue doesn't tie out.

Its blind spot. It only checks what you thought to reconcile, over the window you chose. A metric no one wrote a check for can drift indefinitely, and a bug that only touches data older than your rolling window hides behind it. Reconciliation is only as good as its coverage.

Choosing under pressure, which tool first.

"Checkout just got slow and I don't know why." Active query view first, look for a long running statement on the primary; that's the report in the wrong place smoking gun. If nothing's obviously long but latency is up, pivot immediately to the connection pool metric: this is the quiet killer case where the box has capacity but no free connections. Only once you've named the offender do you think about the fix.

"This dashboard number looks wrong." Replication lag first, the cheapest explanation is that the replica is behind and the number is stale by design, not wrong. If lag is fine, run the reconciliation query for the period in question: it tells you in one shot whether the aggregation layer or the query is at fault. Don't touch EXPLAIN here, the query being slow is a different problem from the number being wrong.

"This report is too slow (but not hurting anyone else)." first, read the plan to route yourself to the right rung: index, denormalize, or roll up. This is pure optimization, so you have the luxury of diagnosis before action. Isolation isn't the issue; shape and precomputation are.

"A popular dashboard periodically spikes the replica." Cache hit rate and keys first, a rhythmic spike on a cached dashboard is a stampede signature (synchronized expiry) or a bad key signature (never caching at all). The keys tell you which, and single flight or staggered TTLs is the fix.

Setup that pays rent.

The staff move is that the incident is not the time to add logging. By the time checkout is timing out, you cannot go back and instrument what already happened. So you wire these in while it's calm:
Route reporting to a replica from day one, with its own connection pool. The single highest leverage setup step. It converts the entire class of "report took down checkout" incidents from possible to structurally impossible, analytics and transactions can't fight over resources they no longer share (Rung 3).
Put replica lag and rollup watermark to now on a standing freshness dashboard. Make staleness visible before anyone asks. This is the Rung 10 discipline, analytics as a product with a stated freshness SLA, and it pre empts most "the numbers are wrong" fire drills by turning secret staleness into a published contract.
Turn on the slow query log with a threshold set to your pain point. So the reports that finished before you looked at the active query view still leave fingerprints. This log becomes your prioritized backlog of what to denormalize, roll up, or cache next.
Instrument rollup jobs to record duration, rows, and watermark every run, and alert on the watermark to now gap, not just on failure. A job that succeeds while falling behind is the failure mode that hides best; only this instrument catches it early (Rungs 5, 6).
Ship result caches with keys designed and hit rate emitted from the start, plus stampede protection built in, not bolted on. Single flight or stale while revalidate at birth means the thundering herd (Rung 7) never gets its first chance to hammer the replica.
Keep a canned reconciliation per important metric and run a rolling window version automatically. So the day an incremental merge starts double counting, a small drift alert fires, instead of finance discovering months of inflated revenue that no longer ties out (Rung 6).

Configure these six and most of this domain's incidents either can't happen or announce themselves early. That's the difference between debugging analytics load and merely surviving it.

See also.
Debugging at Staff Level, the playbook for when these instruments show something wrong.
Concepts ladder, the ten rungs these tools serve.
Query Optimization, reading EXPLAIN plans and diagnosing the slow scan itself.
Caching, result caches, TTLs, and stampede control in depth.
Backend Performance, connection pools and the cost of contention.


Part 17. Dictionary.

Reporting & Analytics Backend, Dictionary.

additive measure, A number that can be correctly summed across any dimension (revenue, order count, units sold). Additive measures are safe to pre aggregate and roll up, which is what makes rollup tables work at all.

aggregation query, A query that collapses many rows into fewer summary rows (SUM, COUNT, AVG, GROUP BY). These are the expensive end of the query spectrum because they typically scan large row ranges instead of hitting an index on a single key.

append only log, A data structure (or storage pattern) where new records are only ever added, never updated or deleted in place. Event streams are usually built on an append only log because it makes replay, auditing, and incremental processing straightforward.

backfill, Reprocessing historical data to populate or correct an aggregate, table, or pipeline stage after the fact, e.g., after fixing a bug in the aggregation logic or adding a new metric that needs history. Backfills are often the riskiest operation in a reporting system because they can be slow, resource intensive, and easy to run twice by accident.

blast radius, How much of the system is affected if a given piece of work goes wrong or gets too expensive. A slow dashboard query run directly against the primary OLTP database has a large blast radius (it can degrade checkout); the same query against a read replica has a small one.

build vs buy, The decision of whether to build your own pipeline/warehouse/BI tooling or adopt an existing product (Snowflake, BigQuery, Looker, etc.). For reporting backends this is usually a question of scale and team size: hand rolled rollup tables are fine early; past a certain volume or query complexity, buying a warehouse is cheaper than maintaining bespoke aggregation code.

cache invalidation, The act of marking a cached result as no longer valid, either explicitly (on write) or implicitly (via TTL expiry). Getting this wrong is one of the two canonically hard problems in computer science, and reporting systems usually sidestep it by favoring TTL based staleness over exact invalidation.

cache stampede (thundering herd), What happens when a popular cached report expires and many concurrent requests all miss the cache at once, each re running the same expensive query simultaneously and overwhelming the backend. Solved with single flight locking or serve stale while revalidate.

CQRS (Command Query Responsibility Segregation), An architectural pattern that splits the write path (commands, which mutate state) from the read path (queries, which only read) into separate models, sometimes separate stores entirely. Reporting systems are a natural application of CQRS: writes go to the normalized OLTP schema, reads come from a separately shaped, denormalized read model.

columnar storage, A storage layout that groups values by column rather than by row, so a query that touches 3 of 50 columns only reads those 3 columns' data. This makes large scans and aggregations fast, at the cost of slow single row lookups and updates, the opposite tradeoff from row oriented storage. Warehouses (Redshift, BigQuery, Snowflake) are columnar.

connection pool exhaustion, A failure mode where all available database connections are in use (often held by slow analytical queries) so new requests, including simple, fast transactional ones like "place order", have nowhere to go and start timing out. This is the concrete mechanism by which a dashboard query can take down checkout.

dashboard query, A query issued on behalf of a reporting UI, typically an aggregation over a wide time range or many rows, run on demand or on a refresh interval. The problem class this whole guide exists to solve: dashboard queries are shaped very differently from the point lookups an OLTP database is tuned for.

data pipeline, The sequence of steps that moves data from source systems (application databases, event streams) through transformation (aggregation, cleaning, joining) into a form ready for reporting. Can be as simple as a nightly cron job populating a summary table, or as complex as a multi stage ETL/ELT system feeding a warehouse.

data warehouse, A database system built specifically for analytical workloads: columnar storage, MPP execution, and query optimizers tuned for large scans and joins rather than point lookups. The destination you graduate to when rollup tables and read replicas on your OLTP database stop being enough (see data engineering warehousing dictionary).

denormalization, Deliberately duplicating or pre combining data (rather than keeping it normalized into separate tables joined at query time) so reads don't need expensive joins. The core technique behind read models, rollup tables, and materialized views.

eventual consistency, A guarantee that replicas will converge to the same state given enough time with no new writes, but may disagree at any given instant. Read replicas used for reporting are eventually consistent with the primary, a report can lag reality by seconds or minutes.

event stream, A continuous, ordered sequence of discrete event records (e.g., "order placed," "user signed up") published as they happen, typically consumed by one or more downstream processors. The raw input to event driven analytics and metrics pipelines.

event driven analytics, An approach where analytics are derived by consuming a stream of events (rather than querying application tables directly), letting the reporting side stay decoupled from the OLTP schema and scale independently.

fact table, In a star schema, the central table holding one row per measured event (a sale, a page view, a signup) plus foreign keys to dimension tables and additive measures to aggregate. Fact tables are usually large, append heavy, and the primary target of aggregation queries.

freshness SLA, An explicit commitment to how stale reporting data is allowed to be (e.g., "dashboards reflect data no more than 15 minutes old"). Making this explicit is what lets you choose cheaply between real time queries, cached results, and scheduled batch refreshes instead of guessing.

full table scan, A query execution plan that reads every row in a table because no index narrows the search, or because the query genuinely needs to touch most rows (as aggregations often do). Fine on a warehouse or read replica sized for it; dangerous on a live OLTP primary.

grain (granularity), The level of detail a single row in a fact or rollup table represents (e.g., "one row per order line item" vs. "one row per day per product"). Choosing the wrong grain for a rollup table is the most common reason it can't answer the questions dashboards actually ask.

high watermark, The cursor value (usually a timestamp or an incrementing ID) marking how far an incremental aggregation job has already processed. Each run only processes rows past the high watermark, then advances it, this is what makes incremental aggregation cheap instead of a full reprocess every time.

HyperLogLog, A probabilistic algorithm for estimating COUNT DISTINCT (e.g., unique visitors) using a small fixed amount of memory, trading a small, bounded error rate for the ability to compute and merge distinct counts across huge datasets cheaply, something exact COUNT DISTINCT can't do incrementally.

idempotent merge, Applying a batch of aggregated data to a summary table in a way that produces the same end result no matter how many times it's re run (e.g., "upsert by date+dimension key" instead of "always insert"). Essential for safe backfills and retryable pipeline jobs.

incremental aggregation, Updating a rollup/summary table by processing only new or changed data since the last run (tracked via a high watermark), rather than recomputing the whole aggregate from scratch. Makes scheduled refreshes fast enough to run frequently.

ingestion, The step of getting raw data (from application databases, event streams, or third party sources) into a pipeline or warehouse in the first place, before any transformation or aggregation happens.

late arriving data, Records that show up after the time window they logically belong to has already been aggregated (e.g., a mobile event queued offline and synced two days later). Left unhandled, it silently makes historical rollups permanently wrong; handling it requires restatement.

load isolation, Physically or logically separating workloads (e.g., transactional traffic vs. analytical queries) onto different resources, different databases, replicas, or connection pools, so that heavy load in one doesn't starve the other. The general strategy behind read replicas, rollup tables, and separate warehouses.

materialized view, A view whose result set is physically computed and stored (not recomputed on every read), then refreshed on some schedule or trigger. Gives view like query convenience with rollup table like read performance, at the cost of staleness between refreshes.

metrics table, A denormalized table specifically shaped to hold computed metric values (often keyed by metric name, dimension, and time bucket) rather than raw business entities, making it cheap and uniform for dashboards to query regardless of how the underlying metric was computed.

MPP (massively parallel processing), A database architecture that splits a query across many independent compute nodes working on their own slice of data in parallel, then combines results. What lets warehouses scan billions of rows in seconds; OLTP databases are typically single node and don't do this.

non additive measure, A number that cannot be correctly summed across a dimension without recomputing from raw data, averages, ratios, and distinct counts are the classic examples (you can't sum two daily averages to get the weekly average). These break naive rollup strategies and need special handling (weighted averages, HyperLogLog, storing the underlying additive components instead).

normalized schema, A schema designed to minimize data duplication by splitting information into related tables joined at query time (standard OLTP design, e.g., 3rd normal form). Great for write consistency, expensive for read heavy aggregation because every report needs multiple joins.

OLAP (Online Analytical Processing), Workloads and systems optimized for complex read queries over large volumes of data, aggregations, trends, cross cutting reports, usually tolerant of some staleness. What reporting and dashboards need.

OLTP (Online Transactional Processing), Workloads and systems optimized for many small, fast, concurrent read/write transactions that must be immediately consistent, placing an order, updating a cart. What your application's primary database is built and tuned for; the thing you must not let reporting queries choke.

point lookup, A query that fetches one row (or a small, index backed set of rows) by key, "get order number 4521." Cheap, fast, and what OLTP databases are optimized for; the opposite of an aggregation query.

pre aggregation, Computing summary values ahead of time (on a schedule or incrementally) rather than at query time, so a dashboard read is a cheap lookup against already summed numbers instead of a live scan and sum. The umbrella strategy behind rollup tables, summary tables, and materialized views.

pre join, Combining data from multiple normalized tables into a single denormalized table ahead of time, so reporting queries don't have to perform the join live. A specific denormalization technique that removes join cost from the read path.

primary (leader), The single database instance that accepts writes in a replicated setup; replicas copy from it. All transactional writes go here, it's the resource you're protecting when you route reporting reads elsewhere.

query contention, Multiple queries competing for the same limited resources (CPU, I/O, locks, connections) such that they slow each other down. The root cause of "the dashboard query made checkout slow", both were fighting over the same primary database.

read model, The denormalized, read optimized representation of data that a reporting/query path reads from, as distinguished from the write model. Central to CQRS.

read replica, A copy of the primary database that receives a continuous stream of changes and serves read only queries, isolating that read load from the primary. The first and cheapest tool for keeping dashboard queries from starving checkout, at the cost of replication lag.

read your writes, A consistency guarantee that a user who just wrote data will see that write reflected in their own subsequent reads. Easy to violate accidentally when reporting reads go to a lagging replica right after a write, the classic "I just placed the order, why doesn't the dashboard show it" bug.

replication lag, The delay between a write landing on the primary and that write becoming visible on a replica. Directly determines how stale a read replica backed report can be, and is the concrete cost of the eventual consistency tradeoff.

restatement, Recomputing and overwriting previously published aggregate values because the underlying data changed (late arriving data, a bug fix, a returned order). Requires idempotent merge logic so restating doesn't double count or corrupt the rollup.

result cache, Storing the output of an expensive query (not the underlying data) keyed by the query's parameters, so identical or near identical requests can be served without recomputing. The cheapest lever for a dashboard that's hit repeatedly with the same filters.

row oriented storage, A storage layout that keeps all columns of a single row physically together, optimized for fetching or writing whole records at once. What OLTP databases typically use, great for point lookups and transactional writes, poor for scanning one column across millions of rows.

rollup table, A table storing data pre aggregated at a coarser grain than the source (e.g., daily per product totals instead of every order line). The concrete implementation of pre aggregation; usually populated by scheduled refresh or incremental aggregation.

scheduled refresh, Running an aggregation or materialized view update on a fixed cadence (every 5 minutes, nightly) rather than on every write or every read. The simplest way to keep rollup tables current, trading immediacy for predictable, bounded load.

semantic layer, A layer that defines business metrics and dimensions once (e.g., "revenue," "active user") in a central, governed place, so every report and tool computes them the same way instead of every analyst writing slightly different SQL. Usually introduced once you've moved to a real warehouse and have more than one reporting consumer.

serve stale while revalidate, A caching strategy where an expired cache entry is still served immediately while a background request refreshes it, so users never wait on the slow recompute. Avoids the latency spike a strict cache miss would cause.

single flight, A concurrency pattern where, if multiple requests ask for the same not yet cached result at the same time, only one actually executes the expensive work while the others wait for and share its result. The standard fix for cache stampede.

staleness tolerance, How out of date a piece of reporting data is allowed to be before it's a problem, as defined by the business need (a CEO dashboard might tolerate 15 minutes; a live inventory count might not). The input that determines which technique, read replica, cache TTL, scheduled refresh, is appropriate.

star schema, A warehouse modeling pattern with a central fact table connected to surrounding dimension tables (time, product, customer), named for the shape of the resulting entity diagram. The standard schema style once you've moved to a real warehouse.

summary table, A denormalized table holding pre computed aggregate values for fast reporting reads; used largely interchangeably with rollup table, sometimes distinguished as broader/less rigidly time bucketed.

transactional workload, See OLTP; a workload defined by many small reads/writes needing strict immediate consistency, as opposed to an analytical workload.

analytical workload, See OLAP; a workload defined by large, complex reads that tolerate staleness in exchange for scanning lots of data efficiently.

TTL (time to live), The duration a cached value is considered valid before it must be refreshed or discarded. The primary lever for balancing dashboard freshness against load on the underlying data source.

view, A saved query that is re executed against live data every time it's read, no data is stored. Contrast with materialized view, which stores the computed result. Views add no performance benefit on their own; they're a naming/reuse convenience.

write model, The normalized, transactionally consistent representation of data that the application writes to, as distinguished from the read model. Central to CQRS.
