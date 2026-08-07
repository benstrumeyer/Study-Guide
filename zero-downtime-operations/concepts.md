---
title: Zero-Downtime Operations — Concepts
type: concepts
tags:
  - study-guide
  - zero-downtime-operations
---

# The Route Up

One discipline runs through this whole guide: **parallel change** (expand-contract). Because a live system can never swap two coupled things atomically, every change must be staged so the old shape and the new shape coexist — in the database, in the API, in event streams, and across clients you don't control — until the last reader has moved and the old shape can finally be removed. Each rung assumes only the ones before it. The capstone is the canonical exam question: ship a column rename with zero downtime.

---

## 1. The Coexistence Problem
**Cluster:** Live systems can't change atomically; during any deploy old and new code run simultaneously; downtime as the naive escape hatch that buys an empty, coexistence-free moment; coupled changes as the thing you can never flip at once; why "just deploy it" breaks under load.

**Handle:** In a running system there is no single instant when everything is the new version — so design as if old and new are always shaking hands.

[Lesson →](./lessons/L01-the-coexistence-problem.md)

---

## 2. Parallel Change
**Cluster:** The expand → migrate → contract shape; additive-first, never transform in place; the old shape stays fully intact until nothing reads it; each beat is an independent, deployable step; skipping contract as the dominant failure mode (leftover scaffolding, not a shortcut).

**Handle:** Never rename — add the new, move everyone over, then remove the old, as three separate moves.

[Lesson →](./lessons/L02-parallel-change-expand-contract.md)

---

## 3. Compatible Changes
**Cluster:** Additive-safe vs breaking changes across schema, API payloads, and events; backward vs forward compatibility; the tolerant reader (ignore unknown fields, cope with missing ones); what a mixed-version fleet actually requires; adding is safe, removing/renaming/tightening is not.

**Handle:** Only adds are free — a live system forgives new fields and punishes removed or renamed ones.

[Lesson →](./lessons/L03-compatible-changes.md)

---

## 4. Deploy Mechanics
**Cluster:** Recreate, rolling, blue-green, and canary strategies and their trade-offs; the coexistence window a rolling deploy creates; connection draining and graceful shutdown; readiness vs liveness probes and health checks; load-balancer behavior; double-capacity cost of blue-green vs the gradual exposure of canary.

**Handle:** How bytes reach the fleet decides how long old and new must shake hands — and draining is what keeps in-flight requests from being dropped mid-handshake.

[Lesson →](./lessons/L04-deploy-mechanics-rolling-blue-green-canary.md)

---

## 5. Schema Expand
**Cluster:** Additive migrations as the expand step; non-locking DDL (nullable column adds, concurrent index builds); DDL that rewrites or long-locks a large table and how to avoid it; the ordering rule — additive migration ships before the code that uses it; separating schema change from data change.

**Handle:** Expand the schema before the code that needs it, and only with changes that don't take a lock a live table can't afford.

[Lesson →](./lessons/L05-schema-expand-safe-ddl.md)

---

## 6. Batched Backfills
**Cluster:** Backfill as a phase distinct from the schema change; batched, throttled, checkpointed, idempotent, resumable jobs; sizing batch and throttle against production load; surviving a crash mid-run; running safely alongside live dual-writes; never one giant UPDATE.

**Handle:** Moving the existing rows is its own job — do it in small, resumable bites that a crash can't lose and production traffic can't feel.

[Lesson →](./lessons/L06-batched-backfills.md)

---

## 7. Dual-Write, Dual-Read
**Cluster:** The transition window; writing to both old and new shapes at once and keeping them consistent; shadow-reading both paths and diffing to prove correctness before trusting the new one; partial-write failure (one side succeeds, one fails) and reconciliation; ordering of the two writes.

**Handle:** Write to both, read from both and compare — prove the new path in the shadow of the old before you bet on it.

[Lesson →](./lessons/L07-dual-write-dual-read.md)

---

## 8. Flagged Cutover & Rollback
**Cluster:** Gating the read/write switch behind a feature flag for an instant, deploy-free flip; kill-switch revert; pre-agreed numeric abort criteria; the point of no return and roll-forward-only territory; which step of a parallel change is reversible; sequencing so rollback stays possible as late as possible; the contract step as the irreversible one.

**Handle:** The cutover is a switch you can flip back in seconds — until the contract step removes the old shape and there's no going back.

[Lesson →](./lessons/L08-flagged-cutover-and-rollback.md)

---

## 9. API & Event Evolution
**Cluster:** Evolving APIs and event schemas additively so producers and consumers on different versions stay mutually compatible; versioning and schema registries; dependency ordering of dependent deploys (consumer never requires what the producer hasn't shipped); deprecation windows; clients you can't force-upgrade (mobile, third parties) and keeping the old contract alive until they drain.

**Handle:** Parallel change reaches past your database — the same add-then-remove discipline governs every API and event contract, especially for the clients you'll never get to redeploy.

[Lesson →](./lessons/L09-evolving-apis-and-events.md)

---

## 10. The Architect
**Cluster:** Orchestrating a full multi-surface parallel change end to end — schema + API + events + un-upgradeable clients — sequenced so old and new coexist at every intermediate moment; the canonical zero-downtime column rename; tracking contract-phase cleanup to completion; judging when a short honest maintenance window beats the cost of zero downtime; making the safe parallel-change path the org default.

**Handle:** Master the whole choreography — rename a column with zero downtime across every surface — and know when the honest answer is a five-minute maintenance window instead.

[Lesson →](./lessons/L10-orchestrating-multi-surface-change.md)
