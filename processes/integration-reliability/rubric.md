# Integration Reliability — Webhooks, Idempotency & Not Losing Data Between Systems — Rubric

## How to use this

Rate yourself 1–10 on each dimension below, honestly. A 1–3 means you know the concept exists but would struggle to apply it under pressure. An 8–10 means you do this by default without being asked. These dimensions map directly to the ten rungs of the concepts guide plus two cross-cutting dimensions; a score on each tells you exactly which lesson to revisit. Don't round up.

---

## Integration Literacy & Blast-Radius Judgment (R1)

**1–3 (low):** Talks about integrations vaguely ("it syncs the data"); cannot distinguish a read from a write, cannot say which system owns the record, cannot say what downstream work stops if one integration goes dark.

**8–10 (high):** Given any integration in Interpret's SaaS estate, can instantly name the endpoints involved, the direction of data flow, the payload shape, and the blast radius if it fails — and reflexively separates low-risk reads (a profile lookup) from high-risk participant-facing writes (triggering a payment, sending a survey invite).

Moving up means drawing the map before touching the code, not after something breaks.

---

## Failure-Mode Imagination (R2)

**1–3 (low):** Assumes integrations work until they visibly don't; the only failure mode named is "it's down." Cannot distinguish a silent failure from a loud one.

**8–10 (high):** Without prompting, enumerates the full failure taxonomy — network timeouts, expired auth tokens, schema drift, rate-limit 429s, partial writes (row saved, downstream call not made), and semantic corruption (wrong field mapped to wrong column) — and labels each as loud (throws an error someone sees) or silent (succeeds from the caller's perspective, corrupts data quietly).

Moving up means writing down failure modes before the first line of code, not discovering them in production.

---

## Webhook Hygiene (R3)

**1–3 (low):** Accepts incoming webhook payloads without verifying the signature; does heavy database work or calls other APIs before returning a response; has no visibility into whether a webhook source has silently stopped firing.

**8–10 (high):** Verifies the HMAC signature on every payload before touching it; acks with a 200 in milliseconds; hands the payload to a queue for async processing; and treats a webhook that has not fired in its expected window as a monitored, alertable event — not an assumption of silence = peace.

Moving up means recognizing that a webhook is an untrusted inbound HTTP call, not a trusted system event.

---

## Idempotency Design (R4)

**1–3 (low):** Writes blind inserts; reruns of a job or a retried webhook create duplicate records, double-send incentive payments, or enroll a panelist twice. Treats idempotency as an edge case.

**8–10 (high):** Designs idempotency keys into every write path by default — check-before-write upserts, deduplication keys stored alongside records, vendor-API idempotency headers sent on every mutating call. "Safe to re-run" is the baseline property of every write, not a nice-to-have.

Moving up means internalizing that retries are inevitable and writing every mutation so a retry does nothing new.

---

## Retry Discipline (R5)

**1–3 (low):** Either retries everything immediately in a tight loop (hammering a degraded vendor), or never retries at all (drops the event on first failure). No concept of backoff. No distinction between a transient hiccup and a permanent error.

**8–10 (high):** Distinguishes transient failures (retry with exponential backoff plus jitter, bounded by a retry budget) from permanent failures (schema mismatch, auth revoked — stop immediately, alert, do not retry). Knows that retries are only safe when the underlying operation is idempotent, and designs accordingly.

Moving up means treating the retry strategy as part of the design, not an afterthought added when something breaks in production.

---

## Failure Containment (R6)

**1–3 (low):** Failed events are logged and effectively lost; one malformed message can stall the entire processing queue; there is no defined path to recover dropped events.

**8–10 (high):** Routes events that exhaust their retry budget to a dead-letter queue (DLQ) with full context preserved; isolates poison messages so they cannot block healthy ones; alerts on DLQ depth as a first-class signal; and has a tested, documented replay path so recovery is a procedure, not a crisis.

Moving up means treating the DLQ not as a dumping ground but as the instrument panel that shows you what your pipeline couldn't handle.

---

## Bulk-Data Safety (R7)

**1–3 (low):** Accepts incoming data shapes at face value and writes them directly; a failure mid-run skips or double-processes records with no way to know which; no schema validation on ingest.

**8–10 (high):** Validates a schema contract on ingest before a single record is written; maintains an explicit, versioned field map so a vendor column rename does not silently corrupt data; makes bulk jobs checkpointed and resumable so a mid-run failure picks up where it left off rather than restarting from scratch or leaving a partial state.

Moving up means treating every bulk job as a transaction with a defined success condition, not a script that you hope runs to the end.

---

## Provable Completeness — Lineage & Reconciliation (R8)

**1–3 (low):** Equates "no error was thrown" with "all records arrived correctly." Cannot answer the question "did every panelist record from the source show up in the destination?" without manually counting.

**8–10 (high):** Tags records with lineage metadata (source system, batch ID, timestamp) on write; runs automated reconciliation counts that compare source totals to destination totals after every sync; treats a drift between those counts as an alertable event, turning "I trust it worked" into "here is a number that proves it."

Moving up means accepting that success must be checkable after the fact, not just assumed at the time.

---

## Third-Party Resilience (R9)

**1–3 (low):** Calls vendor APIs against unpinned versions; lets OAuth tokens expire and discovers it when a job fails; ignores rate-limit headers until receiving a 429; has no defined behavior when a vendor degrades or returns unexpected data.

**8–10 (high):** Pins API versions and has a documented upgrade path; refreshes tokens proactively before expiry; budgets rate-limit capacity so normal load never hits the ceiling; validates vendor response shapes before writing them; and defines explicit graceful-degradation behavior (queue, skip, alert) for each vendor so a partial outage has a known, rehearsed response.

Moving up means treating every third-party integration as a dependency that will eventually misbehave, and designing the response in advance.

---

## Observability & Alerting-on-Absence (R10)

**1–3 (low):** Monitors only for thrown errors and exceptions. A webhook that silently stops firing, a sync job that produces zero records, or a reconciliation gap goes unnoticed for days because there is no error — just absence.

**8–10 (high):** Instruments heartbeats and dead-man's-switches (if this integration has not fired in N minutes, alert); monitors DLQ depth as a trend, not just a threshold; runs reconciliation drift checks on a schedule; tracks token-expiry dates and alerts before they lapse. Absence and silence are first-class alertable conditions, not the default assumption of health.

Moving up means accepting that the scariest outage at Interpret is the one nobody detects — and building specifically to catch that.

---

## Human-Approval Gate & Least Privilege (R10 / PanelOps)

**1–3 (low):** Automation can take destructive or participant-facing actions — sending survey invites, triggering payments, updating PII — unattended, with broad credentials that have more access than the task requires. No approval step. No audit trail.

**8–10 (high):** Scopes every integration credential to the minimum permissions needed for its specific task; inserts a decline-before-execute human-approval gate before any destructive or participant-facing action; emits a full, immutable audit record of what was proposed, who approved or declined, and what was executed. A rogue or buggy automation cannot affect a panelist without a human seeing and confirming it first.

Moving up means recognizing that a human research panel full of real PII and COPPA-covered minors is not the right place to trust automation unconditionally.

---

## Ownership Posture & Loud-Failure Mindset (Throughline)

**1–3 (low):** Treats reliability as "it worked when I tested it." Hopes nothing breaks silently between deploys. When something does break, focuses on explaining why rather than on making the same failure impossible to miss next time.

**8–10 (high):** Treats every integration as guilty until proven monitored. Designs failures to be loud (an alert fires, a DLQ fills, a reconciliation count drifts) and recoverable (a tested replay path exists, credentials can be rotated without downtime). When something breaks, ships the monitoring and the guard-rail alongside the fix, so the same class of failure cannot recur silently. Visibly owns the integration estate's reliability posture rather than deferring it to chance.

Moving up means shifting the question from "did anything break today?" to "would I know within minutes if it did?"
