# Multi-Tenancy — Dictionary

**ambient request context** — A per-request container (thread-local, async-local, or middleware-attached object) that carries values like the current tenant, user, and trace ID through a request's lifetime without threading them explicitly through every function call. Convenient, but a common source of leaks if it's not set (or is stale) on some code path.

**backfill** — Populating a new storage target (a new column, schema, or database) with historical data during a migration, run alongside ongoing live writes so the new target catches up to current state.

**backpressure** — A system's mechanism for signaling "slow down" to a caller (via queuing, rejecting, or delaying requests) when it's approaching capacity, instead of silently degrading or falling over. Used to protect shared infrastructure from any one tenant's burst.

**blast radius** — The scope of damage a single failure, bug, or breach can cause. Isolation design is fundamentally about shrinking blast radius: a bug that only touches one tenant's schema or database can't corrupt another tenant's data.

**bridge model** — An isolation level where tenants share compute/application resources but each gets a separate database (or the reverse: shared database, separate compute) — a middle ground between the pool model and the silo model, isolating some layers but not others.

**BYOK (Bring Your Own Key)** — A tenant-provided encryption key (often held in the tenant's own cloud KMS) used to encrypt that tenant's data, instead of a key the vendor generates and controls. Gives the tenant the power to revoke access to their own data by revoking the key.

**cache key namespacing** — Prefixing or scoping every cache key with the tenant ID (e.g. `tenant:123:user:456`) so a cache lookup can never return another tenant's cached data. Missing this is a classic, easy-to-miss leak vector because caches are often added after the data-access layer is already built.

**connection pooling leak** — A bug where a database connection or session that was scoped to one tenant (e.g. via a session variable or search_path) gets reused for a different tenant's request without being reset, because connection pools recycle connections across requests.

**context propagation** — Ensuring tenant context (or any ambient context) survives across boundaries where it doesn't propagate automatically — thread hops, async callbacks, message queues, background jobs, service-to-service calls — so downstream code still knows which tenant it's operating for.

**control plane** — The layer of a system responsible for managing tenants and infrastructure itself (provisioning, configuration, scaling, billing) as opposed to the layer that serves tenant traffic. Often has broader access than any single tenant should have, so it needs its own hardening.

**crypto-shredding** — A form of "delete" achieved by destroying the encryption key for a tenant's data rather than deleting the data itself. If the data is encrypted only with that key, it becomes permanently unreadable — useful for fast, verifiable offboarding deletes.

**cross-tenant data leak** — Any bug or design flaw that lets one tenant see, modify, or infer another tenant's data. The central failure mode multi-tenancy design exists to prevent; in B2B SaaS it's typically a severed-contract, reputation-ending event, not just a bug ticket.

**data plane** — The layer of a system that actually serves tenant requests and handles tenant data day to day, as distinct from the control plane that manages the system.

**data residency** — The requirement that a tenant's data physically stays within a specific geographic region or jurisdiction (e.g. EU data stays in EU data centers), usually driven by regulation or contractual promise.

**data export** — The capability to hand a tenant (or a departing tenant) a complete, usable copy of their own data, typically in a documented or standard format.

**database-per-tenant** — The strongest common isolation level: each tenant gets an entirely separate database instance (or at minimum, separate connection/credentials), eliminating shared-table and shared-schema risk at the cost of operational overhead (migrations, backups, and scaling must now happen per tenant, potentially thousands of times over).

**discriminator column** — A column (commonly `tenant_id`) added to shared tables whose value identifies which tenant a row belongs to. The foundation of the shared-table model; every query must filter on it or risk leaking rows across tenants.

**dual-write** — Writing the same logical change to two storage targets simultaneously (e.g. old shared table and new tenant schema) during a migration, so both stay in sync until cutover completes.

**envelope encryption** — An encryption scheme where data is encrypted with a data key, and that data key is itself encrypted ("wrapped") by a master key. Lets you rotate or manage the master key without re-encrypting all the underlying data — only the small wrapped data keys need re-wrapping.

**fair scheduling** — A resource-allocation policy that gives each tenant (or job, or queue) a proportionate, bounded share of a shared resource (CPU, queue throughput, DB connections) so no single tenant can starve the others.

**GDPR right-to-be-forgotten** — A regulatory requirement (EU GDPR Article 17) that an individual can request deletion of their personal data, which a multi-tenant system must be able to fulfill precisely — deleting only the requested individual's data, not an entire tenant's, and provably.

**hard delete** — Permanently and irrecoverably removing data from storage (as opposed to a soft delete / flag-based removal), typically required to satisfy legal deletion obligations or crypto-shredding guarantees.

**hybrid tenancy** — A deployment strategy that mixes isolation levels across a tenant base — e.g. small tenants share tables/schemas in a pooled system while large or high-compliance tenants get dedicated databases — rather than applying one isolation level uniformly.

**isolation ladder** — The spectrum of tenant isolation strategies ordered from least to most isolated: shared tables with a `tenant_id` column, shared database with separate schemas per tenant, then a fully separate database per tenant. Higher rungs cost more operationally but shrink blast radius and simplify some compliance asks.

**key rotation** — Periodically replacing an encryption key with a new one (and re-encrypting or re-wrapping data as needed) to limit the damage if a key is ever compromised, and to satisfy compliance requirements that mandate rotation on a schedule.

**leak test** — An automated test specifically designed to prove that one tenant's data is unreachable from another tenant's request context — e.g. attempting a cross-tenant read/write and asserting it's rejected or returns nothing.

**logical isolation** — Separating tenants' data using application- or database-level logic (row filters, schemas, permissions) while the underlying physical infrastructure (servers, disks) is shared — as opposed to physical isolation, where tenants run on genuinely separate hardware.

**migration fan-out** — The multiplying operational cost of a schema or infrastructure change when it must be applied once per tenant (per schema, or per database) instead of once globally, common once you're past the shared-table rung of the isolation ladder.

**multi-instance** — A deployment model where each tenant (or small tenant group) runs on its own entirely separate application deployment, not just a separate database — the most isolated and most operationally expensive option, one step beyond database-per-tenant.

**multi-tenancy** — An architecture where a single deployed system (application and/or database) serves multiple customers ("tenants"), each of whose data and configuration must be kept isolated from the others despite sharing underlying infrastructure.

**noisy neighbor** — A tenant whose usage pattern (heavy load, large queries, spiky traffic) degrades performance or availability for other tenants sharing the same infrastructure, because resources aren't sufficiently isolated or rate-limited between tenants.

**object-storage prefixing** — Scoping files/blobs in shared object storage (like S3) under a per-tenant key prefix (e.g. `tenant-123/uploads/...`) combined with access policies, so tenants can't list or read each other's objects.

**ORM global filter** — A feature of some ORMs that automatically appends a tenant (or other) filter to every query issued through that ORM, so developers can't accidentally write an unscoped query. Reduces reliance on every developer remembering to filter manually, though it can be bypassed by raw queries.

**per-tenant concurrency limit** — A cap on how many requests, jobs, or connections a single tenant may have in flight simultaneously, preventing one tenant's burst from consuming all shared capacity.

**per-tenant encryption key** — A distinct encryption key used for each tenant's data, so that compromising one key exposes only one tenant's data, and revoking/destroying a tenant's key (see crypto-shredding) can serve as an offboarding delete mechanism.

**per-tenant rate limit** — A cap on request throughput per tenant (e.g. requests per second) enforced independently per tenant, so one tenant hitting the API hard doesn't consume the budget shared by others.

**per-tenant search index** — A search index (e.g. Elasticsearch index or partition) scoped to a single tenant, or a shared index with mandatory tenant filtering on every query, so search results can't surface another tenant's documents.

**pool model** — An isolation level where all tenants share the same database and same tables, distinguished only by a discriminator column — the least isolated, cheapest-to-operate rung of the isolation ladder. Synonymous with the shared-table model.

**portability** — The property that a tenant's exported data is usable outside the vendor's system — documented format, no proprietary lock-in — so the tenant can actually migrate elsewhere with it.

**region pinning** — Configuring a specific tenant's data and/or compute to run only in a designated geographic region, the mechanism typically used to satisfy data residency requirements.

**Row-Level Security (RLS)** — A database feature (e.g. in PostgreSQL) that enforces row-visibility policies inside the database engine itself, so a query only returns rows belonging to the current tenant even if the application code forgot to add a `WHERE tenant_id = ...` clause. A defense-in-depth layer beneath the application's own scoping.

**schema-per-tenant** — The middle rung of the isolation ladder: one shared database instance, but each tenant gets its own schema/namespace within it. More isolated than shared tables, cheaper to operate than a database per tenant, though schema count can still become an operational burden at scale.

**scoped data-access layer** — A data-access layer (repository, query builder, or DB client wrapper) built so that tenant scoping is applied automatically and can't be forgotten — e.g. every method requires a tenant ID argument or reads it from context — rather than relying on each call site to remember to filter.

**session variable** — A value set on a database connection/session (e.g. Postgres's `SET app.current_tenant = '123'`) that RLS policies or queries can reference, used to tell the database which tenant the current session is acting on behalf of.

**shared-table model** — See pool model.

**silo model** — An isolation level where each tenant gets fully dedicated infrastructure — separate database and often separate application instances — the most isolated, most expensive rung of the isolation ladder.

**single-tenant** — A deployment where one instance of the system serves exactly one customer, with no shared infrastructure between customers at all. The default before multi-tenancy is introduced, and still used for the most compliance-sensitive or largest customers.

**SOC 2** — An audit framework/certification (Security, Availability, Confidentiality, Processing Integrity, Privacy trust principles) that B2B SaaS vendors commonly pursue to prove they have controls like tenant isolation, access management, and monitoring in place; often a prerequisite for enterprise contracts.

**subdomain routing** — Identifying a tenant from the subdomain of an incoming request (e.g. `acme.example.com` → tenant "acme"), one common mechanism for tenant resolution at the edge before a request reaches application logic.

**superuser bypass** — A database or application privilege level that bypasses tenant-scoping mechanisms like RLS (e.g. a Postgres superuser role ignores RLS policies by default). Necessary for admin/migration tasks, but dangerous if application code accidentally runs under it.

**tenant** — A customer (or customer organization) whose data and users are logically grouped and kept isolated from other customers within a shared system.

**tenant claim** — A piece of identity data (often in a JWT or session token) asserting which tenant the authenticated user belongs to, used as the authoritative source for tenant resolution during authenticated requests.

**tenant context** — The resolved identity of "which tenant is this request/job/query for," held somewhere accessible to the code that needs to scope its data access — e.g. in ambient request context, a function argument, or a session variable.

**tenant density** — How many tenants are packed onto a given unit of shared infrastructure (a database, a server). Higher density is cheaper per tenant but raises noisy-neighbor risk and blast radius per unit of infrastructure.

**tenant_id** — The literal identifier value used to tag a tenant's rows, cache keys, queue messages, and other resources throughout a system; the concrete instance of the discriminator column pattern.

**tenant isolation** — The overall property/goal that one tenant cannot access, affect, or infer another tenant's data or experience, achieved through some combination of the isolation ladder, RLS, scoping, and resource limits.

**tenant lifecycle** — The full sequence of states a tenant relationship goes through: provisioning, active use (including possible migration between isolation levels), and offboarding (including export and delete).

**tenant migration** — Moving a tenant from one isolation level to another (e.g. shared table → dedicated schema) or from one physical location to another (e.g. region change), typically involving dual-write, backfill, and cutover phases.

**tenant offboarding** — The process of ending a tenant relationship: exporting their data if entitled, then deleting it according to retention and legal obligations, and decommissioning any dedicated infrastructure.

**tenant provisioning** — The process of setting up a new tenant in the system: creating their schema/database/records, initial configuration, and any dedicated infrastructure their isolation tier requires.

**tenant quota** — A hard limit on how much of a resource (storage, API calls, seats, compute) a tenant is entitled to use, generally tied to their pricing tier.

**tenant resolution** — The process of determining which tenant an incoming request, job, or event belongs to — via subdomain, tenant claim in a token, request header, or similar — as the first step before any tenant-scoped logic runs.

**tenant-scoped background job** — A background/async job that carries tenant context with it (since it runs outside a request and can't rely on ambient request context set up by request middleware) so it applies the correct tenant scoping to whatever data it touches.

**tenant-scoping assertion** — A test or runtime check that explicitly verifies a given operation is correctly scoped to the intended tenant — the executable form of a leak test, sometimes also run as a lint/static check.

**throttling** — Deliberately slowing or delaying a tenant's requests once they exceed an allowed rate, as opposed to rejecting them outright — a softer complement to a hard per-tenant rate limit.

**tiering** — Assigning tenants to different service tiers (e.g. free, standard, enterprise) that come with different isolation levels, resource quotas, and rate limits, so infrastructure investment tracks revenue and risk.

**whale tenant** — A single very large tenant whose scale (data volume, traffic, or contractual weight) is disproportionate to the rest of the tenant base, often justifying its own dedicated isolation tier and driving the case for a hybrid tenancy strategy.
