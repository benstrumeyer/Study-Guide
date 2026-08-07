---
title: Database Migrations & Schema Evolution — Concepts
type: concepts
tags:
  - study-guide
  - database-migrations
---

# Concept Ladder

The route up, one rung at a time.

1. **Migrations-as-versioned-code** — Schema changes stop being ad hoc `ALTER` statements typed into a console and become checked-in, ordered files, tracked against a history table so every environment knows exactly which changes it has applied.
2. **DDL locking and blocking risk** — Not all schema changes cost the same: some are metadata-only, others rewrite the whole table and hold a lock that blocks reads or writes for the duration. Knowing which is which per engine is what keeps a routine `ALTER` from taking down a live service.
3. **Forward vs. reversible migrations** — Every forward migration should have a matching "down" migration, but not everything can actually be undone — dropped columns and lost data don't come back, so reversibility has to be evaluated operation by operation.
4. **Rollback strategy and the point of no return** — Once a migration is irreversible, "rollback" stops being an option and "roll forward" becomes the only path — the skill is recognizing exactly where that line sits before you cross it.
5. **Deploy-migrate decoupling** — Application deploys and schema migrations are two independent axes, not one atomic event. There's a window where old code and new code both have to work against whatever schema is currently live (N-1/N+1 compatibility).
6. **Expand-contract pattern** — Instead of one risky cutover, a breaking schema change is spread across three independently deployable steps: expand (add, additive-only), migrate (move data, switch reads), and contract (remove the old, now-unused shape).
7. **Backfills as a separate phase** — Moving existing data into a new shape is its own operation, distinct from the schema change itself, and needs to run as a batched, throttled, checkpointed job so it doesn't overload the database or die un-resumably mid-run.
8. **Online schema change tooling** — For large tables, the choice isn't just "run the ALTER" — it's deciding between an engine's native online DDL, a trigger/shadow-table tool like gh-ost or pt-osc, or handling it entirely at the application level via expand-contract.
9. **Migration testing and rehearsal** — A migration is production code and deserves the same rigor: CI gates that apply it, assert data integrity, and reverse it, plus a rehearsal run against production-shaped data before it ever touches prod.
10. **Dual writes and shadow verification** — Before fully committing to a new schema or data path, write to both the old and new paths simultaneously and compare reads between them to prove the new path is correct without betting the system on it.
11. **Cutover and feature-flag gating** — The final flip from old to new is gated behind a flag with a defined, instant revert switch, so cutover becomes a monitored, reversible event rather than a one-way leap.
12. **Org-level migration governance** — At scale, individual discipline isn't enough — an org needs a review process, clear ownership of shared tables, cross-team coordination norms, and tooling investment so safe migrations are the default, not the exception.
