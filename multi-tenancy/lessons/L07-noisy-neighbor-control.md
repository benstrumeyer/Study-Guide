# Noisy-Neighbor Control
> One tenant's traffic spike shouldn't be another tenant's outage — pool sharing needs fair-use enforcement, not just data isolation.

**Tier:** 7/10 - Noisy-Neighbor Control | **Lesson handle:** `noisy-neighbor-control`

## Intuition

Picture an apartment building. Every unit has its own locked door, its own mailbox, its own lease — that's data isolation, and you already have it from `tenant_id` scoping and RLS. But the building has one water heater, one electrical panel, and one parking lot shared by everyone. If unit 4B runs three dishwashers at once, unit 4C gets a cold shower. Nobody broke into 4C's apartment. Nobody read 4C's mail. The isolation held perfectly — and 4C is still furious, because the *shared capacity* wasn't isolated at all.

That's the noisy-neighbor problem. It lives one level below the data-isolation conversation you've been having for the last five lessons. Rows can't leak between tenants, but CPU cycles, connection-pool slots, disk I/O, cache memory, and queue throughput are all pooled resources with a finite ceiling — and by default, nothing stops one tenant from consuming all of it. A single customer running a bad batch job, a runaway analytics query, a bot scraping your API, or just being your biggest customer having their biggest day can silently degrade latency for every other tenant sharing that database, that cache, that worker fleet.

The uncomfortable part: this failure mode is *invisible in your isolation tests*. You can prove tenant A can never read tenant B's rows and still ship a system where tenant A can make tenant B's app unusable. Different failure, different lesson, same shared-pool reality that rungs 2-6 established.

## What's actually happening

Noisy-neighbor problems show up wherever tenants share a finite resource pool without per-tenant accounting. The classic list:

- **Database connections.** A connection pool has N slots. One tenant's slow queries hold connections open; other tenants queue and time out.
- **CPU / query planner time.** A tenant running a full-table scan on a shared table burns CPU that a co-located tenant's fast query needed.
- **Cache memory.** A shared Redis instance with no per-tenant memory limits lets one tenant's huge working set evict everyone else's hot keys.
- **Background job queues.** One tenant enqueues 500,000 jobs; every other tenant's job now waits behind that backlog (a "head-of-line blocking" problem).
- **API rate limits applied globally instead of per-tenant.** A single tenant's traffic burst exhausts a shared token bucket meant for the whole platform.
- **Search index load.** A tenant with a huge document set or expensive query pattern slows shared search infrastructure for everyone else on the same cluster.
- **Disk I/O / IOPS** on a shared volume, where one tenant's write-heavy workload steals I/O bandwidth from another's read-heavy one.

Every one of these is the *same shape* of problem: a shared, exhaustible resource, no per-tenant accounting of who's using how much of it, and no mechanism to cap or de-prioritize the tenant who's using more than their share. The fix is always some combination of four tools, and almost every real system ends up using all four in different places:

**1. Quotas** — a hard per-tenant ceiling on usage (max concurrent connections, max requests/minute, max queue depth, max storage). Quotas answer "how much is this tenant *allowed* to use," independent of what anyone else is doing.

**2. Fair scheduling** — when tenants compete for the same resource *right now*, the scheduler ensures no single tenant can starve the others. This is different from a quota: a tenant might be well under its quota and still be first in line for everything if the queue is naive FIFO with no fairness discipline. Fair scheduling answers "who goes next," not "how much is allowed total."

**3. Throttling / backpressure** — instead of a hard cutoff, degrade gracefully: slow a tenant down (429s with `Retry-After`, queued rather than rejected, lower priority) once they approach their share, rather than either serving them at full speed or refusing them outright.

**4. Tiering** — different service levels get different quotas and different scheduling priority by design. Your free tier and your enterprise tier should not be fighting over the same slice of the same pool with the same rules.

And for the tenants at the extreme end of the distribution — the "whales" — none of the above may be enough. A single customer that's 40% of your total load doesn't fit cleanly into a shared pool's fairness math no matter how well-tuned; at some point the answer is architectural: move them to dedicated resources. This is where noisy-neighbor control connects back to the isolation ladder (Lesson 3) — a whale tenant is often the trigger for migrating that one tenant up to database-per-tenant or a dedicated compute pool, not because of a compliance requirement, but because of scale.

> **Common misconception:** "We have rate limiting, so we're covered." Rate limiting at the API gateway controls *inbound request volume*. It does nothing about a single expensive query, a background job that fans out into a thousand sub-tasks, or a cache-eviction storm — all of which can happen from a *tiny* number of requests. Noisy-neighbor control has to reach every shared resource, not just the front door.

### Where fairness has to be enforced

```mermaid
flowchart TD
    A[Request or job arrives] --> B{Which shared resource<br/>does it consume?}
    B -->|DB connection / query| C[Per-tenant connection cap<br/>+ query timeout + statement cost limit]
    B -->|API call| D[Per-tenant rate limit<br/>token bucket, not global]
    B -->|Background job| E[Per-tenant queue or<br/>weighted fair-share scheduler]
    B -->|Cache read/write| F[Per-tenant memory budget<br/>+ eviction isolation]
    C --> G{Over quota or<br/>degrading others?}
    D --> G
    E --> G
    F --> G
    G -->|No| H[Serve normally]
    G -->|Yes, soft| I[Throttle / queue / 429 with backoff]
    G -->|Yes, chronic whale| J[Escalate: dedicate resources<br/>via isolation-ladder migration]
```
**Every shared resource needs its own tenant-aware guardrail — there is no single choke point that catches all noisy-neighbor cases.**

### The tradeoffs across mechanisms

| Mechanism | Answers | Granularity | Failure mode if missing |
|---|---|---|---|
| Per-tenant quota | "How much is allowed, total?" | Per resource type (connections, storage, req/min) | One tenant can consume unlimited share of the pool |
| Fair scheduling | "Who goes next, right now?" | Per request/job in a shared queue | FIFO queue lets one tenant's backlog block everyone behind it |
| Throttling/backpressure | "How do we degrade instead of failing hard?" | Per request, adaptive | Binary allow/reject — either full speed or a hard outage for the tenant |
| Tiering | "What's this tenant's baseline entitlement?" | Per plan/segment | Free-tier burst starves paying enterprise tenants on the same pool |
| Whale isolation | "Is this tenant too big for the shared pool at all?" | Per tenant, architectural | A single huge tenant's normal traffic looks like an attack to everyone else |

## The workflow (copy this)

This is the process for auditing and hardening a shared resource against noisy neighbors — walk it per resource type (DB, cache, queue, search, rate limiter), not once for the whole system.

1. **Inventory every shared, exhaustible resource.** List connection pools, caches, job queues, search clusters, rate limiters, storage volumes. If tenants share it and it has a ceiling, it's in scope.
2. **Instrument per-tenant usage.** You cannot enforce fairness on a resource you can't attribute. Tag every connection checkout, every enqueued job, every cache write, every request with the resolved tenant context (Lesson 4) so usage is measurable per tenant, not just in aggregate.
3. **Set a quota per resource per tenant (or per tier).** Start conservative and defensible — e.g., max concurrent DB connections per tenant, max requests/minute per tenant, max queue depth per tenant. Tie the quota to plan tier where that's the business model.
4. **Pick a fairness discipline for shared queues.** Replace naive FIFO with round-robin or weighted fair queuing across tenant IDs so one tenant's backlog cannot delay another tenant's job that arrived later but from a different tenant.
5. **Add backpressure before hard failure.** When a tenant approaches its quota, throttle (429 + `Retry-After`, queue with delay, lower priority) rather than either ignoring the limit or hard-killing requests with no warning.
6. **Set query-level guardrails on the database.** Statement timeouts, max rows scanned, connection-per-tenant caps at the pool level — so one tenant's expensive query can't monopolize the shared database regardless of what the app layer intended.
7. **Alert on sustained quota-pressure, not just breaches.** A tenant hovering at 95% of quota for days is a whale-in-waiting; catch it before it becomes an incident.
8. **Define the whale-isolation trigger.** Set an explicit threshold (e.g., sustained % of shared pool capacity, or a support/incident pattern) at which a tenant gets migrated to dedicated resources — see Lesson 9 for the mechanics of that migration.
9. **Load-test with a simulated noisy neighbor**, not just aggregate load. Send one synthetic tenant a disproportionate burst and confirm other simulated tenants' latency stays within SLA.

## Produce the artifact

Write a **Noisy-Neighbor Control Matrix** for your system — one row per shared resource, naming the actual guardrail in place today (or "none" if it's a gap):

```
| Shared Resource        | Per-tenant Quota      | Fairness Mechanism         | Backpressure Behavior         | Whale Escalation Trigger        |
|-------------------------|------------------------|------------------------------|--------------------------------|-----------------------------------|
| Primary DB connections  | max N per tenant       | pool-level cap, no priority  | connection queue timeout       | sustained >X% of pool for N days |
| API gateway              | req/min per tenant     | token bucket per tenant_id   | 429 + Retry-After               | none yet — GAP                    |
| Background job queue     | none — GAP             | FIFO, no fairness — GAP      | none — GAP                      | none — GAP                        |
| Redis cache               | none — GAP             | n/a                          | n/a — evictions are global     | none — GAP                        |
| Search cluster            | max docs/query         | shared, unweighted            | query timeout                   | none yet — GAP                    |
```

Every "GAP" cell is a concrete, prioritizable finding — not a vague "we should look at scaling" concern. This table is the artifact a lead engineer or SRE should be able to hand to their team as a punch list, and it's the same table you'd revisit after a real noisy-neighbor incident to see which row failed.

## Pitfalls

- **Treating rate limiting as the whole solution.** It stops request floods; it does nothing for one expensive query, one huge background job fan-out, or one cache-eviction storm caused by a handful of requests.
- **Global limits instead of per-tenant limits.** A shared token bucket sized for total platform traffic gets exhausted by one tenant's burst, and every other tenant pays for it. The limit has to be keyed by tenant, not just applied globally.
- **FIFO queues with no fairness discipline.** If tenant A enqueues 100,000 jobs, tenant B's 3 jobs — submitted a minute later — wait behind all 100,000 unless the scheduler is fairness-aware.
- **No query-level guardrails at the database.** App-level rate limits don't stop an already-admitted request from running a query that scans millions of rows and starves the connection pool or the query planner for everyone else.
- **Confusing isolation with fairness.** RLS and `tenant_id` filtering (Lessons 2 and 5) guarantee tenant A can't *read* tenant B's data. They guarantee nothing about tenant A *starving* tenant B's share of shared compute. These are separate problems solved by separate mechanisms — don't let a clean isolation audit create false confidence about noisy neighbors.
- **No visibility into per-tenant resource consumption.** If you can't answer "which tenant is responsible for this CPU/connection/cache spike right now," you can't enforce fairness or even diagnose an incident quickly — you're debugging blind at 2 a.m. staring at aggregate dashboards.
- **Treating tiering as marketing only.** If "Enterprise" and "Free" tiers share the exact same underlying quota and scheduling priority, the tier name is cosmetic — it does nothing during an actual resource crunch.
- **Ignoring the whale until they cause an incident.** Waiting for a support escalation to notice a single tenant is 40% of your load is reactive; sustained quota-pressure alerting (workflow step 7) should catch this before your other customers do.

## Terms used

- **Noisy neighbor** — a tenant whose resource consumption degrades performance for other tenants sharing the same infrastructure pool.
- **Quota** — a hard per-tenant ceiling on usage of a specific resource (connections, requests/minute, storage, queue depth).
- **Fair scheduling / fair queuing** — a scheduling discipline (e.g., weighted round-robin across tenant IDs) that prevents one tenant's backlog from starving another's requests in a shared queue.
- **Throttling / backpressure** — degrading service gracefully (delaying, queuing, or rejecting with retry guidance) as a tenant approaches its quota, rather than a hard binary allow/deny.
- **Tiering** — assigning different quotas and scheduling priority by subscription plan or customer segment.
- **Whale** — a tenant whose resource footprint is disproportionately large relative to the shared pool, often requiring dedicated infrastructure rather than shared-pool fairness controls.
- **Head-of-line blocking** — when one item (or tenant's backlog) at the front of a shared queue delays everything behind it, even unrelated work that arrived later.
- **Token bucket** — a common rate-limiting algorithm where each tenant (or client) accrues "tokens" at a fixed rate and spends one per request, allowing bursts up to the bucket size while capping sustained rate.

## Going deeper

- Read up on **weighted fair queuing (WFQ)** and **deficit round robin (DRR)** — scheduling algorithms originally designed for network routers that map directly onto multi-tenant job queues and API gateways.
- Look at how your database's connection pooler (e.g., PgBouncer-style poolers) supports per-tenant or per-database connection limits, and whether statement timeouts and `work_mem`-style query cost limits are configured per tenant or globally.
- If you run background jobs on a shared queue (e.g., a Redis- or SQS-backed job system), research whether your queueing library supports per-tenant priority lanes or weighted consumption out of the box, versus requiring you to shard queues by tenant tier yourself.
- Study your cloud provider's or cache vendor's per-key or per-namespace memory limit features (where they exist) as a way to cap one tenant's cache footprint without a full separate cache instance per tenant.
- Connect this lesson forward to Lesson 9 (Migrating Between Isolation Levels): the whale-isolation trigger you define here is very often the actual business trigger that kicks off a real per-tenant migration project.

## Check yourself

<details>
<summary>1. A system has full RLS enforcement and passes every cross-tenant data-isolation test. Can it still have a noisy-neighbor problem? Why?</summary>

Yes. RLS and tenant_id scoping guarantee tenants can't *read or write each other's data* — that's data isolation. Noisy-neighbor problems are about *shared resource consumption* (CPU, connections, cache memory, queue depth), which RLS says nothing about. A tenant can be perfectly isolated from another's data while still starving them of shared compute.
</details>

<details>
<summary>2. Why isn't API-gateway rate limiting sufficient on its own to prevent noisy-neighbor problems?</summary>

Rate limiting controls inbound request *volume*, but a small number of requests can still trigger disproportionate resource consumption downstream — one expensive query, a background job that fans out into thousands of sub-tasks, or a cache-eviction storm. Noisy-neighbor control has to reach every shared resource (DB, cache, queue, search), not just the request count at the front door.
</details>

<details>
<summary>3. What's the difference between a quota and fair scheduling? Give an example where a tenant is under quota but still causing unfairness.</summary>

A quota caps *total allowed usage*; fair scheduling determines *who goes next* when tenants compete for the same resource right now. Example: a job queue is FIFO. Tenant A enqueues 100,000 jobs, well under any quota. Tenant B enqueues 3 jobs a minute later. Tenant B's jobs wait behind all 100,000 of A's — nobody breached a quota, but the queue is unfair without a scheduling discipline like weighted round robin.
</details>

<details>
<summary>4. What signal should trigger moving a tenant to dedicated ("whale") infrastructure instead of continuing to tune shared-pool fairness controls?</summary>

Sustained consumption of a large share of shared pool capacity (e.g., a defined percentage threshold held over a period of days) or a recurring pattern of incidents/support escalations traceable to that one tenant's load. At that point, shared-pool fairness tuning has diminishing returns and the answer becomes architectural — migrate the tenant up the isolation ladder to dedicated resources (Lesson 9).
</details>

<details>
<summary>5. Why does throttling/backpressure matter separately from having a hard quota?</summary>

A hard quota with no graceful degradation is a binary switch: a tenant is served at full speed until they hit the ceiling, then abruptly cut off or errored with no warning. Backpressure (queuing, 429s with Retry-After, priority downgrade) lets a tenant approaching their limit slow down gracefully instead of experiencing a hard outage the moment they cross a line — better for that tenant's experience and less likely to cause a thundering-herd retry storm that makes the noisy-neighbor problem worse.
</details>

## TL;DR

- Data isolation (RLS, tenant_id) and resource fairness (noisy-neighbor control) are separate problems — passing isolation tests proves nothing about fairness.
- Four core tools, usually combined: **quotas** (how much is allowed), **fair scheduling** (who goes next), **throttling/backpressure** (graceful degradation near the limit), **tiering** (different entitlements by plan).
- Guardrails must be applied at *every* shared resource — DB connections, cache, queues, search, rate limits, storage — not just the API gateway.
- Rate limiting alone is not noisy-neighbor control; a handful of requests can trigger disproportionate downstream resource consumption.
- FIFO queues are unfair by default; use weighted round robin or per-tenant queues so one tenant's backlog can't block another's.
- You cannot enforce fairness on usage you can't attribute — tag every resource acquisition with resolved tenant context.
- Set query-level guardrails (timeouts, connection caps) at the database itself, not just in application code.
- Alert on sustained quota-pressure before it becomes an incident — that's your early warning for a whale-in-waiting.
- Whales (disproportionately large tenants) eventually need dedicated infrastructure, not tighter shared-pool tuning — this is the real-world trigger for the isolation-level migrations covered in Lesson 9.
- Produce a Noisy-Neighbor Control Matrix per resource; every "no mechanism" cell is a concrete, prioritizable gap.
