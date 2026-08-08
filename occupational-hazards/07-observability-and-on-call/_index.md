# Observability & On-Call

> Gaps in logging and alerting cost nothing to close in advance and everything to discover at 3am during the one incident that mattered.

---

### Logging & Tracing

- **Logging everything at INFO** — Use DEBUG for verbose internals, INFO for lifecycle events, WARN for recoverable anomalies, ERROR for actionable failures. Noisy INFO logs inflate ingestion costs and bury the signal you need in a real incident.

- **No logging in the error path** — Every `catch` block and every non-2xx response must emit a structured log at ERROR or WARN. At minimum: error message, stack trace, request ID, and affected resource ID. Add it before you think you need it.

- **Unstructured (plaintext) logs** — Emit JSON (or your platform's structured format) so fields are queryable without regex archaeology. At minimum: `timestamp`, `level`, `service`, `message`, and one correlation field. Tools like Pino, structlog, and zerolog make this the default.

```json
{
  "timestamp": "2026-08-07T14:32:01Z",
  "level": "error",
  "service": "checkout-api",
  "message": "payment capture failed",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "request_id": "req_9f2a",
  "resource_id": "order_88213"
}
```
*Every field here is queryable directly — no regex archaeology needed to find failed checkouts.*

- **No correlation/trace IDs across services** — Propagate a `trace_id` (W3C `traceparent` header or OpenTelemetry span context) at the edge and thread it through every downstream call and log line. Without it, cross-service debugging is manual grep-and-guess.

- **No dashboard a non-engineer can read during an incident** — Maintain one incident-time dashboard per service with user-facing metrics front and center (error rate, p99 latency, request volume). If only the author can interpret it, it will not be open when it is needed most.

---

### Alerting

- **Alerting only on CPU and memory, not business metrics** — Add alerts on user-facing KPIs: order failure rate, payment errors, login failures, queue depth. Infrastructure metrics are lagging indicators; business metrics tell you users are hurting now.

- **Alerting on causes instead of symptoms** — Alert on "checkout error rate > 1% for 5 min" not "DB connection pool at 90%". Cause-based alerts page prematurely and require diagnosis before you even know if users are affected; symptom-based alerts skip straight to impact.

- **Alert fatigue from uncurated pages** — Every alert that fires and is silently acknowledged without a ticket is training the team to ignore pages. Enforce a rule: every acknowledged alert either gets a runbook fix or a suppression with a linked issue. Audit and prune quarterly.

- **No threshold tuning pages on normal variance** — Use multi-window burn-rate alerts (e.g., SRE Workbook error-budget burn) or set thresholds to mean + 3 standard deviations over a stable baseline window. Never set a static threshold on the first day a metric exists.

---

### On-Call Readiness

- **No runbook for the alert that just paged you** — Every alert must link to a runbook in its body. The runbook needs: what this alert means, immediate triage steps (commands included), common root causes, and rollback procedure. Write the runbook before the alert ships.

- **No SLOs, so every prod argument is a vibes argument** — Define error budget SLOs (e.g., 99.9% success rate over 30 days) before you argue about reliability. An SLO converts "is this bad enough to page?" into a yes/no based on budget burn, not feelings.

- **No on-call handoff notes** — End every shift with a written handoff: open incidents, anything unstable, alerts that fired and why, and any config or deploy that landed in the last 24h. A Slack thread pinned to the on-call channel is sufficient; nothing verbal-only.

- **No documented escalation path when you are stuck** — The runbook must include an escalation section: who to call at tier-2 (with contact), when to escalate (e.g., "if not resolved in 30 min or blast radius > X"), and how to loop in the on-call manager. Define it before the incident, not during.

---

## Pre-flight checklist

- [ ] All log lines are structured JSON with `trace_id`, `level`, `service`, and `timestamp`.
- [ ] Every `catch` block and error path emits a log at WARN or ERROR.
- [ ] Trace context (`traceparent` or OpenTelemetry) is propagated across every service boundary.
- [ ] One incident dashboard exists per service; user-facing metrics are above the fold.
- [ ] Alerts fire on user-facing symptoms (error rate, latency), not only infra causes.
- [ ] Alerting thresholds are burn-rate or baseline-relative, not first-guess static values.
- [ ] Every alert links to a runbook with triage steps and rollback instructions.
- [ ] SLOs and error budgets are defined and visible to the team.
- [ ] Business-metric alerts exist alongside infra alerts (payment errors, queue depth, etc.).
- [ ] On-call handoff notes are written at shift end, not skipped.
- [ ] Escalation contacts and criteria are documented in the runbook before an incident starts.
