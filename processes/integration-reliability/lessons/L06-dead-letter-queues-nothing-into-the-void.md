# Dead-Letter Queues — Catching What Failed So Nothing Falls Into the Void

> When retries are exhausted the event still failed; a dead-letter queue parks it intact for a human instead of losing it silently.

**Tier:** Intermediate · **Lesson handle:** A DLQ design document — what gets dead-lettered, what metadata is captured, how a human is alerted, and the step-by-step replay procedure.

---

## Intuition

Think about the last time you sent a letter to someone who had moved away. The postal service did not incinerate it. They stamped it "Return to Sender — Addressee Unknown" and placed it in the undeliverable-mail room where a clerk could review it, find a forwarding address, and send it on its way. No letter vanished. It waited, intact, for a human with the authority and context to make a decision.

A dead-letter queue (DLQ) is that undeliverable-mail room for your integration events. Every system in Interpret's panel operations estate fires events — a survey platform sends a completion webhook, an incentives platform acknowledges a payment, a video rescreening tool emits a consent record. Each one travels through some delivery mechanism, and each one can fail. The naive approach is to retry a few times and then log an error and move on. That "move on" is a silent deletion. The participant's completion record, the consent signal, the payment acknowledgement — gone. Nobody got paged. Nothing turned red on a dashboard. The data just stopped existing.

The DLQ rejects that bargain. It says: "If I cannot deliver this event after every retry strategy I have, I will not throw it away. I will place it somewhere safe, label it with everything I know about why it failed, and make sure a human can see it, understand it, and — when the underlying problem is fixed — send it again." This converts silent data loss into a visible, recoverable, replayable incident. For an organization managing a panel of real consented humans with PII and COPPA exposure, "visible and recoverable" is not a nice-to-have. It is the entire point.

---

## What's actually happening

### The life of an event that exhausts its retries

In Rung 5 you built a retry envelope: exponential backoff, jitter, a maximum attempt count. That machinery handles transient failures well — a brief network hiccup, a momentary database lock, a downstream service restarting after a deploy. But some failures are not transient. The receiving endpoint might have a schema bug that rejects every version of the event. The payload might reference a participant ID that no longer exists in the target system. The event might be malformed — truncated JSON, an unexpected null, a datetime string in the wrong timezone format. No amount of waiting and retrying will fix a structural problem. The system needs to stop trying and escalate.

Here is the decision tree your event processor should execute on every failed delivery attempt:

1. Attempt delivery.
2. If it fails, classify the error: is it retryable (network timeout, 429, 503) or terminal (400 Bad Request, 422 Unprocessable Entity, payload parse error)?
3. If retryable and under the retry budget, schedule a retry with backoff and jitter (Rung 5).
4. If retryable but the retry budget is exhausted, route to the DLQ.
5. If terminal on the first attempt, route to the DLQ immediately — do not waste retries on something you know will never succeed.

The DLQ is a persistent store. In practice it is often a second queue in the same queue infrastructure (AWS SQS has native DLQ support; Google Pub/Sub has dead-letter topics; RabbitMQ has dead-letter exchanges). You configure the main queue to automatically route exhausted messages there. In simpler setups it might be a dedicated database table with an index on status and a timestamp column. The implementation detail matters less than the guarantee: the event lands somewhere durable, it is never automatically deleted, and a human can find it.

### Poison messages and the blocking problem

A poison message is a specific, dangerous failure mode. Imagine your queue processes events in order: participant A completes a survey, participant B's record has a malformed field, participant C submits a consent form. If your processor crashes every time it reads participant B's record and then restarts and reads the same record again, participants C through Z are stuck behind a broken message forever. The queue is blocked. This is how one bad record in a batch silently halts all downstream processing — and nobody notices because the integration "looks healthy" (the process is running, no crash alerts fired).

A DLQ solves this. The processor reads participant B's record, fails on it a configured number of times (often just once for terminal errors), moves it to the DLQ, and continues to participant C. The main queue drains normally. The poison message is isolated in the dead-letter room where it cannot block anyone. This is the "nothing disappears, nothing blocks" guarantee working together.

### What metadata to capture alongside the dead-lettered event

A DLQ entry without context is nearly useless. When a human operator opens the dead-letter room twelve hours after an incident, they need to reconstruct exactly what happened. Capture at minimum:

- **The original event payload**, verbatim and unmodified. Do not compress it, do not redact fields at capture time (handle PII access controls at the review layer). You need the exact bytes that failed.
- **The event type and source system** — which integration produced this? Survey platform completion? Incentives payment ack? Video consent?
- **The participant or record identifier** — which human's data is stuck? (Critical for PII audit obligations.)
- **The timestamp of original receipt** — when did this event first arrive?
- **The number of delivery attempts** and the timestamp of each.
- **The error on the final attempt** — HTTP status code, error message, stack trace if available. This is the single most useful piece of debugging information.
- **The destination endpoint** that rejected the event.
- **A unique dead-letter ID** so the item can be referenced in incident notes and replay logs.

This metadata turns the DLQ from a graveyard into an audit trail. When the interviewer asks "can you prove what happened to participant 4,821's payment record?", the answer lives here.

### DLQ depth as a first-class alarm signal

A DLQ that is never monitored is theater. The operational insight is this: **DLQ depth is a leading indicator that your integration has a structural problem.** If three events fail and land in the DLQ in one hour, that might be noise. If three hundred events land there in one hour, something broke — a schema change on the upstream side, a credential rotation that invalidated your OAuth token, a new mandatory field the receiving system now requires.

Set an alarm on DLQ depth at a low threshold (even 1 or 5 items, depending on your event volume). Route that alarm to a channel the integrations owner can see — a Slack alert, a PagerDuty page, an email to the operations team. The alarm does not mean the integration is down. It means something needs human eyes now, before the queue backs up further and the recovery work compounds.

At Interpret's scale — a managed research panel where every event represents a real person's participation record — a DLQ that silently fills up is an operational liability. If a batch of survey completions fails to sync to the CRM hub and nobody notices for a week, the incentives platform might have already paid those participants (or failed to), the research team's counts are wrong, and reconciling the mess takes far longer than fixing the original problem would have. The alarm is cheap. The cleanup is not.

### The replay procedure

Dead-lettering is only half the work. The other half is replay: getting the stuck events delivered once the underlying problem is fixed.

Replay is not "re-enqueue everything in the DLQ at once." That is how you create a thundering herd against a system that just recovered. The right replay procedure is:

1. **Identify root cause.** Read the metadata. What was the error? Is the fix deployed?
2. **Verify the fix.** Take one dead-lettered event and manually replay it. Did it succeed? Check the destination system to confirm the record arrived.
3. **Replay in controlled batches.** Re-enqueue a small batch (10–50 events), watch the main queue's processing rate and the destination system's load, confirm the events land successfully.
4. **Drain the remaining DLQ** at a rate the downstream system can absorb — ideally with the same backoff/rate-limiting logic that governs normal delivery.
5. **Confirm DLQ depth returns to zero** and log the incident: what failed, when, how many events were affected, what the fix was, when replay completed.

Notice that replay is idempotent by design — this is why Rung 4 (idempotency keys) matters so much before you get here. If you replay an event that partially succeeded before it failed, you need the destination system to recognize the duplicate and not double-write. Without idempotency, replay is dangerous. With it, replay is safe.

---

## The workflow (copy this)

```
1. Event arrives at main queue.
2. Processor attempts delivery to destination.
   a. Success → ack and delete from queue.
   b. Terminal error (4xx, parse failure) → skip retries, route to DLQ immediately.
   c. Transient error (5xx, network timeout) → retry with backoff (Rung 5 logic).
3. After max retry attempts on a transient error → route to DLQ.
4. DLQ write includes: original payload, event type, participant ID, source system,
   receipt timestamp, all attempt timestamps, final error, destination endpoint,
   unique dead-letter ID.
5. DLQ depth alarm fires when depth >= threshold (configure per integration).
6. Alarm routes to operations channel (Slack / email / PagerDuty).
7. Human operator reviews DLQ item:
   a. Reads error metadata to identify root cause.
   b. Fixes the underlying problem (deploy patch, rotate credential, update schema).
   c. Manually replays one event to verify fix.
   d. Replays remaining events in controlled batches.
   e. Confirms DLQ depth returns to zero.
   f. Logs incident: cause, count affected, fix, replay timestamp.
8. Retain DLQ records for audit period (do not delete immediately after replay).
```

---

## Produce the artifact

Design a DLQ for one integration in Interpret's estate — for example, the webhook from the survey platform to the CRM hub that signals a GEG panel member's survey completion.

Your design document should cover:

**What gets dead-lettered:**
List the event types this DLQ handles. Specify which errors trigger immediate dead-lettering (terminal) vs. which trigger dead-lettering only after retries are exhausted (transient).

**Metadata captured per DLQ entry:**
Write out each field name, its type, and one sentence on why it is there. Include at minimum: original payload, event type, participant ID, source system, receipt timestamp, attempt log (array of timestamps + errors), final error, destination, dead-letter ID.

**Alert configuration:**
State the depth threshold that triggers an alarm. State where the alarm routes (who gets notified, via what channel). State the SLA — how quickly should a human respond to a DLQ alarm for participant-facing data?

**Replay procedure:**
Write the step-by-step procedure a human operator follows to safely drain this DLQ after a fix is deployed. Include the verification step (replay one, confirm arrival) before bulk replay. Include the rate/batch guidance.

**Retention policy:**
How long are DLQ records kept after successful replay? Who has access to review them? (Consider: PII in payload, COPPA obligations, audit requirements.)

This document should be readable by a non-technical operations leader. Avoid implementation jargon. Focus on: what is protected, who is responsible, what the recovery looks like.

---

## Pitfalls

**Treating the DLQ as a dump, not a room with a clerk.** A DLQ without monitoring is indistinguishable from deletion on a delay. The alarm on depth is not optional.

**Replaying without fixing the root cause.** If you re-enqueue dead-lettered events before the underlying bug is patched, they will fail again and return to the DLQ. Worse, if the fix is only partial, some will succeed and some will not, and now you have a partially-replayed dataset that is harder to reconcile than the original failure.

**Replaying without idempotency.** If the destination system does blind inserts, replaying a partially-successful event creates duplicate records. Always confirm idempotency is in place (Rung 4) before running replay.

**One DLQ for everything.** Mixing survey completion events, payment events, and consent events in the same DLQ makes triage slow and risky. Keep DLQs scoped to one integration or one event type so that the operator reviewing the queue has the right context and the right permissions.

**Deleting DLQ records too soon.** The DLQ is also your audit log for what failed and when. If a compliance question arises about a participant's data six months from now, you want those records. Define a retention policy that matches your audit obligations before you start auto-pruning.

**Confusing DLQ depth with queue lag.** A deep DLQ is not the same as a slow main queue. They signal different problems. Do not collapse them into a single "queue health" metric.

---

## Terms used

**Dead-letter queue (DLQ):** A secondary, persistent store where events are routed after they cannot be delivered by the normal retry mechanism. Nothing in a DLQ is automatically deleted.

**Poison message:** An event that causes the consumer to crash or error on every processing attempt, potentially blocking all subsequent events in an ordered queue. Dead-lettering removes the poison message and unblocks the queue.

**Terminal error:** A failure type that will not be resolved by retrying — typically a 4xx HTTP response or a payload parse error. Terminal errors should be dead-lettered immediately, without wasting retry budget.

**Transient error:** A failure type that may resolve on its own — typically a network timeout, 5xx, or rate limit. Transient errors are retried with backoff before being dead-lettered.

**DLQ depth:** The count of items currently sitting in the dead-letter queue. A rising depth is a first-class operational alarm signal.

**Replay:** The act of re-enqueuing dead-lettered events onto the main queue (or directly to the destination) after the underlying failure cause has been fixed. Replay requires idempotency at the destination to be safe.

**Retention policy:** A defined rule for how long DLQ records are kept after successful replay. Driven by audit, compliance, and PII obligations.

**Undeliverable-mail room:** The physical-world analogy for a DLQ — the place the postal service routes letters it cannot deliver, where a human clerk can sort and forward them rather than destroying them.

---

## Going deeper

**Connection to Rung 4 (Idempotency):** Replay is only safe if the destination system is idempotent. Before you design replay procedures, go back to L04 and confirm your idempotency keys are in place. The two rungs are a pair.

**Connection to Rung 5 (Retries):** The DLQ is the destination for events that exhaust the retry budget designed in L05. The retry configuration (max attempts, backoff ceiling) directly determines how quickly events arrive in the DLQ. Tune them together.

**Connection to Rung 8 (Reconciliation):** After a replay, you need to prove the replayed events actually arrived and that the destination system's counts match expectations. That is the reconciliation problem (L08). The DLQ's metadata — how many events were dead-lettered, which participant IDs were affected — seeds the reconciliation check.

**Connection to Rung 10 (Making Failure Loud):** The DLQ alarm is one of the primary signals in a healthy observability posture. In L10, DLQ depth joins the suite of signals (queue lag, error rates, absence-of-events alarms) that together make integration failures loud instead of silent.

**AWS SQS implementation note:** SQS allows you to configure a `maxReceiveCount` on a source queue and attach a DLQ ARN. When a message is received more than `maxReceiveCount` times without a successful deletion, SQS automatically moves it to the DLQ. The original message body and attributes are preserved. You then set a CloudWatch alarm on the `ApproximateNumberOfMessagesVisible` metric for the DLQ.

**The PanelOps angle:** In a system built on the principle that no participant-facing or destructive action executes without human approval, the DLQ fits naturally. Replaying dead-lettered events that affect participant records — payment confirmations, consent signals, completion syncs — should itself be a human-approved action, logged to the same audit trail as any other write. The DLQ surface is where the human-approval gate is most obviously warranted: here you have failed events touching real people's data, and a human is already in the loop reviewing what went wrong. Do not automate replay for participant-facing integrations without a confirm step.
