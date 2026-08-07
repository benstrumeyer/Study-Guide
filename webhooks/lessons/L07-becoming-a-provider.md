# Becoming a Provider
> You've spent six lessons defending an endpoint. Now you have to be the thing that attacks other people's endpoints.

**Tier:** 7/10 - Becoming a Provider | **Lesson handle:** `becoming-a-provider`

## Intuition

Every lesson so far put you on defense. Something happened to you — a payment cleared, a signature arrived, a duplicate showed up — and your job was to survive it: verify it, dedupe it, ack it fast, process it safely. That's the consumer's whole job: react correctly to an untrusted POST.

Now flip the board. Something happens in *your* system — a user was created, an invoice was paid, a task was completed — and some other company's software needs to know about it, right now, without polling you every ten seconds. You are about to become the unreliable actor that lessons 2 through 6 were built to defend against. Every guarantee you demanded as a consumer — "give me a signature I can check," "give me an event ID I can dedupe on," "retry if I'm down" — you now have to *supply*, to subscribers you've never met, running infrastructure you don't control, at reliability you can't verify.

The intuition that makes this tractable: a webhook provider is not a single POST call bolted onto your app. It's a small pub/sub system where "subscribe" means "give me a URL and I'll fetch a secret," and "publish" means "durably record that this happened, then try, and keep trying, to tell everyone who asked." The moment you think of it as "I'll just POST to their URL when the event happens," you've built something that loses events the first time a subscriber's server is down for thirty seconds. This lesson is about building the version that doesn't.

## What's actually happening

There are three things a provider has to model that a naive implementation skips, and all three exist because the internet is unreliable and subscribers are strangers.

**1. Subscriptions are data, not config.** A consumer webhook you built in earlier lessons had one endpoint, one secret, hardcoded. A provider has an arbitrary number of subscribers, each wanting a different subset of events, each needing their own secret, each able to appear or disappear at any time. That means a `subscriptions` table: who, which event types, which URL, which secret, active or not. This is the part people skip when they hardcode "POST to the customer's webhook URL" from a config file — it works for one customer and collapses the moment you have ten.

**2. "At-least-once" is a promise you have to engineer, not a default.** If you just call the subscriber's URL synchronously when the event fires and don't do anything if that call fails, you have built *at-most-once* delivery — exactly the opposite of what every consumer-side lesson taught you to expect. At-least-once means: the event is durably persisted *before* you attempt delivery, the attempt is tracked as its own record, and a failed attempt doesn't mean the event is lost — it means it goes back into a retry path (which you'll build properly in Lesson 8). Getting this backwards — attempt first, persist never — is the single most common mistake in home-grown webhook providers, and it's invisible in testing because your own dev server never goes down mid-request.

**3. You are now responsible for a secret per relationship, not per system.** As a consumer you had one shared secret with one provider. As a provider, each subscriber needs their *own* secret, because subscribers don't trust each other and a leaked secret at Subscriber A should not let anyone forge events to Subscriber B. That secret has to be generated with real entropy, shown to the subscriber exactly once (or rotatable via API), and used to HMAC-sign every delivery to that subscriber specifically — the same construction you verified as a consumer, just now you're the one computing it.

Put together, the shape of a provider is: **event happens → event is durably recorded → matching subscriptions are looked up → a delivery is queued per subscription → a worker signs and POSTs each delivery → the worker records the outcome.** Every arrow in that sentence is a place things can fail, and the design has to survive failure at each one without losing the event.

```mermaid
sequenceDiagram
    participant App as Your application
    participant DB as Events + Deliveries store
    participant Worker as Delivery worker
    participant Sub as Subscriber endpoint

    App->>DB: Record event (durable, before anything else)
    App-->>App: Continue request, unblocked
    DB->>Worker: New event triggers delivery fan-out
    Worker->>DB: Look up active subscriptions for this event type
    Worker->>DB: Create one delivery row per subscription
    loop For each delivery
        Worker->>Sub: POST signed payload (with delivery ID)
        alt 2xx response
            Sub-->>Worker: 200 OK
            Worker->>DB: Mark delivery succeeded
        else non-2xx or timeout
            Sub-->>Worker: 500 / timeout
            Worker->>DB: Mark delivery failed, schedule retry
        end
    end
```
**The event is safe the instant it's written to durable storage — everything after that is just retryable delivery attempts, not the event's only chance to survive.**

The other shape worth internalizing is the data model itself, because "subscription" and "event" and "delivery" are three different lifetimes and people conflate them.

```mermaid
erDiagram
    SUBSCRIBER ||--o{ SUBSCRIPTION : has
    SUBSCRIPTION ||--o{ EVENT_TYPE : "listens for"
    EVENT ||--o{ DELIVERY : "fans out to"
    SUBSCRIPTION ||--o{ DELIVERY : receives

    SUBSCRIBER {
        string id
        string name
        string status
    }
    SUBSCRIPTION {
        string id
        string subscriber_id
        string target_url
        string signing_secret
        string[] event_types
        string status
    }
    EVENT {
        string id
        string type
        string payload
        datetime occurred_at
    }
    DELIVERY {
        string id
        string event_id
        string subscription_id
        string status
        int attempt_count
        datetime last_attempted_at
    }
```
**An event is one thing that happened; a delivery is one subscriber's attempt to receive it — one event can spawn many deliveries, and each delivery has its own independent retry history.**

A subtlety worth naming: the subscription holds the secret and the URL, but the *delivery* is what actually gets retried, times out, or dead-letters. If you conflate "event" and "delivery" into one row, you can't tell the difference between "this event failed for everyone" and "this event failed for one flaky subscriber while nine others got it fine" — and that distinction is exactly what your on-call engineer needs at 2am.

> **Common misconception:** "At-least-once delivery" means you retry until it works. It actually means the event is *recorded* durably before delivery is attempted at all — retries are a consequence of that durability, not the mechanism that creates it. If you retry a delivery that was never durably persisted in the first place, a crash between "event happened" and "first delivery attempt" loses the event forever, retries or not.

## The workflow (copy this)

This is the sequence for standing up a minimal but correct provider. It assumes you already have an application that produces domain events (a user signed up, an order shipped) — the work here is turning those into reliable outbound webhooks.

1. **Model subscriptions as first-class data.** A `subscriptions` table with: subscriber identity, target URL, list of subscribed event types, a signing secret, and a status (`active` / `disabled`). Provide an API or admin UI to create, list, and revoke subscriptions — never let "who gets notified" live in application code.

2. **Generate a real secret per subscription.** Use a cryptographically secure random generator (e.g. 32+ bytes from your language's CSPRNG, hex- or base64-encoded), not a UUID and not a password-style string. Show it to the subscriber once at creation time. Store only what you need to compute the signature later — plaintext storage is normal here since you need it to sign, but treat the table like the sensitive data it is (restricted access, not exposed by any list-subscriptions API).

3. **Separate "event happened" from "event delivered."** When your domain logic produces an event, write it to an `events` table in the *same transaction* as the business change that caused it (or immediately after, with a durable outbox pattern) — before any HTTP call is attempted. This is the at-least-once guarantee's foundation: the event now survives even if your process crashes before a single delivery attempt.

4. **Fan out to deliveries.** For the new event, look up all active subscriptions whose event-type list matches, and insert one `deliveries` row per matching subscription, each starting in a `pending` state. This is a pure data operation — no network calls yet — so it's cheap to make transactionally safe.

5. **Deliver asynchronously, off a queue or poller.** A worker picks up `pending` deliveries, builds the payload, computes an HMAC signature over the raw JSON body using that subscription's secret, and POSTs it with headers carrying the signature, a timestamp, and a unique delivery ID (not just the event ID — a delivery ID lets a subscriber distinguish this attempt from a retry of the same event, and lets you distinguish it in your own logs).

6. **Treat only 2xx as success.** Any non-2xx response, connection failure, or timeout marks the delivery `failed` for this attempt and hands it to the retry path (Lesson 8 covers the backoff schedule — for now, know that "failed" is not "abandoned"). Never treat a 3xx redirect as success; don't follow redirects on a webhook POST at all, since a redirect to an attacker-controlled host is a classic SSRF-adjacent risk.

7. **Record every attempt, not just the outcome.** Each delivery attempt (timestamp, response code, response body snippet, latency) should be logged against the delivery row or a child `attempts` table. This is what Lesson 9's observability and manual-replay tooling reads from — if you don't capture it now, you can't build that later without a data migration.

8. **Give subscribers a way to verify you.** Publish your signing scheme (HMAC-SHA256 over the raw body, with the algorithm and header names documented) the same way Stripe, GitHub, and every other credible provider does. Include a timestamp in the signed payload so subscribers can reject stale replays — you're now on the other side of Lesson 4, and a subscriber implementing it correctly will thank you for making it possible.

## Produce the artifact

Build the smallest complete slice: one event type, one subscription, one signed delivery, end to end. Language-agnostic pseudocode, but concrete enough to port directly.

```text
# --- 1. Subscription model ---
table subscriptions:
  id                uuid primary key
  target_url        text
  signing_secret     text        # generated at creation, shown once
  event_types       text[]       # e.g. ['order.completed']
  status            text         # 'active' | 'disabled'
  created_at        timestamp

function create_subscription(target_url, event_types):
    secret = base64(random_bytes(32))
    insert subscriptions (target_url, signing_secret=secret, event_types, status='active')
    return { subscription_id, secret }   # secret shown ONCE in the response

# --- 2. Event + delivery model ---
table events:
  id            uuid primary key
  type          text
  payload       jsonb
  occurred_at   timestamp

table deliveries:
  id                 uuid primary key
  event_id           uuid references events
  subscription_id    uuid references subscriptions
  status             text        # 'pending' | 'succeeded' | 'failed' | 'dead_letter'
  attempt_count      int default 0
  next_attempt_at    timestamp
  created_at         timestamp

# --- 3. Emit an event (inside the transaction that causes it) ---
function emit_event(type, payload):
    begin transaction
        event = insert events (type, payload, occurred_at=now())
        subs = select * from subscriptions
               where status = 'active' and type = any(event_types)
        for sub in subs:
            insert deliveries (event_id=event.id, subscription_id=sub.id,
                                status='pending', next_attempt_at=now())
    commit transaction
    # No HTTP call here. Fan-out is pure data. Delivery happens off-band.

# --- 4. Delivery worker (polls or consumes a queue) ---
function process_delivery(delivery):
    sub   = load subscription(delivery.subscription_id)
    event = load event(delivery.event_id)

    body      = json_encode({
        id: delivery.id,          # delivery ID: unique per attempt-series
        event_id: event.id,       # event ID: stable across retries
        type: event.type,
        occurred_at: event.occurred_at,
        data: event.payload
    })
    timestamp = now_unix()
    signature = hmac_sha256(sub.signing_secret, timestamp + "." + body)

    response = http_post(sub.target_url,
        headers = {
            "Content-Type": "application/json",
            "X-Webhook-Id": delivery.id,
            "X-Webhook-Timestamp": timestamp,
            "X-Webhook-Signature": "v1=" + signature
        },
        body = body,
        timeout = 5s,          # bounded — never let one slow subscriber stall the worker
        follow_redirects = false
    )

    delivery.attempt_count += 1
    delivery.last_attempted_at = now()

    if response.status in 200..299:
        delivery.status = 'succeeded'
    else:
        delivery.status = 'failed'
        # Lesson 8 owns what happens next: backoff schedule, retry budget, dead-letter.
        schedule_retry(delivery)

    insert delivery_attempts (delivery_id=delivery.id, status_code=response.status,
                               latency_ms=response.latency, attempted_at=now())
    save delivery
```

Two things worth pointing at explicitly in this artifact: `X-Webhook-Id` is the *delivery* ID, and it changes every retry attempt of the same event only if you model retries as new delivery rows (some providers do; many instead keep one delivery row and increment `attempt_count`, sending the *same* delivery ID on every retry so the subscriber's dedupe-by-ID from Lesson 5 actually works). Pick the second model — a stable delivery ID across retries of the same logical delivery is what makes your subscribers' idempotency possible. If you mint a new ID on every retry, you've just handed every subscriber the exact duplicate-detection problem Lesson 5 solved, except now it's unsolvable on their end because the ID keeps changing for what is, semantically, one delivery.

## Pitfalls

- **Calling the subscriber synchronously inside the request that caused the event.** If creating an order also blocks on POSTing to three webhook subscribers, one slow or dead subscriber now makes your own users wait — or your event never gets recorded at all if that synchronous call throws. Fan-out must be decoupled from the triggering request (this is Lesson 6's fast-ack principle, now applied to your outbound side too).
- **Attempt-then-persist instead of persist-then-attempt.** If the event row is written only *after* a successful delivery, a crash between the domain action and the delivery call loses the event permanently, with no record it should have existed. Durability has to come first, delivery attempts second — always.
- **One secret for all subscribers.** This turns a single leaked secret (subscriber-side logging, a committed `.env`, a compromised support agent) into a universal forgery key for every customer on the platform. Per-subscription secrets contain the blast radius to one relationship.
- **No `X-Webhook-Id` distinct from the event ID.** Without a delivery identifier, subscribers can't tell "this is a retry of the same delivery" from "this is a second, independent event with the same content" — you've broken their idempotency before they even wrote a line of code.
- **Following redirects on delivery POSTs.** A subscriber's URL that later 302s to an internal address (misconfiguration, or a compromised DNS) turns your delivery worker into an SSRF tool against your own infrastructure or theirs. Disable redirect-following on outbound webhook calls.
- **Treating "2xx" loosely.** A 200 with an error body, or worse, accepting any non-5xx as success, defeats the purpose of a status-code contract. Require a clean 2xx and nothing else; document that requirement for subscribers so they know a 500 means "please retry me."
- **No cap on payload size or delivery timeout.** An unbounded worker thread waiting on a subscriber that never responds will eventually starve your delivery pool. Set an aggressive timeout (single-digit seconds) and a fixed payload size ceiling.
- **Exposing the signing secret anywhere after creation.** List/show endpoints for subscriptions should return metadata, never the secret itself, past the initial creation response — the same principle as never re-displaying an API key.

## Terms used

- **Subscription** — a stored record of one subscriber's interest: target URL, event types, signing secret, active status. The unit of "who gets told what."
- **Event** — a durable record that something happened in your system, independent of whether or how it gets delivered.
- **Delivery** — one subscription's attempt (and retries of that attempt) to receive one event. One event can produce many deliveries; each has its own outcome and retry history.
- **At-least-once delivery** — the guarantee that every event will be delivered to every active matching subscription one or more times, achieved by persisting the event before attempting delivery and retrying failures rather than discarding them.
- **Fan-out** — the step of turning one event into N delivery records, one per matching active subscription.
- **Delivery worker** — the process (queue consumer, poller, background job) responsible for actually making the outbound HTTP call and recording its outcome, decoupled from the request that created the event.
- **Signing secret (per-subscription)** — a unique, high-entropy secret shared with exactly one subscriber, used to HMAC-sign every delivery sent to their endpoint.
- **X-Webhook-Id (delivery ID)** — a stable identifier for one logical delivery, unchanged across retries of that same delivery, that lets the subscriber's own dedupe logic work.

## Going deeper

- Read how an established provider documents its delivery model and signature scheme from the outside — Stripe's webhook and GitHub's webhook documentation are both public and describe exactly the header/signature contract this lesson built a minimal version of. Comparing their documented headers to the pseudocode above is a good gut-check on what "production-grade" looks like once you strip the marketing.
- The **outbox pattern** (writing the event in the same transaction as the domain change, then a separate process reads the outbox and dispatches) is the standard way to guarantee "event happened" and "event recorded" never diverge, even under partial failure. Worth a dedicated look if your framework/database supports transactional outboxes or change-data-capture.
- Lesson 8 (Retry Budgets and Backoff) picks up exactly where `schedule_retry(delivery)` in this lesson's artifact is left as a stub — that's deliberate; retry policy is a big enough topic to earn its own lesson.

## Check yourself

1. Why does inserting the `events` row have to happen *before* any HTTP delivery attempt, rather than after a successful delivery?
2. Why should each subscriber get their own signing secret instead of one shared secret for the whole provider?
3. What's the difference between an event ID and a delivery ID, and why does a *retry* of the same delivery need to keep the same delivery ID rather than mint a new one?
4. Why must the delivery worker be decoupled from the request that triggered the event, instead of calling subscribers synchronously inline?
5. Why should a webhook delivery client disable HTTP redirect-following?

<details><summary>Answers</summary>

1. If the event is only recorded after a successful delivery, a crash or failure between "the thing happened" and "delivery succeeded" leaves no record the event ever existed — it's lost with no trace, for every subscriber, permanently. Recording first makes the event durable regardless of what happens to any delivery attempt.
2. A shared secret means one leak (a logged header, a compromised subscriber system) lets an attacker forge webhook payloads to *every* subscriber, not just the compromised one. Per-subscriber secrets contain a leak to a single relationship.
3. The event ID identifies the thing that happened and stays constant across every subscriber and every retry. The delivery ID identifies one subscription's attempt-series for that event and must stay constant across retries of that specific delivery so the receiving subscriber can dedupe "same delivery, retried" from "different delivery." Minting a new delivery ID on each retry breaks the subscriber's ability to do that.
4. A synchronous call ties your own request latency and reliability to a stranger's endpoint — if their server is slow or down, your users wait or your own transaction fails, and if it fails before the event is durably recorded, you lose the event too. Decoupling means the event is safe the instant it's persisted, and delivery becomes a retryable background concern.
5. A redirect target is attacker-influenced or can be silently reconfigured (DNS changes, misconfigured proxies) after you've already validated the original URL, and following it can turn your delivery worker into a tool for hitting internal or unintended addresses — an SSRF-shaped risk you avoid entirely by refusing to follow redirects.

</details>

## TL;DR

- Becoming a provider means modeling **subscriptions**, **events**, and **deliveries** as three distinct, durable records — not bolting an HTTP call onto your business logic.
- Persist the event *before* attempting delivery; that ordering is what "at-least-once" actually means, not the retries themselves.
- Fan-out (event → one delivery row per matching active subscription) is a pure data operation; the actual HTTP call happens later, off a worker, decoupled from the request that caused the event.
- Every subscription gets its own high-entropy signing secret; a shared secret turns one leak into a platform-wide forgery key.
- Sign the raw body with HMAC using the subscription's secret; include a timestamp so subscribers can reject stale replays (mirrors Lesson 4, now from the other side).
- Send a stable delivery ID that does not change across retries of the same delivery — that's what lets a subscriber's dedupe logic (Lesson 5) actually work.
- Only 2xx counts as success; anything else is a failed attempt that hands off to the retry path, not a discarded event.
- Never follow redirects on outbound delivery POSTs, and bound every delivery with a short timeout so one dead subscriber can't starve your worker pool.
- Log every attempt (status, latency, response snippet) against the delivery — this is the data Lesson 9's dead-letter and replay tooling will need.
