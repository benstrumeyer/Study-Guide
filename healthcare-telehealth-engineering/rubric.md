---
tags: [healthcare, hipaa, telehealth, phi, security, compliance, rubric]
---

# Healthcare & Telehealth Engineering — Self-Assessment Rubric

**Education, not legal or compliance advice.** This guide teaches how to *think* like an engineer who builds on Protected Health Information (PHI). It does not tell you whether any specific system is HIPAA-compliant — that is a determination for your organization's counsel, privacy officer, and security officer. Nothing here is a substitute for a real risk analysis, a real Business Associate Agreement, or professional legal review.

**Rate yourself 1–10.** Be honest about what you can actually *design, defend, and operate under questioning* — not what you have read once. The four bands: **1–3 Beginner** (knows the words), **4–6 Practitioner** (can apply the discipline to one real system), **7–8 Advanced** (can scope what a control does and does not cover, and design across trade-offs), **9–10 Architect** (runs PHI safety as a governed, org-wide program).

Score yourself per band using the behavioral descriptors below. Your real level is the highest band where *most* descriptors are honestly true of your day-to-day work.

---

## 1–3 — Beginner (knows the vocabulary)

- Can say "PHI" and "HIPAA" but is fuzzy on what actually counts as PHI, or would guess wrong on identifiers like IP address, device ID, or full-face photo.
- Assumes HIPAA "applies to healthcare" without being able to say whether it applies to *your* company, and in what role (covered entity vs business associate vs neither).
- Treats "we use HTTPS" or "the data is encrypted" as the whole answer to security, without distinguishing at-rest from in-transit or knowing where the keys live.
- Thinks compliance is Legal's job and shows up after the system is built, not a set of decisions made in the code editor.

## 4–6 — Practitioner (can apply it to one real system)

- Can classify the fields of one real schema as PHI or not, and explain minimum-necessary in terms of a specific query or API response.
- Knows every vendor that touches your PHI needs a Business Associate Agreement, and can name at least one such vendor and what data it receives.
- Can implement the core technical safeguards on one service — encryption at rest and in transit, unique per-user identity, role-based access to PHI, and an audit log that records who read what.
- Understands the telehealth basics: that a video session and its waiting room carry PHI, that consent and recording have to be handled deliberately, and that the media path matters.
- Knows a breach has a notification obligation and that de-identified data is treated differently, even if fuzzy on the exact mechanics.

## 7–8 — Advanced (scopes controls and designs trade-offs)

- Produces a data-flow map for a PHI element across DB, cache, logs, backups, analytics, and vendors — and can say for each hop whether a BAA and encryption are in place.
- Can articulate what a control does *and does not* cover: why encryption is a breach safe-harbor lever but not access control, why an audit log deters snooping but only if it is tamper-evident and actually reviewed.
- Chooses correctly between Safe Harbor and Expert Determination for a de-identification need, and can explain re-identification risk in a limited data set.
- Designs telehealth sessions with waiting-room isolation, consent capture, and a deliberate recording/retention decision — and can reason about end-to-end vs server-mediated media trade-offs.
- Can run the breach-response workflow: assess whether an incident is a reportable breach, and who must be notified within what window, without inventing the thresholds.

## 9–10 — Architect (runs it as a governed program)

- Owns a living inventory of every PHI flow and every business associate/subcontractor, gated into vendor onboarding — no new PHI sink goes live without a BAA and a risk-analysis entry.
- Designs systems that are auditable *by construction*: access logging, least-privilege, encryption, and retention enforcement are structural, not bolted on, and produce evidence an auditor can verify without a fire drill.
- Maps the org's controls to a framework (SOC 2, HITRUST) in a healthcare context, and can tell which controls genuinely reduce PHI risk versus which are audit theater.
- Threat-models PHI end to end — including the telehealth media path, the analytics pipeline, and the failure modes of every vendor — and allocates hardening effort by blast radius.
- Sets the standard that keeps the whole org out of the classic HIPAA engineering mistakes (PHI in logs, PHI in URLs, unsanctioned vendors, over-broad access, the "de-identified" dataset that is not), and knows when to pull in the privacy officer and counsel rather than deciding alone.
