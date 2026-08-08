# Salesforce Platform Development

> Building on the Salesforce platform as a developer.

## The ladder

1. [The Platform as a Constrained Multi-Tenant Runtime](./lessons/L01-platform-as-constrained-runtime.md) — Why Salesforce is a shared metadata-driven runtime rather than an app server, and how every later constraint descends from that.
2. [Objects, Fields, and Relationships — The Schema Is the Application](./lessons/L02-schema-is-the-application.md) — Modeling the domain in metadata, where relationship choice determines lifecycle, sharing, and aggregation.
3. [Declarative-First and the Real Clicks-vs-Code Boundary](./lessons/L03-declarative-first-and-the-flow-boundary.md) — Flow as the only supported declarative automation tool, and the honest decision rule for when code is justified.
4. [Apex, Triggers, and the Trigger-Handler Pattern](./lessons/L04-apex-triggers-and-the-handler-pattern.md) — Writing Apex for a bulk-first execution context, with one trigger per object delegating to a testable handler.
5. [Governor Limits as the Defining Constraint](./lessons/L05-governor-limits-by-design.md) — The fixed per-transaction budget, bulkification as the only survivable style, and async as a fresh limit context.
6. [SOQL, SOSL, and Query Selectivity at Volume](./lessons/L06-soql-sosl-and-selectivity.md) — Relationship queries, index selectivity thresholds, and why a sandbox-fast query times out in production.
7. [The Security Model and the v67 User-Mode Shift](./lessons/L07-security-model-and-user-mode.md) — Object/field permissions, record access, and the API 67.0 change that made Apex enforce them by default.
8. [Lightning Web Components and the Legacy UI You Inherit](./lessons/L08-lwc-and-inherited-legacy-ui.md) — LWC as the modern UI layer over Lightning Data Service and Apex, with Aura and Visualforce as maintained legacy.
9. [Release Engineering, Packaging, and Data Migration](./lessons/L09-deployment-packaging-and-data-migration.md) — Source-tracked development with the sf CLI, unlocked packages versus change sets, and idempotent data loads.
10. [Architect Judgment — Extend, Integrate, or Build Outside](./lessons/L10-extend-integrate-or-build-outside.md) — Deciding what belongs on the platform, what belongs beside it, and how the two connect without hitting retirements.

## Reference

- [Rubric](./rubric.md) — rate yourself 1-10
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
- [Tools](./tools.md) — the instrument panel
- [Debug](./debug.md) — the debugging playbook
- [High-level lesson](./high-level-lesson.md) — the whole guide as one standalone file
