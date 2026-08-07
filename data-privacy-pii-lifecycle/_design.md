# Design — Data Privacy & PII Lifecycle

- **Slug:** data-privacy-pii-lifecycle
- **Cluster:** data-lifecycle
- **Scope:** data minimization, consent capture, purpose limitation, retention and TTL, right-to-deletion/erasure cascades, tokenization/pseudonymization, PII in logs, data mapping.

## Concepts Ladder

1. PII classification: direct identifiers, quasi-identifiers, and sensitive categories.
2. Data mapping and inventory: tracing where PII lives and flows across systems and vendors.
3. Data minimization and purpose limitation: collecting only what a stated purpose requires.
4. Consent capture and lawful basis: modeling consent as versioned, auditable state.
5. PII hygiene in logs, traces, and telemetry: redaction and scrubbing discipline.
6. De-identification techniques: tokenization, pseudonymization, hashing vs encryption, reversibility.
7. Retention policy and TTL enforcement: turning policy text into automated expiry.
8. Right-to-erasure and cascading deletion: dependency-ordered deletion across systems.
9. Least-privilege access control and audit logging over PII.
10. Data subject rights request (DSAR) fulfillment: access, portability, rectification, deletion.
11. Third-party and vendor data governance: sub-processors, DPAs, cross-boundary data sharing.
12. Organizational privacy governance: DPIA gates, privacy-by-design, breach response, privacy-as-code.

## Lesson Table

| # | Title | One-line |
|---|---|---|
| L01 | Spot the PII in a Real Schema | Learn to see personal data the way a privacy engineer does — direct identifiers, quasi-identifiers, and sensitive categories hiding in an ordinary schema. |
| L02 | Draw the Data Map | Trace a single piece of PII from capture through every system, log, cache, and vendor it touches. |
| L03 | Capture Consent as a First-Class Data Model | Model consent and lawful basis as versioned, auditable state instead of a checkbox that's forgotten after signup. |
| L04 | Keep PII Out of Your Logs | Build the redaction discipline and tooling that stops PII from leaking into logs, traces, and error reports. |
| L05 | De-identify: Tokenize, Pseudonymize, Hash | Choose and implement the right de-identification technique for a sensitive field, and document how (and whether) it can be reversed. |
| L06 | Retention Isn't a Policy Doc, It's a TTL | Convert a retention policy from a paragraph of legal text into enforced expiry across databases and storage tiers. |
| L07 | Build the Erasure Cascade | Design the dependency-ordered deletion path that actually removes a user's PII everywhere it lives, without breaking referential integrity or audit needs. |
| L08 | Gate Access to PII | Restrict who — and which services — can read PII to the minimum needed, and make every access provable after the fact. |
| L09 | Serve a DSAR End-to-End | Fulfill a real data subject access/portability/deletion request by orchestrating the data map, de-identification, erasure cascade, and access controls into one workflow — including vendors. |
| L10 | The Architect: Govern the Whole PII Lifecycle | Design the org-wide system that makes privacy the default — classification taxonomy, DPIA intake gates, automated enforcement, and breach-ready monitoring, across every team and system. |

## Rubric Dimensions

1. PII classification accuracy — reliably distinguishing direct identifiers, quasi-identifiers, and sensitive categories.
2. Data mapping completeness — can trace a data element end-to-end across systems, caches, and vendors.
3. Purpose limitation and minimization discipline — every collected field ties to a stated purpose.
4. Consent lifecycle management — granular capture, versioning, and propagation of withdrawal.
5. Log and telemetry hygiene — PII never leaks into logs, traces, or error reports.
6. De-identification technique selection — correctly choosing tokenization vs pseudonymization vs hashing vs encryption.
7. Retention and TTL enforcement — policies are enforced as code, not just documented.
8. Erasure cascade correctness — deletion is complete, ordered correctly, and verifiable across dependent systems.
9. Access control rigor — least privilege plus a provable audit trail on PII access.
10. DSAR operational fluency — can run access/portability/deletion requests within SLA.
11. Vendor and sub-processor governance — DPAs and third-party data flows are tracked and enforced.
12. Organizational privacy governance — DPIA gates, privacy-by-design culture, breach readiness, and lifecycle metrics.

## Crosslinks

Existing corpus guides this guide assumes or points to:

- privacy-compliance-law
- threat-modeling
- secrets-management
- authorization
- web-auth
- data-modeling
- database-internals
- backend-architecture-patterns
- microservices
- message-queues
- background-jobs
- api-design
- incident-response
- opentelemetry
- sentry
- data-engineering-warehousing
- design-docs-adrs
- owasp-top-10
- systems-thinking
