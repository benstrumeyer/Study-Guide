# Webhooks — Receiving Events Without Dropping or Trusting Them Blindly

> A webhook is the other system phoning you; verify the signature, ack in milliseconds, and queue the work — or you'll drop events and trust forgeries.

**Tier:** Novice · **Lesson handle:** A webhook-receiver checklist plus a sketched receive→verify→ack→enqueue path for one Interpret event type (e.g., survey-completed).

---

## Intuition

Think about the difference between a doorbell and checking the peephole every ten seconds. Polling is the peephole: your system wakes up on a schedule, knocks on the survey tool's door, and asks "anything new?" Most of the time the answer is no, you've wasted a round-trip, and you're still always slightly behind — the lag is whatever your poll interval is. A webhook is the doorbell: the survey tool rings *you* the moment something happens. You don't have to ask; you get told.

That sounds strictly better, and for latency and efficiency it usually is. But the doorbell metaphor hides a trap: when someone rings your bell, you have no idea at first whether it's a trusted delivery or a stranger trying to see if anyone's home. On the internet, "POST this JSON to your endpoint" is something *anyone* can do. An attacker who learns your webhook URL can fabricate a fake "panelist completed survey" event, inject bogus data into your GEG participant records, and trigger payouts or profile updates that should never have happened. The survey tool gave you a secret for exactly this reason. Using it is not optional.

There's a second trap that's less dramatic but more common: slowness. Survey tools, incentive platforms, and CRM webhooks all share one behavior — they send the event, wait a second or two for a 200 OK, and if they don't get one, they retry. Retry counts are finite. If your endpoint is doing database writes, calling downstream APIs, or computing anything expensive before it responds, you will eventually time out, the sender will give up, and you will lose the event with no error message on your side. The pattern that prevents this is four words long: receive, verify, ack, enqueue. The work happens after the 200.

---

## What's actually happening

**The delivery model.** When a panelist completes a survey in Interpret's survey tool, that tool makes an outbound HTTP POST to a URL you registered — your webhook receiver endpoint. The body is JSON: event type, panelist ID, survey ID, completion timestamp, maybe a score or metadata. That's it. The survey tool doesn't know or care what you do with it. It waits for a 200-range HTTP status. If it gets one, it marks the delivery successful and moves on. If it gets 4xx or 5xx, or if your endpoint takes more than a few seconds to respond, it retries — usually with exponential backoff, up to some finite limit. After that limit, the event is gone from the sender's queue, and your system never knew it happened.

**Signature verification with HMAC.** To prove the request really came from your survey tool and not from someone who found your endpoint URL, the sender computes an HMAC (Hash-based Message Authentication Code) over the raw request body using a shared secret that only you and the sender know. It puts that signature in a request header — commonly something like `X-Webhook-Signature` or `Svix-Signature`. Your receiver must recompute the HMAC over the raw body it received (using the same secret), and compare the result to the header value. If they match, the payload is authentic and untampered. If they don't match, return 401 and stop — do not process the body.

Two details that trip people up. First, compute the HMAC over the **raw bytes** of the request body before any JSON parsing. Some frameworks parse JSON eagerly and reserialize it; reserialization can change whitespace or key ordering, breaking the signature. Capture the raw body first. Second, use a constant-time comparison function (most crypto libraries provide one) rather than a plain string equality check. A naive `===` leaks timing information that an attacker can use to guess the secret byte by byte.

**The fast-ack requirement.** Your endpoint's only job during the HTTP request is: (1) verify the signature, (2) write the raw event payload to a durable store — a database table, a message queue, Redis — and (3) return 200. The heavy work — updating the panelist record in Supabase, triggering the incentive payout, logging to the CRM — happens in a background worker that reads from that durable store. This split means your HTTP response time is measured in milliseconds, not seconds, and you never time out even if a downstream system is slow.

**The blind spot: the webhook that stopped firing.** This is the scenario nobody talks about until it hurts. Everything looks fine. No errors. No alerts. But the survey tool had a configuration change three weeks ago, or the registered URL silently broke, or it hit a delivery failure threshold and disabled your endpoint — and your system has been receiving zero events ever since. Your panelist completion records are drifting. You don't know. This is why the receive→enqueue architecture alone is not enough: you need a heartbeat or a reconciliation job that notices *absence*. The throughline of this whole guide applies here: **the scariest outage is the one nobody detects.**

---

## The workflow (copy this)

The flowchart below traces the complete path of one incoming webhook event, from the sender's POST to either successful processing or the dead-letter queue where a human can inspect and replay it.

```mermaid
flowchart TD
    A["Sender POSTs event\n(survey tool, incentive platform, etc.)"] --> B["Capture raw body bytes\nbefore JSON parse"]
    B --> C{"Verify HMAC\nsignature"}
    C -- "Mismatch" --> D["Return 401\nLog rejection"]
    C -- "Match" --> E["Write raw event to\ndurable store\n(DB table or queue)"]
    E --> F["Return 200 OK\n(milliseconds)"]
    F --> G["Worker picks up event\nfrom durable store"]
    G --> H{"Process event\n(update panelist,\ntrigger payout, etc.)"}
    H -- "Success" --> I["Mark event processed\nDone"]
    H -- "Failure" --> J["Retry with\nexponential backoff\n+ jitter"]
    J -- "Retries remain" --> G
    J -- "Retries exhausted" --> K["Move to\nDead-Letter Queue"]
    K --> L["Alert on-call /\nops owner"]
    L --> M["Human reviews,\nreplays or discards"]
```

*The fast-ack branch (B→E→F) is kept entirely separate from the slow worker path (G→H) so the sender always gets a quick 200 regardless of downstream latency.*

Notice where the 200 fires: immediately after writing to durable storage, before any worker has touched the event. The sender's job is done. The worker's job — which can take seconds, retry, fail, and end up in a dead-letter queue — is completely decoupled from the sender's delivery confirmation.

Here is the workflow in concrete steps, usable as a receiver implementation checklist:

**Step 1 — Register the endpoint and store the secret.** In the survey tool's admin panel, add your receiver URL and copy the signing secret into your secrets manager (not hardcoded, not in source control). Your receiver reads the secret from the environment at startup.

**Step 2 — Capture raw body before parsing.** In your receiver handler, read the raw request body as bytes or a string before any framework middleware parses it as JSON. Store this as `rawBody`.

**Step 3 — Verify the signature.** Read the signature from the appropriate header. Recompute HMAC-SHA256 (or whatever algorithm the sender specifies) over `rawBody` using your secret. Compare using a timing-safe equality function. If they don't match, return 401 immediately and log the mismatch with the source IP and a truncated header value for investigation.

**Step 4 — Parse and minimally validate.** Now parse `rawBody` as JSON. Check that the expected top-level fields are present (`event_type`, `panelist_id`, `survey_id`, `timestamp`). If the schema is malformed, return 400 and log — this is a sender bug, not a transient error, so retrying won't help.

**Step 5 — Write to durable store.** Insert a row into your `webhook_events` table (or push to a queue). The row contains: a generated UUID for this delivery attempt, the raw JSON body, the event type, the received-at timestamp, and a `status` of `pending`. This write must succeed before you return 200.

**Step 6 — Return 200.** One line. No further work in this request.

**Step 7 — Worker processes pending events.** A background worker (a cron job, a queue consumer, a Supabase function) polls or listens for `status = pending` rows, processes each one, and marks it `processed`. On failure it marks it `failed` and increments a retry counter. After N retries it moves to `status = dead_lettered` and fires an alert.

**Step 8 — Monitor for absence.** Set a rule: if no `survey_completed` events arrive within 25 hours on a day when surveys are running, fire an alert. The threshold depends on your expected event volume, but the point is you must notice silence, not just failures.

---

## Produce the artifact

Produce two things:

**1. A webhook-receiver checklist** (a short ordered list you could hand to anyone setting up a new webhook endpoint at Interpret):

- [ ] Webhook signing secret stored in secrets manager, not in code
- [ ] Raw body captured before JSON parsing
- [ ] HMAC signature verified with timing-safe comparison; 401 on mismatch
- [ ] Schema validated; 400 on malformed payload
- [ ] Raw event written to `webhook_events` table (or durable queue) before responding
- [ ] 200 returned immediately after durable write
- [ ] Background worker processes events asynchronously with retry logic
- [ ] Dead-letter queue with alerting in place for exhausted retries
- [ ] Heartbeat / absence alert configured for expected event types

**2. A sketch of the receive→verify→ack→enqueue path** for one specific event: `survey.completed` fired by Interpret's survey tool when a GEG panelist finishes a survey. Write it as a short narrative or annotated pseudocode covering: what arrives in the POST body, which header carries the signature, what the durable write looks like (table name, columns), and what the worker does with it.

This doesn't need to be working code — it should be readable by a non-technical operations leader and detailed enough that a developer could implement from it.

---

## Pitfalls

**Parsing before verifying.** If you parse the JSON first and then try to reserialize it to verify the signature, you'll get a different byte string than what was sent. The signature will never match. Always capture raw bytes first, verify, then parse.

**Doing work before the 200.** Even one synchronous downstream call — a Supabase insert, an API call to the incentive platform — risks a timeout. The sender sees no 200, retries, and now you'll process the event twice. Keep the request handler to: verify, write raw event, return 200. Nothing else.

**Trusting the event_type from the body.** An attacker who can POST to your endpoint (even if they can't forge a valid signature) might send a payload with `"event_type": "payment.approved"` if they know your schema. Always gate on signature verification first. After that the event type is trustworthy because the whole body is authenticated.

**Not handling replay.** Senders retry on timeout, network hiccups, or deliberate replay (e.g., during incident recovery). Your `webhook_events` table should include the sender's own delivery ID if one is provided in the headers (e.g., `Svix-Id`, `Stripe-Id`). Deduplicate on that ID so replays don't double-process. This connects to Rung 4 (idempotency) — preview that you'll need it.

**The silent-stop problem without monitoring.** You've built a beautiful receiver. Everything works. Three weeks later the survey tool rotates its signing key and nobody updated your secret. Every event is rejected with 401. The survey tool hits its retry limit and disables your endpoint. Your team notices when a panelist calls to ask why they haven't been paid. Monitoring for absence is not optional.

**Logging too much PII.** You're receiving panelist records — real people's survey responses, identifiers, potentially sensitive behavioral data. Log enough to debug (event type, delivery ID, panelist ID hash or pseudonym, status, error message) but do not log the full raw body to a general-purpose log aggregator. Store the raw body only in your durable `webhook_events` table where access is controlled.

---

## Terms used

**Webhook** — An HTTP callback: the sender makes a POST request to your URL when an event occurs, rather than waiting for you to poll.

**Polling** — Your system periodically requests the sender's API to check for new data. Simple to implement; always slightly behind; wastes requests when nothing has changed.

**HMAC (Hash-based Message Authentication Code)** — A cryptographic signature computed over a message using a shared secret. The receiver recomputes it and compares; a match proves the message came from someone who knows the secret and was not tampered with in transit.

**Signing secret** — A shared string (typically randomly generated) that both the webhook sender and receiver know. Used as the key in HMAC computation. Must be stored securely and rotated periodically.

**Timing-safe comparison** — A string equality check that takes the same amount of time regardless of where the strings differ, preventing attackers from guessing the expected value one byte at a time by measuring response latency.

**Fast ack** — The pattern of returning an HTTP 200 immediately after writing to durable storage, before doing any expensive downstream processing.

**Durable store** — Storage that survives process restarts: a database table, a managed message queue (SQS, Cloud Tasks, pgmq), etc. Not in-memory.

**Enqueue** — To write a task or message to a durable queue or queue-like store so a worker can pick it up asynchronously.

**Dead-letter queue (DLQ)** — A holding area for events that have exhausted their retry budget. Nothing is discarded; a human can inspect and replay.

**Absence alert** — A monitor that fires when an expected stream of events goes silent for longer than a defined window. The complement of error-rate alerting.

**Heartbeat** — A periodic synthetic event (sent by the source or generated by your own system) used to confirm a pipeline is still alive even when no real events are occurring.

---

## Going deeper

The pattern introduced here — receive raw, verify, ack, enqueue, worker, DLQ — is the same skeleton used by every production webhook consumer at scale, from Stripe to Twilio to the glue code your survey tool's Lovable-generated integration is probably not doing correctly yet. Hardening that glue code is exactly the kind of work this role owns.

**Rung 4 (Idempotency)** will address what happens when the worker processes the same event twice — which it will, eventually, because senders retry and queues have at-least-once delivery semantics. The idempotency key pattern and deduplication table are the natural next layer on top of what you built here.

**Rung 6 (Dead-Letter Queues)** goes deeper on the DLQ: what goes in it, how you inspect and replay safely, and how you avoid re-poisoning your system with a bad event on replay.

**Rung 10 (Designing a Reliable Integration End-to-End)** will connect absence alerting to the broader observability model — including the PanelOps human-approval gate, which matters when a replayed event would trigger a participant-facing action like a payout or a disqualification.

One practical reading: look at how Svix (a managed webhook-delivery service) publishes its signature verification spec. It is a clear reference implementation of the HMAC pattern with header naming, timestamp anti-replay headers, and tolerances. Even if Interpret's survey tool doesn't use Svix, the pattern is identical — only the header names differ. Understanding one means you can verify any of them by reading the sender's docs for thirty seconds.
