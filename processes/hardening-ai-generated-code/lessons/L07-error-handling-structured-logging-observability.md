# Error Handling, Structured Logging, and Observability

> The scariest outage is the one nobody detects — make the silent failure loud with explicit handling, structured logs, and alerts.

**Tier:** Advanced · **Lesson handle:** Instrument one write path with structured logging, surface every failure explicitly, and wire one alert so a silent half-fail becomes a same-hour page instead of a week-long invisible data gap.

---

## Intuition

Imagine your GEG panel sync runs every night at 2 a.m. It pulls 4,000 verified participant records from the survey tool, pushes updates to the incentive platform, and marks each participant as "synced" in the CRM. Now imagine that on Tuesday the incentive platform's API starts returning HTTP 207 Multi-Status — some records accepted, some silently rejected. The AI-generated sync script was written for the happy path. It checks for a 2xx response, gets a 207, decides that's close enough to 200, and logs `"Sync complete: 4000 records"`. Your research team spends the next week wondering why a cohort of 600 panel members isn't getting their payments. Nobody pages you. The system says it worked.

That is the scariest outage — not the one that crashes loudly, but the one that confidently says it succeeded while half your data quietly rots.

**AI is a fast, fearless junior who never says "I'm not sure" — so the senior who reviews its output owns every line, and hardening is the disciplined 20% of work that turns a confident draft into something safe to run against real people's data.** This lesson is about that 20% for error handling and observability: explicit failure surfaces, structured logs you can query, and alerts that fire before anyone has to manually notice something is wrong.

---

## What's actually happening

### AI writes for the happy path

When a language model generates integration code, it models the most statistically likely execution path — which is the one where everything works. The API returns 200. The JSON parses. The foreign key exists. The incentive platform accepts all 4,000 records. That's how the documentation examples read, that's what the training data showed, and that's what it writes.

What it does not model with the same fidelity: partial failures, vendor-specific error envelopes that embed failure inside a 2xx response, network timeouts that return an ambiguous connection-reset-by-peer, or the case where the receiving system accepted the request but queued it for async processing and will fail later with no callback. AI-generated code often absorbs these cases silently — a bare `try/catch` that catches everything and logs `"Error occurred"`, a `.catch(err => null)` that swallows the rejection, a null-check that substitutes an empty array and keeps going. The function returns without throwing. The caller assumes success. The data is wrong and nobody knows.

The problem is not that AI is careless. It is that AI has no skin in the game. It does not feel the 2 a.m. page. It does not have to explain to the research director why 600 panel members missed their payment. You do. That asymmetry is why you do not ship what it drafts without hardening the error surface.

### Errors need to propagate up, not dissolve

The central discipline is: **every call that can fail must have an explicit failure branch, and that branch must either recover in a well-understood way or surface the failure loudly enough that a human can act.** "Surface" does not always mean throw — sometimes the right behavior is to mark the record as failed, add it to a retry queue, and emit a structured log event. But it never means continue as if nothing happened.

In integration code that touches real people's financial data or health data, partial failure is the normal failure mode. An incentive-platform bulk endpoint that accepts 4,000 records might return an array of per-record results. The AI writes `const result = await client.postBatch(records); markAllSynced(records)`. The hardened version reads each per-record result, separates accepted from rejected, logs the rejected set with their error codes, marks them as `sync_failed` in the database, and emits a counter metric that your alert rule watches. The difference in code is maybe 20 lines. The difference in operational safety is enormous.

### Structured logging: queryable, not just readable

A plain-text log line like `Sync failed: unexpected response` is useless at 2 a.m. when you're trying to understand whether the failure was a timeout, a validation error, or a downstream platform outage. Structured logging means every log event is a JSON object with well-defined fields: a timestamp, a severity, a `correlation_id` that ties every log line in a single request or job run together, the operation name, the record count, the error code, and the outcome. You write structured events; your logging platform (Datadog, Logtail, CloudWatch Logs Insights, Supabase's log drain — whatever backs your stack) indexes the fields; you query `job="panel-sync" AND outcome="partial_failure" AND error_code="VALIDATION_REJECTED"` and get exactly the affected run.

The correlation ID deserves special attention. Every sync job run, every inbound webhook delivery, every API request should generate a UUID at entry and carry it through every log event it produces. When a sync fails across three downstream APIs, you filter by correlation ID and see the full causal chain in chronological order. Without it, you are searching haystacks.

### The PII boundary in logs

Here is where the stakes become concrete for Interpret's GEG panel. Your participants are real people. Some are minors (COPPA). Some provided biometric video. Their names, email addresses, phone numbers, participant IDs that can be joined back to a PII table, and any biometric identifiers must never appear in log events. A logging leak is a data breach — your SIEM, your log aggregation platform, your third-party APM tool are not covered by the same data agreements as your primary database.

The practical rule: log surrogate keys and counts, not values. Log `participant_id: "p_a1b2c3"` only if that surrogate cannot be reversed to a real identity without a database join that is itself access-controlled. Log `rejected_count: 47` not the list of rejected participant emails. When you catch a validation error that includes the rejected payload, scrub it before logging — extract only the error code and the surrogate reference. If you are unsure whether a field is PII, treat it as if it is. A false positive costs you a less-detailed log line. A false negative costs you a reportable breach.

### Alerting: closing the feedback loop

Structured logs give you the data. Alerts give you the signal. An alert is a rule that watches a metric or a log pattern and notifies a human (or a PagerDuty rotation, or a Slack channel, or an email to the operations owner) when a threshold is crossed. The minimum viable alert for a write path is: **if the error rate for this job exceeds zero in the last run, fire.** That is not sophisticated — it is just the guarantee that a failure does not go unnoticed until a researcher notices their cohort data is wrong.

More refined alerting layers in: a sync that processes 4,000 records and fails 1 is probably noise (handle it with a retry); a sync that fails 400 is an incident. You alert on the ratio. You also alert on absence — if the panel sync job has not produced a `job.completed` log event by 3 a.m., something is wrong even if no error fired. Dead-man alerts catch the case where the process itself crashed before it could log an error.

---

## The workflow (copy this)

This is the pattern to apply whenever you take AI-generated integration code to production. Work through each step in sequence.

**Step 1 — Enumerate every fallible call.**
Read the function and mark every network call, database write, third-party SDK invocation, and JSON parse. These are your failure points. AI code will have them. Your job is to make sure each one has an explicit branch.

**Step 2 — Classify each failure as fatal, retryable, or partial.**
Fatal: the whole operation must stop and alert (e.g., authentication failure, schema mismatch on the target). Retryable: transient network error; add to a retry queue with backoff, emit a `WARN` log. Partial: the batch succeeded for some records; log the failed subset with their error codes, mark them in the database, continue.

**Step 3 — Replace absorbed errors with explicit branches.**
Anywhere the AI wrote a catch-all that logs and continues, replace it. If the failure is fatal, throw (or reject the Promise) with a typed error that includes the operation name and the upstream error code. If it is partial, structure the result: `{ accepted: [...], failed: [...] }`. Never continue with an implicit assumption that the operation succeeded.

**Step 4 — Inject a correlation ID at the job boundary.**
At the top of every job or request handler, generate a UUID and attach it to a context object or a logger instance. Pass that logger through every sub-call. Every log event in this run carries the same `correlation_id`.

**Step 5 — Replace log strings with structured events.**
Change `console.log("Sync complete")` to a structured emit:
```json
{
  "timestamp": "2026-06-20T02:14:33.412Z",
  "level": "INFO",
  "correlation_id": "f3a1b2c4-...",
  "job": "panel-sync",
  "outcome": "completed",
  "accepted_count": 3953,
  "failed_count": 47,
  "duration_ms": 8412
}
```
No PII in any field. No participant names, emails, or biometric references. Surrogate keys only if needed.

**Step 6 — Add a scrub layer before logging errors.**
When you catch an error that may contain upstream response bodies (which may echo back the payload you sent, which may contain PII), extract only the fields you need: status code, error code, message string. Discard the raw body.

**Step 7 — Emit a counter metric on the failure path.**
In addition to the log event, increment a metric: `panel_sync.records.failed += 47`. Your alerting platform watches this counter. If it is above your threshold in a given run, the alert fires.

**Step 8 — Wire the alert.**
Create an alert rule: `panel_sync.records.failed > 0` triggers a notification to the operations channel within 5 minutes of the job completing. Add a dead-man rule: if `panel_sync.job.completed` has not fired by 03:00 UTC, alert on absence.

**Step 9 — Test the failure path, not just the happy path.**
In your test environment, inject a mock upstream that returns a partial-failure response (a 207 with some rejected records, or a 400 for a subset). Verify that your code: (a) does not mark the failed records as synced, (b) emits the correct structured log event with the right counts, and (c) increments the failure metric. The happy path is not the path that will surprise you.

---

## Produce the artifact

Take one AI-generated write path in your integration stack — the participant sync job, the incentive disbursement function, the webhook handler that updates CRM records. Apply the nine-step workflow above and produce:

1. **The hardened function**: every fallible call has an explicit failure branch; no absorbed errors; partial failures produce a typed result object distinguishing accepted from failed records.
2. **A structured logger instance**: initialized at the job boundary with a correlation ID, used consistently throughout, with a PII scrub layer on any path that might touch upstream response bodies.
3. **One alert rule** (written as a configuration snippet for whatever your logging/monitoring platform uses): fires when the failure count for this job exceeds your threshold, plus a dead-man rule if the job fails to complete by its expected time.
4. **One test case** that injects a partial-failure response from the upstream and asserts that failed records are not marked as synced, the log event contains the correct `failed_count`, and no PII appears in the log output.

This is the minimum bar for a write path that touches GEG participant data to be considered production-safe.

---

## Pitfalls

**Logging the upstream response body.** Vendor APIs echo back the payload you sent in validation-error responses. If your payload contained participant emails (even as a lookup key), that email is now in your log platform. Scrub before logging — always.

**Using a correlation ID that is not actually unique per run.** If you set `correlation_id = job_name` instead of generating a UUID, every run of the job shares the same ID and you cannot isolate a single failed run in your log query. Generate a fresh UUID at the start of each job execution.

**Alerting on log strings instead of metrics.** Log-string alerts are fragile — a wording change in the error message breaks the alert silently. Emit a structured metric field (`outcome: "partial_failure"`) and alert on that field. Your metric is stable even if the human-readable message changes.

**Treating a dead process as a zero-error run.** If your job crashes before it reaches the error-logging code, your alert rule for "error count > threshold" never fires because there are no error events at all. You need the dead-man rule: alert on the absence of the completion event, not just on the presence of error events.

**Over-logging on the success path.** A structured log event per record in a 4,000-record sync is 4,000 log lines per run. At that scale, log costs matter and signal-to-noise collapses. Log at the batch level on success (total accepted, total failed, duration). Log at the record level only for failures, and only surrogate identifiers.

**Conflating "the function returned" with "the operation succeeded."** In async-heavy integration code, a function can return a resolved Promise while a downstream operation is still in-flight or has already failed in a way that was swallowed. Make the result object authoritative: the caller receives `{ outcome: "partial", accepted: 3953, failed: 47, failed_ids: [...] }` and decides what to do with it. The function's return value is the contract; don't let it lie.

**Alerting to a channel nobody watches.** An alert that fires into a Slack channel that has 200 messages a day is effectively no alert. Route integration failure alerts to a dedicated low-noise channel or a PagerDuty rotation with an on-call owner. The operations leader who owns the SaaS estate should be able to answer "who gets paged if the panel sync fails at 2 a.m.?" with a name, not a shrug.

---

## Terms used

**Correlation ID** — A unique identifier (typically a UUID) generated at the boundary of a request, job, or event and attached to every log event produced during that execution. Enables filtering all log lines from a single run across multiple services or sub-calls.

**Dead-man alert** — An alert that fires on the *absence* of an expected signal rather than the *presence* of an error. Example: if `job.completed` has not been logged by 03:00 UTC, alert. Catches failures where the process crashed before it could emit an error event.

**Explicit failure branch** — A code path that handles a specific failure mode with a deliberate outcome (throw, retry, mark-failed, alert) rather than absorbing the error silently or continuing with a null/empty default.

**Happy path** — The execution path where every precondition is met, every API call succeeds, and every response matches the expected schema. AI-generated code is highly optimized for this path and under-provisions the rest.

**Metric** — A numeric measurement emitted by your code that a monitoring platform aggregates and watches over time. Example: `panel_sync.records.failed`. More stable for alerting than log strings.

**Partial failure** — A failure mode where a batch operation succeeds for some records and fails for others. Common in bulk API endpoints. Requires per-record result inspection rather than a single status check.

**PII scrub** — The practice of removing or masking personally identifiable information from log events, error messages, and metrics before they are written to a logging platform. Required whenever upstream responses may echo back submitted payloads that contain participant data.

**Structured logging** — The practice of emitting log events as machine-parseable objects (typically JSON) with defined fields, rather than free-form human-readable strings. Enables query, aggregation, and alerting on specific fields.

**Surrogate key** — An opaque identifier (e.g., `p_a1b2c3`) that references a record in a system without itself encoding PII. Safe to log; requires a controlled database join to resolve to a real identity.

---

## Going deeper

The core mental shift this lesson asks for is from "logging as a debugging afterthought" to "observability as a design input." When you sit down to write or review an integration, the questions to answer before touching the happy path are: What does failure look like for this operation? Who needs to know? How fast? What information do they need to act? Answering those questions first drives the structure of your error handling and logging before a line of implementation exists.

For Interpret's GEG context specifically, the operational owner who manages the SaaS estate and vendor relationships is not going to SSH into a server to read logs. She needs a dashboard she can trust and an alert she can forward to the vendor when she opens a support ticket. That means your structured log fields need to be query-friendly, your alert messages need to include enough context to be actionable (job name, run time, failure count, a link to the filtered log view), and your metrics need to be named consistently across integrations so she can see the health of the full sync estate in one place, not one bespoke dashboard per AI-generated script.

The PII boundary in logging is not a technicality — it is a compliance and trust obligation. Interpret's panel members consented to participate in research, not to have their contact information indexed in a third-party log aggregation SaaS. Your logging configuration (field exclusion rules, log shipper filters, retention policies) is part of your data-handling posture, and it should be reviewed with the same rigor as your database access controls. If you are unsure whether your log platform stores data in a region or under terms compatible with your participant consent agreements, that is a question for the operations owner, not something to decide by default.

Finally: the discipline described here — explicit branches, structured events, metric counters, alert rules — is not expensive to implement once you have a template. The investment is in building that template the first time and then applying it consistently. The lesson's artifact is one write path fully instrumented. The R9 lesson (the hardening review as a repeatable pipeline) turns that template into a gate that every AI draft must pass before it touches production. But the gate only works if the underlying practices are solid — and that starts here.
