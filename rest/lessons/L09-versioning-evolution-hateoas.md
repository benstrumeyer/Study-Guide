# Versioning, Evolution, and the Richardson Maturity Model

> **Evolvability is the senior skill**: Real APIs live for years and accumulate clients you can't redeploy — design for change from the start.

**Tier:** Expert  ·  **Lesson handle:** Pick a real breaking change, write the migration — classify it, choose a versioning strategy with rationale, write the deprecation plan. Then place an existing API on the Richardson Maturity Model and justify the level.

---

## Intuition

Imagine you published a city transit map. Millions of commuters have memorized the routes. Now the city decides to rename "Central Station" to "Union Square Hub" and split the Green Line into two branches. The commuters holding old maps are stranded — they show up at a platform that no longer exists.

An API is that transit map. Once clients are in production, they have memorized your resource paths, your field names, your status code semantics. Your job is to keep the map useful for new riders without stranding the ones already on the train.

The Richardson Maturity Model (RMM) is the complementary frame. It asks: how far down the REST path has this API actually gone? Leonard Richardson's 2008 model divides the journey into four levels (0–3), and it gives teams a shared vocabulary for honest conversations — "we're at Level 2, hypermedia is Level 3, here's what that would cost us." Neither level is automatically superior; the model is descriptive, not a report card.

Together, these two ideas — evolvability strategies and RMM — are what separate an API you can maintain for five years from one that collapses under the weight of its own clients.

---

## What's actually happening

### Breaking vs. non-breaking changes

The fundamental question is always: "If I deploy this change and a client does not update, does anything break?" If yes, it's breaking. If no, it's additive (non-breaking).

**Breaking changes** include:

- Removing a field from a response body
- Renaming a field (`user_name` → `username`)
- Changing the type of a field (`"status": "active"` → `"status": 1`)
- Changing a field from optional to required in a request body
- Removing an endpoint or HTTP method
- Changing the meaning of a status code or error shape
- Restricting previously-accepted input (tightening validation)
- Splitting a resource into two (e.g., `/orders` splits into `/orders` and `/shipments`)
- Changing authentication scheme

**Additive (non-breaking) changes** include:

- Adding a new optional field to a response body (clients must ignore unknown fields — this is called the robustness principle or Postel's Law)
- Adding a new optional query parameter
- Adding a new endpoint
- Adding a new HTTP method to an existing resource
- Adding a new enum value (with caveats — clients that switch exhaustively on enums will break)
- Relaxing validation (accepting more input than before)

The crucial nuance: clients that follow the robustness principle — "be conservative in what you send, liberal in what you accept" — make additive evolution safe. JSON clients should ignore unknown fields. If your clients are strongly-typed and error on unknown properties, adding a field becomes breaking too. This is why your SDKs and generated clients matter as much as your API contract itself.

### Versioning strategies

There are three main camps. Each trades off differently on discoverability, cacheability, client simplicity, and operational complexity.

#### URI versioning (`/v2/`)

```
GET /v1/users/42
GET /v2/users/42
```

The version is embedded in the path. This is by far the most common approach in practice and the most visible to developers.

**Pros:**
- Immediately obvious in logs, browser bars, curl commands, documentation
- Easy to route at the load balancer or API gateway level
- Old and new versions can coexist indefinitely on the same host
- Copy-pasteable URLs work as expected

**Cons:**
- Violates REST's principle that a URI identifies a resource — `/v1/users/42` and `/v2/users/42` are the same user, not different resources
- Clients must update base URLs, not just headers
- Tempts teams to version at the wrong granularity (everything moves to v2 even if only one endpoint changed)
- Can lead to version proliferation if you never sunset old versions

**When to use it:** Public APIs, developer-facing APIs, APIs where discoverability and simplicity for new integrators outweigh REST purity. Stripe, Twilio, and most large platform APIs use URI versioning. It wins on pragmatism.

#### Header / media-type versioning

```
GET /users/42
Accept: application/vnd.myapp.v2+json
```

Or using a custom header:

```
GET /users/42
API-Version: 2024-01-15
```

The URI stays stable; the version is negotiated via headers.

**Pros:**
- URIs identify resources without version noise — semantically cleaner
- Aligns with HTTP content negotiation machinery
- Date-based versioning (e.g., Stripe's `Stripe-Version: YYYY-MM-DD`) gives a finer-grained, audit-friendly change history
- Forces clients to explicitly request versions rather than inheriting them from URL copy-paste

**Cons:**
- Harder to test in a browser bar or share as a link
- Custom media types (`vnd.*`) are unfamiliar to most developers
- Caching becomes trickier — proxies must vary on the custom header (add `Vary: Accept` or `Vary: API-Version`)
- Routing logic moves into application code rather than the load balancer

**When to use it:** Internal APIs, APIs consumed by a sophisticated client team, teams that want strict RFC 7231 alignment, or when you need fine-grained versioning granularity (per-date rather than per-major-version).

#### "Version never" — additive evolution

The third strategy is to never version at all. Every change is additive. Old fields are deprecated in documentation but remain in responses. New fields appear alongside old ones during a transition window. Clients migrate at their own pace.

```json
// Both fields present during migration window
{
  "id": "ord_123",
  "customer_name": "Ada Lovelace",      // deprecated, will be removed 2026-01-01
  "customer": {                          // new structure
    "id": "cus_456",
    "full_name": "Ada Lovelace"
  }
}
```

**Pros:**
- No coordination cost for clients — they keep working until they choose to migrate
- No versioning infrastructure needed
- Forces disciplined, backward-compatible design

**Cons:**
- Requires discipline every single time — one slip and you break clients
- Response bodies accumulate cruft over time
- Eventually you do need to remove deprecated fields, which requires a deprecation-and-sunset cycle anyway
- Doesn't handle genuinely incompatible changes (you can't rename a field this way — you can only add the new name alongside the old)

**When to use it:** Teams with a very small number of clients they control, internal microservices, or as a complement to URI versioning (use v2 only for truly fundamental redesigns, use additive evolution for everything else).

### Deprecation and sunsetting

A version strategy is useless without a deprecation lifecycle. The pattern:

1. **Announce deprecation.** Communicate through the `Deprecation` response header (RFC 8594), changelog, developer portal, and direct emails to registered API consumers. Include a sunset date.

2. **Add the `Sunset` header** (RFC 8594) to responses from the deprecated endpoint:
   ```
   Deprecation: true
   Sunset: Sat, 01 Jan 2026 00:00:00 GMT
   Link: <https://api.example.com/v2/users>; rel="successor-version"
   ```

3. **Run both versions in parallel** for the migration window (typically 6–18 months for public APIs; shorter for internal).

4. **Monitor adoption.** Track traffic by version. Don't sunset while significant traffic remains.

5. **Communicate again** as the sunset date approaches — 90 days, 30 days, 7 days.

6. **Return 410 Gone** (not 404) from sunset endpoints. This signals intentional removal vs. a missing resource.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Deprecated: Announce, add Deprecation header
    Deprecated --> Deprecated: Run both versions in parallel, monitor adoption
    Deprecated --> Sunset: Sunset date reached
    Sunset --> [*]: Return 410 Gone
```

*The endpoint moves through exactly one state at a time, and the header changes are what tell clients which state it's in.*

### HATEOAS and hypermedia

HATEOAS stands for Hypermedia As The Engine Of Application State. It is the defining characteristic of Richardson Maturity Model Level 3 and the most misunderstood concept in REST.

The core idea: instead of clients hardcoding URLs and knowing which HTTP operations are valid at each state, the server tells them — through links embedded in responses.

Compare two versions of an order response.

**Level 2 (no hypermedia):**
```json
{
  "id": "ord_123",
  "status": "pending",
  "total_cents": 4999
}
```

The client has to know: "If status is pending, I can POST to /orders/123/cancel or POST to /orders/123/confirm." That knowledge is baked into the client. If you ever change those URLs or add a new state machine transition, every client breaks.

**Level 3 (HATEOAS):**
```json
{
  "id": "ord_123",
  "status": "pending",
  "total_cents": 4999,
  "_links": {
    "self": { "href": "/orders/ord_123" },
    "confirm": { "href": "/orders/ord_123/confirm", "method": "POST" },
    "cancel":  { "href": "/orders/ord_123/cancel",  "method": "POST" }
  }
}
```

Now the client discovers available transitions at runtime. If an order is already confirmed, the server simply omits the `confirm` link — no client-side guard needed. If you change `/orders/ord_123/cancel` to `/cancellations` as a top-level resource, the href changes in the response and clients follow it automatically.

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Note over Client,Server: Level 2 - no hypermedia
    Client->>Server: GET /orders/123
    Server-->>Client: pending order, no links
    Note over Client: Client already hardcodes that pending allows confirm or cancel

    Note over Client,Server: Level 3 - HATEOAS
    Client->>Server: GET /orders/123
    Server-->>Client: pending order, plus confirm and cancel links
    Client->>Server: POST the discovered cancel link
```

*In Level 2 the transition logic lives in the client's head, in Level 3 it lives in the response.*

Link relations standardize what links *mean*. IANA maintains a registry of standard link relations: `self`, `next`, `prev`, `first`, `last`, `related`, `describedby`, `successor-version`, and many others. You can also define your own using URIs as relation names.

Common hypermedia formats:
- **HAL** (Hypertext Application Language): `_links` and `_embedded` keys — the most widely adopted, minimal overhead
- **JSON:API**: opinionated, includes links, relationships, and included resources — verbose but comprehensive
- **Siren**: actions alongside links — good for form-like interactions
- **JSON-LD / Hydra**: semantic web approach — powerful but complex

In practice, most teams adopt HAL-style `_links` without the full spec formality. That's pragmatic Level 3.

### The Richardson Maturity Model

Leonard Richardson's model describes four levels of REST compliance. Roy Fielding's original REST dissertation describes the full architectural style; Richardson's model maps practical API designs to how close they get to it.

#### Level 0 — The Swamp of POX (Plain Old XML/JSON)

HTTP is used as a transport tunnel for a remote procedure call protocol. One endpoint, one verb (almost always POST), the operation name is in the body.

```
POST /api
{ "method": "getUser", "params": { "id": 42 } }
```

SOAP APIs and many early XML-RPC systems live here. The URL carries no semantic meaning. HTTP status codes are often ignored — everything returns 200, errors are in the body. Caching is impossible because you can't tell GET from POST at the HTTP layer.

#### Level 1 — Resources

Multiple URLs, each representing a distinct resource. But still only one HTTP method (typically POST for everything).

```
POST /users/42        { "action": "get" }
POST /users/42        { "action": "update", "name": "Ada" }
```

Progress: URIs now carry meaning. Regression: HTTP verbs still don't.

#### Level 2 — HTTP Verbs

The level where most "REST APIs" actually live. Multiple resources *and* correct use of HTTP verbs. GET is safe and idempotent, PUT/PATCH for updates, DELETE for deletion, correct status codes.

```
GET    /users/42          → 200
PUT    /users/42          → 200
DELETE /users/42          → 204
POST   /users             → 201 Location: /users/43
GET    /nonexistent       → 404
```

You get caching (GET responses can be cached), meaningful retries (idempotent methods can be safely retried), and standard tooling that understands HTTP semantics. This is where the benefits of HTTP start materializing. Most modern REST APIs stop here.

#### Level 3 — Hypermedia Controls

Level 2 plus HATEOAS. Responses include links that drive client navigation and surface available state transitions. Clients discover the API at runtime rather than hardcoding knowledge of it.

This is what Roy Fielding says REST *actually* requires. Most APIs marketed as RESTful are Level 2. That's not necessarily wrong — Level 3 has real costs (response size, client complexity, caching implications of dynamic links) — but it's worth being honest about where you are.

The RMM is a descriptive tool, not a goal. "We should be Level 3" is not automatically a good argument. The question is: what client coupling problems do we have, and would hypermedia links solve them at acceptable cost?

```mermaid
flowchart TD
    L0["Level 0<br/>Swamp of POX<br/>one endpoint, one verb"] --> L1["Level 1<br/>Resources<br/>distinct URLs"]
    L1 --> L2["Level 2<br/>HTTP Verbs<br/>correct verbs and status codes"]
    L2 --> L3["Level 3<br/>Hypermedia Controls<br/>links surface valid transitions"]
```

*Each level is a superset of the one before it — Level 2 still needs distinct resource URLs, Level 3 still needs correct verbs.*

---

## The workflow (copy this)

This lesson has two deliverables. Work through them in order.

### Part A: Write a breaking-change migration

**Step 1 — Identify the breaking change.**

Pick a concrete field rename, resource split, or type change from an API you're familiar with (or use the worked example below). Write down exactly what is changing and why — the business reason matters because it affects how long you can delay sunsetting.

**Step 2 — Classify the change.**

Ask: "If a client sends the old request / reads the old response and I deploy this change, what breaks?" Enumerate every breakage. Then ask: "Is there any additive path to this change, or is a version boundary unavoidable?"

**Step 3 — Choose a versioning strategy and justify it.**

Consider:
- How many external clients do you have?
- Do you control the clients?
- Is this a one-time large redesign or a routine incremental change?
- What is your team's operational capacity to run parallel versions?

Write down your strategy choice and one paragraph of rationale.

**Step 4 — Design the migration path.**

Sketch the parallel-field approach if doing additive evolution, or the v2 endpoint design if doing URI versioning. Write the actual JSON diff — what does the old response look like, what does the new one look like?

**Step 5 — Write the deprecation plan.**

Include: announcement date, migration window duration, sunset date, how you'll signal deprecation in responses (headers), what you return after sunset (410), and what triggers you'll monitor.

### Part B: RMM audit of an existing API

**Step 1 — Pick an API you've built or worked with.**

It can be a side project, a work project, or a public API you've consumed. You just need to know its actual behavior.

**Step 2 — Audit against each RMM level.**

For Level 0→1: Do URIs represent distinct resources, or is there one monolith endpoint?
For Level 1→2: Are HTTP verbs used semantically? Are status codes meaningful (not everything 200)?
For Level 2→3: Are there links in responses? Do responses surface available transitions?

**Step 3 — Assign a level and write the justification.**

"This API is at Level 2 because..." is the deliverable. If it's between levels, say so: "Mostly Level 2 but violates it by returning 200 for errors."

**Step 4 — Identify the highest-value next step.**

What single change would move the API closest to the next level? Is it worth doing? State whether you'd actually pursue it and why.

---

## Produce the artifact

### Worked example: splitting `name` into `first_name` + `last_name`

**The change:** The `/v1/users/{id}` endpoint returns `"name": "Ada Lovelace"` as a single string. The product team needs `first_name` and `last_name` as separate fields for a new localization feature.

**Step 1 — Classification:**

This is a breaking change. Existing clients that read `name` will find the field absent if we remove it. Clients that send `name` in POST/PUT bodies will fail validation if we make `first_name` and `last_name` required. However, it has an additive migration path: we can add the new fields *alongside* the old one during a transition window.

**Step 2 — Strategy choice: Additive evolution with eventual field removal.**

Rationale: We have roughly 40 clients, 12 of which are internal and 28 of which are external partners. The change is isolated to one resource. A full URI version bump (v2) would require every client to update their base URL and retest their full integration, which is disproportionate to the scope of this change. Instead, we will use additive evolution: add `first_name` and `last_name` alongside `name` for 12 months, then remove `name` with a 90-day notice period. The removal of `name` will then require a coordinated deprecation announcement.

**Step 3 — Migration path:**

Phase 1 (deploy immediately — no client changes needed):
```json
{
  "id": "usr_42",
  "name": "Ada Lovelace",
  "first_name": "Ada",
  "last_name": "Lovelace",
  "email": "ada@example.com"
}
```

Phase 2 (after migration window — `name` removed):
```json
{
  "id": "usr_42",
  "first_name": "Ada",
  "last_name": "Lovelace",
  "email": "ada@example.com"
}
```

For request bodies (POST /users, PUT /users/{id}), both forms accepted during migration window:
```json
// Old form (still accepted during migration)
{ "name": "Ada Lovelace", "email": "ada@example.com" }

// New form (preferred)
{ "first_name": "Ada", "last_name": "Lovelace", "email": "ada@example.com" }
```

Server normalization logic during migration: if `name` is sent and `first_name`/`last_name` are absent, split on the first space. Document this fallback behavior and its known limitations (two-word names only).

**Step 4 — Deprecation plan:**

```
Deprecation headers on all user responses starting Phase 1:
  Deprecation: true
  Sunset: Tue, 01 Sep 2026 00:00:00 GMT
  Link: <https://docs.api.example.com/migration/name-split>; rel="deprecation"

Timeline:
  2025-09-01  Phase 1 deployed. Both fields present. Deprecation headers active.
              Developer portal updated. Email sent to all registered API consumers.
              Changelog entry published.
  2026-06-01  90-day notice email to all consumers with remaining `name` traffic
              (identified via analytics).
  2026-08-01  30-day notice. Traffic dashboard shared with affected teams.
  2026-09-01  Sunset. `name` removed from responses.
              `name` in request bodies returns 422 with message:
              "The 'name' field was removed on 2026-09-01. Use 'first_name' and
               'last_name'. See https://docs.api.example.com/migration/name-split"
              Endpoint itself returns 200 (the resource is alive; only the field is gone).
```

### Worked example: RMM audit of a typical order management API

**The API:** An order management API for a small e-commerce platform with endpoints for orders, products, and customers.

**Level 0 → 1 check:**
- Orders: `GET /orders`, `GET /orders/{id}`, `POST /orders` — distinct resources. Pass.
- Products: `GET /products`, `POST /products` — distinct. Pass.
- No single monolith endpoint. **Clears Level 1.**

**Level 1 → 2 check:**
- `GET /orders` — 200 on success, 400 on bad filter param. Good.
- `DELETE /orders/{id}` — implemented. Good.
- `PUT /orders/{id}` — replaces order. Good.
- `POST /orders` — returns 201 with `Location` header. Good.
- `GET /orders/nonexistent` — returns... 200 with `{"error": "not found"}`. **Fail.** This should be 404.
- Cancel action: `POST /orders/{id}` with body `{"action": "cancel"}`. **Fail.** This is a Level 1 pattern hiding inside what is otherwise a Level 2 API. Should be `POST /orders/{id}/cancellations` or `PATCH /orders/{id}` with `{"status": "cancelled"}`.

**Level 2 → 3 check:**
- No `_links` in any response.
- No `Link` response headers.
- Client must know that a `pending` order can be cancelled but a `shipped` order cannot — this guard is in the client code, not surfaced by the server. **Does not clear Level 2.**

**Verdict: Level 2 with two violations.**

1. Error responses return 200 instead of 4xx — easy fix, high value for caching and tooling.
2. Cancel action uses body-encoded verb instead of a distinct resource or PATCH — breaks idempotency guarantees.

**Highest-value next step:** Fix the 200-for-errors pattern first. It costs almost nothing, it fixes every HTTP cache and monitoring tool that looks at status codes, and it's a correctness issue not a style issue. The Level 3 HATEOAS work is appealing but expensive — defer it unless client coupling is causing real maintenance pain.

---

## Pitfalls

**Pitfall 1: Treating "we've never broken clients" as "our changes are always non-breaking."**

Teams often add an enum value to a status field and call it additive. Clients that use exhaustive switch statements (common in typed languages) will throw on an unknown value. Document your enum extensibility policy explicitly: "clients MUST treat unknown enum values as a forward-compatibility signal and handle them gracefully (e.g., treat as 'unknown')."

**Fix:** State your extensibility contract in your API docs. Consider adding an explicit `unknown` or `other` value to every enum and documenting that new values may appear. Add a note in generated SDK docs.

---

**Pitfall 2: URI versioning the entire API when only one endpoint changed.**

When teams version at the API level, every client has to retest everything — even the 95% of endpoints that didn't change. This creates an enormous adoption tax.

**Fix:** Consider resource-level versioning if your framework supports it, or design v2 to include only the changed resources and redirect unchanged ones. Better: use additive evolution for incremental changes and reserve major version bumps for fundamental redesigns.

---

**Pitfall 3: Sunsetting without monitoring actual usage.**

Setting a sunset date and then discovering, on that date, that three critical partners are still using the old version is a very bad day.

**Fix:** Before sunsetting, pull traffic analytics by version and by client (use API key or OAuth client_id). Identify the long tail. Reach out to them directly. Do not sunset until traffic is negligible or you've gotten explicit sign-off from identified holdouts.

---

**Pitfall 4: Conflating RMM level with REST quality.**

Teams sometimes pursue Level 3 as a prestige goal. Hypermedia links have real costs: larger payloads, more server computation to assemble them, more client code to follow them, and cache invalidation complexity when link hrefs are dynamic.

**Fix:** Ask the concrete question: "What client coupling problems would HATEOAS solve for us?" If the answer is "none that are causing pain," stay at Level 2. The RMM describes what you have, not what you must aspire to.

---

**Pitfall 5: Forgetting that the `Vary` header is required when using header-based versioning.**

If you version via `Accept` or a custom header, and a CDN or proxy is in front of your API, the proxy will serve the cached v1 response to a v2 client unless you tell it to vary its cache key on that header.

**Fix:**
```
Vary: Accept
# or
Vary: API-Version
```
Include this on every response when using header-based versioning. Verify your CDN honors `Vary` — not all do.

---

**Pitfall 6: 404 instead of 410 on sunset endpoints.**

Returning 404 after sunsetting tells clients "this resource doesn't exist at this URL" — which might mean a typo. 410 Gone says "this resource existed here and was intentionally removed." The semantic difference matters for monitoring and client diagnostics.

**Fix:** Return `410 Gone` with a body that explains where the replacement lives.

```json
HTTP/1.1 410 Gone
Content-Type: application/json

{
  "error": "gone",
  "message": "This endpoint was removed on 2026-09-01.",
  "migration_guide": "https://docs.api.example.com/migration/name-split",
  "successor": "/v2/users"
}
```

---

**Pitfall 7: HATEOAS links that are never actually followed by any client.**

Teams implement `_links` in responses but never build client tooling to use them. The links become documentation that drifts out of sync, carrying the costs of hypermedia with none of the benefits.

**Fix:** Either build the client to follow links and remove hardcoded URLs, or don't implement HATEOAS. A Level 2 API maintained honestly is better than a Level 3 API with vestigial links nobody follows.

---

## Terms used

**Breaking change** — A change to an API that causes existing clients (without modification) to fail, return incorrect results, or behave differently than before.

**Additive change (non-breaking)** — A change that adds new fields, endpoints, or parameters without altering existing behavior. Safe under the robustness principle.

**Robustness principle (Postel's Law)** — "Be conservative in what you send, liberal in what you accept." In REST, clients should ignore unknown response fields; servers should accept reasonable variants of expected input.

**URI versioning** — Embedding the API version in the path: `/v1/resource`, `/v2/resource`.

**Header versioning** — Expressing the API version in a request header (`Accept: application/vnd.api.v2+json` or `API-Version: 2024-01-15`) while keeping URIs stable.

**Additive evolution** — A versioning strategy that avoids version bumps entirely by making only backward-compatible changes over time.

**Deprecation** — The public announcement that a field, endpoint, or version will be removed at a future date, with a migration path provided.

**Sunset** — The date on which a deprecated feature is actually removed. Communicated via the RFC 8594 `Sunset` response header.

**`Sunset` header** — An HTTP response header (RFC 8594) that signals when a deprecated resource will cease to exist: `Sunset: Sat, 01 Jan 2026 00:00:00 GMT`.

**`Deprecation` header** — An HTTP response header (RFC 8594) that signals a resource is deprecated: `Deprecation: true` or a date string.

**410 Gone** — HTTP status indicating a resource was intentionally and permanently removed (as opposed to 404 Not Found, which may be transient).

**HATEOAS** — Hypermedia As The Engine Of Application State. A REST constraint in which the server embeds links in responses to surface available transitions, reducing client coupling to hardcoded URLs and operation knowledge.

**Hypermedia** — Media type content that contains links to other resources or actions. HTML with `<a href>` tags is the original example; JSON hypermedia uses `_links` or similar.

**Link relation** — The semantic meaning of a hypermedia link (e.g., `self`, `next`, `cancel`, `successor-version`). Standardized relations are in the IANA Link Relations registry.

**HAL** — Hypertext Application Language. A minimal JSON hypermedia format using `_links` for links and `_embedded` for inline related resources.

**Richardson Maturity Model (RMM)** — A four-level model (0–3) describing how fully an API exploits HTTP's architecture: Level 0 (single endpoint), Level 1 (resources), Level 2 (HTTP verbs and status codes), Level 3 (hypermedia controls).

**Level 0** — HTTP as a tunnel for RPC. One endpoint, one verb, operation in the body.

**Level 1** — Multiple resources (distinct URLs), but verbs still not semantically used.

**Level 2** — Resources plus correct use of HTTP verbs and status codes. Where most "REST APIs" live.

**Level 3** — Level 2 plus HATEOAS: links embedded in responses drive client navigation and surface state transitions.

**`Vary` header** — An HTTP response header that tells caches which request headers must match for a cached response to be reused. Critical for header-based versioning.

**Enum extensibility** — The API contract guarantee (or lack thereof) about whether new enum values may appear in future responses. Clients that handle unknown enum values gracefully enable additive evolution of enumerations.

---

## Going deeper

**The Deprecation and Sunset headers:** Read RFC 8594 directly — it's short and precise, and the exact header format matters. Many API gateways (Kong, AWS API Gateway, Apigee) have built-in support for injecting these headers at the gateway layer without touching application code.

**HAL specification:** The HAL spec at stateless.co is minimal and worth reading in full. The HAL Browser and related tooling can make Level 3 APIs self-navigable in a browser — a compelling demo for stakeholders.

**Semantic versioning for APIs:** The semver.org spec was written for libraries, but the breaking/non-breaking distinction maps directly. Reading it clarifies the vocabulary even if your API uses date-based versioning.

**Stripe's versioning model:** Stripe's engineering blog has detailed posts on how they manage hundreds of API versions with a single codebase. Their date-based versioning with per-account pinned versions is one of the most sophisticated real-world implementations.

**Roy Fielding's dissertation, Chapter 5:** The source of REST. Chapter 5 is where HATEOAS and the uniform interface constraints live. It's academic but readable, and it will recalibrate your sense of what "REST" actually means vs. what the industry calls "REST."

**Next rung (L10):** L10 covers OpenAPI, API governance, and knowing when REST is the wrong tool entirely — including when GraphQL or gRPC would serve your clients better. The bridge from this rung: once you can articulate what level your API is at and what your versioning strategy costs, you're ready to put that in a machine-readable contract (OpenAPI) and defend the paradigm choice in a design review.
