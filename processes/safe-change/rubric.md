# Safe Change — Blast Radius, Reversibility & Rolling Back in a Glue Stack — Rubric

## How to use this

Rate yourself 1–10 on each dimension below, being honest rather than aspirational. A score maps directly to the ladder rungs in concepts.md: 1–2 is Beginner, 3–4 is Novice, 5–6 is Intermediate, 7–8 is Advanced, 9–10 is Expert/Master. Find your lowest two or three scores — those are the rungs to study first. The goal is not a perfect 10 everywhere; it is having no dimension below a 5 before you touch anything involving participant PII or a live integration.

---

## 1. Two-axis sizing (radius x reversibility)

**1–3 (low):** Talks about risk as one vague blob; can't say how far a change spreads or how hard it is to undo, and treats "it's a small change" as if that settles safety.

**8–10 (high):** Instantly places any change on both axes, names the deadly wide-and-irreversible quadrant, and consciously drags changes out of it before acting.

Moving up means practicing the two-question habit — "how many systems/records does this touch?" and "what does undo actually cost?" — until it becomes reflex before any action, not reflection after.

---

## 2. Door classification & spotting masquerades

**1–3 (low):** Assumes "soft delete" and "rollback" mean recoverable; trusts an undo button without checking what it actually restores.

**8–10 (high):** Reflexively asks whether the prior state is truly recoverable, traces the downstream chain, and catches zero-retention soft-deletes and orphaning rollbacks before running them.

Moving up means reading the actual implementation of every "undo" mechanism you encounter — once you catch one masquerade, the habit of checking sticks.

---

## 3. Read-before-write discipline

**1–3 (low):** Runs DELETE/UPDATE straight from an AI-generated snippet without counting or reading the selector.

**8–10 (high):** Always COUNTs and scoped-SELECTs first, narrows the selector to shrink radius, and independently verifies the targeting before mutating.

Moving up means building the COUNT-then-SELECT-then-mutate sequence into muscle memory so that skipping it feels wrong rather than efficient.

---

## 4. Rollback-first sequencing

**1–3 (low):** Changes first and thinks about recovery only after something breaks; backups are assumed, never tested.

**8–10 (high):** Treats the verified snapshot as step zero, can produce the exact restore command, and has actually confirmed the backup restores before touching prod.

Moving up means running a restore drill on a non-prod environment at least once, so you have a lived experience of "the snapshot works" rather than a belief that it probably does.

---

## 5. Staged rollout design

**1–3 (low):** Ships to everyone at once, or "phases" a rollout but advances on a timer regardless of what the numbers say.

**8–10 (high):** Designs canary -> 1/10/50/100 with a feature-flag kill switch and advances only when named metrics clear explicit thresholds.

Moving up means defining the go/no-go metric before the rollout starts, not after you are already looking at numbers and rationalizing.

---

## 6. Observability & silent-failure detection

**1–3 (low):** Equates "deploy succeeded" and "no errors" with healthy; a sync that 200s but writes nothing would go unnoticed for days.

**8–10 (high):** Watches data-flowing/correct/ACKed signals against a baseline, runs a synthetic canary through the whole estate, and treats detection time as part of blast radius.

Moving up means identifying at least one silent-failure mode in your current integration estate and instrumenting a business-outcome metric (records written, webhooks ACKed) rather than just an HTTP status.

---

## 7. Script safety (idempotency, guards, force-class)

**1–3 (low):** Writes/runs scripts that double-apply on re-run, have no prod guard, and applies infra plans without scanning for destroy/replace.

**8–10 (high):** Makes scripts idempotent and guarded, uses --force-with-lease over --force, and stops on any destroy/replace/truncate/cascade keyword.

Moving up means auditing one existing script for idempotency and adding a prod guard, so you can feel what "safe to re-run" concretely requires versus what you had before.

---

## 8. Human process for the deadly quadrant

**1–3 (low):** Does wide, irreversible work solo, at any hour, with no premortem.

**8–10 (high):** Runs a premortem, picks a low-traffic change window, and enforces the two-person rule precisely for wide-and-irreversible ops.

Moving up means writing a single premortem for an upcoming change — even a short one — so you experience how a structured "what could go wrong" surfaces things solo confidence misses.

---

## 9. Controls wired into tooling

**1–3 (low):** Relies on remembering to be careful; safety lives only in individual discipline.

**8–10 (high):** Bakes least-privilege, a human-approval gate, and an append-only audit log into the tools so the safe path is the default and the dangerous action is blocked by default.

Moving up means identifying one recurring manual safety check in your workflow and replacing it with a tooling constraint — the check stops depending on the person remembering.

---

## 10. Calibration / proportionality

**1–3 (low):** Either no friction anywhere or heavy gates on everything, breeding shadow workarounds.

**8–10 (high):** Applies friction proportionally — heavy on the dangerous 5%, frictionless on the safe 95% — and can justify each control's placement.

Moving up means mapping your current controls to a rough risk tier and asking honestly whether the high-friction controls are on high-risk actions or just on whatever someone complained about last.

---

## 11. Communicating safety to a non-technical leader

**1–3 (low):** Defends controls in jargon or as "best practice", leaving the operations owner thinking it just makes the team slower.

**8–10 (high):** Explains controls as calibrated friction that makes the team faster, maps each to a concrete business risk, and earns the leader's trust in plain language.

Moving up means practicing the one-sentence version of each control — "we pause here because one wrong delete could wipe a participant's consent history and we'd have no record" — until you can say it without reaching for technical vocabulary.

---

## 12. PII / participant-safety judgment

**1–3 (low):** Treats a participant-data export or consent-flag change like any other write.

**8–10 (high):** Recognizes participant PII, consent, and COPPA/biometric exposure as raising both axes, and applies the strongest controls there automatically.

Moving up means explicitly labeling any data model field that touches participant identity, consent status, age, or biometric data, and verifying that your highest-friction controls land on those paths first.
