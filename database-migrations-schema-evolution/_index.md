---
title: Database Migrations & Schema Evolution
type: index
tags:
  - study-guide
  - data-lifecycle
  - database-migrations
  - schema-evolution
---

# Database Migrations & Schema Evolution

A 10-lesson study guide on shipping schema changes to a live, production database without downtime or data loss. It covers the expand-contract pattern, deploy/migrate decoupling, online schema change tooling, resumable backfills, and the cutover mechanics (dual writes, shadow reads, feature-flag flips) that make a migration safely reversible right up to the point of no return. The final lesson zooms out to org-level migration governance across teams sharing a database.

## Map

- [Rubric](./rubric.md) — self-assessment across 12 skill dimensions, from writing a single reversible migration to setting org-wide migration policy.
- [Concepts](./concepts.md) — the concept ladder from "what a migration is" to "governing migrations across an org."
- [Dictionary](./dictionary.md) — every term used across the lessons, defined.

## Lessons

1. [L01 - What a Migration Actually Is](./lessons/L01-what-a-migration-actually-is.md)
2. [L02 - Reading the Lock Behind the ALTER](./lessons/L02-reading-the-lock-behind-the-alter.md)
3. [L03 - Writing Migrations You Can Actually Undo](./lessons/L03-writing-migrations-you-can-undo.md)
4. [L04 - Decoupling Deploy From Migrate](./lessons/L04-decoupling-deploy-from-migrate.md)
5. [L05 - The Expand-Contract Pattern](./lessons/L05-the-expand-contract-pattern.md)
6. [L06 - Backfills: Moving Data Without Melting the Database](./lessons/L06-backfills-moving-data-safely.md)
7. [L07 - Choosing Your Online Schema Change Mechanism](./lessons/L07-choosing-online-schema-change-mechanism.md)
8. [L08 - Testing Migrations Like Production Code](./lessons/L08-testing-migrations-like-production-code.md)
9. [L09 - The Cutover: Dual Writes, Shadow Reads, and the Flip](./lessons/L09-the-cutover-dual-writes-shadow-reads.md)
10. [L10 - The Architect: Governing Migrations Across an Org](./lessons/L10-governing-migrations-across-an-org.md)
