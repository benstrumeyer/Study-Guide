# Event to Delivery
> A notification is a pipeline, not a function call — an event becomes a record, the record finds a template, the template becomes bytes, and a delivery provider takes the last, hardest mile.

**Tier:** 4/10 - Event to Delivery | **Lesson handle:** `event-to-delivery`

## Intuition

Say "send the user an email when their order ships" out loud and it sounds like one step. It is not one step. Something has to notice the order shipped. Something has to decide a human should hear about it. Something has to turn "order shipped" plus "this specific order, this specific user" into words. Something has to hand those words to a system that actually knows how to get bytes into an inbox, past spam filters, onto a lock screen. And something has to make sure that if the shipping event fires twice — because your queue redelivers, because a worker crashed and retried — the user doesn't get the same email twice.

That's five different jobs wearing one trench coat. Lesson 3 taught you *which* channel a message belongs on. This lesson opens the trench coat and looks at the jobs underneath: the pipeline that carries a triggering event to a delivered message, and the provider at the end of it that owns the part you can't build yourself — actually landing in the inbox, actually waking the phone.

Get this pipeline's shape right once, in a generic notification service, and every new notification type is a template and a trigger, not a new integration.

## What's actually happening

### The five stages

Every outbound notification — email, push, SMS, in-app — passes through the same five stages, whether your codebase makes that explicit or hides it in a tangle of `if` statements inside a controller.

**1. Trigger.** Something happens that's worth telling a human about: a domain event (`OrderShipped`, `PaymentFailed`, `CommentReplied`), a schedule (a weekly digest cron), or a threshold crossing (disk usage passed 90%). The trigger is the *fact*. It knows nothing about email or push — it just asserts that something happened, to whom, with what data.

**2. Decide.** Not every trigger becomes a notification, and not every notification goes out immediately or on every channel. This stage asks: does this user still want this? (preferences — lesson 7). Should this be held and combined with others? (batching — lesson 8). Is this transactional (must send) or marketing (must respect opt-out)? This is where lesson 3's channel-matching decision actually executes in code.

**3. Assemble.** A template plus data becomes a rendered message: subject line, HTML body, plain-text body, push payload, SMS text. This is lesson 5's territory in depth, but it's worth naming here as its own pipeline stage, because it's the stage most teams accidentally skip by string-concatenating message bodies directly in business logic — which is how you end up with the shipping-confirmation email's wording duplicated across six code paths, each drifting slightly from the others.

**4. Hand off.** The assembled message is handed to a delivery provider via that provider's API — an ESP for email, APNs or FCM for push, a carrier gateway for SMS. This handoff is a network call to a third party, which means it can fail, time out, or succeed-but-you-never-hear-back. Your system's job ends at a successful handoff; the provider's job begins.

**5. Deliver (provider-owned).** The provider does the actual last-mile work: SMTP conversation with the recipient's mail server, a push through Apple's or Google's infrastructure to a specific device, an SMS through carrier networks. This is lesson 9's deep territory — deliverability, reputation, bounces — but the key idea for *this* lesson is where your responsibility ends and the provider's begins.

```mermaid
sequenceDiagram
    participant App as Application
    participant Q as Queue/Worker
    participant Dec as Decision Layer
    participant Tpl as Template Engine
    participant Prov as Delivery Provider
    participant User as Recipient

    App->>Q: emit OrderShipped event
    Q->>Dec: consume event
    Dec->>Dec: check preferences, dedup key
    alt user opted out of this topic
        Dec-->>Q: drop, log suppressed
    else send
        Dec->>Tpl: render(template_id, data, locale)
        Tpl-->>Dec: subject + HTML + text
        Dec->>Prov: POST /send (idempotency key)
        Prov-->>Dec: 202 accepted, provider_message_id
        Prov->>User: SMTP / APNs / FCM / SMS handoff
        Prov--)Dec: webhook: delivered / bounced / opened
    end
```
**Takeaway: your code's job stops at a successful handoff to the provider — everything past that arrow is the provider's infrastructure, not yours.**

### Why an event, not a function call

The naive version of "send an email when the order ships" is a direct call: the order-shipping code path calls `emailService.send(user.email, "Your order shipped", body)` right there in the middle of the shipping logic. This works for a demo and rots in production, for three reasons.

First, coupling. The order-fulfillment code now has to know about email formatting, and if you later add push notifications for the same event, you're editing fulfillment code again to bolt on a second send call. The business logic and the notification logic become tangled.

Second, no failure isolation. If the notification call throws — provider is down, template has a bug — does the order-shipping transaction roll back? It shouldn't; the order shipped regardless of whether the email sent. But a naive inline call makes that an explicit thing you have to guard against, every single time, at every call site.

Third, no retry story. If the email provider is down for thirty seconds, an inline call just fails and the notification is gone. There was no representation of "this needs to be sent" independent of "we tried to send it right now."

The fix is to make the trigger an actual event — a fact recorded somewhere (a message on a queue, a row in an outbox table) — decoupled from the act of sending. The order-fulfillment code's job is to say "an order shipped, here are the facts" and move on. A separate consumer — a worker pulling off the queue — is responsible for turning that fact into a delivered notification, on its own retry schedule, isolated from the transaction that created it.

> **Common misconception:** "We'll just call the email API directly from the order handler, it's simpler." It is simpler for the first notification. It stops being simpler the moment you have a second channel, a preference check, or a provider outage, because now every call site needs to independently implement decision-stage logic, retries, and failure isolation. Decoupling via an event is what lets you add channel #2 without touching business logic at all.

### Template + data, not templates with logic

The assemble stage takes two inputs — a template identifier and a data payload — and produces rendered output. The discipline worth internalizing now (lesson 5 goes deep) is that the *data payload* should be a flat, versioned snapshot of exactly what the template needs, not a live reference to your domain objects.

Why this matters at the "event to delivery" level: if your assemble stage takes the live `Order` object and reaches into it during rendering, you've coupled your notification pipeline to your domain model's current shape. Six months from now when `Order.customerName` gets renamed to `Order.buyer.displayName`, every template that reached in and grabbed that field breaks — possibly silently, possibly for a queued notification that's about to render three days from now with data captured from a since-changed order. Flatten at trigger time: `{orderId, buyerName, itemCount, trackingUrl}` — a small, explicit contract between the trigger and the template.

### The provider boundary

The delivery provider is not an implementation detail you write once and forget — it is infrastructure you're renting because building it yourself is a multi-year mistake. Consider what "just send an email" actually requires if you did it from scratch: maintaining IP reputation across every major mailbox provider, handling bounce processing, running feedback-loop registrations with each mailbox provider, retrying transient SMTP failures with correct backoff, and keeping a suppression list current. Delivery providers (ESPs for email — think transactional-email-focused services; APNs and FCM for push, which are mandatory, not optional, since only Apple and Google can push to their own devices; SMS gateways for text) exist because this is a shared, solved problem, and solving it yourself buys you nothing competitively.

The practical implication for your pipeline design: treat "hand off to provider" as a distinct, thin adapter layer with a stable internal interface — something like `send(channel, renderedMessage, idempotencyKey) -> providerMessageId`. Behind that interface you can swap ESPs, add a second SMS gateway for failover, or point push at APNs vs FCM depending on platform, without touching the decision or assemble stages.

```mermaid
flowchart TD
    A[Domain event fires] --> B{Worth notifying?}
    B -- No --> Z[Drop / log]
    B -- Yes --> C{User preference<br/>allows this topic+channel?}
    C -- No --> Z
    C -- Yes --> D{Already sent?<br/>idempotency check}
    D -- Yes, duplicate --> Z
    D -- No --> E[Render template + data]
    E --> F[Call provider adapter]
    F --> G{Provider accepted?}
    G -- No, transient --> H[Retry with backoff]
    H --> F
    G -- No, permanent --> I[Log failure, alert]
    G -- Yes --> J[Record provider_message_id]
    J --> K[Await webhook: delivered/bounced/opened]
```
**Takeaway: most of the pipeline's real work is the gate before rendering — the render-and-send step is the easy part.**

### Idempotency, early

You'll go deep on idempotent sending in lesson 9, but the *shape* of the problem belongs here, at the pipeline level, because it changes how you design the hand-off step from day one. Queues redeliver messages. Workers crash mid-send and get retried. Networks time out after the provider actually accepted the request. Any of these can cause your pipeline to attempt the same send twice.

The fix threaded through the whole pipeline: every notification attempt carries a deterministic idempotency key — typically derived from the triggering event's own ID plus the channel (`orderId:evt-8841:email`). Two places use this key. Your own decision stage checks "have I already recorded a send for this key?" before rendering anything. And most delivery providers accept an idempotency key on the send API itself, so even if your own dedup check has a bug or a race, the provider's API rejects (or safely no-ops) the duplicate rather than emailing the user twice. Design the hand-off interface to require this key from day one — retrofitting it later means finding every call site.

## The workflow (copy this)

A reusable checklist for wiring up a new notification type, from a triggering event to a provider hand-off:

1. **Name the trigger.** Is it a domain event, a schedule, or a threshold? Give it a stable identifier (`order.shipped`) independent of any notification concern.
2. **Define the flat data contract.** What fields does a template need? Snapshot them at trigger time — don't pass live domain objects downstream.
3. **Generate an idempotency key.** Derive it deterministically from the trigger's own identity plus the channel — never from wall-clock time or a random UUID generated at send time.
4. **Run the decision gate.** Check user preference for this topic+channel (lesson 7), check batching rules (lesson 8), check the dedup key against records of prior sends.
5. **Render via template engine, not string concatenation.** Pass the template ID and the flat data contract; get back channel-appropriate output (HTML+text for email, payload for push, message for SMS).
6. **Hand off through a thin provider adapter**, passing the idempotency key on the provider's own send API where supported.
7. **Record the provider's message ID** against your own notification record, so later webhooks (delivered, bounced, opened, clicked) can be matched back.
8. **Treat the hand-off as fire-and-track, not fire-and-forget.** A 2xx from the provider means "accepted for delivery," not "delivered" — the real delivery status arrives asynchronously via webhook, which is provider territory covered in lesson 9.

## Produce the artifact

Sketch the pipeline for one notification type from your own project or a hypothetical one (a password-reset email, a "your ride is arriving" push, whatever fits). Write out, concretely:

- The trigger: what event or schedule fires it, and what's the smallest data contract needed downstream?
- The idempotency key: what deterministic string would you derive, and from what fields?
- The decision gate: what would make this notification get suppressed or delayed rather than sent immediately? (If the honest answer is "nothing, it always sends," say so — some notifications genuinely are unconditional, which is fine, but name it as a deliberate choice.)
- The provider: which channel, which real-world provider category (ESP / APNs / FCM / SMS gateway), and what does your adapter interface look like — one function signature is enough.

Keep it to about half a page. The point is forcing yourself to name all five stages for one real case, rather than leaving "and then it sends" as an unexamined black box.

## Pitfalls

- **Calling the provider API directly from business logic.** Couples fulfillment code to notification concerns and gives you no retry story when the provider hiccups.
- **Skipping the decision stage because "this notification always sends."** Even unconditional notifications need a dedup/idempotency check — "always sends" and "always sends exactly once" are different guarantees.
- **Passing live domain objects into the template engine.** Creates hidden coupling between your notification templates and your domain model's current field names; a routine rename becomes a notification outage.
- **Treating a 2xx from the provider as "delivered."** It means "accepted." Confusing acceptance with delivery is how bounced/complained recipients keep getting sent to for months (lesson 9 territory, but the mistake starts here, at the hand-off stage, by not recording the provider message ID for later reconciliation).
- **Generating the idempotency key from send-time data (a timestamp, a fresh UUID) instead of trigger-time data.** A key generated fresh on every attempt can't detect that this is a *retry* of the same logical send — it defeats the entire purpose of having one.
- **No thin adapter boundary — provider-specific code smeared across the decision and assemble stages.** Makes it expensive to add provider failover or switch ESPs later, because "call SendGrid" (or whichever ESP) isn't in one place.

## Terms used

- **Trigger** — the domain event, schedule, or threshold crossing that starts the pipeline; asserts a fact, not a notification decision.
- **Decision stage** — the gate that checks preferences, batching rules, and dedup before anything renders.
- **Assemble stage** — where a template plus a flat data payload becomes rendered, channel-appropriate output.
- **Delivery provider** — third-party infrastructure (ESP, APNs, FCM, SMS gateway) that owns the actual last-mile delivery; the terminal node your pipeline hands off to.
- **ESP (Email Service Provider)** — a transactional/marketing email delivery service that manages IP reputation, SMTP relaying, and bounce handling on your behalf.
- **APNs / FCM** — Apple Push Notification service and Firebase Cloud Messaging, the only two paths that can push to iOS and Android devices respectively; not optional alternatives, but mandatory per-platform gateways.
- **Idempotency key** — a deterministic identifier, derived from trigger-time data, used to detect and suppress duplicate send attempts for the same logical event.
- **Provider message ID** — the identifier a delivery provider returns on acceptance, used to correlate later async delivery/bounce/complaint webhooks back to your own notification record.
- **Outbox pattern** — a technique for decoupling event emission from downstream processing by writing the event to a durable store within the same transaction as the triggering action, then having a separate worker process it.

## Going deeper

- Read up on the **transactional outbox pattern** if your trigger stage writes to a database — it solves the specific problem of "the order was saved but the event to notify about it was lost because the process crashed between the two writes."
- Look at how your actual ESP's API models idempotency (many accept a client-supplied idempotency key or message ID on the send endpoint) — the guarantee differs by provider and is worth reading the docs for rather than assuming.
- APNs and FCM have meaningfully different delivery models (APNs is a persistent-connection push service; FCM historically supported HTTP-based sends) — if you're building for both platforms, expect your provider adapter to genuinely be two different integrations, not one interface with two flags.

## Check yourself

1. Why is it a mistake to call the email provider's API directly from inside the code path that ships an order, rather than emitting an event?
2. What's wrong with passing the live `Order` domain object into your template renderer instead of a flattened data contract?
3. Your pipeline gets a 202 response from the ESP after handing off a message. Has the email been delivered? What do you actually know at that point?
4. Where should an idempotency key come from — trigger-time data or send-time data — and why does that choice matter for detecting retries?
5. Name the five pipeline stages in order, and which one is "provider-owned" rather than something your own code controls.

<details><summary>Answers</summary>

1. Direct calls couple business logic to notification logic, provide no failure isolation (a notification failure shouldn't be able to affect whether the order-shipping transaction succeeds), and give you no natural retry story if the provider is briefly down. An event decouples "this happened" from "send something about it."
2. It couples the notification pipeline to the domain model's current shape. A routine field rename in the domain model can silently break a template that reaches into the live object, including for notifications rendered well after the triggering action, using data that may have since changed.
3. No — a 202/2xx means the provider *accepted* the message for delivery, not that it reached the recipient's inbox or device. Actual delivery status (or bounce, or complaint) arrives later, asynchronously, via webhook — which is why you must record the provider's message ID at hand-off time, to correlate that later status back to your notification record.
4. From trigger-time data — a deterministic key derived from the triggering event's own identity plus the channel. If the key were generated fresh at send time (a new UUID or timestamp per attempt), a retry of the same logical send would get a different key and the dedup check would never catch it.
5. Trigger, decide, assemble, hand off, deliver — and "deliver" is the provider-owned stage; your own code's responsibility ends at a successful hand-off.

</details>

## TL;DR

- A notification pipeline has five stages: trigger, decide, assemble, hand off, deliver — and the last stage belongs to a third-party provider, not you.
- Emit an *event*, don't call the provider inline from business logic — decoupling gives you failure isolation and a real retry story.
- Flatten data at trigger time into a small, explicit contract; don't hand live domain objects to the template renderer.
- The decision stage (preferences, batching, dedup) is where most of the real logic lives — rendering and sending are comparatively mechanical once you get there.
- A 2xx from the provider means "accepted," not "delivered" — record the provider's message ID so later webhooks can update real delivery status.
- Generate idempotency keys from trigger-time data, not send-time data, so retries are detectable as retries.
- Keep the provider hand-off behind a thin, stable adapter interface — it's what lets you swap ESPs or add failover without touching decision/assemble logic.
- APNs and FCM aren't optional alternatives for push — they're the mandatory, platform-specific gateways for iOS and Android respectively.
- Treat delivery-provider infrastructure (SPF/DKIM/DMARC, reputation, bounce processing) as rented, not built — that's lesson 9's depth, but the boundary starts here.
