# Azure Data Factory

This guide is for a senior .NET/SQL engineer with strong relational-database instincts and zero prior Azure Data Factory (ADF) experience, headed toward defending an enterprise Azure ETL architecture in a regulated wealth-management shop. It assumes you already know SQL, transactions, and batch-processing tradeoffs cold — what it teaches is ADF's object model, its enterprise-integration surface (SHIR, SSIS lift-and-shift, stored-proc transforms), and the operational and CI/CD discipline a regulated shop demands.

This is the enterprise Microsoft ETL stack, not the modern startup ELT stack. Where [../data-engineering-warehousing/_index.md](../data-engineering-warehousing/_index.md) covers the conceptual theory of extract/load/transform and the modern ELT-plus-dbt pattern, this guide covers the specific, real-syntax mechanics of ADF pipelines, triggers, integration runtimes, and the nightly-batch, on-prem-connected, audit-and-compliance-bound world that a wealth-management engagement actually lives in. Read that guide for the "why" of incremental loads and warehouse modeling; read this one for the "how" in ADF's object model and expression language.

## Start here

- [./rubric.md](./rubric.md) — how mastery at each rung is graded; check here before and after a lesson to know what "done" looks like.
- [./concepts.md](./concepts.md) — the core mental models (orchestrator-not-compute-engine, linked-service-vs-dataset, the factory-as-deployment-unit) laid out on their own, without lesson pacing.
- [./high-level-lesson.md](./high-level-lesson.md) — a single-pass overview of the whole ladder for a refresher or a pre-interview skim.
- [./dictionary.md](./dictionary.md) — quick lookup for ADF-specific terms and real expression-language syntax when you forget the exact form.
- [./tools.md](./tools.md) — the portal, Git integration, ADFUtilities, and monitoring surfaces you'll actually click through.
- [./debug.md](./debug.md) — common failure signatures (type-mapping drift, ForEach concurrency stalls, silent success behind a Failure branch) and how to diagnose them.

## The ladder

| Lesson | Tier | What you'll be able to do |
|---|---|---|
| [L01: What ADF Actually Is, and Its Object Model](./lessons/L01-what-adf-is-object-model.md) | Beginner | Name and place the six core ADF objects, and read the portal designer as a JSON front end. |
| [L02: Integration Runtimes — Azure, Self-Hosted, and SSIS](./lessons/L02-integration-runtimes.md) | Novice | Choose the right IR for a given connectivity requirement and brief an infrastructure team on what it needs. |
| [L03: The Copy Activity in Earnest](./lessons/L03-copy-activity.md) | Novice | Configure a Copy activity with the right mapping, staging, and fault-tolerance posture for a financial dataset. |
| [L04: Control Flow and the Metadata-Driven Pipeline](./lessons/L04-control-flow-metadata-driven.md) | Intermediate | Write real ADF expressions and build a metadata-driven parent/child pipeline off a control table. |
| [L05: Transformation Options and How to Choose](./lessons/L05-transformation-options.md) | Intermediate | Pick the right transform surface (Data Flow, stored proc, notebook, Function) and defend the choice on cost and maintainability grounds. |
| [L06: Incremental Loading, Idempotency, and Backfills](./lessons/L06-incremental-loading.md) | Intermediate | Wire a correct watermark loop, distinguish it from ADF's CDC resource, and reason about idempotent backfills. |
| [L07: Triggers, Windows, and the Nightly Batch Cycle](./lessons/L07-triggers-and-scheduling.md) | Advanced | Choose between schedule, tumbling-window, and event triggers and design an overnight cycle around a hard business window. |
| [L08: CI/CD, Environments, and the Factory as Deployment Unit](./lessons/L08-cicd-and-environments.md) | Advanced | Stand up a Git-to-ARM release pipeline with ADFUtilities and cope with the factory-as-deployment-unit constraint. |
| [L09: Monitoring, Failure Handling, and Operations](./lessons/L09-monitoring-and-operations.md) | Expert | Build monitoring, retry policy, and an honest-failure-branch pattern an ops owner can trust at 2am. |
| [L10: Architecture, Migration, and Judgment](./lessons/L10-architecture-and-judgment.md) | Master | Place ADF correctly against Synapse Pipelines, Fabric, Airflow, dbt, and Databricks, and design for a regulated shop. |

## Companion guides

- [../data-engineering-warehousing/_index.md](../data-engineering-warehousing/_index.md) — the conceptual ETL/ELT and warehouse-modeling theory this guide assumes and does not re-teach.
- [../sql-server/_index.md](../sql-server/_index.md) — the stored-proc transform target and control-table source that ADF orchestrates against in this stack.
- [../query-optimization/_index.md](../query-optimization/_index.md) — needed when a Copy or MERGE step is slow and the bottleneck is the SQL side, not ADF.
- [../data-modeling/_index.md](../data-modeling/_index.md) — for designing the staging and target schemas ADF pipelines load into.
- [../database-migrations-schema-evolution/_index.md](../database-migrations-schema-evolution/_index.md) — for handling source or target schema drift that breaks a Copy or MERGE contract.
- [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md) — the general CI/CD discipline that L08 applies specifically to ADF's Git-and-ARM release flow.
- [../secrets-management/_index.md](../secrets-management/_index.md) — Key Vault linked services and managed-identity patterns referenced in L08.
- [../reporting-and-analytics-backend/_index.md](../reporting-and-analytics-backend/_index.md) — the downstream consumer of the data ADF loads, relevant when the nightly batch window is driven by a reporting deadline.
