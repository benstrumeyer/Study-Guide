# Webhooks and Idempotency
> Your database only knows what happened in billing because the provider told it — and that message might arrive twice, late, or out of order.

**Tier:** 7/10 - Webhook Wrangler | **Lesson handle:** `webhooks-and-idempotency`

## Intuition

Up to now you've been thinking about billing as something your app *does*: you call the provider, it does a thing, you move on. That model breaks the moment you need to react to something the provider does on its own schedule — a renewal firing at 3am, a card declining after you've gone home, a customer disputing a charge through their bank instead of your UI.

None of those events start with a request from your server. They start on the provider's side, and the provider has to reach out and tell you. That's a webhook: an HTTP request the provider makes *to* you, unprompted, saying "this happened."

The intuitive trap is treating a webhook like a function call — arrives once, arrives in order, arrives promptly. None of those are true. The provider has no idea if your server was down, if your network blipped, if your handler crashed halfway through. So it does the only safe thing: it keeps sending the event until you acknowledge it, from a queue that doesn't guarantee ordering. Your job is to build a handler that gets the same correct result no matter how many times, or in what order, that event shows up. That property — idempotency — is the entire rung.

This is the lesson where "billing is a distributed system" stops being an abstract warning and becomes the thing you're designing against directly.

## What's actually happening

**Why polling doesn't work.** You could imagine asking the provider "did anything change?" on a timer. It's how a lot of people would first design this, and it's wrong for two reasons: latency (a customer's card fails and your app doesn't find out for minutes) and cost (you're making requests that are usually empty). Webhooks invert the relationship — the provider pushes the moment something changes, and you pay only for the events that actually happen.

**The event, not the current state.** A webhook payload is a snapshot of an *event* — `invoice.payment_failed`, `customer.subscription.updated`, `charge.dispute.created` — not a live query. It tells you what the object looked like at the moment the event fired. If you're slow to process it, the object may have moved on again by the time you look. This is why well-built handlers often re-fetch the current object from the provider inside the handler rather than trusting every field on the stale payload, especially for objects that can be exists mutated by concurrent events.

**At-least-once delivery.** Providers guarantee your endpoint will receive an event at least once — they retry with backoff if you don't return a 2xx response, sometimes for a long window (many providers retry for up to a day or more; check the specific provider's retry policy rather than assuming). This means duplicates are not an edge case — they are the normal, expected consequence of any transient failure on either side: your server times out after already committing the DB write, the network drops the ack on the way back, you deploy mid-request. If your handler isn't safe to run twice on the same event, it will eventually run twice on the same event, and something will double-charge, double-grant, or double-email a customer.

**Out-of-order delivery.** Retries and multiple delivery workers mean events for the same subscription can arrive in a different order than they were generated. A naive handler that does "set local status = payload.status" can process a newer event, then process an older retried event, and stomp the correct state with stale data. You need some way to know which event is newer for a given object — typically the event's timestamp or a monotonically increasing field on the underlying object — and refuse to apply an update that's older than what you already have.

**Signature verification.** Your webhook endpoint is a public URL. Anyone who finds it can POST a fake `invoice.payment_succeeded` and try to get free access. Providers sign each webhook payload with a secret only you and they share, usually via an HMAC signature in a request header. Verification means recomputing that signature yourself from the raw request body and comparing it — not the parsed JSON, the raw bytes, because re-serializing JSON can change byte-for-byte content and break the signature. Skipping this check is the single most common critical mistake in webhook handlers, because during development everything "just works" without it (you're testing with real payloads from the provider's dashboard), and the hole only shows up when someone hostile finds the endpoint.

**Idempotency keys, two directions.** This rung has idempotency going both ways, and it's worth keeping them distinct:
- *Outbound* idempotency keys are ones *you* attach to write requests you send to the provider (e.g., "create this subscription") so that if your own request retries — because your HTTP client timed out and you don't know if the first attempt landed — the provider recognizes the retry and returns the original result instead of creating a duplicate object.
- *Inbound* idempotency is what you build for the webhook receiver, so that processing the same incoming event twice has no additional effect the second time.

Both matter, but the load-bearing one for this rung is inbound — because you don't control how often the provider retries at you, but you can fully control how your handler behaves when it does.

**Fast ack, slow work.** Your endpoint should do the minimum work needed to safely record "I have this event" and return a 2xx quickly — providers often enforce a response timeout and will treat a slow response as a failure, triggering a retry you didn't need. The pattern that holds up in practice: verify signature, check for duplicate, persist the raw event (or enqueue a job), return 200. Do the actual business logic — updating entitlements, sending emails — either right after in the same request if it's fast and reliable, or in a background worker if it involves anything slow or flaky (a third-party email API, for instance). This decouples "did we durably record that this happened" from "did we finish reacting to it," which matters because reacting can fail and get retried on your own terms, without making the provider retry the whole webhook.

```mermaid
sequenceDiagram
    participant P as Provider
    participant E as Your endpoint
    participant D as Your DB
    P->>E: POST event (signed)
    E->>E: verify signature
    alt already processed (event id seen)
        E-->>P: 200 OK (no-op)
    else new event
        E->>D: insert event id + payload (unique constraint)
        E->>D: apply effect (idempotent write)
        E-->>P: 200 OK
    end
    Note over P,E: Network fails before ack
    P->>E: POST same event again (retry)
    E->>E: verify signature
    E->>D: insert event id (constraint violation - already exists)
    E-->>P: 200 OK (no-op, no duplicate effect)
```
**A duplicate delivery is a normal outcome, not a bug — the unique constraint on event id is what makes replaying it safe.**

## The workflow (copy this)

1. **Stand up a dedicated endpoint per event source.** One URL, unauthenticated by session/cookie (the provider isn't logged in), reachable from the public internet, doing nothing except webhook receipt for that provider.
2. **Read the raw request body before parsing it.** Store or hold the raw bytes — you need them unmodified for signature verification. Parsing to JSON and re-serializing will break HMAC comparisons.
3. **Verify the signature using the provider's signing secret**, comparing against the raw body, using the provider's official verification method (their SDK usually provides one — don't hand-roll HMAC comparison, and never use a naive `==` string comparison for the signature, which can leak timing information; use a constant-time compare).
4. **Reject anything that fails verification with a 4xx and stop.** Do not process the payload's contents on a verification failure, no matter how well-formed it looks.
5. **Extract the event's unique id and check whether you've already recorded it**, using a DB unique constraint on that id (not just an application-level check — a constraint is what survives two concurrent requests for the same retried event).
6. **If it's a duplicate, return 200 immediately and do nothing else.** This is correct behavior, not an error path.
7. **If it's new, persist it (event id, type, payload, received-at) inside the same transaction as the effect it causes**, so a crash between "recorded" and "applied" can't leave you with an event you'll never retry (because you already told the provider 200) but never actually acted on.
8. **Apply the effect idempotently on the underlying object** — e.g., "set subscription status to X" rather than "increment retry count by 1" — so replays converge on the same state rather than compounding.
9. **Guard against out-of-order updates** by comparing an event timestamp or object version against what you've already stored, and skip applying older data over newer data.
10. **Return 2xx fast.** Push slow side effects (emails, analytics, Slack pings) to a background job once the core state is safely persisted.
11. **Log every event you receive, even ones you don't act on**, so when a customer says "I paid and nothing happened," you can check whether the provider ever told you, and whether you processed it.

```mermaid
flowchart TD
    A[Webhook POST arrives] --> B{Signature valid?}
    B -- No --> C[Reject 4xx, stop]
    B -- Yes --> D{Event id already seen?}
    D -- Yes --> E[Return 200, no-op]
    D -- No --> F[Insert event row + apply effect in one transaction]
    F --> G{Effect changes state older than what's stored?}
    G -- Yes, event is stale --> H[Skip state write, still mark event processed]
    G -- No, event is newest --> I[Apply state update]
    H --> J[Return 200]
    I --> J
```
**Every branch ends in a 200 to the provider — rejection is reserved solely for signature failure.**

## Produce the artifact

Sketch the webhook handler for one event type you'd actually need — `invoice.payment_failed` is a good choice because it also sets up the next lesson. Produce, in whatever form fits your stack (pseudocode is fine):

1. The route/handler skeleton showing: raw body capture → signature verification → duplicate check → transactional persist-and-apply → fast 2xx return.
2. The DB schema fragment for your `webhook_events` (or similarly named) table: at minimum `id` (provider's event id, unique), `type`, `payload`, `received_at`, `processed_at`.
3. One sentence per event type you plan to actually handle in your system, stating what idempotent effect it causes (not what code runs — what *state* results, regardless of how many times it's delivered).
4. A note on where in your architecture the "verify → record → ack" step is separated from "act on it" — same request, or handed to a queue/worker — and why you chose that split for your system's needs.

If you don't have a project to hang this on, use a toy SaaS with a monthly subscription and write the artifact against `invoice.payment_failed` and `customer.subscription.deleted`.

## Pitfalls

- **Trusting the payload without verifying the signature.** This is the pitfall that turns a design flaw into a security incident — an unverified endpoint is an open door for anyone who can guess or find the URL to forge billing events.
- **Comparing signatures against parsed-and-re-serialized JSON instead of the raw body.** Byte-for-byte content matters for HMAC; a round-trip through your JSON parser can reorder keys or normalize whitespace and silently break every verification.
- **No unique constraint on event id — just an in-memory or application-level check.** Two concurrent deliveries of the same retried event can both pass an app-level "have I seen this?" check before either one finishes writing. Only a DB-level uniqueness constraint closes that race.
- **Doing slow work before acknowledging.** Calling a third-party email API or running a heavy report inside the webhook handler, before returning 2xx, risks a provider-side timeout that triggers a retry — which now races your own still-running first attempt.
- **Non-idempotent effects: "increment," "append," "send email" run directly in the handler.** If the effect is "increment usage count by 1" and the event is redelivered, you now have +2. Idempotent effects are ones phrased as "set to" a value derived from the event, or gated by "have I already sent this specific email for this specific event id."
- **Applying updates without checking freshness, so an out-of-order retry overwrites newer state.** Especially dangerous for subscription status: a `subscription.updated` retry arriving after a newer `subscription.deleted` has already been processed can silently "resurrect" a canceled subscription if you don't check ordering.
- **No logging of received-but-unhandled event types.** If you only log events you have a handler for, you can't answer "did the provider even tell us" when investigating a support ticket, and you can't safely add a handler for a new event type later without wondering what you missed historically.
- **Testing only with your own manually-triggered test events, never with actual retry/duplicate scenarios.** A handler that looks correct against a single clean delivery can still fail hard on the concurrent-duplicate race, and that race is exactly the scenario production will eventually produce.

> **Common misconception:** "Webhooks are basically like any other API endpoint I own, just triggered externally." No — the entire design constraint of a webhook handler is that you don't control delivery count, delivery order, or delivery timing, and the provider is the one deciding when to retry. An endpoint you call yourself fails once and you know it failed. A webhook can "fail" from the provider's perspective (timeout, non-2xx) while your handler actually succeeded — and now you'll get it again.

## Terms used

- **Webhook** — an HTTP callback the provider initiates to notify you an event occurred, as opposed to a response to a request you made.
- **At-least-once delivery** — a delivery guarantee meaning an event will arrive one or more times, never zero, but duplicates are expected and must be tolerated by the receiver.
- **Idempotency** — the property that performing an operation multiple times produces the same result as performing it once.
- **Idempotency key** — a unique identifier attached to a request (outbound) or an event (inbound) used to detect and collapse duplicates.
- **Signature verification** — recomputing an HMAC (or similar) signature from the raw request body and a shared secret, then comparing it to the signature the provider sent, to confirm the request genuinely came from the provider and wasn't forged or altered in transit.
- **Event ordering / out-of-order delivery** — the fact that retries and parallel delivery workers can cause events to arrive at your endpoint in a different sequence than they occurred, requiring you to detect and discard stale updates rather than blindly applying whatever arrives last.
- **Dead-letter / event log** — a durable record of every received webhook event (processed or not), used for auditing, replay, and debugging discrepancies between provider state and your DB.
- **Fast ack** — returning a success response to the provider quickly, deferring slower business-logic side effects to after the response or to a background worker.

## Going deeper

- Read your specific provider's webhook documentation on retry schedule and timeout window — this varies by provider and changes over time, so treat any specific number you find as something to verify against current docs rather than something to memorize permanently.
- Look at how your provider's official SDK implements signature verification (most ship a helper function) rather than hand-rolling HMAC comparison — using the SDK's constant-time compare avoids a subtle timing-attack vulnerability.
- If you use a background queue for webhook processing (SQS, a Redis-backed job queue, etc.), that queue has its own at-least-once and ordering characteristics — read up on your specific queue's guarantees, because they compound with the provider's webhook guarantees rather than replacing them.
- Study "the outbox pattern" for the general problem of "durably record an event and reliably trigger downstream effects from it" — this rung is a specific instance of a broader distributed-systems pattern worth knowing by name.

## Check yourself

1. Why is polling the provider for changes worse than receiving webhooks, beyond just "webhooks are more modern"?
2. A webhook handler updates `subscription.status = payload.status` directly from every event it receives, with no ordering check. What concrete failure mode does this create, and what's the minimal fix?
3. Why must signature verification happen against the raw request body rather than the parsed-and-re-serialized JSON?
4. What's the difference between an outbound idempotency key and inbound webhook deduplication — why do you need both, and why does an app-level "have I seen this event id" check (without a DB unique constraint) fail to actually guarantee no duplicate effect?
5. Why is it good practice to return a 2xx quickly and defer slow side effects, rather than doing everything inline before responding?

<details><summary>Answers</summary>

1. Polling means you only find out about changes on your own schedule (adding latency between the real-world event and your reaction), and you pay for mostly-empty checks. Webhooks push the moment the event happens and only cost you when something actually occurred.
2. Because delivery isn't guaranteed to be in order, a retried older event can arrive after a newer event has already been processed and overwrite correct current state with stale data — e.g., "resurrecting" a subscription that was already correctly marked canceled. The minimal fix is comparing an event timestamp or object version against what's already stored, and skipping the write if the incoming event is older.
3. Because the signature is an HMAC computed over the exact bytes the provider sent. Parsing to JSON and re-serializing can reorder keys, change whitespace, or otherwise alter byte content, which changes the resulting hash and makes a legitimate event fail verification.
4. Outbound idempotency keys are attached by you to requests you send to the provider, protecting against your own retried writes creating duplicate objects on the provider's side. Inbound deduplication protects your own handler against the provider redelivering the same event to you. An app-level check without a DB constraint has a race window — two near-simultaneous deliveries of the same event can both pass the "have I seen this" check before either finishes writing, so both apply the effect. Only a database-level unique constraint on the event id closes that race atomically.
5. Because providers often enforce a response timeout and treat a slow or missing response as failure, which triggers a retry you didn't need. Deferring slow side effects (emails, analytics) to after the fast ack, or to a background worker, keeps you within the timeout and avoids compounding a slow first attempt with a second, retried delivery racing it.

</details>

## TL;DR

- A webhook is the provider calling you — you don't control delivery count, order, or timing, only guarantee it's at-least-once.
- Verify every webhook's signature against the raw request body before trusting any of its contents; this is the single highest-stakes step.
- Deduplicate using a DB unique constraint on the event id, not an application-level check — only a constraint survives concurrent duplicate deliveries.
- Design effects to be idempotent: "set state to X" derived from the event, never "increment" or "append" run unconditionally.
- Guard against out-of-order delivery by comparing event recency before applying an update, so a stale retry can't clobber newer state.
- Ack fast (2xx quickly), defer slow side effects (email, analytics) to after the ack or to a background worker.
- Log every event received, even ones with no handler yet, so you can answer "did the provider tell us" during support investigations.
- This rung is why billing is a distributed-systems problem: idempotent, order-tolerant, at-least-once-safe handling is the foundation the dunning and reconciliation rungs build on next.
