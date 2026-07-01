# Integration Reliability — Webhooks, Idempotency & Not Losing Data Between Systems

Every integration connecting Interpret's CRM hub to its satellite tools — incentives/payments, behavior/profile, survey platforms, video-rescreening — is a trust claim waiting to be falsified. The claim is: "data moved from A to B, completely, correctly, and only once." Most glue code never proves that claim; it simply assumes it. **Every integration is guilty until monitored: assume it will fail silently, so design it to fail loud, re-run without corrupting data, and prove that every participant record arrived exactly once.** The ten rungs below build that proof from first principles — starting with what an integration even is, climbing through the specific mechanics that prevent silent loss and corruption, and arriving at a complete reliability architecture where absence itself triggers an alarm.

```mermaid
flowchart TD
    A["Source System\n(e.g. Survey Tool)"] -->|"webhook / REST call"| B["Glue Layer\n(AI-generated or custom)"]
    B -->|"validated, acked, queued"| C["Durable Queue / Table"]
    C -->|"idempotent worker"| D["Destination System\n(e.g. CRM Hub)"]
    D -->|"lineage tag written"| E["Audit / Lineage Store"]
    C -->|"max retries exhausted"| F["Dead-Letter Queue"]
    F -->|"human alert + replay"| D
    G["Reconciliation Job"] -->|"counts source vs dest"| H{"Drift?"}
    H -->|"yes"| I["Alert / Investigate"]
    H -->|"no"| J["All clear"]
```

*Overview: one participant event flowing from source to destination through every safeguard in this guide — queue, idempotent worker, DLQ, and reconciliation acting as the safety net beneath it all.*

---

## Rung 1 — Beginner: What an Integration Actually Is — and Why Glue Breaks Quietly

**Cluster: integration anatomy, the request/response handshake, read vs write, the silent-failure premise.**

An integration is a handshake agreement between two SaaS tools that neither was built to speak to natively. Picture the CRM hub and the incentives/payments satellite as two offices staffed by people who don't share a language. The glue code — a small script, a Zapier workflow, an AI-generated connector — is the translator standing in the hallway passing notes. Each note follows a format both sides agreed on: an HTTP request leaves one office, crosses a wire as a JSON body, and lands in the other office as a status-code response confirming receipt. In Interpret's estate this translator is often AI-generated and has no clear owner, which means when it starts mistranslating nobody notices, because the hallway has no windows.

That invisibility is the core fear. When a website goes down, every visitor sees a white screen within seconds — the alarm is the experience itself. When a broken integration drops panelist records, the CRM simply stops receiving new completions. No error page, no alert, no complaint — just a slowly diverging truth between what the survey tool recorded and what the CRM believes. A read integration (pulling a survey-question list) carries low blast radius when it fails: researchers see stale options. A write integration (pushing a payment trigger, updating a participant's consent flag, or toggling a COPPA-protected minor's profile) carries catastrophic blast radius: money moves wrong, or a participant who opted out gets contacted again. The silent failure is always the dangerous one.

**Handle:** A one-page inventory of one real-shaped integration (e.g., survey-completion event → CRM participant record update) listing: the two endpoints (source system + destination system), direction of data flow, the specific fields that cross the wire, and a plain-English description of what would visibly — or invisibly — happen if it silently stopped today.

---

## Rung 2 — Beginner: The Failure Surface — Every Way a Wire Between Two Systems Can Snap

**Cluster: taxonomy of integration failure modes — network, auth, schema, rate, semantic, and the "fails into the void" problem.**

The wire between two systems can snap in at least six distinct ways, each with its own character. A network blip produces a timeout — the request leaves but never arrives, or arrives but the response never returns. An expired OAuth token produces a 401 — the credentials rotated on a schedule nobody tracked. Schema drift produces a parse error or a silent null — the survey tool renamed `participant_id` to `panelist_uuid` on their Tuesday release and nobody told your connector. A rate-limit breach produces a 429 — your sync hammered their API at midnight and got throttled, so half the records simply weren't written. A mid-run crash produces a partial write — 4,000 of 10,000 rows committed, the job died, and nobody knows which 6,000 are missing. And the most treacherous: semantic corruption — an AI-generated field-mapping script quietly flipped `opt_out` to `opt_in`, the response was a cheerful 200 OK, and the data is now wrong in a way no error log will surface.

What matters for Interpret's operational estate is the loud-versus-silent axis. A 500 server error is loud: logs light up, dashboards turn red, someone gets paged. A webhook that stops arriving, a sync that accepts garbage data and returns success, a consent flag silently reversed — those are silent, and silence is what turns a bug into a compliance incident. When a panelist who legally opted out gets re-contacted because a field-mapping error flipped their flag, that is not a technology problem that can be walked back with an apology. It is a regulatory exposure and a trust breach with a real human being. The failure taxonomy exists so you can look at every integration and ask: if this specific mode fires, would anyone know within an hour — or would it drift for a week before a researcher noticed the numbers looked off?

**Handle:** A failure-mode table for the inventoried integration from Rung 1. Each row names a failure mode, describes exactly how it would manifest in this specific integration, and honestly classifies whether it would be loud (immediate visible signal) or silent (nobody would notice without deliberate monitoring) under today's setup.

---

## Rung 3 — Novice: Webhooks — Receiving Events Without Dropping or Trusting Them Blindly

**Cluster: webhooks vs polling, signature verification, the fast-ack-then-queue rule, the "webhook stopped firing" blind spot.**

A webhook is the other system ringing your doorbell when something happens — a participant completed a survey, an incentive payment cleared — rather than you standing at the peephole checking every ten seconds (polling). The doorbell is cheaper, faster, and more real-time. But it introduces two non-negotiables the moment you open the door. First: verify the signature. Every reputable webhook sender includes an HMAC — a cryptographic fingerprint computed from the payload and a shared secret — in the request headers. Your receiver must recompute that fingerprint and reject anything that doesn't match. Without this, any attacker can POST fake panelist completions to your endpoint and your CRM will swallow them as gospel. Second: acknowledge immediately. Return an HTTP 200 within milliseconds. Senders have short timeout windows; if you respond slowly because you were doing heavy database work first, the sender assumes failure and retries — or worse, marks your endpoint as degraded and stops sending entirely.

The receive-then-queue pattern resolves the tension: accept the raw payload, verify the signature, write the event to a durable table or queue (it is now safely stored), return 200, and let a separate background worker do all the real processing. This decouples the sender's patience from your system's speed. If the downstream CRM is slow, the queue absorbs it; the sender already has its acknowledgment and is satisfied. The scariest webhook failure is not a bad payload — it is a healthy-looking endpoint that simply stops receiving events. The survey tool's config page still shows your URL as active. Your receiver is running. But something upstream changed (an IP allowlist, a config toggle, a deleted webhook registration) and the doorbell is no longer wired to anything. Without a heartbeat — an expected event that should arrive at a known cadence — you will not notice until a researcher asks why last Tuesday's completions are missing.

**Handle:** A webhook receiver checklist (signature verification step, ack timing target, durable-write-before-ack confirmation, heartbeat/dead-man's-switch) plus a sketch of the receive → verify → ack → enqueue path for one specific event type from the inventoried integration.

---

## Rung 4 — Novice: Idempotency — The Property That Lets You Re-Run Without Wrecking Data

**Cluster: at-least-once delivery, duplicate events, idempotency keys, dedup, idempotent writes vs blind inserts.**

Networks guarantee at-least-once delivery, never exactly-once. This is not a bug in your system — it is a property of distributed infrastructure. The same survey-completion webhook will arrive twice when the sender retried because your 200 took 900ms instead of 500ms. Your retry logic (Rung 5) will replay a payment trigger when the first attempt timed out. The question is never "will this run twice?" but "when it runs twice, does anything break?" Idempotency is the property that answers no: doing the operation twice leaves the system in exactly the same state as doing it once. Think of an elevator call button — mashing it five times still dispatches one elevator. A blind `INSERT INTO payments` executed twice creates two payment records and pays one participant twice. An idempotent upsert keyed on a stable `event_id` executes twice and writes one payment record both times.

The mechanism is an idempotency key: a stable identifier for this specific logical operation — typically the event's own `id` field from the source system, or a key you mint at the start of a job. Before executing the write, you check a deduplication store (a database table, a Redis key, a column with a unique constraint) for that key. If it's already there, you return the prior result and skip the work. If it's new, you execute, then record the key. For Interpret's incentives/payments satellite this is not an academic exercise: double-paying a research participant is real money leaving a real bank account, and it erodes the participant trust that makes the GEG panel valuable. This rung is the single most important reliability property in the entire guide — almost every other safeguard (retries, replay from DLQ, ETL resumability) is only safe because the underlying operation is idempotent.

**Handle:** Take one write operation from the inventoried integration (e.g., "mark participant as paid") and redesign it to be idempotent: name the idempotency key, describe where it is stored, and write out the check-before-write logic in plain prose or pseudocode.

---

## Rung 5 — Intermediate: Retries, Backoff & Jitter — Trying Again Without Making It Worse

**Cluster: transient vs permanent errors, exponential backoff, jitter, retry budgets, the retry storm / thundering herd.**

Not every failure deserves a retry, and treating them all the same is how a glue script turns a momentary hiccup into a prolonged outage. A 500 (internal server error) or 429 (rate limited) is transient — the other system is temporarily struggling, and waiting then retrying is the right response. A 400 (bad request) or 401 (unauthorized) is permanent — the payload is malformed or the credentials are wrong, and retrying immediately will produce the same result a hundred times in a row. Exponential backoff is the cadence for transient failures: wait 1 second, then 2, then 4, then 8 — giving the struggling system space to recover rather than hammering it while it is already on the ground. Add jitter: a small random offset (say, ±20% of the wait time) so that when a thousand clients all hit a 429 at the same second and start retrying, they don't all fire again at the exact same second and re-crush the service. That synchronized re-crush is the thundering herd, and it is the primary way a retry mechanism converts a brief outage into a prolonged one.

The guardrails that prevent an infinite retry loop: a retry budget — a maximum number of attempts (commonly 3 to 7) after which the event is declared permanently failed and handed off to the dead-letter queue (Rung 6). Respect `Retry-After` headers when the vendor sends them; they are telling you exactly when they will accept requests again. And always connect back to idempotency (Rung 4): retries are only safe if the operation is idempotent. A retry on a non-idempotent write does not recover from failure — it compounds it. AI-generated glue code is the most common source of naive tight-loop retries with no backoff; it sees a failure, retries immediately in a `while` loop, and can generate thousands of requests in seconds, making the vendor's problem your incident too.

**Handle:** A retry policy spec for one integration: which HTTP status codes trigger a retry vs an immediate dead-letter, the backoff schedule (base interval, multiplier, max interval), the jitter strategy, the maximum number of attempts, and the exact action taken when attempts are exhausted.

---

## Rung 6 — Intermediate: Dead-Letter Queues — Catching What Failed So Nothing Falls Into the Void

**Cluster: when retries are exhausted, dead-letter queue, poison messages, manual replay, the "nothing disappears" guarantee.**

When retries run out, the event still failed. The wrong answer — the answer that almost all naive glue code defaults to — is to log the error and move on. The record of a panelist's survey completion, or a consent update, or a payment trigger simply vanishes into a log file that nobody reads. The right answer is a dead-letter queue: a dedicated holding pen where every permanently-failed event is parked, intact, with its full payload, its error message, and a timestamp, awaiting a human to inspect it and decide what to do. Think of the post office's undeliverable-mail room. No letter gets shredded on arrival — it sits labeled and sorted until someone can resolve the address problem and redeliver it. The DLQ is that room, and the "nothing disappears" guarantee is the principle it enforces.

For Interpret's operational reality, the DLQ converts a silent data-loss event into a visible, recoverable one. Without it: "that panelist's survey completion just vanished." With it: "three events are sitting in the DLQ; two have a schema-mismatch error from the survey tool's new field, one has a 401 that probably means the token rotated. Here is how to replay them once the fix is deployed." Cover two important edge cases: poison messages (a single malformed event that will always fail must be isolated so it does not block all subsequent events from processing — a per-event retry counter solves this), and DLQ depth as a first-class alarm signal. A DLQ that grows from zero to fifty items in an hour is not background noise. It is a leading indicator that something upstream broke, and the alarm should fire before the researcher's spreadsheet shows a gap.

**Handle:** A DLQ design for one pipeline: what events get dead-lettered (and under what conditions), what metadata is captured alongside the payload (error message, attempt count, timestamp, source event id), how a human is alerted when depth crosses a threshold, and the step-by-step replay procedure once the underlying fault is fixed.

---

## Rung 7 — Advanced: Sync & ETL — Moving Data in Bulk Without Mangling It on the Way In

**Cluster: batch sync vs streaming, schema validation on ingest, data mapping, partial-failure / resumability, the half-dead sync job.**

Beyond per-event webhooks, Interpret's estate runs bulk synchronization jobs: extract a day's worth of participant behavior data from the behavior/profile tool, transform it (clean nulls, normalize date formats, map field names), and load it into the CRM. The cardinal rule at the door of every such pipeline is validate the schema on ingest. Never trust the incoming shape just because last week's shape was fine. If the behavior tool adds a new nullable column, sends an ISO date where you expected a Unix timestamp, or silently changes an enum value, a schema contract at the ingest boundary rejects or quarantines that payload before a single row lands in the CRM. Writing garbage data successfully is worse than writing no data at all — the garbage looks like truth, and decisions get made on it.

Data mapping is the second load-bearing concern: their field called `participant_id` is your field called `panelist_uuid`. This translation table is the kind of thing an AI-generated script gets half-right — mapping most fields correctly while silently dropping one, or reversing a boolean for a field it could not confidently match. The mapping must be explicit, versioned, and tested against real samples, not assumed from field-name similarity. Then there is the half-dead job: a sync that processes 4,000 of 10,000 records before the process crashes. Without checkpoints — periodic markers of how far the job progressed — you face a binary choice: skip the remaining 6,000 panelists (silent data loss) or re-run the whole job and double-process the first 4,000 (idempotency violation if the write operations aren't safe to replay). Resumable jobs checkpoint progress to durable storage and restart from the last confirmed checkpoint, not from the beginning.

**Handle:** An ingest contract for one sync job: the schema the incoming data must conform to (field names, types, nullability), the explicit field-mapping table from source to destination names, and a description of how the job records checkpoints and resumes from mid-run failure.

---

## Rung 8 — Advanced: Lineage & Reconciliation — Proving Every Record Arrived, Exactly Once

**Cluster: data lineage ("where did this come from?"), reconciliation counts, drift detection, exactly-once accounting, audit trail.**

Reliability is not "the job ran without throwing an error." It is "I can prove the data is complete and correct." Data lineage means every record that lands in the CRM carries a tag answering three questions: where did this record originate (survey tool, behavior platform, manual upload), via which job or event pipeline did it travel, and when did it arrive? When a researcher notices that a panelist's profile shows an unexpected consent state, lineage makes the investigation a query rather than a detective novel — you trace the record back through the pipeline to the exact source event and the exact transform that produced the value. Think of chain of custody on physical evidence: every hand the evidence passed through is documented so the chain can be audited, contested, or vindicated in court.

Reconciliation is the periodic proof that the chain held. The survey tool's internal count says 1,200 survey completions were recorded today. The CRM shows 1,180 panelist records updated. The difference is 20. Reconciliation is how you catch that gap — after the fact, as a safety net beneath all the earlier safeguards — and reconciliation is what transforms "I trust the integration" into "I can show you the numbers." The cadence matters: daily reconciliation catches yesterday's silent failures; hourly reconciliation narrows the exposure window for high-stakes pipelines like consent-flag updates or payment triggers. For Interpret, this is the answer to the interviewer's implicit question: "how do I know the data is right?" You know because the counts match, the lineage is tagged, and when they diverge an alert fires before anyone has to ask.

**Handle:** A reconciliation check for one data flow: the two counts being compared (source system's count vs destination system's count), the query or API call that produces each count, the cadence the check runs on, the lineage tag schema attached to each record, and the alert condition (what divergence threshold triggers human review).

---

## Rung 9 — Expert: Living With Third Parties — Rate Limits, API Changes & Graceful Degradation

**Cluster: rate-limit budgeting, version pinning, breaking-change detection, graceful degradation, vendor-trust boundaries, OAuth token lifecycle.**

Every satellite in Interpret's estate is a third party: you do not control their release schedule, their rate limits, or their uptime. Version pinning is the first line of defense against their Tuesday releases breaking your Wednesday sync — explicitly lock every API client to a specific, named API version (e.g., `/v2/participants`, not `/participants`) so that when the vendor ships a breaking change to v3 it does not silently corrupt your integration. Proactive OAuth token lifecycle management is the second: track when each access token and refresh token expires, refresh them on a schedule before expiry rather than waiting for a 401, and alert if a refresh attempt fails. The expired-token 401 is one of the most common silent outages in SaaS estates — the token rotated quietly during a holiday weekend, nobody noticed, and a sync job has been failing for three days.

Rate-limit budgeting means treating your allocated request quota as a shared resource to be managed, not unlimited capacity to consume. Know the vendor's limits (requests per minute, per day, per endpoint), measure your actual consumption, and build headroom — a sync job that uses 80% of the daily quota in a single overnight run leaves nothing for daytime event-driven calls. Graceful degradation is the defined behavior when a satellite is temporarily down or throttling: the system queues incoming events, serves last-known-good data where reads are involved, and surfaces a clear status ("incentives tool unavailable, payment actions paused") rather than failing in unpredictable ways or corrupting data trying to push through. Every vendor is a trust boundary: validate and schema-check everything coming from them as if it were untrusted input, because their engineers ship changes on their schedule without coordinating with yours.

**Handle:** A third-party resilience plan for one vendor integration: the pinned API version, the token-refresh schedule and failure alert, the rate-limit budget (quota, current consumption estimate, headroom), and a plain-English definition of the system's degraded-mode behavior when that vendor becomes unavailable.

---

## Rung 10 — Master: Designing a Reliable Integration End-to-End — and Making Failure Loud

**Cluster: composing all nine rungs into one resilient flow, observability/monitoring, alerting on absence, the human-approval gate (PanelOps), owning the un-break-able.**

Every rung in this guide is one safeguard. Mastery is composing them into a single, coherent flow for a real participant-facing integration. A survey-completion event arrives as a signed webhook (Rung 3). Your receiver verifies the signature, writes the raw event to a durable queue, and returns 200 in under 100ms. A background worker picks up the event, checks its idempotency key against the dedup store, and skips if already seen (Rung 4). If new, it calls the CRM API, applying exponential backoff with jitter on transient failures (Rung 5). After max retries, the event is routed to the dead-letter queue with full metadata and an alert fires (Rung 6). Any bulk backfill or ETL to reconcile gaps runs schema validation at the door, uses explicit field mapping, and checkpoints progress (Rung 7). Every record written to the CRM carries a lineage tag, and a nightly reconciliation job compares the survey tool's count to the CRM's count (Rung 8). The CRM API call is made against a pinned vendor version using a proactively-refreshed OAuth token with a defined degraded-mode fallback (Rung 9). And for the one step in this chain that is participant-facing and destructive — triggering the actual incentive payment — a human-approval gate holds the action in a pending state until an authorized operator reviews and confirms it, with the full event context visible (PanelOps). That is the decline-before-execute principle made concrete: least-privilege access to the payments satellite, no automated write without a human signature in the loop.

The capstone insight is about monitoring the absence of events, not just the presence of errors. A DLQ with fifty items is a visible, loud problem. A webhook that simply stops arriving produces no DLQ entries, no error logs, no alerts — just silence. A heartbeat or dead-man's switch solves this: if the survey tool should fire a completion event at least once every two hours and four hours have passed, that silence is itself an alarm. The full set of loud-failure signals for a mature integration: DLQ depth above threshold, reconciliation count divergence above threshold, missing heartbeat past expected window, and OAuth token expiring within 48 hours with no refresh. These four signals together cover the failure modes that every integration estate routinely misses. When they all page a human who owns the integration — who treats "I own it" not as a phrase but as an architecture — that is how the one sentence becomes true: I won't make your integrations and your data my mess. I build for reliability, I change things safely, and when something breaks I own it and make it un-break-able.

**Handle:** A complete reliability design document for one real-shaped Interpret integration: the end-to-end flow annotated with which rung each safeguard comes from (webhook receiver → idempotent worker → retry policy → DLQ → ETL ingest contract → reconciliation check → third-party resilience plan → human-approval gate for destructive actions), and the explicit list of the four monitoring signals that make failure loud for this integration.
