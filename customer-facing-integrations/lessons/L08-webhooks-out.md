# Webhooks Out
> The outbound half of your platform: instead of integrators asking you "anything new?" every few seconds, you tell them the moment something happens.

**Tier:** 8/10 - Webhooks Out | **Lesson handle:** `webhooks-out`

## Intuition

Every API you've built so far in this guide answers questions integrators ask. They send a request, you send a response. That's the inbound half of the platform — GET this resource, POST that action, all initiated by them.

But a huge class of integrations don't want to ask questions. They want to know things *as they happen*. A payment succeeded. A shipment left the warehouse. A subscription was cancelled. An integrator building on your platform could poll `GET /orders?updated_since=...` every 10 seconds forever, but that's expensive for them, expensive for you, and always a little bit late. What they actually want is for you to call them.

That's a webhook: an HTTP request your server makes to a URL the integrator gave you, carrying a payload that describes something that just happened in your system. It inverts the direction of the API. You go from being a server that only responds to being a client that also initiates. That inversion is why webhooks are hard — you're now making outbound HTTP calls to arbitrary third-party servers you don't control, over a network that fails in every way networks fail, and you have to do it reliably enough that integrators trust it more than polling.

If you've read the companion webhooks guide in this workspace, you already know the receiving side of this contract — how to verify a signature, respond fast, and handle duplicates. This lesson is the mirror image: you are now the sender. Everything that guide told integrators to expect from *other* platforms, you now have to actually build.

## What's actually happening

A webhook system has four moving parts, and almost every bug in production traces back to conflating two of them.

**1. Events.** Something happened inside your system that's worth telling the outside world about — `payment.succeeded`, `subscription.cancelled`, `invoice.updated`. An event is a fact, timestamped and immutable. You typically write it to a durable event log or outbox table in the same transaction as the state change that caused it, so the event can never be "lost" between the state change committing and the notification being queued.

**2. Subscriptions.** An integrator's app registers a webhook endpoint URL and tells you which event types it cares about. This is per-app (or per-account, depending on your model) configuration: "send `order.shipped` events for account X to `https://integrator.example.com/hooks/mysaas`."

**3. Delivery attempts.** For each event that matches a live subscription, you make an HTTP POST to the subscriber's URL with a signed payload. This is the part that fails constantly — DNS hiccups, TLS handshakes, 500s, timeouts, integrators redeploying their server at exactly the wrong moment. Delivery attempts are logged separately from events, because one event can generate many attempts (retries) across many subscribers.

**4. Delivery guarantee.** You promise **at-least-once** delivery, not exactly-once. That single word — "at-least-once" — is the load-bearing design decision of this whole lesson, and it's worth sitting with why.

> **Common misconception:** "At-least-once" sounds like a bug you should fix. New API designers often try to build "exactly-once" delivery. You can't, not over a network with retries. If you send a request and get no response (timeout, connection reset), you cannot distinguish "the receiver never got it" from "the receiver got it, processed it, and the *response* was lost." The only safe move is to retry. Retrying means the receiver might get the same event twice. So the honest, buildable guarantee is at-least-once delivery plus an idempotency key, and you push deduplication to the one party who can actually do it cheaply — the receiver, who can check "have I seen this event ID before?" This is why every well-designed webhook payload includes a stable, unique event ID: it's not decoration, it's the mechanism that makes the whole guarantee work.

Here's the event's journey from state change to delivered webhook:

```mermaid
sequenceDiagram
    participant App as Your app logic
    participant DB as Database (same txn)
    participant Worker as Delivery worker
    participant Sub as Integrator's endpoint

    App->>DB: Update order status + insert event row (one transaction)
    DB-->>App: Commit
    Note over DB,Worker: Event now durable, decoupled from request
    Worker->>DB: Poll/dequeue pending events
    Worker->>Worker: Look up live subscriptions for this event type
    Worker->>Sub: POST payload + signature header
    alt 2xx within timeout
        Sub-->>Worker: 200 OK
        Worker->>DB: Mark delivered
    else timeout, 5xx, or connection error
        Sub-->>Worker: (no response / error)
        Worker->>DB: Mark failed, schedule retry with backoff
        Worker->>Sub: Retry later (same event ID)
    end
```
**Takeaway: the event is durable the moment the state change commits — delivery is a decoupled, retryable process that happens afterward, not part of the original request.**

Notice what's *not* in that diagram: the original API request or user action that caused the order status change never waits for delivery. This is the second thing new builders get wrong — trying to deliver the webhook synchronously, inline with the triggering request. If you do that, your checkout endpoint's latency (and reliability) becomes hostage to some integrator's slow or broken server. Always write the event, commit, return to your caller, and let a background worker handle delivery. The event log is the seam that decouples "something happened" from "someone was told."

### Signing: proving the request came from you

Because you're now the one making outbound calls to a URL a third party controls, the receiver needs a way to know the request genuinely came from you and wasn't forged by anyone who guessed their webhook URL. You sign every payload with a secret unique to that subscription (usually generated when the webhook endpoint is registered) and send the signature as a header, typically something like:

```
POST /hooks/mysaas HTTP/1.1
Content-Type: application/json
X-YourPlatform-Signature: t=1737830000,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd
X-YourPlatform-Event-Id: evt_01HZY8K3QW9F7X2N4M6P8R1T5V
X-YourPlatform-Event-Type: order.shipped

{"id":"evt_01HZY8K3QW9F7X2N4M6P8R1T5V","type":"order.shipped","data":{...}}
```

The signature is an HMAC over the timestamp and raw request body, computed with the subscription's signing secret. Including the timestamp lets the receiver reject old requests (defends against replay of a captured payload), and using the raw body (not a re-serialized version) avoids the classic bug where whitespace or key-ordering differences make a legitimate signature fail to verify. This is the sending-side mechanics behind everything the webhooks-receiving guide tells integrators to check.

### Retry policy: honest backoff, not infinite hope

A subscriber's endpoint will be down sometimes — deploys, outages, bugs on their end. Your retry policy needs to balance "give them a real chance to recover" against "don't hammer a dead endpoint forever" and "don't let one slow integrator's failures pile up and starve your delivery workers for everyone else."

The standard shape is exponential backoff with a cap and a maximum attempt count (or a maximum total retry window, e.g. 24-72 hours), after which the event is marked as permanently failed and — critically — surfaced to the integrator somewhere they'll actually see it (a dashboard, a digest email), not silently dropped.

```mermaid
stateDiagram-v2
    [*] --> Pending: Event created, subscription matched
    Pending --> Delivering: Worker picks up
    Delivering --> Delivered: 2xx response
    Delivering --> Retrying: timeout / 5xx / connection error
    Delivering --> Failed_Permanent: 4xx (not retryable, e.g. 410 Gone)
    Retrying --> Delivering: backoff elapsed, attempt again
    Retrying --> Failed_Exhausted: max attempts or max window reached
    Delivered --> [*]
    Failed_Exhausted --> [*]
    Failed_Permanent --> [*]
```
**Takeaway: retries are bounded and end in one of three terminal states — every event's fate is knowable, not an infinite background loop.**

Two response-code decisions matter here and are easy to get backwards:

- A **4xx** from the subscriber (other than 429) usually means "this request is malformed for me and will never succeed" — e.g., they returned 410 Gone because they deleted the endpoint. Retrying that forever wastes effort on both sides. Some platforms still retry 4xx a few times in case it was transient (a bad deploy that self-heals), but they don't retry it with the same aggression as a 5xx.
- A **5xx or timeout** is "I'm having a bad moment, try again" — that's exactly what retry-with-backoff exists for.
- A **429** from the subscriber means *they're* asking you to slow down — respect it, back off harder than your default schedule.

### Fan-out: one event, many subscribers

A single event (say, `invoice.paid`) might need to go to every app that's subscribed to that event type for that account — your own internal analytics pipeline, a third-party accounting integration, an internal Slack notifier. This is a fan-out problem, and it's why delivery attempts are tracked per-(event, subscription) pair, not per-event. One slow or failing subscriber must never block or delay delivery to the others. This is also where per-integrator isolation matters (echoing the isolation principle from the Limits & Quotas rung): one integrator's broken endpoint retrying for three days should not consume delivery-worker capacity that the other 500 integrators are relying on. Separate queues or rate-limited worker pools per subscriber are the usual fix.

## The workflow (copy this)

A practical sequence for standing up outbound webhooks on an existing public API:

1. **Model events as first-class rows**, written in the same transaction as the state change they describe. Include a globally unique, stable event ID (e.g., a ULID/UUID) at creation time — this ID is what makes at-least-once safe for consumers.
2. **Version your event payload shape** the same way you version your API surface (see the Versioning & the Long Game rung) — a `type` field like `order.shipped` and an explicit schema per type, so you can add new event types without breaking existing subscribers.
3. **Build a subscription model**: endpoint URL, list of event types, a per-subscription signing secret, and a status (active/paused/disabled). Let integrators manage this via API or dashboard, and let them verify the endpoint (e.g., a challenge/response or a test-ping button) before you start sending real traffic to it.
4. **Decouple delivery from the triggering request.** Enqueue a delivery job per (event, matching subscription) pair; never call the subscriber's URL inline with the user-facing request that created the event.
5. **Sign every payload** with HMAC-SHA256 (or your platform's chosen algorithm) using the subscription's secret, over a timestamp + raw body, sent as headers alongside the request.
6. **Set a tight outbound timeout** (a few seconds) on the delivery HTTP call itself — you are not going to let a hung subscriber tie up your worker pool.
7. **Implement bounded exponential backoff** with a max attempt count or max retry window, differentiating retryable failures (timeouts, 5xx, connection errors) from non-retryable ones (4xx other than 429).
8. **Log every delivery attempt** (timestamp, response code, latency, error) and expose it to the integrator — a webhook delivery log in your dashboard is one of the highest-leverage developer-experience investments you can make, because "did my webhook fire?" is the #1 support question you'll get.
9. **Provide a manual redelivery mechanism** — integrators will have bugs, deploy broken endpoints, or want to backfill after downtime. Letting them redeliver a specific event (or a range) from your dashboard turns a support ticket into a self-serve click.
10. **Alert yourself, not just them, on sustained failure** — if a subscription has failed its last N consecutive attempts, consider auto-pausing it (with notification) so you're not burning worker capacity on a dead endpoint indefinitely.

## Produce the artifact

Write a one-page **Webhook Delivery Policy** for your platform — this is the doc integrators will actually read, and the doc your own team will argue about internally when someone asks "why didn't my webhook fire." Cover:

- **Event catalog**: list your event types (e.g., `order.created`, `order.shipped`, `order.cancelled`) with a one-line description and their payload's stable fields.
- **Delivery guarantee**: state plainly "at-least-once, not exactly-once — deduplicate using the `id` field on each event."
- **Signing**: which header carries the signature, which algorithm, what's included in the signed content (timestamp + body), and a short verification code snippet.
- **Retry schedule**: the actual backoff intervals and the cutoff (attempt count or time window) after which you give up and how the integrator finds out.
- **Ordering**: state whether you guarantee ordering (most platforms explicitly do *not* guarantee events arrive in the order they occurred, because retries can reorder delivery) — tell integrators to use timestamps/sequence fields in the payload if order matters to them, not arrival order.
- **Timeout**: how long you wait for their endpoint to respond before counting it as a failed attempt.
- **Redelivery**: how an integrator can manually trigger a redelivery of a specific event.

Keep it to one page. This document is the contract that lets an integrator build against your webhooks without ever having to email you "does this retry?"

## Pitfalls

- **Delivering inline with the triggering request.** The instant you call `POST subscriber_url` synchronously inside your checkout/order-update handler, that integrator's downtime becomes your downtime. Always queue it.
- **Treating "exactly-once" as achievable.** It isn't, over a network with retries. Design for at-least-once + idempotency keys from day one; retrofitting dedup semantics onto integrators after they've built assuming exactly-once is a painful migration for everyone.
- **No bound on retries.** Retrying forever against a permanently dead endpoint quietly consumes capacity and never resolves. Always have a terminal failure state and surface it.
- **Signing the parsed/re-serialized body instead of the raw bytes.** JSON re-serialization can reorder keys or change whitespace, silently breaking signature verification on the receiver's end for reasons that have nothing to do with security.
- **No delivery log visible to the integrator.** "Did you send it?" becomes an unresolvable support ticket without one. This is consistently one of the highest-value, lowest-effort dashboard features you can ship.
- **Treating arrival order as event order.** If event A happened before event B but B's delivery succeeds on the first try while A is stuck retrying, the integrator receives B first. Don't promise ordering you can't guarantee; give them a timestamp or sequence number and let them sort.
- **One slow subscriber starving the delivery queue for everyone else.** Without per-subscriber isolation (separate queues, capped concurrency, circuit breakers), a single integrator's broken endpoint can degrade delivery latency platform-wide.
- **Forgetting a way to pause or disable a subscription.** Integrators go on vacation, migrate infrastructure, or shut down old endpoints. Without a pause/disable path, their dead endpoint keeps generating retry noise (and alert fatigue) on both sides.
- **Skipping endpoint verification at registration time.** Letting anyone register a URL as a webhook target without proving they control it opens you up to using your platform as a vector to hammer or probe third-party servers (SSRF-adjacent risk) — verify ownership before sending real traffic.

## Terms used

- **Webhook** — an HTTP callback: your platform makes an outbound POST to a URL an integrator registered, carrying data about an event.
- **Event** — an immutable record of something that happened in your system, with a stable unique ID, a type, and a payload.
- **Subscription** — an integrator's registration of an endpoint URL plus the event types they want delivered to it.
- **At-least-once delivery** — the guarantee that an event will be delivered one or more times, never zero, but possibly more than once; requires the receiver to deduplicate.
- **Idempotency key** — here, the event's unique ID, used by the receiver to recognize and discard a duplicate delivery.
- **HMAC signature** — a keyed hash over the request (timestamp + body) that proves the payload came from you and wasn't tampered with in transit.
- **Exponential backoff** — a retry schedule where the wait between attempts grows (e.g., 1m, 5m, 30m, 2h...) instead of retrying at a fixed interval.
- **Fan-out** — delivering a single event to multiple independent subscribers.
- **Dead-letter / failed-exhausted state** — the terminal state an event enters after exhausting its retry budget without a successful delivery.
- **Endpoint verification** — proving an integrator actually controls a URL before you start sending real event traffic to it.

## Going deeper

- Read the companion webhooks guide in this workspace for the *receiving* side of this exact contract — signature verification, fast-ack + async processing, and dedup on the consumer's end. Sending and receiving are two lessons about the same wire format; read both to see the full round trip.
- Revisit the Limits & Quotas rung — the per-integrator isolation principle there (one bad actor can't starve the rest) applies just as directly to your delivery worker pool as it does to your inbound API.
- Revisit Versioning & the Long Game — event payload shapes need the same additive-change discipline as your REST resources, because integrators parse them just as rigidly.

## Check yourself

<details><summary>Answers</summary>

1. **Why is "exactly-once" delivery not achievable over a network with retries, and what do you build instead?**
   You can't distinguish "the receiver never got the request" from "the receiver got it and processed it, but the response was lost" — both look identical (a timeout) to the sender. Retrying is the only safe response to that ambiguity, which means duplicates are possible. You build at-least-once delivery with a stable event ID, and let the receiver deduplicate using that ID.

2. **Why must webhook delivery be decoupled from the request that triggered the underlying event?**
   Because delivering inline makes your API's latency and reliability hostage to a third-party server you don't control. Write the event durably in the same transaction as the state change, return to the caller immediately, and let a background worker handle delivery and retries.

3. **What's the difference in how you should treat a 5xx response versus a 4xx response from a subscriber's endpoint?**
   A 5xx or timeout signals a transient problem on their end — retry with backoff. A 4xx (other than 429) usually signals the request itself is permanently wrong for that endpoint (e.g., it was deleted, returning 410) — retrying it indefinitely wastes effort, so it's typically retried less aggressively or not at all, and marked failed sooner.

4. **Why shouldn't integrators rely on webhooks arriving in the order the events occurred?**
   Because retries can cause a later event to be delivered successfully before an earlier event that's still working through its retry schedule. Delivery order isn't event order unless you explicitly design and promise ordering guarantees (most platforms don't). Integrators should use a timestamp or sequence field in the payload, not arrival order.

5. **What single header/field, present in almost every well-designed webhook payload, is the mechanism that makes at-least-once delivery safe to build on?**
   A stable, unique event ID — it lets the receiver recognize "I've already processed this one" and discard duplicates from retried deliveries.

</details>

## TL;DR

- Webhooks are the outbound half of your platform: you push events to integrator-registered URLs instead of making them poll you.
- You can only promise **at-least-once** delivery — never exactly-once — so every event needs a stable unique ID and integrators must deduplicate.
- Write events durably (same transaction as the triggering state change) and deliver them via a decoupled background worker — never inline with the request that caused the event.
- Sign every payload (HMAC over timestamp + raw body) so receivers can trust the request actually came from you.
- Use bounded exponential backoff; differentiate retryable failures (timeouts, 5xx) from non-retryable ones (4xx other than 429); always have a terminal failed state.
- Don't guarantee delivery order — give integrators a timestamp/sequence field instead.
- Isolate subscribers from each other in your delivery infrastructure so one broken endpoint can't degrade delivery for everyone.
- Ship a delivery log and manual redelivery in your dashboard — "did my webhook fire?" is the highest-frequency support question you'll get, and self-serve answers save both sides a ticket.
- Publish a one-page Webhook Delivery Policy covering the event catalog, signing, retry schedule, ordering, timeout, and redelivery — this is the contract integrators build against.
