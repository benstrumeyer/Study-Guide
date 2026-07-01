# Designing a Reliable Integration End-to-End — and Making Failure Loud

> Compose all nine rungs into one flow behind a human-approval gate, then make failure loud — because every integration is guilty until monitored.

**Tier:** Master · **Lesson handle:** A complete reliability design doc for one real-shaped integration, annotated by rung, with the four loud signals that make failure visible to a named human owner.

---

## Intuition

Imagine you hire a courier to deliver consent forms to every member of your research panel. The courier leaves the building, you watch the door close, and then — nothing. No delivery receipts. No manifest. No phone call if a form never arrives. You assume it's fine because no one called to complain. Three weeks later you discover half the forms were dropped in a puddle on block two. The participants never got them. You built a workflow that could fail invisibly, and it did.

That is exactly the shape of an unmonitored integration. The webhook stops firing. The sync job exits with code zero but writes zero rows. The OAuth token expires at 2 a.m. and every subsequent call fails silently. Nobody gets paged. Nobody notices until a researcher asks why the incentive payments never went out, or until a participant calls your support line furious that they completed a 45-minute video interview and received nothing.

This final lesson does not introduce a new concept. It assembles the nine things you already know — signature verification, fast-ack, idempotent workers, retry backoff, dead-letter queues, reconciliation, lineage, rate budgets, version pinning — into one coherent design, then adds the layer that makes the whole thing actually trustworthy in production: **observability that alerts on absence, not just presence, and a human-approval gate before anything touches a participant record.**

The one sentence the operations owner of this estate needs to believe is: "I won't make your integrations and your data my mess — I build for reliability, I change things safely, and when something breaks I own it and make it un-break-able." This lesson is that sentence rendered as an architecture.

---

## What's actually happening

### The nine rungs as one pipeline

When a real event enters your system — say, a participant completes a video re-screening session and the video platform fires a webhook — every rung activates in sequence:

**Rung 3 (webhook):** Your receiver verifies the HMAC signature on the raw body before touching anything else. If it fails, you return 400 and log the rejection. If it passes, you return 200 immediately — the fast-ack — and drop the raw payload into a durable queue. You never do real work inline.

**Rung 4 (idempotency):** The worker that picks up the queue message extracts or generates an idempotency key (the platform's event ID, or a hash of event-type + participant-ID + timestamp). Before processing, it checks whether that key was already processed. If yes, it acks the message and exits cleanly. Duplicates cannot corrupt data.

**Rung 5 (retry + backoff):** If the downstream call fails transiently — rate limit, 503, timeout — the worker waits with exponential backoff and full jitter before retrying. It does not hammer the vendor. It does not retry indefinitely. After N attempts the message is exhausted.

**Rung 6 (DLQ):** Exhausted messages land in the dead-letter queue. They did not disappear. An alert fires when DLQ depth exceeds zero. A human looks at every dead letter, decides whether to replay, fix the root cause, or escalate. Nothing falls into the void.

**Rung 7 (sync/ETL):** Alongside the event stream, a scheduled sync job reconciles bulk state — pulling the full participant roster from the video platform and comparing it against your Supabase panel record. Schema validation runs on ingest; bad rows are rejected and logged, never silently coerced.

**Rung 8 (lineage + reconciliation):** After every sync, a reconciliation job counts source rows versus destination rows, flags drift, and records provenance: "these 847 records came from VideoVendor export job #4412 at 03:00 UTC." Drift above threshold pages the data owner.

**Rung 9 (third-party lifecycle):** The vendor call is pinned to a specific API version. OAuth token expiry is tracked proactively — a token-expiry-soon alert fires 48 hours before the token dies, not after. Rate-limit headroom is monitored; if the worker is consuming more than 70% of the daily quota, an alert fires before the quota is exhausted.

### The human-approval gate

Not every action in this pipeline is equivalent. Reading a participant's profile to decide eligibility is low-risk. Sending an incentive payment of $75 to a participant's bank account is not. Deleting a participant's biometric video is not. Emailing 4,000 panelists with a corrected consent form is not.

The PanelOps design introduces a hard gate between the integration and any destructive or participant-facing action. The worker queues the proposed action — "send $75 to participant #GEG-00441 via incentive platform" — and the system pauses. A human reviewer sees the action, the context, and the audit trail that led to it. They approve or decline. Only on approval does the system call the vendor. The audit log records both the decision and the approver.

This is not bureaucracy. It is the only way to catch the class of bug that passes all automated tests: the worker that correctly implements "send payment to participant" but was triggered by a duplicate event, or by a misconfigured sync job that imported the same cohort twice. No signature check, no idempotency key, no schema validator catches that. A human reviewing a batch of 4,000 pending payments who sees 8,000 pending payments catches it immediately.

### Making failure loud: the four signals

Monitoring for errors is table stakes. The harder and more important skill is alerting on **absence** — the thing that should have happened but did not.

**Signal 1 — DLQ depth > 0.** Any message in the dead-letter queue represents a real event that your system failed to process after exhausting retries. DLQ depth zero is the only acceptable steady state. Alert immediately on any non-zero value. Route to the engineer who owns that integration.

**Signal 2 — Reconciliation drift.** After every sync job, source count minus destination count should be zero. If it is not, data is missing or duplicated. Alert on drift above a threshold (even a threshold of one, for PII-sensitive pipelines). Route to the data owner.

**Signal 3 — Missing heartbeat (dead-man's switch).** This is the hardest signal and the most important. The webhook that fires every time a participant completes a screener — you expect it at some minimum frequency. Configure a heartbeat monitor: "if I have not received an event from VideoVendor in 6 hours during business hours, page me." The silence is the signal. A webhook that stopped firing looks identical to a webhook that never existed unless you are watching for its absence.

**Signal 4 — Token-expiry-soon.** OAuth tokens expire. When they do, every downstream call fails with 401 until someone notices. Check token expiry on a schedule. Fire an alert 48 hours before expiry. Route to the person who has permission to rotate it. Never let a token expire in production unannounced.

Each of these four signals routes to a **named human owner**, not a generic ops queue. The DLQ alert goes to the engineer who built that integration. The reconciliation alert goes to the researcher who depends on that data. The heartbeat alert goes to the vendor relationship manager who can call the platform's support line. Alerts with no named owner are alerts that get ignored.

---

## The workflow (copy this)

```
flowchart TD
  WHOOK[Signed webhook received] --> ACK[Fast-ack 200 OK]
  ACK --> QUEUE[Durable queue]
  QUEUE --> IDEM{Idempotency check}
  IDEM -- duplicate --> DROP[Ack + exit]
  IDEM -- new --> WORK[Idempotent worker]
  WORK --> GATE{Destructive or\nparticipant-facing?}
  GATE -- no --> VENDOR[Version-pinned vendor call]
  GATE -- yes --> HAPPROVE[Human-approval queue]
  HAPPROVE --> REVIEW[Human reviews + decides]
  REVIEW -- approve --> VENDOR
  REVIEW -- decline --> AUDITD[Audit log: declined]
  VENDOR --> LINEAGE[Write lineage record]
  LINEAGE --> DONE[Done]
  WORK -- transient fail --> BACKOFF[Backoff + jitter retry]
  BACKOFF --> WORK
  BACKOFF -- exhausted --> DLQ[Dead-letter queue]
```

*The happy path and the failure path side by side: every message either completes with a lineage record or lands in the DLQ — nothing falls into the void, and destructive actions always pass through the human-approval gate.*

---

```mermaid
flowchart TD
  subgraph SIGNALS["Four loud signals"]
    S1["DLQ depth > 0"]
    S2["Reconciliation drift"]
    S3["Missing heartbeat\n(dead-man's switch)"]
    S4["Token-expiry-soon"]
  end

  subgraph GATE["Human-approval gate"]
    HAG["Destructive /\nparticipant-facing action\nqueued for review"]
    DECLINE["Decline → audit log"]
    APPROVE["Approve → vendor call\n+ audit log"]
  end

  S1 --> ROUTER["Alert router"]
  S2 --> ROUTER
  S3 --> ROUTER
  S4 --> ROUTER

  ROUTER --> OWNER["Named human owner\n(paged immediately)"]
  OWNER --> TRIAGE["Triage"]
  TRIAGE --> REPLAY["Replay DLQ message"]
  TRIAGE --> FIX["Fix root cause"]
  TRIAGE --> ROTATE["Rotate token"]
  TRIAGE --> ESCALATE["Escalate to vendor"]

  HAG --> REVIEWER["Human reviewer"]
  REVIEWER --> DECLINE
  REVIEWER --> APPROVE
```

*Making failure loud: every monitored signal routes to a named human who can act — and every destructive action is gated behind a human decision before it reaches the vendor.*

---

## Produce the artifact

Write a **reliability design doc** for one integration that resembles Interpret's estate. A concrete shape to use: "VideoVendor fires a webhook when a GEG panel member completes a biometric screener session; we must record the completion, update the participant's profile in our panel database, and — if they qualify — trigger an incentive payment."

Structure the doc with these sections:

**1. Integration map (Rung 1 annotation)**
Name the two systems, the direction of data flow, and whether each call is read or write. State what breaks silently if this integration goes down.

**2. Failure surface (Rung 2 annotation)**
List at least five failure modes specific to this integration: what happens if the webhook signature is wrong, if the participant ID doesn't exist in the panel, if the incentive platform is at its rate limit, if the token expires mid-batch, if the session-complete event fires twice.

**3. Receiver design (Rung 3 annotation)**
Describe the fast-ack contract, the signature verification step, and what happens if the webhook fires and no one is listening.

**4. Idempotency design (Rung 4 annotation)**
Name the idempotency key. Describe the dedup check. Explain what happens if the same session-complete fires twice — walk through what the database looks like after both events are processed.

**5. Retry and DLQ policy (Rungs 5–6 annotation)**
State the retry schedule (attempt 1 immediately, attempt 2 after 30 s with jitter, attempt 3 after 2 min with jitter, then DLQ). Name who owns the DLQ. Describe the replay procedure.

**6. Sync and reconciliation schedule (Rungs 7–8 annotation)**
Describe the nightly bulk sync that cross-checks VideoVendor's session log against your panel completion records. State the reconciliation query and the drift threshold that triggers an alert.

**7. Vendor lifecycle (Rung 9 annotation)**
State which API version is pinned. State the token rotation schedule. State the rate-limit budget and the early-warning threshold.

**8. Human-approval gate**
Identify which actions in this flow require human approval before execution. For this integration, the incentive payment is the obvious candidate — a payment over $50, or any batch payment to more than 10 participants, routes through the approval queue. Describe what the reviewer sees: participant ID, session ID, payment amount, the lineage trail that led to this action being proposed, and the idempotency key proving it hasn't already been paid.

**9. The four loud signals — with owners**
Fill in this table for your integration:

| Signal | Condition | Owner | Response |
|---|---|---|---|
| DLQ depth | > 0 | Integration engineer | Inspect, replay or escalate |
| Reconciliation drift | Source != destination | Data lead / researcher | Audit the sync job |
| Missing heartbeat | No webhook in 6 hrs (business hours) | Vendor relationship owner | Call VideoVendor support |
| Token-expiry-soon | < 48 hrs remaining | Platform admin | Rotate OAuth token |

**10. The "guilty until monitored" sign-off**
End the doc with one paragraph that a non-technical operations leader can read. It should explain, in plain language, what happens when this integration fails — and how they will know before it becomes a crisis.

---

## Pitfalls

**Monitoring only the happy path.** Dashboards full of green "events processed" counters are reassuring and misleading. If the webhook stops firing, the counter stops incrementing — it doesn't go red. You need a dead-man's switch that fires when the counter *hasn't* incremented.

**The DLQ nobody watches.** A dead-letter queue that nobody has been assigned to own is a graveyard. Messages accumulate. The alert fires. It goes to a shared inbox. Nobody triages it. Six weeks later someone opens the queue and finds 400 unprocessed payment events from a failed batch run. Make every DLQ have a name on it.

**The approval gate that becomes a rubber stamp.** If the human-approval queue is always "approve everything," it provides no protection. Two things prevent this: first, the reviewer should see enough context to actually evaluate the action (not just "approve payment: yes/no" but "approve $75 payment to participant GEG-00441 for session #9912, who has not previously received payment for this session, triggered by event xyz"). Second, the system should surface anomalies — "this batch is 2x the size of the last 5 batches" — so that something unusual is visibly unusual.

**Version drift on a "stable" vendor.** Vendors deprecate API versions. They announce it in a blog post you didn't subscribe to, or in an email to an account that no longer exists. Pin the version, but also set a calendar reminder to check the vendor's changelog quarterly. The token rotation calendar is a good place to add this.

**Reconciliation that only counts rows.** Row count matching is necessary but not sufficient. A sync that imports 847 records where 200 of them have a null `session_completed_at` because of a schema mismatch will pass a row-count check and fail a data-quality check. Reconciliation should include at least one field-level completeness check on a critical column.

**Treating the design doc as a one-time artifact.** This document should be a living record, stored where the team can find it, updated when the integration changes, reviewed when a vendor announces a breaking change. The moment it diverges from reality it becomes harmful — it gives false confidence to the next person who reads it.

---

## Terms used

**Audit log** — An append-only record of every action, decision, and event in the system, including who approved what and when. Distinct from application logs; audit logs are for accountability, not debugging.

**Dead-man's switch (heartbeat monitor)** — An alert that fires when an expected event *fails to arrive* within a defined window. The inverse of a threshold alert; silence is the signal.

**Dead-letter queue (DLQ)** — A holding area for messages that have exhausted all retry attempts. Messages here did not disappear; they are waiting for human triage.

**Drift** — The difference between what the source system says is true and what the destination system has recorded. Drift above zero means data is missing or inconsistent.

**Fast-ack** — Returning HTTP 200 to a webhook sender immediately upon receipt, before doing any real processing, so the sender does not time out and retry.

**Human-approval gate** — A checkpoint in an automated workflow where a human must review and explicitly approve a proposed action before the system executes it. Core to the PanelOps / decline-before-execute model.

**Idempotency key** — A unique identifier attached to an operation such that executing the operation multiple times with the same key produces exactly the same result as executing it once.

**Lineage** — A record of where a piece of data came from: which source system, which job run, which timestamp, which raw payload.

**Reconciliation** — A periodic comparison of record counts and field values between a source system and a destination system to detect drift.

**Token-expiry-soon** — A proactive alert that fires before an OAuth or API token expires, giving a human time to rotate it before it causes production failures.

**Version pinning** — Hardcoding a specific API version in integration code so that vendor changes to a newer version do not silently alter behavior.

---

## Going deeper

The nine preceding lessons each gave you a tool. This lesson showed you that the tools are not independent — they interlock. The idempotency key is what makes DLQ replay safe. The fast-ack is what makes signature verification practical (you can reject forgeries without holding up legitimate events). The reconciliation job is what catches the failure mode that signature verification, idempotency, and retries all missed: the sync job that ran but wrote nothing.

The PanelOps thesis — least-privilege, human-approval gate, full audit — is not an organizational policy layered on top of the technical design. It is part of the technical design. The approval queue is a queue. The audit log is a database table with an append-only write policy. The alert routing to a named owner is a configuration value, not a verbal agreement.

The operations leader who owns this estate does not need to know the difference between exponential backoff and full jitter. She needs to know one thing: when something goes wrong, her phone will ring, she will know what broke and why, and the person calling her will already be fixing it. That outcome is not produced by good intentions. It is produced by the four loud signals, the named owners, the DLQ nobody is allowed to ignore, and the human-approval gate that caught the payment that would have gone out twice.

Build the monitoring before you build the feature. Write the design doc before you write the code. Name the owner before you deploy the integration. The integration is guilty until monitored — and "monitored" means a human is accountable for every signal, including the one that never came.
