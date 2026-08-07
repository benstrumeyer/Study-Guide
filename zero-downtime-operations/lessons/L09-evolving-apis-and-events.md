# Evolving APIs and Events for Clients You Don't Control
> The parallel-change discipline still applies once "the other version" is a mobile app on someone's phone you cannot force to update.

**Tier:** 9/10 - API & Event Evolution | **Lesson handle:** `evolving-apis-and-events`

## Intuition

Every lesson so far has assumed you control both ends of the coexistence window. You deploy the old service, you deploy the new service, you deploy the migration job — all of it is your fleet, on your schedule, and the overlap lasts minutes to hours. You are the only author of both the old code and the new code.

APIs and events break that assumption. The "old version" of your API contract might be a native iOS app that a user installed eighteen months ago and never updated, sitting in an airplane-mode drawer, about to come back online and hit your `/v1/orders` endpoint expecting a field that used to be a string. The "old version" of your event schema might be a partner company's batch job that reads your Kafka topic once a night and has a change-review process measured in quarters. You cannot roll them forward. You cannot roll them back. You cannot even see most of them running.

This lesson takes everything from expand-contract, tolerant reading, and compatible-vs-breaking changes (Rungs 2-3) and asks: what happens when "contract" is a step you may never get to take, because some consumer is still, and will always be, on the old shape?

## What's actually happening

Internally, a coexistence window is a *choice* — you pick how long old and new code run together, and you end it. With external clients, the coexistence window is *involuntary* and often has no end date you control. This changes three things:

**1. Versioning becomes a first-class contract, not an implementation detail.** Internally you can often get away with "the new field is additive, everyone reads it eventually." Externally, you need an explicit mechanism — a version in the URL path, a version header, a schema registry with compatibility rules — because you need to know, precisely, which shape any given caller expects, and you need that caller to be able to declare it.

**2. The blast radius of a breaking change is unbounded and unrecoverable.** An internal service that breaks during a bad deploy gets fixed by rolling back the deploy. A mobile app that shipped a breaking assumption about your API gets fixed by every single user updating the app — which, for a meaningful fraction of users, never fully happens. Some percentage of your traffic will always be running a version from a year ago. Plan for that population as permanent, not transient.

**3. Deploy ordering has a dependency direction you must reason about explicitly.** For your own services, you choose the order new code and new schema roll out. For a public API, *producers of requests* (clients) and *consumers of responses* (your servers) update independently, and only one direction is under your control. The rule becomes: **your server must always be able to serve the oldest client version you still support, and must always be able to accept a request from it.** New client capabilities are opt-in, signaled by version, never assumed.

The same logic applies in the other direction for events: if you *publish* events that other teams or companies *consume*, you are the client-you-can't-force-upgrade problem from their point of view. Anyone downstream of your event stream who hasn't adopted schema evolution discipline will break the moment you add a field they don't expect, if their deserializer is strict. So the "tolerant reader" principle isn't just something you hope your consumers practice — for events crossing an organizational boundary, you often have to assume they *don't*, and be more conservative than the raw rules of additive-safety allow.

```mermaid
sequenceDiagram
    participant OldApp as Mobile App v1<br/>(never updates)
    participant NewApp as Mobile App v2<br/>(auto-updated)
    participant API as Your API<br/>(deploy N)
    participant API2 as Your API<br/>(deploy N+1)

    Note over OldApp,API2: Both client versions must work against both server deploys, indefinitely

    OldApp->>API: GET /v1/orders (expects `total` as string)
    API-->>OldApp: 200 { total: "42.00" }
    NewApp->>API: GET /v2/orders (expects `total` as number)
    API-->>NewApp: 200 { total: 42.00 }
    Note over API,API2: -- server deploy N+1 ships --
    OldApp->>API2: GET /v1/orders (still expects string)
    API2-->>OldApp: 200 { total: "42.00" }
    NewApp->>API2: GET /v2/orders
    API2-->>NewApp: 200 { total: 42.00 }
```
**Both client generations must keep working against every future server deploy — there is no cutover date for `/v1`.**

> **Common misconception:** "We'll deprecate `/v1` after everyone's had six months to migrate." Deprecation notices work for B2B partners with a support contact and an SLA. They do not work for a consumer mobile app, where "everyone migrates" means "everyone who opens the app store, has auto-update on, has enough phone storage, and hasn't uninstalled." A meaningful tail of `/v1` traffic can persist for years. Budget for permanent multi-version support, or force the upgrade through an explicit, user-visible "please update" gate — don't assume attrition alone will retire the old contract.

## The workflow (copy this)

This is expand-contract (Rung 2) applied to a boundary you don't fully control, with the "contract" step now conditional rather than scheduled.

1. **Classify the change as additive-safe or breaking** (Rung 3 rules apply unchanged): new optional field, new endpoint, new event type = additive-safe. Renamed field, removed field, changed type, changed required-ness, changed enum semantics = breaking.

2. **If additive-safe, ship it without a version bump** — old clients ignore fields they don't know about (if they were built correctly; see Pitfalls), new clients use them when ready. No coordination needed. This is the cheap, common case and should be most of your changes.

3. **If breaking, decide the versioning mechanism up front, before writing code:**
   - URL path version (`/v1/orders`, `/v2/orders`) — most explicit, easiest to route and monitor separately, but means running parallel endpoint logic.
   - Header/media-type version (`Accept: application/vnd.yourapp.v2+json`) — cleaner URLs, harder for clients to get right, harder to spot in logs.
   - Field-level versioning inside a stable envelope (`schema_version: 2` in the payload) — common for events, lets a single consumer handle multiple schema generations in one code path.
   
   Pick one scheme per surface (REST API, event stream, webhook payloads) and use it consistently — don't mix strategies across endpoints.

4. **Ship the new version alongside the old — never replace in place.** The new version is purely additive at the *routing* layer even though it's breaking at the *payload* layer. Old clients keep hitting the old version, unaffected.

5. **Give both versions a real, tested implementation — not one real path and one thin shim.** Early on, a translation shim (v1 handler calls v2 logic and reshapes the response) is usually right, so you have one source of truth internally. Watch it, though: the shim itself needs tests, and if v1 traffic represents meaningfully different semantics (not just a field rename), a shim can quietly rot into the buggiest code in the service, precisely because everyone assumes it's "just a passthrough."

6. **Publish the contract change.** For a public/partner API: changelog, migration guide, a support channel. For an internal event stream consumed by other teams: an announcement with a concrete deadline for the *event side*, and confirmation from each consuming team before you touch anything they depend on. Events are especially dangerous here because there's often no synchronous error to signal a broken consumer — a bad deserialization can fail silently into a dead-letter queue nobody watches.

7. **Instrument version usage before you plan any retirement.** You cannot know if it's safe to drop `/v1` support until you can see, in production metrics, what fraction of live traffic is still using it and — critically — *who* (which client IDs, which app versions, which partner integrations). "Deprecate and hope" is not a plan; "deprecate and watch the dashboard" is.

8. **Retire the old version only when usage is at your accepted floor, or when you force the issue.** For consumer apps this usually means: (a) a hard minimum-supported-app-version gate that shows an "please update" wall in the client itself, deployed well before the server-side removal, or (b) accepting that some traffic never migrates and building a permanent compatibility shim instead of a deadline. For B2B partners it means a contractual sunset date, agreed with the partner, with the API returning a clear deprecation warning (header or error code) in the run-up.

9. **Only after usage is at zero (or you've accepted the permanent-shim outcome) do you remove the old code path** — this is the "contract" step, and for external contracts it may simply never come.

```mermaid
flowchart TD
    A["Change proposed to API or event contract"] --> B{"Additive-safe?<br/>(new optional field/endpoint/event type)"}
    B -->|Yes| C["Ship directly, no version bump<br/>old clients ignore unknown fields"]
    B -->|No — breaking| D["Choose versioning mechanism<br/>(path / header / schema_version)"]
    D --> E["Ship new version alongside old<br/>both fully implemented"]
    E --> F["Publish changelog / migration guide<br/>notify known consumers"]
    F --> G["Instrument: who's still on the old version?"]
    G --> H{"Old-version usage<br/>at accepted floor?"}
    H -->|No| I["Force upgrade (app update wall)<br/>or accept permanent dual-support"]
    H -->|Yes| J["Retire old version"]
    I --> G
```
**Breaking changes fork into a parallel version; retirement depends on usage data you cannot skip, not on a calendar date.**

## Produce the artifact

You're adding a field to an order object and, separately, renaming a field the mobile app already depends on — a good pair because one is the easy case and one is the hard case.

**Additive case — adding `estimated_delivery_date` to the order response:**

```json
// Before — GET /v1/orders/123
{
  "id": "123",
  "total": "42.00",
  "status": "shipped"
}

// After — same endpoint, same version
{
  "id": "123",
  "total": "42.00",
  "status": "shipped",
  "estimated_delivery_date": "2026-07-18"   // new, optional, additive
}
```
No version bump. Ship it. Old clients built with a tolerant parser (ignore unknown JSON keys — the default for almost every JSON library) don't notice. Clients that hand-rolled strict parsing and blow up on unknown fields were already broken by design (see Pitfalls) — this is exactly the failure Rung 3's "tolerant reader" principle exists to prevent, and it's now visible at the worst possible layer: a client you can't patch.

**Breaking case — renaming `total` to `total_amount` and changing it from a string to a number**, because that's actually two breaking changes stacked (a rename and a type change) and it's worth seeing them separated:

```
v1 (unchanged, permanently supported for existing clients):
GET /v1/orders/123 -> { "id": "123", "total": "42.00", ... }

v2 (new):
GET /v2/orders/123 -> { "id": "123", "total_amount": 42.00, ... }
```

Server-side, resist the urge to duplicate business logic — compute once, shape twice:

```
handle_v1_orders(id):
    order = get_order(id)              # shared logic
    return {
        id: order.id,
        total: str(order.total_amount), # shape for v1: string
        status: order.status
    }

handle_v2_orders(id):
    order = get_order(id)              # same shared logic
    return {
        id: order.id,
        total_amount: order.total_amount,  # shape for v2: number
        status: order.status
    }
```

Then instrument: log the version on every request (`api_version=v1` / `api_version=v2` as a metric tag), and build a dashboard slicing that by client ID or user-agent. That dashboard is the artifact that actually tells you when — or whether — you get to delete `handle_v1_orders`.

**For an event example**, the same shape applies with `schema_version` inside the envelope instead of a URL:

```json
{ "schema_version": 1, "event": "order.shipped", "order_id": "123", "total": "42.00" }
{ "schema_version": 2, "event": "order.shipped", "order_id": "123", "total_amount": 42.00 }
```
A consumer reading this topic should switch on `schema_version` and never assume v1 stops arriving the day v2 starts — both can be produced during the transition, and if any downstream consumer hasn't confirmed migration, v1 keeps being produced indefinitely.

## Pitfalls

- **Assuming JSON parsers are tolerant by default everywhere.** Most are — but some client codegen tools (strict OpenAPI-generated clients, some strongly-typed mobile SDKs) fail deserialization on unrecognized fields unless explicitly configured not to. If you publish an OpenAPI/schema spec that clients codegen from, mark it clearly and test against a generated client, not just `curl`.

- **Treating a "breaking change behind a version bump" as automatically safe.** Bumping the version doesn't make the change safe — it makes the *blast radius contained*. You still need every consumer to actually move, and moving is not automatic. A version bump without a migration and monitoring plan just creates a permanent fork you forgot you created.

- **No visibility into who's calling which version.** If you can't answer "which client IDs are still on `/v1`," you can't safely retire it and you can't reason about the fix if it breaks. Version-tagged metrics from day one of a versioned API are not optional.

- **Silent event consumer failures.** A REST client calling a broken endpoint gets a 4xx/5xx it can act on. An event consumer with a strict deserializer often just drops the message into a dead-letter queue, or worse, crashes a consumer process that quietly stops advancing its offset. Test what happens to *every known consumer* before publishing a new event shape, not just what your producer emits.

- **Deploying the API/event producer change before downstream consumers can handle it, when you don't control the consumer's deploy.** Internally you control ordering (expand ships before code that depends on it). Externally, for events flowing *into* systems you own from a partner you don't control, you're on the receiving end of this same problem — build your consumers as tolerant readers by default, because you can't ask the partner to slow down for you.

- **Treating "most users update within weeks" as "we can retire the old path."** Distributions have long tails. The last 1-5% of mobile users on an old app version can persist for years, especially on enterprise-managed devices, older OS versions the app store won't auto-update on, or users who've simply disabled auto-update. Decide explicitly whether you'll force-upgrade (with a hard version gate in-app) or support the old contract indefinitely — "wait for the tail to disappear" is usually wishful thinking, not a plan.

- **Mixing versioning schemes across a single API surface.** Path-versioning some endpoints and header-versioning others turns every client integration and every internal debugging session into a lookup exercise. Pick one mechanism per surface and hold the line.

## Terms used

- **Additive-safe change** — a contract change existing consumers can ignore without breaking (new optional field, new endpoint, new event type). Covered fully in Rung 3.
- **Breaking change** — a contract change that invalidates an existing consumer's assumptions (rename, remove, retype, change required-ness). Covered fully in Rung 3.
- **Tolerant reader** — a client or consumer built to ignore fields/events it doesn't recognize rather than fail. The load-bearing assumption this whole lesson depends on holding true for every consumer you don't control.
- **Version gate** — an in-app mechanism that blocks use (or shows an update prompt) below a minimum supported client version, the main lever you have to force an unresponsive consumer population to move.
- **Schema registry** — a service (e.g., for Avro/Protobuf event schemas) that enforces compatibility rules (backward/forward compatible) on every schema change before it's allowed to publish.
- **Dead-letter queue (DLQ)** — where messages a consumer failed to process land instead of being dropped or crashing the consumer; a common silent symptom of an event-schema break.
- **Deprecation window** — the published, communicated period between "new version available" and "old version support ends," with an explicit sunset date for contracts where you can enforce one (B2B partners) — often absent or unenforceable for public consumer clients.

## Going deeper

- Read your API framework's or gateway's documentation on content negotiation and versioning strategy (path vs. header vs. media-type) before picking one — the tradeoffs are well documented and it's not worth relitigating from scratch.
- If you publish events via Kafka, Protobuf, or Avro, look into your ecosystem's schema registry and its compatibility modes (backward, forward, full) — they let you *enforce* the additive-safe rule at publish time instead of relying on discipline.
- Look at how major public APIs you use as a client (payment processors, cloud providers) structure their versioning and deprecation policy — reading a mature real-world deprecation notice, with its stated sunset dates and migration guides, is one of the fastest ways to internalize what a well-run version lifecycle looks like from the outside.

## Check yourself

1. Why can't you treat a public mobile app as "just another node in a rolling deploy" the way you would an internal service?
2. You add a new optional field to an API response. Do you need a version bump? Why or why not?
3. You need to rename a field in an event schema. What's the parallel-change shape for that, and what's the one step (present in the internal Rung 2 workflow) that may never actually happen here?
4. What's the practical difference between "deprecating" an endpoint for a B2B partner versus for a consumer mobile app, and why does that difference change your retirement plan?
5. Why is a strict/failing deserializer on an event consumer more dangerous than a strict parser on a synchronous API client?

<details>
<summary>Answers</summary>

1. A rolling deploy is entirely under your control — you choose the pace, you can pause or roll back, and the overlap window closes on your schedule. A mobile app is installed on a device you don't control, updates at a pace set by app stores, user settings, and user behavior, and some fraction may never update at all — so the "old version" population isn't transient, it's effectively permanent.
2. No. A new optional field is additive-safe — existing clients built with tolerant parsing ignore fields they don't recognize, so nothing breaks and there's no coordination cost. Version bumps are for breaking changes, not additive ones.
3. Classify it as breaking, ship the new schema as a new `schema_version` (or equivalent) alongside the old one — both produced during the transition — notify and confirm with every known consumer, instrument who's still consuming the old version, and only remove the old shape once usage is at an accepted floor. The step that may never happen is the final "contract" / removal step — for external consumers you don't control, you may end up supporting the old shape indefinitely instead of ever deleting it.
4. A B2B partner has a support contact and can agree to a contractual sunset date, so deprecation is a scheduled, enforceable event. A consumer mobile app has no such contact — deprecation depends on an unpredictable, often incomplete update rate, so you either force it with an in-app version gate or accept permanent dual-support; "wait it out" isn't a real plan for consumer clients the way it can be for partners.
5. A synchronous API call that fails gives the caller an immediate, visible error it can act on. An event consumer with a strict deserializer often fails silently — the message lands in a dead-letter queue or the consumer process stalls without advancing its offset — so the break can go unnoticed for a long time, especially if nobody is actively monitoring the DLQ.

</details>

## TL;DR

- The parallel-change discipline (expand → migrate → contract) still applies to APIs and events — but for external clients you don't control, "contract" (removing the old shape) is conditional, not scheduled.
- Additive-safe changes (new optional fields, endpoints, event types) ship without a version bump — tolerant readers absorb them for free.
- Breaking changes require an explicit versioning mechanism (path, header, or `schema_version`), chosen consistently per surface, with the old and new versions both fully implemented and both running indefinitely until retirement is safe.
- You cannot safely retire an old version without instrumentation showing who's still using it — build that visibility in from day one of any versioned contract.
- For consumer apps, "wait for everyone to update" is not a retirement plan — force it with an in-app version gate, or accept permanent dual-support.
- For B2B partners, deprecation can be a scheduled, contractual sunset date because there's a human on the other end to agree to it.
- Events fail silently more often than APIs do — a broken consumer schema often means a dead-letter queue nobody's watching, not a visible error.
- If you consume events or APIs from a partner you don't control, you're the "old client" from their perspective — build your own consumers as tolerant readers for the same reason you ask others to.
