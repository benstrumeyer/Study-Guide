---
title: Zero-Downtime Operations — Rubric
type: rubric
tags:
  - study-guide
  - zero-downtime-operations
---

# Rate Yourself 1-10

Zero-downtime work is judged by what stays up while you change it. Be ruthless: a technique you have only read about is not one you have. If you can do the thing described on a real, live system without looking it up or asking for hand-holding, you are at that level. If you have heard the term but would freeze during a mid-deploy incident, you are one level below.

---

## 1 — The Coexistence Problem
- You can explain why a running system can never change two coupled things atomically, and why old and new code always overlap during a deploy.
- You can say what "downtime" actually buys — a moment where nothing is coexisting — and why teams reach for it.
- You can point at a change and say "this would break if old and new ran at the same time" without looking it up.

## 2 — Parallel Change
- You can recite the expand → migrate → contract (parallel-change) shape and explain why the old shape stays intact until the very end.
- You can take a "rename this thing" request and sketch it as add-new / move-over / remove-old across separate steps.
- You know that skipping the contract step is the most common failure, not a shortcut.

## 3 — Compatible Changes
- You can classify a proposed change as additive-safe or breaking without a reference, for a schema, an API payload, or an event.
- You can write a reader that tolerates fields it doesn't recognize and missing fields it expects (a tolerant reader).
- You can explain backward vs forward compatibility and which one a mixed-version fleet needs.

## 4 — Deploy Mechanics
- You can contrast recreate, rolling, blue-green, and canary and pick one against explicit constraints (downtime tolerance, cost, rollback speed, statefulness).
- You can explain connection draining, graceful shutdown, and readiness vs liveness probes, and why skipping them turns "zero-downtime" into dropped requests.
- You can describe the coexistence window a rolling deploy creates and why it forces compatible code.

## 5 — Schema Expand
- You can add a column, index, or table to a live database without locking it, choosing non-blocking DDL (e.g. concurrent index builds, nullable adds) unaided.
- You can state the ordering rule between a schema migration and the code deploy that uses it, and why additive migrations ship first.
- You can spot a DDL statement that will rewrite or long-lock a large table before you run it.

## 6 — Batched Backfills
- You can design a backfill as a separate phase from the schema change — batched, throttled, checkpointed, and idempotent — so it survives a crash and resumes.
- You can size a batch and a throttle against production load instead of running one giant UPDATE.
- You can make a backfill safe to run repeatedly and concurrently with live dual-writes.

## 7 — Dual-Write, Dual-Read
- You can run a transition window that writes to both the old and new shape at once and keeps them consistent.
- You can shadow-read both paths and diff them to prove the new path is correct before trusting it.
- You can reason about the ordering and failure cases of a dual-write (one write succeeds, the other fails) and reconcile the drift.

## 8 — Flagged Cutover & Rollback
- You can gate the read/write cutover behind a flag so the flip is instant and instantly reversible, without a deploy.
- You can write numeric abort criteria before a cutover and name the exact step that becomes the point of no return.
- You can identify which parts of a parallel change can roll back and which can only roll forward, and plan the sequence so rollback stays possible as late as possible.

## 9 — API & Event Evolution
- You can evolve an API or event schema additively so producers and consumers on different versions stay mutually compatible during a rollout.
- You can sequence dependent deploys (a consumer must not require a capability its producer hasn't shipped) and design a deprecation window for it.
- You can handle clients you cannot force-upgrade (mobile apps, third parties) and keep the old contract alive until they drain.

## 10 — The Architect
- You can orchestrate a full multi-surface parallel change end to end — schema, API, events, and un-upgradeable clients — sequencing every step so old and new coexist at every intermediate moment.
- You can ship a column rename with zero downtime and track the contract-phase cleanup to completion rather than leaving orphaned scaffolding.
- You can judge when zero-downtime effort is not worth it and a short, honest maintenance window is the right call, and you make the safe parallel-change path the org's default.
