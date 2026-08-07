# The analytics backend as a system
> Nine tools become one instrument: pick each layer by freshness, cost, flexibility, and isolation — then run the whole thing as a product with an SLA.

**Tier:** 10/10 - The analytics backend as a system | **Lesson handle:** `analytics-backend-as-a-system`

## Intuition

You've spent nine lessons acquiring tools one at a time: a replica here, a rollup table there, a cache in front of the dashboard, an event stream feeding it all. Each one solved the problem in front of you at the time. This lesson is about the moment you stop reaching for tools one at a time and start designing a *system* — because the tools interact, they compete for the same engineering budget, and a pile of point solutions bolted on in the order problems appeared is not the same thing as an architecture.

Think of it like furnishing a house room by room over five years versus hiring an architect up front. Both end up with furniture in every room. Only one of them has hallways that connect sensibly, plumbing that doesn't require tearing out a wall, and a story you can explain to a new roommate in two minutes. The individual pieces (replica, rollup, cache, stream) are the furniture. This lesson is the floor plan.

The floor plan has an axis system: every reporting need you'll ever be asked to serve can be placed on four axes — **how fresh does this need to be**, **how much are we willing to spend to serve it**, **how flexible does the query need to be**, and **how much load isolation from OLTP does it need**. Once you can place a request on those four axes, the right layer (or combination of layers) falls out almost mechanically. And once you're running multiple layers for real users, "it works on my machine" isn't the bar anymore — you need an SLA, an owner, and a story for what happens when a rollup job dies at 2am.

## What's actually happening

### The four axes

Every one of the tools from lessons 3-8 is a specific point in a four-dimensional tradeoff space. Naming the axes explicitly turns "which tool do I use" from a vibe into a lookup.

**Freshness** — how stale can the answer be before it stops being useful? A live operational dashboard a warehouse floor manager watches to decide whether to open another lane needs freshness measured in seconds. A monthly board deck needs freshness measured in days. Freshness requirements are almost always *specific to the question*, not to "reporting" as a category — conflating them is the single most common design error in this space.

**Cost** — cost has two components people conflate. *Compute cost* is what it costs to answer the question (a raw scan over years of rows versus a lookup in a pre-aggregated table). *Engineering cost* is what it costs to build and keep the layer that answers it (a materialized view refresh job is cheap to run but has an owner who gets paged; a cache is nearly free to build but bounded in what it can serve). A system design that only accounts for compute cost and ignores the standing engineering cost of maintaining five layers is a design that will collapse under its own operational weight.

**Query flexibility** — is this one fixed question asked over and over (today's revenue, this week's signups), or does someone need to slice-and-dice ad hoc ("show me revenue by referrer for users who churned within 30 days, filtered by three attributes nobody predicted")? Pre-aggregation (rollups, materialized views, denormalized read models) buys speed by committing to a *shape* of question in advance. The moment the shape changes, the pre-aggregate is either useless or needs a new one built. Ad hoc flexibility wants either a live replica with a real query engine behind it, or — past a certain point — a warehouse.

**Load isolation** — how much does this reporting workload risk hurting the transactional workload if left unmanaged? A once-a-day rollup job is isolated by construction if it runs against a replica during a low-traffic window. A dashboard hitting the primary directly with an uncapped ad hoc query has zero isolation and is exactly the CEO-dashboard-takes-down-checkout scenario from lesson 1.

### Placing tools on the axes

Here's the ladder's toolkit placed against the four axes, as a decision aid rather than a rulebook:

| Layer | Freshness | Compute cost per query | Query flexibility | Load isolation | Engineering cost to maintain |
|---|---|---|---|---|---|
| Read replica (raw query) | Seconds-minutes (lag) | High — still a full scan | High — any query the primary could answer | High (separate hardware) | Low — mostly ops, no new logic |
| Denormalized read model | Depends on refresh strategy | Low — one flat scan | Low — shaped for known access patterns | High if built off replica/stream | Medium — write-time upkeep |
| Rollup table / materialized view | Depends on refresh cadence | Very low — precomputed | Very low — fixed grain and dimensions | High — refresh is decoupled from serving | Medium-high — refresh logic, idempotency, late data |
| Cached report result | As stale as the TTL | Near-zero on hit | Whatever the underlying query supports | High on cache hits, none on miss/stampede | Low — TTL and key design |
| Event/metrics pipeline + rollups | Minutes typically, can be seconds | Low once landed and rolled up | Medium — new metrics need new pipeline/rollup work | Very high — decoupled from OLTP entirely | High — pipeline is new infrastructure |
| Warehouse | Batch (hours) unless investing in streaming ingestion | Low per query, engine is built for scans | Very high — this is its whole purpose | Very high — completely separate system | High — new platform, new skills, new cost model |

> **Common misconception:** "We need real-time" is usually a preference stated as a requirement. Ask what decision the freshness actually gates. If a human looks at the dashboard once a day, five-minute-old data is real-time to them. Chasing seconds-level freshness for a report nobody checks more than once a day burns engineering cost on an axis nobody needed moved.

### One question, one placement

Take a single request — "show conversion rate by acquisition channel, last 30 days, filterable by campaign" — and walk it through the axes:

- Freshness: it's used for weekly planning meetings → hours is fine.
- Cost: compute cost of a full scan over 30 days of events is real but not extreme; engineering cost should stay low, this isn't the company's most-hit report.
- Flexibility: filterable by campaign means the query shape isn't fully fixed — some flexibility is needed, but the dimension set (channel, campaign, date) is bounded.
- Isolation: this must never be able to touch primary-affecting resources, because it will get hit before a Monday planning meeting by five people refreshing the page.

That placement rules things out fast: a raw hit on a replica satisfies isolation and freshness but is wasteful on cost given it's asked repeatedly with the same shape. A single rollup table keyed by (date, channel, campaign) with additive counts, refreshed hourly, sitting behind a short cache, satisfies every axis cheaply. You didn't need a warehouse, and you didn't need sub-second freshness. You needed to actually answer the four questions instead of defaulting to "add a cache" because that's the tool you reached for last time.

### Layering is normal — the point is intentional layering

A mature analytics backend of the kind covered in this ladder typically looks like several of these layers stacked, not one chosen:

```mermaid
flowchart TD
    OLTP[(OLTP primary)] -->|logical/physical replication| Replica[(Read replica)]
    OLTP -->|domain events| Stream[Event stream]
    Replica -->|incremental refresh, watermark| Rollup[(Rollup tables / mat. views)]
    Stream -->|incremental refresh, watermark| Rollup
    Rollup --> Cache[Cached report results]
    Replica -->|ad hoc queries, bounded| AdHoc[Analyst ad hoc access]
    Cache --> Dash[Dashboards / reports]
    Rollup -.->|volume, ad hoc, cross-source signals| Warehouse[(Warehouse)]
```

**No single arrow in this diagram is optional dogma — each one exists because a specific axis demanded it, and a smaller system that skips arrows it doesn't need is the better system.**

The diagram is not a checklist to build all of. It's a map of *where each piece would go if it's needed*. A ten-person startup's analytics backend might legitimately be just "replica + one rollup table + a cache" — three of those seven nodes — and that's the correct amount of system for the load and the number of questions being asked. Adding the other four nodes because a blog post said mature companies have them is the opposite of the discipline this lesson teaches.

### Running it as a product, not a side effect

Once more than one person outside engineering depends on these numbers, the analytics backend has users, and users need an SLA — even an informal one — or you'll find out about failures from a Slack message asking why yesterday's dashboard shows zero.

An analytics SLA has the same shape as any other service SLA, just measured in different units:

- **Freshness SLA**: "the daily rollup is complete by 6am UTC" — not "the rollup runs every night," which says nothing about whether it *finished*.
- **Correctness SLA**: "revenue in the rollup matches the OLTP source of truth within X% once late data settles" — acknowledging that incremental aggregation (lesson 6) can be provisionally wrong before restatement.
- **Availability SLA**: "the dashboard loads in under N seconds at P95" — which is really a statement about the cache and rollup layers doing their job, not the report page itself.
- **Ownership**: who gets paged when the rollup job fails, and what's the fallback (serve stale cached data with a visible "as of" timestamp, rather than a blank page or, worse, a query that falls through to a live scan of the primary).

```mermaid
sequenceDiagram
    participant Job as Rollup refresh job
    participant WM as Watermark store
    participant Roll as Rollup table
    participant Cache as Report cache
    participant Page as On-call
    participant User as Dashboard viewer

    Job->>WM: read last watermark
    Job->>Roll: incrementally merge rows since watermark
    alt refresh succeeds
        Job->>WM: advance watermark
        Job->>Cache: invalidate affected keys
        User->>Cache: request report
        Cache-->>User: fresh result (cache miss, recomputed)
    else refresh fails or times out
        Job->>Page: alert - staleness SLA at risk
        User->>Cache: request report
        Cache-->>User: last-known-good result + "as of" timestamp
    end
```

**A missed refresh should degrade to a labeled stale answer, not to an outage or a silent lie — that degradation path is itself part of the design, not an afterthought.**

The failure mode this prevents is the same one that started the whole ladder: a report and a transaction sharing fate. If the fallback for "rollup job is late" is "let the dashboard fall through to a live query against the primary," you have quietly reintroduced lesson 1's problem through the back door of your own failure handling. The SLA has to specify the degraded path, and the degraded path has to never touch the primary under load.

### When the system itself needs to change shape

The system isn't static. The signals from lesson 9 (clashing rollups, too many ad hoc questions, cross-source joins, volume) are really signals that the *current placement on the four axes* has stopped being achievable with the current toolkit — flexibility demand has outgrown what rollups and denormalized models can offer without linear growth in maintenance. Recognizing that is the same skill as the initial placement exercise, just applied over time instead of per-question. The analytics backend as a system includes the expectation that its own shape will need to be revisited, not a belief that today's stack is the final one.

## The workflow (copy this)

Use this whenever a new reporting need shows up, or when auditing an existing analytics stack that's grown without a plan:

1. **Write down the actual question**, not the requested dashboard. "Show me revenue" is not a question; "daily revenue by region, viewed by 8 people each morning, tolerant of yesterday's data" is.
2. **Place it on the four axes**: freshness, cost (compute + engineering), query flexibility, load isolation. Be honest, not aspirational — "real-time" and "arbitrary slice-and-dice" are the two most over-claimed requirements in this space.
3. **Match axes to the smallest sufficient layer**, using the table above as a starting point: replica alone for occasional flexible-but-isolated reads; denormalized read model for a known shape read often; rollup/materialized view for a fixed-grain number checked repeatedly; cache stacked on top of any of these when many viewers share the same params/time bucket; event pipeline only when the OLTP schema genuinely can't capture the behavior (clicks, funnel steps); warehouse only when the signals from lesson 9 are present, not preemptively.
4. **Define the SLA before shipping**: freshness target, correctness tolerance, availability target, and — critically — the degraded-mode behavior when a refresh job fails. Write down who owns the pager.
5. **Verify the degraded path never touches the primary**. Simulate the rollup job failing and confirm the dashboard serves a stale-but-labeled result, not a live query against OLTP.
6. **Re-run this workflow when the request changes shape**, not just when it's first built. A report that started as "daily, fixed grain" and grew ad hoc filters has silently changed its position on the flexibility axis and may need a different layer.

## Produce the artifact

Produce a one-page **analytics backend map** for your system (or a system you're designing). It has three parts:

1. A table, one row per report/dashboard currently served, with columns: Report name | Freshness need | Flexibility need | Current layer(s) serving it | Load isolation confirmed (yes/no).
2. The layer diagram (adapt the flowchart above) showing only the nodes you actually run, with arrows labeled by what triggers each transition (replication, scheduled refresh, cache TTL, event ingestion).
3. An SLA block per report: freshness target, correctness tolerance, availability target, owner, and degraded-mode behavior on failure.

The test of a good artifact: someone unfamiliar with the system should be able to read it and answer "if the CEO's dashboard rollup job dies at 3am, what happens to checkout, and what does the CEO see at 9am?" without asking you.

## Pitfalls

- **Reaching for the tool you used last time instead of re-running the axes.** A team that just built a great caching layer starts caching everything, including a report that actually needed a rollup because the underlying query itself is what's slow (cache just delays the pain to the first unlucky viewer after each TTL expiry).
- **Stating freshness requirements as universal ("we need real-time analytics") instead of per-report.** This inflates engineering cost across the board for reports where nobody would notice five-minute staleness.
- **Building every layer in the diagram because it looked complete in a blog post**, rather than building the smallest set of layers the current axes actually demand. More layers is more surface area to keep correct and more things that can silently drift out of sync with each other.
- **No SLA, so failures are discovered by executives instead of on-call.** A dashboard showing stale or wrong numbers with total silence is worse than one that's visibly down, because wrong numbers get used to make decisions.
- **Degraded-mode logic that falls through to the primary.** The entire point of the stack is load isolation; a fallback path that bypasses it under exactly the conditions (job failure, spike in traffic) when isolation matters most defeats the design.
- **Treating "when to adopt a warehouse" as a one-time decision instead of an ongoing check.** The signals from lesson 9 can reappear after a warehouse migration too, just at a different scale (a warehouse can also accumulate its own home-grown mess of ungoverned models).
- **No named owner for rollup/pipeline jobs.** "The dashboard" doesn't page anyone; a person or team does. If nobody owns the refresh job, nobody notices when the watermark stops advancing.

## Terms used

- **OLTP / OLAP** — see lesson 2; transactional versus analytical workload shapes.
- **Read replica** — see lesson 3; a copy of the primary serving reads with some replication lag.
- **Denormalized read model** — see lesson 4; pre-joined, flattened tables optimized for read speed over write simplicity.
- **Rollup table / materialized view** — see lesson 5; precomputed summary at a fixed grain.
- **Incremental aggregation, watermark, additive measure** — see lesson 6; refreshing rollups by folding in only new rows past a marker, and the distinction between measures that merge trivially (SUM, COUNT) and those that don't (COUNT DISTINCT, percentiles).
- **Cache stampede** — see lesson 7; many concurrent requests recomputing the same expired cache key at once.
- **Event/metrics pipeline** — see lesson 8; an append-only stream of things-that-happened, decoupled from the OLTP schema.
- **Warehouse** — see lesson 9; a columnar/MPP system built for arbitrary large scans and cross-source joins, cross-linked in [data-engineering-warehousing](../../data-engineering-warehousing/_index.md).
- **SLA (service-level agreement)** — a stated, owned commitment about freshness, correctness, and availability, with a defined degraded-mode behavior on failure.

## Going deeper

- Cross-link: [data-engineering-warehousing](../../data-engineering-warehousing/_index.md) for what happens once the analytics backend graduates past the point this ladder covers — full warehouse modeling, ELT pipelines, and the organizational shift from "engineering owns reporting" to "a data team owns a warehouse."
- Revisit lesson 1's framing (report and transaction fighting over CPU/IO/locks/connections) periodically against your actual system — it's the test every layer in this lesson's diagram exists to pass.
- When you're deciding between "add another rollup" and "start planning a warehouse migration," treat it explicitly as a rung-9 decision (signals: clashing rollups, ad hoc demand, cross-source joins, volume) rather than a vibe, and revisit the four axes from this lesson for the *specific* reports driving the pressure — sometimes only two or three reports actually need warehouse-grade flexibility, and the rest of the stack is fine as-is.

## Check yourself

1. A report needs to answer arbitrary ad hoc slice-and-dice questions from data across three source systems, asked a few times a week by analysts. Which axis values does this imply, and which layer(s) fit best?
2. Why is "we need real-time analytics" usually not itself a valid requirement, and what should you ask instead?
3. A rollup refresh job fails silently at 2am. Design the degraded-mode behavior for the dashboard it feeds, and explain why falling through to a live query on the primary is the wrong fallback.
4. Give an example of a report that started with low flexibility needs and grew ad hoc filtering demand over time. What does that growth mean for which layer should serve it?
5. What's the difference between compute cost and engineering cost as axes, and why does ignoring engineering cost lead to over-built analytics stacks?

<details><summary>Answers</summary>

1. Flexibility: high (arbitrary slicing, cross-source joins). Freshness: probably loose (few times a week, analyst use, not a live operational need). Isolation: needs to be high but doesn't need dedicated pre-aggregation. This is a warehouse-shaped need — pre-aggregation commits to a shape in advance and would fight the ad hoc, cross-source requirement; a replica alone can't join across separate source systems. This is exactly the lesson-9 signal set.

2. Because freshness requirements are per-question, not per-category — "real-time" as a blanket rule inflates engineering cost for reports nobody checks more than once a day. Ask instead: what decision does the freshness of this specific number gate, and how quickly does that decision get made after the data lands?

3. The dashboard should serve the last-known-good rollup result with a visible "as of <timestamp>" label, while paging the owner of the refresh job. Falling through to a live query on the primary reintroduces the exact failure this whole stack was built to prevent (a reporting query competing with OLTP under exactly the conditions — a failure spike — when isolation is most needed).

4. A report that started as "daily fixed-grain revenue number" and grew ad hoc campaign/channel filters has moved along the flexibility axis; a single fixed-grain rollup table can no longer serve it cleanly without becoming several rollups (one per filter combination) or being replaced by a more flexible layer (denormalized read model with broader dimensions, or a bounded ad hoc query path against a replica).

5. Compute cost is what it costs to answer one instance of the question (scan size, CPU). Engineering cost is the standing cost of building and operating the layer that answers it (refresh jobs, on-call, code to maintain). Ignoring engineering cost leads teams to add rollups, caches, and pipelines for reports where the compute cost was never actually a problem, leaving a stack with more moving parts than the load justifies.

</details>

## TL;DR

- Every reporting need sits on four axes: **freshness**, **cost** (compute + engineering), **query flexibility**, and **load isolation** — place the actual question on these axes before picking a tool.
- The ladder's tools (replica, denormalized model, rollup/materialized view, cache, event pipeline, warehouse) are points in that tradeoff space, not a checklist to all implement.
- Layering is normal; over-building because a diagram looked complete is not — build only the layers your current axes demand.
- "We need real-time" is usually an unexamined preference — ask what decision the freshness actually gates.
- Once real users depend on the numbers, the stack needs an **SLA**: freshness target, correctness tolerance, availability target, and a named owner.
- The most important SLA clause is the **degraded-mode behavior** on refresh failure — serve stale-but-labeled data, never fall through to a live query against the primary.
- Re-run the axis placement when a report's shape changes (e.g., fixed daily number grows ad hoc filters) — the right layer can change even if the report's name didn't.
- The decision to graduate to a warehouse (lesson 9) is itself a re-application of these same four axes at system scale, not a one-time milestone.
- A good system design is explainable in one page: which report, which axes, which layer, which SLA.
