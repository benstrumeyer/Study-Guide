---
title: Database Migrations & Schema Evolution — Design Spec
type: design
tags:
  - study-guide
  - database-migrations
---

# Design Spec

**Slug:** `database-migrations-schema-evolution`
**Cluster:** `data-lifecycle`

**Scope:** Zero-downtime migrations, expand-contract pattern, online schema change, backfills, reversibility/rollback, migration testing, decoupling deploy from migrate.

## Lesson Sequence

| # | Title | One-liner | Artifact |
|---|---|---|---|
| 1 | What a Migration Actually Is | Turn an ad hoc schema tweak into a checked-in, ordered migration file with a tracked history table. | A numbered migration file (e.g. `0007_add_orders_status.sql`) plus the `schema_migrations` history table it registers against. |
| 2 | Reading the Lock Behind the ALTER | Learn which DDL operations take full table locks vs metadata-only locks, and why a routine `ALTER TABLE` can take down a live service. | An annotated lock-risk table for Postgres/MySQL covering `ADD COLUMN`, `ADD COLUMN NOT NULL DEFAULT`, `ADD INDEX`, `ALTER TYPE`, and `DROP COLUMN`. |
| 3 | Writing Migrations You Can Actually Undo | Pair every forward migration with a real, tested down migration, and learn to recognize the operations that can't be undone. | A migration pair (`up.sql`/`down.sql`) for a column change plus a one-page "is this reversible?" decision checklist. |
| 4 | Decoupling Deploy From Migrate | Model deploy and migrate as two independent axes and design code that tolerates both the old and new schema during the gap between them. | A compatibility matrix (old-code × old-schema, old-code × new-schema, new-code × old-schema, new-code × new-schema) for one real change, with pass/fail marked per cell. |
| 5 | The Expand-Contract Pattern | Ship a schema change as three separate, independently deployable steps — expand, migrate, contract — instead of one risky cutover. | A 3-PR sequence (expand: add new column + dual write; migrate: backfill + read from new; contract: drop old column) for a real column rename. |
| 6 | Backfills: Moving Data Without Melting the Database | Separate the data migration from the schema migration and run it as a batched, throttled, resumable background job. | A backfill job design doc specifying batch size, throttle/sleep interval, checkpoint column, and resume-after-crash behavior. |
| 7 | Choosing Your Online Schema Change Mechanism | Decide, for a given ALTER, whether native online DDL, a trigger/shadow-table online-schema-change tool, or an application-level expand-contract is the right mechanism. | A decision tree/checklist mapping (table size, engine, operation type) to (native DDL / gh-ost-style tool / app-level expand-contract). |
| 8 | Testing Migrations Like Production Code | Gate every migration in CI with up/down tests, data-integrity assertions, and a rehearsal run against production-shaped data. | A CI migration-test job (applies up, asserts row counts/constraints, applies down, re-applies up) plus a staging rehearsal runbook. |
| 9 | The Cutover: Dual Writes, Shadow Reads, and the Flip | Verify a migration is safe before fully committing to it by dual-writing, shadow-comparing reads, and gating the final flip behind a feature flag. | A cutover plan doc: dual-write window length, shadow-read diff metric, flag-flip criteria, and the instant-revert switch. |
| 10 | The Architect: Governing Migrations Across an Org | Design the review process, shared runbooks, and tooling investment that keep hundreds of migrations across many teams and services safe by default. | An org-level migration governance doc: required review checklist, ownership model for shared tables, escalation path for a bad migration in prod, and a roadmap for a self-service migration tool. |

## Rubric Dimensions (12)

1. Can write a versioned, reversible migration file for a routine change without help
2. Can predict which DDL operations will lock/block a live table on a given engine
3. Can design a deploy/migrate compatibility window (N-1/N+1) for a breaking schema change
4. Can execute a full expand-contract sequence across multiple deploys
5. Can design and run a safe, resumable backfill on a large table
6. Can choose the right online-schema-change mechanism for a given table/operation
7. Can write CI tests and a rehearsal process that catch a broken migration before prod
8. Can design a dual-write/shadow-read cutover with a real revert path
9. Can recognize the point of no return in a migration and plan the rollback around it
10. Can review someone else's migration PR and catch lock/reversibility/compatibility issues
11. Can coordinate a schema change across multiple services/teams sharing a database
12. Can set org-level migration policy/tooling that scales beyond one team

## Dictionary Terms (23)

expand-contract (parallel change), backfill, online schema change, DDL lock (ACCESS EXCLUSIVE / metadata lock), gh-ost, pt-online-schema-change (pt-osc), forward migration, down migration, idempotent migration, schema_migrations table, dual write, shadow read, feature flag gating, N-1/N+1 compatibility, zero-downtime migration, table rewrite, metadata-only change, point of no return, migration rehearsal, cutover, checkpointed batch job, additive schema change, destructive migration.

## Related Guides

- [database-internals](../database-internals/_index.md)
- [relational-databases](../relational-databases/_index.md)
- [postgresql](../postgresql/_index.md)
- [sql-server](../sql-server/_index.md)
- [indexes](../indexes/_index.md)
- [query-optimization](../query-optimization/_index.md)
- [backend-architecture-patterns](../backend-architecture-patterns/_index.md)
- [microservices](../microservices/_index.md)
- [release-management](../release-management/_index.md)
- [cicd-pipelines](../cicd-pipelines/_index.md)
- [testing-in-ci](../testing-in-ci/_index.md)
- [incident-response](../incident-response/_index.md)
- [sre-reliability-engineering](../sre-reliability-engineering/_index.md)
- [background-jobs](../background-jobs/_index.md)
- [distributed-systems](../distributed-systems/_index.md)
- [data-modeling](../data-modeling/_index.md)

## Missing Concept Guides

None flagged in the design spec.
