# Versioning and Delivery Contracts
> A webhook payload is an API you shipped without a version number in the URL — treat it like one anyway.

**Tier:** 10/10 - Delivery Contracts | **Lesson handle:** `versioning-and-delivery-contracts`

## Intuition

You've spent nine lessons treating webhooks as a delivery problem: get the bytes from A to B, safely, exactly-once-in-effect, even when the network misbehaves. This lesson is about a different problem — one that doesn't show up until months after launch, when it's expensive to fix.

The delivery problem is "did the message arrive." The contract problem is "what does the message mean, and can I ever change that without breaking someone." Every webhook payload is a promise: subscribers write code against the shape of your JSON, and that code runs unattended, in production, on systems you don't control and often can't even see. The moment you ship your first payload, you've published an API — you just didn't call it one, so you didn't design it like one. No `/v1/` in the URL, no changelog, no deprecation policy. Just a shape that a hundred integrations quietly came to depend on.

Think about what happens to a normal REST API when you need to add a field. Nothing — additive changes are safe, clients ignore fields they don't recognize. Now think about what happens when you rename a field, change a type, or restructure nesting. You'd call that a breaking change and gate it behind a new API version, announce it, give people time to migrate. Webhook payloads are exactly as breakable as request/response APIs, but because there's no browser tab open, no immediate error message to the person who broke it, breaking changes slip out far more easily — and they break silently, at 3am, in someone else's on-call rotation.

This lesson is about closing that gap: giving your payload the same discipline you'd give an API — versioning, explicit content contracts, and a deliberate choice about how much data you put in the envelope in the first place.

## What's actually happening

There are three separate decisions bundled under "versioning and delivery contracts," and conflating them is the single biggest source of confusion:

**1. What shape is the payload — thin or fat?**

A *thin* payload tells the subscriber that something happened and gives them just enough to go look it up: `{"event": "invoice.paid", "invoice_id": "inv_123", "occurred_at": "..."}`. The subscriber calls your REST API with that ID to fetch the current state.

A *fat* payload embeds the full resource at the time of the event: `{"event": "invoice.paid", "invoice": { ...every field... }}`. The subscriber never has to call back.

This is a real architectural fork, not a style preference, and it has consequences for versioning: a fat payload duplicates your entire resource schema into your event schema, which means every field you add to the resource is a field you need to think about in every event that carries it. A thin payload keeps the event schema small and pushes the versioning burden onto your regular API — which you were already maintaining anyway.

**2. How do you let the payload shape change over time without breaking existing subscribers?**

This is versioning proper. The core techniques, roughly in order of how much they cost you:

- *Additive-only evolution*: new fields are always optional, existing fields never change type or meaning, fields are never removed. Subscribers write parsers that ignore unknown keys. This gets you a surprisingly long way and requires no version negotiation at all — it's the HTTP/JSON equivalent of "be liberal in what you accept."
- *Explicit payload versioning*: each event carries a version identifier (`"api_version": "2026-03-01"` or `"schema_version": 3`), and subscribers pin the version they were built against. You keep old-version renderers alive alongside new ones.
- *Per-endpoint version pinning*: the subscriber declares, at subscription time, which version they want delivered — similar to how Stripe lets an account "pin" an API version. You transform the current internal event into that version's shape at send time.

**3. How do you keep the transport format (envelope) stable even while the business content evolves?**

The envelope — event ID, event type, timestamp, delivery ID, signature — is a different contract than the business payload nested inside it. Envelope stability matters more than payload stability, because envelope fields are what your signature verification, idempotency, and replay-protection code (lessons 3-5) depend on. If you rev the envelope, every subscriber's plumbing breaks, not just their business logic. Version the envelope far more conservatively than the payload, ideally never after your first real subscriber exists.

The thing that trips people up is thinking "versioning" solves problem 1 (thin vs fat) or problem 3 (envelope stability). It doesn't — it's purely about problem 2, letting the *content* evolve without a flag day.

> **Common misconception:** "We'll just add a `version` field and bump it whenever we change something, and subscribers will handle it." A version field with no *policy* behind it is decoration. Versioning only works if you commit to (a) never mutating the meaning of an existing version once shipped, (b) running old and new renderers side by side for some real overlap window, and (c) telling subscribers when old versions retire. Without that policy, "versioned" payloads break exactly as often as unversioned ones — you've just added a field nobody reads.

### Thin vs fat, worked through

Picture an e-commerce platform emitting `order.updated`. Thin:

```json
{
  "event": "order.updated",
  "event_id": "evt_8f2a...",
  "occurred_at": "2026-07-14T18:02:11Z",
  "data": { "order_id": "ord_9931" }
}
```

Fat:

```json
{
  "event": "order.updated",
  "event_id": "evt_8f2a...",
  "occurred_at": "2026-07-14T18:02:11Z",
  "data": {
    "order": {
      "id": "ord_9931",
      "status": "shipped",
      "items": [ { "sku": "SKU-1", "qty": 2, "price_cents": 1999 } ],
      "customer": { "id": "cus_44", "email": "..." },
      "shipping_address": { "...": "..." },
      "totals": { "subtotal_cents": 3998, "tax_cents": 320, "total_cents": 4318 }
    }
  }
}
```

The fat payload feels friendlier — the subscriber gets everything in one shot, no callback, lower latency to react. But walk through what happens six months later when you add gift-wrapping. With fat payloads, every subscriber who deserializes `order` into a typed struct now has an unrecognized field arriving (fine if additive-only and they're lenient) or, worse, you decide `items[].price_cents` should become `items[].price` (a money object with currency) because you're expanding to multi-currency — now you've broken every subscriber's parser simultaneously, on every event, forever, with no way to opt out except full-schema versioning.

With thin payloads, that same multi-currency change happens entirely inside your regular REST API's own versioning scheme (which you already have a Accept-header or URL-based story for), and the webhook payload doesn't need to change at all — it was never carrying money fields.

The tradeoff table below is honest about what fat buys you, because it isn't nothing:

| Dimension | Thin payload | Fat payload |
|---|---|---|
| Coupling to resource schema | Low — event schema is stable and small | High — every resource field is a versioning surface |
| Subscriber latency to act | Higher — needs a callback GET | Lower — data is already there |
| Load on your API | Extra GET per event, at scale this is real traffic | None |
| Race conditions | Possible — by the time the GET lands, state may have moved again | None — payload is a snapshot at emit time |
| Blast radius of a resource schema change | None on webhook side | Every subscriber, simultaneously |
| Good fit | High-churn, high-cardinality resources (orders, users) | Low-churn, small resources (a status flag, a payment result) |
| Bandwidth / storage per event | Small | Can be large — matters if you store event history |

Most mature providers land on thin-with-a-summary as a middle path: include the ID plus a handful of fields that are extremely unlikely to ever need restructuring (status, a couple of denormalized display fields) but leave anything complex — nested objects, money, arrays — out, forcing a callback. That gets you low-latency reaction for the common case while keeping the versioning surface small.

### Choosing a version scheme

Three schemes cover almost every real system:

- **Date-based** (`"2026-03-01"`): human-readable, communicates recency, easy to reason about "did you migrate past March." This is what you reach for if you expect infrequent, well-communicated breaking changes.
- **Integer** (`v: 3`): simplest to compare and store, but conveys nothing about *when* — subscribers can't tell if v3 is a year old or a week old without a changelog.
- **Semver-like** (`2.1.0`): overkill for most webhook systems — semver's minor/patch distinction assumes automated tooling reasons about compatibility, but webhook subscribers are humans reading a changelog, not package managers doing dependency resolution. Reach for this only if you're already semver-ing your whole public API and want consistency.

Whichever scheme, the mechanism is the same: store events internally in one canonical, current shape; render each subscriber's delivery through a per-version transform function at send time. The transform function is the only place old-version compatibility logic lives — it should not leak into your core event-generation code.

```mermaid
flowchart TD
    A[Internal event, canonical shape] --> B{Subscriber's pinned version}
    B -->|2024-01-01| C[Render via v2024-01-01 transform]
    B -->|2025-06-01| D[Render via v2025-06-01 transform]
    B -->|current| E[Render as-is]
    C --> F[Sign and deliver]
    D --> F
    E --> F
```
**One canonical event, many rendered shapes — compatibility logic lives only in the transform step, never in event generation.**

## The workflow (copy this)

1. **Decide thin vs fat deliberately, per event type** — not globally. High-churn resources (orders, tickets, messages) lean thin; small, stable resources (a boolean status change) can be fat. Write this decision down; it's easy to drift into "fat because it was convenient that day."
2. **Freeze the envelope early.** Before your first external subscriber, lock: `event_id`, `event_type`, `occurred_at`, `api_version` (or `schema_version`), and the signature/timestamp fields from lesson 3. These almost never change again.
3. **Pick one version scheme** (date-based is the safest default) and put the version identifier in the envelope, not buried in the payload body.
4. **Enforce additive-only evolution on the current version** as your default operating mode. Only mint a new version number for changes that are actually breaking: field removal, type change, meaning change, restructuring.
5. **Build the transform layer** — a pure function per historical version that takes the canonical internal event and produces that version's wire shape. Keep transforms colocated and tested; they're your compatibility promise made executable.
6. **Let subscribers pin a version at subscription time**, default new subscriptions to the current version, and make the pin visible in your dashboard/API so both you and they know what's live.
7. **Publish a deprecation policy and a changelog** — a fixed minimum support window (e.g., "we support the last N versions" or "we support a version for at least X months after superseding it") stated somewhere subscribers can find it before you need it.
8. **When you do ship a breaking version, dual-run**: keep delivering the old version to pinned subscribers while the new version is live for new ones, for the full deprecation window, before ever removing the old transform.
9. **Log which version each delivery used** in your delivery observability (lesson 9) — when a subscriber complains about "wrong shape," version-per-delivery is the first thing you'll want to check.

```mermaid
sequenceDiagram
    participant Sub as Subscriber (pinned v2024-01-01)
    participant Prov as Provider
    participant Store as Event store (canonical)

    Note over Prov,Store: Resource changes internally
    Prov->>Store: Write canonical event (current shape)
    Prov->>Prov: Look up subscriber's pinned version
    Prov->>Prov: Run v2024-01-01 transform
    Prov->>Sub: POST rendered payload + api_version header
    Sub-->>Prov: 200 OK
    Note over Prov: Delivery log records version used
```
**The subscriber never sees your canonical schema — only the version they pinned, rendered fresh on every delivery.**

## Produce the artifact

Design a versioned delivery contract for one event type from a system you know (or invent one — "task.completed" for a project-management tool works well). Produce:

1. **The envelope schema** — the fields that never change across versions, with the version identifier field named and typed.
2. **Two versions of the payload body** for your chosen event — an original version, and a second version reflecting one deliberate breaking change (e.g., splitting a combined `name` field into `first_name`/`last_name`, or turning a flat `amount` into a `{value, currency}` object). Write both as JSON.
3. **The transform function signature** (pseudocode is fine) that would render the canonical internal event into each of those two versions.
4. **A one-paragraph thin-vs-fat justification** for your event type, referencing the tradeoff table above.
5. **A deprecation policy sentence** — how long you'll keep rendering the old version after the new one ships.

This is the artifact a real provider team would review before shipping v1 of a webhooks product — if you can produce all five pieces, you understand the difference between "we added a version field" and "we have a delivery contract."

## Pitfalls

- **Treating the payload as internal data that leaked out, rather than a public contract.** The instant one external subscriber depends on a field, that field is load-bearing forever, whether or not you designed it to be.
- **Silent breaking changes disguised as bug fixes.** "We fixed the typo in the field name `usre_id` → `user_id`" is a breaking change wearing a bug-fix costume. Ship it as a new version, not a patch.
- **Fat payloads that grow unbounded.** A resource that starts small (a user object) accretes fields for years; a fat payload that embeds it becomes a multi-kilobyte blob shipped on every event, most of which the subscriber never reads. Revisit thin/fat choices periodically, not just at launch.
- **No transform layer, so compatibility logic rots into the main event path.** If "if version == old, do this weird thing" scatters through your core event-generation code instead of living in one isolated render step, every future change risks breaking old versions by accident.
- **Versioning the envelope as casually as the payload.** Envelope changes break signature verification and dedup logic for everyone simultaneously — treat them as almost-never-touch, unlike payload versions which can and should evolve.
- **No deprecation window, or an unenforced one.** Announcing "v1 is deprecated" with no committed sunset date means it never actually sunsets, and you end up maintaining every version forever — or breaking someone without warning when you finally do remove it.
- **Assuming subscribers read your changelog.** They won't, reliably. Pair any deprecation with active signals — response inspection, an email to registered endpoint owners, a warning header on deliveries still using an old version — not just docs.
- **Version-pinning that isn't actually enforced at send time.** If the dashboard lets a subscriber "pick" a version but your delivery code always renders current, you've built a UI lie. Test that the pin actually changes the wire bytes.

## Terms used

- **Envelope** — the outer, stable fields of a webhook delivery (event ID, type, timestamp, version, signature) that wrap the business payload and rarely change.
- **Thin payload** — a webhook body carrying only an event reference (IDs, minimal metadata), requiring the subscriber to call back for full state.
- **Fat payload** — a webhook body embedding the full resource snapshot at event time, requiring no callback.
- **Breaking change** — any change to a shipped shape that could cause an existing, correctly-written consumer to misbehave: field removal, type change, meaning change, restructuring.
- **Additive-only evolution** — a discipline where new fields are always optional and existing fields are never altered or removed, avoiding the need for a new version.
- **Transform layer** — the code path that renders a canonical internal event into a specific historical wire version, isolating compatibility logic from event generation.
- **Version pinning** — a subscriber declaring, at subscription time, which payload version they want delivered, independent of what the provider's current internal version is.
- **Deprecation window** — the committed minimum time a superseded version continues to be rendered and delivered before removal.
- **Delivery contract** — the combined promise of envelope stability, payload shape, and versioning policy that a provider makes to every subscriber, whether or not it's written down.

## Going deeper

- Compare how a couple of major webhook providers you already use (payment processors, source-control platforms, chat platforms) structure their event payloads — check specifically whether they're thin or fat, and how they expose a version identifier in requests. Reading real provider docs will ground the abstract tradeoff table above in shapes you can inspect.
- Look at how those same providers describe their deprecation policy for API/webhook versions — most publish a minimum support window. Compare wording; some are far more specific (fixed dates) than others (vague "advance notice").
- If you've built a provider side already (lessons 7-9), go back and check: does your envelope currently carry a version field at all? If not, this is the moment to add one — it costs nothing before you have subscribers and is expensive to retrofit after.

## Check yourself

1. What's the difference between what "versioning" solves and what "thin vs fat" solves — why doesn't a version field fix a fat-payload problem?
2. Why should the envelope be versioned far more conservatively than the payload body?
3. You rename a field to fix a typo (`usre_id` → `user_id`). Why is this a breaking change and not a safe bug fix, and what should you do instead?
4. Describe the role of a "transform layer" and why compatibility logic should live only there.
5. A subscriber complains their integration broke after your last deploy, but you didn't change the payload schema. What's the first thing you'd check, and why does per-delivery version logging matter here?

<details>
<summary>Answers</summary>

1. Thin vs fat is an architectural decision about *how much data* rides in the payload and how tightly the event schema couples to the resource schema. Versioning is a *policy for changing shape over time without breaking existing consumers*. A version field on a fat payload doesn't shrink its coupling to the resource schema — it just means you now have to maintain multiple rendered versions of that large, frequently-changing shape, which is more work than if you'd kept it thin in the first place.
2. The envelope carries the fields that signature verification, replay protection, and idempotency/dedup logic (lessons 3-5) all depend on. Changing it breaks that plumbing for every subscriber at once, regardless of whether they care about the business payload change — it's much higher blast radius than a payload version bump, which only affects subscribers who haven't migrated their parsing logic.
3. Renaming a field changes the wire shape that existing, correctly-written subscriber code depends on — any subscriber reading `usre_id` will now get `undefined`/missing data, exactly like any other breaking change, "typo" or not. It should ship as a new version (old version keeps emitting `usre_id` via the transform layer, new version emits `user_id`), not silently patched into the current version.
4. The transform layer is the single place that converts your canonical, current internal event representation into each historical wire version. Keeping it isolated means your core event-generation code always deals with one clean shape, and all "how do we still look like v1" logic is contained, testable, and removable together when a version's deprecation window ends — instead of scattered `if version == old` branches rotting through your main pipeline.
5. Check the delivery log for which payload version was actually rendered for that subscriber's deliveries around the deploy — a version-pinning bug (e.g., the pin not being enforced, or a subscriber accidentally migrated) is a common cause of "nothing changed on our end but it broke," and per-delivery version logging is the fastest way to confirm or rule that out without guessing.

</details>

## TL;DR

- A webhook payload is a public API contract the moment one subscriber depends on it — treat it with the same versioning discipline as a REST API, even though there's no URL to put `/v1/` in.
- **Thin vs fat** is an architectural choice, not a versioning technique: thin (IDs only, callback required) keeps the event schema small and stable; fat (full resource embedded) is lower-latency for subscribers but couples every resource field to your event schema forever.
- **Envelope vs payload**: version them separately. The envelope (event ID, type, timestamp, signature) should almost never change once subscribers exist; the payload body can and should evolve under a real versioning policy.
- Default to **additive-only evolution** — new optional fields are always safe; only mint a new version for genuinely breaking changes (removal, type change, meaning change, restructuring).
- Pick one version scheme (date-based is the safest default), put it in the envelope, and build a **transform layer** that renders the canonical event into each historical version — keep compatibility logic there, not scattered through event generation.
- Let subscribers **pin a version at subscription time**, and actually enforce that pin at send time — don't ship a dashboard toggle that doesn't affect the wire bytes.
- Publish and honor a **deprecation window**; a version field with no retirement policy behind it isn't versioning, it's decoration.
- Log the version used on every delivery — it's the first thing you'll need when a subscriber says "it broke and we didn't change anything."
