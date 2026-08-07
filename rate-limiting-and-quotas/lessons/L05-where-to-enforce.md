# Where to Enforce: Edge, Gateway, App
> Cheap abuse should die as far from the database as possible — layer limits across the edge, the gateway, and the application instead of picking one spot.

**Tier:** 5/10 - The Enforcement Point | **Lesson handle:** `where-to-enforce`

## Intuition

Imagine a nightclub with a flood of people trying to get in at once. You don't handle that flood at the bar. You handle it at the front door, with a bouncer who can turn people away before they ever touch the coat check, the seating host, or the bartender. Each layer inside the club exists to do more refined, more expensive work — but only for people who already deserve to be there.

Rate limiting works the same way. A request that gets rejected costs the system something to reject — CPU cycles, a network round trip, a line in a log. The question "where do I enforce the limit?" is really the question "how cheaply can I reject this, and how much do I need to know about the requester before I can reject it correctly?" The earlier you can turn a request away, the less it costs you — but the earlier layers also know the least about who's asking and why. That tension is the whole lesson.

## What's actually happening

By Lesson 4 you already know *what* to key a limit on — IP, user, API key, tenant. This lesson is about *where in the request's journey* you check that key against its limit. A single HTTP request to a modern API typically passes through several distinct pieces of infrastructure before it reaches the code that actually does the work:

1. **The edge / CDN** — the outermost layer, often geographically distributed, that terminates the connection closest to the client.
2. **The API gateway** — a layer that sits in front of your application services, usually inside your own infrastructure (or a managed service you control), responsible for routing, auth, and cross-cutting policy.
3. **The application** — your actual service code, which knows business logic, has access to the database, and understands what a given request *means*.

Each of these layers can enforce a rate limit, and each one trades cheapness for context in a different way.

**The edge** is the cheapest place to reject a request and the dumbest place to make a decision. At the edge you typically only know the client's IP address, maybe a TLS fingerprint, maybe some coarse geographic data, and the raw request rate. You do *not* reliably know who the user is — auth hasn't happened yet, or the edge doesn't want to pay the cost of validating a token for every packet. So edge limiting is necessarily blunt: "this IP is sending 500 requests per second, that's not a human, block it." It's built for volumetric abuse — scrapers, botnets, L7 DDoS — not for enforcing "this customer's plan allows 1,000 requests per day." The edge is also often shared infrastructure (a CDN provider's global network), so the limiter here is usually approximate by nature — it doesn't have a single global view of every counter, and it doesn't need one. Its job is triage, not precision.

**The gateway** sits closer to home. This is where you've usually already authenticated the request, or at least parsed an API key, so you can enforce limits keyed on *identity* rather than just IP: per-user, per-API-key, per-tenant. This is also the natural home for **quota** enforcement — "this plan gets 10,000 calls a month" — because the gateway is a single chokepoint that every request for your API passes through, making it easy to maintain one consistent view of usage. The gateway is more expensive to run than the edge (it's doing real auth and lookup work) but far cheaper than letting the request reach application code, spin up a request handler, and touch a database connection pool.

**The application** is the most expensive and most informed layer. Only here do you actually know business-specific facts: this endpoint is a heavy report-generation call that costs 50x a simple GET; this specific action is only allowed 3 times per day regardless of the caller's general quota; this request, even though the caller has quota left, would push a shared resource over capacity right now. Application-level limiting is where you enforce rules that are impossible to express generically — they require knowing what the code *does*, not just who's calling it. It's also your last line of defense: if the edge and gateway have holes (a bug, a misconfigured key, a bypass), the application layer is what stands between an abusive request and your database.

The core idea that ties this together: **route-and-reject cheaply first, refine expensively only for what survives.** You don't want every layer enforcing the same limit redundantly — that's wasted design effort and confusing to reason about. You want each layer catching a different *class* of problem, sized to what that layer can see and afford.

```mermaid
flowchart TD
    A[Incoming request] --> B{Edge / CDN<br/>IP-based volumetric check}
    B -- over threshold --> R1[429 rejected<br/>cheapest, no auth done]
    B -- under threshold --> C{API Gateway<br/>identity + quota check}
    C -- quota exceeded --> R2[429 rejected<br/>auth done, DB not touched]
    C -- within quota --> D{Application<br/>business-rule check}
    D -- rule violated --> R3[429 or 403<br/>most expensive rejection]
    D -- allowed --> E[Request served]
```
**Takeaway: each layer rejects what it's cheaply able to recognize, so only requests that pass every cheap check ever reach the expensive one.**

> **Common misconception:** "We have a rate limiter at the gateway, so we don't need one in the app." Gateway limiting protects your infrastructure and enforces plan-level quotas, but it can't know that *this specific endpoint* is disproportionately expensive, or that *this specific action* has a business rule independent of the caller's general quota (e.g., "max 3 password resets per account per hour" applies even to an admin key with huge general quota). Skipping the app layer means those rules simply don't exist.

## The workflow (copy this)

A practical process for deciding what goes where, applied to a new API or a new endpoint:

1. **List your threat/purpose categories first, not your layers.** For each one, ask: is this about protecting infrastructure from volume, enforcing a business entitlement, or enforcing a domain-specific rule? Volumetric abuse → edge. Plan entitlements → gateway. Domain rules → application.
2. **Push each category to the cheapest layer that has enough information to enforce it correctly.** If a layer doesn't have the identity or context to make the check meaningful, it doesn't belong there — a "per-user" limit can't live at the edge if the edge never sees a user.
3. **Accept redundancy at the boundaries, not everywhere.** It's fine — good, even — for the gateway to also apply a coarse per-IP ceiling as a backstop even though the edge already does volumetric filtering, in case the edge is bypassed or misconfigured. It's not fine to reimplement the same quota check in five different services.
4. **Make sure a rejection at any layer looks the same to the client.** Regardless of which layer said no, the client should get a consistent 429 with the headers your protocol design calls for (covered in Lesson 6) — the caller shouldn't need to know your internal topology to understand "I got rate limited."
5. **Decide what state each layer needs, and whether it can be local or must be shared.** Edge nodes are usually fine with local, approximate counters (the whole point is they're distributed and don't want a central bottleneck). Gateway-level quota enforcement usually needs a shared view (Redis or similar) because you need one true count across however many gateway instances are running — this is a preview of Lesson 8's shared-counter problem, and it's the direct consequence of the enforcement-point decision you make here.
6. **Log and expose rejections per layer.** You want to be able to tell, later, "60% of our rejected traffic never got past the edge, 30% failed quota at the gateway, 10% hit an app-level business rule" — that breakdown tells you whether your layering is doing its job.

## Produce the artifact

Take a real (or realistic) API you're familiar with — pick 3-4 of its endpoints, including at least one cheap read and one expensive write/report-style endpoint. For each endpoint, fill out a table like this:

| Endpoint | Edge check | Gateway check | Application check |
|---|---|---|---|
| `GET /v1/status` | IP volumetric cap | per-key quota (light) | none — trivial to serve |
| `POST /v1/reports/generate` | IP volumetric cap | per-key quota | per-account concurrency cap (e.g. 1 report generating at a time), keyed on account id |
| `POST /v1/auth/password-reset` | IP volumetric cap | per-key quota (if key-based) | per-account limit (e.g. 3/hour) independent of any API key quota |

Then write two or three sentences for each row explaining *why* that check belongs at that layer — specifically, what information that layer has that makes the check meaningful there, and what would break if you moved the check one layer up (too coarse) or one layer down (too expensive/too late). If you can't justify a row with "this layer is the cheapest place that has enough context to make this decision correctly," redo it.

## Pitfalls

- **Treating the gateway as the only layer.** It's tempting to put all rate limiting in one place because it's the one component that's obviously "supposed to" do policy. But a gateway-only design means every DDoS-style flood still costs you a full auth lookup before rejection, and it means expensive-endpoint-specific rules either get crammed awkwardly into the gateway's generic config or don't exist.
- **Treating the application as the only layer.** The inverse mistake: "we'll just check limits in code, it's simpler." This means every abusive request pays the full cost of reaching your application servers and touching your database connection pool before being told no — exactly the cost you were trying to avoid.
- **Duplicating identical limits at every layer "to be safe."** This doesn't add safety, it adds maintenance burden and a debugging nightmare when the three layers disagree about what the limit even is. Redundancy should be deliberate (a backstop) not accidental (nobody decided who owns this rule).
- **Forgetting that layers may not agree on identity.** The edge might only know an IP; the gateway knows a user; the app might additionally know an *account* that the user belongs to. A limit meant to apply "per tenant" enforced accidentally at the wrong layer using the wrong identity concept will silently do something different than intended — e.g., limiting per individual user when the business rule was meant to be shared across a whole team.
- **Assuming the edge is "your" infrastructure.** If you're using a third-party CDN, its rate-limiting knobs are whatever it exposes — you may not get a shared, precise counter, and you may not get fine-grained keys. Design edge-layer rules to fit what the platform actually offers, not what you'd build if you owned it.
- **No visibility into which layer is rejecting.** If you can't tell whether your 429s are coming from the edge, gateway, or app, you can't tell whether your layering is actually working or whether one layer is silently doing all the work while the others sit idle.

## Terms used

- **Edge / CDN** — the outermost network layer, often globally distributed, that terminates client connections closest to the requester; typically only sees IP-level and connection-level signals.
- **API gateway** — an internal chokepoint in front of your application services responsible for routing, authentication, and cross-cutting policies like quota enforcement.
- **Volumetric abuse** — high-volume traffic (scraping, botnets, floods) aimed at overwhelming infrastructure rather than exploiting a specific business rule.
- **Chokepoint** — a single point every relevant request must pass through, making it a natural place to maintain one consistent view of state (like a quota counter).
- **Backstop** — a deliberately redundant check at a later layer, meant to catch what an earlier layer missed or had bypassed, not to duplicate work needlessly.

## Going deeper

- Compare this lesson's layering against Lesson 4's keys: notice that "what you key on" and "where you enforce" are two separate axes — an edge layer *can't* key on user identity even if you wanted it to, which is itself a reason certain keys belong at certain layers.
- Look at how your own infrastructure (or a platform you use) documents its rate-limiting knobs at the CDN/edge level versus what a typical API gateway product (open-source or managed) exposes — compare the granularity of keys and rules each one actually supports.
- Read ahead to Lesson 8 (Distributed Rate Limiting) with this lesson's "local vs shared state" point in mind — the enforcement-point decision you make here is what determines whether you even need a shared counter at all.

## Check yourself

<details>
<summary>1. Why is edge-layer rate limiting typically "blunt" — keyed on IP rather than user or tenant?</summary>

Answers

Because the edge terminates the connection before, or without cheaply doing, authentication — it usually doesn't have a validated user or tenant identity to key on, only network-level signals like IP. It's built for triage against high-volume, low-context abuse, not fine-grained business rules.
</details>

<details>
<summary>2. Give an example of a rule that can only correctly live at the application layer, and explain why the gateway can't enforce it.</summary>

Answers

Example: "max 3 password-reset attempts per account per hour," enforced independent of the caller's general API quota. The gateway typically enforces quota based on API key or user identity against a generic per-plan allowance; it doesn't know this specific action has its own narrower, business-specific rule distinct from general usage. Only application code that understands "this is a password reset, and password resets have their own limit regardless of remaining quota" can enforce it correctly.
</details>

<details>
<summary>3. Why is it reasonable for the gateway to enforce a coarse per-IP cap even though the edge already does volumetric filtering?</summary>

Answers

Because it's a deliberate backstop, not accidental duplication — if the edge is bypassed, misconfigured, or (in the case of a third-party CDN) simply doesn't offer precise enough controls, the gateway's coarse check catches what leaked through, at a cost that's still far cheaper than letting a flood reach application code and the database.
</details>

<details>
<summary>4. What breaks if you push a per-tenant quota check down to the edge layer?</summary>

Answers

The edge generally doesn't have a notion of "tenant" — it doesn't see authenticated identity, only network-level signals like IP. A limit meant to be "per tenant" enforced using IP as a proxy will behave incorrectly: multiple tenants behind the same IP (e.g., a shared NAT or corporate network) get lumped together, and a single tenant using multiple IPs evades the intended limit entirely.
</details>

<details>
<summary>5. What's the practical benefit of logging *which layer* rejected a request, separate from just logging the rejection itself?</summary>

Answers

It tells you whether your layering strategy is actually doing its job — e.g., seeing that most rejections happen at the edge confirms volumetric abuse is being caught cheaply, while a spike in application-layer rejections might mean a business rule is misconfigured or that abuse is slipping past earlier layers undetected. Without per-layer visibility you can't tell whether one layer is silently doing all the work while others sit idle.
</details>

## TL;DR

- Each layer trades cheapness for context: the edge is cheap to reject at but knows almost nothing about identity; the application knows everything but is the most expensive place to reject.
- Route requests so the earliest layer that has *enough information to decide correctly* handles that category of check — volumetric abuse at the edge, plan entitlements/quota at the gateway, business-specific rules at the application.
- The edge typically only sees IP/network signals — it can't key on user or tenant identity because auth hasn't happened yet (or is deliberately skipped there for cost reasons).
- The gateway is the natural chokepoint for quota enforcement because every request for your API passes through it, giving you one consistent place to track usage.
- The application is your last line of defense and the only layer that can enforce rules requiring business context — but it's also the most expensive place to reject a bad request.
- Redundancy across layers is fine when it's a deliberate backstop (e.g., a coarse gateway-level IP cap behind edge filtering) — it's a problem when it's accidental duplication nobody owns.
- Rejections should look consistent to the client regardless of which layer produced them.
- Local, approximate counters suit distributed edge nodes; shared, precise counters (e.g., Redis) suit gateway-level quota enforcement — this choice is a direct consequence of where you enforce, and sets up Lesson 8.
- Track which layer is producing your 429s — it's the feedback signal that tells you whether your layering is actually working.
