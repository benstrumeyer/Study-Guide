# L07 — Build the Erasure Cascade

## Intuition

Somewhere in your system, a "delete my account" button exists. Someone clicks it. What actually happens?

If the honest answer is "we flip a flag called `deleted_at`," you don't have erasure — you have a UI illusion. The row is still in the primary database, still in the nightly backup, still in the data warehouse, still in three vendor systems you pay monthly for, still in the search index, still in the email marketing tool, still in the support ticket system, still in a CSV someone downloaded for a Q2 analysis. GDPR Article 17 and CCPA/CPRA don't care that you *meant* to delete it — they care whether it's actually gone, or provably inaccessible, everywhere it was allowed to go.

The mental model that gets this right: **PII doesn't live in "the database." It lives in a graph.** Every system that received a copy, every table that references the user by foreign key, every downstream consumer of an event stream that carried the user's data — each is a node. Erasure isn't a `DELETE` statement. It's a **topological traversal of that graph**, executed in dependency order, with each node individually verified, because deleting a parent record before its children breaks referential integrity, and deleting a child before honoring a legal hold breaks compliance in the other direction.

This lesson is about building that traversal as a real, testable, re-runnable system — not a Jira ticket that says "go delete the user everywhere" and hopes an engineer remembers all fourteen places.

## What's actually happening

**Erasure is a distributed transaction with no distributed transaction coordinator.** You cannot 2PC a deletion across Postgres, Snowflake, Segment, Zendesk, Stripe, and a third-party fraud vendor. Each system has its own consistency model, its own API, its own SLA, its own failure modes. So instead of atomicity, you need **idempotency, ordering, and verification** — the three properties that let you treat an inherently unreliable multi-system operation as if it were reliable.

Three tensions sit at the center of this lesson, and every design decision traces back to one of them:

**1. Referential integrity vs. erasure.** A `users` row has a foreign key from `orders.user_id`, `support_tickets.user_id`, `audit_log.actor_id`, `payments.customer_id`. If you `DELETE FROM users WHERE id = ?` first, you either cascade-delete everything downstream (often illegal — financial records have their own retention mandates) or you orphan rows and break your data model. The fix is almost never "delete the user row." It's **anonymize-in-place**: overwrite the direct identifiers on the user row and leave a stub that satisfies every foreign key still pointing at it. The row survives as a tombstone; the person doesn't.

**2. Erasure vs. audit/legal retention.** Erasure requests don't override legal holds, active fraud investigations, tax retention law, or the immutability of your audit log itself. You need a **carve-out class** — data that is exempt from a given erasure request, with a documented lawful basis (usually "compliance with a legal obligation," GDPR Art. 17(3)(b)) — and the erasure workflow has to check for it *before* deleting, not apologize after.

**3. Speed vs. correctness of the graph.** GDPR gives you "without undue delay" and CCPA gives you 45 days. That sounds generous until you realize the graph of "everywhere PII lives" is a moving target — new vendors get added, new tables get created, and nobody updates the erasure runbook when they do. The system-of-record for "what needs to be touched on erasure" has to be a **declared, enforced manifest** (ownership metadata on every table/system that stores PII — see L02's data map), not tribal knowledge. If a new PII-bearing table doesn't declare itself into the cascade, it silently becomes a compliance hole.

The other structural fact worth internalizing: **erasure requests are not delivered in isolation.** A cascade you built to satisfy DSAR deletion also gets invoked by account closure, by "right to be forgotten" after a data breach, by internal data-hygiene sweeps, and sometimes by a support agent manually triggering it for a single user. Build the cascade as reusable infrastructure with one entry point, not as a one-off script bolted to a privacy form.

## The workflow

Think of building the cascade in five stages, done once as infrastructure, then invoked per-request forever after.

**Stage 1 — Enumerate the dependency graph.**
Start from your data map (L02). For every system that stores PII for a given subject, record:
- what identifies the subject there (user_id, email, a vendor-specific customer_id you had to map),
- what *type* of erasure applies: hard delete, anonymize-in-place, or crypto-shred (destroy the encryption key so ciphertext becomes permanently unreadable — cheap and fast for data you can't easily reach, like old backups or data lake partitions),
- what it depends on (must run after) and what depends on it (must run before it).

This becomes a directed acyclic graph (DAG). If it's not acyclic — system A must be erased before B, and B before A — that's a design bug you need to fix now, not paper over at runtime.

**Stage 2 — Topologically sort into a runbook.**
A representative ordering for a mid-size SaaS product:

| Order | System | Action | Why this position |
|---|---|---|---|
| 1 | Feature flags / active sessions | Revoke sessions, invalidate tokens | Stop the user from generating *new* PII mid-cascade |
| 2 | Third-party vendors (analytics, email marketing, support desk) | Call vendor deletion API | Vendors are outside your control; start early since they're often slowest/least reliable |
| 3 | Event stream / message queue consumers | Emit `user.erasure_requested` event; consumers self-erase | Async fan-out, but must be *initiated* before the source truth changes |
| 4 | Application database — leaf tables (sessions, notifications, preferences) | Hard delete | No other table references these |
| 5 | Application database — child tables with FKs (orders, comments, uploads) | Anonymize identifying fields in place; keep row + FK intact | Preserves referential integrity for aggregate reporting |
| 6 | Application database — `users` row itself | Anonymize direct identifiers (name, email, phone → tombstone values); keep row + immutable internal ID | Satisfies every remaining FK pointing at `user_id` |
| 7 | Search index / cache (Elasticsearch, Redis) | Delete/evict by ID | Rebuild-safe, do after source-of-truth changes propagate |
| 8 | Data warehouse (Snowflake/BigQuery) | Row-level anonymize or partition-level crypto-shred | Batch job, can lag by up to 24-72h if documented in the privacy policy |
| 9 | Backups | Rely on TTL expiry (L06) + document the gap | You almost never *reach into* backups; you bound the exposure window instead |
| 10 | Audit log of the erasure itself | Append-only record: what was erased, when, by what request ID | This log is *not* subject to the erasure it describes — it's the proof you complied |

Rows 4-6 in particular are why "erasure" is usually **anonymization, not row deletion**, for anything with downstream references. A `payments` table keeps its row (needed for tax/financial retention law), but the row's link back to a specific human is severed everywhere except where law requires it to remain, and even there it should be access-restricted (L08).

**Stage 3 — Build the tombstone contract.**
When you anonymize instead of delete, you need a stable convention so every consuming system agrees on what "erased" looks like. Example tombstone shape for a `users` row:

```sql
UPDATE users SET
  email          = CONCAT('erased+', id, '@deleted.internal'),
  full_name      = 'Erased User',
  phone          = NULL,
  address        = NULL,
  date_of_birth  = NULL,
  auth_hash      = NULL,
  erased_at      = now(),
  erasure_request_id = :request_id,
  is_erased      = true
WHERE id = :user_id;
```

The row keeps its primary key (so `orders.user_id` stays valid), keeps `is_erased = true` (so application code can render "Deleted User" instead of crashing on a null name), and keeps `erasure_request_id` (so the audit trail is queryable — "show me everything this specific request touched"). Nothing in that row can re-identify the person.

**Stage 4 — Make it idempotent and resumable.**
Vendor APIs time out. Queue consumers crash mid-batch. The cascade *will* fail partway through, repeatedly, over its lifetime. Design for that from day one:
- Each stage writes its completion status keyed by `(request_id, stage)` before moving to the next stage.
- Re-running the cascade for a `request_id` that's partially complete resumes from the first incomplete stage — it does not restart from zero and does not re-fire idempotent-unsafe calls (e.g., don't double-charge a "delete my data" webhook that a vendor bills per-call).
- A stage that depends on an external vendor gets retries with backoff and a dead-letter queue; a stage stuck for more than N days pages a human, because "silently retrying forever" is functionally the same as "never erased."

**Stage 5 — Verify, don't assume.**
Completion of the last write is not proof of erasure. Add a verification pass that actually queries each system post-cascade and confirms the subject is gone or anonymized — this is what closes the loop for the confirmation step in the artifact below, and it's also what you'd produce as evidence in a regulator audit.

## Produce the artifact

Build three linked pieces: the dependency graph, the runbook (Stage 2 table above is your template — adapt it to your real systems), and an API spec with verification.

**1. System dependency graph** (as data, not just a diagram — this is what your cascade engine reads):

```yaml
# erasure-graph.yaml
nodes:
  - id: sessions
    type: leaf
    action: hard_delete
    depends_on: []
  - id: vendor_analytics
    type: external
    action: vendor_delete_api
    depends_on: []
    sla_hours: 72
  - id: vendor_support_desk
    type: external
    action: vendor_delete_api
    depends_on: []
    sla_hours: 72
  - id: event_stream_fanout
    type: async
    action: emit_erasure_event
    depends_on: [sessions]
  - id: orders
    type: child_table
    action: anonymize_in_place
    depends_on: [event_stream_fanout]
    legal_hold_check: true   # financial retention may block/delay
  - id: support_tickets
    type: child_table
    action: anonymize_in_place
    depends_on: [event_stream_fanout, vendor_support_desk]
  - id: users
    type: root
    action: anonymize_in_place
    depends_on: [orders, support_tickets, sessions]
  - id: search_index
    type: derived
    action: hard_delete
    depends_on: [users]
  - id: warehouse
    type: batch
    action: anonymize_partition
    depends_on: [users]
    sla_hours: 72
  - id: backups
    type: exempt
    action: ttl_expiry
    depends_on: []
    notes: "Not directly reachable; bounded by 35-day backup TTL, disclosed in privacy policy"
  - id: erasure_audit_log
    type: exempt_from_own_process
    action: append_only_record
    depends_on: [users, orders, support_tickets, search_index, warehouse]
```

**2. Deletion-order runbook** — render the topological sort of that graph as the human-readable table from Stage 2, with an owner and an escalation contact per row. This is what an on-call engineer reads when the automated cascade pages them because `vendor_support_desk` has been retrying for 6 days.

**3. API spec — `DELETE /v1/users/{id}/personal-data`:**

```yaml
POST /v1/erasure-requests
  body:
    subject_id: string
    reason: enum [user_initiated, dsar, breach_response, internal_hygiene]
    requested_by: string          # user themself, or support agent + case ID
  response: 202 Accepted
    {
      "request_id": "erq_8f2a...",
      "status": "pending",
      "stages_total": 10,
      "estimated_completion": "2026-07-04T00:00:00Z"   # bounded by slowest vendor SLA
    }

GET /v1/erasure-requests/{request_id}
  response: 200 OK
    {
      "request_id": "erq_8f2a...",
      "status": "in_progress",         # pending | in_progress | verified | failed | exempted
      "stages": [
        {"id": "sessions", "status": "complete", "completed_at": "..."},
        {"id": "vendor_analytics", "status": "complete", "completed_at": "..."},
        {"id": "orders", "status": "blocked", "reason": "legal_hold: open dispute #4471"},
        {"id": "users", "status": "waiting_on_dependency"},
        ...
      ],
      "exemptions": [
        {"stage": "orders", "basis": "GDPR Art. 17(3)(b) - tax retention", "retain_until": "2033-01-01"}
      ]
    }

POST /v1/erasure-requests/{request_id}/verify
  # Re-queries every completed stage's system of record to confirm the
  # subject is actually absent/anonymized, not just "marked done."
  response: 200 OK
    {
      "verified": true,
      "verified_at": "...",
      "checks": [
        {"stage": "search_index", "queried": true, "found": false},
        {"stage": "users", "queried": true, "matches_tombstone_contract": true}
      ]
    }
```

**Confirmation step**, the piece teams most often skip: the user-facing "your data has been erased" message must not fire on `202 Accepted` — it fires only after `status = verified`, and it should disclose the honest scope: *"Deleted from our systems and connected services. Some information (e.g., transaction records) is retained for [N years] as required by law and is no longer linked to your identity."* That sentence is doing real compliance work — it's the disclosure GDPR Art. 17(3) and most state privacy laws expect when full erasure isn't legally possible.

## Pitfalls

- **The flag-not-delete trap.** `deleted_at IS NOT NULL` used as your entire erasure strategy. The data is fully intact and fully queryable by anyone who forgets to add the `WHERE deleted_at IS NULL` clause — which is also a live security bug, not just a privacy one.
- **Cascading in the wrong direction.** Deleting the `users` row before anonymizing child tables either fails on FK constraints (best case) or silently orphans records (worst case), corrupting downstream analytics and support tooling.
- **Treating vendors as instantaneous.** Your cascade completes "successfully" but three vendors process their delete queues asynchronously over 72 hours. If you mark the request `verified` on submission rather than on confirmed completion, you've lied to the user and to a regulator.
- **No idempotency, so retries duplicate side effects.** A crashed cascade re-run re-fires a vendor webhook that bills per call, or re-emits an event that a downstream consumer processes twice, corrupting its own state.
- **Backups treated as a delete target instead of a bounded-exposure window.** You cannot reasonably reach into encrypted, immutable backup snapshots to scrub one row. The correct control is a short backup TTL (ties to L06) plus disclosure of that window — not a Sisyphean backup-rewriting job.
- **Forgetting the erasure log is itself exempt from erasure.** If your audit trail of "we erased user X on date Y" is stored *in* the same table you erase, you destroy your own evidence of compliance. The audit log must outlive the data it describes.
- **No legal-hold check before deleting.** A user under active fraud investigation or with an open financial dispute gets erased, destroying evidence needed for a legitimate business/legal purpose, and creating liability in the other direction.
- **Silent scope drift.** A new microservice starts storing user emails for a "helpful" feature six months after the cascade was built. Nobody added it to `erasure-graph.yaml`. It's now a permanent, undocumented gap in every future erasure — undiscoverable until an audit or breach finds it. This is why the manifest has to be enforced (e.g., a CI check that any table/column tagged `pii: true` in your schema must appear in the erasure graph), not just documented once.
- **Confusing "hard delete" with "right choice."** Hard-deleting a row with live foreign keys is sometimes *more* damaging to the business than anonymizing it — it can crash reporting jobs, corrupt aggregate metrics, or violate a *different* retention law (financial, employment). Default to anonymize-in-place for anything referenced; reserve hard delete for true leaf data.
- **No verification step, so "done" is aspirational.** Without Stage 5 (query the system post-cascade and confirm), "complete" only means "we sent the requests," not "the data is gone." Regulators and litigants ask for proof, not intent.

## Terms used

- **Erasure cascade** — the ordered, dependency-aware sequence of deletion/anonymization actions across every system holding a subject's PII, triggered by one erasure request.
- **Tombstoning** — replacing identifying fields on a record with fixed, non-identifying placeholder values while keeping the row (and its primary key/foreign-key relationships) intact.
- **Anonymize-in-place** — the tombstone action: overwrite direct identifiers so the record can no longer be linked to the person, without deleting the row itself.
- **Crypto-shredding** — destroying the encryption key protecting a dataset, rendering the ciphertext permanently unreadable, as a fast substitute for physically deleting hard-to-reach data (backups, data lake partitions).
- **Referential integrity** — the database property that every foreign key points to an existing row; the core tension erasure has to respect (see also `../data-modeling/_index.md`, `../database-internals/_index.md`).
- **Legal hold / carve-out** — a documented exemption that blocks or delays erasure of specific data due to an active legal, tax, or financial retention obligation.
- **Idempotency** — the property that re-running an operation (e.g., a retried cascade stage) produces the same end state as running it once, safe to repeat after a partial failure.
- **Topological sort** — ordering the nodes of a dependency graph (DAG) so every node comes after everything it depends on; the algorithm that turns the dependency graph into the linear runbook.
- **DSAR (Data Subject Access Request)** — the umbrella term for a subject's request to access, port, rectify, or delete their data; erasure is one DSAR type (see `./L09-serve-a-dsar-end-to-end.md`).
- **Verification pass** — a post-cascade step that re-queries each affected system to confirm data is actually absent/anonymized, rather than trusting that "job completed" equals "data gone."

## Going deeper

- **Within this guide:** L02 (`./L02-draw-the-data-map.md`) is the prerequisite — you cannot build a dependency graph you never mapped. L05 (`./L05-tokenize-pseudonymize-hash.md`) explains why tokenized/pseudonymized data can sometimes skip full erasure (the re-identification key is what actually needs destroying — a lightweight cousin of crypto-shredding). L06 (`./L06-retention-as-ttl.md`) is what bounds your backup exposure window instead of forcing you to reach into backups. L09 (`./L09-serve-a-dsar-end-to-end.md`) wraps this cascade as one fulfillment path alongside access/portability/rectification. L10 (`./L10-govern-the-pii-lifecycle.md`) is where "who approves a legal-hold exemption" and "how do we prove this to a regulator" become organizational process, not just code.
- **Adjacent corpus guides:** `../data-modeling/_index.md` and `../database-internals/_index.md` for the referential-integrity mechanics under the hood; `../background-jobs/_index.md` and `../message-queues/_index.md` for building the retryable, resumable async cascade engine itself; `../api-design/_index.md` for the erasure-request API's idempotency-key and status-polling patterns; `../privacy-compliance-law/_index.md` for the actual statutory deadlines (GDPR "without undue delay," CCPA/CPRA 45 days) and the lawful-basis carve-outs that justify a legal hold; `../incident-response/_index.md` for how erasure cascades get invoked (and stress-tested) during breach response; `../design-docs-adrs/_index.md` for writing the ADR that records why anonymize-in-place was chosen over hard delete for a given table — a decision worth defending in writing.
- **External:** GDPR Article 17 (Right to Erasure) and Recital 65-66 for the legal text and its exemptions; NIST SP 800-88 ("Guidelines for Media Sanitization") for the formal taxonomy of clear/purge/destroy that underlies crypto-shredding as a recognized deletion method; your own vendor DPAs (Data Processing Agreements) for each sub-processor's contractual deletion SLA — that number is what sets the "estimated_completion" bound in the API spec above.
