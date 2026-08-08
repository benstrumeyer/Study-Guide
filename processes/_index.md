---
title: "Processes — How to Not Blow Everything Up"
type: index
tags:
  - type/index
  - topic/operations
---

# Processes — How to Not Blow Everything Up

> An operational-safety curriculum for engineers who own integrations and data in a fragmented, AI-glued SaaS estate carrying real user PII. The premise: build for reliability, change things safely, and when something breaks, own it and make it un-break-able. Every guide below is a full 10-rung ladder (beginner to mastery) with diagrams.

## The deep guides

- [Integration Reliability](./integration-reliability/_index.md) — Webhooks, Idempotency & Not Losing Data Between Systems
- [Hardening AI-Generated Code](./hardening-ai-generated-code/_index.md) — Shipping the 20% That Makes It Safe
- [MCP & Agent Governance](./mcp-agent-governance/_index.md) — Least Privilege, Human-Approval Gates & Audit
- [Data Migration Safety](./data-migration-safety/_index.md) — Expand/Contract, Backfills & Reconciliation
- [Backups & Disaster Recovery](./backups-and-disaster-recovery/_index.md) — RPO/RTO, Tested Restores & Point-in-Time Recovery
- [Safe Change](./safe-change/_index.md) — Blast Radius, Reversibility & Rolling Back in a Glue Stack
- [Incident Response for Integrations](./incident-response-for-integrations/_index.md) — When the Silent Failure Surfaces
- [Environments, Config & Deploy Safety](./environments-and-deploys/_index.md) — Build Once, Promote Many

## On-point guides that already exist (linked, not rebuilt)

These general ladders cover the same muscles from the broader workspace — drill them for depth:

- [Engineering Safely](../engineering-safely/_index.md) — the canonical blast-radius / reversibility ladder (the [Safe Change](./safe-change/_index.md) guide is its glue-stack re-cut).
- [Incident Response](../incident-response/_index.md) — the general outage playbook (see [Incident Response for Integrations](./incident-response-for-integrations/_index.md) for the silent-failure re-cut).
- [Environments](../environments/_index.md) — local→dev→staging→prod and parity (see [Environments, Config & Deploy Safety](./environments-and-deploys/_index.md)).
- [Release Management](../release-management/_index.md) · [CI/CD Pipelines](../cicd-pipelines/_index.md) — shipping safely.
- [Risk Management](../risk-management/_index.md) · [Decision Making](../decision-making/_index.md) · [Design Docs & ADRs](../design-docs-adrs/_index.md) — build-vs-buy and writing decisions down.
- [Secrets Management](../secrets-management/_index.md) · [OWASP Top 10](../owasp-top-10/_index.md) · [Threat Modeling](../threat-modeling/_index.md) · [Supply-Chain Security](../supply-chain-security/_index.md) — security as operations.
- [SLOs & Alerting](../slos-and-alerting/_index.md) · [OpenTelemetry](../opentelemetry/_index.md) · [Sentry](../sentry/_index.md) — observability for the named gap.
- [Testing in CI](../testing-in-ci/_index.md) · [Writing Good Tests](../writing-good-tests/_index.md) · [Quality Assurance](../quality-assurance/_index.md) — the green-pipeline promise.
- [The Only Engineer](../only-engineer/_index.md) — docs-as-survival, ruthless prioritization, translating eng↔business.

## How to use this collection

**Read order:** Integration Reliability → Safe Change → Incident Response for Integrations → Environments & Deploys (the uptime spine), then Hardening AI-Generated Code and MCP & Agent Governance (the differentiators), then Data Migration Safety and Backups & Disaster Recovery (the data-trust close).
