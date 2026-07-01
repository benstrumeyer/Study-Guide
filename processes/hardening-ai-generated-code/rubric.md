# Hardening AI-Generated Code — Shipping the 20% That Makes It Safe — Rubric

## How to use this

Rate yourself 1–10 on each dimension, honestly. This maps directly to the rungs: a 1–3 means you're operating at the Beginner level for that cluster; a 4–7 means Novice to Intermediate; an 8–10 means Advanced to Master. Don't optimize for a high score — optimize for an accurate picture. The gaps between your self-assessment and the high anchors are your study targets. Focus first on any dimension where you score below 5 and the data you touch is PII, payments, or minors.

---

## Mental Model of AI Code (Rung 1)

**1–3 (low):** Treats AI output that compiles and demos as done; trusts it because it looks confident and reads fluently. Assumes the AI "knew what it was doing" and that fluency implies correctness.

**8–10 (high):** Reflexively treats AI output as a draft from a fast junior who never flags uncertainty; separates "demos" from "safe against real data" and owns every line regardless of author. The question is never "did the AI write this?" — it's "did I review this?"

Moving up looks like: building the habit of a single-breath skepticism check before merging any AI diff, and internalizing that confidence of output has no correlation with correctness of behavior.

---

## Failure-Mode Taxonomy Fluency (Rung 2)

**1–3 (low):** Can't name specific failure classes; reviews by general unease and misses whole categories. Catches typos and obvious logic errors, but has no systematic frame for what else to look for.

**8–10 (high):** Names all nine confident-bug classes with a one-line tell each and risk-weights them against the specific data they touch. Can walk into any AI-generated file and enumerate which failure classes are most likely given what that code does.

Moving up looks like: memorizing the taxonomy, then doing one deliberate pass per class on the next AI diff you review — pattern recognition builds from repetition.

---

## Dependency and Supply-Chain Hygiene (Rung 3)

**1–3 (low):** Installs whatever the AI imported; never checks the registry or reads what a package does. Treats `npm install` or `pip install` as neutral acts.

**8–10 (high):** Verifies every import against the real registry, pins via lockfile, minimizes transitive surface, and reasons about hostile-dependency exfiltration. Asks "what does this package actually do with my environment?" before accepting it.

Moving up looks like: adding a one-minute registry check and a lockfile pin as a non-negotiable gate before any new dependency lands in a repo that touches GEG data.

---

## Boundary Input Validation (Rung 4)

**1–3 (low):** Trusts webhook and API payloads as the happy shape; validation is absent or scattered downstream. Assumes the sender sends what they promised.

**8–10 (high):** Validates every untrusted seam against an explicit schema, checks shape AND meaning, and rejects malformed input loudly at the boundary. "Loud rejection at the edge" is a reflex, not an afterthought.

Moving up looks like: identifying every place in the codebase where external data enters (webhook handler, API response parse, form submission) and adding a schema assertion at that exact line before the data travels anywhere else.

---

## Auth and Least Privilege (Rung 5)

**1–3 (low):** Accepts AI's broad tokens and all-access service accounts; assumes callers are authorized. Authorization is either absent or checked too late in the call chain.

**8–10 (high):** Scopes every credential to minimum need, verifies real permission checks exist at the right boundary, and reasons about blast radius of an over-privileged leak. Can articulate what an attacker gains if any given token is compromised.

Moving up looks like: auditing every service account and API token in the integration estate with the question "what is the minimum scope this integration actually needs?" and ratcheting down anything broader.

---

## Secrets Discipline (Rung 6)

**1–3 (low):** Leaves hardcoded keys in code or history; no scanning; no rotation plan. May have moved secrets to environment variables but hasn't audited git history or set up pre-commit guards.

**8–10 (high):** Scans pre-commit and in CI, stores secrets in a manager, never logs them, and has a rotation runbook keyed to blast radius. Treats a leaked key as a fire drill, not a post-mortem agenda item.

Moving up looks like: installing a pre-commit secrets scanner on every repo that touches production credentials, then writing a one-page rotation runbook for the highest-blast-radius credential in the estate.

---

## Error Handling and Observability (Rung 7)

**1–3 (low):** Lets AI swallow errors and return nulls; failures are silent and undetectable. Logging is absent or prints raw objects to stdout. The first sign of a problem is a complaint from a research team.

**8–10 (high):** Handles every fallible call explicitly, emits structured queryable logs with correlation IDs and failure alerts, and keeps PII out of logs. Can answer "did this webhook fire and succeed?" from a dashboard without reading raw database rows.

Moving up looks like: auditing one integration for silent catch blocks and empty error handlers, replacing each with a structured log event and an alert threshold, then verifying the alert fires in a test run.

---

## Testing the Dangerous Paths (Rung 8)

**1–3 (low):** Ships AI code with no tests or happy-path-only; effort isn't risk-weighted. Tests exist to satisfy a checkbox, not to encode the scenarios that would cause a data incident.

**8–10 (high):** Encodes the dangerous cases — duplicate event, partial failure, malformed payload, permission boundary violation — as executable specs concentrated on money and data-mutation paths. The test suite is the institutional memory of every near-miss.

Moving up looks like: for the next AI-generated integration you review, writing three tests before reading the implementation: one for a malformed payload, one for a duplicate call, one for a downstream failure mid-sequence.

---

## Idempotency on Writes (Rung 8)

**1–3 (low):** Assumes exactly-once delivery; retries double-pay or double-mutate without detection. Idempotency is not part of the design vocabulary.

**8–10 (high):** Adds idempotency keys, upserts, and dedup checks as a reflex on anything that writes, having reasoned about retries and replays. Can explain why "the webhook fired twice" is an expected operating condition, not an edge case.

Moving up looks like: tracing one write path end-to-end and asking "what happens if this fires twice?" — then adding the idempotency key or upsert that makes the answer "nothing bad."

---

## Reviewing Code You Didn't Write (Rung 9)

**1–3 (low):** Skims AI diffs for obvious errors; misses subtle scope creep and intent/implementation gaps. Review is a formality rather than a gate. Approves because it "looks fine."

**8–10 (high):** Reads for intent vs. implementation, hunts the gap between what was asked and what was produced, and runs an ordered review gate with a reject/iterate loop. Can articulate what the code does differently from what the prompt requested.

Moving up looks like: on your next AI diff, writing one sentence describing what you asked for, then one sentence describing what the code actually does — the gap between those sentences is your review finding.

---

## Hardening as a System (Rung 9)

**1–3 (low):** Hardening is ad-hoc heroics that depend on who reviewed and how tired they were. Quality is a function of individual vigilance, not process. There is no pipeline, no checklist, no audit log.

**8–10 (high):** Has a named, repeatable pipeline with mechanical gates automated in CI and a human approval gate plus audit log for judgment calls. Hardening quality is stable across reviewers and time of day.

Moving up looks like: writing a one-page hardening checklist for AI-generated integrations, running it on the next three merges, and noting which items CI could enforce automatically vs. which require human judgment.

---

## Risk-Weighted Leadership and Ownership (Rung 10)

**1–3 (low):** Either blocks all AI velocity out of fear or ships everything fast without gating; deflects blame when it breaks. Treats hardening as a cost center or treats risk uniformly regardless of what data is at stake.

**8–10 (high):** Calibrates velocity to blast radius, gates the PII/payments/minors paths hard while moving fast on low-stakes scaffolding, owns incidents honestly, and closes the loop so the failure class can't recur. The operations leader across the table believes the data is safer with this person in the role.

Moving up looks like: explicitly classifying every integration in the estate by blast radius — PII, payments, minors, low-stakes — and applying visibly different approval gates to each tier, then communicating that framework to stakeholders.
