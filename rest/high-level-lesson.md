# REST — Designing HTTP APIs: A Complete Mini-Course

REST is deceptively easy to start and deceptively hard to master. Anyone can wire up a route and return JSON on day one. Far fewer people can design an API that stays coherent as it grows, plays nicely with HTTP caches and proxies, survives concurrent writers, resists retries turning into duplicate charges, and evolves for years without breaking the clients depending on it. This lesson takes you through all ten levels of that skill, from the foundational reframe — resources, not actions — to the architect's judgment of when REST is the wrong tool entirely.

By the end you will be able to: model a domain as resources and URIs without leaking your database schema; use HTTP methods and status codes precisely enough that caches, proxies, and retry logic all work *for* you instead of against you; design representations and content negotiation as a real public contract; build query layers for large collections that scale; use HTTP's caching and ETag machinery for both bandwidth savings and safe concurrent writes; make non-idempotent writes safe to retry; design PATCH, bulk operations, and machine-readable errors; secure an API with proper auth, scoping, and rate limiting; evolve an API without breaking clients, using the Richardson Maturity Model as an honest yardstick; and govern an API as a product, including knowing when GraphQL or gRPC is a better fit than REST.

**How to use this lesson:** Each level builds on the previous one — concepts from early levels (resources, methods, status codes) are assumed and reused everywhere later. Read straight through the first time, then use it as a reference: if you're mid-conversation and want to go deeper on ETags, jump to Level 6. When you're ready to test yourself, use the "Prove it" line at the end of each level as a hands-on exercise, and ask the assistant to grill you or role-play a design review.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | What REST Actually Is — resources over HTTP, not verbs-in-URLs RPC |
| 2 | Beginner | URI Design and Resource Modeling — clean, predictable, schema-free paths |
| 3 | Novice | HTTP Methods and Status Codes — honoring safety, idempotency, and the 2xx/4xx/5xx contract |
| 4 | Novice | Representations and Content Negotiation — JSON as a deliberate, stable public contract |
| 5 | Intermediate | Statelessness, Pagination, Filtering, Sorting — the scalable query layer |
| 6 | Intermediate | Caching, Conditional Requests, Optimistic Concurrency — ETags for bandwidth and safety |
| 7 | Advanced | Idempotency Keys, PATCH, Bulk Ops, Error Formats — production-grade writes |
| 8 | Advanced | Auth, Rate Limiting, API Security Surface — who's allowed to do what, and how often |
| 9 | Expert | Versioning, Evolution, Richardson Maturity Model — living with clients you can't redeploy |
| 10 | Master | OpenAPI, API Governance, Knowing When REST Is Wrong — the API as a product |

---

## Level 1 — What REST Actually Is: Resources Over HTTP

**Capability:** You understand REST is about *things*, not actions. You can convert RPC-style routes to resource-oriented ones, and you read a request line (method + path) correctly.

**Concepts in this level's cluster:** the mental shift from endpoints to resources; RPC-style vs. resource-oriented design; client-server and stateless constraints; the uniform interface; the request line as the atomic unit of design.

### Teaching

Picture a library. It doesn't have a "Get Book Door" and a separate "Return Book Door" — it has books, each at a stable shelf address, and a small shared vocabulary of actions (borrow, return, renew) that apply universally. REST models APIs the same way: you expose *resources* — users, orders, invoices — each living at a stable URI, and you act on them using HTTP's small fixed vocabulary of methods (GET, POST, PUT, PATCH, DELETE) rather than inventing a bespoke verb per operation.

The alternative is RPC-style design: `POST /getUser`, `POST /createOrder`, `POST /deleteOrder`. Every operation is a custom procedure name, almost always sent as POST regardless of whether it reads or destroys data. This *works* in the sense that bytes get delivered, but it throws away everything HTTP infrastructure already knows how to do. A proxy, cache, or load balancer reads the method, not your private naming convention — to them, `GET /deleteOrder` looks like a safe, cacheable read. If a cache serves a stale response to that "read," the deletion silently never happens as far as the client model is concerned.

REST — the architectural style Roy Fielding described in his 2000 dissertation — is a set of constraints layered onto HTTP. Three matter most here:
- **Client-server**: UI concerns and data/logic concerns are separated.
- **Statelessness**: every request is self-contained (developed fully at Level 5).
- **Uniform interface**: every interaction goes through the same standardized vocabulary — HTTP methods, URIs, headers, status codes — which is what makes any REST API generically comprehensible to any HTTP-aware tool.

Every HTTP request begins with a request line: `METHOD /path HTTP/1.1`. This two-part structure — method plus path — is the atomic unit of API design. The path names the resource; the method names the operation. Same path, different methods gives you distinct, unambiguous operations: `GET /orders/42` fetches, `PUT /orders/42` replaces, `PATCH /orders/42` partially updates, `DELETE /orders/42` removes, `POST /orders` creates a new one, `GET /orders` lists them.

A critical nuance: a resource is not a database row. It's a conceptual thing your API exposes — it might be one row, a join across five tables, a computed aggregate, or external data. `GET /users/99/orders` names "the collection of orders belonging to user 99," a meaningful domain concept, not a literal table. Don't let your URIs mirror your schema — that couples your public contract to an implementation detail that will change.

The conversion workflow: (1) name the noun the operation touches, not the action; (2) choose the plural collection path (`/orders`); (3) decide collection vs. specific member; (4) pick the method matching the true semantics (read→GET, create→POST, replace→PUT, partial→PATCH, remove→DELETE); (5) verify the (method, path) pair reads naturally; (6) write one sentence defining what the resource *is* — if you can't, the resource isn't well conceived yet. A trickier case: verbs like "cancel" usually aren't new endpoints — they're state changes: `/cancelOrder?id=42` becomes `PATCH /orders/42` with `{"status": "cancelled"}`. The action lives in the method; the new state lives in the resource.

**Common pitfalls:** verbs baked into the path (`/getUser/99`) which make method semantics meaningless; singular resource names (`/user/99`) that create ambiguity between collection and member; nesting so deep it becomes brittle (`/users/99/orders/42/items/7/discounts/3` — promote deeply-nested things to their own top-level collection); using POST for everything including reads, which breaks caching and retry semantics; and conflating resource design with your database schema. Also don't over-apply the "no verbs" rule as dogma — some operations are genuinely action-oriented with no clean CRUD analog (`POST /payments/42/refund` is an accepted sub-resource action pattern); know the principle before you break it.

**Prove it:** Take three RPC-style routes you've written (e.g. `/createUser`, `/getUserOrders`, `/deleteOrder`) and rewrite them as resources + verbs (`POST /users`, `GET /users/{id}/orders`, `DELETE /orders/{id}`). Write one sentence explaining what the "resource" is in each case.

---

## Level 2 — URI Design and Resource Modeling

**Capability:** You design clean, consistent, guessable URIs without leaking your database schema, and know when to nest vs. reference.

**Concepts in this level's cluster:** collections vs. singletons vs. sub-resources; plural nouns; hierarchy/nesting and its depth limit; IDs vs. slugs; path vs. query parameters; naming conventions (lowercase, hyphens, no extensions, no trailing verbs); avoiding schema leakage.

### Teaching

Good URIs are guessable — like a well-organized library where a patron can navigate to Fiction/G/row-3/slot-12 without asking a librarian. If someone knows your API has `/posts`, they should be able to correctly guess `/posts/{id}` and that comments might live at `/posts/{id}/comments`.

Every resource type has two forms: a **collection** (`/posts` — responds to GET-list and POST-create) and a **singleton** (`/posts/42` — responds to GET, PUT/PATCH, DELETE). When resource B belongs to resource A, you choose between **nesting** (`/posts/42/comments` — B's identity depends on A) and **referencing** (`/comments?post_id=42` — B stands alone, A is just a filter). The judgment call: does the child have independent identity, or does it only exist in the parent's context? Comments on a post are the canonical nesting case — a comment without a post is meaningless. A practical rule: nest one level deep for strongly-owned children, stop at two or three levels max — beyond that, paths become brittle and start leaking join structure rather than domain meaning.

For identifiers, choose between numeric IDs (opaque, trivially unique, fast) and **slugs** (`how-to-design-rest-apis` — readable, SEO-friendly, but hazardous if mutable: renaming a slug breaks every bookmark and external link unless you 301-redirect old to new). For public content APIs, slugs are attractive; for most internal/developer APIs, numeric IDs or UUIDs are simpler and safer.

The path-vs-query split has a clean rule: **path parameters identify** a specific resource or collection (`/posts/42`); **query parameters filter/sort/paginate/project** a set (`/posts?author=99&sort=-published_at`). A common mistake is putting filter state in the path (`/posts/published`) because it "feels RESTy" — it isn't; it creates a parallel namespace that collides with real IDs and can't be extended cleanly. Equally wrong: using a query param to identify a singleton (`/comments?id=7` is ambiguous about singular-vs-list intent) — use `/comments/7`.

Naming conventions to lock in before your first endpoint: collections are always **plural** (`/posts`, never `/post`); paths are **lowercase**; multi-word segments use **hyphens** not underscores (safer in hyperlinked contexts); **no trailing slash**; **no file extensions** in the path (content type belongs in headers, not the URL); **no verbs**. The most insidious mistake is designing paths that mirror your database tables (`/tbl_user_accounts`, `/blog_post_tag`) — this couples your public contract to a storage implementation detail that will inevitably change, forcing a breaking API change when it does.

The workflow: list your domain nouns → classify each as first-class or subordinate → choose plural, hyphenated collection names → add singleton paths with `{id}`/`{slug}` placeholders → decide nesting per relationship ("does the child exist without the parent?") → add query parameters for list behavior → sanity-check for verbs, excessive depth, and guessability → document the whole thing on one page as a resource map (method | path | description table). This resource map is itself the artifact and the starting point for every later level.

**Prove it:** Design the full URI map for a small domain (e.g. a blog: posts, comments, authors, tags) on one page. List every collection and item path, mark which relationships are nested vs. referenced by ID, and justify each nesting decision in a phrase.

---

## Level 3 — HTTP Methods and Status Codes: Honoring the Contract

**Capability:** You apply the correct verb for every operation, articulate safe/idempotent properties precisely, and choose status codes with surgical precision — never returning 200 with an error body.

**Concepts in this level's cluster:** safe methods (GET, HEAD); idempotent methods (GET, PUT, DELETE, HEAD) vs. non-idempotent POST vs. conditionally-idempotent PATCH; the 2xx/3xx/4xx/5xx status families and their specific members (200 vs 201 vs 204; 400 vs 401 vs 403 vs 404 vs 409 vs 422); the Location header on 201.

### Teaching

Every HTTP method carries a precise behavioral promise, and infrastructure between your client and server (load balancers, CDNs, retry logic, browser prefetchers) trusts that promise completely. Two properties matter above all:

**Safe** means the method has no side effects — clients and intermediaries can invoke it freely, prefetch it, or let crawlers follow it without consent. GET and HEAD are safe. If your GET endpoint has a side effect (e.g., `GET /emails/123/mark-as-read`), every automated system that speculatively follows GET links is now silently triggering that side effect — a real bug class.

**Idempotent** means calling the method N times produces the same server state as calling it once. GET, HEAD, PUT, and DELETE are idempotent by spec; POST is not; PATCH is not guaranteed to be (it depends on whether your patch instruction is absolute — "set field to value," idempotent — or relative — "increment by 1," not idempotent). This matters enormously for retries: a network timeout is ambiguous about whether the server processed the request. If the method is idempotent, blind retry is safe. If it isn't (POST), retrying can duplicate a real-world effect like a $500 charge — which is exactly the problem idempotency keys (Level 7) exist to solve. Note safe implies idempotent, but not the reverse.

Choosing the method: fetching → GET; creating with server-assigned ID → POST to the collection, with a `Location` header in the response; creating/replacing at a known ID → PUT; replacing the whole resource → PUT (omitted fields get erased/defaulted — PUT must not silently merge, or you've turned it into a confusing PATCH); changing a few fields → PATCH; removing → DELETE. The most common failure mode is using POST for everything because "it's the one that takes a body" — this discards the entire safety/idempotency signal that retry systems, caches, and monitoring depend on.

Status codes are three-digit codes grouped by leading digit — 1xx informational, 2xx success, 3xx redirect, 4xx client error, 5xx server error — and the *family* matters even when a client doesn't recognize the specific code (a client seeing an unfamiliar 4xx should still treat it as "client's fault, don't blindly retry"). Within 2xx: **200 OK** is the generic success-with-body; **201 Created** is specifically for successful creation and *must* carry a `Location` header pointing at the new resource; **204 No Content** means success with nothing to return (typical for DELETE) and must not carry a body; **202 Accepted** signals asynchronous processing has begun.

Within 4xx, precision is everything: **400 Bad Request** is for malformed/unparseable requests (can't even interpret it); **401 Unauthorized** — despite the name — actually means *unauthenticated*, and must include a `WWW-Authenticate` header; **403 Forbidden** means authenticated but not permitted — retrying with the same credentials won't help; **404 Not Found** means nothing exists at this URI (or you're deliberately hiding that it does, for security); **405 Method Not Allowed** means the resource exists but this method isn't supported here, and must include an `Allow` header; **409 Conflict** covers duplicate-creation attempts, invalid state transitions, or concurrency conflicts; **410 Gone** is a *permanent, intentional* removal (distinct from 404's ambiguity); **415 Unsupported Media Type** is for an unrecognized request Content-Type; **422 Unprocessable Entity** is for syntactically valid but semantically invalid data (a business-rule violation, distinct from 400's parse failure); **429 Too Many Requests** signals rate limiting and needs a `Retry-After` header. Within 5xx, **500** is your fault (unhandled exception — never leak a stack trace), while **502/503/504** typically come from infrastructure and should be treated by clients as retriable.

The single worst anti-pattern in REST API design is returning `200 OK` with `{"success": false, "error": "..."}` in the body. Every piece of infrastructure that reads status codes — load balancer health checks, CDN caching, APM/monitoring, SDK retry logic — sees a success and acts accordingly. The error becomes invisible to everything except a human reading the body. **Rule: if something went wrong, the status code is 4xx or 5xx, no exceptions.**

**Common pitfalls:** using POST for everything (kills retry safety and cacheability); returning 200 for errors (the capital sin above); confusing 401 with 403 (401 = "go authenticate," 403 = "stop, more credentials won't help"); returning 404 on a DELETE retry when the resource is already gone (defensible fix: treat "already deleted" as success, 204, and be consistent); omitting the `Location` header on 201; treating PUT as if it were PATCH by silently merging instead of replacing; using 422 for auth failures (reserve it for validation); and leaking stack traces or internal paths in 500 bodies (log internally with a correlation ID, return a sanitized body instead).

**Prove it:** Build a status-code + method decision table for one resource's full lifecycle (create, read, update, replace, delete, plus three failure cases: "not found," "validation failed," "duplicate"). Mark each method safe/idempotent/neither and state why.

---

## Level 4 — Representations and Content Negotiation

**Capability:** You know a resource and its representation are separate things, use Content-Type/Accept correctly, and design JSON bodies as deliberate, stable public contracts.

**Concepts in this level's cluster:** resource vs. representation; Content-Type and Accept headers; content negotiation and quality factors; Vary header; JSON naming conventions (camelCase vs snake_case); ISO-8601/RFC-3339 dates; money and large-integer handling; null vs. omitted fields; envelopes vs. raw bodies.

### Teaching

A museum coin is the resource; a photograph, a rubbing, a curator's description are all different *representations* of that same coin. None of them *is* the coin. Likewise, `/users/42` names a resource; what actually crosses the wire — JSON, XML, CSV — is a representation, chosen through **content negotiation**: the client advertises what it can handle via the `Accept` header (with optional `q` quality factors expressing preference order, e.g. `Accept: application/json, application/xml;q=0.8`), the server picks its best match, and declares the chosen format in `Content-Type` on the response. If nothing matches, the server returns `406 Not Acceptable`. On requests carrying a body, the client's own `Content-Type` header tells the server how to parse it; an unsupported one gets `415 Unsupported Media Type`. When a server negotiates content, it must emit a `Vary` header (typically `Vary: Accept, Accept-Encoding`) so caches key their stored copies correctly — otherwise a cache can serve a JSON response to a client that asked for XML.

In practice most APIs only offer JSON, and that's a legitimate, documented choice — but understanding the machinery means you can add a second format later without breaking anyone, and it explains headers you'll see everywhere (`Accept-Language`, `Accept-Encoding` for compression — gzip typically shrinks JSON 70-80%).

The second half of this level is designing the JSON body itself — a decision set that calcifies the moment you ship, because clients write code against it:

- **Field naming**: pick camelCase (idiomatic JS/mobile) or snake_case (idiomatic Python/Ruby) and apply it everywhere, including nested objects. The specific choice matters less than uniformity — a field that's `orderId` in one endpoint and `order_id` in another is a tax on every integrator.
- **Dates/times**: always ISO-8601/RFC-3339 strings (`2026-06-14T10:30:00Z`), never Unix epoch integers or locale formats. Timestamps must carry a timezone offset or `Z`; date-only values use `YYYY-MM-DD`. This gives you lexicographic sortability and unambiguous parsing everywhere.
- **Numbers — the money and big-integer traps**: JSON numbers are IEEE 754 doubles. Never represent money as a float (`19.99 * 3` is not exactly `59.97`) — use an integer in the smallest currency unit (`amount_cents: 1999`) or a decimal string. Any integer that could exceed 2^53 (64-bit database IDs) must be sent as a string, or JS clients will silently truncate it — this is exactly the bug that forced Twitter to add a parallel `id_str` field.
- **Null vs. omitted**: these are different signals. A present field with `null` typically means "explicitly cleared/known-absent"; an absent field means "not applicable in this context." Flip-flopping between the two breaks strictly-typed clients (Go, TypeScript, Swift) that distinguish "missing key" from "explicit null." Pick one policy (nullable-always, omit-when-inapplicable, or a documented hybrid) and hold to it.
- **Envelope vs. raw body**: wrap in `{"data": {...}, "meta": {...}}` or return the resource directly? Envelopes give you a consistent home for metadata (request IDs, pagination) without depending on headers, at the cost of an extra unwrap step for every client. A common pragmatic pattern (GitHub, Stripe): raw body for single resources, a light envelope for lists.

**Common pitfalls:** floating-point money (rounding drift at scale); timestamps with no timezone (ambiguous across DST/data-center migrations); inconsistent field-naming conventions within one API; flip-flopping null vs. omitted for the same logical field; forgetting `Vary` when doing content negotiation (a CDN serves the wrong format); enveloping inconsistently across endpoints (`{"order": ...}` here, `{"data": ...}` there); exposing raw DB column abbreviations (`crt_ts`, `ord_stat_cd`) as your public field names; and leaving enum values undocumented (clients hardcode from examples and miss valid states — always note "this list may grow, handle unknown values gracefully").

**Prove it:** Write the canonical JSON representation for one resource and document its rules: naming convention, date format, how absent vs. null is handled, and whether you wrap in an envelope. Then show the same resource negotiated to a second format — or explain why you only offer JSON and what that tradeoff costs you.

---

## Level 5 — Statelessness, Pagination, Filtering, and Sorting

**Capability:** You explain why statelessness enables horizontal scaling, and design a coherent, composable query layer for large collections.

**Concepts in this level's cluster:** statelessness as an architectural constraint; offset/limit vs. cursor/keyset pagination and their tradeoffs; filtering (exact-match, range, multi-value); sorting conventions; sparse fieldsets; the response envelope for lists.

### Teaching

At a library with no memory of you, every visit requires you to state who you are and what you want from scratch — frustrating for a person, but exactly what lets *any* librarian at *any* desk serve *any* patron. That's **statelessness**: the server holds no session state between requests; every request carries everything needed to process it — most concretely, authentication travels as a bearer token on every request rather than living in server-side session memory. This is why JWTs (self-contained, signature-verifiable without a database lookup) fit REST so naturally, and why session-store-backed auth reintroduces exactly the shared-dependency coupling statelessness is designed to avoid. The payoff is horizontal scaling: any of a hundred server instances behind a load balancer can handle any request, no sticky routing, no session replication. The cost: tokens are bigger than session IDs, and you can't invalidate a JWT early without adding back a lookup (a blocklist) — a deliberate, honest tradeoff, not a free lunch.

A well-designed list endpoint answers four questions via query parameters, composably: which page, which subset (filter), what order (sort), which fields (sparse fieldsets).

**Pagination** is the central, consequence-laden decision. **Offset/limit** (`?offset=40&limit=20`) is intuitive and supports jumping to arbitrary pages, but degrades at scale: the database must skip N rows before returning your page (slower with depth), records shift under concurrent inserts (you skip or duplicate items), and total counts require expensive full scans. **Cursor/keyset pagination** replaces "skip N rows" with a stable pointer: "give me rows after the last one you saw." The cursor is an opaque, client-treated-as-black-box token (often base64) encoding the sort key values of the last row. This gives consistent index-seek performance at any depth and stability under concurrent writes, at the cost of no random page-jumping, and it *requires* a unique tiebreaker in the sort (usually `id`) — sorting by a non-unique field alone makes cursors ambiguous when two rows tie. Decision rule: cursor for large/unbounded datasets with sequential "load more" UIs; offset for small, bounded datasets with genuine page-number UIs where jump-to-page matters more than correctness under concurrent writes.

**Filtering** should stay a flat, exact-match-first vocabulary (`?status=shipped&customer_id=cust_42`), with a documented convention for ranges (suffix `created_at_gte=...` or bracket `created_at[gte]=...`) and multi-value sets. The critical judgment call is knowing when to stop: if clients need arbitrary boolean logic across many fields, that's a signal for a dedicated `POST /orders/search` endpoint with a structured JSON body, not an ever-more-baroque query string. Filter parameter *names* are part of your public contract — they should be chosen for the domain, not copied verbatim from database column names, so a schema rename doesn't force an API version bump.

**Sorting** uses a field + direction convention, most commonly the minus-prefix (`?sort=-created_at,id` = descending by created_at, tiebroken ascending by id). Only expose sortable fields that are actually indexed — an arbitrary sort field can trigger a full table scan. Document sortable fields explicitly and return `400` for anything else.

**Sparse fieldsets** (`?fields=id,status,total`) let bandwidth-constrained clients request only what they need — implement this reactively, once you have evidence of a real payload-size problem, not speculatively.

The response needs the page's data plus enough for the client to get the next page. An **envelope object** (`{"data": [...], "pagination": {"limit": 20, "next_cursor": "...", "has_more": true}}`) is more common in practice than **Link headers** (`Link: <url>; rel="next"`, RFC 5988) because it's self-contained and survives gateways/logging pipelines that strip headers — though Link headers are the more "correct" HTTP mechanism and are what GitHub's API uses.

**Common pitfalls:** defaulting to offset pagination on tables that will grow large (migrate to cursor, or support both with a deprecation signal); tying a cursor to a non-unique sort key (always append a unique tiebreaker); making pagination stateful by storing the cursor server-side keyed by a short token (this violates statelessness and adds a shared, unbounded, expiring cache — encode the position directly in the cursor instead); always computing and returning total count (expensive at scale — gate it behind an explicit opt-in, or return an estimate); leaking schema through filter parameter names; failing to bound `limit` (someone requests `limit=100000` and you dutifully execute it); forgetting that filters must be reapplied on every cursor-paginated request (they aren't encoded in the cursor — clients must repeat them, or you must); and designing an unbounded nested filter language in query parameters instead of routing complex queries to a dedicated search endpoint.

**Prove it:** Design the collection-query contract for one large list endpoint: choose offset vs. cursor pagination with a written rationale, define the filter/sort/field-selection parameters, and show an example request plus the paginated response shape (including how the client gets the next page).

---

## Level 6 — Caching, Conditional Requests, and Optimistic Concurrency

**Capability:** You use HTTP's layered caching model and the ETag/Last-Modified validators for both cache revalidation (304s) and safe concurrent writes (412s).

**Concepts in this level's cluster:** Cache-Control directives and the three cache layers (client, CDN, reverse proxy); ETag and Last-Modified as validators; conditional GET (If-None-Match/If-Modified-Since → 304); conditional writes (If-Match → 412) as optimistic concurrency control; the 412 vs. 428 distinction.

### Teaching

A librarian who says "you have the March edition, nothing newer has arrived" instead of handing you a redundant copy is performing a **304 Not Modified**. A colleague who submits an edit that silently overwrites another colleague's uncommitted edit — with no error, just quietly wrong data — has caused a **lost update**. HTTP solves both problems with the same mechanism: a **validator**, a fingerprint naming a specific version of a resource. Sent on a GET, it lets the server skip re-transmitting an unchanged body. Sent on a write, it lets the server refuse to apply a write to data that's changed since you last read it. **The key insight: ETags are version tokens first, cache optimizers second** — the same header does double duty for bandwidth and for correctness.

Caching happens in three places, all governed by the `Cache-Control` response header: the **client cache** (browser/library), the **shared/CDN cache** (Cloudflare, Varnish — the big multiplicative win, since one response serves thousands of clients), and a **reverse proxy at the origin**. Key directives: `max-age=N` (fresh for N seconds); `no-store` (never cache anywhere — for sensitive data); `no-cache` (confusingly, this *does* cache, but must always revalidate before serving — not the same as no-store); `private` (client-cache only, not CDNs — for user-specific data); `public` (any cache may store); `s-maxage=N` (max-age but scoped to shared/CDN caches); `must-revalidate` (never serve stale under any circumstance); `immutable` (never revalidate — for content-hashed static assets).

An **ETag** is an opaque string uniquely identifying one version of a resource — generated via a hash of the body, a version counter, or a timestamp — and must be quoted (`ETag: "abc123"`, not bare `abc123`). A **strong ETag** implies byte-for-byte identity; a **weak ETag** (`W/"abc123"`) implies semantic equivalence only. **Last-Modified** is a simpler, lower-resolution (second-granular) timestamp validator, easy to derive from an `updated_at` column; if you emit both, prefer the ETag check when both conditional headers arrive.

On a **conditional GET**, the client resends its stored validator: `If-None-Match: "abc123"` means "give me the body only if the ETag differs" — if it matches, the server returns `304 Not Modified` with *no body*, and the client reuses its cache, saving the full transmission. On a **conditional write**, the same ETag becomes a concurrency guard: `If-Match: "abc123"` on a PUT/PATCH means "apply this only if the resource's current ETag is exactly this" — if another writer already changed it, the server returns `412 Precondition Failed`, and the client must re-fetch and retry. This is **optimistic concurrency control**: no lock is held during editing; conflicts are assumed rare and resolved only if one actually occurs, which fits stateless HTTP far better than pessimistic locking. Distinguish `412 Precondition Failed` (you supplied a precondition and it evaluated false) from `428 Precondition Required` (you supplied *no* precondition at all, but the server requires one) — using 428 as a guard rail means a client can't accidentally clobber data by simply forgetting to send `If-Match`.

Implementation detail that matters: there's a classic TOCTOU race between checking the ETag and committing the write. The robust fix pushes the version check into the database transaction itself — `UPDATE ... WHERE id = $1 AND version = $2` — so if zero rows are affected, you know a concurrent writer won and you return 412; if one row is affected, you won the race.

**Common pitfalls:** forgetting to quote ETags (silently breaks some clients/proxies); confusing `no-cache` with `no-store` (no-cache still stores, just always revalidates — for truly sensitive data you want no-store); computing ETags from volatile fields like a view counter, which defeats caching by changing on every request; omitting `Cache-Control` on 304 responses (the client won't know when to revalidate again); treating `If-Match` as optional on writes (reopens the lost-update hole — prefer 428 to force it); caching private, user-specific data as `public` (CDNs will happily serve user A's data to user B); ETags that differ across server instances due to non-deterministic serialization (always sort keys and use canonical timestamp formats); and caching error responses like 404 without `no-store` (a CDN can keep serving a stale "not found" after the resource is created).

**Prove it:** Add HTTP caching to one read endpoint (set Cache-Control + emit an ETag, then demonstrate a 304 on a conditional re-request) and add optimistic concurrency to its update endpoint (require If-Match, return 412 on a stale write). Document the full request/response pair for each scenario.

---

## Level 7 — Idempotency Keys, PATCH, Bulk Ops, and Error Formats

**Capability:** You make unsafe POST operations safe to retry, apply PATCH correctly with a chosen format, design partial-success batch endpoints, and produce machine-readable error bodies.

**Concepts in this level's cluster:** idempotency keys for retryable creates; JSON Merge Patch (RFC 7396) vs. JSON Patch (RFC 6902); bulk operation patterns and partial-success reporting (207 Multi-Status); problem+json (RFC 9457) error bodies.

### Teaching

A payment terminal that hiccups mid-transaction and doesn't know whether the charge went through faces exactly the retry-ambiguity problem from Level 3 — except here the fix isn't "retry less" (retries are the correct behavior for unreliable networks), it's making the operation *safe to retry* by attaching a receipt number up front. That's an **idempotency key**: the client generates a unique token (typically UUIDv4) *before the first attempt*, sends it in an `Idempotency-Key` header, and reuses the same key on every retry of that same logical operation. On first receipt the server processes normally and durably stores `(key → response)` — atomically with the operation itself, or a crash between the two steps leaves the key unwritten and a retry re-executes. On a duplicate key, the server returns the *stored* response verbatim (same status code — a replayed create still returns 201, not 200) without re-executing. If a second request with the same key arrives *while the first is still processing*, return `409 Conflict` ("already in progress, retry shortly") — the server has no result yet to replay. Keys are scoped per-authenticated-client and expire after a window (Stripe uses 24 hours). A subtle asymmetry worth documenting: on a 4xx failure the key should *not* be consumed (the operation never executed — fix and retry with the same key); on a 5xx failure the key *should* remain consumed, because the operation may have completed before the crash.

**PATCH** exists for partial updates, but the HTTP spec doesn't define its body format — that's a media-type choice. **JSON Merge Patch (RFC 7396)** sends a partial JSON object; present fields overwrite, absent fields are untouched, `null` deletes a field. It's simple and readable but can't do array-element operations and can't distinguish "leave this nested object alone" from "replace it entirely" — setting a sub-object triggers full replacement, silently deleting sibling keys you didn't mean to touch. **JSON Patch (RFC 6902)** sends an array of explicit operations (`add`, `remove`, `replace`, `move`, `copy`, `test`) addressed by JSON Pointer paths — far more expressive (array manipulation, and a `test` op that acts as an inline precondition enabling atomic conditional patches) but noticeably more complex to generate and parse. Choose Merge Patch for flat domain objects; choose JSON Patch for document-style resources needing array or nested-object surgery. Neither replaces PUT: PUT is for when the client holds the complete intended state; PATCH is for when the client holds a diff. And PATCH is not idempotent by spec — an additive JSON Patch operation applied twice can change the resource twice.

**Bulk operations** come in three shapes: a synchronous batch-create endpoint (`POST /orders/batch` with an array body, returning per-item results); a PATCH-collection endpoint for bulk status updates; or an async job-polling pattern (`POST /batch-jobs` → `202 Accepted` with a job ID, client polls `GET /batch-jobs/{id}`) for slow or very large batches. The hard design question is **partial success**: all-or-nothing (atomic, transactional, simplest for clients but one bad item can reject everything valid), best-effort (each item processed independently, results returned via `207 Multi-Status` with a per-item status/resource/error), or fail-fast (stop at first failure, report index — rare, only sensible for ordered workflow steps). `207 Multi-Status` is the correct status for a heterogeneous-outcome batch — returning `200` when three of a hundred items failed is a lie that hides failures from clients checking only the top-level status.

**Machine-readable errors** follow **RFC 9457 problem+json** (supersedes RFC 7807): `type` (a stable, dereferenceable URI naming the error *category* — not a bare string, so it can double as documentation and clients can branch on it programmatically; `about:blank` is an explicit fallback if you lack docs), `title` (fixed short summary of the type), `status` (the HTTP code, duplicated in-body for log-only consumers), `detail` (human-readable specifics of *this* occurrence), and `instance` (a URI identifying this specific occurrence, useful for support/log correlation). The community-standard extension for validation failures is an `errors[]` array with per-field `field`, `code` (a stable snake_case string clients can localize), and `detail`. The response Content-Type is `application/problem+json`, letting clients distinguish a problem body from a normal payload before even parsing JSON.

**Common pitfalls:** generating a fresh idempotency key on every retry attempt instead of once up front (defeats the entire mechanism); returning 200 instead of the original 201 on a replay (breaks clients checking `status === 201` to detect "was this newly created"); copying POST's required-field validation onto PATCH (Merge Patch's absent-means-unchanged semantics require PATCH validation to *not* mandate fields that legitimately aren't present); silently nulling sibling fields via Merge Patch's whole-object replacement of nested structures; returning `200 OK` for a partially-failed batch instead of `207 Multi-Status`; making `type` in problem+json a bare string instead of a URI; and leaking implementation details (stack traces, internal class names) in the `detail` field — that's for API consumers, not for debugging your own service.

**Prove it:** Specify three things for one write-heavy resource: (1) an idempotency-key flow for create with the deduplication behavior documented, (2) a PATCH contract naming which patch format you chose and why, and (3) a problem+json error body covering a validation failure with per-field detail.

---

## Level 8 — Auth, Rate Limiting, and the API Security Surface

**Capability:** You distinguish authentication from authorization, implement bearer-token/OAuth/API-key schemes appropriately, and design rate limiting and error responses that don't leak information.

**Concepts in this level's cluster:** authentication vs. authorization; Bearer tokens; API keys; OAuth 2.0 (Authorization Code flow, scopes, access vs. refresh tokens); JWT tradeoffs (stateless verification vs. revocation difficulty); rate limiting (429, Retry-After, quota headers, token bucket/sliding window); least-privilege scoping; not leaking information in errors.

### Teaching

At a secure office building, showing your passport once at the front desk is **authentication** — proving who you are, producing a badge (a token). Showing that badge at every subsequent door, where colored stripes gate which doors open, is **authorization** — a separate check of what an already-known identity is *allowed* to do. HTTP status codes track this split precisely: `401 Unauthorized` (misleadingly named — it actually means *unauthenticated*: no credentials, or invalid ones, with a `WWW-Authenticate` header telling the client how to fix that) tells a client "go get better credentials and retry"; `403 Forbidden` (identity known, action denied) tells a client "stop — re-authenticating won't help." Getting this distinction backwards breaks client retry logic.

The dominant REST auth pattern is the **Bearer token** in the `Authorization` header (`Authorization: Bearer <token>`) — "bearer" meaning whoever holds it can use it, with no further proof, which is exactly why transport security (HTTPS everywhere, no exceptions) is non-negotiable and tokens must never appear in URLs (they leak into logs, browser history, and Referer headers). For machine-to-machine clients with no interactive user — cron jobs, CI pipelines, partner integrations — a long-lived opaque **API key** (delivered the same way, via the Authorization header) is the simpler, correct tool; because it's long-lived, rotation (supporting two active keys during a transition) and revocation/audit-logging must be built in from day one, and keys should be scoped as tightly as the integration needs (a read-only reporting key should not carry write access).

**OAuth 2.0** is a delegation framework, not itself an authentication protocol — it lets a user grant a third-party app limited access without the app ever seeing the user's password. The **Authorization Code flow** is the model to internalize: the app redirects the user to an authorization server with requested `scope`s; the user authenticates there and consents; the auth server redirects back with a short-lived code; the app's *backend* exchanges that code plus a client secret for an access token and a refresh token (server-to-server, never exposed in the browser); the short-lived access token rides every API call; when it expires, the refresh token silently gets a new one. **Scopes** (`orders:read`, `orders:write`) are the mechanism for requesting and granting fine-grained permission — coarse enough for a human consent screen, fine enough to enforce least privilege. OAuth is a framework whose exact parameter names, endpoints, and grant types are provider-specific and shift — always verify against current docs before implementing.

**JWTs** are the common access-token format: a signed, base64url header.payload.signature carrying claims (`sub`, `exp`, `scope`) that any holder of the public key can verify with **stateless verification** — no database round-trip needed, which is the whole draw for horizontally-scaled, stateless architectures. The cost is **revocation**: once issued, a JWT is valid until it expires, full stop — you can't un-issue it. Mitigations are all partial: keep lifetimes short (minutes to low hours), maintain a blocklist for critical revocation events (which reintroduces the very state you were trying to avoid — a deliberate tradeoff), and rotate signing keys periodically.

**Rate limiting** protects backend capacity: exceeding a quota returns `429 Too Many Requests` with a `Retry-After` header (seconds, or an HTTP-date) telling the client exactly when it's safe to retry. Good API citizenship also means exposing quota state proactively on *every* successful response via headers like `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` — clients that can see how close they are can throttle themselves before hitting the wall, avoiding thundering-herd retry storms. Layered quota strategies combine per-IP (coarse, anonymous-abuse defense), per-API-key/per-user (the main lever, enables tiered plans), and per-endpoint limits (expensive operations like PDF generation get their own lower ceiling). The two practical algorithms: **token bucket** (a bucket holds N tokens, refills at rate R, allows bursts up to bucket size — simple and intuitive to explain to consumers) and **sliding window** (counts requests in the trailing N seconds — smoother, avoids the fixed-window boundary-burst problem, costs more storage per caller).

Least privilege in practice means: design scopes before designing endpoints; scope by resource-type and operation level (`orders:read`/`orders:write`/`orders:delete` as separate grants); never infer scope from role alone (an admin *role* token still only carries the scopes actually requested); and — critically — check *ownership*, not just scope. A token with `orders:read` scope should only be able to read orders it owns; returning another user's order to an authenticated-but-differently-scoped caller is **BOLA (Broken Object Level Authorization)**, one of the most prevalent real-world API vulnerabilities. Finally, error responses must be helpful to legitimate callers but opaque to attackers: don't distinguish "user not found" from "wrong password" in a 401 (user enumeration); return `404` rather than `403` when a resource exists but the caller doesn't own it (a 403 confirms existence — is information leakage); never let a 500 body carry a stack trace or SQL error (log server-side with a correlation ID, return only the ID and a generic message).

**Common pitfalls:** tokens in URLs (logged everywhere); returning 403 for resources the caller doesn't own instead of 404 (confirms existence to an attacker); confusing 401/403 or omitting `WWW-Authenticate`; long-lived access tokens (eliminates your safety window after a leak — keep them short, lean on refresh tokens); no rate-limit headers on success responses (clients discover the ceiling only by hitting it); missing or wrong `Retry-After` (forces clients to guess and over-retry); a single all-encompassing scope like `full_access` (not a scope model, a bypass — a compromised token exposes everything); and leaking internal detail in 500 bodies.

**Prove it:** Define the auth and protection model for an API: pick a token scheme with rationale, list the scopes/permissions for two resources, and design the full rate-limit response (status, headers, Retry-After) plus what an unauthorized (401) vs. forbidden (403) response looks like and why they're different.

---

## Level 9 — Versioning, Evolution, and the Richardson Maturity Model

**Capability:** You distinguish breaking from non-breaking changes, evaluate versioning strategies on real tradeoffs, plan deprecation properly, understand HATEOAS, and can honestly place any API on the Richardson Maturity Model.

**Concepts in this level's cluster:** breaking vs. additive changes; URI versioning vs. header/media-type versioning vs. "version never"; deprecation and sunset headers; HATEOAS and link relations; the Richardson Maturity Model (Levels 0-3).

### Teaching

Once an API has production clients you don't control and can't redeploy, it becomes a published transit map that people have memorized — rename a station or split a line and stranded commuters show up at platforms that no longer exist. The core diagnostic question for any change is: "if a client doesn't update, does this deployment break it?" **Breaking changes**: removing or renaming a field, changing a field's type, making an optional request field required, removing an endpoint or method, changing a status code's meaning, tightening validation on previously-accepted input, or splitting one resource into two. **Additive (non-breaking) changes**: new optional response fields, new optional query parameters, new endpoints, new methods on an existing resource, relaxed validation. The crucial nuance is that additive safety depends on clients following the **robustness principle** (Postel's Law — "be conservative in what you send, liberal in what you accept"): if your clients are strictly-typed and error on unrecognized JSON keys, then even adding a field becomes breaking for them — which is exactly why your SDKs matter as much as your wire contract. New enum values are a similar trap: additive in principle, but breaking for any client with an exhaustive switch statement — document your enum-extensibility contract explicitly.

Three versioning strategies, each with real tradeoffs: **URI versioning** (`/v1/users`, `/v2/users`) is the most common in practice — highly visible in logs/browsers/curl, trivial to route at a gateway, but technically violates the principle that a URI identifies one stable resource (`/v1/users/42` and `/v2/users/42` are "the same user," conceptually), and tempts teams to bump the whole API when only one endpoint changed. **Header/media-type versioning** (`Accept: application/vnd.myapp.v2+json`, or a custom `API-Version` header) keeps URIs semantically clean and can support fine-grained date-based versioning (Stripe's `Stripe-Version: YYYY-MM-DD`), at the cost of being invisible in a browser bar and requiring `Vary` on every response so caches key correctly on the header. **"Version never"** — pure additive evolution, old and new fields coexisting during a migration window — needs no versioning infrastructure and imposes zero coordination cost on clients, but demands total discipline forever and eventually still needs a deprecation cycle when cruft must be removed; it can't express a true rename, only "add the new name alongside the old."

A version strategy is worthless without a **deprecation lifecycle**: announce via the `Deprecation` response header and documentation with a stated sunset date; add the `Sunset` header (RFC 8594) to responses from the deprecated surface, ideally with a `Link: rel="successor-version"`; run both versions in parallel for a real migration window (six to eighteen months for public APIs); monitor actual traffic by version/client before removing anything — sunsetting while a critical partner is still on the old path is a preventable production incident; and when you do remove it, return **`410 Gone`**, not `404` — 410 explicitly signals "this existed and was intentionally removed," distinct from 404's ambiguity about typos versus real absence.

**HATEOAS** (Hypermedia As The Engine Of Application State) is REST's most misunderstood constraint and the defining trait of Maturity Level 3. Instead of clients hardcoding which URLs and transitions are valid at each resource state, the server embeds links describing what's actually available right now: `"_links": {"self": {...}, "confirm": {"href": "/orders/123/confirm", "method": "POST"}, "cancel": {...}}`. If an order is already confirmed, the server simply omits the `confirm` link and no client-side guard is needed; if the underlying URL for cancellation changes, clients that follow the link never notice. **Link relations** (`self`, `next`, `prev`, `related`, and IANA-registered others) standardize what a link *means*, not just where it points. Common formats include HAL (`_links`/`_embedded`, minimal, widely adopted informally), JSON:API (fully opinionated), and Siren/JSON-LD (more complex, less common). Most teams that adopt anything adopt lightweight HAL-style links without full spec formality — pragmatic Level 3.

The **Richardson Maturity Model** maps how far an API actually travels down the REST path, as a *descriptive* tool for honest conversation, not a report card to maximize: **Level 0** — the "swamp of POX," one endpoint, one verb (almost always POST), the real operation named inside the body; status codes are ignored (everything's 200), caching is impossible. **Level 1** — multiple distinct resource URLs exist, but a single method (still typically POST) does everything to each. **Level 2** — multiple resources *and* correct, semantic use of HTTP verbs and status codes; this is where caching, safe retries, and standard tooling actually start paying off, and it's where the overwhelming majority of real-world "REST APIs" live and should live. **Level 3** — Level 2 plus HATEOAS; this is what Fielding's dissertation actually requires to be called REST, but it carries real costs (bigger payloads, more server-side link assembly, cache-invalidation complexity for dynamic hrefs) that most teams reasonably decline to pay unless client coupling is causing genuine, ongoing maintenance pain.

**Common pitfalls:** treating "we've never broken a client" as proof "our changes are always non-breaking" (an added enum value silently breaks any exhaustive switch); URI-versioning the *entire* API when only one endpoint changed (forces every client to retest everything); sunsetting without pulling actual usage analytics first (a very bad surprise on launch day); chasing Level 3 as a prestige goal rather than a solution to a named coupling problem; forgetting `Vary` under header-based versioning (a CDN serves the wrong version); returning 404 instead of 410 after a real sunset; and shipping HATEOAS links that no client actually follows — vestigial links that drift out of sync and carry all of hypermedia's costs with none of its benefit (either build the client to follow them, or don't implement them at all; an honestly-maintained Level 2 beats a decorative Level 3).

**Prove it:** Pick a real breaking change (e.g. renaming a field or splitting a resource) and write the migration: classify it as breaking, choose a versioning strategy with rationale, and write the deprecation plan (what you communicate, when, and how long you maintain both). Separately, place an existing API of yours on the Richardson Maturity Model and justify the level with specific examples.

---

## Level 10 — OpenAPI, API Governance, and Knowing When REST Is Wrong

**Capability:** You treat the API as a long-lived product — schema-first design, org-wide linting, deprecation policy at scale — and you exercise real paradigm judgment among REST, GraphQL, and gRPC.

**Concepts in this level's cluster:** OpenAPI and schema-first vs. code-first design; style linting and API governance; webhooks; paradigm selection (REST vs. GraphQL vs. gRPC).

### Teaching

Before electricity became standardized infrastructure, every building ran its own generator with its own voltage — fine until you needed buildings to connect. The same holds for APIs: one team can get by on informal convention; five teams sharing a platform cannot, or the fourth team ships `/users/{id}/get_preferences` and clients break. **OpenAPI** (formerly Swagger) is the machine-readable YAML/JSON contract that makes many-author consistency possible: a single spec (`openapi`, `info`, `servers`, `paths`, `components`, `security`) can generate reference docs, client SDKs in a dozen languages, server stubs, mock servers for frontend teams, and contract tests that fail CI when the live service drifts from the spec. The `$ref` mechanism (reusable schemas in `components/schemas`) is the leverage point: define `PaymentMethod` once, reference it from twenty operations, and a single edit propagates everywhere.

Two philosophies get you there: **code-first** (annotate implementation code, generate the spec from it — fast to start, automatically in sync, but only as clean as the annotations) and **spec-first/design-first** (write and review the YAML before any code — forces deliberate design, harder to keep disciplined, but is what public/multi-consumer APIs almost always converge on as they mature). Whichever you pick, the spec must be a single canonical, versioned artifact, tested against the live service.

**Style linting** (tools like Spectral) turns your API design guide into enforced CI rules — path casing, required error shapes, mandatory descriptions, no inline schemas — so consistency doesn't depend on a reviewer catching every naming deviation by hand. **Governance** at the platform level layers on top: a *written*, versioned design guide (not a wiki page nobody reads) covering naming/errors/pagination/versioning/auth defaults; a lightweight design-review process for new or breaking endpoints, catching problems before code is written; a formal deprecation policy (notice period, `Deprecation`/`Sunset` headers, removal date) so removals are never a fire drill; and a machine-readable changelog with migration guides for breaking changes.

REST is fundamentally request-driven, but real systems need server-initiated events — the standard answer inside a REST platform is **webhooks**: the consumer registers a callback URL, and the server POSTs to it when an event fires. A well-governed webhook system needs a subscription API (`POST /webhooks`, `DELETE /webhooks/{id}`), a consistent event envelope (type, timestamp, payload, delivery ID), signature verification (HMAC over the raw body, so receivers can reject spoofed calls — omitting this is a real, common vulnerability), retry with exponential backoff, and idempotent event handling on the receiving side, since delivery may repeat. OpenAPI 3.1 added a first-class `webhooks` section to document these payload shapes alongside regular endpoints.

The Master-tier judgment call is **paradigm selection** — knowing when REST is not the right tool. **REST** wins for resource-shaped CRUD, broad/heterogeneous client bases (browsers, mobile, partners), and anywhere HTTP caching infrastructure is a real asset — it's the lowest-friction interoperability story and the easiest to debug and operate. **GraphQL** wins when different clients need meaningfully different shapes of the same underlying graph — a mobile card needs 4 fields, a dashboard needs 30 — turning REST's choice between building N bespoke endpoints or over-fetching into a single client-driven query; its honest costs are harder HTTP-level caching (a single POST endpoint defeats URL-based caching, requiring persisted queries or normalized query-caching instead), field-level authorization complexity, N+1 query problems requiring DataLoader-style batching, and the need for query depth/complexity limits to prevent an accidental or adversarial "fetch everything" request. **gRPC** wins for internal, same-team, same-network service-to-service calls needing low latency, high throughput, bidirectional streaming, and compile-time-enforced typed contracts (via `.proto` files) — its costs are limited browser support (needs gRPC-Web or a transcoding proxy), non-human-readable wire format requiring dedicated tooling (grpcurl), and the operational discipline protobuf field-numbering requires for safe schema evolution.

The decision framework is three ordered questions: *who are the clients* (public/browser → REST; internal services → consider gRPC; mobile with wildly different view needs → consider GraphQL); *what's the data model* (resource CRUD → REST; interconnected graph with heterogeneous consumer needs → GraphQL; typed method calls between services → gRPC); *what are the operational constraints* (caching critical → REST; latency/throughput critical in a controlled network → gRPC; developer velocity and flexible queries → GraphQL). These answers rarely all point the same direction — the deliverable is a memo that names the tradeoffs you're deliberately accepting, not a claim that one paradigm is universally correct. This is exactly what distinguishes senior engineering judgment (choosing the right tool per constraint) from junior default-reaching (choosing the familiar tool regardless of fit).

**Common pitfalls:** treating an OpenAPI spec as after-the-fact documentation instead of the enforced contract (it drifts silently — fix with contract tests running on every deploy); a style guide that lives in a wiki nobody reads (version it as code, link it from linter error messages); adding dozens of linter rules on day one (teams disable a noisy linter — ship five high-value rules, add incrementally); adopting GraphQL because it's fashionable rather than because you can name a concrete over/under-fetching or graph-traversal pain it solves; choosing gRPC for a public-facing API (it needs HTTP/2 and proto tooling and has weak browser support — fine internally, wrong externally unless paired with a transcoding proxy); shipping without a deprecation policy (every future removal becomes a fire drill); and webhooks without signature verification (an unauthenticated attack surface).

**Prove it:** Produce a one-page API design guideline document for a hypothetical org (naming, errors, pagination, versioning, auth defaults) anchored to an OpenAPI spec excerpt showing at least one endpoint with request/response schema and error responses. Then write a short decision memo choosing REST vs. GraphQL vs. gRPC for two concrete scenarios with explicit tradeoff reasoning (client diversity, latency budget, team tooling, operational maturity).

---

## Glossary

**Accept header** — Request header listing media types the client can handle, in preference order via `q` factors; drives content negotiation.

**API key** — A long-lived opaque credential for machine clients; requires rotation and revocation infrastructure since it can't expire quickly like a user access token.

**API versioning** — Any strategy (URI, header/media-type, or none/additive-only) for evolving an API while protecting existing clients from breaking changes.

**Authentication** — Verifying who the caller is. Failure → 401.

**Authorization** — Verifying what an authenticated caller is allowed to do. Failure → 403.

**Backward compatibility** — The property that existing clients keep working unmodified after a change; additive changes are typically backward-compatible, removals/renames typically are not.

**Base URL (base URI)** — The common scheme+host+path prefix shared by all endpoints, e.g. `https://api.example.com/v1`.

**Bearer token** — A credential passed as `Authorization: Bearer <token>`; whoever holds it can use it, so it must travel only over HTTPS.

**BOLA (Broken Object Level Authorization)** — The vulnerability where an authenticated caller accesses another user's objects by manipulating IDs; one of the most common REST security bugs. Prevented by checking ownership, not just scope.

**Breaking change** — Any change that causes an existing, correctly-written client to fail: removing/renaming a field, changing a type, altering status-code meaning, removing an endpoint.

**Bulk operation** — A single request that creates/updates/deletes multiple resources; raises the question of atomic vs. partial-success reporting.

**Cache-Control** — Response (and request) header governing caching: `max-age`, `no-store`, `no-cache`, `private`, `public`, `s-maxage`, `must-revalidate`, `immutable`.

**CDN** — A distributed proxy network caching content near end users; governed by `public`/`s-maxage`.

**Client error (4xx)** — Status class meaning the client's request itself was the problem; retrying identically won't help.

**Collection resource** — A plural-named resource representing a list of items (`/orders`); GET lists, POST creates a new member.

**Conditional request** — A request carrying a precondition header (`If-None-Match`, `If-Match`, `If-Modified-Since`) so the server only acts if the condition holds.

**Content negotiation** — The mechanism by which client and server agree on a representation's format via `Accept`/`Content-Type`.

**Content-Type header** — Identifies the media type of a request or response body.

**Cursor pagination (keyset pagination)** — Pagination via an opaque pointer to the last-seen row's sort key, giving consistent performance and stability under concurrent writes; requires a unique tiebreaker.

**DELETE** — Removes a resource; idempotent (repeating it leaves the same end state).

**Deprecation** — Signaling that a feature/endpoint/version will be removed, via the `Deprecation` header, docs, and a sunset date.

**Dedup store** — Server-side storage mapping idempotency keys to their outcomes; must be durable and written atomically with the guarded operation.

**ETag** — An opaque, quoted string identifying a specific version of a resource; doubles as a cache validator (`If-None-Match`) and a concurrency guard (`If-Match`).

**Endpoint** — An addressable (method, URI) combination the server handles.

**Error response** — A 4xx/5xx response with a body explaining what went wrong; `application/problem+json` (RFC 9457) is the standard machine-readable shape.

**Filtering** — Narrowing a collection via query parameters matching client-supplied criteria.

**GET** — Retrieves a representation; safe and idempotent; typically cacheable.

**GraphQL** — A client-driven query language/runtime where clients specify exactly the data shape they need from a graph of types; solves over/under-fetching at the cost of harder HTTP caching and field-level auth.

**gRPC** — A binary, protobuf-based, HTTP/2 RPC framework for typed, low-latency, streaming-capable internal service communication.

**HATEOAS** — Hypermedia As The Engine Of Application State: embedding links in responses so clients discover available transitions rather than hardcoding URLs; Richardson Maturity Model Level 3.

**Header versioning** — Signaling API version via a request header (custom or media-type) rather than the path.

**HTTP method (verb)** — The standardized action token (GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS) declaring intended operation semantics.

**Hypermedia** — Content containing links/controls to related resources or actions; HTML is hypermedia natively, JSON is only if deliberately structured that way (HAL, JSON:API, Siren).

**Idempotency key** — A client-generated unique token attached to a non-idempotent request (typically POST) so the server can detect and safely replay a retry instead of re-executing it.

**Idempotent method** — A method where repeating the same request N times has the same server-state effect as once; GET, HEAD, PUT, DELETE, OPTIONS by spec; POST is not; PATCH is conditional on design.

**If-Match** — Conditional write header: proceed only if the resource's ETag matches; else `412 Precondition Failed`. The mechanism behind optimistic concurrency.

**If-None-Match** — Conditional GET header: return the body only if the ETag differs; else `304 Not Modified`.

**JSON Merge Patch (RFC 7396)** — A PATCH format sending a partial object; present fields overwrite, absent fields untouched, `null` deletes. Can't express array-element ops.

**JSON Patch (RFC 6902)** — A PATCH format sending an ordered list of explicit operations (add/remove/replace/move/copy/test) via JSON Pointer paths; more expressive, more verbose.

**JWT (JSON Web Token)** — A signed, self-contained token (RFC 7519) enabling stateless verification at the cost of hard-to-achieve early revocation.

**Link relation** — A semantic label (`self`, `next`, `prev`, custom) describing what a hypermedia link means, not just where it points.

**Media type (MIME type)** — A `type/subtype` identifier for payload format, e.g. `application/json`, `application/problem+json`.

**Media-type versioning** — Encoding API version in a custom `Accept` media type, e.g. `application/vnd.acme.v2+json`.

**OAuth 2.0** — A delegation framework (RFC 6749) letting a resource owner grant a third party limited, revocable access without sharing credentials; the Authorization Code flow is the canonical case.

**Offset/limit pagination** — Pagination via a skip count and page size; simple but degrades in performance and correctness at scale and under concurrent writes.

**OpenAPI** — A machine-readable spec format for describing REST APIs, driving docs, SDKs, mocks, and contract tests from one source of truth.

**Optimistic concurrency** — Allowing concurrent reads/writes freely and rejecting a write (`412`) only if the resource changed since the client last read it, via ETag + If-Match.

**PATCH** — Applies a partial update; format defined by the chosen media type (Merge Patch or JSON Patch); not idempotent by spec.

**Path parameter** — A variable URI segment identifying a specific resource (`{id}` in `/users/{id}`).

**POST** — Creates a resource or triggers a non-idempotent action; not safe, not idempotent.

**problem+json (RFC 9457)** — Standardized machine-readable error shape: `type`, `title`, `status`, `detail`, `instance`, plus extension fields like per-field `errors[]`.

**PUT** — Creates or fully replaces a resource at a known URI; idempotent.

**Query parameter** — A key-value pair after `?` used for filtering, sorting, pagination, field selection — never for identifying a specific resource.

**Rate limiting** — Server-enforced cap on requests per window; `429 Too Many Requests` with `Retry-After` on violation.

**Representation** — A serialized rendering of a resource in a specific media type; what actually travels over the wire.

**Resource** — Any named thing the API exposes and addresses via a URI; conceptual, not necessarily a database row.

**Retry-After** — Header on 429/503 telling the client how long to wait before retrying (seconds or HTTP-date).

**Richardson Maturity Model** — A four-level (0–3) scale of REST compliance: single endpoint/verb → resources → correct HTTP verbs/codes → +HATEOAS.

**Safe method** — A method with no server-side side effects; GET, HEAD, OPTIONS; safe implies idempotent.

**Schema-first vs. code-first** — Writing the OpenAPI spec before code (deliberate design, harder discipline) vs. deriving the spec from annotated code (fast, auto-synced, can be messy).

**Scope** — An OAuth string declaring the specific permissions a token grants (`read:orders`); enforced on every request by the resource server.

**Singleton resource** — A resource with exactly one instance in context, accessed without an ID (`GET /me`).

**Sorting** — Ordering a collection via a field+direction query convention, commonly a minus-prefix for descending.

**Statelessness** — Every request self-contained; no server-side session between requests; the property enabling horizontal scaling.

**Status code** — Three-digit response code; leading digit signals the class (1xx info, 2xx success, 3xx redirect, 4xx client error, 5xx server error).

**Sub-resource** — A resource whose identity is meaningful only relative to a parent, addressed via nesting.

**Swagger** — The predecessor name/toolset for what is now the OpenAPI Specification.

**Trailing slash** — Presence/absence of a final `/` in a path; pick one convention and 301-redirect the other.

**Uniform interface** — The REST constraint that all resource interaction goes through one consistent method/URI/header/media-type vocabulary, decoupling clients from server internals.

**URI (Uniform Resource Identifier)** — The stable address of a resource; nouns, not verbs.

**URI versioning** — Embedding the API version directly in the path (`/v2/users`); the most visible, most common strategy.

**Webhook** — A server-initiated HTTP callback to a client-registered URL when an event occurs; needs signature verification and idempotent, retry-tolerant handling on the receiving end.

**200 OK** — Generic success with a body.

**201 Created** — Successful creation; must include a `Location` header.

**204 No Content** — Success with no body (typical for DELETE).

**304 Not Modified** — Conditional GET's precondition held; client reuses its cache; no body.

**400 Bad Request** — Malformed/unparseable request.

**401 Unauthorized** — Actually means unauthenticated; include `WWW-Authenticate`.

**403 Forbidden** — Authenticated but not permitted; re-authenticating won't help.

**404 Not Found** — No resource at this URI (or existence deliberately hidden).

**409 Conflict** — Request conflicts with current resource state (duplicate, invalid transition, concurrency clash).

**410 Gone** — Permanent, intentional removal — distinct from 404's ambiguity.

**412 Precondition Failed** — A supplied precondition (e.g. If-Match) evaluated false; the backbone of optimistic concurrency.

**422 Unprocessable Entity** — Syntactically valid but semantically invalid (business-rule/validation failure).

**428 Precondition Required** — No precondition was supplied at all, but the server requires one.

**429 Too Many Requests** — Rate limit exceeded; include `Retry-After`.

**503 Service Unavailable** — Temporary server-side inability to handle the request; include `Retry-After`; clients should back off with jitter.
