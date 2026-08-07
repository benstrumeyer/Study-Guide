# Dead-Letter and Manual Replay
> When retries run out, the delivery doesn't get to just vanish — it goes somewhere you can see, inspect, and fire again.

**Tier:** 9/10 - Dead-Letter & Replay | **Lesson handle:** `dead-letter-and-replay`

## Intuition

You've built retry budgets and backoff (Lesson 8). Eventually, for some subscriber endpoints, the budget runs out anyway. Maybe their server was down for three days. Maybe they shipped a bug that 500s on your payload shape. Maybe their SSL cert expired over a long weekend. Whatever the cause, you now have deliveries that exhausted every retry attempt and will never succeed on their own.

The naive systems do one of two things, both bad. Either they retry forever, burning queue capacity and creating unbounded backlogs that starve healthy subscribers, or they silently drop the delivery and move on. Silent dropping is the worse sin — from the subscriber's point of view, an event just never happened. Their downstream state quietly diverges from yours, and nobody notices until a customer complains that an order never triggered a fulfillment, weeks later, and now you're doing forensic archaeology in application logs trying to reconstruct what happened.

The fix is a third path: a dead-letter store. When a delivery exhausts its retry budget, you don't retry it and you don't discard it — you park it. Parked deliveries are visible, queryable, and replayable. A human (or an automated remediation) can look at what failed, understand why, fix the root cause, and manually fire the delivery again. This is the same pattern used in message queuing generally (dead-letter queues in SQS, RabbitMQ, Kafka) applied to the specific shape of outbound webhook delivery.

The second half of this lesson is what makes the dead-letter store actually useful: observability. A dead-letter store nobody looks at is just a slower way of dropping events. You need per-delivery visibility — status, attempt history, response bodies, timing — surfaced somewhere a human can act on it quickly, plus a replay mechanism that's safe to use under pressure.

## What's actually happening

Walk through the lifecycle of one delivery from the provider's side. You emit an event. You attempt delivery. It fails — connection refused, timeout, or a non-2xx status. Per Lesson 8's budget, you schedule a retry with exponential backoff and jitter. It fails again. And again. Eventually you hit the budget ceiling: max attempts reached, or max elapsed time reached, whichever your policy defines.

At that moment, the delivery transitions out of the retry queue and into a terminal-but-recoverable state. This is the dead-letter store. It is not the same as "succeeded" (2xx received) and it is not the same as "abandoned forever" — it's a holding state that says: this needs a human, or needs the subscriber to fix something on their end, or needs a manual retry once the subscriber's outage clears.

What goes into a dead-letter record matters. At minimum you need enough to answer "why did this fail" without re-deriving it from scratch:

- The event: ID, type, payload (or a pointer to it), created-at timestamp.
- The target: which subscriber, which endpoint URL, which subscription.
- The attempt history: how many tries, timestamps of each, response status code and (truncated) response body for each, and the specific error for network-level failures (DNS failure, connection refused, TLS handshake failure, timeout).
- The final disposition: why retries stopped — budget exhausted vs. endpoint disabled vs. some other terminal signal.

That attempt history is the part teams skip and then regret. When a subscriber emails asking "why didn't we get event X," the difference between "here are the five 503s your server returned between 2:14 and 2:47am with these response bodies" and "we don't know, it's in dead-letter" is the difference between a five-minute support interaction and an escalation.

Manual replay is the second piece. A replay tool needs to do more than "hit the URL again." It needs to:

1. Let you select deliveries by filter — by subscriber, by event type, by time range, by failure reason — because when an endpoint is down for three hours, you might have hundreds of dead-lettered deliveries and want to replay them as a batch once the endpoint recovers.
2. Re-run delivery exactly as it would have happened live: same signing process, same headers, a fresh timestamp (or the original, depending on your replay-protection design — more below), same idempotency-relevant event ID.
3. Record the replay attempt as its own attempt in the history, so the audit trail shows "originally failed 5 times, manually replayed on 2026-07-14, succeeded."
4. Not silently duplicate-fire something that actually succeeded after the dead-letter record was created but before someone clicked replay (a race you should either lock against or make safely idempotent on the subscriber's side, which is why Lesson 5's idempotency guidance matters just as much to a provider as to a consumer).

Notice the replay-protection interaction. If you taught your subscribers (Lesson 4) to reject events with old timestamps, a naive replay that resends the original payload with its original timestamp will get bounced by every well-behaved subscriber. Your replay tool has to either re-sign with a current timestamp (treating it as a fresh delivery attempt of the same logical event) or your signature scheme has to accommodate a legitimate provider-initiated replay. Most providers solve this by re-signing at replay time — the event ID and payload stay identical (so the subscriber's dedupe logic in Lesson 5 correctly treats it as the same logical event), but the signature and timestamp are regenerated for the new delivery attempt. This is worth calling out explicitly in your subscriber-facing docs: "a replayed delivery has a new signature and timestamp but the same event ID."

Observability is what turns a dead-letter store from a compliance checkbox into an operational tool. At minimum, expose:

- A per-subscriber delivery success rate, so you can proactively flag endpoints trending toward disablement before they get there.
- A per-delivery detail view: full attempt history, response codes/bodies, replay button.
- Alerting when dead-letter volume spikes for a given subscriber — that's your signal something changed on their end (or yours).
- A distinction between "endpoint is currently failing but under budget" (still retrying) and "endpoint exhausted budget and is dead-lettered" (needs attention) and "endpoint auto-disabled" (from Lesson 8) — these are three different severities and your dashboard should not blur them together.

> **Common misconception:** "Dead-letter" means "we gave up and it's gone." It actually means the opposite — it's the one guaranteed durable place the event lives specifically so it is *not* gone. The failure mode teams fall into isn't building the dead-letter store; it's building it and then never wiring up alerting or a replay UI, so it quietly fills up and nobody looks at it until an angry customer forces a manual database query.

Here's the delivery lifecycle end to end, including where dead-letter and replay sit:

```mermaid
stateDiagram-v2
    [*] --> Pending: event created
    Pending --> Attempting: delivery attempt
    Attempting --> Delivered: 2xx response
    Attempting --> Retrying: non-2xx / timeout / error
    Retrying --> Attempting: backoff elapsed
    Retrying --> DeadLettered: budget exhausted
    DeadLettered --> Attempting: manual replay
    Delivered --> [*]
    DeadLettered --> Archived: no replay, aged out
    Archived --> [*]
```
**Delivered and dead-lettered are not the only two outcomes — dead-lettered is a recoverable state that manual replay can route back into the live attempt path.**

And here's the sequence when an operator investigates and replays a stuck delivery:

```mermaid
sequenceDiagram
    participant Op as Operator
    participant UI as Replay Tool
    participant DLS as Dead-Letter Store
    participant Prov as Provider Delivery Service
    participant Sub as Subscriber Endpoint

    Op->>UI: Filter deliveries (subscriber=X, status=dead-lettered)
    UI->>DLS: Query records
    DLS-->>UI: List with attempt history
    Op->>UI: Inspect one delivery's attempt log
    UI-->>Op: Show 5 attempts, all 503, endpoint was down
    Op->>UI: Click "Replay"
    UI->>Prov: Trigger replay(event_id, subscriber_id)
    Prov->>Prov: Re-sign payload, new timestamp
    Prov->>Sub: POST event (same event ID, new signature)
    Sub-->>Prov: 200 OK
    Prov->>DLS: Record replay attempt as success, close record
```
**Replay isn't "resend the old request" — it's a new signed delivery attempt that reuses the same event ID so the subscriber's dedupe logic recognizes it as the same logical event.**

## The workflow (copy this)

1. **Define your dead-letter trigger.** Exactly when does a delivery move from "retrying" to "dead-lettered"? Tie it to the retry budget from Lesson 8 — max attempts exceeded, or max elapsed time exceeded, whichever fires first. Write this down as an explicit rule, not an implicit side effect of your retry loop terminating.
2. **Design the dead-letter record schema.** Event ID, event type, payload reference, subscriber/endpoint ID, full attempt history (timestamp, status code, truncated response body, error class per attempt), final disposition reason, created-at, and a mutable status field (dead-lettered / replayed-pending / resolved).
3. **Persist on exhaustion, don't just log it.** When the retry loop gives up, write the dead-letter record to durable storage in the same transaction (or same logical operation) that marks the delivery as no-longer-retrying. A gap here is where events silently vanish — the retry loop stops but nothing captures the record.
4. **Build the query/list view first.** Before the replay button, build the ability to filter dead-lettered deliveries by subscriber, event type, and time range, and to see the attempt history for any one of them. This is the debugging tool your own team uses constantly; get it right.
5. **Build replay as its own signed delivery attempt.** Don't literally resend cached HTTP bytes. Re-run the signing step with a current timestamp, keep the event ID and payload identical, and issue it through the same code path a live delivery would use so it gets the same retry/backoff protections if it fails again.
6. **Record every replay as an attempt in the same history.** A replayed delivery isn't a new object — it's a continuation of the original delivery's story. Your dashboard should show "8 attempts total (5 automatic, 3 manual replays), succeeded on replay #2."
7. **Support batch replay by filter.** When an endpoint recovers after an outage, an operator should be able to replay "everything dead-lettered for subscriber X in the last 6 hours" in one action, not click through records one at a time.
8. **Wire up alerting on dead-letter volume, not just individual failures.** A single dead-lettered delivery might be a fluke. A subscriber accumulating 50 dead-lettered deliveries in an hour is an incident — alert on the rate, per subscriber.
9. **Set a retention/archival policy.** Dead-lettered records shouldn't live forever unactioned. Decide how long they stay actively replayable before they're archived (moved to cold storage, summarized, or — after a defined window and explicit sign-off — discarded), and make sure "archived" is distinguishable from "silently deleted."

## Produce the artifact

Design the dead-letter record schema and the replay flow for a webhook provider. Concretely, produce:

1. **A dead-letter record schema** (as a table or struct definition) covering: event_id, event_type, subscriber_id, endpoint_url, payload_ref, attempts (array of {timestamp, status_code, response_body_excerpt, error_class}), disposition_reason, status, created_at, last_attempt_at.
2. **A one-paragraph replay algorithm** describing exactly what happens when an operator clicks "Replay" on one record — what gets re-signed, what stays identical, how the attempt history gets updated, and how a concurrent "it actually succeeded already" race is handled.
3. **Three alert rules** you'd wire to this system, each with a trigger condition and who/what it notifies (e.g., "dead-letter rate for a single subscriber exceeds N per hour in a rolling window -> page on-call / notify subscriber's account owner").

Sketch this as a short design note; no code framework required, but be concrete about field names and the exact sequence of the replay algorithm — vague answers here are the ones that fall apart in a real incident.

## Pitfalls

- **Dead-lettering without an alert.** A dead-letter store that nobody is notified about is a silent-drop system with extra steps. Wire the alert before you ship the feature, not after the first incident.
- **Replaying the raw original request bytes.** If your subscribers enforce replay protection (Lesson 4) with a timestamp freshness check, resending the original signed request will get rejected by every endpoint that's actually secure. Re-sign at replay time.
- **Losing the response body on failed attempts.** A dead-letter record that only says "failed, status 500" gives you nothing to debug with. Store a truncated response body (cap it — don't store arbitrary subscriber-controlled megabytes) alongside every attempt.
- **Treating dead-letter as a queue instead of a store.** A queue implies FIFO processing and eventual drain. A dead-letter store should be queryable and filterable — operators need to jump straight to "subscriber X's failures," not page through everything chronologically.
- **No batch replay.** If your only replay affordance is one-record-at-a-time, a three-hour outage at a busy subscriber turns into an hour of an operator clicking the same button hundreds of times. Build filter-then-replay-all from day one.
- **Unbounded dead-letter growth with no retention policy.** Storage that grows forever with no archival plan becomes its own operational problem, and eventually someone deletes records in a panic without a policy behind it, destroying an audit trail you needed.
- **Replay racing with a late-arriving success.** If attempt 5 succeeds right as an operator clicks replay on the same dead-lettered record, you can double-deliver. Either lock the record during replay or lean on your idempotency guidance (Lesson 5) and make sure the subscriber side would safely absorb the duplicate.
- **Conflating "dead-lettered" with "endpoint disabled."** These are different signals from Lesson 8's world (a chronically dead endpoint gets disabled) and this lesson's world (an individual delivery exhausted its budget). A healthy, active endpoint can still have individual dead-lettered deliveries from a transient blip; don't let your dashboard imply the endpoint itself is broken when only one delivery failed.

## Terms used

- **Dead-letter store** — durable storage for deliveries that exhausted their retry budget without succeeding; distinct from a delivery queue.
- **Retry budget** — the bounded number of attempts or elapsed time a delivery gets before it's considered exhausted (Lesson 8).
- **Manual replay** — an operator- or automation-triggered re-delivery of a dead-lettered event, re-signed as a fresh attempt.
- **Attempt history** — the per-delivery log of every try: timestamp, outcome, response detail, used for debugging and audit.
- **Disposition reason** — the recorded explanation for why a delivery stopped retrying (budget exhausted, endpoint disabled, manually cancelled).
- **Batch replay** — replaying a filtered set of dead-lettered deliveries in one operation, typically after a subscriber's outage clears.
- **Delivery observability** — the aggregate visibility layer (dashboards, per-subscriber success rates, alerting) built on top of individual delivery and dead-letter records.
- **Idempotency key / event ID** — the stable identifier that stays constant across original and replayed delivery attempts, letting the subscriber's dedupe logic recognize them as the same logical event (Lesson 5).

## Going deeper

- Compare this pattern to dead-letter queues in general message-queuing systems (SQS DLQs, RabbitMQ dead-letter exchanges, Kafka's error-topic pattern). The concept predates webhooks specifically; webhooks just apply it at the HTTP-delivery layer with the added wrinkle of needing to re-sign on replay.
- Look at how a couple of real webhook providers expose this to their own customers — many platforms that emit webhooks (payment processors, communication platforms) give subscribers a dashboard of their own recent deliveries, including failed ones, with a subscriber-triggerable replay button. That's the same pattern, exposed one layer further out, letting subscribers self-serve instead of filing a support ticket.
- Think about the archival tier: once a dead-lettered delivery is truly done (replayed successfully, or explicitly abandoned after review), where does the record go? Some teams keep a permanent low-cost audit trail (event happened, all attempts, final outcome) separate from the "actionable" dead-letter store, so compliance/audit needs don't bloat the operational table you query during incidents.
- Consider how disposition reasons feed back into Lesson 8's endpoint-health tracking — a spike in dead-lettered deliveries for one subscriber is exactly the signal that should accelerate (or explain) that endpoint's path toward auto-disablement.

## Check yourself

1. Why is "dead-lettered" not the same thing as "failed forever" or "dropped"?
2. Why can't a replay tool simply resend the exact original signed HTTP request?
3. What's the difference between a dead-lettered delivery and a disabled endpoint, and why does conflating them on a dashboard cause confusion?
4. Name two fields that belong in every attempt record, and explain what each lets you debug that a bare status code alone wouldn't.
5. Why does batch replay matter more than single-record replay for operational usability?

<details><summary>Answers</summary>

1. Dead-lettered means retries are exhausted but the event is durably stored and recoverable via manual replay — it's a terminal-but-recoverable state, not a discard. "Dropped" implies the event is gone with no path back; "failed forever" implies no recovery is possible, when in fact replay is the whole point of the store.
2. If subscribers enforce timestamp-based replay protection (Lesson 4), a stale timestamp on a resent original request gets rejected as a possible replay attack. The replay tool has to re-sign with a current timestamp while keeping the event ID and payload identical, so it looks like a fresh legitimate delivery attempt of the same logical event.
3. A dead-lettered delivery is one specific event that exhausted its budget — the endpoint itself may otherwise be healthy. A disabled endpoint (Lesson 8) is a broader judgment that the endpoint is chronically failing and shouldn't keep receiving live traffic. Blurring them on a dashboard makes an isolated blip look like a systemic outage, or hides a genuinely broken endpoint behind a list of "just a few failed deliveries."
4. Response status code plus a truncated response body (or error class for network failures) — the status alone tells you it failed, but the body/error class tells you why (validation error, server error, timeout, DNS failure), which is what you actually need to diagnose without asking the subscriber.
5. Because failures cluster — one subscriber outage typically produces many dead-lettered deliveries at once. One-at-a-time replay turns a single root-cause fix (subscriber's server came back up) into dozens or hundreds of manual clicks; filter-and-replay-all turns it into one action.

</details>

## TL;DR

- When a delivery exhausts its retry budget, route it to a durable dead-letter store — never silently drop it, never retry forever.
- Store the full attempt history per delivery: timestamp, status code, truncated response body, error class, plus a disposition reason.
- Manual replay is a *new* signed delivery attempt with a current timestamp, not a resend of old bytes — but it reuses the same event ID so subscriber dedupe (Lesson 5) treats it as the same logical event.
- Support batch replay by filter (subscriber, event type, time range) — real incidents produce clusters of dead-lettered deliveries, not one at a time.
- Guard against double-delivery races between a late automatic success and a manual replay.
- Build the query/filter view before the replay button — it's the tool your team debugs with daily.
- Alert on dead-letter volume per subscriber, not just individual failures — a spike is the real incident signal.
- Distinguish "dead-lettered delivery" (one event, budget exhausted) from "disabled endpoint" (Lesson 8's broader health judgment) on your dashboards.
- Set a retention/archival policy so the store doesn't grow unbounded and unactioned records don't vanish without a trace.
- A dead-letter store nobody is alerted about is functionally the same as silently dropping events — visibility is the feature, not a nice-to-have.
