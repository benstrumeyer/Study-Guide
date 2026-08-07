# Multi-Tenancy

> Isolating customers in a shared system.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [What Multi-Tenancy Is](./lessons/L01-what-is-multi-tenancy.md) | What a tenant is, why B2B SaaS shares one system among many customers, and why a cross-tenant leak is contract-ending rather than just a bug. |
| 2 | [tenant_id and Shared Tables](./lessons/L02-tenant-id-shared-tables.md) | The cheapest isolation model — every row carries a tenant_id and every read and write filters on it — and why one forgotten WHERE clause is a full breach. |
| 3 | [The Isolation Ladder](./lessons/L03-the-isolation-ladder.md) | The spectrum from shared tables to schema-per-tenant to database-per-tenant (pool/bridge/silo), traded off by blast radius, cost, density, and operational overhead. |
| 4 | [Tenant Context from Trust](./lessons/L04-tenant-context-from-trust.md) | Resolving which tenant a request belongs to from trusted signals, never a client-supplied ID, and propagating that context safely through every layer. |
| 5 | [Row-Level Security and Unforgettable Scoping](./lessons/L05-row-level-security.md) | Pushing the tenant filter beneath the application with database RLS or a mandatory scoped data layer so it cannot be forgotten, and testing its failure modes under pooling and privileged roles. |
| 6 | [Tenant-Scoped Everything](./lessons/L06-tenant-scoped-everything.md) | Enforcing tenant isolation across every subsystem beyond the primary database — caches, background jobs, search, object storage, rate limits, and logs. |
| 7 | [Noisy-Neighbor Control](./lessons/L07-noisy-neighbor-control.md) | Preventing one tenant's load from degrading everyone else's in a shared pool via per-tenant quotas, fair scheduling, throttling, tiering, and whale isolation. |
| 8 | [Per-Tenant Encryption and Data Residency](./lessons/L08-per-tenant-encryption-residency.md) | Compliance-driven isolation: per-tenant and customer-managed encryption keys, crypto-shredding for deletion, and pinning a tenant's data and processing to a required region. |
| 9 | [Migrating Between Isolation Levels](./lessons/L09-migrating-isolation-levels.md) | Moving a tenant up or down the isolation ladder with zero downtime and no cross-contamination via dual-write, backfill, verify, and cutover, plus per-tenant migration fan-out. |
| 10 | [Tenant Lifecycle and Multi-Tenancy Architecture](./lessons/L10-tenant-lifecycle-and-architecture.md) | Tenancy as a first-class lifecycle (provisioning, offboarding, export, verifiable hard-delete) and a provable, system-wide architecture with a control-plane/data-plane split. |
