# When to Adopt a Warehouse
> The replica-rollup-cache stack you built is a set of point fixes, not a platform — know the signals that tell you it's run out of road.

**Tier:** 9/10 - When to adopt a warehouse | **Lesson handle:** `when-to-adopt-a-warehouse`

## Intuition

Every lesson before this one gave you a tool for one symptom. Reporting queries hammering the primary? Point them at a replica. One dashboard slow? Give it a rollup table. Many viewers hitting the same report? Cache it. Each fix works, in isolation, for the query it was built for.

The problem shows up when the *next* question arrives. Someone in sales ops wants signups broken down by acquisition channel and by the marketing campaign stored in a completely different system. Someone in finance wants a number that requires joining orders, refunds, and a CSV of manual adjustments nobody automated. Someone in product wants to slice retention by a dimension you didn't rollup for, because nobody could have predicted they'd ask that question a year ago.

You don't have a reporting problem anymore. You have an *analysis* problem, and rollup tables can't solve it because a rollup table only answers the question it was built to answer. This lesson is about recognizing that shift — the point where "add another rollup" stops being the fix and "stand up a warehouse" starts being the fix — and about not making that jump before you actually need to.

## What's actually happening

Everything you've built so far — replicas, rollups, materialized views, caches, an event pipeline — is what you might call a *homegrown OLAP layer*. It's real, and for a long time it's genuinely sufficient. But it has a structural ceiling, and the ceiling isn't about performance. It's about the fact that every piece of it is built to answer *known* questions.

A rollup table has a grain: it's daily revenue by product, or hourly signups by region. That grain is a decision someone made in advance about what question matters. When a new question needs a different grain, or a dimension that was never captured, or a join against data the rollup never touched, the rollup can't help you — you write a new one. Do that enough times and you have a pile of overlapping, slightly-inconsistent rollup tables, each hand-built for one dashboard, each maintained by whoever built it, each with its own subtly different definition of "active user" or "revenue."

That's the first signal: **clashing rollups**. Two dashboards report different numbers for what should be the same metric, because they were built by different people at different times against different rollup logic, and nobody can tell you which one is "right" without reading both queries line by line.

The second signal is **ad-hoc, exploratory questions** — not "show me this dashboard" but "let me poke around and see what's true." A warehouse with a real SQL surface over normalized-ish data lets an analyst write a new query in ten minutes. A rollup-table world means every new question is a data-engineering ticket: someone has to design the grain, backfill history, write the incremental job, test it, ship it. If your org's answer to "can we slice X by Y" is consistently "give us two weeks," that's the pipeline telling you it isn't built for questions, only for answers you already scripted.

The third signal is **cross-source joins**. Your OLTP database has orders and users. It does not have marketing spend from your ad platforms, support ticket volume from your helpdesk tool, or the CSV your finance team uses for manual journal entries. As long as reporting only needs your app's own database, replicas and rollups suffice — they're all rollups *of the same source*. The moment leadership wants "cost per acquisition by channel," you need marketing spend and signups in the same query engine, and your OLTP-adjacent stack has no home for third-party data. A warehouse is explicitly built to be a landing zone for many sources at once.

The fourth signal is **volume** — but it's the weakest and most overused of the four, so hold it loosely. If your event pipeline (Lesson 8) is producing tens or hundreds of millions of rows a day, straight per-row scans over a Postgres replica start to strain even with good indexing and rollups, and a columnar/MPP engine's compression and vectorized scans genuinely change what's tractable. But volume alone, without the other three signals, is often solved more cheaply by a better rollup or a bigger replica than by an entire warehouse migration. Don't reach for a warehouse because a number got big; reach for it because the *shape* of the problem changed.

Put together, the decision isn't "are we in pain," it's "is the pain about maintaining more rollups, or is it about the rollup model itself being the wrong tool." If you can imagine solving next quarter's ask with one more rollup table, you probably don't need a warehouse yet. If you can't — if the ask is inherently about combining sources, answering unscripted questions, or reconciling conflicting definitions of the same metric — a warehouse is solving a problem rollups structurally cannot.

```mermaid
flowchart TD
    A[New reporting need arrives] --> B{Can one more rollup<br/>or a cache tweak answer it?}
    B -->|Yes, known grain,<br/>single source| C[Add a rollup / materialized view]
    B -->|No| D{Is it ad-hoc exploration,<br/>not a fixed dashboard?}
    D -->|Yes| E[Warehouse signal: query flexibility]
    D -->|No| F{Does it need data from<br/>outside your OLTP DB?}
    F -->|Yes| G[Warehouse signal: cross-source joins]
    F -->|No| H{Do two rollups already<br/>disagree on this metric?}
    H -->|Yes| I[Warehouse signal: clashing definitions]
    H -->|No| J{Is per-row volume overwhelming<br/>replicas + rollups even after tuning?}
    J -->|Yes| K[Warehouse signal: volume]
    J -->|No| C
```
**One clean "yes, but a rollup would do" answer means stay; a "no" that lands on flexibility, cross-source, clashing metrics, or true volume is a warehouse signal — and any one of the first three is usually enough on its own.**

> **Common misconception:** "We have a lot of data, so we need a warehouse." Volume is the least reliable signal of the four. Postgres with good rollups and a well-tuned replica can comfortably serve billions of rows of *pre-aggregated* history — the rollup shrinks the scan regardless of how much raw data feeds it. What actually forces a warehouse is the *shape* of demand: ad-hoc questions, cross-source joins, and metric definitions that keep colliding. A team with modest data volume but constant new analytical questions needs a warehouse sooner than a team with huge volume but one stable dashboard.

## The workflow (copy this)

This isn't a "run these commands" workflow — it's a decision-and-transition process. Use it as a checklist when someone says "should we get a warehouse."

1. **Inventory your current rollups and dashboards.** List every rollup table / materialized view in production and what question each answers. This alone often surfaces clashing definitions you didn't know about.
2. **Log every "can we slice by X" request for a month**, whether or not you built it. Tag each one: was it answerable by an existing rollup, a quick new rollup, or genuinely not (needed a new source / new grain / true ad-hoc exploration)?
3. **Score against the four signals** — clashing rollups, ad-hoc/exploratory demand, cross-source joins, volume beyond what tuned rollups handle. If two or more show up repeatedly in step 2's log, that's your answer, independent of how much data you have.
4. **If the answer is "not yet,"** invest in fixing what you have: consolidate duplicate rollups into one shared definition, document metric definitions, add the one rollup grain analysts keep re-deriving by hand. This is cheaper than a warehouse and buys real runway.
5. **If the answer is "yes,"** don't rip out the OLTP-adjacent stack — extend it. Your event/metrics pipeline (Lesson 8) already produces an append-only stream; that's your natural feed into a warehouse's ingestion layer. Your rollup logic becomes a starting point for warehouse-side transformation models, not throwaway work.
6. **Migrate incrementally, dashboard by dashboard**, keeping the OLTP replica path serving what it already serves well (near-real-time, single-source, known-shape reads) while new ad-hoc and cross-source needs move to the warehouse. Don't do a big-bang cutover — run both, prove the warehouse's numbers reconcile with the old rollups, then sunset the redundant rollup.
7. **Cross-link to the warehousing guide** (`data-engineering-warehousing`) for the actual mechanics of picking and operating a columnar/MPP engine — ELT tooling, schema modeling (star schema, dbt-style transforms), cost management. This lesson stops at the decision to graduate; that guide picks up the "how."

## Produce the artifact

Write a one-page **"Warehouse Readiness Memo"** — a real decision document, not a diagram. Structure:

- **Current stack summary**: what replicas, rollups, materialized views, and caches exist today, and what each serves.
- **Signal scorecard**: a short table scoring your org 0-3 on each of the four signals (clashing rollups, ad-hoc demand, cross-source joins, volume-beyond-tuning), with one concrete example per signal that scored above 0.
- **Recommendation**: "stay" (with the one or two rollup/consolidation investments that buy the most runway) or "graduate" (with which dashboards/questions move first and why those, specifically — usually the ones already scoring highest on cross-source or ad-hoc).
- **Non-negotiable**: state explicitly what does *not* move — which reads stay on the OLTP-adjacent path because they're low-latency, single-source, and already well served (e.g., "order status for the customer-facing order page stays on the read replica; it is not an analytics query and never needs a warehouse").

The point of writing this down is that "should we get a warehouse" is a recurring question that gets re-litigated every time someone hits a wall, and a memo with a scored rationale ends that argument faster than a Slack thread.

## Pitfalls

- **Reaching for a warehouse to fix a modeling problem.** If your rollups are clashing because nobody agreed on what "active user" means, a warehouse doesn't fix that — you'll just get clashing warehouse tables instead. Fix the definition first; the storage engine was never the disagreement.
- **Treating warehouse adoption as a rip-and-replace.** The event pipeline, the rollup logic, the metric definitions you already built are inputs to the warehouse, not competitors to it. Teams that scrap everything and start over lose a year re-deriving business logic that already existed.
- **Adopting a warehouse before anyone asks ad-hoc questions.** If every report on your roadmap is a known, fixed-grain dashboard, a warehouse buys you flexibility nobody is using yet, at the cost of a new system to operate, a new query language/dialect to learn, and a new pipeline to keep fed and monitored. Premature warehouses become expensive, under-loved infrastructure.
- **Ignoring that a warehouse still needs freshness decisions.** People sometimes expect "warehouse" to mean "instantly fresh." Most warehouse loads are batch or micro-batch, same as your rollups. If a use case genuinely needs sub-second freshness, that's still a job for the live replica or a cache, not the warehouse — the warehouse doesn't replace every other layer, it adds one more with its own freshness profile (see Lesson 10).
- **Letting the warehouse become a second source of truth for metrics that already have an owner.** If revenue is defined one way in your billing rollup, migrate that definition into the warehouse deliberately — don't let an analyst re-derive "revenue" from raw warehouse tables with slightly different filters and now have three answers instead of two.
- **Underestimating the operational cost.** A warehouse is a new system with its own uptime, cost model, access control, and query governance. "We'll just point BI tools at it" undersells the work of keeping ingestion running, catching schema drift from sources, and managing who can run a query that scans a year of data.

## Terms used

- **OLAP (online analytical processing)** — workload type built for large aggregating scans, as introduced in Lesson 2; a warehouse is a purpose-built OLAP engine.
- **Columnar storage** — storing data by column rather than row, so aggregating scans over a few columns of a huge table avoid reading unused columns; core to why warehouses are fast at exactly what rollups optimize away.
- **MPP (massively parallel processing)** — an architecture that splits a query across many nodes/workers running in parallel, letting a warehouse scan huge datasets in a reasonable time.
- **ELT (extract, load, transform)** — the common warehouse-era pattern of loading raw data first and transforming it inside the warehouse with SQL/dbt-style models, versus the older ETL pattern of transforming before loading.
- **Star schema** — a warehouse-side modeling pattern (fact tables + dimension tables) commonly used to organize warehouse data for analytical queries; covered in depth in the warehousing guide.
- **Grain** — the level of detail a table represents (e.g., "one row per order per day"); a recurring concept from Lesson 5, central to why rollups can't answer questions at a different grain.
- **Source of truth (for a metric)** — the single authoritative definition and computation path for a business metric, so different dashboards don't silently disagree.

## Going deeper

- The mechanics of actually running a warehouse — engine choice, ELT tooling, schema modeling, cost/performance tuning, and how the event pipeline from Lesson 8 becomes a warehouse ingestion source — are covered in the companion guide `data-engineering-warehousing`. Treat that guide as the "how" to this lesson's "when."
- Revisit Lesson 6 (incremental aggregation) and Lesson 8 (event pipelines) before migrating: the append-only event stream and the additive/non-additive measure distinctions you built there carry over directly into warehouse transformation models — they're not thrown away, they're relocated.
- If you're the one making this call, it's worth explicitly separating "we have a data volume problem" from "we have a data variety/flexibility problem" in your own head before you read vendor marketing, most of which is written to make every problem look like the one their product solves.

## Check yourself

<details>
<summary>1. A team has one dashboard, refreshed nightly, showing daily revenue. The underlying rollup table has grown to two billion rows over several years and queries are still fast. Do they need a warehouse? Why or why not?</summary>

No — this is exactly the "volume alone isn't the signal" trap. A single, stable, known-grain dashboard served by a rollup that's still performing fine has no clashing definitions, no ad-hoc demand, and no cross-source need. Row count alone doesn't force a warehouse; a well-tuned rollup can serve enormous history because it's pre-aggregated.
</details>

<details>
<summary>2. Marketing wants "revenue per dollar of ad spend by campaign." Your billing rollup has revenue by day. Your ad platforms have spend by campaign in a separate tool. What does this request tell you, and what's the wrong response?</summary>

This is a cross-source join signal — the question can't be answered by any rollup of your OLTP data alone because ad spend never lived there. The wrong response is building a one-off rollup that manually pastes in a marketing CSV each week; that's a warehouse's job (landing multiple sources) disguised as a rollup, and it will keep needing hand-maintenance every time the CSV format or campaign list changes.
</details>

<details>
<summary>3. Why can't you just add "one more rollup" every time a clashing-metric problem shows up?</summary>

Because clashing rollups aren't a rollup-coverage problem, they're a definition-governance problem. Adding another rollup adds a third (or fourth) definition of the metric rather than resolving which one is correct. The fix is agreeing on and centralizing the metric's definition — which a warehouse with a governed transformation layer (e.g., dbt-style models) can help enforce, but only if the definition work happens first.
</details>

<details>
<summary>4. What's the risk of adopting a warehouse before any team asks ad-hoc questions?</summary>

You take on the operational cost of a new system — ingestion pipelines, access control, query governance, uptime, cost management — to buy flexibility nobody is using. All your dashboards remain known-grain and fixed, so the rollup stack was already sufficient; the warehouse becomes expensive infrastructure with no one exercising the capability it was built for.
</details>

<details>
<summary>5. Does adopting a warehouse mean retiring the read replica and rollup tables?</summary>

No. Low-latency, single-source, known-shape reads (e.g., a customer-facing order-status page) are still better served by the OLTP-adjacent path — replica or rollup — than by a warehouse, which is typically batch/micro-batch and not built for that access pattern. The warehouse is an additional layer for ad-hoc, cross-source, and flexible analytical demand, not a wholesale replacement (Lesson 10 covers choosing the right layer per need).
</details>

## TL;DR

- Rollups, replicas, and caches solve *known* questions well; they structurally cannot solve *unscripted* ones — that gap is what forces a warehouse, not raw data size.
- Four signals to watch: **clashing rollups** (same metric, different numbers), **ad-hoc/exploratory demand** (new questions need weeks of engineering, not minutes of SQL), **cross-source joins** (data outside your OLTP database), and **volume beyond what tuned rollups can absorb** — the weakest signal alone, strong combined with the others.
- Volume by itself is a poor reason to adopt a warehouse; well-designed rollups scale to huge row counts because they're pre-aggregated.
- Don't rip out the existing stack — your event pipeline (Lesson 8) becomes the warehouse's ingestion source, and your rollup logic becomes a starting point for warehouse-side transformation models.
- Migrate incrementally, dashboard by dashboard, proving warehouse numbers reconcile with existing rollups before sunsetting them.
- Fix definition/governance problems before reaching for a warehouse — a warehouse won't resolve disagreement about what "active user" means, it'll just host a third definition.
- Low-latency, single-source, known-shape reads stay on the replica/rollup path even after a warehouse exists; a warehouse adds a layer, it doesn't replace every other one.
- Produce a scored "Warehouse Readiness Memo," not a gut call, so the decision to stay or graduate is legible and revisitable.
- For the mechanics of running the warehouse itself, continue to `data-engineering-warehousing`.
