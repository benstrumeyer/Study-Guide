# Backups & Disaster Recovery — RPO/RTO, Tested Restores & Point-in-Time Recovery — Rubric

## How to use this

Rate yourself 1–10 on each dimension below. Be honest — this maps directly to the 10 rungs in the guide. A score of 1–3 means you can name the concept but would struggle under pressure. A score of 8–10 means you could defend the decision to a skeptical non-technical owner and execute it without a script. Find your lowest scores first: those are your highest-leverage study targets before the interview.

---

## Backups vs Snapshots vs Replication

**1–3 (low):** Uses the three terms interchangeably and believes "we have replication" means the data is backed up; cannot say what disaster each mechanism does not protect against.

**8–10 (high):** Instantly maps each mechanism to the specific disaster it does and does not cover, and can explain why a same-tenant snapshot or a live replica is no defense against a mass delete, a bad migration, or a compromised account.

Moving up looks like: forcing yourself to answer "what exact scenario does this NOT protect against?" for each mechanism before claiming coverage.

---

## RPO/RTO Literacy

**1–3 (low):** Treats "do we have backups" as a yes/no question; cannot put a number on acceptable data loss or downtime, or confuses the two.

**8–10 (high):** Defines RPO and RTO crisply, places both on an incident timeline, and frames them as business decisions about who is harmed — driving capture frequency from RPO and restore tooling from RTO.

Moving up looks like: practicing the habit of asking "what is the RPO here, and who decided that?" before touching any backup policy.

---

## Per-System Tiering

**1–3 (low):** Applies one blanket backup policy to everything, or protects the cosmetic as hard as the irreplaceable; can't say where a fact's system of record lives.

**8–10 (high):** Tiers assets by harm (Tier 0/1/2), assigns RPO/RTO per tier, identifies each fact's system of record, and catches AI-generated glue silently promoting a cache to an authoritative store.

Moving up looks like: building a one-page asset inventory that names each system, its tier, its system of record, and its current RPO/RTO — before writing a single backup rule.

---

## Backup Mechanics (Full / Incremental / Differential / WAL)

**1–3 (low):** Knows only "a backup"; unaware of the capture-cost-vs-restore-complexity tradeoff or what the WAL is for.

**8–10 (high):** Designs an affordable schedule that meets the RPO, understands why long incremental chains are fragile, and explains how a base backup plus WAL enables near-continuous capture.

Moving up looks like: sketching a sample weekly-full / daily-differential / continuous-WAL schedule and tracing the exact restore steps, including how many files you must touch for each failure scenario.

---

## Point-in-Time Recovery

**1–3 (low):** Assumes PITR exists, doesn't know the retention window is finite, and can't pick a recovery target.

**8–10 (high):** Explains base+WAL replay stopping at a chosen instant, confirms the PITR window against worst-case detection lag, distinguishes logical from physical, and writes a deliberate recovery-target play for a real corruption scenario.

Moving up looks like: identifying the actual PITR window on every Tier-0 system today and verifying it outlasts the realistic time-to-detect for the most likely corruption scenario.

---

## 3-2-1, Retention, and Immutability

**1–3 (low):** Keeps all copies in one account/project, sets retention by guesswork, and has no write-once copy.

**8–10 (high):** Lays out three copies across two media with one offsite, sizes retention to outlive detection lag, and designates an immutable/object-locked copy with a clear rationale.

Moving up looks like: auditing where every backup currently lives, confirming at least one copy is on a separate trust boundary, and adding object-lock or WORM protection with an explicit expiry calculation.

---

## Tested Restores

**1–3 (low):** Trusts that the backup job's green checkmark means a restorable backup; has never actually restored.

**8–10 (high):** Runs periodic restore drills on isolated copies that measure validity, real RTO, real RPO, and functional recovery, rehearses the human credential/ownership steps, and tracks a last-passed date.

Moving up looks like: scheduling and completing one full restore drill — not a dry-run, an actual restore to a sandboxed environment — and documenting every gap between the expected and observed RTO.

---

## Behavior vs Data Recovery

**1–3 (low):** Thinks restoring the database is the whole job; would roll data back under current code without a second thought.

**8–10 (high):** Treats code+data as the unit of recovery, anticipates forward-only-migration corruption, prefers roll-forward-with-a-fix when rollback is unsafe, and names which integrations would desync on a data-only rollback.

Moving up looks like: for each Tier-0 system, listing any schema migrations run in the last 90 days and checking whether a data-only rollback past those migrations would be safe or would silently corrupt referential integrity.

---

## Blast Radius & Ransomware Resilience

**1–3 (low):** Counts replicas and same-tenant snapshots as protection against an attacker; backups are reachable by the same credentials as production.

**8–10 (high):** Maps what a single compromise can destroy, guarantees a surviving immutable/air-gapped copy on a separate trust boundary, applies least-privilege so agents/sync jobs can't reach backups, and adds a human-approval gate before destructive actions.

Moving up looks like: drawing the credential boundary around every backup store and asking "could an attacker who has our production service account reach and delete this?" — then closing every gap where the answer is yes.

---

## PII / Regulatory Stakes

**1–3 (low):** Treats panel PII, COPPA-exposed minor data, and biometric video like any other rows; unaware that unrecoverable loss is human and regulatory harm.

**8–10 (high):** Elevates consented PII to the strictest tier, reasons about COPPA and biometric exposure in retention/immutability choices, and can articulate why losing a participant's consented history is existential, not just inconvenient.

Moving up looks like: identifying every field that constitutes PII, minor data, or biometric data in the research panel estate, and confirming that each has a stricter-than-default backup tier, retention window, and access control — documented and defensible to a regulator.

---

## Recovery Runbook & Ownership

**1–3 (low):** Recovery lives in one person's head; no written procedure, no named owners, no proof anyone could execute it under stress.

**8–10 (high):** Produces a detect-decide-restore-verify-resume runbook with per-system targets, credentials, drill cadence, and named owners — legible enough that a non-technical owner believes every Tier-0 system has a proven way back.

Moving up looks like: writing the runbook for even one Tier-0 system end-to-end, then handing it to someone unfamiliar with the system and watching where they get stuck — those gaps are the runbook's next revision.

---

## Executive Defense & Synthesis

**1–3 (low):** Frames backups as IT overhead and can't justify the cost; the pieces (tiering, PITR, immutability, drills) exist in isolation if at all.

**8–10 (high):** Assembles a coherent program where each piece reinforces the next, defends DR to a skeptical non-technical owner as insurance for the moat, and shows the trend (current RPO/RTO, passing drills, immutable copies, runbooks) that proves it works.

Moving up looks like: preparing a one-page program summary — current state, gaps, next three actions, cost/risk framing — and practicing saying it aloud in two minutes to someone who does not know what a WAL is.
