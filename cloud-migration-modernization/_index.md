# Cloud Migration & Application Modernization

This is a consultant's field manual for moving enterprise .NET and SQL Server workloads into Azure. It's for engineers who will sit in a migration program — as an implementer, a tech lead, or the person brought in to tell a sponsor the truth about a timeline — not for architects designing greenfield cloud systems from scratch. It assumes you can already read a .NET codebase and operate a SQL Server instance; what it adds is the judgment for moving those things live, under a deadline, without losing data or nerve.

The reasoning here is cloud-general — discovery, the 6 R's, dual-run reconciliation, cutover discipline, and program-level sequencing apply whether the target is Azure, AWS, or GCP. The worked examples are Azure and .NET specifically, because that's the concrete case this guide commits to.

What this deliberately does not cover: it is not a tour of Azure services (that's [../azure/_index.md](../azure/_index.md)) and it is not a database-schema-evolution guide (that's [../database-migrations-schema-evolution/_index.md](../database-migrations-schema-evolution/_index.md)). This guide is about the migration event and the program around it — the decisions, the tooling as of now, and the discipline that separates a migration from an incident.

## Start here

- [./rubric.md](./rubric.md) — how competence in this domain is actually assessed, tier by tier.
- [./concepts.md](./concepts.md) — the core ideas underpinning every lesson, named once so lessons can build on them.
- [./high-level-lesson.md](./high-level-lesson.md) — the whole guide compressed into one pass.
- [./dictionary.md](./dictionary.md) — terms, acronyms, and tool names defined precisely.
- [./tools.md](./tools.md) — the current tool landscape, including what was retired and when.
- [./debug.md](./debug.md) — what goes wrong in practice and how to diagnose it.

## The ladder

| Lesson | Tier | What you'll be able to do |
|---|---|---|
| [L01 — Why organizations migrate, and what actually goes wrong](./lessons/L01-why-migrate-what-goes-wrong.md) | Beginner | Separate the stated business case from the real driver, and recognize a migration as a change program with a technical payload. |
| [L02 — Discovery and assessment](./lessons/L02-discovery-and-assessment.md) | Novice | Build an application inventory that captures dependencies tooling can't see, using Azure Migrate and human interviews together. |
| [L03 — The 6 R's as a real decision, not a slide](./lessons/L03-six-rs-real-decision.md) | Novice | Choose Rehost/Replatform/Refactor/Repurchase/Retire/Retain per application, defensibly, and make the case for Retire. |
| [L04 — Migrating the database](./lessons/L04-migrating-the-database.md) | Intermediate | Pick a SQL target, choose an online or offline path, and validate the result with real reconciliation. |
| [L05 — Migrating the application](./lessons/L05-migrating-the-application.md) | Intermediate | Move a .NET Framework app onto modern .NET, know which pieces need a rewrite instead of a shim, and pick a hosting target that fits. |
| [L06 — Identity, networking, and hybrid connectivity](./lessons/L06-identity-networking-hybrid.md) | Intermediate | Trace the full packet path of a migrated app and fix the identity and DNS problems hybrid connectivity creates. |
| [L07 — The strangler fig and incremental modernization](./lessons/L07-strangler-fig-incremental.md) | Advanced | Modernize a system you can't stop, choosing seams that don't turn into a distributed monolith. |
| [L08 — Data safety, dual-run, and reconciliation](./lessons/L08-dual-run-and-reconciliation.md) | Advanced | Design dual-run and reconciliation as first-class deliverables with tolerances agreed before the numbers come in. |
| [L09 — Cutover](./lessons/L09-cutover.md) | Expert | Write and rehearse a cutover runbook with a pre-committed rollback trigger, and run the go/no-go meeting. |
| [L10 — Program-level judgment](./lessons/L10-program-level-judgment.md) | Master | Sequence a portfolio, stand up landing zones as a prerequisite, and deliver the honest timeline conversation in month two. |

## Companion guides

- [../azure/_index.md](../azure/_index.md) — the services tour this guide assumes; go there for depth on any specific Azure service mentioned here.
- [../csharp-dotnet/_index.md](../csharp-dotnet/_index.md) — the language and framework mechanics behind L05's .NET Framework-to-modern-.NET work.
- [../sql-server/_index.md](../sql-server/_index.md) — SQL Server internals and administration underlying the database targets discussed in L04.
- [../database-migrations-schema-evolution/_index.md](../database-migrations-schema-evolution/_index.md) — schema-change discipline for ongoing operation, distinct from the one-time platform migration covered here.
- [../zero-downtime-operations/_index.md](../zero-downtime-operations/_index.md) — the operational patterns that L07 and L09 lean on for keeping a system live during change.
- [../incident-response/_index.md](../incident-response/_index.md) — the response discipline that a botched cutover (L09) turns into.
- [../risk-management/_index.md](../risk-management/_index.md) — the framing for treating a migration program as a risk-bearing endeavor, referenced from L01.
- [../design-docs-adrs/_index.md](../design-docs-adrs/_index.md) — how to write down and defend the 6 R's decision from L03.
- [../reading-codebases/_index.md](../reading-codebases/_index.md) — the skill discovery (L02) depends on when the tooling's picture runs out.
- [../cloud-cost-finops/_index.md](../cloud-cost-finops/_index.md) — the ongoing cost discipline that L01's "optimize later" failure and L10's cost ownership both point back to.
