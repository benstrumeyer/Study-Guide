# Multi-Tenancy — Isolating Customers in a Shared System: The Route Up

Multi-tenancy is where a whole category of software quietly breaks, because the system *looks* correct from the inside: every customer logs in and sees exactly their own data, and every demo passes. The failures live in the paths nobody exercised — the report query missing its tenant filter, the cache key shared across companies, the background job that trusted a tenant ID from its payload, the search index that returned everyone's documents. And when one of those paths fires, the result is not a bug ticket but a breach: one customer's data delivered to another, a broken contract, and often a lost account. This ladder climbs from the foundational idea (what a tenant is and why we share a system at all) through the isolation ladder and how to make scoping unforgettable, out across every subsystem that holds tenant data, up through noisy-neighbor fairness, per-tenant encryption and residency, migrating tenants between models, and finally the full tenant lifecycle and architecture. Each rung depends on the ones below it. Build the handle before you climb.

---

## 1. [Beginner] What Multi-Tenancy Is

**Cluster: One shared system, many isolated customers.**

A *tenant* is a customer — usually an organization — that shares a running software system with other customers while experiencing it as if it were theirs alone. Multi-tenancy is the architecture that makes this possible: one deployment, one database (or one fleet), serving many tenants at once. The alternative is single-tenant — a separate instance, database, and deployment per customer — which isolates perfectly but multiplies cost and operational toil by the number of customers. B2B SaaS overwhelmingly chooses to share, because sharing is what makes the unit economics work: one system, patched once, scaled once, serving thousands.

The bargain has two sides. The *promise* is logical isolation: each tenant's data, configuration, and experience are walled off so completely that they never know anyone else is on the system. The *risk* is the failure of that wall — cross-tenant data leakage, where one customer sees or modifies another's data. This is the defining hazard of the entire discipline, and it is categorically worse than an ordinary bug: it breaches confidentiality, violates the contract you signed, triggers breach-disclosure obligations, and routinely ends the customer relationship. Everything above this rung exists to guarantee that wall holds.

**Handle:** Take one B2B product you know. Write down what a "tenant" is for it, then describe the worst-case cross-tenant leak in concrete terms (whose data reaches whom, and what the customer does next). State why running a separate instance per customer instead would be prohibitively expensive.

---

## 2. [Beginner] tenant_id and Shared Tables

**Cluster: The discriminator column that separates every customer's rows.**

The simplest and densest isolation model is the shared table: all tenants' rows live in the same tables, and every row carries a `tenant_id` column identifying its owner. Isolation is then a filter — every read includes `WHERE tenant_id = ?`, and every write stamps the current tenant's ID onto the new row. This is cheap (one schema, one connection pool, trivial to add a new tenant — just start inserting rows with a new ID) and it is how most systems begin. It is also the model where the tenant boundary is thinnest: a single column value is the only thing separating one company's data from another's.

That thinness is the danger. If one query — a report, a join, an admin tool, an `OR` that accidentally widens the predicate — omits or breaks the tenant filter, it returns rows across tenants, and the leak is invisible in testing because a developer's own test tenant looks fine. The discipline at this rung is mechanical and absolute: the tenant filter goes on *every* query, reads and writes alike, and the tenant value comes from trusted context (rung 4), never from the row being written or a client-supplied field. Understanding both the appeal and the fragility of this model is the foundation for everything above it, because the higher rungs are largely about removing the chance for that one forgotten filter.

**Handle:** Take a small CRUD feature and add tenant scoping to it: put `tenant_id` on the table, filter every read on it, and stamp it on every write. Then write the exact query that, if a filter were dropped, would leak across tenants — and note that nothing in a single-tenant test would catch it.

---

## 3. [Novice] The Isolation Ladder

**Cluster: Shared table → schema-per-tenant → database-per-tenant, traded off by blast radius and cost.**

Isolation is not binary; it is a ladder. At the bottom is the shared table with a `tenant_id` (rung 2): maximum density, minimum cost, shared blast radius. One step up is a shared database with a *schema per tenant* — each tenant gets their own set of tables inside the same database, so a query physically cannot reach another tenant's tables, at the cost of more schemas to migrate and manage. At the top is a *database (or entire stack) per tenant* — the strongest isolation, where a tenant's data lives in its own database with its own credentials, backups, and failure domain, at the highest cost and lowest density. A useful shorthand is pool / bridge / silo: pooled (shared everything), bridged (shared infrastructure, separated data), siloed (dedicated everything).

Climbing the ladder trades cost and density for a smaller blast radius and stronger isolation. Pooled models are cheap and let you onboard a thousand tenants trivially, but one bad query, one runaway tenant, or one corrupt migration touches everyone. Siloed models contain every failure to a single tenant but multiply your migration surface, connection count, backup jobs, and per-tenant operational cost — and they make cross-tenant features (analytics, admin) harder. Most mature systems are *hybrid*: a pooled tier for the long tail of small tenants and dedicated schemas or databases for large or regulated ones. The skill is choosing a sensible default and knowing which pressures — a whale tenant, a compliance requirement, a noisy neighbor — push a given tenant up the ladder.

**Handle:** For one app, place all three models on a table with columns for isolation strength, cost/density, blast radius, and operational overhead. Pick a starting model and justify it, then name the specific event that would make you promote a single tenant to a stronger tier.

---

## 4. [Novice] Tenant Context from Trust

**Cluster: Resolve whose request this is from trusted signals, once, and carry it everywhere.**

Before any query can be scoped, the system must know *which tenant* the request belongs to — and it must derive that from something it trusts. Tenant context is typically resolved at the edge from a signal such as a subdomain (`acme.app.com`), a path segment, or, most robustly, a verified claim inside the authenticated session or token. The cardinal rule mirrors authorization's: a `tenantId` sent in a request body, query string, or header is attacker-controlled input and can never be the authority for which tenant's data to serve. If a user from tenant A can change one field and read tenant B's data, you don't have multi-tenancy — you have a lookup by customer ID.

Once resolved, the tenant becomes *ambient request context* — a piece of identity that every downstream layer needs: the data-access layer to scope queries, the cache to namespace keys, the job system to tag work, the logger to tag lines. The failure mode here is context that gets *lost* — an async continuation, a background job, or a connection borrowed from a pool that no longer knows whose request it belongs to and either operates on the wrong tenant or on none. The skill is establishing tenant identity from trust exactly once and propagating it reliably so that no code path ever runs without knowing whose data it is touching. This context is the input that rungs 5 and 6 enforce on.

**Handle:** Trace one request end to end: mark where tenant identity is resolved, what trusted signal it comes from, and every layer it must reach (DB, cache, jobs, logs). Then write the request that spoofs a client-supplied tenant ID and state the check that makes it powerless.

---

## 5. [Intermediate] Row-Level Security and Unforgettable Scoping

**Cluster: Move the tenant filter beneath the application so no one can forget it.**

Rungs 2 and 4 leave a latent bug: the tenant filter is correct only as long as every query author, forever, remembers to add it. That is not a guarantee — it is a hope, and at scale hope loses. This rung removes the human from the loop by pushing enforcement *beneath* the application. Database Row-Level Security (RLS) is the sharpest tool: you define a policy on each table that the database applies to *every* query automatically, comparing each row's `tenant_id` to a tenant value held in a session variable set at the start of the request. A developer who writes `SELECT * FROM orders` with no `WHERE` clause still gets only the current tenant's rows, because the database itself refuses to return the others. The equivalent at the application layer is a mandatory scoped data-access layer or ORM global filter that injects the tenant predicate so it cannot be written incorrectly.

The point is structural: you convert "someone forgot the filter" from a breach waiting to happen into an impossibility. But enforcement mechanisms have their own failure modes you must understand and test. RLS is typically bypassed by superuser/owner roles and by the connection that runs migrations, so the application must connect as a non-bypassing role. Connection pooling is a classic trap: if the session tenant variable is set on a pooled connection and not reset, the next request borrowing that connection can inherit the previous tenant's scope — a cross-tenant leak born from the very mechanism meant to prevent one. The skill is not just turning RLS on; it is proving it holds under pooling, migrations, and privileged roles. *(Verify RLS syntax, session-variable, and role-bypass behavior against your database's current docs.)*

**Handle:** Enable RLS (or a mandatory scoped repository) on one table so an unfiltered query returns only the current tenant's rows. Then write the two tests that matter: one proving an unscoped query is auto-filtered, and one proving a pooled connection doesn't leak the previous request's tenant scope.

---

## 6. [Intermediate] Tenant-Scoped Everything

**Cluster: Every subsystem that holds tenant data must carry the tenant, not just the database.**

Isolating the primary database is necessary and nowhere near sufficient, because tenant data sprawls across the whole stack. Isolation is only as strong as the least-scoped subsystem, and the leak surfaces multiply the moment you leave the database: a *cache* whose key is `user:42:profile` instead of `tenant:7:user:42:profile` serves tenant 7's cached value to tenant 9; a *background job* that fetches "all pending invoices" without a tenant filter processes everyone's; a *search index* that is one global index returns every tenant's documents to any query; *object storage* without a tenant path prefix lets a guessed URL cross the boundary; *rate limiters*, *connection pools*, *webhooks*, *exports*, *logs*, and *metrics* all either leak or misattribute if they aren't tenant-aware.

The discipline is to treat "does this subsystem know which tenant it's acting for?" as a checklist item for every stateful component, not just the ORM. Cache keys get a tenant prefix; job payloads carry the tenant and workers re-establish tenant context (rung 4) before doing anything — never trusting the payload as authority any more than a request body; search is partitioned per tenant or filtered on a mandatory tenant field; blobs are namespaced by tenant; rate limits and quotas are keyed per tenant (which sets up rung 7). The mindset shift is that multi-tenancy is a *cross-cutting property of the entire system*, and an audit for isolation means walking every place data rests or moves, not just reviewing SQL.

**Handle:** Inventory every place tenant data lives or flows in one system — cache, jobs, search, blob storage, logs, rate limits, external calls. For each, write how the tenant is carried and enforced, and find the one subsystem currently *not* scoped (there usually is one) and scope it.

---

## 7. [Advanced] Noisy-Neighbor Control

**Cluster: Stop one tenant's load from degrading everyone else's in a shared pool.**

Pooled isolation (rung 3) buys density by letting tenants share resources — but shared resources can be contended. The *noisy neighbor* is the tenant whose load starves the others: the one running a giant export that saturates the connection pool, the one whose traffic spike consumes all the CPU, the one whose runaway job fills the queue so everyone else's work waits. In a shared system, one tenant's behavior becoming another tenant's outage is a first-class failure mode, and correctness isolation (rungs 5–6) does nothing to prevent it — the data stays separate while the *performance* bleeds across the boundary.

Control means budgeting shared resources per tenant so no single one can consume more than its share. The tools are per-tenant rate limits and quotas, per-tenant concurrency and connection caps, fair scheduling of queued work so one tenant's flood can't monopolize the workers, throttling and backpressure when a tenant exceeds its budget, and tiering so paying tiers get guaranteed capacity. The advanced judgment is knowing the containment ladder: throttle first, isolate the workload (a separate queue or worker pool for heavy tenants) next, and when a tenant's footprint is chronically disruptive or simply too large for the pool — the *whale* — promote them to dedicated resources (which is rung 9's migration). The goal is that the pool's worst-behaved tenant cannot determine the experience of its best-behaved one.

**Handle:** For one shared system, list the contended resources (connections, CPU, queue slots, IO, rate budget). Pick the one most likely to be monopolized, design the per-tenant limit that contains it, and state the threshold at which you'd stop throttling a tenant and move them to dedicated resources instead.

---

## 8. [Advanced] Per-Tenant Encryption and Data Residency

**Cluster: Isolation driven by contract and law — keys per tenant, data pinned to a region.**

Some isolation requirements come not from scale but from obligation. Large or regulated customers demand controls that reshape the architecture: *per-tenant encryption keys*, where each tenant's data is encrypted under its own key — often customer-managed (BYOK/HYOK), so the customer holds and can revoke the key that unlocks their data. This enables *crypto-shredding*: to irreversibly delete a tenant, you destroy their key, rendering all their ciphertext (including copies in backups) permanently unreadable without hunting down every row. The other major driver is *data residency* — a contractual or legal requirement that a tenant's data, and sometimes its processing, physically remain in a specified geography (the EU, a specific country). Residency turns "where do the bytes live" into a per-tenant routing decision that touches storage, compute, backups, and even which region's logs may contain the data.

These controls often force a decision the earlier rungs wouldn't: a single regulated tenant may require a *silo* (rung 3's top) regardless of their size, because per-tenant keys and regional pinning are cleanest when the tenant's stack is dedicated. The architect's job is to know how residency and per-tenant keys interact with the isolation ladder, the encryption model (envelope encryption, key hierarchy, rotation), and the deletion story, and to map these controls honestly onto the compliance frameworks customers invoke — GDPR, SOC 2, HIPAA, regional data-protection law — describing what the system *enforces* without overclaiming a certification the organization hasn't earned. *(Verify KMS, key-management, and region-pinning specifics against current provider docs.)*

**Handle:** For one tenant with a residency and per-tenant-key requirement, write how their data is encrypted (key hierarchy and who holds the key), how crypto-shredding would delete them, and where their data and processing are pinned. State whether meeting this pushes them to a dedicated (silo) tier and why.

---

## 9. [Expert] Migrating Between Isolation Levels

**Cluster: Move a tenant up or down the ladder — safely, without downtime or cross-contamination.**

Isolation level is not a decision you make once; it is a lever you pull per tenant as they grow, misbehave, or take on new obligations. A small tenant onboarded into the shared pool becomes a whale that needs its own database (rungs 7–8); a system that launched with no `tenant_id` at all needs one backfilled onto every table; a shared table needs splitting into per-tenant schemas. Each of these is a live-data migration that must move one tenant's data to a new home while the system keeps serving — with zero cross-contamination, because a migration that mixes tenants is the same catastrophic leak by another route. The general pattern is dual-write (write to old and new homes simultaneously), backfill (copy historical data), verify (prove the two are consistent, row for row), cut over reads to the new home, and keep a clean rollback until you're certain.

Two problems make this genuinely expert. First, *fan-out*: in a schema-per-tenant or database-per-tenant model, a single schema change must run across hundreds or thousands of tenant schemas without taking them all down at once, without leaving them at inconsistent versions, and with the ability to resume after a partial failure — a distributed migration in its own right. Second, *per-tenant* migration means the system is simultaneously running tenants at different isolation levels and different schema versions, so code must tolerate the in-between state throughout the cutover. The skill is designing the sequence so that at no instant is a tenant's data unreachable, doubled, or blended with another's, and so that any step can be rolled back. This is where the ladder stops being a diagram and becomes an operation.

**Handle:** Design the migration of one whale tenant from the shared pool to a dedicated database: write the dual-write / backfill / verify / cutover / rollback steps, the check that proves no other tenant's data came along, and how you'd apply one schema change across many tenant schemas without a global outage.

---

## 10. [Master] Tenant Lifecycle and Multi-Tenancy Architecture

**Cluster: Tenancy as a first-class lifecycle and a system-wide architecture, designed to be provable.**

At the top, a tenant is not a `tenant_id` on some rows — it is a first-class entity with a full lifecycle that the system must operate deliberately: *provisioning* (automated onboarding — creating the tenant's schema/database, seeding config, assigning a plan and quotas, wiring routing), running states (active, suspended for non-payment, trialing), and *offboarding* — which is where most systems are weakest. Offboarding demands a complete, verifiable *data export* so the customer can take their data with them (portability is increasingly a contractual and legal right), followed by *hard deletion* that actually erases the tenant everywhere: primary database, every scoped subsystem from rung 6, search indexes, caches, object storage, and — the hard part — backups, honoring GDPR-style right-to-be-forgotten. Crypto-shredding (rung 8) is often the only tractable way to make deletion provable across immutable backups. Each lifecycle transition is an event other systems must react to, which is why the master separates a *control plane* (tenant management, provisioning, billing, routing) from the *data plane* (serving tenant workloads).

The master's other job is architectural judgment made provable. You choose isolation models *per tenant* by the shape of the domain and the weight of the obligation — pooled for the long tail, dedicated schema or database for whales and regulated tenants, region-pinned silos where residency demands it — rather than defaulting to the one model you know. And because "we think isolation holds" is worth nothing against a contract, you design isolation to be *demonstrated*: continuous automated leak tests that assert a query as tenant A can never see tenant B's data, tenant-scoping assertions wired into CI, audit trails that make every cross-tenant-capable action explainable, and monitoring that would catch a scoping regression before a customer does. The deliverable at this rung is not a filter; it is a coherent multi-tenancy architecture — lifecycle, isolation model, and proof — that you can defend to another engineer and to an auditor.

**Handle:** For one real system, write a one-page multi-tenancy architecture: the tenant lifecycle (provision → suspend → export → hard-delete, including backups), the isolation model chosen per tenant tier with justification, the control-plane/data-plane split, and the specific automated test you would gate deploys on to prove no cross-tenant leak.

---

## The lessons

1. [What Multi-Tenancy Is](./lessons/L01-what-is-multi-tenancy.md)
2. [tenant_id and Shared Tables](./lessons/L02-tenant-id-shared-tables.md)
3. [The Isolation Ladder](./lessons/L03-the-isolation-ladder.md)
4. [Tenant Context from Trust](./lessons/L04-tenant-context-from-trust.md)
5. [Row-Level Security and Unforgettable Scoping](./lessons/L05-row-level-security.md)
6. [Tenant-Scoped Everything](./lessons/L06-tenant-scoped-everything.md)
7. [Noisy-Neighbor Control](./lessons/L07-noisy-neighbor-control.md)
8. [Per-Tenant Encryption and Data Residency](./lessons/L08-per-tenant-encryption-residency.md)
9. [Migrating Between Isolation Levels](./lessons/L09-migrating-isolation-levels.md)
10. [Tenant Lifecycle and Multi-Tenancy Architecture](./lessons/L10-tenant-lifecycle-and-architecture.md)
