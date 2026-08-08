# L09 — Edge-Cache Topology & Cross-Layer Purge

> **Caching is a chain of layers, not a single toggle**: designing the chain — who owns which response, how TTLs nest, and how a purge signal propagates — is principal-level infrastructure work that touches latency, cost, correctness, and security all at once.

**Tier:** Expert  ·  **Lesson handle:** An edge-topology design doc: a layered diagram (edge → shield → origin) with each layer's owned response classes and TTLs, a defined cache-key with normalization rules and a note on what's deliberately excluded, and a purge playbook distinguishing edge-only from full-chain invalidation with cost implications.

---

## Intuition

Picture a large hospital with one central warehouse and dozens of patient wards.

The **central warehouse** is your origin server. It holds every SKU in authoritative quantity. It's expensive to run, far from every ward, and its staff are specialists — you don't send a nurse down there every time a patient needs a bandage.

Each floor has a **floor supply room** — stocked from the warehouse, shared by all the wards on that floor. A floor supply room can serve most requests without a warehouse trip. There's one per floor, not one per ward, so it stays well-stocked relative to its size. This is your **origin shield**: a shared, mid-tier cache that sits between the outer edge and the origin, backing many edge nodes at once.

Each **nurse-station cart** is an edge node — a cache server in a specific city or region. Nurses grab supplies from the cart constantly. The cart gets restocked from the floor supply room, not directly from the warehouse. When the cart runs dry it doesn't trigger a warehouse run; it triggers a floor-room run. The warehouse only gets involved if the floor room is also dry.

Now imagine there's a product recall. The hospital's safety officer sends a bulletin: "All unused units of this IV bag must be disposed of immediately." There are two operational options:

1. **Evacuate just the ward carts.** Floor supply rooms still have stock. As soon as the carts are empty, nurses start pulling from the floor room, which fills carts at near-instant speed. The warehouse is never touched. If the recalled item turns out to only matter at the patient-contact point, this is sufficient and far cheaper.

2. **Evacuate everything** — carts, floor rooms, the warehouse's outbound staging area. Every ward is now starved. The first nurse to request the item walks down to the warehouse herself. Every subsequent nurse either queues behind her or makes the same trip. Origin load spikes, latency spikes, and the hospital runs on reduced capacity until the floor rooms and carts refill.

This is the exact tradeoff at the heart of cross-layer cache purge. Neither choice is universally correct; the right one depends on how wrong it is for a downstream node to serve the old copy while the upstream is being refilled.

---

## What's actually happening

### The three-layer topology

A mature edge caching architecture has three distinct tiers, each with a different role, cost profile, and geographic spread.

**Edge nodes** are the outermost layer. They're geographically distributed — typically dozens to hundreds of Points of Presence (PoPs) around the world. An edge node in Frankfurt serves European users; one in São Paulo serves South American users. Each node holds a subset of the hot content for its region. Because edge nodes are numerous and independent, their combined storage footprint is large, but any single node's hot set is relatively small. Edge nodes are optimized for low-latency delivery to end users. A cache miss at an edge node does not go directly to your origin — it goes to the origin shield.

**The origin shield** (sometimes called a "shield PoP" or "mid-tier cache") is a small number of nodes — often just one or two per major region — that sit between the edge tier and your origin. The shield's job is to collapse the miss traffic from many edge nodes into a much smaller stream that reaches the origin. If you have 80 edge nodes globally and they all miss on the same key at the same time, without a shield all 80 requests hit your origin simultaneously. With a shield, those 80 requests hit the shield; the shield makes at most one or two requests to the origin. The shield stays warmer than any individual edge node because it aggregates misses from all its backing edge nodes, so its effective hit rate is high even when edge hit rates are moderate.

**The origin** is your application server or object store — the authoritative source of truth. It is the most expensive tier to hit per-request. It has no knowledge of what's happening in the cache layers above it; it just responds to the requests it receives.

This topology is not merely additive performance — it is an architectural decision about where truth lives and how load is absorbed. An edge node failing or going cold should not be an origin event. The shield absorbs it. An entire region losing its edge PoPs should not crater your origin. The shield absorbs that too.

### Which layer owns which response class

Not all content belongs in all layers. Deciding ownership is a design decision, not a CDN default to accept blindly.

**Fully public, long-lived content** — static assets with content-hashed filenames, images, downloadable artifacts — belongs in all three layers with long TTLs. These can live at the edge for hours or days without any correctness risk. A content-hashed filename is a natural cache key with infinite TTL; the filename changes when the content changes, so staleness is impossible by construction.

**Semi-dynamic public content** — homepage HTML, API responses for public data feeds, product listing pages — should live at the shield and probably at the edge, but with shorter TTLs calibrated to how often the underlying data changes and how stale you're willing to tolerate. Edge TTLs here might be thirty seconds to a few minutes; shield TTLs might be several minutes to an hour, since the shield is refilling from the origin directly and can tolerate a bit more round-trip.

**Private or personalized content** — logged-in user dashboards, authenticated API responses, anything shaped by user identity or session state — must be treated carefully. If it enters a shared edge cache on a key that doesn't isolate it per user, a different user can receive it. This is a cross-user leak and it is a security incident. Personalized content either stays out of shared caches entirely (use `Cache-Control: private`), lives only in a user-specific key (which defeats most of the hit rate benefit), or is assembled at the edge via partial personalization patterns where the personalized fragment comes from origin uncached and is stitched onto a cached shell.

**Non-cacheable content** — payment flows, write endpoints, real-time feeds — does not belong in any cache. Make this explicit in your TTL and ownership design rather than relying on the CDN's default behavior.

### Per-layer TTL design

Each layer has its own TTL, and they should be different by design.

The TTL at the edge is typically shorter than the TTL at the shield. The reasoning: the edge TTL controls how stale edge-served content can become before the edge reaches up to refill. The shield TTL controls how stale the shield's copy can become before it reaches down to origin to refill. Because the shield is one hop from origin and has a direct, low-latency connection, a shield TTL that's somewhat longer than the edge TTL does not add meaningful risk — the shield can revalidate quickly. The edge, on the other hand, serves end users directly, so staleness there has user-visible impact.

A common pattern: edge TTL of sixty seconds, shield TTL of five minutes, origin generates the response on demand. In this regime, an edge miss hits the shield, which responds if it has a fresh copy (most of the time), and the origin sees traffic primarily when the shield's copy has also expired. A purge of the shield copy triggers origin traffic proportional to how many edge nodes subsequently miss and ask the shield.

Stale-while-revalidate (from Rung 4) applies at every layer independently. An edge node with a stale-while-revalidate window can serve the stale copy to the end user while it asynchronously fetches from the shield. This decouples user latency from shield revalidation latency entirely.

### Cross-layer purge: edge-only vs full-chain

Purge is not a single operation. It is a spectrum of operations with very different cost and correctness profiles.

**Edge-only purge** removes the cached copy from edge nodes — all of them, or a subset — but leaves the shield warm. The consequence: the next request to each edge node for that key goes to the shield, which responds from its own cached copy (if it has one and it's within the shield TTL). The origin sees essentially zero additional load. This operation is fast to propagate — edge nodes are the outermost layer, so the signal doesn't have to travel far — and cheap to recover from, because the shield immediately backs the edge.

Edge-only purge is correct when the shield's copy is also stale or wrong — in which case edge-only purge produces a brief period where the shield's copy gets served to users who were being served the edge copy a moment ago. If the shield's copy is just as wrong as the edge's copy, an edge-only purge achieves nothing. You must understand which layer is the source of the wrong content.

**Full-chain purge** removes the copy from both edge nodes and the shield (and possibly signals the origin to invalidate any buffer-layer caching at that level too). The consequence: the next request to any edge node misses, goes to the shield, misses there too, goes to origin, and origin pays the full cost of regenerating the response. If the edge has 80 nodes globally and all of them miss simultaneously, the shield sees 80 requests; if the shield also misses, origin sees the full collapsed stream (one or a few requests from the shield per miss, not 80 raw requests, because the shield still coalesces). But the shield itself is cold, so it can't serve anyone until origin responds.

Full-chain purge is necessary when the content change originated deep — at the database or object store — and every cached representation of it is now stale. Examples: a product recall that makes the product description wrong at every layer, a security patch that changes the content of an auth library served from CDN, a privacy incident requiring removal of a user's data from every cached copy.

The cost of full-chain purge is not just latency. It is the work your origin must do to regenerate responses for all the cache misses that pour in while the shield rewarms. If your origin is autoscaled, this triggers a scale-up event. If it's fixed-size, this can produce a cascading origin overload — the same thundering herd problem from Rung 5, but now the "herd" is the entire CDN refilling from cold. A staggered purge strategy — purging regions sequentially rather than all at once — can spread origin load at the cost of a longer global propagation window.

### Cache-key design

The cache key is the string the cache system uses to decide whether two incoming requests are "the same request" and can share a response. Everything that affects the response should be in the key. Everything that does not affect the response must be excluded from the key — including it creates phantom variations that shatter hit rate without any correctness benefit.

A naive cache key is just the URL. This breaks down quickly:

- A request to `/search?q=shoes&sort=price` and `/search?q=shoes&sort=price&utm_source=newsletter&utm_campaign=summer` are the same response, but if `utm_source` and `utm_campaign` are in the key, they're two cache entries. Marketing teams routinely append dozens of tracking parameters; without normalization, every campaign link produces a distinct cache entry.
- A request with `Accept-Encoding: gzip` and one without may produce different wire bytes. If encoding is in the key, the same logical response lives in two slots.
- A request to `/search?sort=price&q=shoes` and `/search?q=shoes&sort=price` are identical, but if query string parameter order varies, they become two keys.

**Cache-key normalization** is the practice of transforming every incoming request to a canonical key before the cache lookup. The canonical form should:

1. Lowercase the scheme and host (case-insensitive by spec).
2. Sort query parameters alphabetically.
3. Strip query parameters that have no bearing on the response (tracking parameters, analytics tags, referrer tokens). Maintain an explicit exclusion list; err toward stripping rather than including.
4. Normalize the path (resolve `//`, trailing slashes consistently).
5. Include only the headers that actually influence the response — typically none beyond what's already in the URL for public content.

The CDN or reverse proxy can usually apply this normalization at the edge, before the key is computed, so the normalization logic doesn't have to live in your application code. But you have to configure it explicitly; the default behavior of most CDNs is to use the full raw URL as the key, tracking parameters and all.

**High cardinality in the cache key** is the most common performance killer in edge cache configurations. A key component with millions of possible values — a user ID, a session token, a product variant combination — produces a key space so large that almost no two requests share a key. Hit rate approaches zero. The cache becomes a very expensive pass-through. Identifying and removing high-cardinality components from the key is often the single largest hit-rate improvement available to a team that has been running CDN with default settings.

The inverse failure: stripping too many components from the key. If you strip a query parameter that actually affects the response — `?currency=usd` vs `?currency=eur`, for example — then the cache will serve one user the other user's response. This is both incorrect and potentially a cross-user data leak.

### Personalization without leakage

Personalization and shared edge caches are fundamentally in tension. A shared cache key, by definition, means any user with the same key gets the same response. If the response is personalized to a specific user, the key must be unique per user — but then hit rate is zero and the shared cache is useless for that content. If the key is not unique per user and the response is personalized, a different user will receive someone else's personalized content. That is a security and privacy incident.

The resolution is not to cache personalized content in shared layers. There are three legitimate patterns:

**Pattern A — Keep personalized content out of shared caches.** Use `Cache-Control: private` on personalized responses. The CDN passes them through. Only the user's browser cache (which is inherently per-user) sees them. This is correct and simple. The tradeoff is that every personalized request reaches the origin.

**Pattern B — Cache the shell, inject the personal fragment.** The outer page structure — navigation, header, footer, product listings — is public content cached normally at the edge. A small personal fragment (username, cart count, account-specific promotions) is fetched as a separate authenticated request that bypasses the shared cache and is injected client-side or at the edge via an edge-side include or edge function. The shell request gets full CDN hit rates; the personal fragment pays origin cost but is small.

```html
<!-- Served from the shared edge cache, same bytes for every visitor -->
<header>...</header>
<main>
  <!-- ESI tag: fetched uncached, per-request, and stitched in at the edge -->
  <esi:include src="/api/account-summary" />
  <section class="product-grid">...</section>
</main>
```

**Pattern C — Edge-function gating.** An edge function (code running at the edge node) inspects the request, verifies the authentication token, and decides what cache key to use or whether to bypass the cache entirely. This keeps the cache-key decision logic close to the cache, but it requires the edge platform to support running arbitrary code and to handle token verification at the edge. The security surface is larger; the payoff is that you can serve tailored responses from cache without shipping personalized data to the wrong user, if implemented correctly.

The universal guard rail: if you are uncertain whether a response contains any user-identifying or user-specific content, do not put it in a shared cache. The asymmetry of consequences is extreme — a performance regression from over-privatizing is recoverable; a cross-user data leak may not be.

### The "forgetting the shield" failure mode

A subtle operational trap: when you're reasoning about cache freshness and purge operations, it's easy to mentally model the system as "edge → origin" and forget the shield entirely. You purge the edge, observe that the shield refills the edge with old content, and conclude that purge didn't work. You purge again. The shield continues to refill from its warm copy. You escalate.

What actually happened: your purge correctly cleared the edge. The shield, which was not purged, immediately refilled the edge from its own warm copy. From the edge's perspective, nothing changed — it got fresh (to it) content from the shield. From the user's perspective, the old content is still being served.

The fix is straightforward once you know the shield exists: any purge strategy must explicitly account for whether the shield needs to be invalidated. This means knowing your CDN's architecture — specifically whether it uses an intermediate shield tier and how to target it in a purge API call. CDN vendors expose this differently; some require separate purge calls per tier, some have a "full purge" flag, some expose the shield as a separately addressable layer. Know which one you're using before you write the purge playbook.

---

## The workflow (copy this)

**Goal:** produce an edge-topology design doc that your team can use as a decision record for cache configuration and as a runbook for purge operations.

**Step 1 — Map the layers.**
Draw or describe the physical topology. For your CDN or reverse-proxy configuration: how many edge PoPs are there? Is there an origin shield tier? Is it automatically enabled or must you opt in? Where is origin (single region, multi-region)? Produce a diagram or structured description: edge nodes → shield → origin, with approximate node counts.

**Step 2 — Assign response classes to layers.**
For each category of content your service produces, decide: which layers own it, and is it public (shared cache permitted) or private (shared cache forbidden)? Document your decision for: static assets, semi-dynamic public pages, API responses, authenticated responses, non-cacheable endpoints.

**Step 3 — Set per-layer TTLs.**
For each cacheable response class, specify: edge TTL, shield TTL (if separately configurable), and origin's own max-age header. Write the rationale — what data-change frequency and staleness tolerance justified each number? Note whether stale-while-revalidate is active and with what window.

**Step 4 — Design and document the cache key.**
Start with the raw URL. List every query parameter your service uses. For each one, answer: does this parameter change the response? If yes, keep it in the key. If no, strip it. Document the exclusion list. Define normalization rules: sort order for query params, trailing slash handling, case normalization. Document any headers or cookies that are folded into the key. Flag any component that is high-cardinality and explain why it must be excluded or handled separately. Verify that nothing user-identifying is in the key for any shared-cache response class.

**Step 5 — Write the purge playbook.**
For each response class, define the purge runbook entry: what event triggers a purge, is it edge-only or full-chain, what is the CDN API call or CLI command, what is the expected propagation time, and what is the expected origin load spike (if full-chain). Include a staggered-purge option for full-chain operations affecting high-traffic responses.

**Step 6 — Review for cross-user leak risk.**
Walk through every shared-cache response class and ask: could this response ever contain user-specific content? Is there any code path where a feature flag, A/B test assignment, or account-specific pricing could bleed into what's supposed to be a shared cached response? If yes, fix it before shipping.

---

## Produce the artifact

```markdown
# Edge-Cache Topology Design Doc
## Service: [service name]  Date: [date]  Author: [name]

---

## Layer Map

```
[Many edge PoPs]           [Shield (1–2 nodes per region)]     [Origin]
  EU-WEST-1a  ─────────┐
  EU-WEST-1b  ─────────┤
  EU-CENTRAL-1 ────────┼──► EU-SHIELD-1 ──────────────────► app-origin-eu
  AP-NORTHEAST-1 ──────┤
  ...                  ┘
  
  US-EAST-1 ───────────┐
  US-EAST-2 ───────────┤
  US-CENTRAL-1 ────────┼──► US-SHIELD-1 ──────────────────► app-origin-us
  US-WEST-1 ───────────┤
  ...                  ┘
```

Shield enabled: [YES / NO — if NO, explain why not and note origin load implications]

---

## Response Class Ownership

| Response Class       | Shared Cache? | Edge TTL | Shield TTL | Notes                          |
|----------------------|---------------|----------|------------|--------------------------------|
| Static assets (hashed) | YES        | 1 year   | 1 year     | Filename changes on deploy     |
| Homepage HTML        | YES           | 60s      | 5 min      | Stale-while-revalidate: 30s    |
| Public API responses | YES           | 30s      | 3 min      | SWR: 15s                       |
| Authenticated API    | NO (private)  | —        | —          | Cache-Control: private         |
| Payment/write paths  | NO            | —        | —          | Cache-Control: no-store        |

---

## Cache-Key Definition

**Base key:** full URL path + sorted, normalized query string

**Normalization rules:**
- Query parameters sorted alphabetically
- Parameter names lowercased
- Trailing slash: always stripped (redirected before cache lookup)

**Excluded parameters (no effect on response):**
- utm_source, utm_medium, utm_campaign, utm_term, utm_content
- fbclid, gclid, msclkid
- ref, referrer

**Included headers (if any):**
- Accept-Language: YES — localized responses differ by language
- Accept-Encoding: NO — CDN handles encoding transparently post-key

**High-cardinality exclusions and handling:**
- user_id: NEVER in key for shared cache responses; triggers private mode
- session_token: NEVER in key; triggers private mode
- [list any others and the decision]

**Known risk:** [e.g., "currency param included — confirmed response differs by currency"]

---

## Purge Playbook

### Edge-only purge
Use when: edge copy is stale but shield copy is also correct (or you need to force edge
to re-fetch from shield immediately).
Command: [your CDN's edge-purge API call or CLI, e.g., `cdn purge --edge-only <url-pattern>`]
Propagation time: [typically seconds to ~1 minute]
Origin load: negligible (shield absorbs refill requests)
When NOT to use: when the shield copy is also wrong.

### Full-chain purge
Use when: the change originated at origin and every cached representation is stale.
Command: [your CDN's full-purge API call, e.g., `cdn purge --all-tiers <url-pattern>`]
Propagation time: [typically up to a few minutes globally]
Origin load spike: HIGH — expect [N]x normal origin RPS for ~[shield TTL] minutes
Staggered option: purge one region at a time with [T]-second intervals to cap origin load
When to use: product data change, security fix, privacy/data removal request.

### Verify purge completed
1. Issue purge command.
2. Wait [propagation time].
3. Request the URL with a cache-bypass header (CDN-specific, e.g., `Cache-Control: no-cache`
   or CDN debug header) from multiple regions.
4. Confirm response reflects new content and `Age: 0` header.
5. Issue a normal (no bypass) request and confirm hit serves new content.

---

## Cross-User Leak Audit

| Response Class       | Contains user data? | Mitigation                            |
|----------------------|---------------------|---------------------------------------|
| Homepage HTML        | No                  | —                                     |
| Public API responses | No                  | Verified: no auth context bleeds in   |
| [Any gray area]      | Possibly            | [describe: feature-flag path, A/B, …] |
```

---

## Pitfalls

**Pitfall 1: High-cardinality key component tanking hit rate**
The tell: CDN hit rate is surprisingly low despite heavy traffic. On inspection, the key varies by a query parameter that has thousands or millions of possible values — a search term, a session ID, a timestamp.
Fix: audit the key for every component with high cardinality. For each one, ask whether it actually changes the response. If not, strip it with a normalization rule. This single change frequently moves hit rate from single digits to 80% or higher.

**Pitfall 2: Full-purging when edge-only would do**
The tell: a routine content update triggers a full-chain purge. Origin load spikes after every deploy. The on-call team starts getting paged for "origin overload" every time marketing updates the homepage.
Fix: categorize your purge operations. If the shield copy is fresh and correct, an edge-only purge is sufficient. Reserve full-chain purge for cases where the origin's authoritative state has changed and every layer's copy is stale. Train the team to default to edge-only and escalate to full-chain only when the shield is implicated.

**Pitfall 3: Personalized content on a shared cache key**
The tell: users occasionally see each other's names, cart contents, or account-specific information on pages that "should be public." The bug is intermittent and hard to reproduce locally. It only surfaces under load when the cache is warm.
Fix: immediately set `Cache-Control: private` on any response that contains user-specific data. Do not attempt to fix it by being careful — "careful" isn't a cache policy. Then audit your cache-key design to verify no shared-cache response can ever include user-specific data.

**Pitfall 4: Forgetting the shield exists when diagnosing stale content**
The tell: you issue a purge, wait, and the edge is still serving old content. You issue another purge. Same result. You escalate to the CDN vendor. Eventually someone notices the shield TTL is four hours and the shield was never purged.
Fix: when purge doesn't work as expected, the first diagnostic question is: did this purge target the shield tier? Verify your CDN topology, check whether the shield is enabled (some CDNs enable it silently), and confirm that your purge API call reaches the shield. Add "confirm shield was included" as a step in your purge runbook.

**Pitfall 5: Un-normalized query strings fragmenting the cache**
The tell: the same logical page exists under hundreds of cache entries because different clients append query parameters in different orders, or because tracking parameters vary per visit. Cache storage is bloated, eviction is high, and hit rate is lower than expected despite the content being mostly static.
Fix: implement query-parameter normalization at the CDN level. Sort parameters, lowercase keys, and maintain an explicit exclusion list for parameters that have no effect on the response. Apply this normalization before the cache-key computation, not after.

**Pitfall 6: Misconfiguring the shield as origin in your mental model**
The tell: during incident response, the team reasons about purge propagation as if it were a two-layer system (edge → origin). They purge what they think is origin but is actually the shield. Origin is never invalidated. The incident drags on.
Fix: make the three-layer model explicit in your runbook and your incident response templates. The shield is a distinct addressable tier with its own TTL, its own purge target, and its own rewarm behavior. Draw the diagram; paste it in your runbook.

---

## Terms used

- **Edge node**: A cache server in a specific geographic location, the outermost tier of a CDN topology. Serves end users directly with the lowest possible latency.
- **Origin shield**: A mid-tier cache layer between edge nodes and origin. One or a few nodes that aggregate cache misses from many edge nodes, dramatically reducing the number of requests that reach origin. Also called a "shield PoP" or "mid-tier node."
- **Origin**: The authoritative application server or object store. The source of truth for content. The most expensive tier to reach per request.
- **Cache key**: The string a cache uses to determine whether two requests are equivalent and can share a cached response. Every component of the key must affect the response; components that don't affect the response should be excluded.
- **Normalization**: The process of transforming the raw request into a canonical form before computing the cache key. Includes sorting query parameters, lowercasing, and stripping irrelevant parameters. Prevents phantom cache fragmentation.
- **High cardinality**: A key component with a very large number of possible values (user ID, session token, search term). High-cardinality components in the cache key drive hit rate toward zero; they should be excluded from shared-cache keys.
- **Hit rate**: The fraction of cache lookups that find a valid cached entry. Higher is better. Low hit rates mean more origin traffic, higher latency, and higher cost.
- **Edge-only purge**: A purge operation that removes cached copies from edge nodes without touching the origin shield. Fast, cheap, and immediately backstopped by the shield. Correct when the shield's copy is still valid.
- **Full purge**: A purge operation that removes cached copies from all tiers — edge nodes, shield, and possibly the origin's own buffer layer. Expensive: the next wave of requests will all miss to origin. Necessary when every cached representation is stale.
- **Personalization**: The practice of shaping a response to a specific user's identity, preferences, or account state. Personalized responses must not enter shared cache layers without user-isolating key components; doing so creates cross-user leaks.
- **Cross-user leak**: A cache misconfiguration where one user receives a cached response intended for a different user. A security and privacy incident. Caused by personalized content being served from a shared cache key.
- **CDN**: Content Delivery Network. A distributed network of servers (edge nodes) that cache and deliver content from locations geographically close to users, reducing latency and origin load.
- **TTL (time-to-live)**: The duration a cached entry is considered fresh. After TTL expires, the cache must revalidate with the upstream tier before serving again.
- **Stale-while-revalidate**: A cache directive that permits serving a stale cached response to the user while asynchronously revalidating with the upstream tier. Decouples user latency from revalidation latency.
- **Scope**: In caching, whether a cache is shared (serves multiple users) or private (serves only the originating user). Shared caches must never contain user-specific data unless the key isolates per user.
- **Freshness**: Whether a cached entry is within its TTL and can be served without revalidation.
- **Staleness**: The state of a cached entry that is past its TTL or known to be out of date relative to the authoritative source.
- **Eviction**: Removal of a cache entry, either because its TTL expired, the cache is full and applying an eviction policy, or an explicit purge was issued.

---

## Going deeper

**Read:**
- Your CDN vendor's documentation on shield topology and how to enable or configure it. Many CDNs disable shield by default or require explicit opt-in per distribution/origin.
- Your CDN vendor's purge API reference — specifically whether there is a distinction between purging edge nodes only and purging all tiers, and what headers you can use to verify that a purge has propagated.
- The HTTP specification for `Cache-Control` directives (RFC 9111), especially the distinction between `private` and `public` and the semantics of `no-cache` vs `no-store`.

**Practice:**
- Take an existing service and audit its cache-key design. List every query parameter, mark each as "affects response" or "does not affect response," and identify any high-cardinality components.
- Run a synthetic load test against a CDN-fronted staging endpoint with UTM parameters appended and without. Observe the difference in hit rate. Then configure parameter stripping and observe the improvement.
- Deliberately misconfigure a shared-cache response to include a user-specific value, observe the cross-user leak in a test environment, then fix it and verify the fix.

**Bridge to Rung 10 — Multi-region coherence and the limits of caching:**
Rung 9 treats "origin" as a single authoritative source. The cross-layer purge story assumes there is one place that knows the truth and that purge signals can eventually reach every cache tier from that place. Rung 10 removes that assumption. In a multi-region deployment, there are multiple origins — one per region — and they may not agree. A write in US-EAST has not yet propagated to EU-WEST. A cache in EU-WEST is serving stale content not because of a TTL expiration, but because the origin it backs is itself stale relative to a write that happened on a different continent. Purge can't fix this, because there's nothing to purge — the EU-WEST origin's copy isn't "wrong" yet, just behind. The question Rung 10 asks is: when caches sit in front of replicas that can't coordinate per read, what consistency model is achievable? When does last-write-wins suffice, when do you need CRDTs, and which values must never be cross-region cached at all because no eventual consistency model is safe enough?
