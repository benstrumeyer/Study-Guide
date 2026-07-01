---
title: "Occupational Hazards — The Staff Engineer's Process Rules"
type: index
tags:
  - type/index
  - topic/operations
  - topic/process
  - topic/staff-engineering
---

# Occupational Hazards — How Not to Blow Up Your Own Codebase

> ~208 specific, concise process rules for operating as a staff-level engineer without stepping on the landmines that quietly end careers, break production, or cost money. **The pattern behind every rule: the cost is asymmetric.** The careless path works 99 times out of 100; the 100th takes down prod, leaks data, or loses a customer. Staff engineers reflexively default to the safe move — these are those defaults, written down.

The origin of this list (the single-file version) is [venn/occupational-hazards](../venn/occupational-hazards.md); this collection is the sharpened, built-out canonical version — one folder per protection area.

## The 15 protection areas

| # | Area | Rules | Why it bites |
|---|------|-------|--------------|
| 1 | [Version Control & Source Code](./01-version-control/_index.md) | 14 | Git history is the one ledger everyone trusts, so a single force-push or leaked secret rewrites or compromises work for the whole team at once. |
| 2 | [Production & Deployments](./02-production-and-deployments/_index.md) | 15 | A deploy is the moment your code meets real traffic and real data, so an unwatched or unrollbackable ship turns a small bug into an outage you cannot reverse. |
| 3 | [Security](./03-security/_index.md) | 18 | Security failures are silent until they are catastrophic: one IDOR or public bucket leaks every customer's data and cannot be un-leaked. |
| 4 | [Code Review & Collaboration](./04-code-review-and-collaboration/_index.md) | 13 | Review is the team's last cheap chance to stop a bug, and a performative approval puts your name on the outage while teaching everyone that the gate is theater. |
| 5 | [Testing & Verification](./05-testing-and-verification/_index.md) | 13 | Tests are the only evidence a claim of 'it works' is true, and a green suite that exercises mocks instead of the system gives confidence precisely where there is none. |
| 6 | [APIs & System Boundaries](./06-apis-and-system-boundaries/_index.md) | 13 | An API is a promise to callers you cannot see, so a missing version, timeout, or idempotency key turns your maintenance into their outage and your retry into their double charge. |
| 7 | [Observability & On-Call](./07-observability-and-on-call/_index.md) | 13 | You cannot fix what you cannot see, so the gaps in logging and alerting only surface at 3am during the one incident where you needed them most. |
| 8 | [Dependencies & Supply Chain](./08-dependencies-and-supply-chain/_index.md) | 13 | Every dependency is code you ship but did not write, so one typosquatted package or unpinned bump can compromise your build the moment you are not looking. |
| 9 | [Concurrency & Distributed Systems](./09-concurrency-and-distributed-systems/_index.md) | 13 | Concurrent and distributed code fails only under timing and partial-failure conditions you cannot reproduce, so the race or double-write hides until production scale finds it. |
| 10 | [AI-Generated Code](./10-ai-generated-code/_index.md) | 14 | An AI gives you a confident draft from a fast junior who never says 'I'm not sure', so the 20% it gets subtly wrong ships invisibly unless you review it as adversarially as a stranger's PR. |
| 11 | [Data Migrations & Backfills](./11-data-migrations-and-backfills/_index.md) | 14 | Migrations rewrite the live source of truth in place, so a locking ALTER or a backfill the running code cannot read takes down the table and orphans data with no clean undo. |
| 12 | [Local Dev & Environments](./12-local-dev-and-environments/_index.md) | 13 | The wrong-environment mistake is one stray pointer or missing flag away at all times, so without guardrails a routine local command quietly executes against production. |
| 13 | [Estimation & Communication](./13-estimation-and-communication/_index.md) | 13 | Status and estimates are how an org plans around you, so a forecast treated as a promise or a slip surfaced too late destroys trust faster than any bug. |
| 14 | [Personal & Career Hazards](./14-personal-and-career-hazards/_index.md) | 13 | The career landmines compound silently over years, so the heroics, blame, and context-hoarding that look productive today are exactly what burn you out and cap your impact. |
| 15 | [Mental Models to Internalize](./15-mental-models-to-internalize/_index.md) | 16 | These are the reflexes that prevent whole categories of hazard at once, so internalizing them means you default to the safe move before you even name the specific risk. |

**Total: ~208 rules.** 🆕 = areas added in this build (AI-generated code, data migrations & backfills, local dev & environments, estimation & communication).

## How to use this

Don't memorize it — internalize the reflex: **before every action, ask what could go wrong and what it costs if it does.** Each area's folder ends in a **Pre-flight checklist** — the scannable version to glance at before a risky operation in that area.

When in doubt:
1. Ask in a channel before the destructive thing.
2. Run the read-only version first (`SELECT` before `DELETE`, `--dry-run` before the real run).
3. Know how to undo what you're about to do *before* you do it.
4. Tell someone what you're doing while you're doing it.

## Related

- [Processes — How to Not Blow Everything Up](../processes/_index.md) — the deep 10-rung ladders behind many of these areas (integration reliability, safe change, incident response, backups, migrations, environments).
- [Engineering Safely](../engineering-safely/_index.md) · [Only Engineer — Operational Safety](../only-engineer/lessons/L06-operational-safety.md) · [Software Engineering Fundamentals](../software-engineering-fundamentals/_index.md).
