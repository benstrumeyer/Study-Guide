# Tenant-Scoped Everything
> The database was never the only place tenant data lives — every cache, queue, index, bucket, and log line needs the same wall around it.

**Tier:** 6/10 - Tenant-Scoped Everything | **Lesson handle:** `tenant-scoped-everything`

## Intuition

You spent real effort locking down the primary database. Row-level security is on, every query carries a `tenant_id`, the scoped data layer makes it structurally hard to forget. Good. Now ship a feature that caches search results in Redis, and watch the wall you built become decorative.

Here's the shape of the mistake, every time: a team fixes the database, declares "multi-tenancy done," and ships. Six months later a support ticket comes in — "I searched for 'Q3 forecast' and saw a document I don't recognize, from a company I've never heard of." Nobody touched the database wrong. The leak came from Elasticsearch, where the index alias didn't carry a tenant filter. Or from Redis, where a cache key was built from a resource ID that happens to collide across tenants. Or from a background job queue, where a retried job picked up the wrong tenant's credentials after a worker crash mid-batch.

The database is one room in the house. RLS locks that room's door. But the house also has a garage (object storage), a mailbox (background jobs), a filing cabinet in the hallway (search index), a shared cooler (cache), a phone line (rate limiter), and a diary sitting on the counter (logs). Every one of those needs its own lock, and none of them inherit the database's lock automatically — because they are, technically and organizationally, entirely different systems with their own APIs, their own key schemes, and often their own teams who never sat through the RLS design review.

This lesson is about naming every subsystem where tenant data can leak that *isn't* the primary database, and giving you a repeatable move for each one. The unifying idea: tenant context has to travel with the request through every hop, and every subsystem needs a mechanical, structural reason it can't be queried, written, or scheduled without that context — not a convention that a query should include it.

## What's actually happening

Think about what actually changes as a request flows through a modern SaaS backend. It enters at the edge, gets authenticated, and — per Lesson 4 — resolves a trusted tenant context. From there it may touch a database (protected, per Lesson 5), but it will very likely also touch some subset of:

- **Cache** (Redis, Memcached) — for session data, computed aggregates, rate-limit counters, feature flags
- **Background jobs / queues** (Sidekiq, BullMQ, SQS, Temporal) — for anything async: emails, exports, webhooks, batch processing
- **Search index** (Elasticsearch, OpenSearch, Algolia, Typesense) — for full-text or faceted search over tenant content
- **Object storage** (S3, GCS, Azure Blob) — for uploads, generated reports, attachments
- **Rate limiters** — token buckets or sliding windows keyed by *something*
- **Logs and observability** (application logs, APM traces, error tracking) — which routinely capture request payloads

Each of these systems has a fundamentally different isolation primitive than your relational database. RLS is a Postgres/database-engine feature — it does not exist in Redis. Elasticsearch has no row-level policy language; isolation is however you structure indices and filters. S3 has bucket policies and IAM, not per-object tenant checks. A job queue has no concept of "tenant" at all unless you put it there.

That means the same discipline — "the filter is structurally impossible to omit" — has to be reinvented per subsystem, using whatever primitive that subsystem actually offers. There is no single technique that covers all six. What's common is the *pattern*: namespace or partition by tenant at the key/index/path level, propagate tenant context through every async boundary, and default-deny rather than default-allow.

The place this bites hardest is the async boundary. In a synchronous request, tenant context lives on the request object or a thread-local, resolved once at the top and available everywhere downstream. The moment you enqueue a background job, that context is gone unless you explicitly serialize it into the job payload. A job that fires an hour later, run by a worker process that has zero relationship to the original HTTP request, has no idea whose data it's touching unless you told it explicitly when you enqueued it.

```mermaid
sequenceDiagram
    participant Req as Incoming Request
    participant App as App Server
    participant Cache as Redis
    participant Queue as Job Queue
    participant Worker as Background Worker
    participant Search as Search Index
    participant S3 as Object Storage

    Req->>App: Authenticated request (tenant resolved: T1)
    App->>Cache: GET cache:T1:report:42
    App->>Queue: enqueue(job="export", tenant_id=T1, ...)
    App-->>Req: 202 Accepted
    Note over Queue,Worker: tenant_id travels IN the payload,<br/>not implied by who enqueued it
    Queue->>Worker: dequeue job
    Worker->>Search: query index "docs_T1" (or filter tenant_id=T1)
    Worker->>S3: read/write s3://bucket/tenants/T1/exports/...
    Worker->>Cache: SET cache:T1:export:done
```
**Every hop past the original request has to re-derive or re-check tenant identity — nothing downstream can assume it.**

The other place teams get surprised is that "tenant-scoped" isn't binary per subsystem — you're choosing an isolation *strategy* for each one, and the strategies aren't the same shape as the database ladder from Lesson 3. Some subsystems isolate by **namespacing keys** (cache, rate limiter), some by **separate indices/collections** (search — closer to schema-per-tenant), some by **path prefixes with IAM scoping** (object storage), and some by **payload propagation plus a mandatory check at execution** (jobs). Picking the wrong strategy for a given subsystem — e.g., trying to namespace S3 objects by key prefix alone with no IAM enforcement — leaves you with a convention, which is exactly the failure mode Lesson 2 already burned you on for the database.

> **Common misconception:** "We already enforce tenant_id at the database layer, so anything derived from the database — cache entries, search results, exported files — is automatically safe." False. Derived data outlives the query that produced it and moves to a system with no idea what a tenant is. A cache key of `report:42` is tenant-blind even if the report *content* behind it was correctly scoped when written — the next tenant who happens to have their own "report 42" reads someone else's cached payload.

## The workflow (copy this)

Run this checklist per subsystem, for every subsystem your service actually touches. Don't skip ones that "probably don't have tenant data" — verify, don't assume.

**1. Cache (Redis / Memcached)**
- Prefix every key with tenant ID: `t:{tenant_id}:{rest_of_key}`, never `{rest_of_key}` alone.
- Never let a cache key be derived only from a resource ID that isn't itself globally unique (auto-increment IDs are *not* globally unique across tenants — UUIDs mitigate this but the namespace prefix is still required defense-in-depth).
- For shared computed values (e.g., a public pricing table with no tenant dimension), that's fine to leave unprefixed — but make that an explicit, documented exception, not silence.
- Set TTLs conservatively; a stale cross-tenant cache read is still a leak even after the underlying data changed.

**2. Background jobs / queues**
- Serialize `tenant_id` explicitly into every job payload at enqueue time. Never rely on "the worker will figure it out from context" — there is no context once it's on the queue.
- At the top of every job handler, resolve tenant context from the payload and re-establish it (set the RLS session variable, pass it to the scoped data layer) exactly as the HTTP middleware would.
- Reject jobs missing a `tenant_id` at the schema level (a required field, not an optional one) so a malformed enqueue call fails loudly instead of running with no tenant.
- Watch retries and dead-letter queues — a poison-pill job that got partially processed and requeued must not leak partial writes across a retry boundary if the retry somehow re-resolves tenant differently.

**3. Search index (Elasticsearch / OpenSearch / Algolia)**
- Two viable strategies, same tradeoff shape as the database ladder: (a) one shared index with a mandatory `tenant_id` filter injected into every query, or (b) per-tenant index/alias for stronger isolation at higher operational cost.
- If shared-index: the filter must be injected by the query-building layer itself (a wrapper function every caller goes through), not left to each call site to remember — same "unforgettable scoping" principle as Lesson 5, just implemented in your application code since the search engine has no RLS equivalent.
- Verify negative cases: a query with zero results should return zero, not silently drop the tenant filter and return everyone's data because the filter clause was malformed.

**4. Object storage (S3 / GCS / Blob)**
- Structure the key path with tenant ID as a real path segment: `s3://bucket/tenants/{tenant_id}/...`, not buried in metadata.
- Use IAM/bucket policies scoped to that path prefix wherever the storage service supports condition keys (e.g., S3 policies conditioned on `s3:prefix`), so a misconfigured application-layer check isn't the only thing standing between a request and another tenant's files.
- Generate pre-signed URLs scoped to the specific object, short-lived, never to a prefix or wildcard.

**5. Rate limits**
- Key the limiter by tenant ID (or tenant+user), not by IP or a global bucket — otherwise one tenant's traffic spike throttles everyone (this is also the seed of Lesson 7's noisy-neighbor problem; scoping the rate limiter by tenant is the first move, tiering it is the next lesson's job).

**6. Logs and observability**
- Attach `tenant_id` as a structured field on every log line and trace span — this is what makes "show me everything for tenant X" possible for support and incident response, and it's also what makes it possible to prove a leak *didn't* cross a boundary.
- Never log full request/response bodies containing customer data at a verbosity level that ships to a shared, cross-tenant-readable log aggregator without redaction — a debug log is still a data store.

```mermaid
flowchart TD
    A["Tenant-scoped subsystem?"] --> B{"Does it have a native\nper-row/per-key policy engine\n(RLS, ACL, IAM condition)?"}
    B -->|Yes| C["Use it: enforce at the platform level\n(S3 IAM prefix policy, DB RLS)"]
    B -->|No| D{"Is isolation cheap to get\nvia separate resource per tenant?\n(index, queue, cache namespace)"}
    D -->|Yes, and compliance/blast-radius\nneeds justify it| E["Separate resource per tenant\n(index-per-tenant, queue-per-tenant)"]
    D -->|No, shared resource is fine| F["Shared resource + mandatory\ntenant key/filter injected by a\nwrapper every caller must use"]
    C --> G["Verify: attempt a cross-tenant\nread/write in a test and confirm denial"]
    E --> G
    F --> G
```
**Pick the isolation mechanism per subsystem based on what that subsystem natively offers, then prove the boundary holds with a negative test — don't assume the pattern from the database transfers.**

## Produce the artifact

Build a **tenant-scoping inventory** for a service you know (real or the study project from earlier lessons). For each subsystem the service actually uses, fill in:

| Subsystem | Used? | Isolation mechanism | Where tenant context is injected | Negative test exists? |
|---|---|---|---|---|
| Cache (Redis) | | e.g. key prefix `t:{id}:` | | |
| Background jobs | | e.g. required payload field | | |
| Search index | | e.g. shared index + mandatory filter | | |
| Object storage | | e.g. path prefix + IAM condition | | |
| Rate limiter | | e.g. keyed by tenant | | |
| Logs | | e.g. structured field, redaction policy | | |

For at least one row marked "Used? Yes," write the actual negative test you would run (or already have) — e.g., "enqueue a job with tenant A's ID, have a worker running under tenant B's resolved context attempt to process it, assert rejection" or "request a pre-signed URL for tenant A's object while authenticated as tenant B, assert 403." A row with no negative test is a row you're trusting on faith.

## Pitfalls

- **Treating "we use tenant_id in the database" as coverage for the whole system.** It covers one subsystem. Audit each one independently — this lesson's inventory exercise exists because teams routinely discover they never checked their cache or their search index.
- **Losing tenant context across the async boundary.** The single most common real-world leak source: a job enqueued without its tenant ID, or a worker pool that reuses a warm process (and its cached tenant context) across jobs from different tenants without resetting state between them.
- **Non-globally-unique keys used as cache or storage keys.** Auto-increment integer IDs collide across tenants constantly. If your resource IDs aren't UUIDs, the tenant prefix isn't optional defense-in-depth — it's the only thing preventing a direct collision.
- **Search relevance tuning that "temporarily" drops the tenant filter for debugging.** A query builder flag like `debug_all_tenants=true` that ships to production, or gets left on in a shared staging environment that reuses production data, is a real incident pattern.
- **Logs as an unscoped side-channel.** Even a system with perfect RLS and perfect cache namespacing can leak through logs if a support engineer with log access can grep across tenants for another customer's account numbers. Log access control is tenant scoping too.
- **Pre-signed URLs with prefix or wildcard scope.** A pre-signed URL meant to let a user download one report but scoped to a folder can be walked to see every file in that folder — including ones from other exports, if paths aren't cleanly tenant-partitioned first.
- **Worker pool warm-state bleed.** Long-lived worker processes that memoize per-tenant configuration (DB connection, feature flags, API keys) in a global/module-level variable instead of thread-local or per-job scope, causing job N+1 for tenant B to silently run with tenant A's cached config from job N.
- **Assuming a rate limiter keyed by IP is "good enough."** Multiple tenants can share an egress IP (corporate NAT, shared VPN), and a single tenant can span many IPs (mobile users). IP-keyed limiting is neither correctly scoped nor correctly attributed.

## Terms used

- **Tenant context** — the resolved identity of which tenant a unit of work (request, job, query) belongs to; must be established from a trusted source and propagated explicitly across any boundary that doesn't inherently carry it (see Lesson 4).
- **Namespacing** — prefixing or partitioning keys/resources by tenant ID so that two tenants' identically-named resources cannot collide (e.g., cache keys, S3 paths).
- **Async boundary** — any point where processing continues outside the original synchronous request (a job queue, a scheduled task, a webhook retry) and where ambient context (thread-locals, request-scoped variables) is lost unless explicitly carried forward.
- **Dead-letter queue (DLQ)** — a holding queue for jobs that failed processing repeatedly; worth auditing separately because retried/requeued jobs are a common place for tenant context to be dropped or corrupted.
- **Pre-signed URL** — a time-limited, cryptographically signed URL granting temporary access to an object storage resource without requiring the requester to have platform credentials; scope (single object vs. prefix) determines blast radius if leaked.
- **IAM condition key** — a policy mechanism (e.g., AWS `s3:prefix` conditions) that lets cloud storage/identity systems enforce path- or attribute-based access rules natively, independent of application code.
- **Warm-state bleed** — a leak caused by a long-lived process (worker, connection pool, in-memory cache) retaining per-tenant state across units of work that should have been isolated from each other.

## Going deeper

- Read your job queue library's documentation specifically for "job context" or "job arguments serialization" — confirm whether it enforces required fields (so a missing `tenant_id` fails at enqueue time) or silently accepts partial payloads.
- If you use Elasticsearch/OpenSearch, look up "index aliases" and "search templates" — both are common mechanisms for enforcing a mandatory filter without trusting every call site to remember it.
- Look at your cloud storage provider's IAM condition key documentation (e.g., AWS S3 `Condition` blocks using `s3:prefix` or `aws:PrincipalTag`) to see how far native path-based enforcement can go before you're back to trusting application code.
- If your team has an incident postmortem process, search past incidents for "leak," "wrong tenant," or "cross-account" — real leaks in the wild are disproportionately cache, search, or job-queue issues rather than raw database query mistakes, precisely because those subsystems get less design scrutiny.

## Check yourself

<details>
<summary>Answers</summary>

**Q1: Why doesn't row-level security (RLS) on your primary database protect data once it's been cached in Redis?**
A: RLS is a database-engine feature enforced at query time against tables it governs. Once data is read out and written to a cache, it's just a value under a key in a completely different system with no concept of tenants, rows, or policies — the cache will return whatever is stored under a key to whoever requests that key, regardless of who originally populated it.

**Q2: A background job is enqueued from an authenticated request. What's the single most important thing that must happen at enqueue time, and why can't it wait until the worker picks up the job?**
A: The tenant ID must be explicitly serialized into the job payload at enqueue time. It can't wait, because the worker that eventually processes the job runs in a completely separate process, likely later, with none of the original request's context (thread-locals, session, request object) available — if the tenant ID isn't in the payload, it's unrecoverable.

**Q3: Name two structurally different isolation mechanisms you might use for a search index, and the tradeoff between them.**
A: (1) A shared index with a mandatory tenant filter injected by a query-building wrapper — cheaper, higher density, but a bug in the wrapper is a full leak. (2) A separate index or alias per tenant — stronger isolation and smaller blast radius per bug, but higher operational overhead (more indices to manage, reindex, and monitor), similar to the schema-per-tenant tradeoff from the database ladder.

**Q4: Why is an auto-increment integer ID a worse cache key than a UUID, even if both are "unique per resource"?**
A: An auto-increment ID is only unique *within* a tenant's own rows — tenant A's "report 42" and tenant B's "report 42" have colliding IDs by construction. A UUID is globally unique across all tenants, so even without a namespace prefix it can't collide — though a tenant prefix is still recommended as defense-in-depth.

**Q5: A long-lived worker process caches a database connection and API key in a module-level variable the first time it handles a job for a tenant, to avoid reconnecting on every job. What's the risk, and what's the fix?**
A: This is warm-state bleed — if the next job routed to that same warm worker process belongs to a different tenant, the worker may reuse tenant A's connection/API key while processing tenant B's job, because the cached state lives at the process level, not the per-job level. The fix is to scope such state per-job (resolve fresh, or key the cache by tenant ID and re-validate at the top of every job) rather than relying on a single global slot.

</details>

## TL;DR

- The database being locked down (RLS, scoped queries) does not protect any other subsystem — each one needs its own isolation mechanism, because none of them share the database's enforcement primitive.
- Audit every subsystem separately: cache, background jobs, search, object storage, rate limits, logs. Assume nothing is covered until you've checked.
- **Cache:** namespace every key with tenant ID; never rely on non-globally-unique resource IDs alone.
- **Jobs/queues:** serialize tenant ID into the payload at enqueue time — the async boundary destroys ambient context, so it must travel explicitly. Watch retries and DLQs.
- **Search:** shared index needs a mandatory filter injected by a wrapper every caller goes through; per-tenant index trades operational cost for a smaller blast radius.
- **Object storage:** tenant ID as a real path segment, IAM/bucket policy conditions where supported, narrowly-scoped short-lived pre-signed URLs.
- **Rate limits:** key by tenant, not IP — IP is neither correctly scoped nor correctly attributed across shared NATs or mobile users.
- **Logs:** structured tenant field for traceability, plus access control and redaction — logs are a data store and a side-channel, not just an observability tool.
- The recurring failure mode across all of these is the async or cross-system boundary silently dropping tenant context — build negative tests that actively try to leak, per subsystem, rather than trusting the pattern that worked for the database to transfer automatically.
